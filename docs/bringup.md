# SPI Memory Test bring-up plan

For the first board with a TTSKY26b chip on it. Every step says what to do, what to expect and what a failure means. Steps 1 to 5 need nothing but the demo board: its microcontroller plays the part of the memory.

**Status:** waiting for silicon. The Python steps below pass in simulation against the RTL that was taped out (`ttsky26b-tapeout`); nothing here has run on a chip yet.

## What you need

- Tiny Tapeout demo board with a TTSKY26b chip, and a USB cable
- Steps 6 and 7: a **23LC512** SPI RAM (3.3 V) on a breadboard, a 10 kΩ resistor and jumper wires
- Useful: a logic analyser on `uio[7:0]`

## Read this first

- **VGA mode will not show a picture on a monitor.** The line counter in `vga_sync.v` moves on every pixel clock instead of once per line, so `vsync` repeats every 525 clocks (47.6 kHz) instead of every 420,000 (59.5 Hz). `hsync` is correct. Do not spend time on the monitor or the cable: step 5 confirms it from the pins. SPI mode is not affected.
- **Do not plug in the QSPI Pmod.** The SPI pins here are in a different order (`uio[1]` is SCK, `uio[2]` MOSI, `uio[3]` MISO), and the chip drives `uio[4]` to `uio[7]`, which that Pmod also uses. It also needs 24-bit addresses; this controller sends 16.
- **`start` is a level, not an edge.** Lower it before the read ends or another read begins.
- **`last` is looked at only when a byte completes.** Hold it high for a single-byte read. With it low, the read carries on to the next address.

## Steps

### 1. Select the design

