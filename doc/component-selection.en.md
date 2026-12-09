# Components

English | [Italiano](component-selection.it.md)

This document gives the components of the board, the reason for each selection and the alternatives that were examined. [design.en.md](design.en.md) describes how the circuit operates. The full JLCPCB bill of materials is in [`usb_uart_1V8/production/bom.csv`](../usb_uart_1V8/production/bom.csv).

## Criteria: assembly cost at JLCPCB

The board is for a small run, 5-20 boards, assembled by JLCPCB (Economic assembly). On a run of this size, the fees of the assembly can cost more than the components:

- **Basic and Preferred** parts have no loading fee.
- Each **Extended** part number has a loading fee of approximately 3 USD for each order (JLCPCB price list, Economic assembly, end of 2026). On 5 boards, one Extended part adds approximately 0.60 USD to each board, also if the part itself costs 0.06 USD.

Thus the rule of the design is: **a Basic or Preferred part when it does the job; an Extended part only when there is no no-fee part that does the same job.**

Four part numbers that JLCPCB assembles are Extended, and there is no Basic or Preferred replacement for them:

| Ref | Part | Why Extended |
|---|---|---|
| U1 | FTDI FT232RNL | the USB-serial bridge selected for the project |
| U2 | Nexperia NXU0202 | JLCPCB has no Basic or Preferred dual-supply translator |
| U3 | TI TPS2116 | power multiplexer, see below |
| J1 | SHOU HAN USB-C receptacle | connector |

The J2 pin header is not in the BOM: it is through-hole and you solder it by hand (JLCPCB would charge it as through-hole assembly, in addition to the Extended fee).

All the other parts (resistors, capacitors, LEDs, ferrite bead, transistors, LM393, CJ431) are Basic or Preferred. Each decision below is about the question "does this add a fifth Extended part?".

Prices, stock and class change. **Examine them on jlcpcb.com before each order.** The cost values in this document are approximate (JLCPCB prices of November-December 2026).

## USB-serial bridge

| Component | LCSC | Package | Class |
|---|---|---|---|
| **FTDI FT232RNL-REEL (used)** | C5246810 | SSOP-28 | Extended |
| FTDI FT232RNL-TUBE | C6950348 | SSOP-28 | Extended |

The FT232RNL is a current version of the FT232R family, in the same SSOP-28 package as the FT232RL. It is the most expensive component of the board and its stock at JLCPCB is sometimes low. The author keeps it by choice: examine the stock before each order.

The two rows are the same chip in different packaging. The reel version (REEL) is usually in stock. The tube version (TUBE) usually is not: it must be pre-ordered (minimum 3 pieces) and goes into the personal JLCPCB "My Parts" library, from which the PCBA order uses it. The pre-order price is only an estimate: in December 2026 it was approximately 3.0 EUR a piece, but the final quote was 6.47 EUR, more than the REEL (approximately 6.2 USD a piece from 10 pieces). For this reason the board uses the REEL.

## Level translator

| Component | LCSC | Package | Class | Same footprint |
|---|---|---|---|---|
| **Nexperia NXU0202DCH (used)** | C42863614 | VSSOP-8 2.3 × 2 mm | Extended | - |
| TI TXU0202DCU | C5186957 | VSSOP-8 2.3 × 2 mm | Extended | Yes |
| 2 × TI SN74LVC1T45DBVR | C7843 | SOT-23-6 | Extended | No |
| BSS138 discrete translator | - | SOT-23 | Basic | No |

- The first versions of the board used the **TI TXU0202**. The **NXU0202** has the same pinout and the same package, a wider supply range (0.9-5.5 V on each side, TXU0202: 1.1-5.5 V) and the same functions: Ioff isolation, suspend mode when one supply is missing, Schmitt-trigger inputs with internal pull-down. It costs approximately one fifth (0.16 USD against 0.74 USD), thus approximately 3, 5 or 10 USD less on 5, 10 or 20 boards. Both are Extended: JLCPCB has no translator in the no-fee classes.
- **2 × SN74LVC1T45:** the same price as one NXU0202, but two ICs, a different footprint, and no pull-down on the inputs.
- **BSS138 discrete translator (rejected):** the pull-up resistors take current from the target at each 0 bit, and there is no isolation when one side has no power. These are the two functions that this adapter needs.
- **No translator (rejected):** to supply the VCCIO of the FT232RNL directly from VCC_TTL saves one Extended part. But then the target can supply the FT232RNL through its protection diodes when the USB cable is disconnected, and the FT232RNL is specified only from 1.8 V. The translator keeps the FT232RNL at 3.3 V and isolated.

