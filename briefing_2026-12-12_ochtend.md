# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_12-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder's hoofdpagina bevat opnieuw de volledige ingebedde GFS-data (via de `ForecastDataInit`-component) t/m 21 december, plus een los `fcData`-blok met de eerste 2 dagen op 3-uurs resolutie — geen aparte Superforecast-fetch nodig. Soarcast is opgehaald via `/sc/plotPerLocAndUnitReact.php?json&jsonOnly&unit=m/s` (snelheid+vlaag) en `unit=deg` (richting), per dag-tab. windwaarnemingen.nl via `database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag + 10-min-actuals) en `database/vsp_mrg_wstats.php?st=IJmuiden2` (meerdaagse eigen voorspelling, loopt t/m maandag 15:00) — let op: het pad is `/database/...`, niet de root.

**Inhoudelijk: voor opnieuw een ochtend op rij een forse modeldivergentie, en de actuals van vanochtend bevestigen wederom de lagere kant.** Windfinder (GFS) en Soarcast (Harmonie) zien voor zondagnacht/zondag en voor maandagochtend een fikse storm (tot 28kts gem./36kts gust), maar windwaarnemingen.nl's **eigen** vsp-model houdt het voor dezelfde uren bij nog geen 14kts gem./19kts gust — en de actuals van vanochtend (04:00-06:10) liggen duidelijk bij die lagere kant, met de gust zelfs nog iets onder windwaarnemingen's eigen voorspelling. Deze briefing classificeert daarom opnieuw primair op de lagere, bevestigde cijfers. **Netto beeld: een zwakke zaterdag (vandaag) zonder bruikbaar venster, een wisselvallige zondag met alleen een nachtelijk/ochtend-randvenster (praktisch nauwelijks bruikbaar), een zwakke maandag met een fors afwijkend sterker scenario bij Windfinder/Soarcast, en zondag 20 december als duidelijk sterkste dag van de outlook (dag 4-9).**

---

## ⚡ Snel overzicht
- **Zaterdag:** **Slecht** (zwak de hele dag, windwaarnemingen 3,8-11,6kts/gust 6,1-16,2kts — geen bruikbaar venster)
- **Zondag:** **Wisselvallig, overwegend Slecht** — enige (Goed(b)) vensters **00:00-03:00 bij Zandvoort/Wijk aan Zee** en **08:00 bij IJmuiden**, beide praktisch nauwelijks bruikbaar (nacht resp. net voor zonsopkomst)
- **Maandag:** **Slecht** (windwaarnemingen eigen vsp zwak, 6,2-8,9kts/gust 8,9-12,2kts) — ⚠️ Windfinder/Soarcast zien juist een veel sterkere ochtend (tot 19kts/24kts gust), zie voorbehoud onder "Maandag"
- **Beste dag in de 7 dagen erna:** zondag 20 december (vrijwel de hele dag **Optimaal**, al is de gust aan de extreme kant)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen, 04:00-06:10): **gemiddeld ~5,4kts (4,1-7,1kts), gust gemiddeld ~6,7kts (piek 8,9kts)**, richting draaiend WNW/WEST/NW (264-312°).
- Was voorspeld voor diezelfde uren: windwaarnemingen's **eigen** vsp zag voor 04:00-06:00 **4,1-5,6kts gem. / 8,2-10,2kts gust** (dir 297-323° WNW/NW). Windfinder (GFS) voorspelde voor het 04:00- en 07:00-raster **7,1kts/9,7kts gust** resp. **12,4kts/17,5kts gust** (dir 304-307° NW). Soarcast (Harmonie) voorspelde voor 04:00-06:00 gemiddeld **~11,4kts gem. / ~17,9kts gust** (dir 297-321°).
- Conclusie: gemeten **gemiddelde loopt ongeveer conform (zelfs licht boven) windwaarnemingen's eigen voorspelling**, maar de gemeten **gust loopt duidelijk ACHTER** — zelfs op windwaarnemingen's eigen (lagere) gust-voorspelling, en nog veel verder achter op Windfinder en vooral Soarcast (die zowat het dubbele tot drievoudige voorspelden). Richting klopt bij alle drie goed. Dit is al meerdere ochtenden op rij dat Windfinder/Soarcast te hoog uitvallen t.o.v. de werkelijkheid — rest-van-de-dag inschatting blijft daarom gebaseerd op windwaarnemingen's eigen (lagere) cijfers, met het extra voorbehoud dat zelfs die gust vanochtend nog iets te hoog bleek. Golfdata (alleen van Windfinder beschikbaar) wordt ongewijzigd gebruikt, met hetzelfde voorbehoud dat de onderliggende windaanname daar ook te hoog kan zijn.

---

## 📅 Komende 72 uur

