# Descrizione del circuito

[English](design.en.md) | Italiano

Questo documento descrive il circuito dell'adattatore e le ragioni di ogni scelta di progetto. I componenti e le loro alternative sono in [component-selection.it.md](component-selection.it.md).

**Stato:** il progetto è completo. Nessuno ha ancora costruito né provato questa revisione. I valori di tensione e corrente in questo documento sono calcoli dai datasheet, non misure.

## Campo d'uso

- **Target da 1,8 V a 5 V.** L'alimentazione del target va al pin 1 di J2 (VEXT). La finestra che accetta VEXT è 1,6-5,6 V (valori nominali).
- **L'adattatore non alimenta il target.** VEXT è un ingresso.
- **Senza VEXT** (pin 1 scollegato, o VEXT fuori finestra) il lato target del traslatore lavora a 3,3 V. Così l'adattatore funziona anche con target senza il filo VCC, ma TX va a 3,3 V anche se il target è spento.
- **Non applicare più di 5,5 V a VEXT** (massimo assoluto di U3: 6 V).
- **L'adattatore non è isolato:** la massa del target è collegata alla massa del PC.

## Struttura

```
USB-C ── FB1 ── VBUS ── FT232RNL (U1) ── TX_3V3/RX_3V3 ── NXU0202 (U2) ── TX/RX ── J2
                 │        └─ 3V3OUT = +3V3 ── U2 VCCA          │ VCCB = VCC_TTL
                 │                                             │
                 └─ LM393 (U4) + CJ431 (U5) ── PR1 ── TPS2116 (U3) ── VCC_TTL
                     finestra su VEXT            VIN1 = VEXT (J2.1), VIN2 = +3V3
```

- **U1 (FT232RNL)** è alimentato dal bus (VCC da VBUS) e usa il suo oscillatore interno. VCCIO è sulla sua uscita a 3,3 V (3V3OUT), come raccomanda FTDI.
- **U2 (NXU0202)** ha due alimentazioni. Il lato A (VCCA) è a +3V3, il lato B (VCCB) a VCC_TTL. Il FT232RNL non è mai collegato direttamente al target.
- **U3 (TPS2116)** alimenta VCC_TTL: da VEXT (VIN1) o da +3V3 (VIN2).
- **U4 (LM393) e U5 (CJ431)** formano il rilevatore a finestra che dice a U3 quale ingresso usare.

## Foglio "VREF select": sorgente di VCC_TTL

### Commutatore di alimentazione

U3 lavora in modo manuale: MODE è collegato a +3V3.

- PR1 sopra 1 V: VCC_TTL = VIN1 = VEXT.
- PR1 basso: VCC_TTL = VIN2 = +3V3.

R11 (1 MΩ) tira PR1 verso VEXT. Se VEXT è nella finestra, PR1 è alto e il lato target usa VEXT. Se VEXT è fuori finestra, Q2 o Q3 (2N7002) portano PR1 a massa. Se VEXT non è collegato, PR1 è basso tramite Q2 (VEXT sotto la soglia bassa).

Il TPS2116 blocca la corrente inversa tra i suoi ingressi. Quando cambia ingresso apre il percorso vecchio prima di chiudere quello nuovo (break-before-make, datasheet del TPS2116). Quindi VEXT non alimenta mai +3V3, e +3V3 non alimenta mai il target.

L'uscita ST di U3 (open drain, R12 100 kΩ verso +3V3) dà EXT_SEL. EXT_SEL comanda Q1 (MMBT3904) e il LED D4: D4 è acceso quando VCC_TTL viene da VEXT. Q1 prende la corrente di base da +3V3, quindi D4 non preleva corrente dal target.

### Rilevatore a finestra

