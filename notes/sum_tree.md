# Sum Tree Crate

`crates/sum_tree` is Zed's reusable indexed-sequence data structure. It is a
copy-on-write B+ tree whose leaves store user-defined items and whose internal
nodes store additive summaries of their subtrees.

The crate is not specific to text. `rope` uses it for text chunks, but other
parts of Zed use the same abstraction for worktree entries, diagnostics, folds,
syntax layers, virtual lists, tab order, git status, blame, notifications, and
operation queues.

The short mental model:

```text
items live in leaf nodes
each item has a summary
each internal node stores the sum of child summaries
dimensions project summaries into searchable coordinates
cursors use those dimensions to seek, slice, and summarize ranges
```

## DSA Prerequisites

You do not need a broad data-structures-and-algorithms survey to understand this
crate. Learn this narrow path.

### 1. Prefix Sums

Start with an array of item lengths:

```text
items:   A   B   C   D
length:  3   5   2   4
prefix:  0   3   8   10  14
```

Prefix sums answer questions like:

```text
Which item contains offset 9?
```

Walk the prefix sums:

```text
A ends at 3
B ends at 8
C ends at 10  <- offset 9 is inside C
```

This is the simplest version of what `SumTree::find` does. The tree just makes
the same idea work without scanning from the beginning every time.

### 2. Range Summaries

Learn the idea behind segment trees: store aggregate information for a range so
you can answer range questions quickly.

For `sum_tree`, the aggregate is not just a number. It can be anything that
combines left-to-right:

```text
total byte length
total row count
max path
number of diagnostics
total rendered list height
whether a subtree contains a matching item
```

The important rule:

```text
summary(left + right) = summary(left) + summary(right)
```

If that rule is wrong, the tree cannot be trusted.

### 3. Monoids, Practically

You only need the practical version:

```text
zero value + combine operation
```

Examples:

```text
sum of lengths:     zero = 0, combine = addition
max path:           zero = smallest path, combine = take right/max
contains match:     zero = false, combine = OR
text point extent:  zero = row 0 col 0, combine = text concatenation math
```

In the crate:

```rust
Summary::zero
Summary::add_summary
```

are this idea.

### 4. B+ Trees

Learn B+ trees before reading the balancing code.

Key facts:

- internal nodes store routing information;
- leaf nodes store the actual items;
- each node holds many children/items, not just two;
- high fanout keeps tree height small;
- nodes split when too full;
- nodes merge or redistribute when too empty;
- scanning adjacent leaves is efficient.

`SumTree` is a B+ tree where routing information is not just keys. It is
subtree summaries.

### 5. Order-Statistic Trees

An order-statistic tree stores subtree sizes so it can answer:

```text
What is the kth item?
```

`sum_tree` generalizes that. Instead of only storing item counts, each subtree
stores arbitrary summaries. That lets callers ask:

```text
What item contains byte offset 5000?
What item contains UTF-16 offset 300?
What list row starts at scroll height 1200px?
What worktree entry follows this path?
```

If you understand order-statistic search, `SumTree::find` is the generalized
version.

### 6. Persistent / Copy-On-Write Trees

`SumTree<T>` stores its root as:

```rust
Arc<Node<T>>
```

Cloning a tree is cheap because it clones the `Arc`, not every item. When a
clone is edited, only the changed path is copied:

```text
old tree keeps old nodes
new tree reuses unchanged nodes
edited path gets new nodes
```

This is structural sharing. It is important for editor snapshots: old buffer
states can stay alive while new edits reuse most of the same tree.

### 7. Cursor Traversal With A Stack

A tree cursor usually stores the path from root to current leaf:

```text
root index
child index
leaf index
current accumulated summary
```

That stack lets the cursor move to the next or previous item without starting
again from the root. It also lets range operations collect whole subtrees when
they are fully inside the range.

In this crate, this is `Cursor`.

### What To Skip For Now

These are not needed for `sum_tree` onboarding:

- red-black tree rotations;
- AVL trees;
- heaps;
- graph algorithms;
- dynamic programming;
- tries;
- suffix arrays;
- advanced amortized analysis.

The core prerequisite path is:

