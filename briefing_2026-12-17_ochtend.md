# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_17-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder rechtstreeks via het ingebedde JSON-datablok op de forecast-pagina gehaald (`fcData`-objecten in de HTML) — dit gaf in één keer 3-uurs data incl. golf/getij voor donderdag 17 t/m zaterdag 26 december (10 dagen), dus zowel de 72-uursperiode als de volledige dag 4-9 outlook. Soarcast: de `/sc/plotPerLocAndUnitReact.php`-endpoints (met `day=today/tomorrow/dayaftertomorrow&json=1`) rechtstreeks opgehaald voor wind+gust (m/s) en richting (deg); de live-waarnemingen ("Windsnelheid"/"Windvlaag") van dit station stonden vanochtend 00:00-06:00 op exact 0 (zelfde stationsstoring/vertraagde doorgifte als 16 december) — alleen Soarcast's eigen modelvoorspelling kon als kruisvalidatie gebruikt worden. windwaarnemingen.nl: de onderliggende `vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min-actuals t/m 06:10 + eigen uur-vsp) en `vsp_mrg_wstats.php?st=IJmuiden2` (eigen vsp t/m zaterdag 19 december 15:00) rechtstreeks opgehaald.

**Inhoudelijk: een zwakke, draaiende donderdag (frontpassage, bevestigd door de actuals), gevolgd door een opbouwende vrijdag en een stevige tot pittige zaterdag.** Vandaag (donderdag) draait de wind sterk van richting en blijft zwak — windwaarnemingen's eigen voorspelling zag dit al aankomen en wordt door de actuals van vanochtend grotendeels bevestigd, terwijl Windfinder en Soarcast de (inmiddels gepasseerde) nachtelijke uren fors overschat hadden. Vrijdag bouwt de wind gestaag op naar een side-shore grensgeval Goed/Optimaal. Zaterdag wordt het nog steviger (tot 22kts) maar met extreme gustpieken (tot 37,7kts) die de dag eerder stormachtig dan comfortabel maken. Verder vooruit springt **dinsdag 22 december** er nog steeds het meest uit als beste kans, al verschuift het venster in deze run naar de vroege ochtend i.p.v. de middag/avond van gisteren; **woensdag 23 december** is juist fors neerwaarts bijgesteld (van een stevig NW-scenario gisteren naar nu bijna windstil).

---

## ⚡ Snel overzicht
- **Donderdag:** **Slecht** — geen venster
- **Vrijdag:** **Goed** (grensgeval met Optimaal) — **13:00-22:00**
- **Zaterdag:** **Goed** (grensgeval met Optimaal) — **07:00-16:00** (let op extreme gustpiek rond 10:00)
- **Beste dag in de 7 dagen erna:** dinsdag 22 december (al verschuift het venster t.o.v. gisteren naar de vroege ochtend — zie outlook)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen, 04:00-06:10): wind kelderde van **~11,6kts naar ~3,7kts** (gust 14,4kts→5,2kts) tijdens een scherpe frontpassage rond 04:20, richting draaide van **ZW (219°)** via **NNW (338-356°)** naar **NOORD/NNW (341-350°)**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's **eigen** vsp zag de draai qua timing en eindrichting redelijk goed aankomen (04:00: 216°ZW/9,5kts/13,3gust; 05:00: 345°NNW/4,5kts/14gust; 06:00: 353°NOORD/3,0kts/6,3gust), maar onderschatte de kracht tíjdens de overgang zelf (04:00-05:00 liep het gemeten gemiddelde 2-5kts boven de vsp), om tegen 06:00 vrijwel exact samen te vallen. Ter vergelijking: Windfinder (01:00: 18,5kts/29,8gust) en Soarcast (00:00-04:00: 18,7-21,6kts/23,7-26,8gust) voorspelden voor deze nacht een veel stevigere periode die niet is uitgekomen — gemeten bleef de wind de hele nacht ruim onder de 12kts.
- Conclusie: windwaarnemingen's eigen (al lage) voorspelling **klopt het best** en loopt tijdens de overgangsfase zelfs licht **VOOR**, terwijl Windfinder/Soarcast voor dit tijdvak fors **ACHTER** liepen op hun hogere scenario (zelfde overschattingspatroon als voorgaande dagen). Rest-van-de-dag inschatting: **ongewijzigd** — de classificatie hieronder was al op windwaarnemingen's zwakke scenario gebaseerd (consistent met de voorspelling van gisterochtend voor vandaag: "donderdag Slecht door frontpassage"), en dat wordt door de actuals bevestigd, met iets méér vertrouwen in het zwakke scenario voor de rest van de dag.