- **Riferimento:** U5 (CJ431, 2,5 V ±0,5 %) è alimentato da VBUS tramite R18 (1,5 kΩ). R19/R20 (10 kΩ / 3,3 kΩ) danno VREF = 0,620 V.
- **Partitore su VEXT:** R13 (220 kΩ) e R14-R17 (49,9 k + 49,9 k + 18 k + 22 k). SENSE_UV = 0,389 × VEXT va a U4A, SENSE_OV = 0,111 × VEXT va a U4B.
- **U4A** (soglia bassa): la sua uscita UV_FLT va alta quando VEXT è sotto la soglia bassa. UV_FLT accende Q2.
- **U4B** (soglia alta): la sua uscita OV_FLT va alta quando VEXT è sopra la soglia alta. OV_FLT accende Q3.
- **Isteresi:** R23 (1 MΩ) da UV_FLT a VREF, R24 (10 MΩ) da OV_FLT a SENSE_OV.
- U4 e le sue resistenze di pull-up R21/R22 (100 kΩ) sono alimentati da VBUS, quindi i gate di Q2/Q3 ricevono 4,75-5,25 V.

Soglie su VEXT (dalla nota sullo schema):

| Soglia | Nominale | Caso peggiore |
|---|---|---|
| Bassa, VEXT che sale (VEXT usato) | 1,622 V | 1,44-1,67 V |
| Bassa, VEXT che scende (si torna a +3V3) | 1,594 V | |
| Alta, VEXT che sale (si torna a +3V3) | 5,585 V | 5,05-5,76 V |
| Alta, VEXT che scende (VEXT usato) | 5,429 V | |

Il caso peggiore comprende offset e corrente di polarizzazione del LM393, lo 0,5 % del CJ431, le resistenze all'1 % e VBUS da 4,75 V a 5,25 V. Un target a 1,8 V −5 % (1,71 V) è sempre accettato. Alcuni estremi del caso peggiore escono dal campo 1,6-5,5 V del TPS2116 e del NXU0202: è accettato, perché i target lavorano a 1,8-5 V nominali.

### Corrente prelevata dal target

- Partitore: circa 5 µA a 1,8 V e 14 µA a 5 V.
- U3: al massimo 3,6 µA. U2 lato B: al massimo 3 µA.
- In più la corrente che TX e il pull-up R6 danno al target.

### Cavo USB scollegato

Con il target acceso e il cavo USB scollegato:

- MODE di U3 è a 0 V e PR1 è a VEXT (tramite R11): U3 è spento e la sua uscita è in alta impedenza. VCC_TTL non riceve alimentazione dal target.
- U2 isola i suoi pin quando manca una delle alimentazioni (Ioff).
- U4 non è alimentato, ma i suoi ingressi ricevono VEXT attraverso il partitore. Il datasheet onsemi limita la tensione degli ingressi alla tensione di alimentazione. R13 (220 kΩ) limita la corrente a circa 25 µA. È accettato (vedi [component-selection.it.md](component-selection.it.md), "Comparatore").

## Traslatore e segnali

- **TX:** U1 TXD (TX_3V3) → U2 A1 → U2 YB1 → J2.3.
- **RX:** J2.2 → U2 B2 → U2 YA2 → U1 RXD (RX_3V3).
- **R5** (10 kΩ verso +3V3) tiene alto OE di U2: il traslatore è sempre attivo.
- **R6** (100 kΩ, da RX a VCC_TTL) tiene alto RX quando non è collegato niente. Senza, il pull-down interno del NXU0202 (6,5 MΩ) tiene basso RX: il FT232RNL vede un break continuo e il PC può ricevere byte 0x00. Il datasheet del NXU0202 chiede un pull-up esterno da 1 MΩ o meno.
- **R4** (10 kΩ, da RX_3V3 a +3V3) sul lato del FT232RNL.

## USB e alimentazione

- **USB-C:** J1, USB 2.0 Full Speed. R9/R10 (5,1 kΩ) da CC1/CC2 a massa: l'host dà la corrente USB di default.
- **FB1** (ferrite, 600 Ω a 100 MHz, 200 mA) tra il VBUS del connettore e il VBUS della scheda.
- **C1/C2** (100 nF + 10 µF) su VBUS, sul PCB accanto al pin 20 (VCC) di U1. **C3** (100 nF) su 3V3OUT, **C4** (100 nF) su +3V3 vicino a U2, **C5/C6** su VCC_TTL, **C7** su VEXT vicino a U3, **C8** su VBUS vicino a U4.
- I condensatori da 47 pF su USBDP/USBDM del circuito di riferimento FTDI sono filtri EMI facoltativi: non sono montati.

## LED

Tutti i LED sono rossi, 0603 (KT-0603R).

