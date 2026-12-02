# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_02-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** alle drie bronnen rechtstreeks via curl/API opgehaald. Windfinder: de hoofdpagina bleek dit keer zelf al volledige uurlijkse wind/golf/getijdata voor alle 10 dagen te bevatten (via de `ForecastSection`-component voor dag 1-2 en een `ForecastDataInit`-component voor dag 4-11, beide als geserialiseerde JSON in een `props`-attribuut) — geen aparte Superforecast-fetch nodig. Soarcast: het eerder gebruikte endpoint `/web/plotPerLocAndUnitReact.php` gaf nu 404; het pad is verhuisd naar `/sc/plotPerLocAndUnitReact.php` (gevonden door de huidige JS-bundel te doorzoeken) — zelfde parameters (`location=133`, `day=0/1/2`, `unit=m/s` resp. `deg`). windwaarnemingen.nl: `database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min actuals + uurlijkse vsp) en `database/vsp_mrg_wstats.php?st=IJmuiden2` (morgen volledig + overmorgen t/m 15:00); vandaag-station had wél actuele waarnemingen gevuld tot 06:10.

**Netto beeld — een woensdag (vandaag) die de hele dag stevig en stabiel side-shore is en ruim aan Optimaal voldoet (golf boven 1,1m, periode ruim boven 5s), met een nuance: bij de IJmuiden-pierzone valt de richting net binnen "licht aanlandig" i.p.v. side-shore, waardoor Wijk aan Zee vandaag de rustigere kant is. Donderdag draait de wind naar aflandig en valt sterk terug (9-13kts) — golf te laag voor meer dan Matig. Vrijdag is al nagenoeg windstil (Slecht). De Realitycheck laat zien dat het gemiddelde vanochtend duidelijk VOOR loopt op windwaarnemingen's eigen voorspelling (+2,5-4,5kts) en ongeveer conform Windfinder, maar de GUST blijft juist fors ACHTER bij zowel Windfinder als Soarcast — gebruik voor de rest van de dag dus de hogere kant van het gemiddelde maar de lagere/windwaarnemingen-achtige gust-cijfers. In de outlook (dag 4-9) is het beeld zwak tot windstil: enkel dinsdag 8 december (vroeg, voor zonsopkomst) en zondag 6 december (rond de schemering) laten een korte, bescheiden piek zien — geen van beide praktisch in volle daglicht, dus kans op een echt bruikbare sessie blijft laag.**

---

## ⚡ Snel overzicht
- **Woensdag:** **Optimaal** (±08:00-16:30)
- **Donderdag:** **Matig** (±01:00-07:00)
- **Vrijdag:** **Slecht**
- **Beste dag in de 7 dagen erna:** dinsdag 8 december — hoogste piek van het blok (11-12,5kts/gust tot 19kts), al valt dit vroeg in de nacht vóór zonsopkomst.

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (04:50-06:10, windwaarnemingen.nl/IJmuiden, omgerekend m/s→kts): **gem. 17,0-20,1 kts**, gust **19,5-24,6 kts**, richting **195-201° (ZZW/ZUID, side-shore)**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's eigen vsp zag **14,6-15,9 kts gem.** (gust **22,2-23,1 kts**), richting 189-195°. Windfinder (GFS) voorspelde voor 04:00-07:00 **16,9-17,7 kts gem., 29,1-31,1 kts gust**. Soarcast (Harmonie) voorspelde voor 04:00-06:00 **19,4-21,0 kts gem., 25,7-26,6 kts gust**.
- Conclusie: het gemiddelde loopt duidelijk **VOOR** op windwaarnemingen's eigen (laagste) voorspelling (+2,5 à +4,5kts), ongeveer **CONFORM** Windfinder en iets **ACHTER** bij Soarcast. De gust loopt juist bij alle drie bronnen **ACHTER**: actueel 19,5-24,6kts tegen 22,2-23,1kts (windwaarnemingen eigen vsp), 29,1-31,1kts (Windfinder) en 25,7-26,6kts (Soarcast) — dezelfde overschatting van de gust die ook gisteren al opviel, vooral bij Windfinder. Richting komt goed overeen met de voorspelling (195-201° gemeten vs 189-195° voorspeld). Rest-van-de-dag inschatting: **bijgesteld** — ga voor het gemiddelde uit van de hogere kant (Windfinder/Soarcast-niveau, 16-20kts) in plaats van windwaarnemingen's eigen lagere lijn, maar reken voor de gust op het lagere/windwaarnemingen-niveau (±20-25kts) in plaats van Windfinder's 29-32kts. De classificatie blijft Optimaal: het gemiddelde zit ruim in de 14-25kts-band, gust speelt in de criteria geen rol.

---

## 📅 Komende 72 uur

