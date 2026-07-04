# Rope Crate

`crates/rope` is Zed's low-level immutable-ish text storage primitive. It stores
large UTF-8 text as a sequence of small chunks inside a `sum_tree::SumTree`, and
it maintains enough per-chunk and per-tree summary data to convert efficiently
between byte offsets, UTF-8 row/column points, and UTF-16 row/column points.

The crate is intentionally small. Its public API is rooted in
`crates/rope/src/rope.rs`, with `Cargo.toml` pointing the library root directly
at that file:

```toml
[lib]
path = "src/rope.rs"
```

`text` re-exports the whole crate with `pub use rope::*`, so most Zed code sees
these types through `text::{Rope, Point, PointUtf16, OffsetUtf16, ...}`.

## Why This Crate Exists

Editor text needs operations that ordinary `String` does poorly:

- Insert, replace, append, and slice without copying the entire file every time.
- Iterate forward and backward over chunks, bytes, characters, and lines.
- Convert between internal byte offsets and line/column coordinates.
- Convert to and from UTF-16 coordinates for LSP and protocol boundaries.
- Clip invalid positions to valid UTF-8 / grapheme / UTF-16 boundaries.
- Summarize arbitrary ranges quickly.

This crate solves those by combining:

- small fixed-capacity leaf chunks, each carrying dense bitmaps for local text
  structure;
- a `SumTree<Chunk>` that stores summaries for whole subtrees;
- generic `sum_tree::Dimension` implementations so the same tree can be searched
  by byte offset, UTF-16 offset, `Point`, `PointUtf16`, or paired dimensions.

## Module Map

| File | Role |
|---|---|
| `rope.rs` | Public crate root. Defines `Rope`, cursors, iterators, summaries, dimensions, and most public APIs. |
| `chunk.rs` | Fixed-size text leaves and local bitmap-based coordinate conversions. |
| `point.rs` | UTF-8 byte-column row/column coordinate type. |
| `point_utf16.rs` | UTF-16 code-unit-column row/column coordinate type. |
| `offset_utf16.rs` | Newtype for absolute UTF-16 code-unit offsets. |
| `unclipped.rs` | Wrapper for positions that may be beyond line ends or inside UTF-16 surrogate pairs. |
| `benches/rope_benchmark.rs` | Criterion benchmarks for push, append, slice, iteration, clipping, coordinate lookup, and cursor creation. |

## Core Data Structure

`Rope` itself is just:

```rust
#[derive(Clone, Default)]
pub struct Rope {
    chunks: SumTree<Chunk>,
}
```

The interesting behavior comes from what `Chunk` summarizes and how `SumTree`
uses those summaries. A `Chunk` stores up to `chunk::MAX_BASE` bytes in a
`heapless::String`. In normal builds, `Bitmap = u128`, so a chunk can hold up to
128 bytes. In tests, `Bitmap = u16`, forcing very small chunks and making chunk
boundary bugs easier to hit.

Each chunk stores four bitmaps aligned to byte offsets:

| Bitmap | Meaning |
|---|---|
| `chars` | Bit is set when that byte starts a UTF-8 code point. |
| `chars_utf16` | Bits count how many UTF-16 code units the text would occupy. Four-byte UTF-8 code points set two UTF-16 unit bits. |
| `newlines` | Bit is set for ASCII `\n`. |
| `tabs` | Bit is set for ASCII tab. |

The design choice is important: the chunk stores text bytes plus precomputed
local structure. Most local queries become bit operations:

- byte offset to row/column: count newline bits before the offset;
- byte offset to UTF-16 offset: count `chars_utf16` bits before the offset;
- row to local byte range: find the Nth newline bit;
- longest row / first row / last row: derive from character and newline masks;
- tab positions: iterate set tab bits and count preceding character bits.

## Summaries

Every `Chunk` implements `sum_tree::Item` and produces a `ChunkSummary`:

```rust
pub struct ChunkSummary {
    text: TextSummary,
}
```

`TextSummary` is the additive summary for a string:

```rust
pub struct TextSummary {
    pub len: usize,
    pub chars: usize,
    pub len_utf16: OffsetUtf16,
    pub lines: Point,
    pub first_line_chars: u32,
    pub last_line_chars: u32,
    pub last_line_len_utf16: u32,
    pub longest_row: u32,
    pub longest_row_chars: u32,
}
```

The central invariant is that summaries compose. Adding the summary of the
right side to the summary of the left side must produce the summary of the
concatenated text. The tricky part is longest-line accounting: the last line of
the left side and first line of the right side may become one line if there is
no newline between them. `TextSummary::add_assign` handles that join before
updating total lengths and final positions.

