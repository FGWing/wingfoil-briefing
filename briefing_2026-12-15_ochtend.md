# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_15-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder rechtstreeks via het ingebedde JSON-datablok op de forecast-pagina gehaald (sectie `fcSectionData`/`fcData` in de HTML) — dit gaf in één keer 3-uurs data incl. golf/getij voor dinsdag 15 t/m woensdag 24 december (10 dagen), dus zowel de 72-uursperiode als de volledige dag 4-9 outlook zonder dat de los draaiende Superforecast-pagina (die clientside JS nodig heeft die hier niet laadt) nodig was. Soarcast: de onderliggende `plotPerLocAndUnitReact.php`-endpoints (wind/gust/richting, alleen daglicht-uren) rechtstreeks opgehaald. windwaarnemingen.nl: de onderliggende `/database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min-actuals t/m 06:10 + eigen uur-vsp voor de rest van de dag) en `/database/vsp_mrg_wstats.php?st=IJmuiden2` (eigen vsp t/m woensdag 17 december 15:00) rechtstreeks opgehaald.

**Inhoudelijk: een sterke dinsdag-woensdag met side-shore zuidwestelijke stroming en goede golf, gevolgd door een zwakke, wisselvallige donderdag door een frontpassage.** Dinsdag (vandaag) en woensdag zijn beide Optimaal, met woensdag nog iets steviger qua wind dan vandaag. Bij deze zuidwestelijke richting is **Wijk aan Zee** op beide dagen de rustigere plek (Noordpier-beschutting), terwijl IJmuiden in de eigen pierzone-hoek grotendeels pal aanlandig staat. Donderdag zakt de wind flink weg en draait de richting sterk rond — een zwakke dag, geen goed venster te verwachten. Verder vooruit is woensdag 23 december de meest kansrijke dag van de outlook: een breed, consistent Optimaal-venster met de minste gust-uitschieters van de kandidaten, en 's avonds zelfs pal aflandig (vlak water).

---

## ⚡ Snel overzicht
- **Dinsdag:** **Optimaal** — **10:00-16:00**
- **Woensdag:** **Optimaal** — **09:00-16:00**
- **Donderdag:** **Matig** (grensgeval met Slecht) — geen goed venster
- **Beste dag in de 7 dagen erna:** woensdag 23 december (breed, consistent Optimaal-venster met de minste gust-pieken van het blok; 's avonds pal aflandig/vlak water)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen, 04:00-06:10): **gemiddeld ~14,1-15,3kts, gust ~15,7-17,2kts**, richting vrij stabiel **ZZW, 208-212°**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's **eigen** vsp zag voor 04:00-06:00 **15,7-17,3kts gem. / 21,2-23,5kts gust** (dir 225-231° ZW). Windfinder (GFS) voorspelde voor het 04h/07h-raster **14,8-15,4kts gem. / 26,4-27,9kts gust** (dir 234,5-235,9° ZW). Soarcast levert pas vanaf 08:00 lokaal data (daglicht-only), dus geen vergelijking mogelijk voor dit vroege venster.
- Conclusie: het gemeten **gemiddelde loopt ongeveer conform tot licht onder alle drie voorspellingen**, maar de gemeten **gust loopt opnieuw duidelijk ACHTER** — ook op windwaarnemingen's eigen (al lagere) gustcijfer, en nog verder achter op Windfinder. De richting is bovendien al **meer naar het zuiden gedraaid (ZZW, 208-212°) dan beide modellen voorspelden (ZW, 225-236°)**. Dit is al de derde ochtend op rij met precies dit patroon (gust achter, richting iets vroeger naar het zuiden). Rest-van-de-dag inschatting: **licht bijgesteld** — het gemiddelde windvenster hieronder blijft ongewijzigd, maar lees de gust-waarden voor de rest van de dag met extra voorzichtigheid naar beneden (waarschijnlijk zelfs onder windwaarnemingen's eigen, al lagere, vsp-cijfers), en houd rekening met een richting die iets zuidelijker/ZZW-achtiger kan uitpakken dan de tabellen hieronder suggereren.

---

## 📅 Komende 72 uur

