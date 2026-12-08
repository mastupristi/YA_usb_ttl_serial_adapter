# USB-TTL serial adapter, 1.8 V to 5 V

English | [Italiano](README.it.md)

**An open hardware USB-to-TTL serial adapter with the FTDI FT232RNL and a USB-C connector. The TTL level comes from the target, from 1.8 V to 5 V, with no jumpers or switches.**

![Rendering of the board](img/rendering.png)

## Status

The design is complete: schematic, PCB layout and JLCPCB production files. ERC and DRC (with schematic parity) have no errors and no warnings. **Nobody has built or tested this revision yet.** The values of voltage and current in the documentation are calculations from the datasheets, not measurements.

## Motivation

There are many USB-to-TTL adapters on the market, for example:

- [AZDelivery FT232RL Adapter](https://www.amazon.it/AZDelivery-FT232RL-Adattatore-convertitore-Gratuito/dp/B01N9RZK6I)
- [DSD TECH SH-U09C2 Adapter](https://www.amazon.it/DSD-TECH-SH-U09C2-Adattatore-Programmazione/dp/B07TXVRQ7V/)

Most of them have a jumper or a switch for the voltage level. If you forget to set it, or you do not know the voltage of the target, you can cause damage to the target.

This adapter takes the level from the target. Connect the supply of the target to the VCC pin, and the TX and RX signals operate at that voltage.

## Key features

- **FTDI FT232RNL** USB-serial bridge, bus-powered, with its internal oscillator.
- **TTL levels from 1.8 V to 5 V**, from the VCC pin of the connector. **No jumpers or switches.**
- **Nexperia NXU0202** dual-supply level translator. Side A is at 3.3 V (FT232RNL), side B is at the target voltage. The FT232RNL never connects directly to the target.
- **Window detector** (LM393 + CJ431) and **power multiplexer** (TI TPS2116): if the VCC pin is in the window 1.6-5.6 V, the target side of the translator uses that voltage. If not (pin not connected, or voltage out of the window), it uses the internal 3.3 V.
- **The adapter does not supply power to the target.** The VCC pin is an input. The adapter takes approximately 10-20 µA from it.
- With the USB cable disconnected, the target does not supply power to the adapter: the power multiplexer is off and the translator isolates its pins.
- Only **TX** and **RX** (no RTS/CTS or other control signals).
- **Four red LEDs**: USB power (VBUS), TX and RX activity, external voltage in use (VCC).
- **USB-C** receptacle (USB 2.0 Full Speed).
- PCB of **38.8 × 19 mm**, 2 layers, components on the top side only.
- Every symbol has the fields for **JLCPCB assembly** (LCSC code, manufacturer part number). The components are JLCPCB **Basic or Preferred** where possible: [doc/component-selection.en.md](doc/component-selection.en.md) gives the reasons.

## TTL connector

One 1×4 pin header, 2.54 mm pitch (J2):

| Pin | Signal | Direction | Connect to |
|---|---|---|---|
| 1 | VCC (VEXT) | input | supply of the target, 1.8-5 V |
| 2 | RX | input to the adapter | TX of the target |
| 3 | TX | output of the adapter | RX of the target |
| 4 | GND | - | GND of the target |

- The silkscreen shows `1.8~5V` at pin 1 and `GND` at pin 4.
- RX and TX are the signals of the adapter. Connect them crossed to the target.
- J2 is not in the BOM: JLCPCB does not assemble it, solder it by hand.
- If you do not connect pin 1, TX and RX operate at 3.3 V.
- **Do not apply more than 5.5 V to pin 1.** There is no over-voltage protection: the absolute maximum of the power multiplexer is 6 V.

## LEDs

| LED | Silkscreen | On when |
|---|---|---|
| D1 | VBUS | the USB cable supplies power |
| D2 | TX | the adapter transmits (FT232RNL CBUS0) |
| D3 | RX | the adapter receives (FT232RNL CBUS1) |
| D4 | VCC | the target side uses the voltage of pin 1 (VEXT in the window) |

D1 and D4 operate at approximately 0.35 mA. This is sufficient for an indicator LED and keeps the current low (refer to [doc/design.en.md](doc/design.en.md)).

## Limits

The design accepts these limits for a bench tool. [doc/design.en.md](doc/design.en.md) gives the details.

- No ESD protection on the USB connector and on the TTL connector.
- No over-voltage or reverse-voltage protection on VCC (pin 1).
- The window thresholds have a tolerance: the worst case is 1.44-1.67 V for the low threshold and 5.05-5.76 V for the high threshold.
- In USB suspend, the adapter takes approximately 2.6-3.8 mA, more than the 2.5 mA of the USB specification.
- Without a voltage on pin 1, TX goes to 3.3 V also if the target is off.

## Manufacturing (JLCPCB)

The files for JLCPCB are in [`usb_uart_1V8/production/`](usb_uart_1V8/production/):

- [`usb_uart_1V8_1.0.zip`](usb_uart_1V8/production/usb_uart_1V8_1.0.zip): Gerber and drill files, ready to upload;
- [`bom.csv`](usb_uart_1V8/production/bom.csv): bill of materials with the LCSC codes;
- [`positions.csv`](usb_uart_1V8/production/positions.csv): component positions for the assembly (top side only);
- [`designators.csv`](usb_uart_1V8/production/designators.csv) and [`netlist.ipc`](usb_uart_1V8/production/netlist.ipc).

Two layers, 1.6 mm. The files come from the [Fabrication Toolkit](https://github.com/bennymeg/Fabrication-Toolkit) plugin of KiCad. **Before you order, examine the stock and the class (Basic, Preferred, Extended) of each part on jlcpcb.com:** they change. Four part numbers are Extended: FT232RNL, NXU0202, TPS2116 and USB-C receptacle ([doc/component-selection.en.md](doc/component-selection.en.md)).

## Documentation

| Document | Contents |
|---|---|
| [doc/design.en.md](doc/design.en.md) | The circuit, the window thresholds, power, LEDs, limits, bench checks |
| [doc/component-selection.en.md](doc/component-selection.en.md) | Components, reasons and alternatives with LCSC codes, JLCPCB assembly cost |

Each document is also available in Italian (`.it.md`).

## Repository contents

- [`usb_uart_1V8/`](usb_uart_1V8/): KiCad 10 project (schematic with the sheet "VREF select", PCB, local libraries);
- [`usb_uart_1V8/production/`](usb_uart_1V8/production/): JLCPCB files;
- [`doc/`](doc/): documentation;
- [`img/`](img/): rendering of the board.

## Design tools

KiCad 10.0.

## License

This project is licensed under the **CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2)**. Refer to the [LICENSE](LICENSE) file.

## Acknowledgments

This project was inspired by the analysis in this blog post:
[https://www.electrothinks.com/2024/02/ft232rl-usb-to-serial-uart-module.html](https://www.electrothinks.com/2024/02/ft232rl-usb-to-serial-uart-module.html)

## Contributions

Open an issue or a pull request for errors, suggestions and test results. Results of tests on a real board are particularly useful.
