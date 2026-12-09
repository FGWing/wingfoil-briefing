# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_09-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** alle drie bronnen rechtstreeks via endpoints opgehaald. Windfinder: hoofdpagina (vandaag+morgen+overmorgen, uurlijks) plus Superforecast-pagina (dag 4-9, 3-uurlijks). Soarcast: `/sc/plotPerLocAndUnitReact.php` (wind/gust via `unit=m/s`, richting via `unit=deg`), per dag — de "Windsnelheid/Windvlaag"-actuals-dataset stond om 06:00 nog overal op 0 (geen sensordata binnen), dus geen Soarcast-actuals vandaag. windwaarnemingen.nl: `/database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag) resp. `?st=IJmuiden2` (morgen/overmorgen); geen "Voorspelling init"-tijdstip zichtbaar op deze endpoints.

**Netto beeld — vandaag (woensdag) is een forse modeldivergentie tussen de bronnen, met de actuals van vanochtend die vooralsnog de zwakke kant bevestigen, gevolgd door een wisselvallige donderdag en een sterke, consistente vrijdag.** Windfinder en Soarcast zien woensdag een storm opbouwen (12-20kts gem., gust tot 31kts, richting draaiend van licht naar pal aanlandig), maar windwaarnemingen.nl's eigen voorspelling blijft de hele dag laag (4,8-9,9kts, gust 6,4-14,6kts) — en de gerealiseerde metingen van vanochtend vroeg (04:00-06:10) liggen daar duidelijk dichter bij dan bij Windfinder/Soarcast, die beide zo'n twee keer te hoog zaten voor diezelfde uren. Donderdag is wisselvallig: pal aanlandige branding overdag (Slecht op het open strand, maar met een kansrijk Optimaal-venster bij IJmuiden vanaf ~13:00 dankzij de pierzone-hoek + Zuidpier-beschutting), gevolgd door een schone **Optimaal** voor iedereen in de avond (20:00-23:00, side-shore, golf 1,70-1,78m/6,87-6,90s). Vrijdag 11 december zet de beste lijn van het blok door: vrijwel de hele dag Optimaal of een zeer sterk grensgeval daarvan (14-22kts, golf 1,66-2,02m/6,93-8,09s, nooit pal aanlandig), met IJmuiden de hele dag in het voordeel. In de outlook (dag 4-9) springt geen enkele dag er overtuigend uit: zaterdag t/m dinsdag blijven grotendeels te zwak, en woensdag 16/donderdag 17 december hebben wel de goede papieren (wind, golf, richting) maar met gust tot 28-35kts waarschijnlijk te extreem voor de meeste riders — en twee dagen (maandag 14, dinsdag 15 december) zijn fors neerwaarts herzien t.o.v. de vorige briefing.

---

