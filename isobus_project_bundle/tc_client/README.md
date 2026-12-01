# TC_Client: werktuig voor de task controller (TIA Portal), versie 0.7

De task controller (TC) van een terminal stuurt volgens een taakkaart secties aan/uit en instelwaarden
(dosis, diepte, hoogte, …) naar het werktuig, en verzamelt werkelijke waarden en totalen voor de documentatie
(ISO 11783-10). `TC_Client` doet dat voor de PLC, naast `VT_Client` (zelfde adres en NAME).

| Bestand | Herkomst |
|---|---|
| `01_TCC_Types.udt` | vast (dit pakket) |
| `02_TC_Client.scl` | vast: FB `TC_Client` + FC's `TCC_Elapsed`, `TCC_Push` |
| `TC_Pool.db` | VT Designer › Werktuig, Exporteren › *TC-pool* |
| `TC_Io.db` | VT Designer › Exporteren › *TC-interface* |
| `TC_IoMap.scl` | VT Designer › Exporteren › *TC-koppel-FC* |

## Hardware

In de CM CAN (CAN transparent) naast die van `VT_Client`:

1. **Een receive proxy voor TC-verkeer** en **een tweede transmit proxy**. Bij de receive proxy:
   *Receive and process all messages* = **No** (de FB zet zelf zijn filters). De index in de proxytabel van TIA
   staat in **hex**: "11 hex" = `rxProxyIndex := 16#11`. `TC_Client` en
   `VT_Client` mogen geen proxy delen: elk blok schrijft elke cyclus zijn proxy-uitgangen.
2. Tags op de beginadressen, met de types `LCan_typeRcvIn/OutTransparentMessage` en
   `LCan_typeSendIn/OutTransparentMessage`.
3. `VT_Client` (vanaf 0.5, `vtAddress := 16#FF`) beantwoordt zelf de verzoeken van alle functies van de terminal, ook
   van de TC. Met een vast `vtAddress`: zet `otherAddress2 := 16#F7` (adres van de TC).

De CM CAN nam op de testbank een gewijzigde filterlijst pas over na een spanningsonderbreking. Komt een TC-bericht
nooit binnen (`diag.rxFrames` blijft 0 terwijl de TC er is): station even spanningsloos maken.

## Importeren

`01_TCC_Types.udt` → `TC_Pool.db` → `TC_Io.db` → `TC_IoMap.scl` → `02_TC_Client.scl`.
Na een wijziging van het werktuig in de designer: de drie geëxporteerde bestanden samen opnieuw importeren.

## Aanroepen (elke cyclus, na VT_Client)

```
"TC_Client_DB"(enable       := "VT_Client_DB".running,   // adres geclaimd door VT_Client
               myAddress    := 16#90,
               tcAddress    := 16#FF,                    // zelf zoeken (functie 130), of "ISO_Network_DB".tcAddress
               ownClaim     := FALSE,                    // TRUE zonder VT_Client, zie hieronder
               canStatus    := "PLC_1.CM CAN_1.CAN transparent.Status",
               hwIdCmCan    := <systeemconstante CM CAN>,
               rxProxyIndex := 4,
               info         := "TC_Pool".info,
               sectionCount := "TC_Io".par.sectionCount,
               autoLayout   := "TC_Io".par.autoLayout,
               pool         := "TC_Pool".data,
               objStart     := "TC_Pool".objStart,
               objLength    := "TC_Pool".objLength,
               objSection   := "TC_Pool".objSection,
               patchOffset  := "TC_Pool".patchOffset,
               patchKind    := "TC_Pool".patchKind,
               patchSection := "TC_Pool".patchSection,
               sectionWidth := "TC_Io".par.sectionWidth,
               sectionX     := "TC_Io".par.sectionX,
               sectionY     := "TC_Io".par.sectionY,
               pd           := "TC_Io".sys.pd,
               ctrl         := "TC_Io".sys.ctrl,
               rxProxyIn    := "TcRcvIn",
               rxProxyOut   := "TcRcvOut",
               txProxyIn    := "TcSendIn",
               txProxyOut   := "TcSendOut");
"TC_IoMap"();

// eigen logica, bv. secties volgen de TC als de sectiebesturing automatisch staat
FOR #i := 1 TO 8 DO
    "TC_Io".out.section[#i] := "TC_Io".in.section[#i] AND "TC_Io".io.sectionAuto;
END_FOR;
"TC_Io".out.workState := "TC_Io".in.workState;
"TC_Io".out.actual[1] := #gemetenDosis;   // in de eenheid van de instelwaarde, bv. L/ha
```

Gebruik dezelfde NAME-ingangen als bij `VT_Client` (standaard zijn ze gelijk).

### Zonder VT_Client

Een TC zonder VT (bv. een task controller op een robot) negeert berichten van een adres dat nooit geclaimd werd.
Draait er geen `VT_Client`, zet dan `ownClaim := TRUE` en koppel `enable` niet aan `"VT_Client_DB".running`.
`TC_Client` (vanaf 0.3) doet dan zelf het adresbeheer (ISO 11783-5):

