# ECU_Client: tractordata ontvangen, alles in één blok (versie 0.2)

Ontvangt de berichten van de tractor-ECU (TECU) en zet ze in `"typeIsoTractor"`: motor, wiel- en grondsnelheid,
Machine Selected Speed, achter- en voorhef, aftakassen, aux-ventielen, positie en richting. Zoals VT_Client en
TC_Client doet één blok alles: receive proxy, ontvangstfilter, de tractor-ECU zoeken, diagnose en herstarten.
Het decoderen gebeurt met `ISO_TractorDecode` (map `tia_isobus_decoder`) als multi-instance, dus met dezelfde
datatypes en schaling als de decoder.

Het blok luistert enkel: het heeft geen eigen adres en geen transmit proxy nodig.

| Bestand | Inhoud |
|---|---|
| `../tia_isobus_decoder/01_ISO_Types.udt` | `typeIsoTractor` en zijn delen |
| `../tia_isobus_decoder/02_ISO_TractorDecode.scl` | FB `ISO_TractorDecode` en zijn FC's |
| `01_ECU_Types.udt` | `typeEcuDiag` |
| `02_ECU_Client.scl` | FB `ECU_Client` en FC `ECU_Elapsed` |

## Importeren

*Blokken genereren uit bron*, in deze volgorde:
`01_ISO_Types.udt` → `02_ISO_TractorDecode.scl` → `01_ECU_Types.udt` → `02_ECU_Client.scl`.
Maak een global DB `TractorData` met `tractor : "typeIsoTractor"`.

## Hardware

- **Eigen receive proxy** (niet die van VT_Client, TC_Client of ISO_Network) met *Receive and process all messages*
  = **No**: het blok zet zelf 10 tot 16 filters (exacte ID's van de tractor-ECU).
- De index in de proxytabel van TIA staat in **hex**: "14 hex" = `rxProxyIndex := 16#14`. Geef nooit
  de index van een andere proxy (bv. die van TC_Client): het blok overschrijft dan het filter van dat blok.
- **Doorvoer:** de LCan-receive-FB geeft 1 frame per 2 aanroepen. De tractor stuurt ongeveer 100 tot 160 frames/s
  (10 berichten van 100 ms plus de ventielen). Bij een cyclus van 10 ms haal je er maar 50: roep het blok daarom aan
  in een **cyclische interrupt-OB van 2 tot 5 ms** (bv. OB30). `diag.rxPerSecond` toont wat er binnenkomt.

## Aanroepen

```
"ECU_Client_DB"(enable       := TRUE,
                tecuAddress  := "ISO_Network_DB".tecuAddress,   // of 16#FF: zelf zoeken
                canStatus    := "PLC_1.CM CAN_1.CAN transparent.Status",
                hwIdCmCan    := <systeemconstante CM CAN>,
                rxProxyIndex := 16#14,
                tractor      := "TractorData".tractor,
                rxProxyIn    := "EcuRcvIn",
                rxProxyOut   := "EcuRcvOut");

IF "ECU_Client_DB".receiving AND "TractorData".tractor.wheelSpeed.stat.valid THEN
    #snelheid := "TractorData".tractor.wheelSpeed.speed;   // zie tia_isobus_decoder/README.md voor de velden
END_IF;
```

Met `ISO_Network`: `enable := "ISO_Network_DB".ecuFound` en `tecuAddress := "ISO_Network_DB".tecuAddress`. Verandert
het adres, dan zet het blok het filter opnieuw (`diag.addressChanges`).

## Wat er gebeurt

- **Zoeken** (`tecuAddress = 16#FF`): tot 3 s alles ontvangen. Een adresclaim met functie 134 (tractor-ECU) heeft
  voorrang; anders de bron van de wielsnelheid (65096) of de motorberichten (61444). Machine Selected Speed telt niet
  mee: die kan ook van de terminal komen (op de Fendt 16#82).
- **Filter**: motor, wiel- en grondsnelheid, MSS, achter- en voorhef, achterste en voorste aftakas met `priority`
  (standaard 3), positie en richting met `navPriority` (standaard 6), en `auxValveCount` aux-ventielen (0 tot 6).
  Een J1939-ID bevat de prioriteit: stuurt de tractor een bericht met een andere prioriteit, dan komt het niet door.
  Kijk dan met CAN_IdSpy welke ID's er zijn, of zet `receiveAll := TRUE` (geen filter, het blok filtert zelf op
  bronadres; enkel op een rustige bus).
- **Tractor-ECU weg** (`lostTime`, standaard 2 s, niets ontvangen): `tractorLostCount` stijgt en `receiving` valt
  weg. Met `tecuAddress = 16#FF` zoekt het blok opnieuw (`researches`).
- **Na een fout** (900: filter niet gezet) start het blok na `restartDelay` (5 s) vanzelf opnieuw; `restarts` en
  `lastError` blijven staan.
- Elk bericht in `tractor` heeft een `stat.valid` (ontvangen binnen `timeoutFast` of `timeoutSlow`).

## Problemen zoeken

- `diag.rcvStatus` 16#7002 en `rxFrames` 0: de proxy krijgt niets. Kijk de proxy-tags (I/Q-adressen van deze receive
  proxy) en de index in hex na.
- `diag.foreignFrames` moet 0 blijven; anders staat *Receive and process all messages* op Yes.
- `diag.rxPerSecond` ver onder de 100 terwijl de tractor rijdt: een filter-ID klopt niet (prioriteit) of de aanroep is
  te traag.

## Nog na te kijken

- **Niet gecompileerd**: geschreven zonder TIA Portal.
- Nog niet in de CODESYS-export van de designer.
- Opdrachten naar de tractor (hef, aftakas, ventielen) zitten er niet in. TIM vraagt een authenticatie met
  AEF-certificaten; de gewone opdrachten van ISO 11783-7 kunnen later als optie.
