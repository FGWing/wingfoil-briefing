# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_23-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder rechtstreeks via het ingebedde `fcSectionData`-JSON-blok op de forecast-pagina gehaald — één enkele call leverde 3-uurs data voor de volledige 72-uursperiode én dag 4-9 (t/m 1 januari) tegelijk. Soarcast: het endpoint achter de grafiek (`plotPerLocAndUnitReact.php`, station IJmond/133) gaf uurdata voor wind/gust (m/s→kts) en richting voor vandaag, morgen en overmorgen (dit laatste tot ~15:00, de grens van het Harmonie-model-bereik). **Soarcast's eigen actuele meting voor vanochtend stond opnieuw (derde dag op rij) vlak op 0,0kt — vermoedelijk een aanhoudende sensor-/data-uitval, dus niet gebruikt; wel de forecast-dataset van Soarcast gebruikt.** windwaarnemingen.nl: `vsp_vdg_wstats.php`/`vsp_mrg_wstats.php` (station IJmuiden) voor vandaag (10-min-actuals t/m 06:20 + eigen uur-vsp) en donderdag+vrijdag (eigen uur-vsp).

**Dit is een opvallend sterke ochtend: de realitycheck laat zien dat de wind iets HARDER waait dan alle drie bronnen voorspelden — voor het eerst in dagen draait de afwijking de andere kant op.** Dat is extra betekenisvol omdat windwaarnemingen's eigen vsp voor vandaag deze ochtend zelf al fors was opwaarts bijgesteld (van het zwakke <11kts-scenario van gisteren naar een Optimaal-niveau dag tot 21+kts) — en de actuals liggen zelfs dáár nog boven. Het **grote voorbehoud op woensdag uit de briefing van gisteren is dus opgelost: alle drie bronnen zijn het nu eens over een sterke Optimaal-dag.** Donderdag blijft een tweeledige dag (sterke maar onbeschutte aanlandige branding 's ochtends, een side-shore Optimaal-venster rond het middaguur). Vrijdag laat een nieuwe, forse driewegs-afwijking zien: Windfinder ziet een matige dag, terwijl Soarcast én windwaarnemingen (2 van de 3 bronnen) een veel steviger Optimaal-scenario zien. Verderop deze week de grootste verrassing: **dinsdag 29 december**, gisteren nog als de slechtste dag van de outlook bestempeld (hele dag onbeschutte pal-aanlandige branding), wordt in deze run juist de **beste dag van de hele periode** met ~18 uur aaneengesloten Optimaal.

---

## ⚡ Snel overzicht
- **Woensdag (vandaag):** **Optimaal** (10:00-22:00) — realitycheck bevestigt en versterkt dit scenario
- **Donderdag:** **Optimaal** (13:00-17:00, side-shore) — ochtend juist **Slecht** door onbeschutte pal-aanlandige branding (01:00-10:00)
- **Vrijdag:** **Goed/Optimaal-grensgeval** (Soarcast+windwaarnemingen, 2 van de 3 bronnen) — ⚠️ Windfinder ziet een fors zwakker, slechts Matig scenario
- **Beste dag in de 7 dagen erna:** dinsdag 29 december (~18 uur aaneengesloten Optimaal — forse opwaartse bijstelling t.o.v. gisteren)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen, 04:00-06:20): wind **13,7-17,5kts gem.**, gust **15,9-20,4kts**, richting **WZW/ZW (234-255°)**, draaiend maar vrij stabiel sterk.
- Was voorspeld voor diezelfde uren (04:00-07:00): Windfinder **11,8-14,6kts gem., gust 17,7-22,6kts**, richting 241-260°; Soarcast **13,2-14,8kts gem., gust 15,9-18,1kts**, richting 230-249°; windwaarnemingen's **eigen vsp** (deze ochtend zelf al fors opwaarts bijgesteld t.o.v. gisteren) **11,7-13,2kts gem., gust 15,6-17,9kts**, richting 228-250°.
- Conclusie: de wind loopt **VOOR** (iets harder dan alle drie bronnen voorspelden) — het duidelijkst t.o.v. windwaarnemingen's eigen vsp, die de laatste dagen juist vaak de meest betrouwbare (lagere) schatter was en nu zelf aan de voorzichtige kant blijkt. Rest-van-de-dag inschatting: **bijgesteld — naar meer vertrouwen.** Het forse voorbehoud dat gisteren nog op vandaag rustte (Windfinder/Soarcast tegenover een veel zwakker windwaarnemingen-scenario) is vanochtend opgelost: windwaarnemingen's model is zelf omgeslagen naar een sterk scenario, en de actuals bevestigen dat dit zo niet te laag is — eerder nog iets te laag. Voor de rest van vandaag dus onverminderd (of zelfs iets steviger dan) het Optimaal-scenario hieronder.

