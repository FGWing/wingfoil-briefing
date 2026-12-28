# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_28-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder's reguliere forecast-pagina (component `FcTableWindpreviewContainer`) gaf dit keer alleen **wind** (geen golfdata) voor vandaag t/m 6 januari in 3-uurs stappen (m/s, omgerekend ×1,94384 naar kts); de golfdata (hoogte/periode/richting) kwam uit een los JSON-blok (`ForecastDataInit`/`fcSectionData`) dat op de superforecast-pagina alleen **maandag+dinsdag** (29-30 dec, uurresolutie) gaf, en op de reguliere forecast-pagina pas vanaf **dinsdag 30 december t/m 6 januari** (3-uurs) — voor **vandaag (zondag 28 december) ontbrak golfdata dus volledig** in de statisch opgehaalde pagina's. De golfschatting voor vandaag (1,8-2,1m/6-8s) is daarom afgeleid uit continuïteit met de golfwaarde bij de overgang naar morgen (1,82m/7,4s om 00:00 maandag) gecombineerd met de voorspelling die gisterochtend (27 december) al voor vandaag gold — minder vers dan normaal, maar golfcondities veranderen in deze aanhoudende stormweek doorgaans traag. Soarcast's cijfers kwamen via de directe API (`/sc/plotPerLocAndUnitReact.php?json&jsonOnly&unit=m/s&location=133&day=<dag>&windUnits=kts&forecastToShow=harm`, station IJmond/133) — de 10-minuten "actuele" dataset van Soarcast zelf stond op 0 (geen live sensordata voor dit station), dus alleen de voorspellingsreeksen zijn gebruikt. windwaarnemingen.nl: rechtstreeks via `database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min actuals + eigen uur-vsp) en `vsp_mrg_wstats.php?st=IJmuiden2` (morgen+overmorgen, eigen uur-vsp) — ook deze in m/s, omgerekend naar kts.

**Vandaag (zondag) blijft het open strand grotendeels in de greep van pal-aanlandige branding, maar bij IJmuiden zelf draait dezelfde wind vanaf de ochtend naar side-shore — een goed bruikbare uitwijk — en de realitycheck laat zien dat de wind iets minder ruig uitpakt dan voorspeld (de gust loopt bij alle drie bronnen achter op de voorspelling). Maandag is 's ochtends en 's middags nog Slecht door branding, maar draait vanaf 18:00 overtuigend naar Optimaal en loopt door tot in de nacht. Dinsdag is de sterkste dag van het drietal: vrijwel de hele dag Optimaal bij het open strand, met een zeer krachtige (en potentieel gevaarlijke) piek tussen 05:00 en 10:00 — let op, bij IJmuiden zelf is diezelfde richting juist weer aanlandig. In de outlook springt **woensdag 6 januari** eruit als de meest behapbare Optimaal-dag van de week, zonder de stormachtige pieken van de dagen ervoor.**

---

