# termfold

![termfold](assets/social-card.png)

A Rust library for terminal programs on Linux: it reads keys and mouse events, switches the terminal to raw mode and writes ANSI escape codes.

## Status

Research preview, version 0.1.0. The API is not stable and the crate is not on crates.io (`publish = false`). Linux only. It is a supported subset, not a drop-in replacement for crossterm or ratatui. `#![forbid(unsafe_code)]` is set in `src/lib.rs`.

[![CI](https://github.com/webfold-ai/termfold/actions/workflows/ci.yml/badge.svg)](https://github.com/webfold-ai/termfold/actions/workflows/ci.yml)

## What it does

You can parse the bytes a terminal sends into key and mouse events, put the terminal in raw mode, read events, and write cursor, colour and screen-control sequences. A compatibility module exposes selected items under crossterm-style paths (`crossterm::{terminal, event, cursor, style}`). The crate also re-exports the text-layout types `Box` and `Ruler` from [`ruler`](https://github.com/webfold-ai/ruler).

## Capabilities

| Feature | Status | Notes |
|---|---|---|
| Raw mode (`enable_raw_mode`, `TerminalGuard`) | Works on Linux | Shells out to `stty -F /dev/tty` (GNU coreutils). Not supported on BSD or macOS. |
| Terminal size (`size`) | Works on Linux | `stty size`. Falls back to 80x24 if the output cannot be parsed. |
| Blocking read (`read`) | Works | Reads one key or escape sequence from `/dev/stdin`. |
| Non-blocking poll (`poll`) | Best effort | Spawns a thread that cannot be cancelled; it stays alive until input arrives. |
| Key parsing (`parse_event`) | Works, fuzzed | Single keys, CSI (arrows, Home/End, function and editing keys), Alt-prefixed keys. Unrecognised sequences become `KeyCode::Esc`. |
| Mouse parsing and capture | Works | SGR 1006 reports. Coordinates are 0-based and clamped to `u16`. |
| `Event::Resize` | Not produced | The variant exists, but nothing in the crate emits it. |
| ANSI escape writers | Works | Cursor movement and visibility, alternate screen, clear, 0-255 colour, bold, flush. They write to stdout. |
| `crossterm` module | Path shim | Re-exports `terminal` items under `crossterm::{terminal, event, cursor, style}`. No `execute!` or `queue!`, no command types, no `MouseEvent` or `KeyEventKind`. `enable_raw_mode` returns a guard rather than `()`. |
| `Box`, `Ruler` | Re-export | From `ruler`, pinned in `Cargo.toml`. |
| Windows, macOS | Not supported | Linux only. |
| Image output, ratatui adapters | Not compiled | See "Experimental source (not compiled)". |


## Quick start

Parsing needs no terminal, so this runs anywhere. It is compiled and run as a doc test by
`cargo test`.

```rust
use termfold::terminal::{parse_event, Event, KeyCode, KeyModifiers};

// An Up-arrow key press as the terminal sends it: ESC [ A.
match parse_event(b"\x1b[A") {
    Event::Key(key) => {
        assert_eq!(key.code, KeyCode::Up);
        assert_eq!(key.modifiers, KeyModifiers::NONE);
    }
    other => panic!("unexpected event: {other:?}"),
}
```

A minimal interactive loop (needs a Linux terminal and GNU `stty`; compiled but not run by the doc
test):

```rust,no_run
use termfold::terminal::{enable_raw_mode, read, Event, KeyCode};

fn main() -> std::io::Result<()> {
    let _guard = enable_raw_mode()?; // restores the terminal settings on drop
    loop {
        if let Event::Key(key) = read()? {
            if key.code == KeyCode::Char('q') {
                return Ok(());
            }
        }
    }
}
```

## Modules

| Module | Contents |
|---|---|
| `terminal` | The items in the table above |
| `crossterm` | Path shim over `terminal` |
| crate root | `Box` and `Ruler` from `ruler`, pinned to `ruler` rev `a37d96c` |

## Dependencies

- `ruler` (git, pinned by `rev`): the layout kernel. Its own dependency list is outside this
  repository.
- `bitflags` 2 (crates.io): `KeyModifiers`.

`cargo deny` allows only MIT, Apache-2.0 and Unicode-3.0 licences, crates.io, and the single git
source above (`deny.toml`).

## Build and test

```bash
cargo build --locked
cargo test --locked
```

The checks CI runs, on Rust 1.88.0 (the `rust-version` in `Cargo.toml`), are listed in
[CONTRIBUTING.md](CONTRIBUTING.md). The test suite has 8 unit tests in `src/terminal.rs` and 3
regression tests in `tests/parse_robustness.rs`. The regression tests cover integer overflow on
long digit runs and clamping of huge mouse coordinates.

## Fuzzing

`fuzz/` contains one libFuzzer target, `fuzz_parse_event`, which feeds arbitrary bytes to
`terminal::parse_event`. CI runs it for three minutes on each pull request that touches the code, and
for longer on a daily schedule. Build it locally with `cargo check --manifest-path fuzz/Cargo.toml`.
Running it needs nightly and `cargo-fuzz`.

## Scope and non-goals

### Platform and behaviour

- `enable_raw_mode`, `size` and the mouse-capture helpers rely on `stty -F /dev/tty` (GNU coreutils
  syntax). This is **tested on Linux only**. BSD and macOS `stty` use different options and are not
  supported by the current code.
- `read()` opens `/dev/stdin` on every call and reads one escape sequence.
- `poll()` starts a thread that reads stdin. The source notes that the thread cannot be cancelled
  and stays alive until input arrives, and the byte it reads is consumed. Treat it as best-effort.
- `parse_event` decodes single-key, CSI (arrows, Home/End, function and editing keys), Alt-prefixed
  keys, and SGR mouse reports. It is `pub` so that tests and fuzzing can reach it. Unrecognised
  sequences become `KeyCode::Esc`.

Not compiled, kept for reference: `src/image.rs`, `src/image/graphics.rs` (half-block, kitty and sixel image output) and `src/ratatui_compat.rs` (ratatui adapters). They need a `tui` module that is not in this repository, so they are not available features. Windows and macOS are not supported.

## Licence

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.

## Attribution

The crossterm-style paths follow the public API of [crossterm](https://github.com/crossterm-rs/crossterm). The only dependencies are `ruler` and `bitflags`. Contributors are listed in [CONTRIBUTORS.md](CONTRIBUTORS.md); see also [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Security contact

Report vulnerabilities privately through GitHub security advisories. See [SECURITY.md](SECURITY.md). Do not open a public issue.
