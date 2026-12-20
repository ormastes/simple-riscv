<p align="center"><img src="https://raw.githubusercontent.com/ormastes/simple/release/1.0.0/assets/brand/simple-iceman.svg" width="72" alt="Simple"></p>

# simple-riscv

A handwritten RV32I single-cycle CPU in VHDL with RISC-V semihosting, simulated with GHDL, plus FPGA bring-up assets and generated RV32/RV64 test programs.

Part of the Simple ecosystem: [simple](https://github.com/ormastes/simple) (language and compiler) and [simply](https://github.com/ormastes/simply).

## Status

- GHDL simulation is the verified path for the handwritten RV32I core.
- ZedBoard files (`build.tcl`, `program.tcl`, `constraints/zedboard.xdc`) are historical bring-up assets, not a validated hardware lane.
- `MLK-S02-100T` files (`constraints/mlk_s02_100t*.xdc`, `build_mlk_s02_100t*.tcl`, `rtl/mlk_s02_100t_*`) are scaffolds. The constraints are marked unverified and need authoritative board files before a real hardware run.
- `rtl/simple_rv64gc_core.vhd` and the `sw/generated_rv*` programs belong to the generated RV32/RV64 lanes; `generate_linux_rtl.spl` is the generator entry point.

See [STATUS.md](STATUS.md) for the detailed status report.

## Requirements

- `ghdl`
- RISC-V binutils (`riscv64-linux-gnu-as`, `-ld`, `-objcopy`)
- Vivado, only for the FPGA flows

## Quick start

Run a test program on the simulated CPU (assembly or C source, optional expected output substring):

```sh
bash test/run_semihost.shs <test.s> [expected_substring]
bash test/run_test.shs test_add.s [expected_led_value]
```

## Core

| Module | File |
|--------|------|
| Package (opcodes, ALU ops, semihosting constants) | `rtl/rv32i_pkg.vhd` |
| Register file | `rtl/regfile.vhd` |
| ALU | `rtl/alu.vhd` |
| Decoder | `rtl/decoder.vhd` |
| Core (datapath, semihosting detection) | `rtl/rv32i_core.vhd` |
| Testbenches | `rtl/tb_*.vhd` |

Semihosting is detected by the sequence `slli zero,zero,0x1f; ebreak; srai zero,zero,7`. Supported operations: `SYS_WRITEC` (0x03), `SYS_WRITE0` (0x04), `SYS_EXIT` (0x18), with `a0` as the operation and `a1` as the parameter pointer.

Memory map: 64 KB unified RAM at `0x80000000`; link programs with `-Ttext=0x80000000`.

## Layout

| Path | Contents |
|------|----------|
| `rtl/` | VHDL sources and testbenches |
| `sw/`, `test/` | Assembly and C test programs, test scripts |
| `constraints/` | FPGA pin constraints |
| `*.tcl` | Vivado build and programming scripts |
| `rv64_fpga_hello/` | RV64 bare-metal hello payload (see its README) |

## FPGA flow (historical, requires Vivado)

```sh
vivado -mode batch -source build.tcl     # synthesize
vivado -mode batch -source program.tcl   # program the board
```

## License

No license file is present in this repository yet.