The `Rope::summary()` method returns the whole-tree summary. `Cursor::summary`
can summarize a range by combining partial edge chunks with a `SumTree` summary
for the middle.

## Dimensions And Tree Search

`sum_tree` can search by any type implementing `Dimension<'a, ChunkSummary>`.
`rope.rs` implements that for:

- `usize` as byte length;
- `OffsetUtf16` as UTF-16 code-unit length;
- `Point` as UTF-8 row/byte-column extent;
- `PointUtf16` as UTF-16 row/code-unit-column extent;
- `TextSummary` as the full text summary;
- `Dimensions<D1, D2>` and `DimensionPair<K, V>` for paired lookups.

That lets the crate perform conversions in a consistent two-step pattern:

1. Ask `SumTree` to find the chunk containing a target in one dimension.
2. Convert the target's overshoot inside that chunk using chunk-local bitmaps.

For example, `offset_to_point` searches by `Dimensions<usize, Point>`:

```rust
let (start, _, item) =
    self.chunks.find::<Dimensions<usize, Point>, _>((), &offset, Bias::Left);
let overshoot = offset - start.0;
start.1 + item.map_or(Point::zero(), |chunk| {
    chunk.as_slice().offset_to_point(overshoot)
})
```

`start.0` is the byte offset at the beginning of the chunk. `start.1` is the
point at the beginning of the chunk. The chunk only needs to compute the local
point for `overshoot`, then the two points are added.

This same shape appears throughout:

- `offset_to_offset_utf16`
- `offset_utf16_to_offset`
- `offset_to_point`
- `offset_to_point_utf16`
- `point_to_point_utf16`
- `point_utf16_to_point`
- `point_to_offset`
- `point_to_offset_utf16`
- `point_utf16_to_offset`
- `point_utf16_to_offset_utf16`

## Coordinate Types

`Point` is row plus UTF-8 byte column:

```rust
pub struct Point {
    pub row: u32,
    pub column: u32,
}
```

`PointUtf16` is row plus UTF-16 code-unit column:

```rust
pub struct PointUtf16 {
    pub row: u32,
    pub column: u32,
}
```

`OffsetUtf16(pub usize)` is an absolute UTF-16 code-unit offset.

The addition behavior for points is not simple vector addition. If the right
side has `row == 0`, columns are added on the same row. If the right side spans
one or more rows, rows are added and the column becomes the right side's final
column. That models text concatenation:

```text
"abc"      summary point = (0, 3)
"\nde"    summary point = (1, 2)
combined  summary point = (1, 2)
```

`Unclipped<T>` marks positions that may not be valid text coordinates. This is
used heavily around UTF-16 because external sources can point inside a surrogate
pair or past a line's end. Public APIs then explicitly decide whether to clip
left or right with `sum_tree::Bias`.

## Chunk Boundary And Clipping Rules

The rope must not split inside UTF-8 code points. `Rope::push`,
`Rope::push_large`, and `push_chunk` adjust split positions until they land on a
character boundary. `ChunkSlice::slice` also checks requested boundaries and
logs/clips invalid boundaries in non-panicking mode.

There are three related concepts:

- `is_char_boundary` / `assert_char_boundary`: validate UTF-8 byte offsets.
- `clip_offset`: clip a byte offset left or right to a valid UTF-8 boundary.
- `clip_point` and UTF-16 clip methods: clip row/column positions to valid
  boundaries, including grapheme boundaries for byte-column points and UTF-16
  surrogate boundaries for UTF-16 points.

`ChunkSlice::clip_point` uses `unicode_segmentation::GraphemeCursor` once a
point is known to be around non-ASCII bytes. This avoids putting the cursor in
the middle of a grapheme cluster.

## Mutation Model

`Rope` supports:

- `push(&str)`
- `push_front(&str)`
- `append(Rope)`
- `replace(Range<usize>, &str)`
- `slice(Range<usize>)`
- `slice_rows(Range<u32>)`

The implementation is conservative. `replace` does not mutate an internal
middle section in place. It builds a new rope:

1. cursor over the old rope from offset 0;
2. append prefix slice up to `range.start`;
3. seek past `range.end`;
4. push inserted text;
5. append suffix.

`slice` uses the same cursor machinery. The cursor can cheaply take whole
middle subtrees and only materialize partial chunks at the edges.

`append` has a small optimization: if either adjacent edge chunk is underfull,
it pushes the first chunk of the appended rope through `push_chunk`, allowing
the boundary chunks to merge before appending the rest of the tree.

`push_large` pre-splits large text into chunk-sized `&str` slices and uses
`SumTree::par_extend` above a threshold. That is the one place the crate uses
`rayon`; it is for building lots of chunk summaries while loading large text.

## Iteration APIs

