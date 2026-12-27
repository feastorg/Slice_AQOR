# Aqua ORP Sensor (AQOR)

AQOR reads an oxidation-reduction potential (ORP) probe for aquaponics and
hydroponics experiments. The probe plugs into a BNC jack (J2). U2A
(TL072) buffers it, and U2B scales and offsets it about a level taken
from the -5 V rail of a TPS60400 charge pump (U3), with a 53 Hz low-pass.
The Nano reads the result on A0 over ±2000 mV:

| ORP | A0 |
| --- | --- |
| +2000 mV | 0.671 V |
| 0 mV | 2.004 V |
| -2000 mV | 3.337 V |

That is 0.1365 ADC counts per mV on the Nano's 10-bit 0-5 V ADC. D2
(BAT54) clamps A0 if U2B swings negative. The figures come from
`hardware/sim/expect.toml`; see Use for the SPICE check.

**Board:** S, 70 × 100 mm · **MCU:** Arduino Nano, socketed ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_AQOR/)

## Connections

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J2 | ORP PROBE (BNC jack) | ORP probe: centre pin to U2A's input through R7 (100k), shell to GND |

**Only an ORP probe goes in this jack.** The other water slices use the same BNC, and a
pH electrode or an oxygen probe here reads as a normal ORP.

For a zero check, put a BNC shorting cap on J2. R7 limits a wrong voltage on J2:
12 V drives about 65 µA into U2.

**Probes in one tank.** The probe input is not isolated, and the BNC shell is the
board's ground. Do not share a tank with an earthed pump or heater unless the
Loaf's supply floats and no USB cable is connected: a current through the water
upsets the reading and can damage the reference electrode. If AQEC
must share the water, power it off while you read ORP.

Put at most one sensor without isolation in a tank. AQPH, AQOR, AQEC, AQDO and any
grounded-junction thermocouple share the Loaf's ground. For the others use
Slice_ACAR_S2L, Slice_ACAR_L2L or Slice_AOEM, which isolate each probe, and
thermocouples with insulated junctions.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop: bus pin 6, R5 (1k), R6 (100k) to GND, through the buffer U4 |
| D3 | INT | slot bus INT |
| D4 | SYNC | slot bus SYNC |
| D5 | LED | status LED D1 (WS2812B-4020) |
| A0 | ORP_IN | ORP front-end output |
| A4 / A5 | I2C_DAT / I2C_CLK | slot bus I2C |

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice / Aqueous ORP / SLC_AQOR / G3 r1 12-2026".
- Soldered by hand: the Nano (A1), the WS2812B-4020 (D1), the bus socket (J1) and the
  BNC jack (J2).
- Assembly: snap the JLC panel's rails off and sand the edge before soldering the
  hand parts; a break-off tab sits partly in front of D1.
- Tested: no bench records. The front end has a SPICE check (see Use).
- Known issues: [#9](https://github.com/feastorg/Slice_AQOR/issues/9)
  (core v1 follow-ups) and [#2](https://github.com/feastorg/Slice_AQOR/issues/2)
  (re-place the amplifier block, for r2).

## Use

**Calibration.** One ADC count is 7.3 mV of ORP. With 1 % resistors the zero can be
off by up to about ±60 mV and the slope by ±2 %, and the charge pump's own
resistance adds about +18 mV. So:

1. Put a shorting cap on J2 and note A0 as A0zero. If A0 does not go to about 2.0 V,
   check the -5 V rail (U3).
2. ORP = (A0zero - A0) / 0.6667.
3. Check one point in an ORP standard and correct for it.

**Average A0 over whole mains periods:** 100 ms suits both 50 and 60 Hz. The board's
filter passes about 70 % of mains, so 100 mV peak of it in the water moves a single
sample by about ±70 mV, with no sign of it.

**A broken wire cannot be detected.** An open input floats, so A0 can sit anywhere,
plausible values included. A shorted probe reads 0 mV.

This board does not measure temperature, and an ORP standard's value depends on it:
take it from another sensor.

**Supply.** The Nano's ADC measures against its 5 V rail. On USB alone that rail is
near 4.7 V. The reading at 0 mV does not move, because its offset follows the rail, but
the distance from 0 mV reads about 6 % too large. Do not scale the counts: calibrate
and measure on the same supply.

**USB.** The 5 V buck starts at about 7.6 V on the bus (8.1 V at most) and stops at
about 6.7 V (7.4 V at most), so it stays off while only USB feeds the Slice. USB still puts
about 4 V on the bus of an unpowered Loaf: do not plug USB into a Slice there. Unplug it
before you switch the Loaf off: other Slices may lack this protection.

The SPICE check in `hardware/sim/` tests the span, offset, filter and
clamp figures above against the schematic: run
`python3 hardware/sim/check.py` from the repo root with `kicad-cli` and
`ngspice` on PATH.

Firmware: only a bench test sketch, a PlatformIO project in `firmware/`. Once a
second it prints the raw A0 counts and the e-stop input on serial, for the steps of
[`docs/testing.md`](docs/testing.md). It computes no ORP and has not run on hardware.

**D2 is the stack's e-stop.** Never make it an output and never switch its pull-up on:
U4 keeps such a sketch from holding the other Slices at run, but this Slice would no
longer see a stop. Do not run example sketches that use pins 2 to 5: D3, D4 and D5 are
INT, SYNC and the status LED.
([Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input))

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
