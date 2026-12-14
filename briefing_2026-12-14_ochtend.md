# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_14-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** alle drie bronnen rechtstreeks via endpoints opgehaald. Windfinder: zichtbare forecast-tabel (dag 1-2, 3-uurs) via get_page_text, plus het ingebedde `fcSectionData`-blok (JSON) voor zondag 16 t/m woensdag 23 december op 3-uurs resolutie incl. golf/getij. Soarcast: de `jsonOnly`-endpoint met alleen `unit=kts|deg` gaf steeds "No data available" (uitgeprobeerd met en zonder encoding, met cookies, met vertraging) — via een korte Playwright-sessie op de echte pagina bleek de site intern andere parameters te gebruiken (`forecastToShow=harm&duringDayOnly=true&runsToShow=lastOnly`); daarmee wél bruikbare data verkregen, maar alleen voor de daglicht-uren (±08:00-17:00 lokaal). windwaarnemingen.nl: `vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min-actuals t/m 06:10 + eigen uur-vsp voor de rest van de dag) en `vsp_mrg_wstats.php?st=IJmuiden2` (eigen meerdaagse vsp, dekt dinsdag 00:00 t/m woensdag 15:00).

**Inhoudelijk: een rustiger ochtend dan de voorgaande dagen — de drie bronnen liggen dit keer dicht bij elkaar, en de actuals van vanochtend bevestigen het gemiddelde redelijk, al blijft de gust opnieuw iets achter op alle voorspellingen.** Maandag (vandaag) en dinsdag leveren een side-shore zuidwestelijke stroming op met oplopend bruikbaar venster vanaf midden ochtend (Optimaal-grensgeval), woensdag zet door met vergelijkbare richting en iets sterkere wind volgens 2 van de 3 bronnen. Bij deze zuid(west)-richting is op alle drie de dagen **Wijk aan Zee** de rustigere plek (Noordpier-beschutting), terwijl IJmuiden in de eigen pierzone-hoek juist pal aanlandig staat. Vrijdag 18 december blijft, net als in de vorige briefing, de meest kansrijke dag van de outlook (dag 4-9) — wederom met stevige gust die om voorzichtigheid vraagt.

---

