# ISO_Network: ISOBUS-adressen zoeken en bijhouden (versie 0.1)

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
- Stuurt de VT `vtLostTime` (3 s) geen VT Status meer, dan wist hij de tabel en zoekt hij opnieuw.
- Uitgangen: `vtAddress`, `tcAddress` (functie 130), `tecuAddress` (134), `fileServerAddress` (61),
  16#FF = niet gevonden; `vtFound`, `ready`, `nodeCount`, de tabel `nodes[0..31]` met per toestel adres,
  NAME, fabrikant, functie en instantie; `addressConflict` als iemand anders `myAddress` claimt.

## Hardware

- **Eigen receive proxy** met *Receive and process all messages* = **Yes** (bv. proxy "ISO"). De FB zet
  geen filter en ontvangt alles. Hij leest maar 1 frame per 2 cycli, maar maakt de buffer leeg net vóór de
  vraag: de antwoorden (± 12 frames binnen 15 ms) passen in de buffer van 30.
- **Eigen transmit proxy** (niet die van VT_Client: twee FB's op één proxy storen elkaar).
- Let op: de index in de proxytabel van TIA staat in **hex**. Index "11 hex" = `16#11`.

## Aanroepen (vóór VT_Client)

```
"ISO_Network_DB"(enable     := TRUE,
                 myAddress  := 16#90,
                 canStatus  := "PLC_1.CM CAN_1.CAN transparent.Status",
                 rxProxyIn  := "NetRcvIn",  rxProxyOut := "NetRcvOut",
                 txProxyIn  := "NetSendIn", txProxyOut := "NetSendOut");

"VT_Client_DB"(enable    := "VtEnable" AND "ISO_Network_DB".vtFound,
               vtAddress := "ISO_Network_DB".vtAddress,
               ...);
```

VT_Client (vanaf 0.15) meldt zich vanzelf opnieuw aan als `vtAddress` verandert. Valt `vtFound` weg
(VT kwijt, opnieuw zoeken), dan stopt VT_Client en start hij opnieuw zodra de VT terug is.

## Nog na te kijken

- **Niet gecompileerd**: geschreven zonder TIA Portal.
- Nog niet in de CODESYS-export van de designer.
- Later kan deze FB ook de adresclaim van de werkset overnemen (nu doen VT_Client en TC_Client dat elk zelf).
