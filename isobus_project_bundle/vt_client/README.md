# VT_Client: VT-scherm met PLC-interface (TIA Portal)

Opvolger van `vt_test_project` met eigen namen (`VT_Client`, `VTC_…`, `typeVtc…`), zodat beide naast elkaar
in hetzelfde project kunnen staan. Je PLC-programma werkt met benoemde velden in de DB `VT_Io`; de FB houdt het
scherm daarmee gelijk.

| Bestand | Herkomst |
|---|---|
| `01_VTC_Types.udt` | vast (dit pakket) |
| `02_VT_Client.scl` | vast: FB `VT_Client` + FC's `VTC_Elapsed`, `VTC_Push` |
| `VT_Pool.db` | VT Designer › Exporteren › *TIA Portal* |
| `VT_Io.db` | VT Designer › Exporteren › *TIA: interface-DB* |
| `VT_IoMap.scl` | VT Designer › Exporteren › *TIA: koppel-FC* |

## Importeren

*Blokken genereren uit bron*, in deze volgorde:
`01_VTC_Types.udt` → `VT_Pool.db` → `VT_Io.db` → `VT_IoMap.scl` → `02_VT_Client.scl`.
Na een wijziging in de designer: de drie geëxporteerde bestanden samen opnieuw importeren.

## Aanroepen (elke cyclus, in deze volgorde)

```
"VT_Client_DB"(enable       := "VtEnable" AND "ISO_Network_DB".addressReady AND "ISO_Network_DB".vtFound,
               myAddress    := "ISO_Network_DB".freeAddress,   // geclaimd door ISO_Network
               vtAddress    := "ISO_Network_DB".vtAddress,   // 16#FF = wachten tot ISO_Network de VT kent
               vtPriority   := "ISO_Network_DB".vtPriority,  // vanaf 0.22: prioriteit van de VT (standaard 7)
               canStatus    := "PLC_1.CM CAN_1.CAN transparent.Status",
               hwIdCmCan    := <systeemconstante CM CAN>,
               rxProxyIndex := 2,
               poolSize     := "VT_Pool".size,
               chunkCount   := "VT_Pool".chunkCount,
               pool         := "VT_Pool".data,
               chunkStart   := "VT_Pool".chunkStart,
               chunkLength  := "VT_Pool".chunkLength,
               num          := "VT_Io".sys.num,
               str          := "VT_Io".sys.str,
               flag         := "VT_Io".sys.flag,
               key          := "VT_Io".sys.key,
               ctrl         := "VT_Io".sys.ctrl,
               rxProxyIn    := "RcvProxy2_In",
               rxProxyOut   := "RcvProxy2_Out",
               txProxyIn    := "TxProxy1_In",
               txProxyOut   := "TxProxy1_Out");
"VT_IoMap"();

// eigen logica
"VT_Io".out.Snelheid := REAL_TO_UDINT(#speed * 10.0);
IF "VT_Io".in.Start.onPress THEN #startCmd := TRUE; END_IF;
"VT_Io".activeMask := "VT_Pool".id.Hoofdscherm;
```

Hardware en proxies zoals in `vt_test_project` (receive proxy 2 voor VT-verkeer, één transmit proxy).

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

De FB zet 7 ID-filters: naast die van de testclient ook TP.DT van de VT naar ons (lange ingevoerde teksten).

## Wat er gebeurt

- **Adressen** (vanaf 0.18): de VT wordt niet meer zelf gezocht. `vtAddress` komt van `ISO_Network`; zolang het
  16#FF is, wacht de FB ('wacht op vtAddress'). Verzoeken van een ander toestel (bv. de TC) beantwoordt hij via
  `otherAddress1/2`.
- **Adresclaim** (vanaf 0.20): VT_Client claimt geen adres meer en heeft geen NAME-ingangen meer. Dat doet
  `ISO_Network` (vanaf 0.6, `claimAddress := TRUE`); zijn `addressReady` gaat pas aan als de claim geldt. Een
  Request for Address Claimed laat de FB aan ISO_Network over, andere verzoeken aan ons krijgen een NACK. Na de
  update in TIA: rechtsklik op de aanroep › *Update block call* (ingangen weg).
- **claimRequest** (vanaf 0.21): één cyclus TRUE als VT_Client een Request for Address Claimed aan ons of aan
  iedereen ziet. Koppel die aan `answerClaim` van ISO_Network, anders kan de VT de verbinding verbreken.
- **PLC → scherm:** alleen wat veranderd is, als Change Numeric Value, Change String Value, Hide/Show Object
  of Change Active Mask. Per getal of tekst hoogstens om de `minInterval` (standaard 100 ms), en hoogstens
  `maxPerCycle` opdrachten per cyclus.
- **Scherm → PLC:** softkeys en knoppen in `in.<naam>` (`pressed`, `onPress`/`onRelease` één cyclus, `count`),
  ingevoerde waarden en teksten in `in.<naam>`. Invoervelden kan de PLC ook zelf zetten.
- **Na elke (her)start van de pool** stuurt de FB alle waarden opnieuw.
- `diag` toont de toestand, foutantwoorden van de VT (`cmdErrors`, `lastCmd…`) en meldingen voor objecten die
  niet in `VT_Io` staan (`unknownEvents`, `lastUnknownId`).

## Problemen zoeken (vanaf versie 0.9)

- `diag.vtStatusCount` hoort elke seconde met 1 op te lopen. Valt de VT 3 s stil, dan stijgt `vtLostCount` en
  meldt de FB zich opnieuw aan (een lopende pool-overdracht wordt eerst afgebroken, `tpAbortsSent`).
- `diag.foreignFrames` moet 0 blijven: anders laat het filter van de CM CAN frames door die niet voor ons zijn
  (`lastForeignId` = het laatste). Op een drukke bus (bv. een Fendt) loopt de ontvangstbuffer dan over en gaan
  CTS en VT Status verloren.
- `diag.ctsCount`: CTS-berichten van de VT. Blijft hij 0 tijdens de pool-upload, dan antwoordt de VT niet op de RTS.
- Get Memory wordt tot 3 keer gestuurd (`getMemoryTries`). Na een fout (9xx) meldt de FB zich na
  `restartDelay` (standaard 5 s) vanzelf opnieuw aan; `restarts` en `lastError` blijven staan.
- `rxPerCycle` (standaard 1) = de handshake van versie 0.8, 1 frame per 2 cycli. Met 2..32 leest de FB zoveel
  frames per cyclus en bevestigt hij elk frame meteen. **Nog niet op een S7 getest**: kijk na een test of
  `maxRxPerCycle` boven 1 komt en alles normaal werkt; anders terug naar 1.

## Nog na te kijken bij het testen

- **Niet gecompileerd**: geschreven zonder TIA Portal.
- `echoResponses` (standaard TRUE): de FB beantwoordt Soft Key/Button Activation en VT Change Numeric Value met
  hetzelfde bericht. Of de werkset dat moet doen, is nog niet tegen ISO 11783-6 nagekeken; zet FALSE als de
  terminal er vreemd op reageert.
- Bij invoervelden met een variabele aanvaardt de FB het object-ID van het veld én van de variabele.
- Ingevoerde teksten worden omgezet met `Chars_TO_Strg`.
