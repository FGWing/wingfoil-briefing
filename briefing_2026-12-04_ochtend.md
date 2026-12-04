# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_04-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** alle drie bronnen rechtstreeks via API/endpoints opgehaald (geen handmatige navigatie/screenshots). Windfinder: dag 1-2 uit de gerenderde pagina (`/forecast/zandvoort_south_beach`, richting via de `alt`-tekst op de wind-/golfpijl-iconen); dag 3 t/m 9 uit de ingebedde `ForecastDataInit`-JSON op diezelfde pagina (GFS, tot 9 dagen vooruit). Soarcast: grafiekdata via `/sc/plotPerLocAndUnitReact.php?json&jsonOnly&unit=m/s|deg&location=133&day=today/tomorrow/dayaftertomorrow&forecastToShow=harm` (Harmonie, IJmond). windwaarnemingen.nl: `database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min actuals + uurlijkse vsp) en `database/vsp_mrg_wstats.php?st=IJmuiden2` (morgen + overmorgen). Getijtijden voor vrijdag/zaterdag zijn afgeleid (±enkele tientallen minuten) door de exacte getijtijden van zondag (wel beschikbaar in de JSON) terug te extrapoleren met het getijde-interval van 24u50m — bij afwijking van de werkelijke getijtafel dus met een kleine marge.

**Netto beeld — nog drie zwakke dagen, dan een duidelijke opleving vanaf donderdag.** Vrijdag (vandaag), zaterdag en zondag blijven alle drie ruim onder de Slecht-drempel: een zwakke oostelijke bries vandaag, een nagenoeg windstille zaterdag, en een zondag die weliswaar 's avonds iets aantrekt maar waarbij de drie bronnen het **niet eens zijn over de windrichting** (zie onder). De Realitycheck laat zien dat het gemiddelde vanochtend vroeg conform verwachting liep, maar de windstoten juist duidelijk kalmer waren dan voorspeld — dit versterkt het Slecht-beeld voor de rest van de dag eerder dan dat het iets verandert. In de outlook (dag 4-9) blijft het beeld tot en met woensdag 9 december zwak, maar **donderdag 10 december** springt er duidelijk uit met de sterkste en meest aanhoudende wind van het blok (10-15kts gem., gust tot 23kts) en golven net onder de Optimaal-drempel — wel een stuk bescheidener dan de vorige modelrun (gisteren nog 12-17kts/tot 28kts gust) liet zien, dus met iets minder marge dan gedacht.

---

## ⚡ Snel overzicht
- **Vrijdag:** **Slecht**
- **Zaterdag:** **Slecht** (nagenoeg windstil)
- **Zondag:** **Slecht** (grensgeval qua gust 's avonds, richting onzeker tussen modellen)
- **Beste dag in de 7 dagen erna:** donderdag 10 december — duidelijk de sterkste en meest aanhoudende wind van het blok (10-15kts gem., gust tot ~23kts), golf net onder de Optimaal-drempel (1,0-1,03m/5,7-6,2s), al is dit een afgezwakte versie van de vorige modelrun.

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (04:00-06:00, windwaarnemingen.nl/IJmuiden, omgerekend m/s→kts): **gem. 8,9kts (04h) → 6,1kts (05h) → 6,5kts (06h)**; gust **11,3 → 7,5 → 7,6kts**; richting stabiel oostelijk (98° → 102° → 92°, OOST/OZO).
- Was voorspeld voor diezelfde uren: windwaarnemingen's eigen vsp zag **7,6-7,8kts gem.** (gust **11,5-12,2kts**), richting 100-103°. Windfinder (GFS) voorspelde voor 01h/04h/07h **5,8-7,8kts gem., 7,8-9,7kts gust**, richting 96-100°. Soarcast (Harmonie) voorspelde voor 04h-06h **8,9-9,3kts gem., 12,1-12,4kts gust**, richting 98-105°.
- Conclusie: het **gemiddelde klopt ongeveer** met alle drie bronnen (binnen normale bandbreedte, net iets lager dan Soarcast/windwaarnemingen maar iets hoger dan Windfinder). De **gust loopt duidelijk ACHTER** op alle drie voorspellingen — vooral om 05h-06h (7,5-7,6kts actueel tegen 12kts+ voorspeld): het is minder vlagerig dan verwacht. Richting komt goed overeen (oostelijk bij alle bronnen). Rest-van-de-dag inschatting: **ongewijzigd** — de dag was en blijft ruim onder de Slecht-drempel; de rustigere gusts dan voorspeld maken het zo mogelijk nog iets kalmer dan gedacht, maar de classificatie (Slecht) verandert niet.

---

## 📅 Komende 72 uur

### Vrijdag — Slecht
- Windfinder (3-uurlijks, hele dag): wind **1,9-7,8 kts gem.**, gust **1,9-9,7 kts**, richting overwegend pal aflandig tot licht aflandig (**59-119°**, OOST/OZO, kort side-shore rond 16h). Golf zwak **0,2-0,4m**, periode **5-6s**.
- Soarcast (Harmonie, IJmond, hele dag): iets hoger — **4,1-9,3 kts gem., gust 6,4-12,4 kts**, richting 77-126° (OZO, bevestigt het aflandige beeld).
- windwaarnemingen.nl (eigen vsp, hele dag): **3,1-7,8 kts gem., gust 5,2-12,2 kts**, richting 75-133°.
- Netto — alle drie bronnen zijn het eens: een zwakke, aflandige oostelijke bries die de hele dag ruim onder de Slecht-drempel (gust<16 ÉN gem<14) blijft, zelfs op het hoogste (Soarcast-)niveau. Geen grensgeval — duidelijk Slecht de hele dag. (De Realitycheck hierboven bevestigt dit en laat zien dat de gust zelfs nog iets lager uitpakt dan alle drie voorspelden.)
- 🌊 Piervoorkeur: niet van toepassing (richting aflandig, golf ruim onder 0,8m).
- Getij (afgeleid, zie technische kanttekening): hoogwater ±00:00 (nacht) en ±12:14 (±1,7m), laagwater ±08:05 (±0,4m) en ±20:25 (±0,2m).
- Bronnen: Windfinder Slecht · Soarcast Slecht (iets hoger) · windwaarnemingen.nl Slecht → eens over classificatie, richting en niveau.

### Zaterdag — Slecht
- Windfinder (3-uurlijks, hele dag): wind **0-5,8 kts gem.**, gust **0-5,8 kts** (rond 16h vrijwel windstil), richting wisselvallig van oostelijk 's nachts naar licht aflandig rond het middaguur (**42-152°**). Golf zeer laag **0,1-0,2m**, periode **6s**.
- Soarcast (Harmonie, IJmond, hele dag): **2,1-7,4 kts gem., gust 4,1-11,1 kts**, richting 27-159° (NNO tot ZZO, brede draai — bevestigt een zwakke, richtingloze dag).
- windwaarnemingen.nl (eigen vsp, hele dag): **1,6-6,4 kts gem., gust 4,1-9,9 kts**, richting 25-158°.
- Netto — alle drie bronnen zijn het eens: de zwakste dag van het blok, nagenoeg windstil, richting te wisselvallig en te zwak om nog iets te betekenen. **Slecht**, duidelijker dan vrijdag.
- 🌊 Piervoorkeur: niet van toepassing (golf ruim onder 0,8m).
- Getij (afgeleid): hoogwater ±00:47 en ±13:04 (±1,8-2,0m), laagwater ±08:55 en ±21:15 (±0,3-0,4m).
- Bronnen: Windfinder Slecht · Soarcast Slecht (iets hoger) · windwaarnemingen.nl Slecht → eens.

### Zondag — Slecht
- Windfinder (GFS, ingebedde data, hele dag): wind **2,5-8,7 kts gem.**, gust **2,6-15,9 kts**, richting vrijwel de hele dag **noordnoordoost tot oost (32-92°)** — pal aflandig tot side-shore t.o.v. Zandvoort, met een duidelijke opbouw richting de avond (19h-22h: 7,9-8,7kts gem./13,8-15,9kts gust). Golf zeer laag **0,09-0,19m**, periode **3,8-5,3s**.
- Soarcast (Harmonie, IJmond, hele dag): **1,2-5,6 kts gem., gust 2,3-8,9 kts**, richting **176-258° (ZZO tot WZW)** — compleet andere richting dan Windfinder.
- windwaarnemingen.nl (eigen vsp, hele dag): **1,0-4,5 kts gem., gust 2,5-9,1 kts**, richting **168-255° (ZZO tot WZW)** — bevestigt Soarcast, niet Windfinder.
- ⚠️ **Grote modeldivergentie in windrichting voor zondag:** Windfinder (GFS) voorspelt noordnoordoost/oost (pal aflandig t.o.v. Zandvoort), maar Soarcast (Harmonie) ÉN windwaarnemingen's eigen KNMI-vsp voorspellen juist zuidzuidoost tot westzuidwest (side-shore tot licht aanlandig) — 2 van de 3 bronnen wijzen op zuid(west), dus dat lijkt waarschijnlijker, maar dit wordt hier expliciet vermeld als onzekerheid in plaats van gemiddeld. De wind is in beide scenario's te zwak om de classificatie te laten kantelen.
- Netto — ondanks de richtingsonzekerheid zijn alle drie bronnen het eens dat het gemiddelde de hele dag ruim onder de 14kts-grens blijft; de gust nadert bij Windfinder 's avonds de 16kts-grens (15,9kts, net erbinnen) maar blijft bij de andere twee bronnen daar ruim onder. **Slecht**, met een licht grensgeval 's avonds (19h-22h) qua gust specifiek bij Windfinder.
- 🌊 Piervoorkeur: niet van toepassing (golf nog ruim onder 0,8m, max 0,19m).
- Getij (exact uit Windfinder-data): hoogwater 01:37 (2,01m) en 13:54 (1,87m), laagwater 09:45 (0,39m) en 22:05 (0,31m).
- Bronnen: Windfinder Slecht · Soarcast Slecht · windwaarnemingen.nl Slecht → eens over classificatie en niveau, wijkt sterk af in richting (zie boven).

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Windfinder (GFS, enige bron zo ver vooruit) voor **maandag 7 december t/m zaterdag 12 december**.

- **Maandag 7 december** (dag 4): **0,5-5,7 kts gem.**, gust **1,3-8,5 kts**, richting zwaait van oost/noordoost 's nachts (±27-57°) langzaam naar noordwest tegen de avond (±301-332°) — dus een geleidelijke draai richting aanlandig, maar de wind blijft de hele dag te zwak om daar iets mee te doen. Golf **0,24-0,34m**. **Slecht**.
- **Dinsdag 8 december** (dag 5): wind bouwt op — **6,4-9,9 kts gem.**, gust **9,1-14,8 kts**, richting vrij stabiel westnoordwest/west (**255-292°**, pal aanlandig t.o.v. Zandvoort). Golf loopt op naar **0,31-0,83m** (tegen de avond net over de pier-logica-drempel van 0,8m). Grensgeval **Slecht/Matig**, iets kansrijker tegen de avond.
- **Woensdag 9 december** (dag 6): **7,7-9,6 kts gem.**, gust **11,0-15,3 kts**, richting stabiel westnoordwest (**258-294°**, pal aanlandig). Golf nu duidelijk boven de pier-drempel: **0,88-1,07m**, periode **5,0-5,9s**. Grensgeval **Slecht/Matig** (gust nadert 16kts maar gemiddelde blijft onder 14kts), golf wordt wel interessant.
- **Donderdag 10 december** (dag 7): duidelijk de sterkste dag van het blok — **10,4-14,9 kts gem.**, gust **17,0-23,0 kts**, richting westzuidwest/zuidwest (**247-306°** — licht tot pal aanlandig t.o.v. Zandvoort). Golf **1,01-1,03m**, periode **5,7-6,2s** — net onder de Optimaal-golfdrempel (1,1m). Rond het middaguur (13h) grensgeval **Matig/Goed(a)** (wind net 14,9kts, licht aanlandig); rond 16h draait de richting naar pal aanlandig. 🌊 Piervoorkeur: overdag (tot ±16h) valt de richting vooral in de **250-280°-neutrale zone** (geen van beide pieren een duidelijk voordeel), maar zwaait 's avonds (19h-22h) door naar 288-306° → dan **IJmuiden** (Zuidpier) favoriet. Beste venster: rond **13:00-16:00**.
- **Vrijdag 11 december** (dag 8): **6,0-10,2 kts gem.**, gust **6,9-17,1 kts**, richting wisselvallig tussen side-shore (211-237°) en pal aanlandig (277-306°). Golf terugvallend naar **0,73-0,98m** (tegen de avond net onder de pier-drempel). Grotendeels **Slecht**, kort **Matig** 's nachts/avonds.
- **Zaterdag 12 december** (dag 9): **6,8-9,7 kts gem.**, gust **8,5-17,1 kts**, richting westnoordwest/noordwest draaiend naar licht aanlandig (**242-315°**). Golf **0,64-0,76m** (onder de pier-drempel). Grotendeels **Slecht** met een paar **Matig**-momenten (16h, 22h).

**Beste dag: donderdag 10 december** — de meest aanhoudende en sterkste wind van het blok, met golven net onder de Optimaal-drempel. Let op: deze modelrun is duidelijk zwakker dan de vorige (gisteren nog 12-17kts gem./tot 28kts gust, nu 10-15kts/tot 23kts) — de dag blijft de sterkste van het blok, maar met minder marge dan eerder gedacht. Kans op een mooie sessie: **gemiddeld** voor donderdag 10 december, **laag** voor de rest van het blok (maandag t/m woensdag en vrijdag/zaterdag). ⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
