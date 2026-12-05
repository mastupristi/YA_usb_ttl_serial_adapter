# Circuit description

English | [Italiano](design.it.md)

This document describes the circuit of the adapter and the reasons for each design decision. The components and their alternatives are in [component-selection.en.md](component-selection.en.md).

**Status:** the design is complete. Nobody has built or tested this revision yet. The values of voltage and current in this document are calculations from the datasheets, not measurements.

## Range of use

- **Targets from 1.8 V to 5 V.** The target supply goes to pin 1 of J2 (VEXT). The window that accepts VEXT is 1.6-5.6 V (nominal).
- **The adapter does not supply power to the target.** VEXT is an input.
- **Without VEXT** (pin 1 not connected, or VEXT out of the window), the target side of the translator operates at 3.3 V. Thus the adapter also operates with targets that have no VCC wire, but TX then goes to 3.3 V also if the target is off.
- **Do not apply more than 5.5 V to VEXT** (absolute maximum of U3: 6 V).
- **The adapter is not isolated:** the ground of the target connects to the ground of the PC.

## Structure

```
USB-C ── FB1 ── VBUS ── FT232RNL (U1) ── TX_3V3/RX_3V3 ── NXU0202 (U2) ── TX/RX ── J2
                 │        └─ 3V3OUT = +3V3 ── U2 VCCA          │ VCCB = VCC_TTL
                 │                                             │
                 └─ LM393 (U4) + CJ431 (U5) ── PR1 ── TPS2116 (U3) ── VCC_TTL
                     window on VEXT              VIN1 = VEXT (J2.1), VIN2 = +3V3
```

- **U1 (FT232RNL)** is bus-powered (VCC from VBUS) and uses its internal oscillator. VCCIO is on its own 3.3 V output (3V3OUT), as FTDI recommends.
- **U2 (NXU0202)** has two supplies. Side A (VCCA) is at +3V3, side B (VCCB) is at VCC_TTL. The FT232RNL never connects directly to the target.
- **U3 (TPS2116)** supplies VCC_TTL: from VEXT (VIN1) or from +3V3 (VIN2).
- **U4 (LM393) and U5 (CJ431)** make the window detector that tells U3 which input to use.

## Sheet "VREF select": VCC_TTL source

### Power multiplexer

U3 operates in manual mode: MODE is connected to +3V3.

- PR1 above 1 V: VCC_TTL = VIN1 = VEXT.
- PR1 low: VCC_TTL = VIN2 = +3V3.

R11 (1 MΩ) pulls PR1 up to VEXT. If VEXT is in the window, PR1 is high and the target side uses VEXT. If VEXT is out of the window, Q2 or Q3 (2N7002) pulls PR1 low. If VEXT is not connected, PR1 is low through Q2 (VEXT under the low threshold).

The TPS2116 blocks the reverse current between its inputs. During a change of input it opens the old path before it closes the new one (TPS2116 datasheet). Thus VEXT never supplies +3V3, and +3V3 never supplies the target.

The ST output of U3 (open drain, R12 100 kΩ to +3V3) gives EXT_SEL. EXT_SEL drives Q1 (MMBT3904) and LED D4: D4 is on when VCC_TTL comes from VEXT. Q1 gets its base current from +3V3, thus D4 takes no current from the target.

### Window detector

- **Reference:** U5 (CJ431, 2.5 V ±0.5 %) is supplied from VBUS through R18 (1.5 kΩ). R19/R20 (10 kΩ / 3.3 kΩ) give VREF = 0.620 V.
- **Divider on VEXT:** R13 (220 kΩ) and R14-R17 (49.9 k + 49.9 k + 18 k + 22 k). SENSE_UV = 0.389 × VEXT goes to U4A, SENSE_OV = 0.111 × VEXT goes to U4B.
- **U4A** (low threshold): its output UV_FLT goes high when VEXT is under the low threshold. UV_FLT turns on Q2.
- **U4B** (high threshold): its output OV_FLT goes high when VEXT is above the high threshold. OV_FLT turns on Q3.
- **Hysteresis:** R23 (1 MΩ) from UV_FLT to VREF, R24 (10 MΩ) from OV_FLT to SENSE_OV.
- U4 and its pull-up resistors R21/R22 (100 kΩ) are supplied from VBUS, thus the gates of Q2/Q3 get 4.75-5.25 V.

Thresholds on VEXT (from the note on the schematic):

| Threshold | Nominal | Worst case |
|---|---|---|
| Low, VEXT rising (VEXT used) | 1.622 V | 1.44-1.67 V |
| Low, VEXT falling (back to +3V3) | 1.594 V | |
| High, VEXT rising (back to +3V3) | 5.585 V | 5.05-5.76 V |
| High, VEXT falling (VEXT used) | 5.429 V | |

The worst case includes the offset and the bias current of the LM393, the 0.5 % of the CJ431, the 1 % resistors and VBUS from 4.75 V to 5.25 V. A target at 1.8 V −5 % (1.71 V) is always accepted. Some edges of the worst case are outside the 1.6-5.5 V range of the TPS2116 and of the NXU0202: this is accepted, because the targets operate at 1.8-5 V nominal.

### Current from the target

- Divider: approximately 5 µA at 1.8 V and 14 µA at 5 V.
- U3: 3.6 µA maximum. U2 side B: 3 µA maximum.
- Plus the current that TX and the pull-up R6 give to the target.

### USB cable disconnected

With the target on and the USB cable disconnected:

