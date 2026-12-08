# Adattatore seriale USB-TTL, da 1,8 V a 5 V

[English](README.md) | Italiano

**Adattatore seriale USB-TTL open hardware con FTDI FT232RNL e connettore USB-C. Il livello TTL lo prende dal target, da 1,8 V a 5 V, senza ponticelli né selettori.**

![Rendering della scheda](img/rendering.png)

## Stato

Il progetto è completo: schema, layout del PCB e file di produzione per JLCPCB. ERC e DRC (con il confronto con lo schema) non hanno errori né avvisi. **Nessuno ha ancora costruito né provato questa revisione.** I valori di tensione e corrente nella documentazione sono calcoli dai datasheet, non misure.

## Motivazione

Sul mercato ci sono molti adattatori USB-TTL, per esempio:

- [AZDelivery FT232RL Adapter](https://www.amazon.it/AZDelivery-FT232RL-Adattatore-convertitore-Gratuito/dp/B01N9RZK6I)
- [DSD TECH SH-U09C2 Adapter](https://www.amazon.it/DSD-TECH-SH-U09C2-Adattatore-Programmazione/dp/B07TXVRQ7V/)

Quasi tutti hanno un ponticello o un selettore per il livello di tensione. Se ci si dimentica di impostarlo, o non si conosce la tensione del target, si può danneggiare il target.

Questo adattatore prende il livello dal target. Si collega l'alimentazione del target al pin VCC, e i segnali TX e RX lavorano a quella tensione.

## Caratteristiche principali

- Ponte USB-seriale **FTDI FT232RNL**, alimentato dal bus, con il suo oscillatore interno.
- **Livelli TTL da 1,8 V a 5 V**, presi dal pin VCC del connettore. **Nessun ponticello né selettore.**
- Traslatore di livello a doppia alimentazione **Nexperia NXU0202**. Il lato A è a 3,3 V (FT232RNL), il lato B alla tensione del target. Il FT232RNL non è mai collegato direttamente al target.
- **Rilevatore a finestra** (LM393 + CJ431) e **commutatore di alimentazione** (TI TPS2116): se il pin VCC è nella finestra 1,6-5,6 V, il lato target del traslatore usa quella tensione. Altrimenti (pin scollegato o tensione fuori finestra) usa il 3,3 V interno.
- **L'adattatore non alimenta il target.** Il pin VCC è un ingresso. L'adattatore ne preleva circa 10-20 µA.
- Con il cavo USB scollegato il target non alimenta l'adattatore: il commutatore è spento e il traslatore isola i suoi pin.
- Solo **TX** e **RX** (niente RTS/CTS né altri segnali di controllo).
- **Quattro LED rossi**: alimentazione USB (VBUS), attività TX e RX, tensione esterna in uso (VCC).
- Connettore **USB-C** (USB 2.0 Full Speed).
- PCB da **38,8 × 19 mm**, 2 strati, componenti solo sul lato superiore.
- Ogni simbolo ha i campi per il **montaggio da JLCPCB** (codice LCSC, codice del costruttore). I componenti sono JLCPCB **Basic o Preferred** dove possibile: le ragioni sono in [doc/component-selection.it.md](doc/component-selection.it.md).

## Connettore TTL

Un pin header 1×4 passo 2,54 mm (J2):

| Pin | Segnale | Direzione | Da collegare a |
|---|---|---|---|
| 1 | VCC (VEXT) | ingresso | alimentazione del target, 1,8-5 V |
| 2 | RX | ingresso dell'adattatore | TX del target |
| 3 | TX | uscita dell'adattatore | RX del target |
| 4 | GND | - | GND del target |

- La serigrafia mostra `1.8~5V` al pin 1 e `GND` al pin 4.
- RX e TX sono i segnali dell'adattatore: vanno incrociati con quelli del target.
- J2 non è nella distinta base: JLCPCB non lo monta, va saldato a mano.
- Se il pin 1 non è collegato, TX e RX lavorano a 3,3 V.
- **Non applicare più di 5,5 V al pin 1.** Non c'è protezione contro le sovratensioni: il massimo assoluto del commutatore è 6 V.

## LED

| LED | Serigrafia | Acceso quando |
|---|---|---|
| D1 | VBUS | il cavo USB alimenta la scheda |
| D2 | TX | l'adattatore trasmette (FT232RNL CBUS0) |
| D3 | RX | l'adattatore riceve (FT232RNL CBUS1) |
| D4 | VCC | il lato target usa la tensione del pin 1 (VEXT nella finestra) |

D1 e D4 lavorano a circa 0,35 mA. Basta per un LED di segnalazione e tiene bassa la corrente (vedi [doc/design.it.md](doc/design.it.md)).

## Limiti

Il progetto accetta questi limiti per uno strumento da banco. I dettagli sono in [doc/design.it.md](doc/design.it.md).

- Nessuna protezione ESD sul connettore USB e sul connettore TTL.
- Nessuna protezione contro sovratensione o inversione su VCC (pin 1).
- Le soglie della finestra hanno una tolleranza: nel caso peggiore 1,44-1,67 V per la soglia bassa e 5,05-5,76 V per quella alta.
- In sospensione USB l'adattatore assorbe circa 2,6-3,8 mA, più dei 2,5 mA della specifica USB.
- Senza tensione sul pin 1, TX va a 3,3 V anche se il target è spento.

## Produzione (JLCPCB)

I file per JLCPCB sono in [`usb_uart_1V8/production/`](usb_uart_1V8/production/):

- [`usb_uart_1V8_1.0.zip`](usb_uart_1V8/production/usb_uart_1V8_1.0.zip): Gerber e forature, pronti da caricare;
- [`bom.csv`](usb_uart_1V8/production/bom.csv): distinta base con i codici LCSC;
- [`positions.csv`](usb_uart_1V8/production/positions.csv): posizioni dei componenti per il montaggio (solo lato superiore);
- [`designators.csv`](usb_uart_1V8/production/designators.csv) e [`netlist.ipc`](usb_uart_1V8/production/netlist.ipc).

Due strati, 1,6 mm. I file vengono dal plugin [Fabrication Toolkit](https://github.com/bennymeg/Fabrication-Toolkit) di KiCad. **Prima di ordinare, controllare su jlcpcb.com la giacenza e la classe (Basic, Preferred, Extended) di ogni componente:** cambiano. Quattro codici sono Extended: FT232RNL, NXU0202, TPS2116 e connettore USB-C ([doc/component-selection.it.md](doc/component-selection.it.md)).

## Documentazione

| Documento | Contenuto |
|---|---|
| [doc/design.it.md](doc/design.it.md) | Il circuito, le soglie della finestra, alimentazione, LED, limiti, verifiche al banco |
| [doc/component-selection.it.md](doc/component-selection.it.md) | Componenti, ragioni e alternative con codici LCSC, costo del montaggio JLCPCB |

Ogni documento è disponibile anche in inglese (`.en.md`).

## Contenuto del repository

- [`usb_uart_1V8/`](usb_uart_1V8/): progetto KiCad 10 (schema con il foglio "VREF select", PCB, librerie locali);
- [`usb_uart_1V8/production/`](usb_uart_1V8/production/): file per JLCPCB;
- [`doc/`](doc/): documentazione;
- [`img/`](img/): rendering della scheda.

## Strumenti

KiCad 10.0.

## Licenza

Il progetto è distribuito con la licenza **CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2)**. Vedi il file [LICENSE](LICENSE).

## Ringraziamenti

Il progetto è nato dall'analisi di questo articolo:
[https://www.electrothinks.com/2024/02/ft232rl-usb-to-serial-uart-module.html](https://www.electrothinks.com/2024/02/ft232rl-usb-to-serial-uart-module.html)

## Contributi

Aprire una issue o una pull request per errori, suggerimenti e risultati di prove. Sono particolarmente utili i risultati delle prove su una scheda reale.