---

## 📅 Komende 72 uur

### Donderdag — Slecht
- Wind (windwaarnemingen, eigen vsp, bevestigd door de actuals van vanochtend): na de nachtelijke frontpassage blijft het de rest van de dag overwegend **2,8-5,6kts gem., gust 3,9-8,9kts**, met een lichte avondopleving naar 4,9-5,5kts — bijna de hele dag ruim onder de Slecht-drempel. Richting blijft erg wisselvallig: NNW/NOORD/NW (280-353°) 's ochtends, WEST/ZW (211-262°) rond het middaguur, ZZW/ZUID/ZZO/ZO (145-214°) 's middags en 's avonds.
- Beste venster: geen — ⚠️ Windfinder ziet 's avonds wel een opleving in de gust (19:00: 9,7kts/17,1gust; 22:00: 11,7kts/21,7gust, richting 156-158° side-shore), maar het gemiddelde blijft ook dan te zwak (<12kts) voor een bruikbaar venster — te instabiel/gustig om als Matig of beter te classificeren.
- Golven (Windfinder): dalend van 0,91m/6,05s (07:00) naar 0,50m/4,54s (19:00), lichte stijging naar 0,54m/4,86s (22:00) — ruim onder de 1,1m-drempel, periode zakt na de ochtend ook onder 5s.
- 🌊 Piervoorkeur: niet van toepassing — golf blijft na 07:00 overal onder de 0,8m-pierdrempel.
- Bronnen: windwaarnemingen (eigen vsp, bevestigd door actuals) leidend; Windfinder/Soarcast voor de (gepasseerde) nacht fors hoger maar niet uitgekomen — voor de rest van de dag convergeren Windfinder en windwaarnemingen beide op een zwak scenario.

### Vrijdag — Goed (grensgeval met Optimaal)
- Wind (Windfinder, GFS): bouwt gestaag op van **12,2kts** (01:00) naar **16,8kts** (22:00), gust vrijwel de hele dag **23,2-28,1kts**, richting **ZZO/ZUID, 155-194°** (side-shore, dicht bij de kustlijnhoek van Zandvoort). Soarcast bevestigt een vergelijkbaar, iets minder extreem beeld (**10,9-18,3kts / 15,9-22,9kts gust**, dir 145-197°) — 2 van de 3 bronnen eens over deze opbouwende, stevige dag.
- Beste venster: **13:00-22:00** — wind 16,3-16,8kts, gust 25,8-26,9kts, richting 179-194°; golf (Windfinder) **0,87-0,96m / 6,4-6,8s** — golf en periode klimmen de hele dag, maar blijven net onder de 1,1m-Optimaal-drempel, vandaar grensgeval i.p.v. volwaardig Optimaal.
- ⚠️ windwaarnemingen's eigen vsp ziet een veel zwakkere dag (**4,7-7,9kts gem. / 7,7-11,6kts gust**, dir ZZO/ZUID 145-200°) — zoals vaker deze weken wijkt windwaarnemingen fors naar beneden af van Windfinder+Soarcast; omdat de laatste twee hier overeenstemmen wordt die stevigere kant leidend genomen, met windwaarnemingen expliciet als voorbehoud (nog niet bevestigd door actuals, ligt te ver vooruit).
- 🌊 Piervoorkeur: niet van toepassing — richting (145-200°) staat bij zowel IJmuiden (pal aanlandig ≈240°) als Wijk aan Zee (pal aanlandig ≈283,8°) niet dicht genoeg bij aanlandig.
- Getij (Windfinder): laagwater ~05:23 (0,53m) en ~17:55 (0,30m), hoogwater ~09:58 (1,66m) en ~22:35 (1,94m).
- Bronnen: Windfinder en Soarcast overwegend eens (stevigere, opbouwende dag), windwaarnemingen duidelijk lager — zie voorbehoud boven.