---

## 📅 Komende 72 uur

### Woensdag (vandaag) — Optimaal
- Ochtend (grotendeels al voorbij, bevestigd/versterkt door de realitycheck): sterk en aanwakkerend, 12-17kts gem. draaiend WNW→WZW→ZW (296°→234°), golf nog onder 1,1m (0,7-0,9m) — in de vroegste uren (00:00-04:00) pal aanlandig maar golf <0,8m, dus geen piervoorbehoud nodig.
- Beste venster: **10:00-22:00** — Windfinder 10:00: **17,4kts gem., gust 25,5kts**, richting **233° (side-shore)**, golf **1,05m/5,0s** (net onder de drempel); 16:00: **17,4kts/28,0kts gust, 238° (side-shore)**, golf **1,23m/5,9s** — volledig Optimaal; 19:00: **21,5kts/35,7kts gust(!), 245° (licht aanlandig)**, golf **1,43m/6,1s**; 22:00: **20,3kts/33,1kts gust, 255° (licht aanlandig)**, golf **1,61m/6,4s**.
- Kleine nuance om 13:00 en 19:00/22:00: richting schuift dan naar **licht aanlandig (242-255°)** i.p.v. side-shore — bij de uitstekende golf (1,3-1,6m/5,6-6,4s) is dit een grensgeval Optimaal/Goed(a), praktisch niet veel anders dan Optimaal.
- 🌊 Piervoorkeur: tijdens de licht-aanlandige momenten (13:00, 19:00) favoriseert **Wijk aan Zee** (Noordpier, 245-250° valt in de 170-250°-band); om 22:00 (255°) net in de neutrale zone (250-280°, geen duidelijk voordeel). Overdag/avond overwegend side-shore, dus meestal geen piervraagstuk.
- Getij (Windfinder): hoogwater ~02:30 (2,07m), laagwater ~10:48 (0,36m), hoogwater ~14:49 (2,12m), laagwater ~23:25 (0,30m).
- Bronnen: Windfinder, Soarcast en windwaarnemingen's eigen vsp zijn vanochtend voor het eerst in dagen **alle drie eensgezind** over een sterke Optimaal-dag → **eens**, extra bevestigd door de realitycheck (actuals zelfs iets sterker dan alle drie).