```text
prefix sums
-> range summaries
-> practical monoids
-> B+ trees
-> order-statistic trees
-> persistent copy-on-write trees
-> cursor traversal
```

## Module Map

| File | Role |
|---|---|
| `sum_tree.rs` | Crate root. Defines `Item`, `Summary`, `Dimension`, `SeekTarget`, `Bias`, `SumTree`, node storage, append/split/merge logic, keyed edits, and tests. |
| `cursor.rs` | Forward/backward cursor, range slicing, range summary aggregation, filtered cursor, and plain iteration. |
| `tree_map.rs` | `TreeMap` and `TreeSet`, built as keyed `SumTree`s. |
| `property_test.rs` | Optional `proptest` strategies behind `test-support`. |

`Cargo.toml` points the library root directly at `src/sum_tree.rs`:

```toml
[lib]
path = "src/sum_tree.rs"
```

## What Problem It Solves

Many Zed domains need an ordered sequence with fast range operations:

- text chunks need lookup by byte offset, row/column point, and UTF-16 point;
- buffer fragments need lookup by visible offset, full offset, locator, and
  version-aware offset;
- worktree entries need lookup by path, project entry id, traversal position,
  and counts;
- virtual lists need lookup by item count and rendered height;
- diagnostics need lookup/filtering by anchor ranges;
- folds and display transforms need lookup by buffer and display coordinates.

A plain `Vec` is simple but makes large middle edits and repeated range queries
expensive. A normal `BTreeMap` gives ordering by one key but not arbitrary
summarized coordinates. `SumTree` is the shared engine for the pattern Zed uses
everywhere: ordered leaves plus additive summaries plus search dimensions.

## Core Traits

### `Item`

An item is anything the tree stores:

```rust
pub trait Item: Clone {
    type Summary: Summary;

    fn summary(&self, cx: <Self::Summary as Summary>::Context<'_>) -> Self::Summary;
}
```

The item itself is cloned when paths or leaves are rebuilt. Its summary is what
the tree stores in parent nodes.

Example from `rope`: `Chunk` is an item and its summary is `ChunkSummary`.

### `Summary`

A summary is the additive description of a subtree:

```rust
pub trait Summary: Clone {
    type Context<'a>: Copy;

    fn zero<'a>(cx: Self::Context<'a>) -> Self;
    fn add_summary<'a>(&mut self, summary: &Self, cx: Self::Context<'a>);
}
```

The key requirement is associativity in practice: adding summaries left to right
must produce the same result as summarizing the concatenated items. If this is
wrong, tree search and range summaries will be wrong.

Some summaries need context. For example:

- diagnostics summarize anchors relative to a `BufferSnapshot`;
- text fragments summarize visibility relative to a version;
- most simple summaries use `()` context.

For context-free summaries, implement `ContextLessSummary` instead. The crate
blanket-implements `Summary` for it.

### `Dimension`

A dimension is one way to measure accumulated summaries:

```rust
pub trait Dimension<'a, S: Summary>: Clone {
    fn zero(cx: S::Context<'_>) -> Self;
    fn add_summary(&mut self, summary: &'a S, cx: S::Context<'_>);
}
```

One summary can expose many dimensions. This is the central abstraction.

In `rope`, `ChunkSummary` can be measured as:

- `usize` for byte length;
- `OffsetUtf16` for UTF-16 code units;
- `Point` for row plus UTF-8 byte column;
- `PointUtf16` for row plus UTF-16 column;
- `TextSummary` for all text metrics.

In GPUI lists, `ListItemSummary` can be measured as:

- `Count`;
- `Height`.

### `SeekTarget`

`SeekTarget` compares a caller's desired target against a cursor location in a
chosen dimension:

```rust
pub trait SeekTarget<'a, S: Summary, D: Dimension<'a, S>> {
    fn cmp(&self, cursor_location: &D, cx: S::Context<'_>) -> Ordering;
}
```

Most ordered dimensions get this for free because there is a blanket impl for
`D: Ord`. Custom targets are useful when the search condition is not plain
ordering. For example, worktree path descendant removal and diagnostic range
search use custom comparisons.

### `KeyedItem`

