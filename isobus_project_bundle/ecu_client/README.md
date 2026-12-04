# ECU_Client: tractordata ontvangen, alles in één blok (versie 0.7)

Ontvangt de berichten van de tractor-ECU (TECU) en zet ze in `"typeIsoTractor"`: motor, wiel- en grondsnelheid,
Machine Selected Speed, achter- en voorhef, aftakassen, aux-ventielen, positie en richting. Zoals VT_Client en
TC_Client doet één blok alles: receive proxy, ontvangstfilter, diagnose en herstarten. Het adres van de tractor-ECU komt van ISO_Network.
Het decoderen gebeurt met `ISO_TractorDecode` (map `tia_isobus_decoder`) als multi-instance, dus met dezelfde
datatypes en schaling als de decoder.

Vanaf 0.4 kan het blok ook **opdrachten sturen** (hef, aftakas, aux-ventielen): zie "Opdrachten aan de tractor".
Daarvoor is een eigen transmit proxy nodig en het adres dat ISO_Network claimt.

Vanaf 0.5 ontvangt het blok ook de **verlichting** van de tractor (Lighting Command); vanaf 0.6 staat die in `tractor.lights`: zie "Verlichting".

| Bestand | Inhoud |
|---|---|
| `../tia_isobus_decoder/01_ISO_Types.udt` | `typeIsoTractor` en zijn delen |
| `../tia_isobus_decoder/02_ISO_TractorDecode.scl` | FB `ISO_TractorDecode` en zijn FC's |
| `01_ECU_Types.udt` | `typeEcuDiag`, `typeEcuCommand` |
| `02_ECU_Client.scl` | FB `ECU_Client` en FC `ECU_Elapsed` |

## Importeren

*Blokken genereren uit bron*, in deze volgorde:
`01_ISO_Types.udt` → `02_ISO_TractorDecode.scl` → `01_ECU_Types.udt` → `02_ECU_Client.scl`.
Maak een global DB `TractorData` met `tractor : "typeIsoTractor"`.

## Hardware

- **Eigen receive proxy** (niet die van VT_Client, TC_Client of ISO_Network) met *Receive and process all messages*
  = **No** en **één** filterrij: Format All, Bit mask `00000000`, Message type All, Bit verification `00000000`.
  Het runtime-filter van het blok vervangt die rij (handleiding CM CAN p. 67). Vanaf 0.7 zet het blok zijn filter vanzelf
  opnieuw als er `foreignLimit` (10) vreemde frames binnen 5 s komen (`diag.filterResets`); zie `tc_client/README.md`.
- De index in de proxytabel van TIA staat in **hex**: "14 hex" = `rxProxyIndex := 16#14`. Geef nooit
  de index van een andere proxy (bv. die van TC_Client): het blok overschrijft dan het filter van dat blok.
- **Doorvoer:** de LCan-receive-FB geeft 1 frame per 2 aanroepen. De tractor stuurt ongeveer 100 tot 160 frames/s
  (10 berichten van 100 ms plus de ventielen). Bij een cyclus van 10 ms haal je er maar 50: roep het blok daarom aan
  in een **cyclische interrupt-OB van 2 tot 5 ms** (bv. OB30). `diag.rxPerSecond` toont wat er binnenkomt.

## Aanroepen

```
"ECU_Client_DB"(enable       := TRUE,
                tecuAddress  := "ISO_Network_DB".tecuAddress,   // 16#FF = wachten
                canStatus    := "PLC_1.CM CAN_1.CAN transparent.Status",
                hwIdCmCan    := <systeemconstante CM CAN>,
                rxProxyIndex := 16#14,
                tractor      := "TractorData".tractor,
                rxProxyIn    := "EcuRcvIn",
                rxProxyOut   := "EcuRcvOut",
                // vanaf 0.4, opdrachten (laat commandEnable FALSE als je enkel wil lezen):
                commandEnable := "HefVrijgave" AND "ISO_Network_DB".addressReady,
                myAddress    := "ISO_Network_DB".freeAddress,
                cmd          := "TractorData".cmd,          // "typeEcuCommand"
                txProxyIn    := "EcuSendIn",
                txProxyOut   := "EcuSendOut");

IF "ECU_Client_DB".receiving AND "TractorData".tractor.wheelSpeed.stat.valid THEN
    #snelheid := "TractorData".tractor.wheelSpeed.speed;   // zie tia_isobus_decoder/README.md voor de velden
END_IF;
```

Met `ISO_Network`: `enable := "ISO_Network_DB".ecuFound` en `tecuAddress := "ISO_Network_DB".tecuAddress`. Verandert
het adres, dan zet het blok het filter opnieuw (`diag.addressChanges`).

## Wat er gebeurt

- **Adres** (vanaf 0.3): het blok zoekt niet meer zelf. Zolang `tecuAddress` 16#FF is, wacht het
  ('wacht op tecuAddress (ISO_Network)'). `receiveAll` is weg: alles ontvangen ging met `ignoreRcvFilterSetting`
  TRUE, en daarmee kwam op de CM CAN niets binnen.
- **Filter**: motor, wiel- en grondsnelheid, MSS, achter- en voorhef, achterste en voorste aftakas met `priority`
  (standaard 3), positie en richting met `navPriority` (standaard 6), en `auxValveCount` aux-ventielen (0 tot 6).
  Een J1939-ID bevat de prioriteit: stuurt de tractor een bericht met een andere prioriteit, dan komt het niet door.
  Kijk dan met CAN_IdSpy welke ID's er zijn en pas `priority`/`navPriority` aan (op de Fendt: hef `0CFE469A`, prioriteit 3).
