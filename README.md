# rust-playground

Try some stuff with Rust.

Starting at the bottom, learning about the build system and Rust language without all the `std::*;`.

## Workspace layout

- `Cargo.toml` defines a one-crate workspace.
- `tiny/` contains the current experiments: small `#![no_std]`, `#![no_main]` Windows binaries that call Win32 APIs or raw syscalls directly.
- `.cargo/config.toml` enables low-level inspection output such as saved temporaries and LLVM IR.

## Build notes

The checked-in experiments are Windows-only (`#![cfg(windows)]`) and use nightly-only Rust features such as `naked_functions`, `lang_items`, and `alloc_error_handler`. The repository pins the toolchain shape in `rust-toolchain.toml`, including the `x86_64-pc-windows-msvc` target.

From a Rust environment with that target installed:

```sh
cargo build --release --target x86_64-pc-windows-msvc
```

To build one binary while iterating:

```sh
cargo build -p rust-playground --bin conapi_asm --release --target x86_64-pc-windows-msvc
```

The default binary for the `tiny` crate is `conapi_asm`; other experiments live under `tiny/src/bin/`.

## Local limitations

This repository intentionally explores unstable and platform-specific pieces of Rust. On non-Windows hosts, or on hosts without Rust/Cargo installed, use source inspection or manifest checks as the safe verification path until a Windows MSVC Rust toolchain is available.
