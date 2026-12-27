---
title: "Testing"
description: "First power-up and results."
---

# Testing

The board is not built, so nothing has been measured. Values marked "calculated" are mine. If a step
fails, switch off, do what it says, and repeat it before you go on. The simulation of the front end:
[README](../README.md#use).

- **You need** a Nano with the test sketch; a bench supply for 12 V with a current limit and an output
  switch; a meter; an oscilloscope; three plug wires for the bus socket J1; 1 kΩ on two clip leads, the
  **stop lead**; a BNC lead with two clips; a 1.5 V AA cell; and for the last section an ORP probe with a
  BNC plug, an ORP standard in a beaker, and a thermometer.
- **The test sketch** is in `firmware/`. Load it with the Nano on the desk, from the repo's root:
  `pio run -d firmware -t upload`, then `pio device monitor -d firmware`, 115200 baud. It takes no
  commands. Once a second it prints a line such as `A0:410 D2:0`: one raw reading of A0 in ADC counts, not
  averaged, and the Nano's D2, where 0 is stop. On the desk both inputs are open, so any values are right
  there. On the board D1 is blue for a second after a reset, then red while the Nano's D2 is 0 and green
  while it is 1. **Without the stop lead `D2:0` and red are right.** Opening the monitor usually resets
  the Nano. It has not run on a board.
- **What can hurt.** This board has no dangerous voltage and no hot part. The board itself can be
  destroyed: nothing protects U1 against reversed polarity, and 12 V on a signal pin destroys the Nano.
  Plug wires into J1 only with everything off.
- **The probe goes on last,** in a beaker. No step here puts it in a tank, least of all in one with fish:
  the input is not isolated, and the probe's reference is this board's ground.
- **"Switch off"** means: take the USB cable out, switch the 12 V off, and wait until +5V reads under 0.5
  V. **If something smokes or gets hot: the 12 V first, at the supply's output switch, then USB.**
- **Where to clip.** Ground is J2's shell. Oscilloscope ground only there, never on J2's centre: an
  earthed oscilloscope or a PC earths the board, which is harmless until a probe stands in earthed water.
  "+12V" is the bare pad of D3, which is not fitted, nearer the bus socket J1, "+5V" the Nano's 5V pin
  (with the Nano out: the 4th hole from the end away from "USB", on the side away from the bus socket),
  "−5V" the end of C6 nearer J2, "A0" the end of R4 nearer D2.

## Before power

1. **Look.** Lay the board on something that does not conduct, with the Nano out and J2 empty. D3, C10,
   C15 and C16 stay empty.
2. **Measure,** meter on ohms. A climbing reading can take a minute.

   | Red lead | Black lead | Good | If not |
   | --- | --- | --- | --- |
   | +12V | GND | climbs above 10 kΩ | near 0: a short, or C1 |
   | +5V (socket, 5V) | GND | climbs above 1 kΩ | near 0: a short near U1, L1 or D1 |
   | GND | −5V | climbs above 1 kΩ | near 0: a short near U3, C8 or C9 |
   | U1 pin 1 (back, at `*`), on the pin itself | +5V | under 1 Ω | open: solder it. Without it +5V follows the 12 V and destroys D1 and U2 |
   | J2's centre | J2's shell | above 90 kΩ | near 0: a short at J2 or R7 |

## First power

A plug wire from the supply's minus in J1 pin 1 ("GND", at the end toward the gear logo), one from its
plus in J1 pin 2 ("12V"), **limit 0.2 A**. Check the polarity at the wire ends with the meter first. Pin
3, beside the plus, is the bus clock SCL: 12 V must not touch it. Use the output switch, not a live plug.
J2 empty.

3. Nano out. Set 6 V and switch on: +5V stays near 0 V. Raise it slowly to 12 V: +5V comes at 7.1 to 8.1 V
   and reads 4.95 to 5.10 V, −5V reads −4.8 to −5.1 V (calculated), and under 0.05 A flows. Lower the
   supply: +5V goes at 6.1 to 7.4 V.
   - +5V above 5.2 V: the 12 V off at once, then check U1's pin 1. From 5.1 to 5.2 V: write it down and go
     on. Supply at its limit: back to step 2.
   - +5V missing, or at other voltages: check R8, R9, U1 and L1. −5V missing: U3 and C11.

## USB and 12 V together

4. Switch off and put the Nano in, its USB socket over the word "USB". No Loaf, limit 0.3 A. USB in, 12 V
   off: +5V reads 4.3 to 4.9 V (calculated), and +12V about 4 V, or less with the supply connected. D1 is
   blue for a second, then red: the stop line is open.
   - +5V outside 4 to 5.3 V: USB out, back to step 2. D1 dark: check D1, and that the sketch runs.
5. Oscilloscope on +5V, single shot, trigger at 5.3 V. Switch the 12 V on with USB in: the peak stays
   under 5.5 V, and +5V then reads 4.95 to 5.10 V. This once: normally the 12 V comes first. Switch the 12
   V off, wait 10 s, and repeat with the trigger halfway between the two readings of +5V: it must fire, or
   the first result proves nothing.
   - Above 5.5 V: check R8 and R9, and until then never have USB and 12 V on together.

## The front end, without a probe

From here on: 12 V on first, then USB. Meter on A0 and J2's shell.

6. **Input shorted.** The two clips of the BNC lead together, the lead in J2: A0 reads 1.85 to 2.1 V (2.00
   V nominal, calculated with the parts' tolerances), steady within 5 mV. Write it down as **S**. The
   sketch prints 1023 × A0 / (+5V) after `A0:`, within 5 counts, with A0 and +5V as the meter reads them.
   - Below 0.1 V or above 3.4 V: check −5V, then U2, R1 and R2. Right at A0 but the counts are wrong: the
     Nano's seat, or its A0.
7. **The AA cell.** Measure its voltage **V**, about 1.5 V. The centre's clip on its plus, the shell's on
   its minus: A0 falls by about 1.0 V, and (S − A0) / V lies between 0.65 and 0.68. Swap the clips: A0
   rises above S, and (A0 − S) / V lies in the same range, within 0.01 of the first. Then take the cell
   off.
   - No change: check R7 and J2's centre. Outside the range: check R1 and R3. Only the second is wrong:
     check −5V and U2.

With nothing on J2 the input floats, and A0 can stand anywhere: that proves nothing, and no firmware can
see a broken wire.

## E-stop

This Slice drives nothing, so a stop has nothing to switch off here. It must read the line.

8. Nothing in J1 pin 6 ("ESTOP"): the sketch prints `D2:0`, which is stop, and D1 is red. Switch off, put
   the third plug wire in pin 6, clip the stop lead's 1 kΩ from it to the Nano's 5V pin, and check that it
   touches nothing else. Never leave the 1 kΩ out. Switch on: the wire reads about 4.9 V, the sketch
   prints `D2:1`, and D1 is green.
   - Always `D2:0`: check R5, R10 and U4. Always `D2:1`: check R6 and U4. In both cases switch off and
     take the stop lead and its wire off before you go on.
9. **On a Loaf** with its e-stop wired and no other Slice in it. Switch off and take the supply's wires
   out of J1. The BNC lead in J2, clips together. Seat the Slice with the Loaf off. Loaf on, then USB: A0
   is S, within 50 mV. Stop released: `D2:1`, green. Pressed: `D2:0`, red. Released: `D2:1`, green. Then
   USB out **first**, and the Loaf off.
    - Wrong only here: check the Slice's seat and the Loaf's e-stop.

## An hour in the case

10. Back on the bench supply: everything off, plug wires as under First power, polarity checked with the
    meter again, limit 0.3 A. Clips together, the case closed as far as the leads allow. Note A0, +5V and
    −5V at the start and after one hour. Read them with the case open, then close it. A0 has moved by less
    than 30 mV (my own limit), and nothing on the board is too hot to touch.
    - If it moved more, but by 0.4 of what −5V moved: look at U1 and U3. If not: at U2.

## Probe

Only an ORP probe. Never a pH, oxygen or conductivity probe: they fit J2 and can read as a normal ORP. The
beaker stands on wood or plastic, with no earthed heater, stirrer or thermocouple in it.

11. Switch off, take the BNC lead out, put the probe in, its tip in the ORP standard. Switch on and wait
    until A0 moves by less than 5 mV in 10 s. ORP = (S − A0) / 0.667 agrees with the standard's label, for
    this probe's kind of reference and the room's temperature, within 30 mV (my own limit).
    - Near 0 mV: the probe, its plug or its cable is shorted. A0 wanders and never settles: it is open.
      Off by more, but steady: clean the probe as its maker says, and try again.
12. Leave it in the standard and pull the USB cable out: A0 moves by less than 20 mV (my own limit). If it
    jumps, a current flows through the probe to earth: find what earths the beaker. In both cases switch
    off, take the probe out, rinse it, and store it as its maker says.

**A board that passes this page is still not ready for** a tank: read "Probes in one tank" in the README
first. The test sketch has no calibration and no averaging over the mains, and the bus lines SDA, SCL, INT
and SYNC have not been tested.

## Results

| What | Expected | Read | Date |
| --- | --- | --- | --- |
| Board number, sketch, instruments, probe, standard | | | |
| 3: +5V comes, reads, goes | 7.1 to 8.1 V, 4.95 to 5.10 V, 6.1 to 7.4 V | | |
| 3: −5V | −4.8 to −5.1 V | | |
| 5: peak on +5V | under 5.5 V | | |
| 6: S, input shorted | 1.85 to 2.1 V | | |
| 7: both ways round | 0.65 to 0.68 | | |
| 10: A0 after an hour | within 30 mV | | |
| 11: ORP and the standard's label | within 30 mV | | |
| 8, 9 and 12: as written | yes | | |