- MODE of U3 is at 0 V and PR1 is at VEXT (through R11): U3 is off and its output is in high impedance. VCC_TTL does not get power from the target.
- U2 isolates its pins when one of its supplies is missing (Ioff).
- U4 is not supplied, but its inputs get VEXT through the divider. The onsemi datasheet limits the input voltage to the supply voltage. R13 (220 kΩ) limits the current to approximately 25 µA. This is accepted (refer to [component-selection.en.md](component-selection.en.md), "Comparator").

## Translator and signals

- **TX:** U1 TXD (TX_3V3) → U2 A1 → U2 YB1 → J2.3.
- **RX:** J2.2 → U2 B2 → U2 YA2 → U1 RXD (RX_3V3).
- **R5** (10 kΩ to +3V3) keeps OE of U2 high: the translator is always on.
- **R6** (100 kΩ, RX to VCC_TTL) keeps RX high when nothing is connected. Without it, the internal pull-down of the NXU0202 (6.5 MΩ) keeps RX low: the FT232RNL sees a continuous break and the PC can receive 0x00 bytes. The NXU0202 datasheet requires an external pull-up of 1 MΩ or less.
- **R4** (10 kΩ, RX_3V3 to +3V3) on the FT232RNL side.

## USB and power

- **USB-C:** J1, USB 2.0 Full Speed. R9/R10 (5.1 kΩ) from CC1/CC2 to GND: the host gives the default USB current.
- **FB1** (ferrite bead, 600 Ω at 100 MHz, 200 mA) between the VBUS of the connector and the VBUS of the board.
- **C1/C2** (100 nF + 10 µF) on VBUS, next to pin 20 (VCC) of U1 on the PCB. **C3** (100 nF) on 3V3OUT, **C4** (100 nF) on +3V3 at U2, **C5/C6** on VCC_TTL, **C7** on VEXT at U3, **C8** on VBUS at U4.
- The 47 pF capacitors on USBDP/USBDM of the FTDI reference circuit are optional EMI filters: they are not fitted.

## LEDs

All the LEDs are red, 0603 (KT-0603R).

| LED | Signal | Resistor | Current |
|---|---|---|---|
| D1 | VBUS | R1 10 kΩ | approximately 0.32 mA |
| D2 | TX activity, CBUS0 (TXL) | R2 300 Ω | approximately 4-5 mA, only during the transfer |
| D3 | RX activity, CBUS1 (RXL) | R3 300 Ω | approximately 4-5 mA, only during the transfer |
| D4 | EXT_SEL, through Q1 | R7 3.3 kΩ | approximately 0.36 mA |

The currents of D1 and D4 are intentionally low. Another board of the same author (FlexiSwitch-USB) has a green power LED at approximately 0.07 mA, and it is well visible. The red LED gives approximately 5 times less light for each mA (catalog data at the test current). Thus approximately 0.35 mA is sufficient. Low currents also decrease the current in USB suspend.

## USB suspend current

The USB specification permits 2.5 mA in suspend for a bus-powered device. This adapter takes approximately 2.6 mA (typical, without a target) to 3.8 mA (worst case):

- R18 + U5: 1.7-1.8 mA, always on. The CJ431 needs up to 1 mA of minimum cathode current.
- U4: 0.4 mA typical, 1 mA maximum.
- D1: 0.32 mA. R21/R22: 0.1 mA. U1 in suspend: 70-100 µA.
- D4: 0.36-0.42 mA when VEXT is in use.

This is accepted for a bench tool: the usual hosts do not apply this limit. A reference with a lower minimum current (TLV431, LM4041) would remove approximately 1.5 mA, but it is an Extended part on JLCPCB ([component-selection.en.md](component-selection.en.md), "Voltage reference").

## Accepted limits

The schematic review found these items. They are accepted for a bench tool:

| Item | Why it is accepted |
|---|---|
| No ESD protection on J1 and J2 | Bench use. ESD arrays need space on a 38.8 × 19 mm board. The ICs have 1.5-2.5 kV HBM. |
| No over-voltage or reverse-voltage protection on VEXT | Bench use with known targets. The silkscreen shows `1.8~5V`. A zener clamp gives protection only against small over-voltages. |
| Worst-case window edges out of 1.6-5.5 V | The targets operate at 1.8-5 V nominal. |
| LM393 inputs above its supply with USB disconnected | R13 limits the current to approximately 25 µA. The TI LM393 permits it, but it is Extended. |
| Suspend current over 2.5 mA | Hosts do not apply the limit. A lower-current reference is Extended. |
| TX at 3.3 V without VEXT | Intentional: the adapter operates also with targets without a VCC wire. |

## PCB

- 38.8 × 19 mm, 2 layers, 1.6 mm. All the components are on the top side.
- J2 is on the short side opposite to J1.
- All the footprints are standard IPC (R/C 0402, LED/C 0603), not the HandSolder versions, for JLCPCB assembly.
- DRC with schematic parity: no errors and no warnings.

## Bench checks

When the first boards are available:

1. Window thresholds: increase and decrease VEXT slowly and record when D4 goes on and off (expected: 1.62 V / 1.59 V and 5.59 V / 5.43 V).
2. VCC_TTL with VEXT at 1.8 V, 3.3 V and 5 V, and without VEXT (3.3 V).
3. Current from VEXT: expected 10-20 µA with the lines at rest.
4. USB disconnected, target on: VCC_TTL must stay at 0 V, and no current must go into the FT232RNL.
5. Data at 115200 baud and at 1-3 Mbaud with targets at 1.8 V and at 5 V.
6. USB suspend current (expected 2.6-3.8 mA).
7. Brightness of D1 and D4.