The crate exposes several ways to walk text without flattening it:

- `chunks()` / `chunks_in_range()`
- `reversed_chunks_in_range()`
- `bytes_in_range()` / `reversed_bytes_in_range()`
- `chars()` / `chars_at()` / `reversed_chars_at()`
- `Chunks::lines()`
- `Chunks::next_line()` / `prev_line()`
- `ChunkWithBitmaps` via `peek_with_bitmaps()`

`Chunks` is a cursor-like iterator over string slices. It maintains a
`sum_tree::Cursor`, a byte range, a current offset, and direction. `peek()` gives
the current visible slice; `next()` advances to the next chunk boundary.

`Bytes` also implements `io::Read`, which lets callers stream rope content into
APIs that expect a reader.

`ChunkBitmaps` exposes the current string slice together with shifted character,
tab, and newline bitmaps. This is useful for rendering or layout code that wants
both text and structural hints without recomputing them.

## Public Text Queries

Besides conversions and iteration, `Rope` has convenience APIs:

- `len`, `is_empty`, `max_point`, `max_point_utf16`
- `starts_with`, `ends_with`
- `line_len`
- `floor_char_boundary`, `ceil_char_boundary`
- `Display` and `Debug`

`Display` concatenates chunks as plain text. `Debug` formats chunks while
preserving normal escaped string debug output.

## Performance Shape

The intended performance model is:

- Local chunk work is bounded by 128 bytes in normal builds.
- Whole-document lookup is tree search over `SumTree`, not a linear scan.
- Range operations pay for partial edge chunks plus summarized middle subtrees.
- Loading large text can build chunks in parallel.
- Small chunks in tests exercise multi-chunk behavior even for tiny strings.

Benchmarks cover:

- pushing text;
- appending ropes;
- slicing ranges;
- byte iteration;
- char iteration;
- clipping points;
- point-to-offset lookup;
- cursor creation;
- repeated append patterns in both directions.

## Test Strategy

The tests compare rope behavior against plain `String` behavior with random
Unicode input. The main randomized rope test repeatedly:

- chooses random valid replacement ranges;
- applies the edit to both `String` and `Rope`;
- checks flattened text;
- checks chunk, byte, reverse chunk, line movement, and range summaries;
- verifies every character boundary conversion among byte offsets, `Point`,
  `PointUtf16`, and `OffsetUtf16`;
- verifies UTF-16 clipping does not panic and clips monotonically;
- checks longest-row and line-length summaries.

`chunk.rs` has separate randomized tests for chunk construction, slicing,
append/prepend of `ChunkSlice`, and the bit-level `nth_set_bit` helper.

There are also targeted regression tests. For example,
`test_point_utf16_to_offset_clips_to_correct_absolute_offset` verifies clipping
on a non-zero row returns the absolute byte offset, not a line-relative offset.

## How It Fits Into Zed

`rope` is below UI, project, language, and LSP code. It has no GPUI dependency
in production. The `text` crate stores both visible and deleted text as `Rope`
inside `BufferSnapshot`, and it re-exports rope's public types. Higher layers
then build on these primitives:

- `text` uses `Rope` for CRDT buffer snapshots, edits, anchors, undo history,
  and deleted text.
- `language` and syntax highlighting operate over `Rope`.
- `multi_buffer` composes text dimensions over excerpts and forwards many
  coordinate conversions.
- `project` and LSP code depend on `PointUtf16`, `OffsetUtf16`, and
  `Unclipped<PointUtf16>` because LSP uses UTF-16 coordinates.
- `fs` saves `Rope` content.
- diffing, search, editor rendering, inlays, diagnostics, and AI-related UI all
  depend on the text model built above this crate.

The crate's boundary is therefore clean: `rope` knows about text storage and
coordinate math, but not buffers, edits, anchors, files, language servers, or
UI.

## Reading Path

To learn the implementation, read in this order:

1. `point.rs`, `point_utf16.rs`, and `offset_utf16.rs` for coordinate semantics.
2. `chunk.rs` through `Chunk::new`, `ChunkSlice::text_summary`, and local
   conversion methods.
3. `rope.rs` `TextSummary` and the `Dimension` impls to understand additive
   summaries.
4. `Rope` conversion methods to see tree search plus chunk-local overshoot.
5. `Cursor`, `Chunks`, `Bytes`, and `Lines` for range and iteration behavior.
6. The randomized tests at the bottom of `rope.rs` and `chunk.rs` to see the
   invariants the crate considers important.

The main mental model to keep: a `Rope` is a summed tree of tiny UTF-8 chunks.
Each chunk knows enough about its bytes to answer local questions fast; the tree
knows enough about accumulated summaries to route global questions to the right
chunk.
