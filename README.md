# rsemu-cpu-riscv

[![CI](https://github.com/rsemu/rsemu-cpu-riscv/actions/workflows/ci.yml/badge.svg)](https://github.com/rsemu/rsemu-cpu-riscv/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/rsemu-cpu-riscv.svg)](https://crates.io/crates/rsemu-cpu-riscv)
[![docs.rs](https://img.shields.io/docsrs/rsemu-cpu-riscv)](https://docs.rs/rsemu-cpu-riscv)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

RISC-V CPU core for the rsemu emulator.

Part of [rsemu](https://github.com/rsemu/rsemu), a multiplatform emulator in
pure Rust built bottom-up on a generic framework. rsemu is split into one
crate per family (CPU cores, device families, buses, host frontends), each in
its own repository under [github.com/rsemu](https://github.com/rsemu), so a
program can depend on exactly the parts it runs. `rsemu` itself is the CLI and
browser frontend over all of them.

## Using it

Add these dependencies to `Cargo.toml`.

```toml
[dependencies]
rsemu-core = "0.2"
rsemu-cpu-riscv = { version = "0.2", features = ["cpu-riscv"] }
```

Put this in `src/main.rs` and run `cargo run` to check the registered classes.

```rust
use rsemu_core::machine::Catalog;

fn main() -> rsemu_core::Result<()> {
    let mut catalog = Catalog::new();
    rsemu_cpu_riscv::register(&mut catalog)?;
    assert!(catalog.registry().get("cpu.riscv").is_some());
    Ok(())
}
```

Component features include `cpu-riscv`, `cpu-riscv-lift`.
The default features are `std` and `cpu-riscv`. See [Cargo.toml](Cargo.toml)
for the full feature list. For a `no_std` build with `alloc`, set
`default-features = false` on both dependencies and keep the component features
you need.

The rsemu dependencies declared by this crate are `rsemu-float`, `rsemu-core`,
`rsemu-ir`, `rsemu-jit`.

## Measuring translated execution

`Device::diagnostics()` reports the current PC, cycle count and debt,
`instret` (the guest's MINSTRET value), WFI state, bus faults and TLB
hits and misses. After the first translated run it also exposes the
`JitStats` counters with a `jit_` prefix and `jit_wait_cycles`. For
example, a hart asleep in WFI can accrue wait cycles with no increase
in `jit_interpreted` or `jit_retired`. Use `jit_wasm_embedded` to check
whether the browser actually entered the generated WebAssembly.
Reading the fields leaves counters and pending interrupts intact.

With `cpu-riscv-lift` and `jit`, `Hart::jit_stats()` reports instructions
retired in translated blocks and steps handed to the interpreter. A
`WFI` instruction retires once. The time spent waiting afterwards appears
separately in `Hart::jit_wait_cycles()` and the CLI's
`cpu.<hart>.wait-cycles` row under `--trace cpu`. An idle Linux guest can
spend billions of cycles asleep. Compare instruction counts to measure
translation coverage and use the wait counter to explain idle time.

## Developing

Clone [rsemu-dev](https://github.com/rsemu/rsemu-dev) and run these commands
from its root.

```sh
./clone-all.sh
cd crates/rsemu-cpu-riscv
cargo test --all-features
```

The script checks out the crates side by side and writes
`crates/.cargo/config.toml`. Run Cargo inside the crate directory to use
the local dependencies. Each checkout has its own Git history.

See [the project guidelines](https://github.com/rsemu/rsemu/blob/master/CLAUDE.md)
for design rules, source provenance and commit conventions.

## License

MIT. See [LICENSE](LICENSE).
