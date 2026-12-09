# Componenti

[English](component-selection.en.md) | Italiano

Questo documento elenca i componenti della scheda, la ragione di ogni scelta e le alternative esaminate. [design.it.md](design.it.md) descrive come funziona il circuito. La distinta completa per JLCPCB è in [`usb_uart_1V8/production/bom.csv`](../usb_uart_1V8/production/bom.csv).

## Criterio: costo del montaggio da JLCPCB

La scheda è per piccole serie, 5-20 pezzi, montate da JLCPCB (montaggio Economic). Su serie così piccole le spese del montaggio possono costare più dei componenti:

- i componenti **Basic e Preferred** non hanno costo di caricamento;
- ogni codice **Extended** ha un costo di caricamento di circa 3 USD per ordine (listino JLCPCB, montaggio Economic, fine 2026). Su 5 schede un componente Extended aggiunge circa 0,60 USD a scheda, anche se il componente costa 0,06 USD.

Quindi la regola del progetto è: **un componente Basic o Preferred quando fa il lavoro; un Extended solo quando nessun componente senza costo di caricamento fa la stessa cosa.**

Quattro codici montati da JLCPCB sono Extended, e per loro non c'è un sostituto Basic o Preferred:

| Rif. | Componente | Perché Extended |
|---|---|---|
| U1 | FTDI FT232RNL | il ponte USB-seriale scelto per il progetto |
| U2 | Nexperia NXU0202 | JLCPCB non ha traslatori a doppia alimentazione Basic o Preferred |
| U3 | TI TPS2116 | commutatore di alimentazione, vedi sotto |
| J1 | connettore USB-C SHOU HAN | connettore |

Il pin header J2 non è nella distinta base: è a foro passante e si salda a mano (JLCPCB lo farebbe pagare come montaggio a foro passante, oltre alla tassa Extended).

Tutti gli altri componenti (resistenze, condensatori, LED, ferrite, transistor, LM393, CJ431) sono Basic o Preferred. Ogni scelta qui sotto risponde alla domanda "aggiunge un quinto componente Extended?".

Prezzi, giacenze e classi cambiano. **Controllarli su jlcpcb.com prima di ogni ordine.** I costi in questo documento sono indicativi (prezzi JLCPCB di novembre-dicembre 2026).

## Ponte USB-seriale

| Componente | LCSC | Package | Classe |
|---|---|---|---|
| **FTDI FT232RNL-REEL (usato)** | C5246810 | SSOP-28 | Extended |
| FTDI FT232RNL-TUBE | C6950348 | SSOP-28 | Extended |

Il FT232RNL è una versione attuale della famiglia FT232R, nello stesso package SSOP-28 del FT232RL. È il componente più caro della scheda e la sua giacenza su JLCPCB a volte è bassa. L'autore lo tiene per scelta: controllare la giacenza prima di ogni ordine.

Le due righe sono lo stesso chip, cambia solo la confezione. La versione in bobina (REEL) di solito è a magazzino. La versione in tubetto (TUBE) di solito non lo è: va preordinata (minimo 3 pezzi) e finisce nella libreria personale "My Parts" di JLCPCB, da cui la usa l'ordine PCBA. Il prezzo del preordine è solo una stima: a dicembre 2026 era di circa 3,0 € al pezzo, ma il preventivo finale è stato di 6,47 €, più del REEL (circa 6,2 USD al pezzo da 10 in su). Per questo la scheda usa il REEL.

## Traslatore di livello

| Componente | LCSC | Package | Classe | Stesso footprint |
|---|---|---|---|---|
| **Nexperia NXU0202DCH (usato)** | C42863614 | VSSOP-8 2,3 × 2 mm | Extended | - |
| TI TXU0202DCU | C5186957 | VSSOP-8 2,3 × 2 mm | Extended | Sì |
| 2 × TI SN74LVC1T45DBVR | C7843 | SOT-23-6 | Extended | No |
| Traslatore discreto con BSS138 | - | SOT-23 | Basic | No |

- Le prime versioni della scheda usavano il **TI TXU0202**. Il **NXU0202** ha la stessa piedinatura e lo stesso package, un campo di alimentazione più ampio (0,9-5,5 V su ogni lato, TXU0202: 1,1-5,5 V) e le stesse funzioni: isolamento Ioff, modo sospeso quando manca un'alimentazione, ingressi a trigger di Schmitt con pull-down interno. Costa circa un quinto (0,16 USD contro 0,74 USD), quindi circa 3, 5 o 10 USD in meno su 5, 10 o 20 schede. Sono entrambi Extended: JLCPCB non ha traslatori nelle classi senza costo di caricamento.
- **2 × SN74LVC1T45:** stesso prezzo di un NXU0202, ma due integrati, un altro footprint e nessun pull-down sugli ingressi.
- **Traslatore discreto con BSS138 (scartato):** le resistenze di pull-up prelevano corrente dal target a ogni bit a 0, e non c'è isolamento quando un lato non è alimentato. Sono proprio le due funzioni che servono a questo adattatore.
- **Nessun traslatore (scartato):** alimentare il VCCIO del FT232RNL direttamente da VCC_TTL fa risparmiare un componente Extended. Ma allora il target può alimentare il FT232RNL attraverso i suoi diodi di protezione quando il cavo USB è scollegato, e il FT232RNL è specificato solo da 1,8 V. Il traslatore tiene il FT232RNL a 3,3 V e isolato.