### Zaterdag — Slecht (zwak, geen bruikbaar venster)
- Wind (windwaarnemingen eigen vsp, leidend, bevestigd door de actuals): **3,8-11,6kts gem., gust 6,1-16,2kts**, richting draait van NW/WNW ('s nachts/ochtend, 297-334°) via WEST/WZW (middag, 234-276°) naar ZW/ZZW (avond, 184-212°) — de eerste aanzet van de storm die zondagnacht verwacht wordt.
- Hele dag voldoet aan de Slecht-voorwaarde (gust<16kts ÉN gem<14kts) → **Slecht, hele dag**. Pas rond middernacht (overgang naar zondag) wordt de grens net aangetikt (11,6kts/16,2kts).
- Windfinder en Soarcast zien 's avonds beduidend meer opbouw (Soarcast 22:00 **20,2kts/25,5kts gust**, 23:00 **23,9kts/30,1kts gust**, richting ZZW/Z) — zelfde overschattingspatroon als de voorgaande dagen; op de leidende (lagere) cijfers blijft er geen bruikbaar venster over.
- Golven (Windfinder, zelfde voorbehoud): 1,00-1,42m / 4,37-7,94s — bij deze zwakke wind niet het beperkende criterium.
- Getij (Windfinder): laagwater 01:14 (0,47m) en 13:22 (0,21m), hoogwater 05:37 (1,89m) en 17:45 (2,07m).
- Geen pier-logica van toepassing (wind de hele dag te zwak om het verschil te laten uitmaken).
- Bronnen: windwaarnemingen (eigen vsp, bevestigd) duidelijk lager dan Windfinder/Soarcast, vooral 's avonds → wijkt af.

### Zondag — Wisselvallig, overwegend Slecht (nacht/ochtend-randvensters, praktisch nauwelijks bruikbaar)
- Wind (windwaarnemingen eigen vsp, leidend): **4,7-13,4kts gem., gust 6,5-18,6kts**. Richting begint ZZW/ZW ('s nachts, 212-230°, uitlopend restant van zaterdagavond), draait vanaf ~04:00 naar WEST/WNW (269-298°) en blijft dat de rest van de dag, geleidelijk afnemend naar de avond.
- **00:00-03:00**: wind **11,6-13,4kts / gust 16,2-18,6kts**, richting 212-230° (ZZW/ZW) = **side-shore** bij Zandvoort/Wijk aan Zee, met golf (Windfinder) 1,33-1,49m/5,6-6,1s (boven de Optimaal-drempel) → **Goed(b) bij Zandvoort/Wijk aan Zee**. 🌊 Piervoorkeur: bij IJmuiden is deze richting wél **pal aanlandig** in de eigen pierzone-hoek (210-270°), en valt bovendien in de neutrale zone tussen de twee pierassen (250-280° is de kern van die zone, maar ook net erbuiten biedt geen van beide pieren hier volledig voordeel) → **Slecht bij IJmuiden**. ⚠️ Dit venster valt midden in de nacht, buiten praktisch daglicht.
- **04:00**: richting draait naar 269° — nu **pal aanlandig** voor zowel Zandvoort als IJmuiden (binnen de neutrale pierzone, geen beschutting) → **Slecht overal** (branding).
- **05:00-07:00**: wind zakt net onder de Slecht-drempel (gust<16kts én gem<14kts) → **Slecht**.
- **08:00**: wind 11,6kts/gust 16,4kts, richting 289° (WNW) — bij IJmuiden's eigen pierzone-hoek is dit al **side-shore** (>45° van pal aanlandig) mét Zuidpier-beschutting → **Goed(b) bij IJmuiden**; bij Zandvoort/Wijk aan Zee pal aanlandig + golf 1,59m → **Slecht** door branding. ⚠️ Dit eenuursvenster valt rond zonsopkomst (±08:40 half december) — nauwelijks praktisch bruikbaar.
- **09:00-24:00**: wind blijft onder de Slecht-drempel (afnemend van 10,3 naar 4,7kts gem., gust 8,2-15,8kts) → **Slecht** de rest van de dag.
- Beste venster: strikt genomen **00:00-03:00 bij Zandvoort/Wijk aan Zee** (Goed(b), side-shore, golf 1,33-1,49m/5,6-6,1s) — maar praktisch onbruikbaar door het nachtelijke tijdstip. In de praktijk dus een Slecht-dag.
- ⚠️ Windfinder en Soarcast zien voor deze nacht/ochtend een veel forsere storm (Windfinder 17,2-21,7kts gem./gust tot 34,1kts; Soarcast tot 28,4kts gem./36,3kts gust, zelfde ZW→WNW-richtingsdraai) — gezien de vandaag opnieuw bevestigde overschatting door beide bronnen wordt dit scenario hier niet als leidend gebruikt, maar als het toch uitkomt zou dit richting de voormiddag een duidelijk Optimaal-venster opleveren (wind in de 14-25kts-band, golf ruim boven 1,1m/5s, side-shore/licht aanlandig).
- Golven (Windfinder, zelfde voorbehoud): 1,33-1,72m / 5,60-7,19s, richting 248-320° (ZW→WNW) — ruim boven de 1,1m/5s-drempel de hele dag.
- Getij (Windfinder): laagwater 01:43 (0,46m) en 13:55 (0,18m), hoogwater 06:09 (1,85m) en 18:20 (2,04m).
- Bronnen: windwaarnemingen (eigen vsp) duidelijk lager dan Windfinder/Soarcast — fors afwijkend, net als zaterdag.

### Maandag — Slecht (op de leidende cijfers; let op afwijkend sterker scenario)
- Wind (windwaarnemingen eigen vsp, t/m 15:00 — hun multidaags endpoint stopt daar; leidend): **6,2-8,9kts gem., gust 8,9-12,2kts**, richting WEST/WZW/ZW (233-264°) — ruim onder elke bruikbare drempel, geen venster.
- ⚠️ **Windfinder en Soarcast zien voor de ochtend/vroege middag een veel sterkere dag**: Windfinder **10,7-15,6kts gem./gust 17,2-22,3kts**, Soarcast **13,8-19,2kts/gust 17,7-23,9kts**, richting WSW/W (233-274°) — bij IJmuiden's eigen pierzone-hoek grotendeels licht aanlandig tot side-shore, wat bij dit hogere windscenario een kansrijke grensgeval-Optimaal-sessie zou geven. Gezien de vandaag (en de voorgaande dagen) bevestigde overschatting door beide bronnen wordt dit **niet als leidend scenario** gebruikt, maar is het de moeite van het herchecken waard dichter bij de tijd.
- **16:00-24:00**: alleen Windfinder beschikbaar (windwaarnemingen stopt om 15:00) — **8,0-9,4kts gem./12,7-16,6kts gust**, richting 234-260° (WZW/ZW) — ook hier onder de bruikbare drempel.
- Beste venster: geen — hele dag **Slecht** op de leidende (lagere) cijfers.
- Golven (Windfinder, zelfde voorbehoud): 1,14-1,64m / 5,85-7,09s — ruim voldoende mocht de wind toch aantrekken.
- Getij (Windfinder): laagwater 02:18 (0,46m) en 14:33 (0,17m), hoogwater 06:41 (1,80m) en 18:53 (2,00m).
- Geen pier-logica van toepassing op de leidende (zwakke) cijfers.
- Bronnen: windwaarnemingen (eigen vsp) duidelijk lager dan Windfinder/Soarcast — opnieuw fors afwijkend, nu ook voor maandagochtend.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — en gezien de deze week herhaaldelijk aangetoonde overschatting van Windfinder (en Soarcast) t.o.v. de werkelijkheid, moeten onderstaande cijfers met enige scepsis gelezen worden, al is dat voorbehoud op 4+ dagen vooruit sowieso al aan de orde.

- **Dinsdag 15 t/m vrijdag 18 december:** overwegend zwak-tot-matig (7,2-13,1kts gem., gust 9,7-23,6kts), richting draait van WSW/SW naar S/SSE en weer terug naar WSW/SW — een paar grensgevallen (bv. donderdag 17 december avond, ~13kts gem./24kts gust) maar nooit overtuigend boven de Matig-grens. **Kans: laag**.
- **Zaterdag 19 december:** wind trekt gedurende de dag sterk aan (12,6 → 23,9kts gem., gust tot 37,3kts) uit het zuiden (side-shore voor Zandvoort/Wijk aan Zee), met een kort **Optimaal**-venster rond 16:00 (golf net over de 1,1m/6s-drempel). 's Avonds draait de richting naar W/WSW (pal aanlandig, neutrale pierzone) → Slecht. **Kans: gemiddeld** — kort en pittig venster, gust aan de extreme kant.
- **Zondag 20 december — beste dag van het blok:** nagenoeg de **hele dag Optimaal** — **14,2-22,1kts gem., gust 21,7-33,4kts**, golf **1,18-1,31m / 6,1-7,0s**, richting SSW/S (194-234°) = side-shore voor Zandvoort/Wijk aan Zee. **Kans: gemiddeld-tot-hoog** voor wind/golf/richting, maar de gust (tot 33kts, windkracht 7) is aan de extreme kant — dit kan nog zakken richting de uitvoeringsdatum, dus dichter bij de tijd opnieuw checken.

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, en let specifiek op of de forse modeldivergentie van deze week (Windfinder/Soarcast vs. windwaarnemingen, vandaag opnieuw bevestigd door de actuals) tegen die tijd nog aanhoudt.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
