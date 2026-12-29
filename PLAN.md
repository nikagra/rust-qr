# PLAN.md — rust-qr: QR code generator from scratch

## Goal
A CLI (`qrcode [OPTIONS] <CONTENT>`) that encodes text into a QR code and writes a PNG,
with the entire encoding pipeline implemented by hand (no `qrcode` crate in the main code).

This file is the roadmap and does not change often. The work is a course of 21 short lessons
(25–40 min each). Every lesson has three parts in this order: the Rust you need, the theory behind
the feature (math, QR spec), and one coding task. Each lesson's full text, quick checks and hints
live on the course page; where things stand and what comes next go in PROGRESS.md.

## Ground rules
- Allowed dependencies: `clap`, `anyhow`/`thiserror`, `image` (PNG output only).
- Dev-dependencies for verification: `rqrr` (decoder), optionally `qrcode` as a test oracle.
- Every lesson ends with passing `cargo test`, clean `cargo clippy`, and a git commit.
- Scope: Byte mode, versions 1–10, all four EC levels (L/M/Q/H). Everything else is a later lesson or a stretch goal.
- Reference: ISO/IEC 18004 concepts as explained in Thonky's QR Code Tutorial.
  Spec tables (capacity, block structure, alignment positions) are provided ready to paste.

## Pipeline overview
text → bit stream → codewords → split into blocks
→ Reed–Solomon EC per block → interleave → place in matrix
→ choose mask → write format/version info → render PNG

## Module layout
- main.rs     – CLI only
- lib.rs      – public `encode(text, ec_level) -> Result<QrCode>`
- error.rs    – error type (`thiserror`)
- gf256.rs    – Galois field arithmetic
- rs.rs       – Reed–Solomon encoder
- bits.rs     – BitBuffer
- mode.rs     – encoding modes (Byte only for now)
- version.rs  – version/capacity/block tables, version selection
- blocks.rs   – block splitting and interleaving (or inside rs.rs)
- matrix.rs   – module grid, function patterns, data placement
- mask.rs     – mask patterns, penalty scoring
- format.rs   – format & version info (BCH codes)
- render.rs   – PNG output

---

## Lessons
Times are minutes for Rust / theory / task.

### Lesson 1 — GF(256) arithmetic (10 / 15 / 20)
- Rust: impl blocks, arrays, unit tests.
- Theory: why mod 256 breaks division; bytes as polynomials; 0x11D, α = 2, log/exp tables.
- Task: `Gf256` with add, mul, div, pow.
- Done when: field properties hold in tests (a·b/b = a, a·1 = a, division by zero panics).

### Lesson 2 — Reed–Solomon generator polynomial (8 / 15 / 15)
- Rust: `Vec<u8>` polynomials, reverse iteration, coefficient order.
- Theory: roots α⁰…αⁿ⁻¹, multiplying out ∏(x − αⁱ).
- Task: `generator(gf, n)`.
- Done when: a root-check test passes.

### Lesson 3 — Reed–Solomon encoding (8 / 15 / 17)
- Rust: slices, `to_vec`, `resize`, `enumerate`.
- Theory: polynomial long division; the remainder is the EC codewords.
- Task: `encode(gf, data, n)`.
- Done when: EC codewords match Thonky's HELLO WORLD 1-M example.

### Lesson 4 — Library skeleton and error type (12 / 5 / 18)
- Rust: lib + bin crates, `mod`/`pub`/`pub use`, error enums with `thiserror`, a `Result` alias, `?`, `todo!()`, `iter_mut().enumerate()`.
- Theory: the pipeline; Byte mode counts UTF-8 bytes; capacity per version and level.
- Task: `lib.rs` owns the modules, `error.rs` with a `DataTooLong { len, max }` variant, `encode` stub, clippy fix in `gf256`.
- Done when: `cargo build`, `cargo test`, `cargo clippy` all clean.

### Lesson 5 — BitBuffer (12 / 8 / 20)
- Rust: structs, `&self` vs `&mut self`, shifts and masks, `debug_assert!`.
- Theory: the payload as a bit stream, most-significant bit first.
- Task: `BitBuffer` with `push_bits(value: u32, count: u8)`, `len()`, byte padding, `Vec<u8>` conversion.
- Done when: tests cover several widths and edge cases (0 bits, 32 bits, value too wide).

### Lesson 6 — Modes and EC levels (12 / 8 / 10)
- Rust: enums, `match`, `&str` vs `String` vs `&[u8]`.
- Theory: mode indicator 0100; count field 8 bits (v1–9) or 16 bits (v10+); what L/M/Q/H buy.
- Task: `enum Mode { Byte }`, `enum EcLevel { L, M, Q, H }`, segment header bits.
- Done when: header bits for a known input are correct.

### Lesson 7 — Data codewords and padding (8 / 10 / 15)
- Rust: iterator adapters (`cycle`, `take`), `extend`.
- Theory: terminator (up to 4 zero bits), byte alignment, pad bytes 0xEC/0x11.
- Task: full data codeword sequence for a given capacity.
- Done when: matches a worked example.