## ⚡ Snel overzicht
- **Maandag:** **Optimaal** (grensgeval met Goed(a)) — **10:00-16:00**
- **Dinsdag:** **Optimaal** (grensgeval, golf nét op de drempel) — **08:00-13:00**
- **Woensdag:** **Optimaal** — **09:00-13:00**
- **Beste dag in de 7 dagen erna:** vrijdag 18 december (stevige, side-shore zuidelijke wind — maar met gust tot ruim 36kts een stuk voorzichtiger lezen)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen, 04:40-06:10): **gemiddeld ~10,7-12,6kts, gust ~11,7-14,0kts**, richting draaiend van WZW (250°) naar ZW (230°).
- Was voorspeld voor diezelfde uren: windwaarnemingen's **eigen** vsp zag voor 04:00-06:00 **9,3-10,5kts gem. / 14,4-15,2kts gust** (dir 241-250° WZW). Windfinder (GFS) voorspelde voor het 04h/07h-raster **~11-12kts gem. / ~19-20kts gust** (dir 241-264° WZW). Soarcast levert pas vanaf 08:00 lokaal data (daglicht-only), dus geen vergelijking mogelijk voor dit vroege venster.
- Conclusie: het gemeten **gemiddelde loopt ongeveer conform tot licht boven windwaarnemingen's eigen voorspelling**, maar de gemeten **gust loopt opnieuw duidelijk ACHTER** op alle drie de voorspellingen — ook op windwaarnemingen's eigen (al lagere) gustcijfer, en nog verder achter op Windfinder. De richting draait ook iets sneller door naar het zuiden (ZW) dan voorspeld (WZW). Dit is dezelfde terugkerende afwijking als de voorgaande ochtenden deze week. Rest-van-de-dag inschatting: **licht bijgesteld** — het gemiddelde wind-venster hieronder blijft ongewijzigd (gebaseerd op windwaarnemingen's eigen cijfers), maar de gust-waarden voor de rest van de dag worden met extra voorzichtigheid gelezen (waarschijnlijk zelfs onder de al lagere windwaarnemingen-vsp-cijfers), en houd rekening met een iets rapper doordraaien richting zuid dan de tabellen suggereren.

---

## 📅 Komende 72 uur

### Maandag — Optimaal (grensgeval met Goed(a), vanaf ±10:00; vroege ochtend Goed(b))
- Wind (windwaarnemingen eigen vsp, leidend voor de rest van de dag): **11,1-18,5kts gem., gust 15,0-24,7kts** (oplopend gedurende de dag), richting **ZW/WZW, 216-240°**.
- Beste venster: **10:00-16:00** (daglicht) — wind 14,0-15,9kts, gust ~19-22kts, richting ~220-240° ZW.
- Golven (Windfinder): ~1,1m / 5-7s — grensgeval op de Optimaal-golfdrempel.
- 🌊 Piervoorkeur: **Wijk aan Zee** rustiger — deze ZW-richting (216-240°) valt in de 170-250°-zone waar de **Noordpier** de golfslag breekt; bij **IJmuiden** is dezelfde richting in de eigen pierzone-hoek (pal aanlandig ≈240°) juist pal-tot-licht aanlandig → daar meer branding en geen Zuidpier-voordeel bij deze hoek.
- Bronnen: windwaarnemingen (eigen vsp, leidend + bevestigd door actuals qua gemiddelde) lager op gust dan Windfinder (gust 19-29kts) en Soarcast (gust 15-22kts, alleen daglicht); richting komt bij alle drie overeen.

### Dinsdag — Optimaal (grensgeval, golf nét op de drempel)
- Wind (windwaarnemingen eigen vsp, leidend): **15,3-20,0kts gem., gust 21,8-27,8kts**, richting **ZW/ZZW, 198-241°** (vroege ochtend iets westelijker/grensgeval richting licht aanlandig, overdag en avond zuidelijker).
- Beste venster: **08:00-13:00** — wind 18,8-20,0kts, gust 26,2-27,8kts, richting ~220-227° ZW.
- Golven (Windfinder): 1,1m / 6s — grensgeval, vlak op de Optimaal-drempel de hele dag.
- 🌊 Piervoorkeur: **Wijk aan Zee** rustiger — zelfde ZW/ZZW-logica als maandag (Noordpier-bescherming); bij **IJmuiden** is de vroege-ochtendrichting (237-241°) pal aanlandig in de eigen pierzone-hoek → meer branding daar.
- Bronnen: alle drie goed uitlijnend vandaag — windwaarnemingen 15,3-20,0kts/21,8-27,8kts gust, Windfinder 11-19kts/24-28kts gust, Soarcast 18,4-22,6kts/23,9-29kts gust (alleen daglicht). Geen grote divergentie.

### Woensdag — Optimaal
- Wind: Windfinder (GFS) ziet **16,5-17,8kts gem. / 26,3-31,5kts gust**; windwaarnemingen (eigen vsp) en Soarcast zien allebei hoger — **17,4-21,8kts gem. / 23,3-30,7kts gust** resp. **17,4-22,0kts gem. / 22,2-27,6kts gust** — 2 van de 3 bronnen wijzen dus op een iets stevigere dag dan Windfinder alleen suggereert. Richting bij alle drie **ZZW/SSW, 190-215°**.
- Beste venster: **09:00-13:00** — wind 17,5-21,8kts (windwaarnemingen/Soarcast), gust 25,8-29,5kts, richting ~197-209° ZZW.
- Golven (Windfinder): 0,94-1,31m / 6,0-6,7s — rond het middaguur boven de 1,1m-drempel (Optimaal), 's ochtends vroeg en 's avonds net eronder.
- 🌊 Piervoorkeur: **Wijk aan Zee** rustiger — derde dag op rij in de 170-250°-zone (Noordpier-bescherming); **IJmuiden** zit met deze richting op de grens pal/licht aanlandig in de eigen pierzone-hoek → meer blootgesteld.
- Getij (Windfinder): laagwater 03:40 (0,48m) en ~16:00 (0,22m), hoogwater 07:58 (1,72m) en 20:17 (1,94m).
- Bronnen: Windfinder lager dan windwaarnemingen+Soarcast (die onderling wel goed overeenkomen) → gedeeltelijke afwijking, 2-tegen-1.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit.

- **Donderdag 17 december:** wisselvallig — wind 9,0-18,3kts, gust 14,8-28,6kts, richting springt flink rond (177-294°, van zuid naar WNW en weer terug) wat op een frontpassage wijst. Golf net onder de Optimaal-drempel (0,92-1,0m/5,6-6,0s). **Kans: laag**, te onzeker qua richting.
- **Vrijdag 18 december — meest kansrijke dag van het blok:** wind stevig en consistent, **16,1-22,2kts gem., gust 24,9-36,2kts**, richting blijft de hele dag side-shore zuid/ZZW (172-215°) bij Zandvoort, golf 0,94-1,13m/6,1-6,8s (rond het middaguur over de Optimaal-drempel). Zelfde dag die ook gisteren al als kansrijkst naar voren kwam, nu met iets lagere maar nog altijd stevige gust-waarden. **Kans: gemiddeld-tot-hoog** — goede richting en consistente wind, met een duidelijke veiligheidskanttekening bij de gust (windkracht 7-8).
- **Zaterdag 19 december:** zeer sterk maar extreem — **16,0-25,2kts gem., gust tot 43,3kts(!)**, richting zuid/ZZO (154-200°) nog redelijk side-shore-achtig bij Zandvoort. Golf 1,08-1,33m/6,4-7,2s (ruim boven de drempel). Qua richting en golf in theorie Optimaal, maar de gust-waarden zijn zo extreem dat dit eerder als een stormdag dan een normale sessiedag gelezen moet worden. **Kans: laag-tot-gemiddeld**, alleen voor zeer ervaren foilers en met extra marge.
- **Zondag 20 december:** zeer wisselvallig — wind 8,1-26,1kts met een forse richtingsdraai gedurende de dag (van zuid 165° 's ochtends naar WNW 328° 's avonds), wat op dezelfde frontpassage als vorige briefing wijst maar dan een dag later. Avonduren (WNW) zouden pal aanlandig zijn bij Zandvoort/Wijk aan Zee. **Kans: laag**, te onzeker.
- **Maandag 21 december:** wind 11,1-21,9kts, gust 15,3-27,6kts, richting WNW-achtig en backend (225-303°) — voor een deel van de dag (273-303°) pal aanlandig bij Zandvoort door golfslag (0,92-1,24m). **Kans: laag-tot-gemiddeld**, afhankelijk van hoe de richting precies uitpakt.
- **Dinsdag 22 december:** overwegend zwak (3,2-11,7kts) met een zeer wisselende richting — geen bruikbaar venster te verwachten. **Kans: laag**.

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, met name vrijdag 18 december (opnieuw de kansrijkste dag, net als gisteren, nu met iets gematigdere maar nog steeds stevige gust) en de forse richtingsdraai rond zondag/maandag 20-21 december.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
