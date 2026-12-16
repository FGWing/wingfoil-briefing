# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_16-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder rechtstreeks via het ingebedde JSON-datablok op de forecast-pagina gehaald (`fcSectionData`/`fcData`/`ForecastSection`-props in de HTML) — dit gaf in één keer 3-uurs data incl. golf/getij voor woensdag 16 t/m vrijdag 25 december (10 dagen), dus zowel de 72-uursperiode als de volledige dag 4-9 outlook. Soarcast: de onderliggende `/sc/plotPerLocAndUnitReact.php`-endpoints (wind+gust als `unit=m/s`, richting apart als `unit=deg`) rechtstreeks opgehaald; de live-waarnemingen ("Windsnelheid"/"Windvlaag") van dit station kwamen vanochtend als 0 terug (vermoedelijk een stationsstoring of vertraagde doorgifte) — alleen Soarcast's eigen modelvoorspelling kon daarom als kruisvalidatie gebruikt worden. windwaarnemingen.nl: `/database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min-actuals t/m 06:10 + eigen uur-vsp voor de rest van de dag) en `/database/vsp_mrg_wstats.php?st=IJmuiden2` (eigen vsp t/m vrijdag 18 december 15:00) rechtstreeks opgehaald.

**Inhoudelijk: een zwakke, onzekere woensdag met een opvallend grote modeldivergentie, gevolgd door een duidelijk slechte donderdag (frontpassage) en een beter wordende vrijdag.** Voor vandaag (woensdag) ziet windwaarnemingen.nl's eigen voorspelling — die door de actuals van vanochtend vroeg bevestigd wordt — een zwakke dag (7-12kts, gust tot ~16kts), terwijl Windfinder en Soarcast een veel steviger, bijna Optimaal scenario voorspellen (15-25kts). Omdat de metingen tot nu toe duidelijk de lagere kant bevestigen, is de classificatie hieronder daarop gebaseerd: Slecht, met een kort grensgeval-venster rond het middaguur. Donderdag is voor alle drie bronnen eensluidend zwak en sterk draaiend — geen venster. Vrijdag trekt de wind weer aan (Windfinder/Soarcast stevig, windwaarnemingen juist weer veel lager) tot een grensgeval Goed/Optimaal. Verder vooruit springt **dinsdag 22 december** eruit als het breedste Optimaal-venster van het blok, en is **woensdag 23 december** een bijzondere dag waarbij het open strand waarschijnlijk Slecht is door pal aanlandige NW-golfslag, maar IJmuiden dankzij het dubbele pierzone-/Zuidpier-voordeel juist Optimaal zou kunnen zijn.

---

## ⚡ Snel overzicht
- **Woensdag:** **Slecht** (grensgeval Goed(b)) — **10:00-13:00**
- **Donderdag:** **Slecht** — geen venster
- **Vrijdag:** **Goed** (grensgeval met Optimaal) — **13:00-19:00**
- **Beste dag in de 7 dagen erna:** dinsdag 22 december (breedste, meest overtuigende Optimaal-venster van het blok, met als voorbehoud de gust)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen, 04:00-06:10): **gemiddeld ~9,7-11,4kts, gust ~11,3-14,1kts** (laatste punt 06:10: 10,8kts/13,3kts gust), richting vrij stabiel **ZZW, 199-211°**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's **eigen** vsp zag voor 04:00-06:00 **9,4-9,9kts gem. / 13,6-14,2kts gust** (dir 203-209° ZZW) — vrijwel exact gelijk aan het gemetene. Windfinder (GFS) voorspelde voor dat tijdstip echter **16,0-16,4kts gem. / 28,9-29,8kts gust**, en Soarcast nog hoger, **19,8-21,8kts gem. / 26,6-27,8kts gust** — beide ruim boven wat daadwerkelijk gemeten is.
- Conclusie: windwaarnemingen's eigen (al lage) voorspelling **klopt nagenoeg exact**, terwijl Windfinder en Soarcast de wind voor dit vroege venster fors **overschatten** (gemeten gemiddelde ligt 6-11kts onder hun voorspellingen, gust nog verder achter). Rest-van-de-dag inschatting: **bijgesteld naar de lagere kant** — de classificatie hieronder voor vandaag is op de bevestigde windwaarnemingen-cijfers gebaseerd i.p.v. op het fors hogere Windfinder/Soarcast-scenario. Mocht de wind later op de dag alsnog naar dat hogere scenario doorzetten, dan verschuift vandaag richting Optimaal, maar daarvoor is op dit moment geen bevestiging.

