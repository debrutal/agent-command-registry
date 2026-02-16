# Rust-Specific SDLC Commands

This directory contains SDLC command templates specifically optimized for **Rust** development. While following the same core philosophy as the general commands, these are tailored to the Rust ecosystem.

## Overview

As rust provides very good tooling for verifications (borrow-checker, mutability as part of the syntax, clippy, etc.) this enables harnessing the agents very easy.
 
## Included Commands

- **Invention & Planning**: `invent`, `invent_from_README`, `plan`
- **Execution**: `scaffold`, `implement`, `bug`
- **Verification**: `review`, `audit`, `performance-analysis`
- **Lifecycle**: `release`

## Usage

These commands are invoked via the Gemini CLI using the `rust` prefix:
```bash
/rust:<command_name>
```

## Rust Tailoring

- **`implement`**: Automatically uses `cargo test` and `cargo check` for verification.
- **`review`**: Focuses on idiomatic Rust patterns, borrow checker efficiency, and error handling.
- **`performance-analysis`**: Leverages tools like `cargo flamegraph` or similar profiling integration.