### Donderdag — Optimaal (13:00-17:00), ochtend Slecht door onbeschutte branding
- 's Ochtends (Windfinder): zeer sterk, **17,6-20,4kts gem., gust 30,1-33,9kts**, maar richting blijft de hele ochtend (01:00-10:00) **pal aanlandig (259-271°)** — dit valt grotendeels in de **neutrale pierzone (250-280°)**, waar geen van beide pieren bescherming biedt. Golf **1,66-1,94m** (fors boven 1,1m): bij het open strand én bij beide pieren dus **Slecht** door onbeschutte branding, ondanks de uitstekende windcijfers.
- Rond het middaguur draait de wind korte tijd naar **side-shore**: Soarcast (uurdata) laat de richting dippen naar **229-227°** om 14:00-15:00, Windfinder bevestigt de trend (13:00: 255° nog licht aanlandig/neutraal → 16:00: 248° licht aanlandig, Wijk aan Zee-kant). Combinatie van nog altijd stevige wind (Soarcast 14:00-15:00: **15,2-18,3kts gem., gust 20,0-22,9kts**) met golf die boven 1,1m blijft (Windfinder 13:00-16:00: **1,52-1,66m/6,4-6,6s**) en de side-shore hoek maakt dit venster **Optimaal**.
- Beste venster: **13:00-17:00** — side-shore, wind 15-19kts gem., gust 20-27kts, golf 1,5-1,7m/6,4-6,6s.
- Avond (18:00-24:00): wind trekt weer aan (Windfinder 19:00: **13,9kts/24,7kts gust, 258°**; windwaarnemingen's eigen vsp ziet het hoger, tot **21,8kts/29,7kts gust om 20:00-21:00**), richting pendelt tussen licht aanlandig (**Wijk aan Zee** favoriet bij 243-250°, bv. 22:00: 248,4°) en de neutrale zone (bij 255-258°) — wisselend, geen eenduidig lang venster.
- ⚠️ Dit is een lichte bijstelling t.o.v. gisteren: het beste venster ligt dit keer meer rond het middaguur (13:00-17:00) dan 's avonds (16:00-22:00 zoals gisteren voorspeld) — de onbeschutte ochtend-branding blijft het grootste knelpunt, nu bevestigd door zowel Windfinder als Soarcast.
- Getij (Windfinder): hoogwater ~03:20 (2,06m), laagwater ~11:28 (0,32m), hoogwater ~15:37 (2,20m); de ochtend-branding (01:00-10:00) valt grotendeels op opkomend/hoog water, wat de impact van de onbeschutte golfslag eerder verergert dan dempt.
- Bronnen: Windfinder en Soarcast eensgezind over zowel het onbeschutte-ochtendprobleem als het side-shore middagvenster; windwaarnemingen's eigen vsp (alleen uurcijfers, geen golf/richting-detail per pier) bevestigt de kracht van de dag in grote lijnen → **eens**.

### Vrijdag (eerste kerstdag) — Goed/Optimaal-grensgeval, met forse driewegs-afwijking
- ⚠️ **Drie bronnen, twee scenario's.** Windfinder ziet een duidelijk **zwakker** beeld: **10,5-13,7kts gem., gust 19,9-26,2kts** de hele dag, richting licht aanlandig (**226-254°**), golf **0,93-1,26m/5,3-5,8s** — grotendeels Matig/Goed(b)-grensgeval, nooit stevig Optimaal.
- Soarcast en windwaarnemingen's eigen vsp zien daarentegen **samen** een fors steviger scenario: Soarcast **17,3-22,0kts gem., gust 21,0-27,4kts**; windwaarnemingen vsp **15,0-19,8kts gem., gust 20,2-27,0kts** — beide met vergelijkbare richting (**231-248°**, licht aanlandig/side-shore-grens) als Windfinder, dus het verschil zit vrijwel volledig in de windsnelheid, niet de richting.
- Omdat **2 van de 3 bronnen** het steviger scenario delen (en dat scenario goed aansluit bij hoe sterk de week er verder uitziet), nemen we dit als leidend: **Optimaal/Goed(a)-grensgeval het grootste deel van de dag** (wind 15-22kts, richting licht aanlandig/side-shore-grens, golf volgens Windfinder 0,93-1,26m/5,3-5,8s — bij de vroege uren (01:00-07:00) ruim boven 1,1m, dus dan vrijwel zuiver Optimaal qua golf, al is de richting net licht aanlandig).
- Beste venster (bij het stevige scenario): **00:00-15:00**, met als piek rond 00:00-04:00 (Soarcast: 22,0kts gem./27,4kts gust) en een tweede sterke periode 10:00-15:00.
- 🌊 Piervoorkeur: bij de licht-aanlandige uren (231-254°, vrijwel de hele dag) en golf ≥0,8m: dit valt in de **170-250°-band** → **Wijk aan Zee** (Noordpier) is het grootste deel van de dag favoriet.
- Getij (Windfinder): laagwater ~00:14 (0,32m), hoogwater ~04:10 (2,04m), laagwater ~12:09 (0,27m), hoogwater ~16:25 (2,25m).
- ⚠️ Gezien de omvang van dit verschil (ruim 5-8kts op het gemiddelde): **dichter bij de tijd opnieuw checken is hier extra belangrijk** — dit kan nog beide kanten op kantelen.
- Bronnen: Soarcast + windwaarnemingen eensgezind en steviger; Windfinder duidelijk alleen en zwakker → **wijkt af, geen van beide scenario's hier als vaststaand beschouwen.**

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit. Grootste nieuws van deze run: **dinsdag 29 december** maakt een complete ommekeer door — van de slechtste dag van de outlook (gisteren: hele dag onbeschutte pal-aanlandige branding) naar verreweg de beste dag van de week.

- **Zaterdag 26 december (tweede kerstdag):** Bouwt in de ochtend op van een side-shore Goed-grensgeval (**11-16kts**) naar het hoofdvenster **13:00-19:00**: **19,4-21,5kts gem., gust tot 34,7kts**, richting zuidwest side-shore (**215-227°**), golf **1,17-1,38m/5,8-6,5s** — stevig **Optimaal**. Om 22:00 draait de wind naar pal aanlandig (270°, neutrale pierzone) en valt het venster weg. ⚠️ Gust tot 34,7kts (windkracht 7-8) — stevig materiaal/ervaring vereist. **Kans: hoog.**
- **Zondag 27 december:** 's Ochtends (01:00-13:00) stevige wind (**14,2-22,4kts**) maar **pal aanlandig (257-305°)** — grotendeels in de **IJmuiden-gunstige band (280-360°)**, dus bij de Zuidpier een bruikbaar Goed/Optimaal-grensgeval ondanks de hoge golf (1,3-1,4m); bij het open strand/Wijk aan Zee onbeschutte branding. Vanaf de middag zwakt de wind af naar Matig/Slecht. **Kans: gemiddeld**, mits je de IJmuiden-optie 's ochtends pakt.
- **Maandag 28 december:** Grotendeels **Slecht/Matig** — de wind blijft bijna de hele dag pal aanlandig in de neutrale pierzone (250-280°) met hoge golf (1,3-1,5m), zonder piervoordeel. Alleen rond 07:00 kort een Optimaal/Goed-grensgeval bij **IJmuiden** (284°, 15,4kts/25,2kts gust). ⚠️ Forse neerwaartse bijstelling t.o.v. gisteren (toen nog een lange Optimaal-periode verwacht). **Kans: laag-tot-gemiddeld**, beperkt tot dat ene ochtendmoment.
- **Dinsdag 29 december:** ⚠️ **Grootste bijstelling van de week — van slechtste naar beste dag.** Vrijwel de **hele dag (04:00-22:00+) Optimaal**: wind bouwt gestaag op van **14,4 naar 19,0kts gem.**, gust **24,7-29,7kts**, richting consequent **side-shore (202-244°)**, golf **1,49-1,60m/6,3-6,5s** de hele dag boven de drempel. Geen pierkwestie (vrijwel nooit aanlandig). **Kans: hoog** — mogelijk de beste en langste dag van de hele periode, al blijft dit op deze afstand onzeker gezien hoe fors dit is omgeslagen.
- **Woensdag 30 december:** Ochtend t/m vroege middag (**01:00-13:00**) lang **Optimaal**-blok: **17,5-21,2kts gem., gust 25,8-32,4kts**, richting zuid side-shore (**172-195°**), golf **1,30-1,45m/6,3-6,5s**. ⚠️ Fors kalmer dan gisteren voorspeld (toen gust tot 42,1kts) — nu een stuk beheersbaarder. Vanaf 16:00 scherpe draai naar pal aanlandig/neutrale zone met wegvallende wind (Slecht), met een late grensgeval-opleving bij **Wijk aan Zee** om 22:00 (250°, 14,9kts/18,9kts gust). **Kans: hoog** voor het ochtendvenster.
- **Donderdag 31 december (oudejaarsdag):** Nog een lang **Optimaal**-blok **01:00-16:00**: **15,3-17,6kts gem., gust 19,4-24,2kts**, richting zuid-zuidwest side-shore (**159-221°**), golf **1,12-1,41m/6,0-6,8s** — rustiger dan de dagen ervoor maar nog ruim boven de drempel. 's Avonds draait de wind geleidelijk naar (licht) aflandig en zwakt af tot Goed(b)-niveau (13-19kts gust-gebied, golf nog goed). **Kans: hoog**, een van de langere en meest consistente dagen van de week.

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, met name de forse ommekeer op **dinsdag 29** en **maandag 28 december** (tegengestelde bijstellingen t.o.v. gisteren), en de precieze pierkeuze op **zondag 27** en **maandag 28**.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
