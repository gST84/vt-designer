# TC_Client: werktuig voor de task controller (TIA Portal), versie 0.16

De task controller (TC) van een terminal stuurt volgens een taakkaart secties aan/uit en instelwaarden
(dosis, diepte, hoogte, …) naar het werktuig, en verzamelt werkelijke waarden en totalen voor de documentatie
(ISO 11783-10). `TC_Client` doet dat voor de PLC, naast `VT_Client` (zelfde adres en NAME, geclaimd door `ISO_Network`).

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

   ### HW-config van de receive proxy (handleiding CM CAN, p. 64-68)

*Receive and process all messages* = **No**, met **één** filterrij die alles doorlaat tot de FB zijn runtime-filter zet:

| Format | Bit mask for ID | Message type | Bit verification of ID |
|---|---|---|---|
| All | `00000000` | All | `00000000` |

Uit de handleiding van de CM CAN (01/2023):
- p. 67: *"The data record overwrites all filters of the receive proxy."* Het runtime-filter van de FB **vervangt** de
  HW-rijen; maximaal 16 filters per proxy.
- p. 67: *"If a bit in "Mask" is "0", the received CAN messages are not checked"*: mask `00000000` laat alles door.
- p. 65: uitgangsbyte 0 bit 6 van de proxy = 1 negeert het filter (moet 0 zijn); ingangsbyte 0 bit 6 = 0 "A valid
  receive filter is set", 1 = geen geldig filter.
- Of het runtime-filter een herstart van de module overleeft, staat er niet in. Daarom zet de FB (vanaf TC_Client 0.16,
  VT_Client 0.23, ECU_Client 0.7) zijn filter **vanzelf opnieuw** als er `foreignLimit` (10) vreemde frames binnen 5 s
  komen (`diag.filterResets`). Met mask `00000000` merk je een verloren filter dus aan vreemde frames, niet aan stilte.
  Loopt `filterResets` elke 5 s op, dan neemt de proxy het filter niet aan: kijk dan de twee bits hierboven na.
2. Tags op de beginadressen, met de types `LCan_typeRcvIn/OutTransparentMessage` en
   `LCan_typeSendIn/OutTransparentMessage`.
3. De adressen komen van `ISO_Network` (vanaf 0.8 zoekt TC_Client de TC niet meer zelf). Zet bij VT_Client
   `otherAddress2 := "ISO_Network_DB".tcAddress`, zodat VT_Client ook de verzoeken van de TC beantwoordt.

De CM CAN nam op de testbank een gewijzigde filterlijst pas over na een spanningsonderbreking. Komt een TC-bericht
nooit binnen (`diag.rxFrames` blijft 0 terwijl de TC er is): station even spanningsloos maken.

## Importeren

`01_TCC_Types.udt` → `TC_Pool.db` → `TC_Io.db` → `TC_IoMap.scl` → `02_TC_Client.scl`.
Na een wijziging van het werktuig in de designer: de drie geëxporteerde bestanden samen opnieuw importeren.

## Aanroepen (elke cyclus, na VT_Client)

```
"TC_Client_DB"(enable       := "ISO_Network_DB".addressReady AND "ISO_Network_DB".tcFound,   // adres geclaimd door ISO_Network
               myAddress    := "ISO_Network_DB".freeAddress,
               tcAddress    := "ISO_Network_DB".tcAddress,   // 16#FF = wachten tot ISO_Network de TC kent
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

De NAME-ingangen (`nameIdentity` …) gebruikt de FB enkel nog in de werktuigbeschrijving: zet ze gelijk aan die van
`ISO_Network` (`ownIdentity`, `ownManufacturer`, `nameFunction` …; standaard zijn ze gelijk).

### Adresclaim (vanaf 0.10)

`TC_Client` claimt geen adres meer: dat doet `ISO_Network` (vanaf 0.6) met één NAME voor de hele werkset. Ook
zonder VT_Client (bv. enkel een task controller) volstaat dus `ISO_Network` met `claimAddress := TRUE`. De ingang
`ownClaim` en fout 909 zijn weg.

## Problemen zoeken (vanaf versie 0.5)

Zoals bij VT_Client 0.16 (veldtest op een Fendt):

- `diag.tcStatusCount` hoort elke 2 s met 1 op te lopen. Valt de TC 6 s stil, dan stijgt `tcLostCount` en meldt de
  FB zich opnieuw aan (een lopende overdracht wordt eerst afgebroken, `tpAbortsSent`).
- `diag.foreignFrames` moet 0 blijven: anders laat het filter van de CM CAN frames door die niet voor ons zijn
  (`lastForeignId`). Kijk dan *Receive and process all messages* en `rxProxyIndex` (hex) na.
- `diag.ctsCount`: CTS van de TC tijdens het sturen van de beschrijving. Blijft hij 0, dan antwoordt de TC niet.
- Het adres van de TC komt van ISO_Network. Zolang `tcAddress` 16#FF is, wacht de FB ('wacht op tcAddress'). Een
  nieuw `tcAddress` → opnieuw aanmelden (`tcAddressChanges`).
- Na een fout (9xx) meldt de FB zich na `restartDelay` (standaard 5 s) vanzelf opnieuw aan; `restarts` en
  `lastError` blijven staan.
- Tijdens het sturen van de beschrijving staan hoogstens 48 van de 64 frames in de wachtrij, zodat het statusbericht
  er altijd tussen kan.

## Wat er gebeurt

1. Zet zijn filters voor het gegeven `tcAddress` (het adres is al geclaimd door `ISO_Network`).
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
- `maxFilters` (vanaf 0.15 standaard **16**; 0.11 tot 0.14: 5). Met andere rijen in de HW-config van de proxy kwam met 14
  filterregels enkel de eerste binnen; met één rij `1FFFFFFF`/`1FFFFFFF` werken ze allemaal (zie Hardware). Oud:
  met 5 alles. De eerste 5 regels zijn wat de Fendt nodig heeft: status (prioriteit 3), procesdata aan ons (prioriteit 3), TP.CM,
  NACK aan ons en (vanaf 0.12) procesdata aan ons met prioriteit 6; ETP.CM (enkel voor > 1785 bytes) is regel 6. Een terminal die andere prioriteiten gebruikt, heeft een groter `maxFilters` nodig (tot 14).
- Meetopdrachten op afstand en min/max-drempels worden aanvaard maar niet gebruikt (enkel tijd en verandering).

- Vanaf 0.12: `diag.lastTcMsg` = eerste byte van het laatste procesdatabericht van de TC aan ons (16#11 label,
  16#51 geheugen, 16#71 antwoord op de overdracht, 16#91 activeren), `lastTcPrio` de prioriteit, `tcMsgCount` het aantal.
