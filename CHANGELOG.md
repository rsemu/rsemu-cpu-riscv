# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

`rsemu-cpu-riscv` was split out of [`rsemu`](https://github.com/rsemu/rsemu) after
rsemu 0.0.29. For the history of this code before 0.1.0, see
[rsemu's changelog](https://github.com/rsemu/rsemu/blob/master/CHANGELOG.md).

## [Unreleased]
## [0.2.7](https://github.com/rsemu/rsemu-cpu-riscv/compare/v0.2.6...v0.2.7) - 2027-01-01

### Added

- report RISC-V execution, wait, TLB and translation counters
## [0.2.6](https://github.com/rsemu/rsemu-cpu-riscv/compare/v0.2.5...v0.2.6) - 2026-12-30

### Other

- *(jit)* poll WFI waits in bounded batches and trace idle cycles separately
## [0.2.5](https://github.com/rsemu/rsemu-cpu-riscv/compare/v0.2.4...v0.2.5) - 2026-12-13

### Fixed

- *(riscv)* honor shared RAM guards in native blocks
- *(riscv)* validate the physical reservation during SC

### Other

- *(riscv)* fetch aligned instructions in one span read and streamline decode hits
## [0.2.4](https://github.com/rsemu/rsemu-cpu-riscv/compare/v0.2.3...v0.2.4) - 2026-12-13

### Fixed

- *(riscv)* prevent store-conditionals from overwriting changed RAM

### Other

- *(riscv)* race word swaps against plain releases on wide RAM
## [0.2.3](https://github.com/rsemu/rsemu-cpu-riscv/compare/v0.2.2...v0.2.3) - 2026-12-13

### Other

- build sibling crates only for components that need them
- publish releases using crates.io trusted publishing
- import APIs directly from their owning crates
- align contributor guidance with the split repositories
- show a runnable catalog example and the local checkout layout
## [0.2.2](https://github.com/rsemu/rsemu-cpu-riscv/compare/v0.2.1...v0.2.2) - 2026-12-13

### Added

- *(machine)* register the family version with the catalog
- expose the crate version for snapshot metadata

### Other

- require rsemu-core 0.2.3 for versioned registration
## [0.2.1](https://github.com/rsemu/rsemu-cpu-riscv/compare/v0.2.0...v0.2.1) - 2026-12-12

### Other

- move the RISC-V AMO atomicity and lift differential tests from rsemu
- run the translated engine's tests on a native aarch64 runner
- point the usage snippet at the 0.2 series
## [0.2.0](https://github.com/rsemu/rsemu-cpu-riscv/compare/v0.1.0...v0.2.0) - 2026-12-11

### Other

- start the 0.2 series with rsemu-core 0.2
- ask for every rsemu crate at 0.2
## [0.1.0](https://github.com/rsemu/rsemu-cpu-riscv/releases/tag/v0.1.0) - 2026-12-09

### Added

- First release as a crate of its own, split out of [rsemu](https://github.com/rsemu/rsemu) (`docs/split/design.md`, Phase B). The code's history is rsemu's: see its changelog.