### Zaterdag — Goed (grensgeval met Optimaal)
- Wind (Windfinder, GFS): **14,4-22,4kts gem., gust 24,7-37,7kts(!)**, richting **ZZO/ZUID, 161-183°** (side-shore). Soarcast ziet een vergelijkbaar stevig beeld (**20,2-22,7kts / 25,7-30,3kts gust**, dir 152-189°) — opnieuw 2 van de 3 bronnen eens over een stevige, side-shore dag.
- Beste venster: **07:00-16:00** — wind 14,4-22,4kts, gust 24,7-37,7kts, richting 161-183°; golf (Windfinder) **0,98-1,05m / 6,3-7,1s** — nadert de 1,1m-Optimaal-drempel maar haalt hem net niet, vandaar grensgeval. ⚠️ Rond **10:00** piekt de gust naar **37,7kts** — dat is fors boven comfortabel niveau en voelt eerder stormachtig dan ideaal; het rustigste deel van dit venster is **13:00-16:00** (19,5→14,4kts, gust 24,7-34,2kts).
- ⚠️ windwaarnemingen's eigen vsp (t/m 15:00 beschikbaar) ziet opnieuw een veel zwakkere dag (**7,6-9,8kts gem. / 11,9-15,0kts gust**, dir ZUID/ZZO 150-191°) — zelfde afwijkingspatroon als vrijdag; Windfinder+Soarcast blijven hier leidend, windwaarnemingen als voorbehoud.
- 🌊 Piervoorkeur: niet van toepassing — richting (161-183°) staat bij zowel IJmuiden als Wijk aan Zee niet dicht genoeg bij aanlandig.
- Getij (Windfinder): laagwater ~06:32 (0,53m) en ~19:03 (0,30m), hoogwater ~11:05 (1,70m) en ~23:39 (1,98m).
- Bronnen: Windfinder en Soarcast overwegend eens (stevig, extreme gust), windwaarnemingen duidelijk lager — zie voorbehoud boven.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit.

- **Zondag 20 december:** wind zwak en snel wegvallend, **3,1-14,9kts gem., gust 3,1-26,4kts**, richting draait van side-shore (157°, 's nachts) naar steeds meer pal/licht aflandig (OZO/ZZO, 127-165°) overdag, terwijl de wind tegelijk inzakt naar bijna niets (19:00: 3,1kts). Golf laag en dalend (0,24-0,66m). **Kans: laag.**
- **Maandag 21 december:** wind zwak tot matig, **2,4-13,7kts gem., gust 2,8-23,1kts**, richting side-shore (168-213°, ZZW/ZUID), bouwt licht op richting de avond. Golf klimt van 0,33m naar 0,90m (22:00) — nadert de 0,8m-pierdrempel laat op de dag, maar wind blijft dan nog onder de 14kts-grens. **Kans: laag-tot-gemiddeld**, vooral de late avond als mogelijke lichte verbetering.
- **Dinsdag 22 december — venster verschoven t.o.v. gisteren:** gisteren zag Windfinder het beste venster in de middag/avond (13:00-22:00, 15-17kts); **vandaag verschuift het zwaartepunt naar de vroege ochtend**: **01:00-07:00** wind **16,3-18,2kts gem., gust 23,3-25,8kts**, richting side-shore/licht-aflandig (152-161°), golf oplopend van 0,93m naar **1,10m** (07:00, exact op de Optimaal-drempel) — grensgeval Optimaal. De middag/avond is in deze run juist veel zwakker (10:00-22:00: 8,1-12,8kts) dan gisteren voorspeld. **Kans: gemiddeld-tot-hoog**, met als kanttekening dat het venster nu vroeg in de ochtend (en deels in het donker) valt i.p.v. overdag — dit kan bij een volgende modelrun weer verschuiven.
- **Woensdag 23 december — grote modelwijziging t.o.v. gisteren:** Windfinder zag gisteren voor deze dag nog een stevig NW-scenario (20-22kts) met kans op Optimaal bij IJmuiden; **vandaag is dat vrijwel helemaal verdwenen** — het model ziet nu een zwakke, draaiende NNO/NOORD-wind (**5,1-7,0kts gem., gust 6,9-9,5kts**, richting 16-80°) de hele dag. Golf blijft wel aanwezig (0,79-0,92m) maar de wind is veel te zwak om dat relevant te maken. **Kans: laag** — dit is een forse neerwaartse bijstelling, met name als waarschuwing hoe snel dit soort verre voorspellingen nog kunnen kantelen.
- **Donderdag 24 december:** wind zwak, **4,3-6,4kts gem., gust 6,1-10,5kts**, richting NNO/NOORD/NO (15-47°). Golf 0,79-0,93m — net rond de pierdrempel maar windkracht ruim onvoldoende. **Kans: laag.**
- **Vrijdag 25 december:** wind zwak en wisselend van richting (NO 's nachts naar OZO/ZZO overdag), **3,5-5,3kts gem., gust 4,2-7,7kts**. Golf 0,65-0,79m. **Kans: laag.**

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, met name **dinsdag 22** (venster verschoven, mogelijk weer wijzigend) en **woensdag 23 december** (binnen één etmaal van een stevig NW-scenario naar bijna windstil gekanteld — een duidelijk voorbeeld van hoe weinig stabiel voorspellingen dit ver vooruit zijn).

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