### Woensdag — Optimaal
- Windfinder (3-uurlijks, hele dag): wind **13,7-17,8 kts gem.**, gust **25,4-31,3 kts**, richting stabiel **side-shore (198-212°)** tot 19:00, pas om 22:00 een korte zwenking naar 265° bij wegvallende wind (4,3kts). Golf **1,03-1,43m** (boven de 1,1m-grens van 01:00 t/m 16:00), periode **6,3-7,19s** (ruim boven 5s) — dit voldoet letterlijk aan Optimaal voor vrijwel de hele dag.
- Soarcast (Harmonie, IJmond): hoger dan Windfinder — **17,5-22,2 kts gem., gust 16,5-28,0 kts**, richting 190-210° (zelfde side-shore patroon, bevestigt de classificatie met iets meer vermogen); valt pas om 22:00 terug naar 11,1kts.
- windwaarnemingen.nl (eigen Harmonie-vsp, IJmuiden, hele dag): laagste van de drie — **14,2-16,7 kts gem., gust 21,4-24,3 kts**, richting 188-209°; de Realitycheck wijst uit dat de actuals ook dit keer boven deze eigen voorspelling uitkomen.
- Netto — alle drie bronnen en de actuals zijn het eens over richting (stabiel side-shore) en over het feit dat het gemiddelde ruim binnen de Optimaal-band (14-25kts) blijft de hele dag door; de golf (Windfinder) zit tot ±16:00 boven de 1,1m/5s-drempel. Gebruik voor de planning de hogere kant van het gemiddelde (16-20kts, zie Realitycheck) en de lagere/windwaarnemingen-achtige gust (±20-25kts) in plaats van Windfinder's 25-31kts. Netto: **Optimaal, vrijwel de hele dag**.
- 🌊 Piervoorkeur: **Wijk aan Zee rustiger** — de richting (198-212°) classificeert bij Zandvoort/Wijk aan Zee (open strand) als side-shore, maar valt bij IJmuiden's eigen pierzone-hoek (150°/330°) net binnen "licht aanlandig"; bovendien komt de wind/golfslag uit het zuid(west)en (170-250°-band), waarbij de Noordpier bij Wijk aan Zee de golfslag breekt en IJmuiden dus de meer blootgestelde kant is vandaag.
- Getij: laagwater ±06:06 (0,47m), hoogwater ±09:55 (1,68m), laagwater ±17:45 (0,24m), hoogwater ±22:34 (2,02m).
- Beste venster: **±08:00-16:30** — wind 15,7-16,9 kts (Windfinder; Soarcast/actuals hoger, zie Realitycheck), gust naar schatting 20-26kts (zie Realitycheck voor de lagere kant), richting 199-206° (side-shore), golf 1,27-1,33m / periode 6,67-6,82s.
- Bronnen: Windfinder Optimaal · Soarcast Optimaal (hoger) · windwaarnemingen.nl Optimaal (lager) → eens over classificatie en richting, wijkt af in absolute niveaus (zie Realitycheck).

### Donderdag — Matig
- Windfinder (3-uurlijks, hele dag): wind **9,2-13,4 kts gem.**, gust **16,3-22,3 kts**, richting draaiend van **side-shore naar licht aflandig (33-78°)** — 's nachts nog side-shore/NNO (33-50°), overdag steeds meer licht aflandig (65-78°). Golf daalt gestaag van **0,79m naar 0,42m**, periode **5,15-5,52s** (net boven de 5s-grens, golfhoogte ruim onder de 1,1m-Optimaal-grens).
- Soarcast (Harmonie, IJmond): hoger overdag — **9,7-14,4 kts gem., gust 15,7-18,7 kts**, richting 30-107° (zelfde draaiing, bevestigt het beeld).
- windwaarnemingen.nl (eigen Harmonie-vsp, IJmuiden, hele dag): tussenin — **8,2-11,9 kts gem., gust 12,1-18,5 kts**, richting 30-106°; gust duidelijk lager dan Windfinder/Soarcast, consistent met de bekende gust-overschatting die ook vandaag al opviel.
- Netto — een aflandige, geleidelijk verzwakkende bries. Wind blijft de hele dag onder de 14kts-grens (Optimaal/Goed(a) vallen af); golf blijft onder 1,1m (Goed(b) valt af) → **Matig** de hele dag. Geen van de bronnen laat de Slecht-drempel (gust<16 ÉN gem<14) structureel raken, al komt windwaarnemingen er 's avonds dicht bij. Aflandige wind betekent vlak water dicht bij de kust.
- 🌊 Piervoorkeur: niet van toepassing (richting aflandig, niet aanlandig).
- Getij: laagwater ±07:06 (0,43m), hoogwater ±10:59 (1,66m), laagwater ±18:58 (0,22m), hoogwater ±22:00 (1,44m, nog stijgend).
- Beste venster: **±01:00-07:00** — wind 11,6-13,4 kts, gust 19,5-22,3 kts (Windfinder; windwaarnemingen/Soarcast lager, ±15-18kts), richting 33-57° (side-shore/licht aflandig), golf 0,67-0,79m / periode 5,09-5,15s — het sterkste moment voordat de dag verder verzwakt (al valt dit grotendeels vóór zonsopkomst; vanaf ±07:00-10:00 nog 10,8-11,6kts in daglicht).
- Bronnen: Windfinder Matig · Soarcast Matig (hoger) · windwaarnemingen.nl Matig (lager, vooral gust) → eens over classificatie en richting, wijkt af in absolute niveaus.

