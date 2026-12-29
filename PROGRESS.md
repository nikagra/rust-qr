# PROGRESS.md

Roadmap: PLAN.md (21 lessons). This file tracks where things stand. Newest entry on top.

## Current state
- **Next:** Lesson 4, library skeleton (`lib.rs`) and error type.
- **Done:** Lessons 1–3 (GF(256), Reed–Solomon generator, Reed–Solomon `encode`).
- **Repo:** 8 tests pass, including Thonky's HELLO WORLD 1-M EC codewords.
  Dead-code warnings and one clippy warning (`needless_range_loop` in `Gf256::build_tables`)
  remain until Lesson 4.

## Decisions
- Encoder first: GF/RS before anything else, the library skeleton right after RS encode,
  the CLI near the end.
- Byte mode only; Kanji, numeric and alphanumeric modes are stretch goals.
- BitBuffer is its own lesson, before data encoding.
- Versions 1–10 first; 11–40 is the last lesson.
- `--ec-level` is added together with the other CLI flags (Lesson 18).
- `rqrr` round-trip tests are the final verification (Lesson 19).
- Spec tables are provided ready to paste; the lesson's work is the code that reads them.
- Modules are created by the lesson that needs them, not as empty stubs up front.
- The error enum starts with one variant (`DataTooLong`); new variants come with the lesson that needs them.
- `Gf256` is a struct holding runtime-built log/exp tables, passed by `&Gf256`.
  The `Gf(u8)` newtype with operator traits is an optional refactor, not required.
- Polynomials are stored highest degree first (`generator(2)` is `[1, 3, 2]`, i.e. x² + 3x + 2),
  matching the order of the data codewords.

## Open questions / review points
- `main.rs` still prints a placeholder and declares the modules; Lesson 4 moves them to `lib.rs`.

## Log
### 2026-10-16
- Done: RS `encode` by polynomial division; generator switched to highest degree first.
  Tests: a hand-worked `[5, 9]` → `[0, 12]` case and HELLO WORLD 1-M.

### 2026-10-15
- Done: GF(256) module (add/mul/div/pow, tests), RS generator with a root-check test.