Confirm the factory test counts on the 7-segment display, then open the REPL (the [Commander app](https://commander.tinytapeout.com/) has one) and paste:

```python
from ttboard.mode import RPMode

tt.shuttle.tt_um_enjimneering_spi_mem.enable()     # project 132
tt.mode = RPMode.ASIC_RP_CONTROL                   # the RP2 drives the inputs
tt.clock_project_stop()

CS, SCK, MOSI, MISO, VALID, BUSY = 0, 1, 2, 3, 6, 7    # uio pins
START, LAST = 1 << 1, 1 << 2                           # ui pins

def reset(ui=0):
    tt.ui_in.value = ui
    tt.uio_oe_pico.value = 1 << MISO               # drive MISO, nothing else
    tt.uio_in.value = 0
    tt.reset_project(True)
    for _ in range(4):
        tt.clock_project_once()
    tt.reset_project(False)

reset()
pins = int(tt.uio_out.value)
print("CS =", pins >> CS & 1, "SCK =", pins >> SCK & 1, "BUSY =", pins >> BUSY & 1)
assert pins & (1 << CS | 1 << SCK | 1 << BUSY) == 1 << CS
```

**Expect** `CS = 1 SCK = 0 BUSY = 0`. **If not:** the design is not selected, or it is not coming out of reset.

### 2. Read one byte

`SoftRAM` answers the reads from Python, one clock at a time.

```python
class SoftRAM:
    def __init__(self, data):
        self.data = data                           # a function: address -> byte
        self.log = []
        self.n = self.shift = self.last = 0

    def clock(self):
        tt.clock_project_once()
        p = int(tt.uio_out.value)
        sck = p >> SCK & 1
        if p >> CS & 1:                            # not selected
            self.n = self.shift = 0
        elif sck and not self.last:                # SCK rose: take a bit
            if self.n < 24:
                self.shift = self.shift << 1 | (p >> MOSI & 1)
            self.n += 1
            if self.n == 24:
                self.log.append((self.shift >> 16, self.shift & 0xFFFF))
        elif self.last and not sck and self.n >= 24:   # SCK fell: give a bit
            k = self.n - 24
            byte = self.data((self.shift + k // 8) & 0xFFFF)
            tt.uio_in.value = (byte >> (7 - k % 8) & 1) << MISO
        self.last = sck
        return p

def read(ram, high=0, count=1):
    out = []
    tt.ui_in.value = high << 4 | START | (LAST if count == 1 else 0)
    ram.clock()
    tt.ui_in.value = high << 4 | (LAST if count == 1 else 0)
    for waited in range(200 + 20 * count):
        p = ram.clock()
        if p >> VALID & 1:
            ram.clock()                            # uo follows one clock later
            out.append(int(tt.uo_out.value))
            if len(out) == count - 1:
                tt.ui_in.value = high << 4 | LAST  # the next byte is the last one
            if len(out) == count:
                break
    return out

ram = SoftRAM(lambda a: 0xA5)
got = read(ram)
print("read =", [hex(x) for x in got], "bus =", ram.log)
assert got == [0xA5] and ram.log == [(3, 0)]
assert tt.uio_out.value[CS] == 1 and tt.uio_out.value[BUSY] == 0
```

**Expect** `read = ['0xa5'] bus = [(3, 0)]`: the read command `0x03`, address 0, and the byte. **If the byte is shifted by one bit,** write down which way: it means the data is sampled a clock early or late.

### 3. Every address the pins can reach

`ui[7:4]` is the top 4 bits of the address; the rest are zero.

```python
for high in range(16):
    reset()
    ram = SoftRAM(lambda a: a >> 8 ^ 0x5A)
    got = read(ram, high)
    assert ram.log == [(3, high << 12)] and got == [high << 4 ^ 0x5A]
print("16 of 16 addresses correct")
```

### 4. Read a run of bytes

```python
reset()
ram = SoftRAM(lambda a: (a * 37 + 11) & 0xFF)
got = read(ram, 0, 8)
print("run =", got)
assert got == [(a * 37 + 11) & 0xFF for a in range(8)]
assert len(ram.log) == 1                           # one command, eight bytes
assert tt.uio_out.value[CS] == 1                   # and the bus was released
```

**Expect** eight correct bytes from one command. Bytes arrive every 17 clocks.

### 5. Confirm the VGA fault

Counts clocks between sync pulses in VGA mode. Takes a minute or so by hand clocking.

```python
def period(bit, limit):
    last, seen = 1, []
    for n in range(limit):
        tt.clock_project_once()
        now = int(tt.uo_out.value[bit])
        if now and not last:
            seen.append(n)
            if len(seen) == 2:
                return seen[1] - seen[0]
        last = now

reset(ui=1)                                        # MODE = 1
h = period(7, 2000)
reset(ui=1)
v = period(3, 2000)
print("hsync period =", h, "clocks, vsync period =", v, "clocks")
assert h == 800 and v == 525
```

**Expect** 800 and 525. A working 640x480 signal would give 800 and 420,000. The colour pins still show the low 6 bits of each byte read, so the memory path can be checked in this mode too.

### 6. A real memory

Take the board out of USB power, then wire the 23LC512: CS (pin 1) to `uio[0]`, SO (2) to `uio[3]`, SI (5) to `uio[2]`, SCK (6) to `uio[1]`, HOLD (7) and VCC (8) to 3.3 V, VSS (4) to GND. Add the 10 kΩ resistor from CS to 3.3 V: it keeps the memory quiet while nothing drives CS.

```python
import time

def fill(high, data):
    tt.clock_project_stop()
    tt.shuttle.disable()                           # the chip lets go of the SPI pins
    tt.uio_in.value = 1 << CS
    tt.uio_oe_pico.value = 1 << CS | 1 << MOSI | 1 << SCK
    tt.uio_in.value = 0
    for byte in bytes([0x02, high << 4, 0]) + data:    # WRITE, address, data
        for i in range(7, -1, -1):
            d = (byte >> i & 1) << MOSI
            tt.uio_in.value = d
            tt.uio_in.value = d | 1 << SCK
    tt.uio_in.value = 0
    tt.uio_in.value = 1 << CS
    tt.uio_oe_pico.value = 0                       # hand the pins back
    tt.shuttle.tt_um_enjimneering_spi_mem.enable()

def read_real(high, hz):
    tt.ui_in.value = high << 4 | LAST
    tt.reset_project(True)
    tt.clock_project_PWM(hz)
    time.sleep_us(200)
    tt.reset_project(False)
    tt.ui_in.value = high << 4 | LAST | START      # repeats the read while START is high
    time.sleep_us(200)
    tt.ui_in.value = high << 4 | LAST
    time.sleep_us(200)
    return int(tt.uo_out.value)

for high in range(16):
    fill(high, bytes([high << 4 | (15 - high)]))
tt.uio_oe_pico.value = 0                           # the memory drives MISO now
for high in range(16):
    got = read_real(high, 1000000)
    assert got == high << 4 | (15 - high), "address %x: got %x" % (high, got)
print("1 MHz: 16 of 16 correct")
```

**Expect** 16 of 16. **If steps 2 to 4 passed and this fails,** the fault is in the wiring or the memory, not the chip.

### 7. How fast will it go?

```python
for mhz in (2, 5, 10, 15, 20, 25):
    good = sum(read_real(h, mhz * 1000000) == h << 4 | (15 - h) for h in range(16))
    print("clock =", mhz, "MHz:", good, "of 16 correct")
```

**Expect** 16 of 16 at the low end. The SPI clock is half the chip clock and each bit is sampled one chip clock after it is asked for (40 ns at 25 MHz), of which a 23LC512 may use 25 ns. Write down the highest clock that passes.

## Results

Fill this in on the day, one row per board, and open a pull request.

| Date | Board and chip | Who | 1 | 2 | 3 | 4 | 5 | 6 | 7: highest clock | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |
