# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_01-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** alle drie bronnen rechtstreeks via curl/API opgehaald. Windfinder: in plaats van alleen de ForecastSection-widget (die standaard maar 2 dagen volledige golf/wind/getij-data toont) bleek de onderliggende `ForecastDataInit`-payload op de hoofdpagina alle 10 dagen met volledige uurlijkse golf- en getijdata te bevatten — dus dit keer geen gat voor dag 4-9. Soarcast: endpoint `plotPerLocAndUnitReact.php?json&jsonOnly&location=133&day=0/1/2&forecastToShow=harm` met aparte `unit=m/s` (wind+gust) en `unit=deg` (richting) calls; vandaag-station had geen actuele waarnemingen gevuld (alleen voorspellingsreeksen), zoals vaker. windwaarnemingen.nl: `vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min actuals + uurlijkse vsp terugwerkend/vooruit) en `vsp_mrg_wstats.php?st=IJmuiden2` (morgen + overmorgen t/m 15:00).

**Netto beeld — een dinsdag (vandaag) die vrijwel de hele dag letterlijk aan Optimaal voldoet (golf eindelijk boven de 1,1m-grens, stabiel side-shore), een woensdag die overdag diezelfde kwaliteit voortzet maar in de avond uiteenloopt tussen de bronnen (Windfinder ziet bijna windstil, windwaarnemingen en Soarcast zien nog 11-15kts), en een donderdag die terugvalt naar een matige, aflandige bries met dalende golf. De Realitycheck van vanochtend laat zien dat het gemiddelde ongeveer conform windwaarnemingen's eigen voorspelling ligt, maar dat vooral de GUST bij alle drie bronnen fors wordt overschat — gebruik daarom de onderkant van de vlaag-cijfers voor de rest van de dag. In de outlook (dag 4-9) is het beeld zwak: alleen vrijdag 4 december heeft nog enige bruikbare wind, de rest van het blok is vrijwel windstil.**

---

## ⚡ Snel overzicht
- **Dinsdag:** **Optimaal** (±10:00-19:00)
- **Woensdag:** **Optimaal** (±08:00-16:00)
- **Donderdag:** **Matig** (grensgeval met Slecht) (±07:00-10:00)
- **Beste dag in de 7 dagen erna:** vrijdag 4 december — enige dag in het dag 4-9-blok met nog bruikbare (zij het zwakke) wind.

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (04:00-06:10, windwaarnemingen.nl/IJmuiden, omgerekend m/s→kts): **gem. 14,3-16,6 kts**, gust **17,3-20,0 kts**, richting **177-182° (ZUID, side-shore)**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's eigen vsp zag **14,8-16,1 kts gem.** (gust **22,7-23,7 kts**), richting 176-187°. Windfinder (GFS) voorspelde **17,2-17,3 kts gem., 27,9-30,9 kts gust**. Soarcast (Harmonie) voorspelde **19,2-21,4 kts gem., 27,0-27,2 kts gust**.
- Conclusie: het gemiddelde loopt ongeveer **CONFORM** windwaarnemingen's eigen vsp, maar duidelijk **ACHTER** bij zowel Windfinder als Soarcast (1-5kts lager). De gust loopt het hele venster fors **ACHTER** bij alle drie bronnen — zelfs achter windwaarnemingen's eigen (al lagere) vsp-gust: actueel 17,3-20,0kts tegen 22,7-23,7kts voorspeld (windwaarnemingen), 27,9-30,9kts (Windfinder) en 27,0-27,2kts (Soarcast). Richting komt vrijwel exact overeen met de voorspelling. Rest-van-de-dag inschatting: **naar onder bijgesteld, vooral voor de gust** — ga voor de rest van de dag uit van het gemiddelde zoals windwaarnemingen dat voorspelt, maar reken op een gust die eerder in de hoge-teens/lage-twintig kts blijft dan de 27-32kts die Windfinder en Soarcast suggereren. De classificatie blijft echter overeind: het gemiddelde (14-18kts) voldoet ruim aan de Optimaal-band, gust speelt in de criteria geen rol.

---

## 📅 Komende 72 uur

