# ISO_Network: ISOBUS-adressen zoeken en bijhouden (versie 0.11)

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
- Stuurt de VT `vtLostTime` (10 s, vanaf 0.8) geen enkel frame meer, dan vraagt hij opnieuw alle claims op; de tabel
  blijft staan. Enkel `rescan` wist de tabel.
- De adresuitgangen veranderen enkel na een volledige zoekronde (vanaf 0.5): tijdens het opnieuw zoeken houden ze
  hun waarde, ze springen dus niet even naar 16#FF.
- Uitgangen: `vtAddress`, `tcAddress` (functie 130, bij voorkeur wie TC Status stuurt), `tecuAddress` (134), `fileServerAddress` (61),
  16#FF = niet gevonden; `vtFound`, `tcFound`, `ecuFound`, `fileServerFound`, `ready`, `nodeCount`, de tabel
  `nodes[0..31]` met per toestel adres, NAME, fabrikant, functie en instantie.
- **Vrij adres voor onze werkset** (`autoAddress` = TRUE): na de eerste zoekronde kiest hij `myAddress` als niemand
  anders dat adres heeft, anders het eerste vrije adres van 128 (16#80) tot 247 (16#F7). Dat staat in `freeAddress`;
  `addressReady` wordt TRUE zodra het gekozen is. Claimt later een ander toestel dat adres, dan kiest hij een nieuw
  (`addressConflict`, `diag.addressChanges`) en zet hij `addressReady` 1 s uit: VT_Client en TC_Client stoppen dan en
  melden zich opnieuw aan op het nieuwe adres.
- **Adresclaim** (vanaf 0.6, `claimAddress` = TRUE): ISO_Network claimt `freeAddress` zelf met één NAME voor de
  hele werkset (ISO 11783-5); VT_Client (vanaf 0.20) en TC_Client (vanaf 0.10) claimen niet meer. De NAME komt uit
  `ownIdentity`, `ownManufacturer`, `nameFunction` (129), `nameFunctionInstance` en `nameDeviceClass`.
  - bij een nieuw adres: Address Claimed sturen en 250 ms wachten, dan `addressClaimed`; `addressReady` gaat pas
    daarna aan;
  - een Request for Address Claimed (aan iedereen of aan ons) beantwoordt hij met onze claim (`diag.requestsAnswered`);
  - claimt een ander toestel ons adres: is onze NAME lager, dan verdedigt hij het adres (opnieuw claimen), anders
    kiest hij een nieuw adres (`addressConflict`) en claimt dat. `diag.claimsSent` telt de claims.
  - Met `claimAddress := FALSE` claimt hij niet (alleen als een ander blok dat doet) en hangt `addressReady` niet
    van de claim af.
- **answerClaim** (vanaf 0.9): deze FB leest maar 1 frame per 2 cycli uit een proxy die alles ontvangt en mist
  daardoor Requests. Op de Anedo vroeg de VT onze claim op (`18EA9026 00 EE 00`), kreeg geen antwoord en brak de
  pooloverdracht af ("UT unexpectedly terminated the connection"). Koppel daarom `answerClaim` aan
  `"VT_Client_DB".claimRequest` (vanaf VT_Client 0.21): wat VT_Client ziet, beantwoordt ISO_Network in de volgende cyclus.
- Een claim met onze eigen NAME (ook een echo) ziet hij niet als conflict.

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
"ISO_Network_DB"(enable       := TRUE,
                 myAddress    := 16#90,      // gewenst adres; met autoAddress enkel als het vrij is
                 claimAddress := TRUE,       // vanaf 0.6: ISO_Network claimt het adres voor VT en TC
                 answerClaim  := "VT_Client_DB".claimRequest,   // vanaf 0.9: Request die VT_Client zag
                 canStatus  := "PLC_1.CM CAN_1.CAN transparent.Status",
                 rxProxyIn  := "NetRcvIn",  rxProxyOut := "NetRcvOut",
                 txProxyIn  := "NetSendIn", txProxyOut := "NetSendOut");

"VT_Client_DB"(enable    := "VtEnable" AND "ISO_Network_DB".vtFound AND "ISO_Network_DB".addressReady,
               vtPriority := "ISO_Network_DB".vtPriority,   // vanaf ISO_Network 0.11 / VT_Client 0.22
               myAddress := "ISO_Network_DB".freeAddress,
               vtAddress := "ISO_Network_DB".vtAddress,
               ...);

"TC_Client_DB"(enable    := "ISO_Network_DB".addressReady AND "ISO_Network_DB".tcFound,
               tcPriority := "ISO_Network_DB".tcPriority,   // vanaf ISO_Network 0.10 / TC_Client 0.14
               myAddress := "ISO_Network_DB".freeAddress,
               tcAddress := "ISO_Network_DB".tcAddress,
               ...);
```

VT_Client (vanaf 0.15) en TC_Client (vanaf 0.5) melden zich vanzelf opnieuw aan als `vtAddress` of `tcAddress`
verandert. Valt `vtFound` of `addressReady` weg, dan stoppen ze en starten ze opnieuw zodra alles terug is.

## Nog na te kijken

- **Niet gecompileerd**: geschreven zonder TIA Portal.
- In de CODESYS-export van de designer vanaf 0.6 (vertaald uit deze bron).
- Op de Fendt hebben FB en F7 allebei functie 130. Vanaf 0.6 kiest hij voor `tcAddress` eerst het toestel dat een
  TC Status stuurt (`nodes[].isTc`, `diag.tcStatusSeen`, `diag.lastTcStatusFrom`), dus F7. De status komt om de 2 s:
  in de eerste seconden kan `tcAddress` nog FB zijn en daarna naar F7 gaan; TC_Client meldt zich dan opnieuw aan.
  Vanaf 0.7 blijft de laatste bron van TC Status 6 s gelden, ook als de tabel bij een nieuwe zoekronde gewist wordt
  (anders sprong `tcAddress` even naar FB en begon TC_Client opnieuw).

## Filter in de HW-config (aanbevolen, getest op de Anedo)

*Receive and process all messages* = **No**, met deze rijen (mask-bit 1 = moet overeenkomen):

| Bit mask | Bit verification | Laat door |
|---|---|---|
| `00FF0000` | `00EE0000` | adresclaims |
| `00FF0000` | `00EA0000` | Requests |
| `00FFFF00` | `00E6FF00` | VT Status |
| `00FFFF00` | `00CBFF00` | TC Status |

Zo krijgt de FB enkel wat hij nodig heeft en mist hij niets meer (zonder filter las hij een fractie van de bus).
Laat `rescanInterval` op T#0S: met T#1S zocht hij onophoudelijk opnieuw.
