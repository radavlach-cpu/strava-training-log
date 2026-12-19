# Vlastní metriky (náhrada za Strava Premium)

Od prosince 2026 končí Strava Premium. Relative Effort, Fitness & Freshness, predikce ani analýza zón už nebudou k dispozici, proto se všechny metriky počítají samostatně z hrubých dat (čas, vzdálenost, TF stream, popis aktivity).

## 1. Zátěž tréninku
- **Zónový TRIMP (Edwards)** = Σ minut v zóně × váha zóny (Z1 = 1 … Z5 = 5). Zóny do 18. 12. 2026: Z1 ≤ 130, Z2 131–162, Z3 163–178, Z4 179–194, Z5 ≥ 195. Od 19. 12. 2026 (HRmax 205): Z1 ≤ 131, Z2 132–164, Z3 165–180, Z4 181–196, Z5 ≥ 197.
- Není to stejná škála jako Strava Relative Effort (RE je proprietární a nelineární). Kalibrace z listopadu 2026: RE ≈ 0,6–0,7 × TRIMP u souvislých běhů, ≈ 0,4–0,45 × TRIMP u intervalů. Trend se proto vede jen v TRIMP, se starými RE se přímo nesrovnává.
  - Long 29. 11.: TRIMP 147 (RE 89) | Půlmaraton 22. 11.: TRIMP 391 (RE 272) | Intervaly 28. 11.: TRIMP 141 (RE 61)
- **sRPE** (Foster) = RPE (1–10) × minuty. Jen záloha, když chybí TF data. Hrudní pás od 11/2026 měří spolehlivě i v posilovně, takže TRIMP se počítá u všech tréninků.

## 1b. Přepočet sRPE → TRIMP-ekvivalent (když chybí TF)
sRPE (RPE × min) je jiná škála než zónový TRIMP — nesčítat je dohromady. Kalibrace z Radkových tréninků s TF i RPE:
- HYROX/Brick: 6. 12. RPE 8 × 49 min = 390 sRPE ↔ TRIMP 127 → koeficient ~0,33
- FullBody silová: 26. 11. RPE 6 × 62 min = 375 sRPE ↔ TRIMP ~65 (∅ TF 107, skoro celé Z1) → koeficient ~0,18
- Tempo běh: 4. 12. RPE 5 × 29 min = 146 sRPE ↔ TRIMP 86 → koeficient ~0,59
Použití: TRIMP-ekv. = sRPE × koeficient podle typu. Vždy označit jako odhad. Koeficienty zpřesňovat s každým tréninkem, kde je TF i RPE.
Pozn.: TF i Strava RE silovou zátěž podhodnocují (svalová únava se v tepu neprojeví), sRPE ji zachytí lépe.

## 2. Forma a únava
- **ATL** = exponenciální průměr denní zátěže 7 dní, **CTL** = 42 dní, **TSB (forma)** = CTL − ATL.
- **ACWR** = 7denní / 28denní součet; 0,8–1,3 ok, > 1,5 riziko.
- Počítá se zvlášť pro TRIMP (běh) a sRPE (vše).

## 3. Běžecká ekonomika
- **EF** = rychlost (m/min) / průměrná TF. Porovnávat jen stejný typ běhu (Z2 po rovině).
  - Baseline Z2: 10. 11. 15,1 km 6:21 /km @ 159 → EF 0,989 | 13. 11. 7,9 km 6:37 @ 155 → 0,973 | 29. 11. 10,0 km 6:45 @ 157 → 0,945 (týden po půlmaratonu, den po intervalech)
- **Drift (Pa:HR)** = (EF 1. půlky − EF 2. půlky) / EF 1. půlky, prvních 5 min se vynechává. 29. 11.: 1,3 %.

## 4. Predikce výkonu
- Riegel: T2 = T1 × (D2/D1)^1,06 ze závodů a prahovek, místo Strava predikce.

## Zdroj dat po konci Premium
- Strava MCP konektor podle svého popisu vyžaduje aktivní předplatné, po skončení Premium může přestat fungovat úplně. Ověřit nástrojem eligibility.
- Záloha: export aktivity ze Strava webu (Export GPX / Export Original, funguje i bez Premium) → nahrát do `raw/YYYY-MM/` v repu nebo přiložit do chatu. Z GPX se dopočítá vše výše.
