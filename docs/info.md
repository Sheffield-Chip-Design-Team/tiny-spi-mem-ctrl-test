## How it works

This is a test chip for a small SPI memory reader. It sends the read command `0x03` and a 16-bit address to an external SPI RAM, then collects bytes, one every 17 clocks, until it is told to stop. The SPI clock is half the chip clock.

`ui[0]` selects what the outputs show:

- **SPI mode (0):** `uo` is the byte just read. `uio[6]` pulses when a byte arrives, and `uio[7]` is high while a read is under way.
- **VGA mode (1):** the low 6 bits of each byte become a colour, next to VGA sync signals. **This mode cannot drive a monitor.** The line counter advances on every clock instead of once per line, so vertical sync repeats every 525 clocks in place of 420,000. SPI mode is not affected.

| Pin | Use |
|---|---|
| `ui[1]` | Start. Lower it before the read ends, or another read begins |
| `ui[2]` | Last. High to stop after the current byte |
| `ui[3]` | Reset the SPI reader |
| `ui[7:4]` | Top 4 bits of the address; the other bits start at 0 |

## How to test

1. Connect the RAM as below and write some known bytes to it with the demo board's microcontroller while this design is not selected.
2. Select the design, set the clock to 1 MHz, and reset it with `ui[0]` low.
3. Set `ui[7:4]` to the address and hold `ui[2]` high for a single byte. Raise `ui[1]` for one clock.
4. `uio[7]` goes high, and then `uio[6]` pulses. The byte stays on `uo`.
5. For a run of bytes, keep `ui[2]` low until the last one.

The microcontroller can also play the part of the RAM, so the chip can be tested with nothing attached. The Python for that is in the bring-up plan in the [project repository](https://github.com/Sheffield-Chip-Design-Team/tiny-spi-mem-ctrl-test/blob/main/docs/bringup.md).

## External hardware

A 23LC512 SPI RAM (3.3 V) or a compatible part with 16-bit addresses. Connect it with jumper wires, because the pin order is not the usual Pmod one: chip select to `uio[0]`, clock to `uio[1]`, data in to `uio[2]`, data out to `uio[3]`. A 10 kΩ resistor from chip select to 3.3 V keeps the RAM quiet while the design is not selected.

The QSPI Pmod does not work with this design: its memories need 24-bit addresses.