### Dinsdag — Optimaal
- Wind (Windfinder, GFS): **14,8-17,7kts gem., gust 26,0-28,3kts**, richting **ZW, 214-248°** (vroege ochtend iets westelijker/grensgeval richting licht aanlandig, overdag en avond side-shore).
- Beste venster: **10:00-16:00** — wind 15,3-16,5kts, gust 26,3-26,7kts, richting ~217-228° ZW (side-shore).
- Golven (Windfinder): 1,12-1,24m / 5,6-6,1s — ruim boven de Optimaal-drempel de hele dag.
- 🌊 Piervoorkeur: **Wijk aan Zee** rustiger — deze ZW-richting (214-248°) valt bij **IJmuiden** in de eigen pierzone-hoek (pal aanlandig ≈240°) vrijwel de hele dag binnen pal-tot-licht aanlandig → daar meer branding; bij **Wijk aan Zee** blijft dezelfde richting side-shore, en deze ZW-richting valt in de 170-250°-zone waar de **Noordpier** de golfslag breekt.
- Getij (Windfinder): laagwater 02:57 (0,46m) en 15:15 (0,18m), hoogwater 07:16 (1,76m) en 19:30 (1,97m) — bij vloed is de shorebreak ook aan de beschutte kant zwaarder.
- Bronnen: Windfinder laagst op wind (14,8-17,7kts), windwaarnemingen (eigen vsp) en Soarcast beide hoger — windwaarnemingen 17,3-19,6kts/24,3-28,4kts gust, Soarcast 19,3-21,9kts/23,6-28,6kts gust (alleen daglicht 08:00-17:00) → 2 van de 3 bronnen wijzen op een iets stevigere dag dan Windfinder alleen. Richting komt bij alle drie overeen (ZW, 214-230°).

### Woensdag — Optimaal
- Wind (Windfinder, GFS): **15,3-18,4kts gem., gust 26,1-33,8kts**, richting **ZZW/ZW, 196-214°** — side-shore de hele dag.
- Beste venster: **09:00-16:00** — Windfinder 15,3-17,8kts/26,1-29,6kts gust; windwaarnemingen (eigen vsp) en Soarcast beide duidelijk hoger, **17,7-21,6kts gem. / 26,4-30,5kts gust** resp. **15,6-23,1kts gem. / 24,1-28,9kts gust** (Soarcast alleen daglicht) — 2 van de 3 bronnen zien dus een stevigere dag.
- Golven (Windfinder): 1,22-1,30m / 6,2-6,8s — de beste golfcombinatie van de 72-uursperiode.
- 🌊 Piervoorkeur: **Wijk aan Zee** rustiger — tweede dag op rij in de ZW/ZZW-hoek; bij **IJmuiden** valt deze richting (196-214°) in de eigen pierzone-hoek grotendeels binnen licht-tot-pal aanlandig (240° pal aanlandig, verschil 26-44°) → meer blootgesteld; bij **Wijk aan Zee** blijft het side-shore en valt de richting in de 170-250°-zone waar de **Noordpier** beschermt.
- Getij (Windfinder): laagwater 03:40 (0,48m) en 16:00 (0,22m), hoogwater 07:58 (1,72m) en 20:17 (1,94m).
- Bronnen: Windfinder lager dan windwaarnemingen+Soarcast (die onderling goed overeenkomen) → gedeeltelijke afwijking, 2-tegen-1, net als dinsdag.

