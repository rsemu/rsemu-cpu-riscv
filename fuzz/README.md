# `rsemu-cpu-riscv` fuzz targets

`cargo-fuzz` targets for `rsemu-cpu-riscv`, moved here from rsemu's own `fuzz/` when
the families split into their own crates.

This is a **separate package, detached from the crate** (`fuzz/Cargo.toml`
carries its own `[workspace]` line), and the crate's `exclude` keeps it out
of the published package: nothing in the crate root builds it, `cargo test`
does not run it, and `libfuzzer-sys` never appears in the crate's dependency
tree. `fuzz/Cargo.toml` says what each target is for; `cargo +nightly fuzz
list` is the list of targets.

| Target            | What it drives                                     | Property |
|---|---|---|
| `riscv_lift`      | `cpu::riscv::lift` → `ir::verify` → `ir::Interp`, against `cpu::riscv`'s interpreter | the lifted block and the interpreter agree on registers, PC, ticks, memory and faults |

### `riscv_lift`

The other half of the IR's correctness, and the half no amount of verification
reaches. `ir_verify` asks whether a malformed block is *named* rather than
miscompiled; this asks whether a **well-formed** block means the same thing the
guest's own interpreter does. `CLAUDE.md` ("CPU cores") is the rule:

> Each core ships an interpreter first; the IR frontend comes later and is
> differentially tested against the interpreter **forever**. The interpreter is
> the oracle.

One generated RV64I program runs twice — once through `Hart::step`, once
through `lift` → `verify` → `ir::Interp` — and every column either engine
exposes is compared: the integer register file, the PC, the tick count, the
block's own static tick column, guest RAM byte for byte, and whether the two
agreed about taking a fault. Each catches a different class of bug, and only
the first is obvious: a miscounted `charge` is invisible in the registers and
fails the phase-5 state-hash gate a million cycles later, a store lifted at the
wrong width writes the right register and the wrong memory, and a mis-computed
address usually faults where the interpreter did not.

The comparison itself is `cpu::riscv::differential::compare`, shared with
`tests/riscv_lift_differential.rs` so that a crash found here pastes straight
into an offline regression that needs no fuzzer.

Input is a four-byte header and five bytes per instruction, hand-decoded; the
target's header comment has the table. The `form`/`fields` pair goes to
`differential::synthesize`, which turns any two numbers into an encoding
*inside the lifted subset* — the same bias `ir_verify` uses and for the same
reason. A uniformly random 32-bit word is almost never one of the ninety-odd
encodings this frontend lifts, so an unbiased target would spend its whole
budget proving that `lift` stops cleanly at an unsupported opcode and would
never compare two engines at all. The out-of-subset arms stay reachable
anyway: `JALR` on a core without `C`, an out-of-range shift amount, and a
branch to a four-byte-misaligned target all come back as "nothing lifted".

The header's first byte picks between three cores — bare RV64I, one that traps
misaligned accesses, and one with `C` — because the misalignment policy is in
every memory op's `Align` *and* in the block's cache key, and `C` decides both
whether a 16-bit halfword is an instruction and whether `JALR` is in the subset.

## Setup (one-time)

```sh
cargo install cargo-fuzz
rustup toolchain install nightly   # cargo-fuzz needs nightly for -Z flags
```

The repository pins stable in `rust-toolchain.toml`, so every command below
needs an explicit `+nightly`.

## Running a target

From the crate root (cargo-fuzz finds `./fuzz` on its own):

```sh
cargo +nightly fuzz build
cargo +nightly fuzz list
mkdir -p /tmp/rsemu-cpu-riscv-corpus/riscv_lift
cargo +nightly fuzz run riscv_lift \
    /tmp/rsemu-cpu-riscv-corpus/riscv_lift fuzz/corpus/riscv_lift \
    -- -max_total_time=60
```

Runs pick up `fuzz/corpus/<target>/` by default, and that is the committed
seed corpus: point the writable corpus somewhere else, as above, and pass the
seeds as a second, read-only input. libFuzzer writes new units to the *first*
corpus directory listed.

## Triaging a crash

As in [`rsemu-core`'s fuzz README](https://github.com/rsemu/rsemu-core/blob/master/fuzz/README.md#triaging-a-crash):
decide whose bug it is (a panic in a `fuzz_targets/` frame is a harness bug),
turn it into a unit test in the module that owns the code, and commit the
minimised input as a corpus seed.