---

## 📅 Komende 72 uur

### Woensdag — Slecht (grensgeval Goed(b))
- Wind (windwaarnemingen, eigen vsp, bevestigd door de actuals): **7,3-11,6kts gem., gust 10,9-16,3kts**, richting **ZZW/ZUID, 178-213°** (side-shore) — bijna de hele dag onder de grens voor meer dan Slecht.
- Beste venster: **10:00-13:00** — wind 10,3-11,6kts, gust 14,4-16,3kts, richting ~202-208° (side-shore); golf (Windfinder) **1,21-1,31m / 6,3-6,6s** (ruim boven de Optimaal-drempel) → grensgeval Goed(b)/Slecht, net niet overtuigend door te weinig windkracht.
- ⚠️ Groot verschil met Windfinder (**14,8-18,7kts gem. / 26,0-31,4kts gust**) en Soarcast (**17,9-24,7kts / 23,1-30,9kts gust**), die een veel stevigere, Optimaal-achtige dag zien — de actuals van vanochtend bevestigen tot nu toe duidelijk de lagere kant (zie Realitycheck hierboven).
- 🌊 Piervoorkeur: **Wijk aan Zee** rustiger — deze ZZW-richting (178-213°) valt in de 170-250°-zone waar de **Noordpier** de golfslag breekt; bij **IJmuiden** (eigen pierzone-hoek, pal aanlandig ≈240°) valt dezelfde richting grotendeels binnen licht-tot-pal aanlandig → daar meer blootgesteld.
- Getij (Windfinder): laagwater ~04:00 (0,48m) en ~16:00 (0,22m), hoogwater ~07:00 (1,72m) en ~19:00 (1,94m).
- Bronnen: windwaarnemingen (eigen vsp, bevestigd door actuals) laagst en hier leidend; Windfinder en Soarcast beide fors hoger → grote divergentie, zie boven.

