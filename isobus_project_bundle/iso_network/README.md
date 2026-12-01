# ISO_Network: ISOBUS-adressen zoeken en bijhouden (versie 0.5)

Eén FB die de adressen op de bus zoekt, los van VT_Client en TC_Client. Nodig omdat de terminal niet
altijd hetzelfde adres heeft: op de Fendt stond de VT de ene keer op `16#26`, de andere keer op `16#84`.

| Bestand | Inhoud |
|---|---|
| `01_NET_Types.udt` | `typeNetNode` (één toestel), `typeNetDiag` |
| `02_ISO_Network.scl` | FB `ISO_Network` en FC `NET_Elapsed` |

## Wat hij doet

- Bij de start (en bij `rescan`) vraagt hij alle adresclaims op: Request voor PGN 0xEE00 aan iedereen,
  verstuurd vanaf het nuladres `16#FE`, dus zonder eigen adres. Daarna verzamelt hij `collectTime`
  (1,5 s) de antwoorden en blijft hij elke Address Claimed volgen (ook een toestel dat van adres wisselt).
- Een VT herkent hij aan functie 29 in zijn NAME én aan zijn VT Status. Een gemiste claim is dus geen probleem.
- Stuurt de VT `vtLostTime` (3 s) geen enkel frame meer, dan wist hij de tabel en zoekt hij opnieuw.
- De adresuitgangen veranderen enkel na een volledige zoekronde (vanaf 0.5): tijdens het opnieuw zoeken houden ze
  hun waarde, ze springen dus niet even naar 16#FF.
- Uitgangen: `vtAddress`, `tcAddress` (functie 130), `tecuAddress` (134), `fileServerAddress` (61),
  16#FF = niet gevonden; `vtFound`, `tcFound`, `ecuFound`, `fileServerFound`, `ready`, `nodeCount`, de tabel
  `nodes[0..31]` met per toestel adres, NAME, fabrikant, functie en instantie.
- **Vrij adres voor onze werkset** (`autoAddress` = TRUE): na de eerste zoekronde kiest hij `myAddress` als niemand
  anders dat adres heeft, anders het eerste vrije adres van 128 (16#80) tot 247 (16#F7). Dat staat in `freeAddress`;
  `addressReady` wordt TRUE zodra het gekozen is. Claimt later een ander toestel dat adres, dan kiest hij een nieuw
  (`addressConflict`, `diag.addressChanges`) en zet hij `addressReady` 1 s uit: VT_Client en TC_Client stoppen dan en
  melden zich opnieuw aan op het nieuwe adres.
- Onze eigen claims (van VT_Client/TC_Client) herkent hij aan de identiteit en fabrikant in de NAME: zet
  `ownIdentity` en `ownManufacturer` gelijk aan `nameIdentity` en `nameManufacturer` van VT_Client
  (standaard 12345 en 0).

## Hardware

- **Eigen receive proxy** met *Receive and process all messages* = **Yes** (bv. proxy "ISO"). De FB zet
  geen filter en ontvangt alles. Hij leest maar 1 frame per 2 cycli, maar maakt de buffer leeg net vóór de
  vraag: de antwoorden (± 12 frames binnen 15 ms) passen in de buffer van 30.
- `ignoreRcvFilter` blijft **FALSE** (vanaf 0.4). Met TRUE kwam er op de CM CAN niets binnen (`rcvStatus` 16#7002,
  `rxFrames` 0), ook met CAN_IdSpy; met FALSE en *Receive all* = Yes komt alles binnen.
- Geen ander blok (bv. CAN_IdSpy) op dezelfde receive proxy laten lopen: wie het frame eerst bevestigt, heeft het.
- **Eigen transmit proxy** (niet die van VT_Client: twee FB's op één proxy storen elkaar).
- Let op: de index in de proxytabel van TIA staat in **hex**. Index "11 hex" = `16#11`.

## Aanroepen (vóór VT_Client en TC_Client)

```
"ISO_Network_DB"(enable     := TRUE,
                 myAddress  := 16#90,      // gewenst adres; met autoAddress enkel als het vrij is
                 canStatus  := "PLC_1.CM CAN_1.CAN transparent.Status",
                 rxProxyIn  := "NetRcvIn",  rxProxyOut := "NetRcvOut",
                 txProxyIn  := "NetSendIn", txProxyOut := "NetSendOut");

"VT_Client_DB"(enable    := "VtEnable" AND "ISO_Network_DB".vtFound AND "ISO_Network_DB".addressReady,
               myAddress := "ISO_Network_DB".freeAddress,
               vtAddress := "ISO_Network_DB".vtAddress,
               ...);

"TC_Client_DB"(enable    := "VT_Client_DB".running AND "ISO_Network_DB".tcFound,
               myAddress := "ISO_Network_DB".freeAddress,
               tcAddress := "ISO_Network_DB".tcAddress,
               ...);
```

VT_Client (vanaf 0.15) en TC_Client (vanaf 0.5) melden zich vanzelf opnieuw aan als `vtAddress` of `tcAddress`
verandert. Valt `vtFound` of `addressReady` weg, dan stoppen ze en starten ze opnieuw zodra alles terug is.

## Nog na te kijken

- **Niet gecompileerd**: geschreven zonder TIA Portal.
- Nog niet in de CODESYS-export van de designer.
- Later kan deze FB ook de adresclaim van de werkset overnemen (nu doen VT_Client en TC_Client dat elk zelf).