`KeyedItem` is for map-like operations:

```rust
pub trait KeyedItem: Item {
    type Key: for<'a> Dimension<'a, Self::Summary> + Ord;

    fn key(&self) -> Self::Key;
}
```

Once an item has a key, `SumTree` can provide `insert_or_replace`, `remove`,
`edit`, and `get`.

## Tree Shape

`SumTree<T>` is:

```rust
pub struct SumTree<T: Item>(Arc<Node<T>>);
```

Nodes are either internal nodes or leaf nodes:

```rust
pub enum Node<T: Item> {
    Internal {
        height: u8,
        summary: T::Summary,
        child_summaries: ArrayVec<T::Summary, { 2 * TREE_BASE }, u8>,
        child_trees: ArrayVec<SumTree<T>, { 2 * TREE_BASE }, u8>,
    },
    Leaf {
        summary: T::Summary,
        items: ArrayVec<T, { 2 * TREE_BASE }, u8>,
        item_summaries: ArrayVec<T::Summary, { 2 * TREE_BASE }, u8>,
    },
}
```

Important details:

- It is a B+ tree: actual items live only in leaves.
- Internal nodes store child trees and each child's summary.
- Leaves store items and each item's summary.
- Every node stores the total summary of its contents.
- `TREE_BASE` is `6` normally and `2` in tests.
- Node capacity is `2 * TREE_BASE`.
- Nodes with fewer than `TREE_BASE` children/items are considered underflowing.
- `Arc<Node<T>>` makes whole trees cheap to clone.
- Mutations use `Arc::make_mut`, so shared old nodes remain available to
  existing clones while the edited tree rebuilds touched paths.

This copy-on-write behavior is a major reason `SumTree` fits editor snapshots:
new versions can share most structure with old versions.

## Building Trees

Main constructors:

- `SumTree::new(cx)`
- `SumTree::from_summary(summary)`
- `SumTree::from_item(item, cx)`
- `SumTree::from_iter(iter, cx)`
- `SumTree::from_par_iter(iter, cx)`
- `Default`, only when summary context is `()`

`from_iter` batches items into leaf nodes, then repeatedly groups child nodes
into parent nodes until one root remains. `from_par_iter` does the same shape
using `rayon` for indexed parallel iterators.

## Seeking

The core lookup API is:

```rust
pub fn find<D, Target>(
    &self,
    cx: T::Summary::Context<'_>,
    target: &Target,
    bias: Bias,
) -> (D, D, Option<&T>)
```

It returns:

- the start dimension of the found item;
- the end dimension of the found item;
- the item, if any.

`find` descends the tree by checking child summaries. At each level it computes:

```text
child_end = current_position + child_summary projected into D
```

If the target is before `child_end`, it descends into that child. Otherwise it
advances `current_position` by the child's summary and checks the next child.

`Bias` controls exact-boundary behavior:

- `Bias::Left` treats a target exactly at an item end as belonging to the item
  on the left.
- `Bias::Right` treats that same position as belonging to the next item.

This is critical for text cursors, selections, folded regions, and anchors.

There are variants:

- `find_exact`: only returns an item when the target exactly matches the item
  end in the chosen dimension.
- `find_with_prev`: returns the found item plus its previous item.

## Cursors

`Cursor<'a, 'b, T, D>` is for repeated navigation over one tree. It stores:

- the tree;
- a stack of path entries from root to current leaf;
- the current accumulated position in dimension `D`;
- the summary context;
- flags for whether it has been positioned and whether it is at end.

Cursor operations:

- `seek(target, bias)`: reset and seek to a target.
- `seek_forward(target, bias)`: seek forward from the current position.
- `next()` / `prev()`: move by one matching item.
- `item()`: current item.
- `item_summary()`: current item's summary.
- `prev_item()` / `next_item()`: neighbor lookups.
- `start()`: current start position in dimension `D`.
- `end()`: current item end in dimension `D`.
- `slice(end, bias)`: return traversed items as a new `SumTree`.
- `summary(end, bias)`: return an aggregate dimension for traversed items.
- `suffix()`: return the rest of the tree.