### Dinsdag — Optimaal
- Windfinder (ForecastDataInit, 3-uurlijks, hele dag): wind **16,9-18,4 kts gem.**, gust **27,9-32,0 kts**, richting de hele dag stabiel **side-shore (186-197°)**. Golf **1,14-1,26m** (de hele dag boven de 1,1m-grens), periode **6,55-6,86s** (ruim boven 5s) — dit voldoet letterlijk en de hele dag aan de Optimaal-criteria.
- Soarcast (Harmonie, IJmond): hoger en oplopend door de dag — **18,9-23,3 kts gem., gust 24,1-29,5 kts**, richting 175-194° (zelfde side-shore patroon, bevestigt de classificatie met nog iets meer vermogen).
- windwaarnemingen.nl (eigen Harmonie-vsp, IJmuiden, hele dag): laagste van de drie — **14,0-18,3 kts gem., gust 20,2-26,2 kts**, richting 174-192°; sluit het dichtst aan bij de Realitycheck-actuals van vanochtend.
- Netto — alle drie bronnen en de actuals zijn het eens over richting (stabiel side-shore) en over het feit dat het gemiddelde ruim binnen de Optimaal-band (14-25kts) blijft; de golf (alleen Windfinder) zit de hele dag boven de 1,1m/5s-drempel. De Realitycheck wijst uit dat de GUST bij alle drie bronnen wordt overschat — neem voor de planning windwaarnemingen's onderkant (gem. 14-18kts) en reken op een minder extreme gust dan Windfinder/Soarcast suggereren. Netto: **Optimaal, vrijwel de hele dag**, geen uitgesproken dieptepunt.
- Pier-logica: niet van toepassing (richting de hele dag side-shore, niet aanlandig).
- Getij: laagwater ±04:17 (0,46m), hoogwater ±08:53 (1,73m), laagwater ±16:29 (0,22m), hoogwater ±21:28 (2,06m).
- Beste venster: **±10:00-19:00** — wind 14-18 kts (zie Realitycheck voor de onderkant), gust naar schatting 18-24kts (Windfinder/Soarcast hoger, zie boven), richting 186-189° (side-shore), golf 1,14-1,19m / periode 6,78-6,84s.

### Woensdag — Optimaal
- Windfinder (ForecastDataInit, 3-uurlijks): wind **14,7-17,3 kts gem.** tot ±16:00 (daarna instortend naar 6,6-7,2kts in de avond), gust **25,4-29,8 kts** overdag, richting stabiel **side-shore (194-214°)**. Golf **1,18-1,24m** tot ±16:00 (daarna dalend naar 0,91-1,05m), periode **6,58-6,86s** overdag. Tot ±16:00 voldoet dit letterlijk aan Optimaal; de avond (19:00-22:00) zakt weg in wind (6,6-7,2kts), golf (0,91-1,05m, onder de grens) en draait kort richting licht-aanlandig (242-27°) — maar bij deze zwakke wind is dat niet relevant.
- Soarcast (Harmonie, IJmond): structureel en fors hoger — **13,4-22,7 kts gem., gust 16,9-29,2 kts** — en blijft ook in de avond nog stevig (13,4-15,0kts om 19:00-23:00), in schril contrast met Windfinder's bijna-windstille avond. **Grote modeldivergentie voor de avond — expliciet vermelden, niet middelen.**
- windwaarnemingen.nl (eigen Harmonie-vsp, IJmuiden, hele dag): zit ertussenin — **10,7-18,3 kts gem., gust 15,4-25,7 kts**, richting 188-210°; ziet de avond ook niet windstil worden (10,7-13,4kts om 19:00-23:00), dichter bij Soarcast's lijn dan bij Windfinder's instorting.
- Netto — overdag (±00:00-16:00) zijn alle drie bronnen het eens: stabiel side-shore, gemiddelde ruim in de Optimaal-band, golf (Windfinder) boven de 1,1m/5s-drempel → **Optimaal**. Voor de avond lopen de bronnen sterk uiteen (Windfinder: windstil/Slecht; windwaarnemingen en Soarcast: nog 11-15kts, Matig-grensgeval) — gezien de Realitycheck van vanochtend wijst op Windfinder's neiging tot overschatten bij gust maar niet per se bij het compleet wegvallen van wind, nemen we windwaarnemingen/Soarcast's gematigde avondinschatting serieuzer dan Windfinder's vrijwel windstille voorspelling, al blijft dit onzeker.
- Pier-logica: niet van toepassing overdag (side-shore). 's Avonds kort grensgeval richting licht-aanlandig bij zeer zwakke/onzekere wind — niet relevant genoeg om uit te werken.
- Getij: laagwater ±06:06 (0,47m), hoogwater ±09:55 (1,68m), laagwater ±17:45 (0,24m), hoogwater ±22:34 (2,02m).
- Beste venster: **±08:00-16:00** — wind 14,7-17,3 kts (Windfinder; windwaarnemingen vergelijkbaar, Soarcast hoger), gust 25,4-29,8 kts (Windfinder/Soarcast; windwaarnemingen lager, 22,0-25,5kts), richting 194-206° (side-shore), golf 1,18-1,24m / periode 6,61-6,86s.