## VCC_TTL selection: power multiplexer

| Component | LCSC | Package | Class |
|---|---|---|---|
| **TI TPS2116DRLR (used)** | C3235557 | SOT-583 | Extended |
| Discrete: back-to-back P-MOSFETs + NPN transistors | - | SOT-23 | Basic |

The first idea for the selection was **discrete**: P-MOSFETs back to back for each input, NPN transistors and a diode for the threshold. It was rejected:

- the threshold depends on the diode and on the VBE of the transistor: approximately ±0.1 V from part to part and −2 mV/°C each, thus a threshold of 1.75 V cannot be guaranteed;
- the 3.3 V path needs back-to-back MOSFETs too, or the current from a 5 V target goes back into the 3.3 V of the FT232RNL;
- at VGS = −1.75 V, the P-MOSFETs need a low and guaranteed threshold voltage;
- in total approximately 4 P-MOSFETs, 2 NPN and 10 resistors.

The **TPS2116** (1.6-5.5 V, manual mode) blocks the reverse current and makes a break-before-make change between its inputs, with no external MOSFETs. It takes its supply from the higher input, and takes at most 3.6 µA from VEXT.

## VCC_TTL selection: window detector

Two variants were designed and compared, with the same TPS2116:

| | A: TI TPS3700 | **B: LM393 + CJ431 (used)** |
|---|---|---|
| Parts | TPS3700DDCR (C33002, Extended) + 6 passives | LM393, CJ431, 2 × 2N7002 + approximately 14 passives, all Basic or Preferred |
| Reference | internal, 400 mV ±1 % | CJ431 2.5 V ±0.5 %, divided to 0.620 V |
| Thresholds, worst case | 1.55-1.68 V / 5.23-5.58 V (approximately ±4 %) | 1.44-1.67 V / 5.05-5.76 V (approximately ±7 %) |
| Current from VEXT at 5 V | approximately 4 µA | approximately 14 µA |
| Extended parts added | 1 (loading fee + 1.3-1.5 USD for each board) | 0 |
| Cost for each order | approximately 10, 15 or 25 USD more on 5, 10 or 20 boards | - |

- **A (TPS3700)** has better thresholds and half the components. It costs more, mostly because of the price of the TPS3700 and its loading fee.
- **B (LM393 + CJ431)** has wider thresholds, but they are sufficient for a bench tool: a 1.8 V target at −5 % (1.71 V) is always accepted. The weak point of B was the high threshold, when the FT232RNL was directly on VCC_TTL (limit 5.25 V). With the NXU0202 the limit is 5.5 V, and the high threshold moved up to 5.585 V nominal.
- **The design uses B**, for the cost. The schematic of variant A is not in this repository.

Other window detectors and comparators were examined. None is cheaper than B:

| Component | Note |
|---|---|
| TPS3700DSER (WSON) | same IC, small stock, WSON 1.5 × 1.5 mm package |
| TLV6700 | equivalent window detector, more expensive than the TPS3700 |
| TPS3710 / TPS3711, TLV3011 | one comparator with reference: two are necessary |
| MCP65R41 | comparator with reference, very small stock |
| TLV1702, LMV393 (+ CJ431) | not better than the LM393 on offset and bias current, and Extended |
| CMOS clones of the LM393 | Extended, and usually without a datasheet on JLCPCB |

## Comparator

| Component | LCSC | Package | Class | Same footprint |
|---|---|---|---|---|
| **onsemi LM393DR2G (used)** | C7955 | SOIC-8 | Basic | - |
| TI LM393DR | C67470 | SOIC-8 | Extended | Yes |

The schematic review found one difference between the two. With the USB cable disconnected and the target on, VEXT drives the inputs of the LM393 through the divider while the LM393 has no supply. The onsemi datasheet limits the input voltage to the supply voltage. The TI datasheet permits inputs up to 36 V, independently of the supply.

The two parts cost the same (approximately 0.06 USD). The TI part is Extended, thus it adds approximately 3 USD to each order. **The design keeps the onsemi part:** R13 (220 kΩ) limits the input current to approximately 25 µA, and the risk is low for a bench tool. To use the TI part, change only the LCSC code: the footprint and the pinout are the same.

## Voltage reference

| Component | LCSC | Package | Class |
|---|---|---|---|
| **JCET CJ431 (used)** | C3113 | SOT-23 | Basic |
| TI TLV431 | various | SOT-23 | Extended |
| LM4041 (1.225 V) | for example C67902 | SOT-23 | Extended |

