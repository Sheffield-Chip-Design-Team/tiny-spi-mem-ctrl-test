<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/spi-memory-test-dark.svg">
    <img src="docs/logo/spi-memory-test-light.svg" width="478" alt="SPI Memory Test">
  </picture>
</h1>

[![Tests](../../actions/workflows/test.yaml/badge.svg)](../../actions/workflows/test.yaml) [![Layout](../../actions/workflows/gds.yaml/badge.svg)](../../actions/workflows/gds.yaml) [![Datasheet](../../actions/workflows/docs.yaml/badge.svg)](../../actions/workflows/docs.yaml)

**Memory is the scarcest thing on a small chip, so this one fetches it from outside, over four wires.** It is a test chip for the SPI memory reader that SHaRC plans to reuse: give it an address, and it streams bytes from a 64 KB serial RAM in an 8-pin package.

<p align="center"><a href="#layout"><img src="docs/layout/all_layers.png" width="520" alt="The chip layout: coloured metal layers over rows of logic cells"></a></p>

**[Tiny Tapeout page](https://tinytapeout.com/chips/ttsky26b/tt_um_enjimneering_spi_mem)** · **[Datasheet](docs/info.md)** · **[Bring-up plan](docs/bringup.md)** · **[Manufactured version](../../releases/tag/ttsky26b-tapeout)** · **[SHaRC website](https://sheffield-chip-design-team.github.io/SHaRC/projects.html)**

## At a glance

| | |
|---|---|
| Made on | Tiny Tapeout SKY 26b, project 132, SkyWater 130 nm |
| Status | Being manufactured, chips expected early 2027. SPI mode is expected to work; [VGA mode has a known fault](#known-limits) |
| Size | 1x1 tile, 161.00 × 111.52 µm |
| Logic | 815 standard cells, 106 of them flip-flops, joined by 12 mm of wire |
| Clock | 25 MHz, with 5.0 ns to spare at the slowest corner |
| Memory | 23LC512 or compatible: `READ` (`0x03`), 16-bit address |
| Speed | SPI clock is half the chip clock; one byte every 17 clocks, or 1.47 MB/s at 25 MHz |

## How it works

```mermaid
flowchart LR
  START[start, address] --> FSM[SPI memory reader] -- CS, SCK, MOSI --> RAM[(23LC512)]
  RAM -- MISO --> FSM
  FSM -- byte, valid, busy --> MUX{Mode}
  SYNC[VGA timing] --> MUX
  MUX -- 0 --> BYTE[Byte on uo]
  MUX -- 1 --> VGA[Colour and sync on uo]
```

The reader sends the command and the address once, then keeps the memory selected and collects byte after byte until it sees `last`. That makes long runs cheap: 24 bits of overhead, however many bytes follow. The second mode was meant to feed those bytes to a monitor as colours.

| File | Does |
|---|---|
| [`src/spi_mem_ctrl.v`](src/spi_mem_ctrl.v) | The SPI memory reader |
| [`src/vga_sync.v`](src/vga_sync.v) | VGA timing (see the fault below) |
| [`src/tt_um_enjimneering_spi_mem.v`](src/tt_um_enjimneering_spi_mem.v) | Tiny Tapeout wrapper: modes and pins |

## Pins

| Pin | Direction | Function |
|---|---|---|
| `ui[0]` | in | Mode: 0 SPI, 1 VGA |
| `ui[1]` | in | `start`: begin a read. Lower it before the read ends |
| `ui[2]` | in | `last`: stop after this byte |
| `ui[3]` | in | Reset the SPI reader |
| `ui[7:4]` | in | Top 4 bits of the address; the other 12 start at 0. In VGA mode `ui[4]` also resets the VGA timing |
| `uo[7:0]` | out | SPI mode: the byte. VGA mode: Tiny VGA Pmod order |
| `uio[0]` | out | SPI chip select |
| `uio[1]` | out | SPI clock |
| `uio[2]` | out | SPI data to the memory |
| `uio[3]` | in | SPI data from the memory |
| `uio[5:4]` | out | Bits 7 and 6 of the byte, which VGA mode does not show |
| `uio[6]` | out | `valid`: a byte has arrived |
| `uio[7]` | out | `busy` |

## Known limits

Found while writing the bring-up plan, by simulating the taped-out RTL.

- **VGA mode cannot drive a monitor.** The line counter in `vga_sync.v` advances on every clock instead of once per line, so vertical sync repeats every 525 clocks rather than every 420,000. Horizontal sync is correct. If you want to reuse a VGA block, take [`Sync.v`](https://github.com/Sheffield-Chip-Design-Team/TinyTapeStation/blob/main/src/Sync.v) from TinyTapeStation, which works in silicon.
- **Use jumper wires, not a memory Pmod.** The SPI signals are not in the usual Pmod order, and the QSPI Pmod's memories expect 24-bit addresses.

We leave the source as it was made, so that it matches the silicon.

## Layout

The layout submitted to Tiny Tapeout ([`tinytapeout-sky-26b`](https://github.com/TinyTapeout/tinytapeout-sky-26b/tree/main/projects/tt_um_enjimneering_spi_mem), built from commit `e0c2be5`), 161.00 × 111.52 µm (1x1 tile) in SKY130:

<p align="center"><img src="docs/layout/all_layers.png" width="640" alt="Full layout, all metal layers"></p>

Cells grey, Metal0 (local interconnect) teal, Metal1 light grey, Metal2 orange, Metal3 red, Metal4 purple, vias white.

| Cells and Metal0 | Metal1 | Metal2 |
|---|---|---|
| <img src="docs/layout/layer_cells_M0.png" width="260" alt="Cells and Metal0"> | <img src="docs/layout/layer_M1.png" width="260" alt="Metal1"> | <img src="docs/layout/layer_M2.png" width="260" alt="Metal2"> |
| **Metal3** | **Metal4** | **Vias** |
| <img src="docs/layout/layer_M3.png" width="260" alt="Metal3"> | <img src="docs/layout/layer_M4.png" width="260" alt="Metal4"> | <img src="docs/layout/vias.png" width="260" alt="Vias"> |

Metal4 is the top metal in this layout. Metal0 is the local interconnect layer. The vias image shows Via1 to Via3 together, each drawn up
to 0.11 µm wider per side, because a via is too small to see at this scale.

### Power network

VPWR red, VGND blue. The Metal4 straps run vertically and feed the Metal1 rails of the cell rows through via stacks.

<p align="center"><img src="docs/layout/power.png" width="640" alt="Power network"></p>

The images are made with [`docs/layout/render_layout.py`](docs/layout/render_layout.py) (KLayout), with the project's logo added in the corner afterwards.

## Run the tests

You need Python 3 and Icarus Verilog.

```sh
pip install -r test/requirements.txt
cd test
make -B
```

The test covers the SPI path. The [bring-up plan](docs/bringup.md) covers more, and its steps also run in simulation.

## Credits

James Ashie Kotey, SHaRC.

## Use it

Licensed under [Apache-2.0](LICENSE): free to use, change and build on, commercially too. Keep the licence and copyright notices, **credit SHaRC, and tell us what you made** on [LinkedIn](https://www.linkedin.com/company/sharc-sheffield/) or [Instagram](https://www.instagram.com/sharc_sheffield/). We would love to see it.

---

Part of **[SHaRC](https://sheffield-chip-design-team.github.io/SHaRC/)** (Sheffield Hardware and Reconfigurable Computing), the University of Sheffield's student-led chip design group. Made with [Tiny Tapeout](https://tinytapeout.com). · [Website](https://sheffield-chip-design-team.github.io/SHaRC/) · [LinkedIn](https://www.linkedin.com/company/sharc-sheffield/) · [Instagram](https://www.instagram.com/sharc_sheffield/)