### Donderdag — Matig (grensgeval met Slecht)
- Wind: alle drie bronnen zien een duidelijke terugval t.o.v. dinsdag/woensdag. Windfinder (GFS): **6,1-15,7kts gem., gust 9,1-26,9kts**, richting **zeer wisselend** (207° ZW 's nachts → kort 324° WNW rond 07:00 → 232° ZW → geleidelijk zuidelijker tot 160° ZZO 's avonds) — wijst op een frontpassage. windwaarnemingen (eigen vsp) ziet het nog zwakker: **4,1-8,2kts gem. / 6,0-14,8kts gust** overdag, richting draaiend van WNW (295-300°) 's nachts naar ZZW/ZZO (165-211°) overdag. Soarcast (alleen daglicht 08:00-14:00) bevestigt de zwakte: **7,5-9,6kts gem. / 9,9-12,3kts gust**, richting 165-219°. Alle drie wijzen dus op een zwakke, onrustige dag — geen grote divergentie, wel grote onzekerheid door de richtingsdraai.
- Beste (marginale) venster: **13:00-16:00** — wind 10,1-10,6kts, gust 16,5-17,9kts, richting 174-204° (side-shore), golf 0,93-0,97m/5,5-5,6s — net niet genoeg voor meer dan Matig. Vroeg in de ochtend (rond 01:00, nog nacht) zou volgens Windfinder kortstondig Optimaal zijn (15,7kts/1,27m/6,7s) maar dat valt buiten bruikbare uren.
- 🌊 Piervoorkeur: niet duidelijk genoeg van toepassing vandaag — de richting is te wisselend en staat bij IJmuiden grotendeels niet overtuigend aanlandig; geen piervoorkeur vermeld.
- Getij (Windfinder): laagwater 04:28 (0,50m) en 16:52 (0,26m), hoogwater 08:52 (1,68m) en 21:24 (1,92m).

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit. Let op: t.o.v. de briefing van gisteren zijn vrijdag en zaterdag allebei fors naar beneden bijgesteld (minder extreem dan gisteren voorspeld).

- **Vrijdag 18 december:** wind **11,5-15,0kts gem., gust 20,7-25,7kts**, richting side-shore ZZW/ZZO (163-185°), golf 0,89-1,18m/5,9-7,0s (grensgeval rond de Optimaal-drempel). Duidelijk zwakker dan in de briefing van gisteren (toen nog 16-22kts/tot 36kts gust). **Kans: gemiddeld** — Goed, grensgeval met Optimaal.
- **Zaterdag 19 december:** wind **12,8-20,3kts gem., gust 21,6-31,3kts**, richting side-shore ZZO/ZZW (153-192°), golf 1,07-1,27m/6,1-7,5s (boven de drempel). Ook hier fors kalmer dan gisteren voorspeld (toen tot 25,2kts gem./43,3kts gust). **Kans: gemiddeld-tot-hoog** — Optimaal-grensgeval, goede richting en golf.
- **Zondag 20 december:** wind zwak en wisselvallig, **4,2-12,7kts gem., gust 4,7-23,9kts**, richting springt flink rond (154-243°). Golf net onder de drempel (0,83-1,09m). **Kans: laag** — te zwak en te onzeker.
- **Maandag 21 december:** wind **5,9-17,1kts gem., gust 6,8-26,8kts**, richting variabel (198-298°) met rond het late ochtend-venster kort een WNW-uitschieter (pal aanlandig bij Zandvoort) bij golf net onder 1m. **Kans: laag-tot-gemiddeld**, afhankelijk van hoe de richting precies uitpakt.
- **Dinsdag 22 december:** wind stevig, **16,3-25,3kts gem., gust 24,3-45,0kts(!)**, richting side-shore zuid/ZZW (160-202°), golf 1,02-1,19m/6,3-6,6s. Qua wind/golf/richting Optimaal, maar de gust-piek (45kts, windkracht 9) maakt dit een stormachtige dag die met grote voorzichtigheid gelezen moet worden. **Kans: gemiddeld** — alleen voor zeer ervaren foilers met ruime marge.
- **Woensdag 23 december — meest kansrijke dag van het blok:** wind **13,6-17,0kts gem., gust 19,3-25,1kts** — de minst extreme gust van de drie Optimaal-kandidaten deze week. Golf 1,18-1,33m/6,4-7,1s, de hoogste golf van de hele outlook. Richting draait overdag van zuid/ZZO (145-191°, side-shore) naar 's avonds ESE (107-120°) — bij Zandvoort vrijwel **pal aflandig**, dus vlak water bij nog altijd bruikbare wind. **Kans: hoog** — breed en consistent venster, zonder de gust-uitschieters van dinsdag 22 of zaterdag 19.

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, met name de gust-niveaus op dinsdag 22 december en de richtingsdraai rond maandag 21 december.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