The CJ431 is the only voltage reference without a loading fee on JLCPCB. It needs up to 1 mA of minimum cathode current, thus R18 (1.5 kΩ) takes approximately 1.7 mA from VBUS. This is the largest part of the USB suspend current (2.6-3.8 mA, limit 2.5 mA). A TLV431 or an LM4041 needs approximately 0.1 mA or less, and would remove approximately 1.5 mA, but each is Extended. The suspend limit is not important for a bench tool, thus the CJ431 stays.

**Pinout:** the JCET CJ431 in SOT-23 has 1 = REF, 2 = K, 3 = A. This is not the pinout of the TI TL431 in the DBZ package. Do not replace it with a part that has a different pinout.

## Protection (not fitted)

| Function | Component | LCSC | Class | Decision |
|---|---|---|---|---|
| ESD on D+, D−, VBUS of J1 and on VEXT, TX, RX of J2 | 2 × SRV05-4 (4 channels, 1 pF) | C7420376 | Preferred | not fitted: space |
| ESD on USB | USBLC6-2SC6 | C2827654 and others | Extended | not fitted |
| Over-voltage clamp on VEXT | BZT52C5V6 (5.6 V zener) + series resistor | C19077402 | Preferred | not fitted |

- **ESD:** two SRV05-4 (one code, no loading fee) would protect both connectors. They are not fitted because of the space: the board is 38.8 × 19 mm. This decision is about the space, not about the cost. The ICs have 1.5-2.5 kV HBM.
- **Clamp on VEXT:** a zener with a series resistor protects only against small over-voltages. With 12 V on VEXT, the zener burns unless a PTC is added. Also, its tolerance (5.32-5.88 V) is near the 6 V absolute maximum of the TPS2116. The silkscreen shows the range `1.8~5V`.

## LEDs

| Component | LCSC | Package | Class |
|---|---|---|---|
| **Hubei KENTO KT-0603R, red (used)** | C2286 | 0603 | Basic |
| Hubei KENTO KT-0805G, green | C2297 | 0805 | Basic |

- JLCPCB has no green 0603 LED in the Basic class: only Extended. The green KT-0805G is Basic, but it needs a larger footprint.
- The green LED gives approximately 86 mcd/mA (430 mcd at 5 mA), the red LED approximately 15 mcd/mA (300 mcd at 20 mA). Thus the red LED needs approximately 5 times the current of a green LED for the same brightness.
- A green power LED at approximately 0.07 mA is well visible on another board of the author. Thus D1 and D4 operate at approximately 0.35 mA: R1 = 10 kΩ (D1, from VBUS), R7 = 3.3 kΩ (D4, from +3V3 through Q1).

## Transistors

| Ref | Component | LCSC | Class | Function |
|---|---|---|---|---|
| Q1 | JCET MMBT3904 | C20526 | Basic | drives D4 from EXT_SEL |
| Q2, Q3 | JCET 2N7002 | C8545 | Basic | pull PR1 of U3 low for a fault |

## Connectors

| Ref | Component | LCSC | Class |
|---|---|---|---|
| J1 | SHOU HAN TYPE-C 16PIN 2MD(073) | C2765186 | Extended |
| J2 | XFCN PZ254V-11-04P, 1×4, 2.54 mm | C2691448 | Extended, not in the BOM: solder by hand |

The footprint of J1 is the KiCad `USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`. The pads, the pegs and the slots agree with the drawing of the SHOU HAN part. The shield pads (SH) connect to GND.

## Passive components

- **Resistors:** UNI-ROYAL 0402, 1 %, Basic or Preferred (the `0402WGF...TCE` series).
- **Capacitors:** Samsung 0402 100 nF X7R 16 V (CL05B104KO5NNNC, C1525, Basic); one 0603 10 µF X5R 25 V for VBUS (CL10A106MA8NRNC, C96446, Basic).
- **Ferrite bead:** Sunlord GZ1608D601TF (C1002, Basic), 600 Ω at 100 MHz, 200 mA.
- **Footprints:** standard IPC (`R_0402_1005Metric`, `C_0402_1005Metric`, `LED_0603_1608Metric`, `C_0603_1608Metric`), not the HandSolder versions: JLCPCB assembles all the parts.
- Every symbol has the LCSC code (`LCSC`, `JLCPCB Part#`) and the manufacturer part number (`Field6`).
