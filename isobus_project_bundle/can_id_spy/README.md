# CAN_IdSpy: welke CAN-ID's komen binnen op een receive proxy? (versie 0.2)

Testblok om na te kijken of het filter van een receive proxy van de ET 200SP CM CAN werkt.
Met `filterId1..4` = 0 zet het zelf geen filter: je ziet dan wat de hardwareconfiguratie van die proxy
doorlaat. Met een of meer ID's zet het die als filter (zoals VT_Client), bij elke stijgende flank van
`enable` of `clear`. `16#FFFF_FFFF` = alle ID's (volgens Siemens).

## Gebruik

1. `CAN_IdSpy.scl` toevoegen als externe bron › *Blokken genereren uit bron* (vereist de bibliotheek LCan).
2. VT_Client uitzetten (`enable := FALSE`) of niet aanroepen: twee blokken op dezelfde proxy storen elkaar.
3. Elke cyclus aanroepen, met dezelfde proxy als VT_Client:

```
"CAN_IdSpy_DB"(enable       := TRUE,
               clear        := "SpyClear",
               ignoreFilter := FALSE,
               canStatus    := "PLC_1.CM CAN_1.CAN transparent.Status",
               hwIdCmCan    := "Local~CM_CAN_1",
               rxProxyIndex := 3,
               filterId1    := 16#1CE6_FF26,   // 0 = niet gebruikt
               filterId2    := 16#0,
               rxProxyIn    := "VTRcvIn",
               rxProxyOut   := "VTRcvOut");
```

4. In de instance-DB (online, *Momentopname* of monitoren):
   - `ids[0..31]` en `counts[0..31]`: elk ID dat binnenkwam en hoe vaak;
   - `lastIds[0..15]`: de laatste 16 ID's; `frames`, `distinctIds`, `lastId`, `lastData`.

Met `clear` (stijgende flank) begin je opnieuw te tellen, bv. na een wijziging aan het filter.

## Wat je verwacht voor proxy 3 "VT" (filter met 4 regels, VT op 16#26, PLC op 16#90)

Alleen ID's die eindigen op `9026` (VT aan ons), `E6FF26` (VT Status, ± 1 per seconde), `EAFFxx`
(verzoeken aan iedereen) en `EA90xx` (verzoeken aan ons). Zonder VT_Client zie je vooral `1CE6FF26`.
Staan er ID's van de tractor in (bv. `0CFE11F0`, `18FFFAF0`), dan filtert de proxy niet.

Met `ignoreFilter := TRUE` ontvangt hij alles: dat toont welke ID's er op de bus zijn.

## Stappen om het filter te testen

1. `filterId1 := 16#FFFF_FFFF`: komt er alles binnen, dan werkt het zetten van een filter.
2. `filterId1 := 16#1CE6_FF26`: hoort enkel de VT Status door te laten (± 1 per seconde).
3. Komt er bij stap 2 niets binnen: `filterIdFormat := 0` proberen, en dan `filterId1 := 16#9CE6_FF26`
   (met bit 31, zoals sommige bibliotheken een 29-bit ID schrijven).

Na elke wijziging: `clear` één keer TRUE maken (of `enable` uit en aan) zodat het filter opnieuw gezet wordt.