## ⚡ Snel overzicht
- **Woensdag:** **Onzeker — modeldivergentie** (vermoedelijk Matig/te zwak, maar mogelijk een gevaarlijke storm met een kansrijk Optimaal-venster bij IJmuiden vanaf ~09:00 als Windfinder/Soarcast toch gelijk krijgen — check vóór vertrek opnieuw)
- **Donderdag:** **Wisselvallig** — Slecht/branding overdag (kansrijk bij IJmuiden vanaf ~13:00), schone **Optimaal** voor iedereen **20:00-23:00**
- **Vrijdag:** **Optimaal** (beste venster **17:00-19:00**, side-shore, golf 1,93-1,99m)
- **Beste dag in de 7 dagen erna:** woensdag 16 december — venster 16:00-19:00 (side-shore, wind 15-17kts, golf 1,48-1,49m/6,37-6,67s), maar met hoge gust (28-32kts, windkracht 7) dus vooral voor ervaren riders.

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (04:00-06:10, windwaarnemingen.nl/IJmuiden): **gem. 9,73kts (04:00) → 10,10 (04:30) → 9,26 (05:00) → 9,15 (05:30) → 8,53 (06:00) → 9,44kts (06:10)**; gust **11,36 → 11,50 → 11,15 → 10,47 → 10,12 → 11,36kts**; richting **249° → 256° → 259° → 263° → 263° → 268°** (WZW → WEST).
- Was voorspeld voor diezelfde uren: windwaarnemingen's eigen vsp zag **8,7kts (04:00) → 9,4 (05:00) → 9,1kts (06:00)**, gust **12,1 → 12,6 → 12,5kts**, richting 261° → 269° → 272°. Windfinder zag voor diezelfde uren echter al **15,9 → 17,9 → 15,2kts**, gust **25,0 → 23,7 → 25,4kts**, richting 273° → 287° → 283°. Soarcast zag nóg hoger: **18,8 → 20,0 → 19,6kts**, gust **23,0 → 24,7 → 24,5kts**, richting 263° → 270° → 272°.
- Conclusie: het gemiddelde loopt qua kracht **ongeveer conform windwaarnemingen's eigen (lage) vsp**, maar **fors ACHTER op zowel Windfinder als Soarcast** — die voorspelden voor deze uren al meer dan het dubbele van wat werkelijk gemeten wordt. De gust blijft ook iets achter op windwaarnemingen's eigen vsp. De richting draait bovendien langzamer naar WNW dan alle drie de bronnen voorspelden (actueel blijft WZW/WEST, modellen zagen al WNW). Rest-van-de-dag inschatting: **neerwaarts bijgesteld t.o.v. Windfinder/Soarcast's stormscenario** — de werkelijke opbouw kan vertraagd zijn (later dan voorspeld) of zwakker uitvallen dan beide dynamische modellen nu zeggen. Met slechts ~2 uur overlap is dit nog geen hard bewijs, dus: **check dicht bij vertrek opnieuw**, zeker voor het middaguur-venster bij IJmuiden.

---

## 📅 Komende 72 uur

### Woensdag — Onzeker: modeldivergentie (vermoedelijk Matig, mogelijk storm met IJmuiden-kans)
- Windfinder (uurlijks, hele dag): richting draait van licht aanlandig 's nachts (**251-257°**) naar vanaf 03:00 pal aanlandig (**261-331°**, Zandvoort-hoek) en blijft dat de rest van de dag. Wind **12,3-20,7 kts gem.**, gust **17,0-30,9 kts** (piek 08:00-13:00). Golf loopt op van **0,72m naar 1,70m**, periode **4,75-6,74s**.
- Soarcast (Harmonie) bevestigt richting en opbouw, maar nog sterker: **10,3-20,5 kts gem.** (al 18-20kts vanaf 04:00), gust tot **27,8 kts**.
- windwaarnemingen.nl (eigen vsp, hele dag): blijft laag de HELE dag — **4,8-9,9 kts gem.**, gust **6,4-14,6 kts**, nooit boven de Matig-drempel. De actuals van vanochtend (zie Realitycheck) bevestigen deze zwakke lijn, niet Windfinder/Soarcast.
- ⚠️ **Grote onzekerheid voor de rest van de dag** — zie Realitycheck. Twee scenario's: (1) windwaarnemingen heeft gelijk → de hele dag blijft **Matig/te zwak** (gust<16 en gem<14 op bijna elk tijdstip); (2) Windfinder/Soarcast krijgen gelijk (mogelijk vertraagd t.o.v. hun eigen tijdstippen) → vanaf de ochtend een **gevaarlijke storm met grote branding** op het open strand/Wijk aan Zee (pal aanlandig + golf tot 1,70m + gust tot 31kts, windkracht 6-7, mogelijke Reddingsbrigade-pierensluiting 08:00-13:00).
- 🌊 **Piernuance (bij scenario 2):** vanaf ~09:00 (richting 299°+) draait de hoek bij IJmuiden's eigen pierzone-referentie (150°/330° i.p.v. de open-strandhoek) naar **side-shore** in plaats van pal aanlandig — gecombineerd met de Zuidpier die de NW-golfslag blokkeert, zou dat bij **IJmuiden** een kansrijk **Optimaal**-venster opleveren (wind 16-21kts, golf >1,5m/periode >6s) terwijl Wijk aan Zee en het open strand dan pal aanlandig/Slecht-door-branding blijven.
- Getij (Windfinder): hoogwater 03:50 (1,97m) en 15:58 (2,04m), laagwater 11:45 (0,35m); bij vloed zwaardere shorebreak, ook aan de beschutte kant.
- Bronnen: grote divergentie — Windfinder/Soarcast storm, windwaarnemingen.nl zwak → actuals bevestigen vooralsnog windwaarnemingen. Classificatie blijft onzeker, check dicht bij vertrek opnieuw.