- bij het starten Address Claimed sturen met de NAME en 250 ms wachten;
- Request for Address Claimed van de TC en van 0xFE beantwoorden, andere verzoeken aan ons met een NACK;
- claimt een toestel met voorrang (lagere NAME) ons adres: Cannot Claim sturen en stoppen (909).

Nooit `ownClaim := TRUE` samen met een draaiende `VT_Client`: dan beheren twee blokken hetzelfde adres. De
filterlijst groeit naar 16 identifiers; neemt de CM CAN die niet over, het station even spanningsloos maken.

## Problemen zoeken (vanaf versie 0.5)

Zoals bij VT_Client 0.16 (veldtest op een Fendt):

- `diag.tcStatusCount` hoort elke 2 s met 1 op te lopen. Valt de TC 6 s stil, dan stijgt `tcLostCount` en meldt de
  FB zich opnieuw aan (een lopende overdracht wordt eerst afgebroken, `tpAbortsSent`).
- `diag.foreignFrames` moet 0 blijven: anders laat het filter van de CM CAN frames door die niet voor ons zijn
  (`lastForeignId`). Kijk dan *Receive and process all messages* en `rxProxyIndex` (hex) na.
- `diag.ctsCount`: CTS van de TC tijdens het sturen van de beschrijving. Blijft hij 0, dan antwoordt de TC niet.
- Met `tcAddress := 16#FF` zoekt de FB de TC zelf (tot 5 s) en zoekt hij opnieuw als het statusbericht 6 s wegblijft
  (`tcResearches`): het adres van een terminal is niet altijd hetzelfde. Een nieuw `tcAddress` van buiten
  (bv. ISO_Network) → opnieuw aanmelden (`tcAddressChanges`).
- Na een fout (9xx) meldt de FB zich na `restartDelay` (standaard 5 s) vanzelf opnieuw aan; `restarts` en
  `lastError` blijven staan. Niet na 909 (adres verloren).
- Tijdens het sturen van de beschrijving staan hoogstens 48 van de 64 frames in de wachtrij, zodat het statusbericht
  er altijd tussen kan.

## Wat er gebeurt

1. Met `tcAddress = 16#FF`: vraagt iedereen om zijn adresclaim, kiest de TC (functie 130, instantie 0 eerst; anders
   de bron van een TC-statusbericht; anders 16#F7) en zet dan pas zijn filters.
2. Wacht `startupDelay` (6 s) en op het statusbericht van de TC, stuurt Working Set Master en elke 2 s zijn status.
3. Wisselt versies uit (wij: versie 3, documentatie + TC-GEO + sectiebesturing, 1 boom, n secties).
4. Maakt de beschrijving klaar met `par.sectionCount` secties en de maten uit `par` (Y uit de breedtes als
   `autoLayout`), de NAME en een structuurlabel dat met de secties en maten verandert.
5. Vraagt het structuur- en taallabel dat de TC van ons heeft. Kent de TC deze beschrijving al, dan meteen activeren;
   anders oude wissen, overdracht aanvragen en sturen (TP tot 1785 bytes, ETP daarboven), en activeren.
6. Verbonden: zet waarden die de TC stuurt in `in`/`io`, antwoordt op vragen, stuurt waarden volgens de
   meetopdrachten van de TC (tijdsinterval, bij verandering) en alle standaardwaarden op vraag.
7. Valt het statusbericht van de TC 6 s weg, of stuurt de TC een NACK: opnieuw aanmelden.

Nieuwe waarden in `par`: `enable` uit en weer aan.

## TC_Io

| Deel | Inhoud |
|---|---|
| `par` | `sectionCount` (1 tot het maximum uit de designer), `autoLayout`, `sectionWidth/X/Y[]` in mm |
| `in` | van de TC: `workState`, `section[]`, `setpoint[]` (eenheid van de instelwaarde) en `setpointRaw[]` |
| `io` | beide richtingen: `sectionAuto`, `prescriptionAuto[]`, `totalTime` (s) |
| `out` | naar de TC: `workState`, `section[]`, `actual[]`, `content[]` (L/kg), `total[]`, `totalArea` (m²) |
| `status` | `connected`, `taskActive`, `sectionCount`, `tcVersion` |

## Testen zonder GPS

Zonder positie start de TC geen sectiebesturing of taakkaart. Verbinden, de beschrijving en de documentatie zijn wel
te testen: het werktuig hoort in de TC of de toestellenlijst van de terminal te verschijnen (`connected` = TRUE).

## Nog na te kijken bij het testen

- **Niet gecompileerd**: geschreven zonder TIA Portal.
- De prioriteit waarmee de TC procesdata en zijn statusbericht stuurt, verschilt per terminal; de FB filtert vanaf
  0.6 op 3, 5, 6 en 7 (in 0.5 het statusbericht enkel op 6 en 7: op de Fendt kwam er dan niets binnen).
- `maxFilters` (vanaf 0.7, standaard 16) is een testingang: met 4 zet de FB enkel de filters voor het statusbericht
  van de TC. Loopt `tcStatusCount` dan wel op en met 16 niet, dan neemt de CM CAN niet zoveel filters aan.
- Meetopdrachten op afstand en min/max-drempels worden aanvaard maar niet gebruikt (enkel tijd en verandering).