### Donderdag — Matig (grensgeval met Slecht)
- Windfinder (ForecastDataInit, 3-uurlijks): wind **10,2-11,5 kts gem.**, gust **17,6-20,2 kts**, richting draaiend van **licht aflandig naar pal aflandig (57-81°)** — een aflandige bries die door de dag geleidelijk verder ronddraait en verzwakt. Golf daalt gestaag van **0,88m naar 0,47m**, periode stabiel **5,39-5,48s** (net boven de 5s-grens, golfhoogte ruim onder de 1,1m-Optimaal-grens).
- windwaarnemingen.nl (eigen Harmonie-vsp, IJmuiden, data t/m 15:00): lager — **2,5-10,9 kts gem.** (zeer zwak 's nachts, 00:00-04:00: 2,5-8,2kts), **gust 5,2-16,7 kts**, richting 64-289° (grillig 's nachts, vanaf ±05:00 stabieler aflandig 64-79°, vergelijkbaar met Windfinder's richting overdag). Overdag (08:00-15:00) komt windwaarnemingen met gust 14,8-16,7kts net onder/op Windfinder's 17,6-20,2kts uit — opnieuw de bekende onderschatting van de gust door windwaarnemingen t.o.v. Windfinder, consistent met de Realitycheck.
- Netto — aflandige, afnemende bries. Volgens Windfinder's gust (steeds ≥16kts) ontsnapt de dag net aan de strikte Slecht-regel (gust<16 ÉN gem<14) en valt hij in **Matig** (wind<15kts, golf<1,1m); volgens windwaarnemingen's lagere gust-cijfers (soms net <16kts, vooral 's nachts) raakt de dag op meerdere momenten wél de Slecht-regel. Een oprechte grensgeval — classificeer als **Matig, met Slecht als reëel alternatief** afhankelijk van welke bron je volgt. Aflandige wind betekent in elk geval vlak water dicht bij de kust.
- Pier-logica: niet van toepassing (aflandige wind, niet aanlandig).
- Getij: laagwater ±07:06 (0,43m), hoogwater ±10:59 (1,66m), laagwater ±18:58 (0,22m).
- Beste venster: **±07:00-10:00** — wind 10,5-11,5 kts, gust 19,1-20,2 kts (Windfinder; windwaarnemingen lager), richting 65-75° (aflandig), golf 0,70-0,84m / periode 5,42-5,48s — het sterkste en nog relatief golfrijke moment voordat de dag verder verzwakt.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Windfinder (GFS, enige bron zo ver vooruit) voor **vrijdag 4 december t/m woensdag 9 december** — volledige uurlijkse golf/wind/getijdata voor het hele blok beschikbaar deze run (geen interpolatie nodig).

- **Vrijdag 4 december** (dag 4): **9,2-10,6 kts gem.**, gust **15,3-20,3 kts**, richting stabiel **pal aflandig (83-94°)**. Golf zwak en afnemend **0,26-0,43m**, periode **5,48-6,29s**. Grotendeels **Matig**, met twee kortstondige dips naar **Slecht** (13:00 en 22:00, waar gust net onder 16kts zakt samen met gem<14). De enige dag in dit blok met nog enige bruikbare wind.
- **Zaterdag 5 december** (dag 5): **4,3-8,6 kts gem.**, gust **4,7-14,2 kts**, golf **0,20-0,25m** — vrijwel windstil. **Slecht**.
- **Zondag 6 december** (dag 6): **2,7-6,1 kts gem.**, gust **2,7-8,2 kts**, golf **0,30-0,47m** — windstil. **Slecht**.
- **Maandag 7 december** (dag 7): **5,1-8,7 kts gem.**, gust **6,7-13,3 kts**, golf oplopend naar **0,49-0,71m**, richting draaiend naar NW/N in de avond — maar wind te zwak om iets uit te maken. **Slecht**.
- **Dinsdag 8 december** (dag 8): **4,8-9,5 kts gem.**, gust **5,8-13,2 kts**, golf **0,71-0,83m**, richting overwegend licht-aanlandig/aanlandig (290-341°) — golf nadert de pier-logica-drempel (≥0,8m) maar wind blijft te zwak om relevant te zijn. **Slecht**.
- **Woensdag 9 december** (dag 9): **6,1-7,6 kts gem.**, gust **6,9-9,3 kts**, golf oplopend naar **0,90-1,01m**, richting draaiend naar side-shore/licht-aanlandig (104-189°) — golf en richting ogen aardig, maar de wind blijft ruim onder elke bruikbare drempel. **Slecht**.

**Beste dag: vrijdag 4 december** — als enige dag in dit blok nog een bruikbare (aflandige, matige) bries, de rest van het blok is vrijwel windstil. Kans: **laag**. ⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