### Donderdag — Slecht
- Wind: alle drie bronnen wijzen op een zwakke, sterk draaiende dag (frontpassage) — geen divergentie. Windfinder (GFS): **5,2-14,2kts gem., gust 6,7-31,3kts(!)**, richting zeer wisselend (200° ZZW vroeg → kort 336° NNW rond 10:00 → 297° WNW → terug naar 164° ZZO 's avonds). windwaarnemingen (eigen vsp): **1,5-11,6kts gem. / 3,5-16,0kts gust**, richting draaiend van ZZW (194-213°) via NW (309-324°) naar ZUID/ZZO (151-177°). Soarcast bevestigt de zwakte en de NW-swing rond 05:00-10:00 (dir 297-344°, wind kelderend naar 3-9kts).
- Geen bruikbaar venster — golf (Windfinder) blijft ook laag, **0,60-0,97m**, meestal onder de 1,1m-drempel.
- 🌊 Piervoorkeur: niet duidelijk genoeg van toepassing — de korte NW-aanlandige uitschieter rond 10:00-13:00 valt samen met te lage golf (<0,8m); geen piervoorkeur vermeld.
- Getij (Windfinder): laagwater ~04:00 (0,50m) en ~16:00 (0,26m), hoogwater ~10:00 (1,68m) en ~22:00 (1,92m).
- Bronnen: alle drie eens over een zwakke, onrustige dag.

### Vrijdag — Goed (grensgeval met Optimaal)
- Wind (Windfinder, GFS): **13,3-16,5kts gem., gust 22,0-31,5kts**, richting **ZZO/ZUID, 163-188°** (side-shore, dicht bij de kustlijnhoek). Soarcast ziet een vergelijkbaar beeld (**13,0-16,3kts / 17,7-21,8kts gust**, dir 133-161°, iets meer richting licht-aflandig).
- Beste venster: **13:00-19:00** — wind 13,1-15,9kts, gust 22,0-27,7kts, richting 171-180°; golf (Windfinder) **0,88-0,97m / 6,4-6,7s** — golf blijft net onder de 1,1m-Optimaal-drempel, vandaar grensgeval i.p.v. volwaardig Optimaal.
- ⚠️ windwaarnemingen's eigen vsp ziet een veel zwakkere dag (**5,7-7,9kts gem. / 8,7-11,8kts gust**, dir ZO/ZZO 139-177°) — 2 van de 3 bronnen (Windfinder+Soarcast) wijzen op de stevigere kant, die hier leidend wordt genomen, met windwaarnemingen expliciet als voorbehoud (nog niet bevestigd door actuals, ligt te ver vooruit).
- 🌊 Piervoorkeur: niet van toepassing — richting (139-188°) staat nergens dicht genoeg bij pal aanlandig voor IJmuiden of Wijk aan Zee.
- Getij (Windfinder): laagwater ~04:00 (0,53m) en ~19:00 (0,30m), hoogwater ~10:00 (1,66m) en ~22:00 (1,94m).
- Bronnen: Windfinder en Soarcast overwegend eens (stevigere dag), windwaarnemingen duidelijk lager — zie voorbehoud boven.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit.

- **Zaterdag 19 december:** wind **14,9-19,7kts gem., gust 23,0-35,6kts(!)**, richting side-shore ZZO/ZUID (163-193°), golf 0,83-1,02m/6,0-6,9s — net onder de Optimaal-drempel. **Kans: gemiddeld-tot-hoog** — Goed, grensgeval met Optimaal, met als voorbehoud de forse gust-pieken (tot 35,6kts).
- **Zondag 20 december:** wind zwak en sterk wisselvallig, **3,4-11,9kts gem., gust 3,9-21,4kts**, richting draait van bijna pal aflandig (ONO/OZO, 116-134°) naar vrijwel stil. Golf laag (0,58-0,77m). **Kans: laag**.
- **Maandag 21 december:** wind **7,7-12,4kts gem., gust 13,1-18,9kts**, richting draait van noord/NNW (dicht bij aanlandig voor Zandvoort) naar WNW. Golf 0,66-1,00m — net onder de drempel. **Kans: laag** — te zwak voor meer dan Matig; rond 13:00 kort een IJmuiden-nuance (NW-richting + golf 0,94m zou daar het Zuidpier-voordeel opleveren, maar de dag is te zwak om dit praktisch relevant te maken).
- **Dinsdag 22 december:** wind **11,2-17,2kts gem., gust 17,9-30,4kts**, richting side-shore/licht-aflandig (148-205°). Golf 1,00-1,22m/6,1-6,7s, boven de drempel vanaf de namiddag. Beste venster **13:00-22:00**: wind 15,4-16,7kts, golf 1,13-1,22m/6,2-6,7s, richting 148-160° — **Optimaal**. **Kans: hoog**, met voorbehoud de gust (tot 30,4kts; dit is overigens een flinke neerwaartse bijstelling t.o.v. de eerdere inschatting van tot 45kts).
- **Woensdag 23 december — grote modelwijziging t.o.v. gisteren:** Windfinder zag gisteren voor deze dag nog overwegend zuid/ZZO-richting met 's avonds pal aflandig; vandaag ziet het model overdag (07:00-22:00) grotendeels **NW/WNW-wind (286-312°)**. Voor het open strand (Zandvoort/Wijk aan Zee) is dit vrijwel **pal aanlandig**, en met golf 1,06-1,25m betekent dat daar waarschijnlijk **Slecht door branding**. Bij **IJmuiden** werkt dezelfde NW-richting juist **dubbel in het voordeel**: de eigen pierzone-hoek (pal aanlandig ≈240°) maakt deze richting daar side-shore, én de **Zuidpier** blokkeert de NW-golfslag. Wind is met 20,2-22,4kts/26,0-29,4kts gust stevig. **Kans bij IJmuiden: hoog** (Optimaal); **bij het open strand: laag** (Slecht).
- **Donderdag 24 december:** wind zwak en wisselvallig, **5,5-12,3kts gem., gust 7,6-18,6kts**, richting grotendeels NW (292-340°, aanlandig voor Zandvoort) tot 's avonds ZZO. Golf 0,99-1,10m — net rond de drempel, maar windkracht te laag. **Kans: laag**.

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, met name **woensdag 23 december** (forse modelwijziging t.o.v. gisteren) en de gust-niveaus op **zaterdag 19** en **dinsdag 22 december**.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