`seek_forward`, `slice`, and `summary` all require monotonic forward movement.
They assert if asked to seek backward. This is intentional: callers that need
backward movement should use `seek` or `prev`.

The range operations are efficient because `cursor.rs` uses a `SeekAggregate`.
When a whole subtree lies inside the traversed range, `slice` can append the
subtree clone and `summary` can add the subtree summary. Only partial leaves
need item-by-item handling.

## Filter Cursor

`FilterCursor` wraps a cursor plus a predicate on summaries:

```rust
tree.filter::<_, Count>((), |summary| summary.contains_even)
```

The predicate is applied to subtree summaries first. If a subtree summary says
there cannot be a match, traversal skips that whole subtree. This is how callers
can search for "next item with property X" without scanning every item.

The test summary includes `contains_even`; the random tests use it to verify
filtered forward/backward movement.

## Mutation Model

### Append And Push

`push(item, cx)` creates a one-item leaf and appends it. `extend` and
`par_extend` build a tree from many items and append it.

`append` handles different tree heights:

- if `self` is empty, replace it with `other`;
- if `self` is shorter than `other`, prepend/merge `self` into the left edge of
  `other`;
- otherwise push `other` down the right edge of `self`;
- split nodes that exceed `2 * TREE_BASE`;
- create a new root when a split escapes the old root.

The split point is roughly half the combined child count. This keeps the tree
balanced.

### Copy-On-Write Updates

`update_first` and `update_last` mutate only the edge item, then recompute
summaries on the path back to the root. They use `Arc::make_mut`, so they clone
shared nodes before changing them.

`rope` uses these methods to merge text into the first or last chunk without
rebuilding the whole rope.

### Keyed Edits

For `T: KeyedItem`, `SumTree` supports:

- `insert_or_replace`
- `remove`
- `edit(Vec<Edit<T>>)`
- `get`

`edit` sorts edits by key, walks the old tree once with a cursor, copies
unchanged slices into a new tree, buffers inserted items, skips removed/replaced
items, and appends the suffix. It returns removed old items.

This is the general batch-update pattern you will see in higher layers.

## TreeMap And TreeSet

`TreeMap<K, V>` is a thin ordered map on top of `SumTree<MapEntry<K, V>>`.
Each `MapEntry` summarizes to the latest key in its subtree.

Main APIs:

- `get`
- `insert`
- `insert_or_replace`
- `extend`
- `remove`
- `remove_range`
- `closest`
- `iter`
- `iter_from`
- `retain`
- `insert_tree`

`TreeSet<K>` is `TreeMap<K, ()>`.

The map is useful when Zed wants a cheap-to-clone ordered map with the same
copy-on-write behavior as `SumTree`. It is not a replacement for every
`BTreeMap`; use it when persistence/sharing and cursor-style range operations
matter.

## Common Usage Pattern

To add a new `SumTree` use case, the pattern is:

1. Define the item type.
2. Define a summary type that composes correctly.
3. Implement `Item` for the item.
4. Implement `Summary` or `ContextLessSummary` for the summary.
5. Implement one or more `Dimension`s for the summary.
6. Implement custom `SeekTarget`s only when plain ordering is not enough.
7. Use `find` for one-off lookups or `cursor` for repeated/range operations.

Minimal shape:

```rust
#[derive(Clone)]
struct ItemValue {
    len: usize,
}

#[derive(Clone, Default)]
struct ItemSummary {
    len: usize,
}

impl sum_tree::Item for ItemValue {
    type Summary = ItemSummary;

    fn summary(&self, _: ()) -> ItemSummary {
        ItemSummary { len: self.len }
    }
}

impl sum_tree::ContextLessSummary for ItemSummary {
    fn zero() -> Self {
        Self::default()
    }

    fn add_summary(&mut self, other: &Self) {
        self.len += other.len;
    }
}

impl<'a> sum_tree::Dimension<'a, ItemSummary> for usize {
    fn zero(_: ()) -> Self {
        0
    }

    fn add_summary(&mut self, summary: &'a ItemSummary, _: ()) {
        *self += summary.len;
    }
}
```

Now `SumTree<ItemValue>` can seek by accumulated `usize`.