### Donderdag — Wisselvallig: Slecht/branding overdag, kansrijk IJmuiden vanaf 13:00, Optimaal voor iedereen 's avonds
- Windfinder (uurlijks, hele dag): richting pal aanlandig 's nachts/overdag (**266-301°**, Zandvoort-hoek) tot ~19:00, dan side-shore vanaf 20:00 (**22°, 6°, 358°, 7°**). Wind **8,6-22,9 kts gem.**, gust **15,3-31,6 kts** (piek 09:00-19:00, 25-32kts — boven de Reddingsbrigade-pierensluitingsdrempel van 27kts). Golf hoog de hele dag: **1,21-1,78m**, periode **5,82-7,75s**.
- 06:00-07:00 nog te zwak (Matig/Slecht, gem onder 11kts). Vanaf ~09:00 (pal aanlandig + grote golf + gust vaak >27kts) **Slecht door grote branding** op het open strand/Wijk aan Zee.
- 🌊 Piernuance: vanaf ~13:00 (richting 290°+) wordt het bij IJmuiden's eigen pierzone-hoek **side-shore** — met wind 18-22kts en golf 1,58-1,78m/5,82-6,73s is dat daar een kansrijke **Optimaal**-sessie, terwijl Wijk aan Zee pal aanlandig en risicovol blijft.
- 20:00-23:00: richting side-shore voor het hele gebied, wind **17,6-19,2 kts**, gust **20,2-25,6 kts**, golf **1,70-1,78m/6,87-6,90s** → schone **Optimaal**, geen pier-nuance meer nodig.
- Getij: hoogwater 04:28 (1,95m) en 16:34 (2,08m), laagwater 00:20 (0,46m) en 12:20 (0,30m); bij vloed zwaardere shorebreak, ook aan de beschutte kant.
- Bronnen: alleen Windfinder (Soarcast/windwaarnemingen.nl kijken niet zo ver vooruit) — geen kruisvalidatie mogelijk, dichter bij de tijd opnieuw checken.

### Vrijdag — Optimaal (grensgeval tijdens de iets aanlandigere uren)
- Windfinder (uurlijks, hele dag): richting pendelt tussen licht aanlandig en side-shore (**321-351°**, Zandvoort-hoek) — nooit pal aanlandig. Wind **13,8-21,7 kts gem.**, gust **19,3-27,8 kts**. Golf hoog en stabiel: **1,66-2,02m**, periode **6,93-8,09s** — ruim boven de Optimaal-drempel de hele dag.
- Op de side-shore uren (bv. 17:00-19:00, 332-335°) een schone **Optimaal**; op de licht-aanlandige uren (bv. 08:00-12:00, 321-331°) een zeer sterk grensgeval daarvan (wind/golf kloppen, richting net iets te veel naar aanlandig voor een perfecte match).
- Beste venster: **17:00-19:00** — wind 16,2-17,7kts, gust 19,9-21,4kts, golf 1,93-1,99m/7,93-8,09s, richting side-shore (332-335°).
- 🌊 Piervoorkeur: richting (320-351°) valt de hele dag in de NW-bucket → **IJmuiden** favoriet, Zuidpier blokkeert de aanhoudende golfslag.
- Getij: hoogwater 05:03 (1,92m) en 17:10 (2,09m), laagwater 00:50 (0,47m) en 12:51 (0,25m).
- Bronnen: alleen Windfinder (buiten 48-72u bereik van Soarcast/windwaarnemingen) — bevestigt hetzelfde beeld als gisteravond voorspeld, nu met iets hogere piekwaarden (tot 21,7kts/27,8kts gust).

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Windfinder (GFS, enige bron zo ver vooruit) voor **zaterdag 12 december t/m donderdag 17 december**.