### Lesson 8 — Version table and selection (v1–10) (10 / 8 / 17)
- Rust: `const` arrays of structs, `Option`, `iter().find`.
- Theory: codeword budget per version, block groups 1 and 2.
- Task: paste the table, choose the smallest version that fits.
- Done when: tested at capacity boundaries; too long for v10 is an error.

### Lesson 9 — Split into blocks (10 / 8 / 12)
- Rust: slices of uneven length, `Vec<Vec<u8>>`, `split_at`.
- Theory: why long messages use several RS blocks.
- Task: split data codewords per the table, compute EC per block.
- Done when: block contents match a multi-block example.

### Lesson 10 — Interleave and remainder bits (8 / 7 / 15)
- Rust: `zip`, `flat_map`, reading columns across rows.
- Theory: burst errors and interleaving; remainder bits (0 for v1, 7 for v2–6, 0 for v7–10).
- Task: final codeword stream.
- Done when: matches the 5-Q worked example.

### Lesson 11 — Grid, finder and timing patterns (12 / 8 / 15)
- Rust: flat `Vec` with `(row, col)` indexing, `enum Module`, `impl Display`.
- Theory: size 17 + 4·version; finders, separators, timing lines.
- Task: matrix type that tracks function vs data modules.
- Done when: an empty v1 grid prints correctly as text.

### Lesson 12 — Alignment patterns and reserved areas (6 / 10 / 14)
- Rust: nested loops with skips, lookup tables.
- Theory: alignment centres and overlaps; dark module at (4v + 9, 8); format and version areas.
- Task: all function patterns for v2+ and v7+.
- Done when: an empty v7 grid matches the tutorial.

### Lesson 13 — Data placement (12 / 8 / 15)
- Rust: writing an `Iterator`, separating the walk from the write.
- Theory: zigzag from bottom-right, two columns at a time, skipping column 6.
- Task: place the codeword stream.
- Done when: every non-reserved module is filled exactly once.

### Lesson 14 — Mask patterns (8 / 7 / 10)
- Rust: `fn(usize, usize) -> bool`, arrays of functions, closures.
- Theory: the 8 mask conditions, data modules only.
- Task: apply any mask to a matrix.
- Done when: each mask matches its formula on a small grid.

### Lesson 15 — Penalty scoring and best mask (10 / 12 / 18)
- Rust: iterator chains, `windows`, `min_by_key`.
- Theory: the 4 penalty rules (runs, 2×2 blocks, 1:1:3:1:1, dark/light balance).
- Task: score all masks, keep the lowest.
- Done when: scores match published values.

### Lesson 16 — Format and version information (8 / 12 / 15)
- Rust: bit manipulation in small pure functions.
- Theory: BCH(15,5) with 0x537 and XOR 0x5412; BCH(18,6) with 0x1F25 for v7+.
- Task: compute and place both copies.
- Done when: all 32 format strings match the known table.

### Lesson 17 — Render a PNG (12 / 5 / 13)
- Rust: an external crate API, generics in `image`, file I/O, error context.
- Theory: 4-module quiet zone, scale factor.
- Task: PNG output.
- Done when: generated PNGs scan with a phone camera.

### Lesson 18 — The CLI (12 / 3 / 15)
- Rust: `clap` derive, `ValueEnum`, `anyhow` vs `thiserror`.
- Theory: what a useful CLI error looks like.
- Task: `<CONTENT>`, `-o/--output` (default `qrcode.png`), `-s/--scale` (default 10), `-e/--ec-level` (default M).
- Done when: `cargo run -- "hi" -o x.png -s 5 -e H` writes a scannable PNG; `--help` matches README.

### Lesson 19 — Round-trip tests (10 / 3 / 17)
- Rust: integration tests in `tests/`, dev-dependencies, `#[cfg(test)]`.
- Theory: testing against an independent decoder.
- Task: render to a buffer, decode with `rqrr`.
- Done when: round trips pass for every EC level and versions 1–10.

### Lesson 20 — Polish the public API (10 / 0 / 15)
- Rust: tightening visibility, rustdoc and doctests, clippy.
- Task: only `encode` and its types are public; README update.
- Done when: docs build clean, clippy clean.

### Lesson 21 — Versions 11–40 (5 / 10 / 25)
- Rust: growing tables safely.
- Theory: 16-bit count field, more alignment patterns, remainder bits for v14+ (3, 4, 3, 0).
- Task: extend tables and tests.
- Done when: round-trip tests pass up to v40.

## Stretch goals
- Numeric and alphanumeric modes; mixed-segment optimization
- Kanji mode (Shift-JIS detection, 13-bit packing)
- Read content from stdin (`echo "hello" | qrcode`)
- Custom foreground/background colors; SVG output; terminal output mode
- WebAssembly build; benchmarks with `criterion`
- Decoding (much harder; a project of its own)

---

## How a lesson works
1. Open the next lesson on the course page: read the Rust part, then the theory, then answer the quick checks.
2. Do the task. Hints give shapes and signatures, not solutions; ask explicitly for a full solution.
3. Push and say "review lesson N". Claude reviews correctness, idiomatic Rust and tests.
4. After the review, Claude updates PROGRESS.md and writes the next lesson.
