# Fragment

`Fragment` is the buffer's timeline-aware piece table entry.

A fragment says:

> This byte range was inserted by edit X, starts at offset Y within that inserted text, has length Z, and is currently either visible or deleted.

The actual characters live in ropes, while the fragment tree explains which pieces are visible, deleted, ordered, undoable, and anchorable.

## Where fragments fit

`BufferSnapshot` stores text with three related structures:

```rust
visible_text: Rope,
deleted_text: Rope,
fragments: SumTree<Fragment>,
```

- `visible_text` is the current text.
- `deleted_text` keeps removed text around for undo/history.
- `fragments` describes how inserted/deleted pieces are ordered and versioned.

## `Fragment`

```rust
struct Fragment {
    id: Locator,
    timestamp: clock::Lamport,
    insertion_offset: u32,
    len: u32,
    visible: bool,
    deletions: SmallVec<[clock::Lamport; 2]>,
    max_undos: clock::Global,
}
```

### `id: Locator`

The fragment's order key in the document.

Fragments are stored in a `SumTree<Fragment>` ordered by `id`. `Locator` is not a normal integer index. It is a fractional/order-preserving identifier, so Zed can insert new fragments between existing fragments without renumbering the whole tree.

### `timestamp: Lamport`

Identifies the edit that originally inserted this text.

This matters for collaboration and anchors:

- every insertion has a unique Lamport timestamp
- anchors refer to text by insertion timestamp + offset
- concurrent edits can be ordered deterministically

### `insertion_offset: u32`

Offset into the original insertion operation.

Example: one edit inserts `"hello world"`. Later, that insertion may be split into fragments:

```text
"hello"  offset 0
" "      offset 5
"world"  offset 6
```

All fragments still have the same `timestamp`, but different `insertion_offset`s. This is why anchors can survive splitting.

### `len: u32`

Length of this fragment in bytes.

Fragments are byte-based, but the edit code splits only on valid UTF-8 boundaries.

### `visible: bool`

Whether this fragment currently contributes to `visible_text`.

If `visible == false`, the text is not destroyed. It is represented in `deleted_text`, so undo/redo and historical versions can still access it.

### `deletions`

The edit timestamps that deleted this fragment.

A fragment is visible only when:

```rust
!undos.is_undone(self.timestamp)
    && self.deletions.iter().all(|d| undos.is_undone(*d))
```

Meaning:

- the insertion itself has not been undone
- every deletion affecting it has been undone

Deletion records metadata; it does not erase the fragment.

### `max_undos`

Tracks undo operations that affected this fragment.

This helps summaries answer whether a subtree may have changed visibility since a version.

## Visibility methods

```rust
fn is_visible(&self, undos: &UndoMap) -> bool
```

Answers: is this fragment visible now?

```rust
fn was_visible(&self, version: &clock::Global, undos: &UndoMap) -> bool
```

Answers: was this fragment visible at a previous version?

These power undo/redo, diffs, `edits_since`, and remote edit application.

## `FragmentSummary`

```rust
struct FragmentSummary {
    text: FragmentTextSummary,
    max_id: Locator,
    max_version: clock::Global,
    min_insertion_version: clock::Global,
    max_insertion_version: clock::Global,
}
```

Fragments live in a `SumTree`, so each subtree stores a summary. This lets the code skip large parts of the tree.

### `text`

```rust
struct FragmentTextSummary {
    visible: usize,
    deleted: usize,
}
```

For a subtree, this stores visible bytes and deleted bytes. This makes offset lookup fast.

### `max_id`

The greatest `Locator` in the subtree. Used when seeking by fragment order.

### `max_version`

The latest relevant timestamp in the subtree:

- insertion timestamp
- deletion timestamps
- undo timestamps

Used to ask whether a subtree contains anything changed since a version.

### `min_insertion_version` / `max_insertion_version`

Help resolve historical offsets and concurrent edits, especially when applying remote edits against an older version.

## `InsertionFragment`

```rust
struct InsertionFragment {
    timestamp: clock::Lamport,
    split_offset: u32,
    fragment_id: Locator,
}
```

This is an index from:

```text
(timestamp, insertion offset)
```

to:

```text
fragment id
```

It supports anchors.

An `Anchor` stores:

```rust
timestamp
offset
bias
buffer_id
```

To resolve an anchor, Zed asks: which current fragment contains the text inserted by this timestamp at this offset?

That lookup goes through `insertions: SumTree<InsertionFragment>`.

## What happens during an edit?

For a replacement like changing `world` to `Zed` in `hello world`, the fragment algorithm roughly:

1. Reuses unchanged fragments before the edit.
2. Splits a fragment if the edit starts or ends in the middle.
3. Inserts new fragments for `"Zed"`.
4. Marks the removed `"world"` fragment as `visible = false`.
5. Records the deletion timestamp in `deletions`.
6. Rebuilds `fragments`, `visible_text`, `deleted_text`, and insertion indexes.

The old text is not erased. It becomes an invisible/deleted fragment.

## Why not just mutate the rope?

Because Zed needs more than current text.

Fragments enable:

- stable anchors
- undo/redo
- collaborative editing
- historical snapshot queries
- diffing between versions
- deterministic concurrent edit resolution
- efficient offset lookup through `SumTree`

A plain rope is good for storing text, but not enough for this metadata-heavy editing model.

## Analogy

Think of the buffer like a film editor timeline.

- `visible_text` is the current final movie.
- `deleted_text` is cut footage.
- `Fragment` is a clip on the timeline.
- `timestamp` says when the clip was created.
- `deletions` says which cuts removed it.
- `Locator` says where the clip sits in the timeline.
- `Anchor` points to original footage, not just current screen position.

So even if the timeline is split, deleted, restored, or edited concurrently, Zed can still find the right text.
