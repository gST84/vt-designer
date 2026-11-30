# VT_Client: VT-scherm met PLC-interface (TIA Portal), versie 0.17

Opvolger van `vt_test_project` met eigen namen (`VT_Client`, `VTC_…`, `typeVtc…`), zodat beide naast elkaar
in hetzelfde project kunnen staan. Je PLC-programma werkt met benoemde velden in de DB `VT_Io`; de FB houdt het
scherm daarmee gelijk. Getest op een Fendt-terminal (2026-11-30).

| Bestand | Herkomst |
|---|---|
| `01_VTC_Types.udt` | vast (dit pakket) |
| `02_VT_Client.scl` | vast: FB `VT_Client` + FC's `VTC_Elapsed`, `VTC_Push` |
| `VT_Types.udt` | VT Designer › Exporteren › *TIA: datatypes* (`typeVtcPool`, `typeVtcIo`) |
| `VT_Pool.db` | VT Designer › Exporteren › *TIA: pool-DB* (DB van het type `typeVtcPool`) |
| `VT_Io.db` | VT Designer › Exporteren › *TIA: interface-DB* (DB van het type `typeVtcIo`) |
| `VT_IoMap.scl` | VT Designer › Exporteren › *TIA: koppel-FC* |

## Importeren

*Blokken genereren uit bron*, in deze volgorde:
`01_VTC_Types.udt` → `VT_Types.udt` → `VT_Pool.db` → `VT_Io.db` → `VT_IoMap.scl` → `02_VT_Client.scl`.
Na een wijziging in de designer: de vier geëxporteerde bestanden samen opnieuw importeren (de datatypes veranderen
mee met het ontwerp, bv. de grootte van de pool). De namen `typeVtcPool` en `typeVtcIo` liggen vast: één VT-ontwerp
per PLC.

Van een oudere versie (0.16 of vroeger): ook `VT_Types.udt` importeren en de oproep aanpassen zoals hieronder; de
oude DB's `VT_Pool` en `VT_Io` worden vervangen door DB's van het nieuwe type.

## Aanroepen (elke cyclus, in deze volgorde)

```
"ISO_Network_DB"(...);   // optioneel: zoekt het adres van de VT (zie iso_network)

"VT_Client_DB"(enable       := "VtEnable",
               myAddress    := 16#90,
               vtAddress    := 16#FF,     // zelf zoeken, of "ISO_Network_DB".vtAddress
               canStatus    := "PLC_1.CM CAN_1.CAN transparent.Status",
               hwIdCmCan    := <systeemconstante CM CAN>,
               rxProxyIndex := 16#11,     // index uit de proxytabel van TIA, die staat in hex
               pool         := "VT_Pool",
               io           := "VT_Io",
               rxProxyIn    := "VtRcvIn",
               rxProxyOut   := "VtRcvOut",
               txProxyIn    := "VtSendIn",
               txProxyOut   := "VtSendOut");
"VT_IoMap"();

// eigen logica
"VT_Io".out.Snelheid := REAL_TO_UDINT(#speed * 10.0);
IF "VT_Io".in.Start.onPress THEN #startCmd := TRUE; END_IF;
"VT_Io".activeMask := "VT_Pool".id.Hoofdscherm;
IF "VT_Io".status.ready THEN ... END_IF;
```

De FB zet zelf `"VT_Io".status` (`ready`, `onScreen`, `shownMask`) en volgt `"VT_Io".activeMask`.
`VT_IoMap` koppelt enkel nog de velden `out` en `in`.

## Hardware

- Eigen **receive proxy** voor het VT-verkeer met *Receive and process all messages* = **No**: de FB zet zelf
  tot 16 ID-filters (VT Status, VT → ons, TP, verzoeken, NACK). Staat die optie op Yes, dan werkt het filter niet
  en verdrinkt de FB op een drukke bus (`diag.foreignFrames` loopt op).
- Eigen **transmit proxy** (niet delen met ISO_Network of TC_Client).
- De index in de proxytabel van TIA staat in **hex**: index "11 hex" = `rxProxyIndex := 16#11`.

## Wat er gebeurt

- **PLC → scherm:** alleen wat veranderd is, als Change Numeric Value, Change String Value, Hide/Show Object
  of Change Active Mask. Per getal of tekst hoogstens om de `minInterval` (standaard 100 ms), en hoogstens
  `maxPerCycle` opdrachten per cyclus.
- **Scherm → PLC:** softkeys en knoppen in `in.<naam>` (`pressed`, `onPress`/`onRelease` één cyclus, `count`),
  ingevoerde waarden en teksten in `in.<naam>`. Invoervelden kan de PLC ook zelf zetten.
- **Na elke (her)start van de pool** stuurt de FB alle waarden opnieuw.
- Ontvangen: 1 frame per 2 cycli (handshake van de LCan-receive-FB).
- Tijdens de pool-upload blijven er plaatsen vrij in de zendwachtrij voor de Working Set Maintenance: zonder
  maintenance gedurende 3 s schrapt de VT de werkset (gezien op de Fendt: NACK op de pool en End of Pool).
- `diag` toont de toestand, foutantwoorden van de VT (`cmdErrors`, `lastCmd…`) en meldingen voor objecten die
  niet in `VT_Io` staan (`unknownEvents`, `lastUnknownId`).

## Problemen zoeken

- `diag.vtStatusCount` hoort elke seconde met 1 op te lopen. Valt de VT 3 s stil, dan stijgt `vtLostCount` en
  meldt de FB zich opnieuw aan (een lopende pool-overdracht wordt eerst afgebroken, `tpAbortsSent`).
- `diag.foreignFrames` moet 0 blijven: anders laat het filter van de CM CAN frames door die niet voor ons zijn
  (`lastForeignId` = het laatste).
- `diag.ctsCount`: CTS-berichten van de VT. Blijft hij 0 tijdens de pool-upload, dan antwoordt de VT niet op de RTS.
- `diag.vtNacks` / `lastNackFunction`: de VT weigert onze berichten (16#11 pool, 16#12 End of Pool,
  16#FF maintenance). Meestal omdat hij de werkset geschrapt heeft.
- Get Memory wordt tot 3 keer gestuurd (`getMemoryTries`). Na een fout (9xx) meldt de FB zich na
  `restartDelay` (standaard 5 s) vanzelf opnieuw aan; `restarts` en `lastError` blijven staan.
- Met `vtAddress := 16#FF` zoekt de FB de VT zelf en zoekt hij opnieuw als de VT Status 5 s wegblijft
  (`vtResearches`): de Fendt-terminal had niet altijd hetzelfde adres (16#26 of 16#84).

## Nog na te kijken

- `echoResponses` (standaard TRUE): de FB beantwoordt Soft Key/Button Activation en VT Change Numeric Value met
  hetzelfde bericht. Of de werkset dat moet doen, is nog niet tegen ISO 11783-6 nagekeken; zet FALSE als de
  terminal er vreemd op reageert.
- Bij invoervelden met een variabele aanvaardt de FB het object-ID van het veld én van de variabele.
- Ingevoerde teksten worden omgezet met `Chars_TO_Strg`.