## Scelta di VCC_TTL: commutatore di alimentazione

| Componente | LCSC | Package | Classe |
|---|---|---|---|
| **TI TPS2116DRLR (usato)** | C3235557 | SOT-583 | Extended |
| Discreto: P-MOSFET back-to-back + transistor NPN | - | SOT-23 | Basic |

La prima idea per la commutazione era **discreta**: P-MOSFET back-to-back per ogni ingresso, transistor NPN e un diodo per la soglia. È stata scartata:

- la soglia dipende dal diodo e dalla VBE del transistor: circa ±0,1 V da pezzo a pezzo e −2 mV/°C ciascuno, quindi una soglia a 1,75 V non si può garantire;
- anche il ramo del 3,3 V vuole MOSFET back-to-back, altrimenti la corrente di un target a 5 V rientra nel 3,3 V del FT232RNL;
- a VGS = −1,75 V servono P-MOSFET con tensione di soglia bassa e garantita;
- in tutto circa 4 P-MOSFET, 2 NPN e 10 resistenze.

Il **TPS2116** (1,6-5,5 V, modo manuale) blocca la corrente inversa e commuta tra gli ingressi in modo break-before-make, senza MOSFET esterni. Si alimenta dall'ingresso più alto e preleva da VEXT al massimo 3,6 µA.

## Scelta di VCC_TTL: rilevatore a finestra

Sono state progettate e confrontate due varianti, con lo stesso TPS2116:

| | A: TI TPS3700 | **B: LM393 + CJ431 (usata)** |
|---|---|---|
| Componenti | TPS3700DDCR (C33002, Extended) + 6 passivi | LM393, CJ431, 2 × 2N7002 + circa 14 passivi, tutti Basic o Preferred |
| Riferimento | interno, 400 mV ±1 % | CJ431 2,5 V ±0,5 %, diviso a 0,620 V |
| Soglie, caso peggiore | 1,55-1,68 V / 5,23-5,58 V (circa ±4 %) | 1,44-1,67 V / 5,05-5,76 V (circa ±7 %) |
| Corrente da VEXT a 5 V | circa 4 µA | circa 14 µA |
| Componenti Extended in più | 1 (costo di caricamento + 1,3-1,5 USD a scheda) | 0 |
| Costo per ordine | circa 10, 15 o 25 USD in più su 5, 10 o 20 schede | - |

- **A (TPS3700)** ha soglie migliori e metà dei componenti. Costa di più, soprattutto per il prezzo del TPS3700 e il suo costo di caricamento.
- **B (LM393 + CJ431)** ha soglie più larghe, ma bastano per uno strumento da banco: un target a 1,8 V −5 % (1,71 V) è sempre accettato. Il punto debole della B era la soglia alta, quando il FT232RNL era direttamente su VCC_TTL (limite 5,25 V). Con il NXU0202 il limite è 5,5 V, e la soglia alta è salita a 5,585 V nominali.
- **Il progetto usa la B**, per il costo. Lo schema della variante A non è in questo repository.

Sono stati esaminati altri rilevatori a finestra e comparatori. Nessuno costa meno della B:

| Componente | Nota |
|---|---|
| TPS3700DSER (WSON) | stesso integrato, giacenza minima, package WSON 1,5 × 1,5 mm |
| TLV6700 | rilevatore a finestra equivalente, costa più del TPS3700 |
| TPS3710 / TPS3711, TLV3011 | un comparatore con riferimento: ne servono due |
| MCP65R41 | comparatore con riferimento, giacenza minima |
| TLV1702, LMV393 (+ CJ431) | non migliori del LM393 per offset e corrente di polarizzazione, ed Extended |
| Cloni CMOS del LM393 | Extended, e di solito senza datasheet su JLCPCB |

## Comparatore

| Componente | LCSC | Package | Classe | Stesso footprint |
|---|---|---|---|---|
| **onsemi LM393DR2G (usato)** | C7955 | SOIC-8 | Basic | - |
| TI LM393DR | C67470 | SOIC-8 | Extended | Sì |

La review dello schema ha trovato una differenza tra i due. Con il cavo USB scollegato e il target acceso, VEXT pilota gli ingressi del LM393 attraverso il partitore mentre il LM393 non è alimentato. Il datasheet onsemi limita la tensione degli ingressi alla tensione di alimentazione. Il datasheet TI permette ingressi fino a 36 V, indipendentemente dall'alimentazione.

I due componenti costano uguale (circa 0,06 USD). Il TI è Extended, quindi aggiunge circa 3 USD a ogni ordine. **Il progetto tiene l'onsemi:** R13 (220 kΩ) limita la corrente negli ingressi a circa 25 µA, e il rischio è basso per uno strumento da banco. Per usare il TI basta cambiare il codice LCSC: footprint e piedinatura sono gli stessi.