- **Zaterdag 12 december** (dag 4): grotendeels te zwak (wind 2,8-13,4kts gem., richting pal aanlandig/licht aanlandig overdag, golf dalend van 1,46m naar 0,79m) — overwegend **Slecht/Matig**, met een lichte verbetering naar een grensgeval **Goed** rond 22:00 (side-shore 207°, 15,4kts/gust 20,5kts, golf nog 0,79m<1,1m-drempel).
- **Zondag 13 december** (dag 5): richting vrijwel de hele dag pal aanlandig (**268-288°**), wind **17,0-19,6 kts gem.**, gust **23,3-29,5 kts** — pittig, maar golf blijft net onder de Optimaal-drempel (0,76-1,02m) en de aanhoudend aanlandige hoek maakt dit geen schone sessie: grensgeval **Matig**, met een lichte waarschuwing voor shorebreak gezien de hoge gust.
- **Maandag 14 december** (dag 6): wind blijft zwak de hele dag (**2,8-16,2 kts gem.**, meeste uren onder 10kts), richting draait van pal aanlandig 's nachts naar aflandig/side-shore overdag — overwegend **Slecht** door te weinig wind. **Fors neerwaarts herzien** t.o.v. de vorige briefing (die nog 12,5-17,8kts overdag/'s avonds zag).
- **Dinsdag 15 december** (dag 7): ook neerwaarts herzien — wind nu **6,2-13,0 kts gem.** (was 16,0-22,7kts), richting licht aanlandig/side-shore. Grotendeels **Matig**, met een kort grensgeval **Goed(b)** om 19:00 (10,2kts/gust 17,9kts, side-shore, golf 1,33m/6,10s).
- **Woensdag 16 december** (dag 8): wind **11,2-20,4 kts gem.**, gust **19,9-34,3 kts(!)**, richting side-shore (231-256°) de hele dag. Golf stevig: **1,29-1,49m**, periode **6,01-6,73s**. Vanaf 16:00 (wind 15,0-20,4kts, golf 1,48-1,49m) op papier een schone **Optimaal** — maar de gust loopt dan op tot 28-34kts (windkracht 7), dus waarschijnlijk alleen geschikt voor ervaren riders.
- **Donderdag 17 december** (dag 9): 's nachts nog extremer (gust tot 34,7kts), overdag gematigder (wind 16,0-21,6kts, gust 22,1-26,9kts) maar richting draait dan naar pal aanlandig (**290-328°**) — minder aantrekkelijk door het hernieuwde brandingsrisico.

**Beste dag: woensdag 16 december**, venster **16:00-19:00** — de enige dag in dit blok met een complete combinatie van goede wind (15,0-17,3kts), hoge golf (1,48-1,49m/6,37-6,67s) én side-shore richting, plus IJmuiden-pierbeschutting beschikbaar zodra de richting aanlandiger wordt. Kans op een mooie sessie: **gemiddeld** voor woensdag 16 (sterke papieren, maar de hoge gust geeft twijfel of het voor de meeste riders prettig is), **laag-tot-gemiddeld** voor donderdag 17 (goede wind maar terug pal aanlandig) en zondag 13 (golf net te laag), **laag** voor zaterdag 12, maandag 14 en dinsdag 15 (grotendeels te zwak). ⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw. Let op: t.o.v. de briefing van gisteren zijn maandag 14 en dinsdag 15 december fors neerwaarts herzien — een extra signaal dat ook woensdag 16/donderdag 17 nog kunnen veranderen.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