## ⚡ Snel overzicht
- **Zondag (vandaag):** **Slecht** (branding bij open strand/Wijk aan Zee, hele dag — bij IJmuiden mogelijke uitwijk vanaf 07:00)
- **Maandag:** **Slecht** (branding tot 12:00, **Optimaal vanaf 18:00**)
- **Dinsdag:** **Optimaal** (vrijwel hele dag, side-shore; zwaarst 05:00-10:00 — let op: bij IJmuiden zelf lokaal nog branding)
- **Beste dag in de 7 dagen erna:** woensdag 6 januari (consistent en behapbaar Optimaal-blok, zonder de stormpieken van de dagen ervoor)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 04:00-06:10): wind **20,7-21,6 kts gem.**, gust **24,5-26,2 kts**, richting **W/WZW (265,8-275,7°)**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's eigen vsp (04:00-06:00) **19,4-22,4 kts gem., gust 27,6-30,1 kts**, richting WEST (275°); Windfinder (04:00/07:00) **21,1-23,3 kts gem., gust 34,5-35,6 kts**, richting 279-285°; Soarcast (04:00-06:00) **21,2-24,6 kts gem., gust 27,8-30,6 kts**, richting 275-276°.
- Conclusie: de **gemiddelde wind klopt ongeveer** (tussen windwaarnemingen's eigen vsp en iets onder Windfinder/Soarcast in), maar de **gust loopt bij alle drie bronnen duidelijk ACHTER** op de voorspelling (voorspeld 27,6-35,6 kts, actueel maar 24,5-26,2 kts — een gat van 3-10 kts). De richting klopt redelijk, maar draait iets trager door naar WNW dan voorspeld. Rest-van-de-dag inschatting: **nagenoeg ongewijzigd** voor de Slecht-periode bij het open strand (die wordt door golf+richting bepaald, niet door windkracht), maar **licht neerwaarts bijgesteld voor de gust-pieken** — met name het IJmuiden-venster voelt vandaag mogelijk iets minder ruig aan dan de kale voorspelling suggereert.

---

## 📅 Komende 72 uur

### Zondag (vandaag) — Slecht (branding open strand), mogelijke uitwijk IJmuiden
- 01:00-24:00: richting blijft vrijwel de hele dag **pal aanlandig** voor Zandvoort/open strand/Wijk aan Zee (WNW, **257-296°**), wind **18-25 kts gem.** (Windfinder) / **19-24 kts** (windwaarnemingen vsp), gust **24-36 kts** — ondanks prima wind blijft dit **Slecht (branding)** bij het open strand; golf geschat op **1,8-2,1m / 6-8s** (zie technische kanttekening hierboven — golfdata voor vandaag ontbrak in de statische Windfinder-pagina's).
- ⚠️ Expliciete uitzondering: bij **IJmuiden zelf** (eigen pierzone-hoek 150°/330°) is deze richting vanaf ~04:00 **licht aanlandig/side-shore** (279-296° valt buiten IJmuiden's aanlandig-zone 210-270/270-285°), terwijl het om 01:00 (257°) daar nog net pal aanlandig is. Vanaf ~07:00 is het bij IJmuiden dus overtuigend **Optimaal** (wind 18-24 kts, golf ruim boven 1,1m/5s).
- Beste venster: geen bruikbaar venster bij het open strand; **IJmuiden vanaf ~07:00 tot in de avond** is de kans.
- 🌊 Piervoorkeur: windrichting (257-296°) valt grotendeels in de **neutrale zone (250-280°)** tussen de twee pierassen — geen duidelijk Noord/Zuidpier-voordeel tijdens de Slecht-periode bij het open strand/Wijk aan Zee.
- Bronnen: Windfinder, Soarcast en windwaarnemingen's eigen vsp zijn het eens over de WNW-richting (262-296° door de dag) en liggen qua gemiddelde wind dicht bij elkaar (18-25 kts); Windfinder voorspelt flink hogere gusts (tot 35,6 kts) dan windwaarnemingen (tot 32,1 kts) en Soarcast (tot 33,8 kts), en de realitycheck vanochtend bevestigt dat de gust in de praktijk eerder aan de lage kant uitvalt → **richting en gemiddelde wind eens, gust-voorspelling (vooral Windfinder) loopt aan de hoge kant**.

### Maandag — Slecht (branding tot 12:00), Optimaal vanaf 18:00
- 00:00-11:00: richting **pal aanlandig** (WNW/W, **261-273°**), wind **19-23 kts gem., gust 26-29 kts**, golf **1,7-1,82m / 6,5-7,4s** — **Slecht (branding)** ondanks prima wind.
- 12:00-17:00: richting draait naar **licht aanlandig** (WZW, **243-257°**), wind **21-23 kts**, golf nog **1,68-1,72m / 6,4-6,6s** — grensgeval tussen **Optimaal en Goed(a)**: wind en golf zitten al op Optimaal-niveau, de richting is nog niet side-shore.
- 18:00-24:00: richting draait door naar **side-shore** (ZW/WZW, **226-241°**), wind **18,5-21,6 kts**, golf **1,31-1,68m / 6,2-6,5s** — duidelijk **Optimaal**.
- Beste venster: **vanaf 18:00** (loopt vermoedelijk door in de nacht naar dinsdag).
- 🌊 Piervoorkeur: tijdens de Slecht-periode (00:00-11:00, 261-273°) **neutrale pierzone (250-280°)** — geen voordeel. Bij 12:00-17:00 (243-257°) schuift dit grotendeels de **Wijk aan Zee-zone (170-250°)** in, dus daar iets rustiger. Vanaf 18:00 is de richting side-shore — pier-logica dan niet meer relevant.
- Getij (Windfinder): laagwater ~03:00 (0,4m), hoogwater ~07:00-08:00 (1,9m), laagwater ~15:00 (0,1m), hoogwater ~20:00 (2,2m) — bij vloed is de shorebreak tijdens de Slecht-uren overal zwaarder.
- Bronnen: Windfinder, Soarcast en windwaarnemingen's eigen vsp zijn het eens over de richting (W/WZW, 226-273° door de dag) en liggen dicht bij elkaar qua wind (19-23 kts gem.) → **richting en wind grotendeels eens**.

### Dinsdag — Optimaal (vrijwel hele dag, side-shore bij open strand)
- 00:00-04:00: richting **side-shore** (ZW, **216-235°**), wind **20-25 kts gem., gust 26-32 kts**, golf **1,75-1,9m / 6,6-7s** — **Optimaal**.
- 05:00-10:00: wind loopt fors op naar **21-26,5 kts gem., gust 33-42 kts** (windkracht 7-8!), richting blijft side-shore (**216-223°**), golf **1,7-1,94m / 7,2-7,3s** — zeer krachtig **Optimaal**, maar alleen voor gevorderden. ⚠️ Bij deze gustkracht (uit ZW) sluit de Reddingsbrigade IJmuiden waarschijnlijk de pieren voor wandelaars.
- 11:00-16:00: wind zakt terug naar **11-18 kts**, richting blijft side-shore (**226-259°**), golf **1,32-1,63m / 6,3-7,1s** — rustiger, toegankelijker **Optimaal/grensgeval Goed**.
- 17:00-19:00: wind trekt weer aan (**16,5-18,7 kts**), richting side-shore (**259-260°**), golf **1,31-1,34m / 6,2-6,4s** — **Optimaal**.
- Beste venster: **11:00-19:00** voor de meeste wingfoilers (toegankelijker); **05:00-10:00** is het krachtigste venster maar alleen voor gevorderden.
- ⚠️ Expliciete uitzondering: bij **IJmuiden zelf** (eigen hoek 150°/330°) valt deze richting (216-260°) wél binnen IJmuiden's **eigen aanlandig-zone (210-270°)** — dus lokaal bij de IJmuiden-pier is het, ondanks de goede open-strand-condities, toch branding. Omdat Wijk aan Zee's eigen hoek hier meestal nog side-shore is en de golf ruim boven 0,8m zit, is de Noord/Zuidpier-vergelijking relevant: de windrichting (216-250°) valt in de **Wijk aan Zee-gunstige zone (170-250°)** → **Wijk aan Zee (Noordpier)** is de rustigere kant als je toch dicht bij de havenmond wilt rijden; kies anders voor het open strand en vermijd IJmuiden's directe pierzone.
- Getij (Windfinder): laagwater ~04:00-05:00 (0,4m), hoogwater ~08:00 (1,8m), laagwater ~16:00 (0,1m), hoogwater (geschat) ~20:00-21:00.
- Bronnen: Windfinder, Soarcast (via directe API) en windwaarnemingen's eigen vsp zijn het volledig eens over de side-shore-richting (216-230°) en de extreme gust 's ochtends (Windfinder tot 38,7 kts, Soarcast tot 42,2 kts, windwaarnemingen tot 41,3 kts) → **richting en wind (incl. de uitzonderlijke gustpiek) eens tussen alle drie bronnen**.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit.

- **Vrijdag 1 januari (nieuwjaarsdag):** Ochtend/vroege middag (01:00-13:00) pal/licht aanlandig (248-261°) met golf **1,73-1,86m / 7-7,3s** → **Slecht (branding)**. Vanaf 16:00 draait de richting naar side-shore/aflandig (167-239°), maar de wind schiet tegelijk omhoog naar **23-31,7 kts gem. met extreme gusts (42-44 kts, windkracht 7-8)** — qua richting Optimaal, maar zeer zwaar en alleen voor gevorderden. **Kans: hoog maar extreem.**
- **Zaterdag 2 januari:** Vrijwel de hele dag pal/licht aanlandig (281-334°) → **Slecht (branding)**, en 's nachts/vroege ochtend bovendien stormachtig (wind tot **40 kts gem., gust 51,7 kts** om 01:00) — code-oranje-achtige omstandigheden, sowieso niet rijden. **Kans: laag.**
- **Zondag 3 januari:** Aanhoudend pal/licht aanlandig (274-331°) de hele dag, golf fors en lang (**2,0-2,16m / 7,6-8,6s**) → **Slecht (branding)** de hele dag. **Kans: laag.**
- **Maandag 4 januari:** Wind zwak tot matig (**8,8-13 kts**), richting wisselt van aanlandig (317°) via side-shore naar aflandig (108-127° rond de avond). Rond 13:00-19:00 (richting niet pal aanlandig, wind <15 kts/gust <19 kts, golf nog altijd >1,1m/≥5s) grensgeval **Goed(b)**. **Kans: laag-gemiddeld**, geen uitgesproken venster.
- **Dinsdag 5 januari:** Wind zwak (**6,7-13,1 kts**) de hele dag, richting grotendeels aflandig/side-shore — **Matig/Slecht door windzwakte**, pas laat (22:00, 17,2 kts/357°) een korte opleving. **Kans: laag.**
- **Woensdag 6 januari:** Richting side-shore de hele dag (**329-342°**, net onder/op de licht-aanlandig-grens), wind gestaag **17-20,5 kts gem., gust 21,6-25,6 kts**, golf **1,28-1,41m / 6,8-7,7s** — **Optimaal**, en in tegenstelling tot de stormdagen eerder in deze outlook-week juist goed behapbaar (geen extreme pieken). **Kans: hoog.**

**Beste dag: woensdag 6 januari** — kans hoog, consistent Optimaal de hele dag en veel toegankelijker dan de extremere/stormachtige dagen ervoor in de outlook.
⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