## Riferimento di tensione

| Componente | LCSC | Package | Classe |
|---|---|---|---|
| **JCET CJ431 (usato)** | C3113 | SOT-23 | Basic |
| TI TLV431 | vari | SOT-23 | Extended |
| LM4041 (1,225 V) | per esempio C67902 | SOT-23 | Extended |

Il CJ431 è l'unico riferimento di tensione senza costo di caricamento su JLCPCB. Vuole fino a 1 mA di corrente minima di catodo, quindi R18 (1,5 kΩ) preleva circa 1,7 mA da VBUS. È la parte più grande della corrente in sospensione USB (2,6-3,8 mA, limite 2,5 mA). Un TLV431 o un LM4041 vogliono circa 0,1 mA o meno e toglierebbero circa 1,5 mA, ma sono Extended. Il limite in sospensione non conta per uno strumento da banco, quindi il CJ431 resta.

**Piedinatura:** il JCET CJ431 in SOT-23 ha 1 = REF, 2 = K, 3 = A. Non è la piedinatura del TI TL431 nel package DBZ. Non sostituirlo con un componente che ha una piedinatura diversa.

## Protezioni (non montate)

| Funzione | Componente | LCSC | Classe | Decisione |
|---|---|---|---|---|
| ESD su D+, D−, VBUS di J1 e su VEXT, TX, RX di J2 | 2 × SRV05-4 (4 canali, 1 pF) | C7420376 | Preferred | non montato: spazio |
| ESD su USB | USBLC6-2SC6 | C2827654 e altri | Extended | non montato |
| Limitatore di sovratensione su VEXT | BZT52C5V6 (zener 5,6 V) + resistenza in serie | C19077402 | Preferred | non montato |

- **ESD:** due SRV05-4 (un solo codice, nessun costo di caricamento) proteggerebbero entrambi i connettori. Non sono montati per lo spazio: la scheda è 38,8 × 19 mm. Questa scelta riguarda lo spazio, non il costo. Gli integrati hanno 1,5-2,5 kV HBM.
- **Limitatore su VEXT:** uno zener con una resistenza in serie protegge solo da piccole sovratensioni. Con 12 V su VEXT lo zener brucia, a meno di aggiungere un PTC. In più la sua tolleranza (5,32-5,88 V) è vicina ai 6 V massimi assoluti del TPS2116. La serigrafia mostra il campo `1.8~5V`.

## LED

| Componente | LCSC | Package | Classe |
|---|---|---|---|
| **Hubei KENTO KT-0603R, rosso (usato)** | C2286 | 0603 | Basic |
| Hubei KENTO KT-0805G, verde | C2297 | 0805 | Basic |

- JLCPCB non ha LED verdi 0603 in classe Basic: solo Extended. Il verde KT-0805G è Basic, ma vuole un footprint più grande.
- Il LED verde dà circa 86 mcd/mA (430 mcd a 5 mA), il rosso circa 15 mcd/mA (300 mcd a 20 mA). Quindi il rosso vuole circa 5 volte la corrente di un verde per la stessa luminosità.
- Su un'altra scheda dell'autore un LED verde di alimentazione a circa 0,07 mA si vede bene. Quindi D1 e D4 lavorano a circa 0,35 mA: R1 = 10 kΩ (D1, da VBUS), R7 = 3,3 kΩ (D4, da +3V3 tramite Q1).

## Transistor

| Rif. | Componente | LCSC | Classe | Funzione |
|---|---|---|---|---|
| Q1 | JCET MMBT3904 | C20526 | Basic | comanda D4 da EXT_SEL |
| Q2, Q3 | JCET 2N7002 | C8545 | Basic | portano a massa PR1 di U3 in caso di guasto |

## Connettori

| Rif. | Componente | LCSC | Classe |
|---|---|---|---|
| J1 | SHOU HAN TYPE-C 16PIN 2MD(073) | C2765186 | Extended |
| J2 | XFCN PZ254V-11-04P, 1×4, 2,54 mm | C2691448 | Extended, fuori dalla distinta: da saldare a mano |

Il footprint di J1 è quello KiCad `USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal`. Pad, pioli e asole coincidono con il disegno del componente SHOU HAN. I pad dello schermo (SH) sono collegati a GND.

## Componenti passivi

- **Resistenze:** UNI-ROYAL 0402, 1 %, Basic o Preferred (serie `0402WGF...TCE`).
- **Condensatori:** Samsung 0402 100 nF X7R 16 V (CL05B104KO5NNNC, C1525, Basic); un 0603 10 µF X5R 25 V su VBUS (CL10A106MA8NRNC, C96446, Basic).
- **Ferrite:** Sunlord GZ1608D601TF (C1002, Basic), 600 Ω a 100 MHz, 200 mA.
- **Footprint:** IPC standard (`R_0402_1005Metric`, `C_0402_1005Metric`, `LED_0603_1608Metric`, `C_0603_1608Metric`), non le versioni HandSolder: JLCPCB monta tutti i componenti.
- Ogni simbolo ha il codice LCSC (`LCSC`, `JLCPCB Part#`) e il codice del costruttore (`Field6`).