## Concrete Zed Examples

### `rope`

`Rope` stores `SumTree<Chunk>`. `ChunkSummary` contains `TextSummary`, and the
same tree can be searched by byte offset, UTF-16 offset, `Point`, or
`PointUtf16`.

This is why `Rope::offset_to_point` is a tree lookup plus local chunk conversion
instead of a full scan.

### `text`

`BufferSnapshot` stores:

- `fragments: SumTree<Fragment>`
- `insertions: SumTree<InsertionFragment>`
- `insertion_slices: TreeSet<InsertionSlice>`
- `operations: TreeMap<clock::Lamport, Operation>`

`FragmentSummary` uses context:

```rust
type Context<'a> = &'a Option<clock::Global>;
```

That lets dimensions answer different questions depending on version. For
example, `usize` measures visible length, `FullOffset` measures visible plus
deleted length, and `VersionedFullOffset` can become invalid when a subtree has
mixed visibility relative to the requested version.

### `worktree`

Worktrees store entries by path and id:

- `entries_by_path: SumTree<Entry>`
- `entries_by_id: SumTree<PathEntry>`
- repository metadata in `TreeMap`
- ancestor inode sets in `TreeSet`

`EntrySummary` tracks max path and counts for total entries, non-ignored
entries, files, and non-ignored files. Dimensions can seek by path or traversal
progress.

### GPUI List

The GPUI list element stores `SumTree<ListItem>`. Each item summarizes count,
rendered/unrendered count, height, focus presence, and unknown-height presence.

Dimensions let the list seek by item index or scroll height. That is the same
data-structure idea as text offsets, applied to UI layout.

### Diagnostics

`DiagnosticSet` stores `SumTree<DiagnosticEntry<Anchor>>`. Its summary tracks
range starts/ends, min start, max end, and count. The summary context is a
`BufferSnapshot`, because anchors compare through the buffer.

## Tests

The crate tests three main areas:

- random splice-like editing compared against a `Vec`;
- cursor movement, neighbor lookup, bias behavior, slicing, and summaries;
- keyed edit operations;
- construction from normal and unusual iterators;
- `TreeMap` operations including `closest`, `iter_from`, `insert_tree`,
  `extend`, `retain`, and range removal with custom path descendant targets.

In tests, `TREE_BASE` is `2`, which forces small nodes and frequent splitting or
merging. That makes balancing and cursor bugs show up with small data sets.

The optional `property_test` module provides `proptest` strategies for
generating `SumTree<T>` values.

## Things To Watch For

- Summary composition must be correct. Bad `add_summary` logic corrupts every
  seek, slice, and range summary.
- Dimensions must match their intended ordering. If a dimension is not
  monotonic across the sequence, tree search is not meaningful.
- `seek_forward`, `slice`, and `summary` are forward-only from the cursor's
  current position.
- `Bias` only matters at exact boundaries, but those boundaries are common in
  editor code.
- Context-bearing summaries are powerful but easy to misuse; the same tree can
  produce different effective measurements under different contexts.
- `TreeMap` assumes entries are ordered by key through `KeyedItem`; use
  `TreeMap` APIs rather than appending arbitrary unordered map entries.

## Reading Path

Read in this order:

1. Top of `sum_tree.rs`: `Item`, `Summary`, `Dimension`, `SeekTarget`, `Bias`.
2. `Node` and `SumTree::from_iter` to understand tree shape.
3. `find_iterate` to understand summary-guided lookup.
4. `cursor.rs` `seek_internal`, `SliceSeekAggregate`, and
   `SummarySeekAggregate`.
5. `append`, `push_tree_recursive`, `append_large`, and `merge_into_right` for
   balancing and copy-on-write edits.
6. `KeyedItem` methods and `Edit<T>`.
7. `tree_map.rs` for the map/set wrapper.
8. Tests at the bottom of `sum_tree.rs` to see expected cursor and bias
   behavior in small examples.

After this, revisit `rope`. `Rope::point_to_offset`, `Rope::slice`,
`Cursor::summary`, and `TextSummary` become much easier to read once
`sum_tree`'s dimensions and cursors are familiar.