### Vrijdag — Slecht
- Windfinder (3-uurlijks, hele dag): wind **5,9-8,6 kts gem.**, gust **7,6-13,8 kts**, richting stabiel **pal aflandig (82-110°)**. Golf zwak en afnemend **0,26-0,40m**, periode **5,6-6,33s**.
- windwaarnemingen.nl (eigen vsp, t/m 15:00): nog lager — **4,9-7,2 kts gem., gust 8,6-15,0 kts**, richting 85-118° (zelfde aflandige richting).
- Soarcast (Harmonie, t/m 15:00): vergelijkbaar — **6,6-8,2 kts gem., gust 9,1-13,0 kts**, richting 83-119°.
- Netto — alle drie bronnen zijn het eens: zwakke, aflandige bries die de hele dag de Slecht-drempel (gust<16 ÉN gem<14) raakt. Golf te laag en te kort om dat te compenseren. **Slecht**, de hele dag.
- 🌊 Piervoorkeur: niet van toepassing (richting aflandig, niet aanlandig; golf ook ruim onder 0,8m).
- Getij: laagwater ±08:02 (0,40m), hoogwater ±12:05 (1,70m), laagwater ±20:00 (0,22m).
- Bronnen: Windfinder Slecht · Soarcast Slecht · windwaarnemingen.nl Slecht → eens.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Windfinder (GFS, enige bron zo ver vooruit) voor **zaterdag 5 december t/m donderdag 10 december**.

- **Zaterdag 5 december** (dag 4): **2,1-5,8 kts gem.**, gust **2,1-7,5 kts**, richting ONO/O (72-121°). Golf zwak en dalend **0,15-0,24m**. Vrijwel windstil. **Slecht**.
- **Zondag 6 december** (dag 5): **1,5-10,5 kts gem.**, gust **1,9-19,5 kts**. Overdag windstil, maar 's avonds (±16:00-19:00) korte piek naar **10,0-10,5kts/gust 15,8-19,5kts**, richting 42-52° (licht aflandig). Golf blijft laag (0,34-0,38m). Grotendeels **Slecht**, met een kort **Matig**-moment rond de schemering.
- **Maandag 7 december** (dag 6): **1,0-8,3 kts gem.**, gust **1,3-11,6 kts**, golf oplopend naar **0,42-0,48m**, richting draaiend van licht aflandig naar ZW. Wind blijft te zwak. **Slecht**.
- **Dinsdag 8 december** (dag 7): **1,9-12,5 kts gem.**, gust **2,0-19,1 kts**. Piek vroeg in de nacht (±01:00-04:00: 11,1-12,5kts/gust 16,3-19,1kts, richting 238-247°, licht aanlandig), daarna gestaag afnemend. Golf **0,50-0,69m** (onder de pier-logica-drempel). De sterkste dag van het blok, maar de piek valt vóór zonsopkomst — overdag zakt het terug naar 1,9-9,3kts. **Matig** (nacht) tot **Slecht** (overdag).
- **Woensdag 9 december** (dag 8): **2,3-8,3 kts gem.**, gust **2,3-12,7 kts**, golf oplopend naar **0,72-0,98m**, richting draaiend naar side-shore/NW (148-288°). Wind blijft te zwak om iets uit te maken. **Slecht**.
- **Donderdag 10 december** (dag 9): **2,0-8,6 kts gem.**, gust **3,6-13,8 kts**, golf verder oplopend naar **1,02-1,20m** (nadert/overschrijdt de Optimaal-golfdrempel) en richting draait naar aanlandig NW (208-337°) — golf en richting ogen aardig, maar de wind blijft ruim onder elke bruikbare drempel. **Slecht**.

**Beste dag: dinsdag 8 december** — de hoogste piekwaarden van het blok (11-12,5kts/gust tot 19kts), maar deze valt vóór zonsopkomst en is dus niet praktisch; zondag 6 december biedt een vergelijkbare maar iets zwakkere piek rond de schemering (±16:00-19:00). Geen van beide is een echt bruikbaar daglichtvenster. Kans: **laag**. ⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