- **Tractor-ECU weg** (`lostTime`, standaard 2 s, niets ontvangen): `tractorLostCount` stijgt en `receiving` valt
  weg. Een nieuw `tecuAddress` van ISO_Network → filter opnieuw (`addressChanges`).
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
- De bitvolgorde van het Lighting Command (zie "Verlichting") is nog niet nagekeken op de Fendt.

## Opdrachten aan de tractor (vanaf 0.4, ISO 11783-7 klasse 3)

| PGN | Opdracht | Uit `cmd` |
|---|---|---|
| 65090 (FE42) Hitch and PTO Commands | hefpositie voor/achter, aftakastoerental, in/uit, 540/1000, economy | `rearHitch`, `frontHitch`, `rearPto`, `frontPto` |
| 65072 + n (FE30 + n) Auxiliary Valve n Command | debiet, blokkeren/uitschuiven/intrekken/zweven, fail-safe | `auxValve[n]` |

- Enkel wat `enable` heeft gaat mee; de rest van het bericht is "geen opdracht" (16#FF / 2#11).
- Elke `cmdPeriod` (100 ms) opnieuw, met prioriteit `cmdPriority` (3), vanaf ons adres `myAddress`. Het adres moet
  geclaimd zijn (ISO_Network met `claimAddress`), anders negeert de tractor ons.
- **Stoppen** = `commandEnable` of `enable` FALSE: dan stuurt het blok niets meer en laat de tractor de controle na
  zijn time-out los. Er gaat geen apart "stop"-bericht.
- **Terugkoppeling:** de tractor meldt in zijn eigen statusberichten wat hij doet. In `tractor.rearHitch` /
  `frontHitch` / `rearPto` / `frontPto` staan `limitStatus` en `exitCode` (waarom hij een opdracht niet of niet meer
  volgt); in `tractor.auxValveFlow[n]` het debiet. Diag: `cmdFrames`, `cmdLate` (cyclus te traag), `cmdSendErrors`,
  `cmdSendStatus`.
- Doorvoer: 1 frame per ongeveer 3 cycli. Met hef + aftakas en 4 ventielen = 5 frames per 100 ms: roep het blok aan in
  een cyclische OB van 2 tot 5 ms (zoals voor het ontvangen al nodig is).

**Of de tractor ze aanneemt, is niet zeker.** Een tractor voert opdrachten van een werktuig enkel uit als hij
klasse 3 ondersteunt én de bestuurder het toelaat. Fabrikanten (ook Fendt) vragen daarvoor vaak een AEF-gecertificeerd
werktuig (TIM); een ongecertificeerd werktuig wordt dan genegeerd of geweigerd (`exitCode`). Test eerst met de
tractor stil en de hef zonder last, en houd een noodstop bij de hand.

> **Veiligheid:** het blok stuurt wat in `cmd` staat. Je eigen logica beslist wanneer dat veilig is (vrijgave door de
> bestuurder, stilstand, zicht op het werktuig).

## Verlichting (vanaf 0.5, in `tractor.lights` vanaf 0.6)

De tractor stuurt het **Lighting Command** (PGN 65089, 16#FE41; op de Fendt `0CFE419A`, ongeveer 1 keer per seconde)
naar de werktuigen: welke lampen aan moeten. Dat werkt al met **contact aan en motor uit**. ECU_Client zet het filter,
ISO_TractorDecode (0.2) zet het in `tractor.lights`, net als de andere tractordata. Zo kunnen PLC-uitgangen de lampen
van de tractor volgen:

```
"LampWerkAchter" := "TractorData".tractor.lights.stat.valid AND "TractorData".tractor.lights.rearLowWork;
"Zwaailicht"     := "TractorData".tractor.lights.stat.valid AND "TractorData".tractor.lights.beacon;
```

- Elke lamp heeft 2 bits: 00 = uit, 01 = aan, 11 = geen info. Een Bool is TRUE bij 01.
- `lights.stat.valid` valt weg als er langer dan `timeoutSlow` (3 s) geen Lighting Command kwam; `lights.stat.rxCount` telt ze.
- Het filter gebruikt `priority` (Fendt: 3). Daardoor is `auxValveCount` nu max. 5 (samen 16 filters).

| Byte | bits 1-2 | bits 3-4 | bits 5-6 | bits 7-8 |
|---|---|---|---|---|
| 0 | highBeam | lowBeam | alternateHead | daytimeRunning |
| 1 | leftTurn | rightTurn | beacon | frontFog |
| 2 | leftStop | rightStop | centerStop | backUp |
| 3 | tractorMarker | implementMarker | tractorClearance | implementClearance |
| 4 | rearHighWork | rearLowWork | undersideWork | rearFog |
| 5 | frontHighWork | frontLowWork | sideHighWork | sideLowWork |
| 6 | implLeftForward | implRightForward | implOem1 | implOem2 |
| 7 | implRearWork | implLeftFacing | implRightFacing | dataRequest |

**Nakijken:** de volgorde komt uit ISO 11783-7 en is nog niet op de tractor getest. Zet één lamp aan en uit en kijk
welke 2 bits in `lights.raw` wisselen. Klopt een lamp niet, geef dan `raw` door met welke lamp aan stond.

Lighting Data (PGN 65088, het antwoord van een werktuig op `dataRequest`) stuurt het blok nog niet; dat is niet nodig
om de lampen te volgen.
