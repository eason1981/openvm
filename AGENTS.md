# AGENTS.md

## Quick Reference

- **Build:** `cargo build --profile fast -p <crate>`
- **Test:** `cargo nextest run --cargo-profile=fast -p <crate>`
- **Single test:** `cargo nextest run --cargo-profile=fast -p <crate> -- test_name`
- **Format:** `cargo +nightly fmt --all`
- **Lint:** `cargo clippy -p openvm-circuit --all-targets --tests -- -D warnings`

## Build & Test Commands

### Rust Toolchain
- Stable: Rust 1.90.0 (in `rust-toolchain.toml`)
- Nightly only for formatting & guest programs: `nightly-2025-08-02` (with `rust-src` component)

### Building
```bash
cargo build -p <crate>                          # debug
cargo build --profile fast -p <crate>           # optimized dev (opt-level=1)
cargo build --release -p <crate>                # release
```

### Testing
Tests use [cargo-nextest](https://nexte.st/). Install with `cargo install cargo-nextest`.

```bash
# Run tests for specific crate
cargo nextest run --cargo-profile=fast -p openvm-circuit

# Single test
cargo nextest run --cargo-profile=fast -p openvm-circuit -- test_name

# Integration tests (requires nightly rust-src)
rustup component add rust-src --toolchain nightly-2025-08-02
cd extensions/rv32im/tests && cargo nextest run --cargo-profile=fast --profile=heavy

# Fallback if nextest not installed
cargo test -p openvm-circuit
```

### Environment Variables
- `OPENVM_FAST_TEST=1`: Reduces test sizes
- `OPENVM_SKIP_DEBUG=1`: Skips debug constraint checking (faster)

## Code Style Guidelines

### Import Organization
Follow `rustfmt.toml` (`imports_granularity = "Crate"`, `group_imports = "StdExternalCrate"`):

```rust
// std first
use std::{borrow::Borrow, collections::HashMap, sync::Arc};
// external (alphabetical)
use openvm_circuit::arch::*;
use openvm_instructions::riscv::*;
// local
use crate::{arch::MemoryConfig, system::memory::online::GuestMemory};
```

### Naming Conventions
- **Structs:** PascalCase (`VmExecutor`, `MemoryController`)
- **Functions:** snake_case (`execute_from_state`)
- **Constants:** SCREAMING_SNAKE_CASE (`RV32_CELL_BITS`)
- **Generic params:** `F` (field), `SC` (StarkGenericConfig), `AB` (AirBuilder), `const N: usize`
- **Prefixes:** `Rv32*` (RISC-V), `Poseidon2*` (hash), `Memory*` (memory)

### Error Handling
- `eyre::Result<T>` for application code
- `thiserror::Error` for library error types
- Pattern: `some_operation().context("Failed to do operation")?`

### Attributes
- Feature gating: `#[cfg(feature = "cuda")]`, `#[cfg(any(test, feature = "test-utils"))]`
- Derives: `#[derive(Clone, Debug, Default)]`, `#[derive(Chip)]`, `#[derive(Getters, MutGetters)]`
- Hot paths: `#[inline(always)]`

### Field Initialization
Use `derive_new::new` for simple structs:
```rust
#[derive(Clone, Debug, derive_new::new)]
pub struct FooBar { pub bus: Bus, pub offset: usize }
```
Builder pattern for config: `with_public_values()`, `with_max_segment_len()`

### Testing Patterns
```rust
#[test]
fn test_example() -> Result<()> {
    let config = test_rv32im_config();
    let elf = build_example_program_at_path(get_programs_dir!(), "program_name")?;
    let exe = VmExe::from_elf(elf, transpiler)?;
    air_test(Rv32ImBuilder, config, exe);
    Ok(())
}
```

## Architecture

### Key Crates
- `crates/vm` (`openvm-circuit`): VM framework, system chips
- `crates/sdk` (`openvm-sdk`): SDK, proof aggregation
- `crates/cli` (`cargo-openvm`): CLI for compile/execute/prove

### Extension Pattern
Each extension has 4 components: `circuit`, `transpiler`, `guest`, `tests`. Implements three traits:
1. `VmExecutionExtension` - runtime executors
2. `VmCircuitExtension` - AIR constraints
3. `VmProverExtension` - trace generation

### Chip Architecture
Adapter + Core pattern: `AdapterAir` (system interactions) + `CoreAir` (arithmetic). Combined via `VmAirWrapper<AdapterAir, CoreAir>`.

### Three Execution Modes
1. `Executor<F>` - pure execution, returns final state
2. `MeteredExecutor<F>` - tracks per-chip trace heights
3. `PreflightExecutor<F, RA>` - generates execution records

### Guest Programs
Use `#![no_main]` / `#![no_std]` with `openvm::entry!(main)`. Compiled to RISC-V ELF, then transpiled.

## CUDA/GPU Support
Behind `cuda` feature flag. Use `#[cfg(not(feature = "cuda"))]` for non-CUDA code.
