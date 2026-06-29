# Locator

`crates/text/src/locator.rs` defines `Locator`, a sortable identifier for text
fragments.

It is not a cursor position like "row 3, column 10". It is an ordering label.
Zed uses it to decide which text fragment comes before another text fragment
without renumbering every fragment after each edit.

In `crates/text/src/text.rs`, every `Fragment` has a `Locator`:

```rust
struct Fragment {
    id: Locator,
    // ...
}
```

So the simple mental model is:

```text
Fragment A  id = [100]
Fragment B  id = [200]
Fragment C  id = [300]
```

If a new fragment is inserted between A and B, it can get an ID like `[150]`.
No existing IDs need to change.

## Core Type

```rust
pub struct Locator(SmallVec<[u64; 2]>);
```

A `Locator` is a small list of `u64` numbers.

Examples:

```text
[0]
[100]
[100, 50]
[100, 50, 20]
[u64::MAX]
```

Rust derives `Ord`, so locators are compared lexicographically, like dictionary
order:

```rust
fn compare(lhs: &[u64], rhs: &[u64]) -> Ordering {
    for (left, right) in lhs.iter().zip(rhs) {
        match left.cmp(right) {
            Ordering::Equal => continue,
            ordering => return ordering,
        }
    }

    lhs.len().cmp(&rhs.len())
}
```

```text
[10]    < [20]
[10]    < [10, 5]
[10, 5] < [10, 6]
[10, 5] < [11]
```

`SmallVec<[u64; 2]>` means most locators can store up to two numbers inline
without a heap allocation. That matters because this type is copied through
fragment summaries and edit operations.

## Min And Max

`Locator::min()` and `Locator::max()` create sentinel bounds:

```text
Locator::min() = [u64::MIN]
Locator::max() = [u64::MAX]
```

They represent the absolute beginning and absolute end of the ordering space.

The first real item should be created with:

```rust
Locator::between(&Locator::min(), &Locator::max())
```

That leaves room to insert items before and after it later.

## The Important Function: `between`

```rust
pub fn between(lhs: &Self, rhs: &Self) -> Self
```

This returns a new locator where:

```text
lhs < new_locator < rhs
```

That is the main purpose of the module.

Simplified idea:

```text
between([0], [100])  => [50]
between([50], [100]) => [75]
between([75], [100]) => [87]
```

The real code does not choose the exact midpoint:

```rust
let mid = lhs + ((rhs.saturating_sub(lhs)) >> 48);
```

The `>> 48` shift intentionally chooses a value close to the left side. This is
tuned for a common editor pattern: repeated forward insertion while typing.

For example, inserting repeatedly between `[10]` and `[11]` produces locators
like:

```text
[10]
[10, 65535]
[10, 131070]
[10, 196605]
[11]
```

The right boundary stays fixed, while each new locator becomes the next left
boundary. The second number grows by roughly `65535` each time, leaving about
`2^48` sequential inserts at that depth before another level is needed.

If `between` chose the exact midpoint instead, repeated forward insertion would
keep halving the remaining space:

```text
[10]
[10, MAX / 2]
[10, 3MAX / 4]
[10, 7MAX / 8]
[11]
```

That burns roughly one bit of space per insert, so a `u64` level would be
exhausted after about 64 forward inserts. The left-biased step keeps IDs shallow
for normal typing.

## What Happens When There Is No Room?

If two locators are too close at the current level, `between` extends the list.

Example:

```text
lhs = [10]
rhs = [11]
```

There is no integer between 10 and 11, so the new locator can go one level
deeper:

```text
between([10], [11]) => [10, something]
```

This works because of lexicographic ordering:

```text
[10] < [10, 50] < [11]
```

This is similar to outline numbering:

```text
1
1.1
1.2
2
```

If there is no room between `1` and `2`, create a value under `1`.

## Why Missing Parts Become Min Or Max

The code builds infinite iterators:

```rust
let lhs = lhs.0.iter().copied().chain(iter::repeat(u64::MIN));
let rhs = rhs.0.iter().copied().chain(iter::repeat(u64::MAX));
```

If one locator is shorter than the other, the code pretends missing left-side
parts are `u64::MIN` and missing right-side parts are `u64::MAX`.

Example:

```text
lhs = [10]
rhs = [10, 5]
```

The loop can compare them as if they were:

```text
lhs = [10, 0, 0, 0, ...]
rhs = [10, 5, MAX, MAX, ...]
```

That makes it possible to keep searching deeper until there is space for a
locator between the two inputs.

## How Text Uses Locators

When a buffer is first created, the base text is split into chunks. Each chunk
gets a locator:

```rust
let fragment_id = Locator::between(&prev_locator, &Locator::max());
```

That creates an ordered fragment sequence:

```text
min < fragment1 < fragment2 < fragment3 < max
```

When new text is inserted, new fragments get IDs between the last newly-built
fragment and the next old fragment:

```rust
id: Locator::between(&new_fragments.summary().max_id, next_fragment_id)
```

This lets the buffer rebuild the fragment sequence while preserving stable
ordering.

## Why `FragmentSummary` Stores `max_id`

`FragmentSummary` keeps the greatest locator in a subtree:

```rust
struct FragmentSummary {
    text: FragmentTextSummary,
    max_id: Locator,
    // ...
}
```

The sum tree can then quickly answer:

```text
what is the last fragment ID in this subtree?
```

That is why insertion code can use:

```rust
new_fragments.summary().max_id
```

It gets the current last locator without scanning all fragments.

## Clone And Assign

`Locator` has a manual `Clone` implementation:

```rust
SmallVec::from_slice(&self.0)
```

The file comment says this avoids overhead in `SmallVec`'s normal clone path.
Since each part is a `u64`, copying from a slice is cheap.

`assign` updates an existing locator in place:

```rust
pub fn assign(&mut self, other: &Self) {
    self.0.resize(other.0.len(), 0);
    self.0.copy_from_slice(&other.0);
}
```

This avoids replacing the whole `SmallVec` when summaries are accumulated.

## Sum Tree Traits

`Locator` implements:

```rust
sum_tree::Item
sum_tree::KeyedItem
sum_tree::ContextLessSummary
```

In plain words:

- `Item`: a locator can summarize itself.
- `KeyedItem`: a locator can be searched or sorted by itself.
- `ContextLessSummary`: combining summaries keeps the latest locator.

This fits the larger pattern in `text.rs`, where fragment summaries keep the
maximum locator for a tree range.

## Tests

The tests protect both correctness and shape.

`test_locators` randomly creates two different locators, orders them, calls
`between`, and verifies:

```text
lhs < middle < rhs
```

That is the core correctness rule.

`test_sequential_forward_append_stays_at_depth_1` simulates 100,000 appends:

```text
between(prev, max)
between(prev, max)
between(prev, max)
```

It asserts every locator stays length 1. This protects initial buffer building
and normal append-heavy editing.

`test_typing_at_cursor_stays_at_depth_2` simulates a common editing pattern:

```text
split one fragment
then keep typing at that split point
```

It expects locators to stay length 2, not grow deeper and deeper. This protects
the performance behavior of the `>> 48` strategy.

## Main Takeaway

`Locator` is a fractional ordering key for text fragments.

It lets Zed insert new fragments between existing fragments without renumbering
the whole buffer. If there is room at the current level, it uses that room. If
there is not, it adds another number and goes one level deeper.

The most important line is:

```rust
let mid = lhs + ((rhs.saturating_sub(lhs)) >> 48);
```

That line controls how IDs are spaced. It is tuned for normal editor behavior:
repeated forward typing.
