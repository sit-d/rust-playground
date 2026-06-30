# tiny

Small Windows Rust experiments that minimize the standard runtime and expose the low-level pieces needed for tiny executables.

The binaries in `src/bin/` are `#![no_std]`, `#![no_main]`, and guarded with `#![cfg(windows)]`. They currently target `x86_64-pc-windows-msvc` and rely on nightly features configured by the workspace `rust-toolchain.toml`.

## Binaries

- `conapi_asm` — default run target; mixes Win32 console output with inline assembly helpers.
- `conapi` — minimal console API entry point.
- `conraw` — console-oriented raw entry point.
- `guiapi` — minimal GUI API entry point.
- `guiraw` — GUI-oriented raw entry point.

## Build

From the workspace root, with Rust/Cargo and the Windows MSVC target installed:

```sh
cargo build -p rust-playground --release --target x86_64-pc-windows-msvc
```

For a single binary:

```sh
cargo build -p rust-playground --bin conapi_asm --release --target x86_64-pc-windows-msvc
```