| LED | Segnale | Resistenza | Corrente |
|---|---|---|---|
| D1 | VBUS | R1 10 kΩ | circa 0,32 mA |
| D2 | attività TX, CBUS0 (TXL) | R2 300 Ω | circa 4-5 mA, solo durante il trasferimento |
| D3 | attività RX, CBUS1 (RXL) | R3 300 Ω | circa 4-5 mA, solo durante il trasferimento |
| D4 | EXT_SEL, tramite Q1 | R7 3,3 kΩ | circa 0,36 mA |

Le correnti di D1 e D4 sono basse di proposito. Un'altra scheda dello stesso autore (FlexiSwitch-USB) ha un LED verde di alimentazione a circa 0,07 mA, e si vede bene. Il LED rosso dà circa 5 volte meno luce per mA (dati di catalogo alla corrente di prova). Quindi circa 0,35 mA bastano. Correnti basse riducono anche la corrente in sospensione USB.

## Corrente in sospensione USB

La specifica USB permette 2,5 mA in sospensione per un dispositivo alimentato dal bus. Questo adattatore ne assorbe circa 2,6 mA (tipico, senza target) fino a 3,8 mA (caso peggiore):

- R18 + U5: 1,7-1,8 mA, sempre. Il CJ431 vuole fino a 1 mA di corrente minima di catodo.
- U4: 0,4 mA tipici, 1 mA massimo.
- D1: 0,32 mA. R21/R22: 0,1 mA. U1 in sospensione: 70-100 µA.
- D4: 0,36-0,42 mA quando VEXT è in uso.

È accettato per uno strumento da banco: gli host comuni non applicano questo limite. Un riferimento con corrente minima più bassa (TLV431, LM4041) toglierebbe circa 1,5 mA, ma su JLCPCB è Extended ([component-selection.it.md](component-selection.it.md), "Riferimento di tensione").

## Limiti accettati

La review dello schema ha trovato questi punti. Sono accettati per uno strumento da banco:

| Punto | Perché è accettato |
|---|---|
| Nessuna protezione ESD su J1 e J2 | Uso al banco. Gli array ESD vogliono spazio su una scheda da 38,8 × 19 mm. Gli integrati hanno 1,5-2,5 kV HBM. |
| Nessuna protezione contro sovratensione o inversione su VEXT | Uso al banco con target noti. La serigrafia mostra `1.8~5V`. Uno zener protegge solo da piccole sovratensioni. |
| Estremi della finestra nel caso peggiore fuori da 1,6-5,5 V | I target lavorano a 1,8-5 V nominali. |
| Ingressi del LM393 sopra la sua alimentazione a USB scollegata | R13 limita la corrente a circa 25 µA. Il LM393 TI lo permette, ma è Extended. |
| Corrente in sospensione oltre 2,5 mA | Gli host non applicano il limite. Un riferimento a corrente più bassa è Extended. |
| TX a 3,3 V senza VEXT | Voluto: l'adattatore funziona anche con target senza il filo VCC. |

## PCB

- 38,8 × 19 mm, 2 strati, 1,6 mm. Tutti i componenti sono sul lato superiore.
- J2 è sul lato corto opposto a J1.
- Tutti i footprint sono IPC standard (R/C 0402, LED/C 0603), non le versioni HandSolder, per il montaggio da JLCPCB.
- DRC con il confronto con lo schema: nessun errore né avviso.

## Verifiche al banco

Con le prime schede:

1. Soglie della finestra: alzare e abbassare VEXT lentamente e annotare quando D4 si accende e si spegne (atteso: 1,62 V / 1,59 V e 5,59 V / 5,43 V).
2. VCC_TTL con VEXT a 1,8 V, 3,3 V e 5 V, e senza VEXT (3,3 V).
3. Corrente da VEXT: attesi 10-20 µA con le linee a riposo.
4. USB scollegata, target acceso: VCC_TTL deve restare a 0 V e nessuna corrente deve entrare nel FT232RNL.
5. Dati a 115200 baud e a 1-3 Mbaud con target a 1,8 V e a 5 V.
6. Corrente in sospensione USB (attesi 2,6-3,8 mA).
7. Luminosità di D1 e D4.
