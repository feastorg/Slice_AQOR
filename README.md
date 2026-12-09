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
| J2 | none (BNC jack) | ORP probe: centre pin to U2A's input, shell to GND |

SW2, a one-position slide switch, shorts the BNC centre
to GND when closed. Leave it open to measure.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop: bus pin 6 through R5 (1k), R6 (100k) to GND |
| D3 | INT | slot bus INT |
| D4 | SYNC | slot bus SYNC |
| D5 | LED | status LED D1 (WS2812B-4020) |
| A0 | ORP_IN | ORP front-end output |
| A4 / A5 | I2C_DAT / I2C_CLK | slot bus I2C |

## Status

- Built: not yet built. The silkscreen title reads "R1 11-2026".
- Tested: no bench records. The front end has a SPICE check (see Use).
- Known issues: [#9](https://github.com/feastorg/Slice_AQOR/issues/9)
  (buck values, input parts, part numbers, amplifier routing and the silk
  title, left after core v1) and [#2](https://github.com/feastorg/Slice_AQOR/issues/2)
  (re-place the amplifier block, for r2).

## Use

The SPICE check in `hardware/sim/` tests the span, offset, filter and
clamp figures above against the schematic: run
`python3 hardware/sim/check.py` from the repo root with `kicad-cli` and
`ngspice` on PATH.

Firmware: none yet. Firmware for this board must read the e-stop (D2)
with no internal pull-up, as [Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-polarity)
requires of a G3 board.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
