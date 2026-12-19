# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_19-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder rechtstreeks via de ingebedde JSON-datablokken op de forecast-pagina gehaald (het `fcData`-blok voor zaterdag+zondag en het `fcSectionData`-blok voor maandag t/m de volgende zondag) — dit gaf in één keer 3-uurs data incl. golf/getij voor de volledige 72-uursperiode én dag 4-9, dus de losse Superforecast-pagina was niet nodig. Soarcast: het `/sc/scapi.php?table=mv_forecast_location_markers`-endpoint (met Referer-header) gaf uur-data voor station 133 (IJmond) van nu t/m maandag 15:00. windwaarnemingen.nl: `database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min-actuals t/m 06:10 + eigen uur-vsp) en `database/vsp_mrg_wstats.php?st=IJmuiden2` (eigen vsp t/m maandag 15:00) rechtstreeks opgehaald.

**Opvallende ommekeer t.o.v. de afgelopen dagen: ditmaal zijn het Windfinder ÉN Soarcast die het voor vandaag met elkaar eens zijn over een stevig scenario, terwijl windwaarnemingen.nl als enige een veel zwakker scenario voorspelt — en de actuals van vanochtend (04:00-06:10) bevestigen tot dusver juist windwaarnemingen's lagere scenario, niet het hogere Windfinder+Soarcast-scenario.** Dat is het spiegelbeeld van het patroon van de afgelopen dagen, waarin juist windwaarnemingen+Soarcast de zwakke kant bevestigden tegenover een geïsoleerde Windfinder. Het Windfinder+Soarcast-scenario (met een piek van 20-23kts/gust tot 35kts rond 08:00-13:00) is dus nog niet weerlegd — het venster waarin het zou moeten verschijnen begint pas na 06:10 — maar voorlopig is het onbevestigd. Verder vooruit is er een forse herschikking: **woensdag 23 december** (gisteren nog de beste-kans-dag met een stevig avondvenster) is in deze run fors neerwaarts bijgesteld, terwijl **donderdag 24 december** nu met een breed Goed(a)-grensgeval-venster (10:00-19:00) de nieuwe beste-kans-dag is.

---

## ⚡ Snel overzicht
- **Zaterdag:** **Slecht** (bevestigd zwak scenario) — ⚠️ Windfinder+Soarcast zien onbevestigd een Goed(a)-grensgeval 07:00-16:00
- **Zondag:** **Slecht** — geen venster (zelfde voorbehoud als zaterdag voor het vroege ochtendvenster)
- **Maandag:** **Slecht** — geen venster
- **Beste dag in de 7 dagen erna:** donderdag 24 december (Goed(a)-grensgeval met Optimaal, 10:00-19:00)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen, 04:00-06:10): wind **6,6-7,8kts gem., gust 9,2-12,1kts**, richting **ZZO (152-165°)**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's **eigen** vsp (04:00-06:00: 163-173°, 7,7kts, gust 11,2-11,7kts) lag hier vrijwel bovenop. Windfinder voorspelde voor dezelfde uren **15,5-18,7kts, gust 22,2-28,6kts** (163-174°) en Soarcast **17,8-17,9kts, gust 22,2-23,5kts** (161-171°) — beide fors hoger, en dat scenario is tot nu toe niet uitgekomen.
- Conclusie: windwaarnemingen **klopt vrijwel exact (conform)**; Windfinder ÉN Soarcast lopen beide fors **VOOR** op hun eigen (veel hogere, onderling overeenstemmende) voorspelling. Rest-van-de-dag inschatting: **bijgesteld** — het zwakke, door de actuals bevestigde windwaarnemingen-scenario wordt leidend genomen voor de rest van vandaag, en gezien hetzelfde patroon zich voor zondag/maandag herhaalt ook voor die dagen. Het stevige Windfinder+Soarcast-scenario (vooral de piek 08:00-13:00) is daarmee **niet weerlegd maar wel onbevestigd** en wordt als expliciet voorbehoud vermeld — bijzonder, omdat het deze keer niet Windfinder alleen is dat afwijkt, maar Windfinder én Soarcast die samen tegenover een geïsoleerde windwaarnemingen staan (het omgekeerde van het gebruikelijke patroon deze week).

---

## 📅 Komende 72 uur

### Zaterdag — Slecht
- Wind (windwaarnemingen eigen vsp, bevestigd door de actuals van vanochtend): de hele dag zwak, **4,5-9,7kts gem., gust 8,1-15,0kts**, richting **ZZO/ZUID/ZO (144-187°)**, side-shore/licht aflandig. Ruim binnen de Slecht-drempel (gust <16 én gem <14) vrijwel de hele dag; rond het middaguur (10:00-12:00) nog het sterkst (9,6-9,7kts/14,8-15,0kts gust), maar niet genoeg voor een venster.
- Beste venster: geen (op het bevestigde scenario).
- Golven (Windfinder): 0,75-0,94m / 6,2-6,7s — net onder de 1,1m-drempel.
- ⚠️ Windfinder (**9,4-20,4kts gem., gust 18,4-34,8kts(!)**, 153-188°) én Soarcast (**11,6-22,8kts gem., gust 17,4-30,2kts**, 144-186°) zien voor vandaag onderling overeenstemmend een veel steviger scenario, met een piek rond 08:00-13:00 (20-23kts gem., gust 27-35kts) die een **Goed(a)-grensgeval** (side-shore/licht aflandig, golf net onder 1,1m) zou opleveren. Dit scenario is voor de uren tot 06:10 nog niet bevestigd door de actuals (zie Realitycheck) — het venster waarin het zou moeten verschijnen (vanaf 07:00) is nog niet getest.
- 🌊 Piervoorkeur: niet van toepassing — richting staat side-shore/licht aflandig, niet aanlandig.
- Getij (Windfinder): laagwater ~07:00 (0,53m), hoogwater ~10:00 (1,70m), laagwater ~19:00 (0,30m).
- Bronnen: windwaarnemingen bevestigd door de actuals → leidend; Windfinder en Soarcast samen fors hoger, onbevestigd.

### Zondag — Slecht
- Wind (windwaarnemingen eigen vsp): zwak en afnemend, **1,1-6,8kts gem., gust 2,0-10,3kts**, richting **ZO/ZZO (130-155°)**, draaiend naar west in de avond (204-251°) bij nog lagere kracht. Ruim binnen de Slecht-drempel de hele dag.
- Beste venster: geen (op het bevestigde scenario).
- Golven (Windfinder): 0,20-0,71m / 5,4-6,2s — golfhoogte neemt in de loop van de dag verder af.
- ⚠️ Windfinder (**1,2-13,6kts gem., gust 1,7-24,8kts**, 127-160°) en Soarcast (**2,6-16,7kts gem., gust 3,3-21,5kts**, 129-158°) zien 's ochtends vroeg (01:00-07:00) nog een **Goed(a)-grensgeval** (side-shore/licht aflandig, golf <1,1m) met gem. 13-17kts en gust tot 21-25kts — hetzelfde type scenario als vandaag, en daarom met hetzelfde voorbehoud: onbevestigd, en gezien het zwakke scenario vandaag al bevestigd is, wordt dit niet als waarschijnlijk beschouwd.
- 🌊 Piervoorkeur: niet van toepassing — golfhoogte blijft onder de 0,8m-drempel, ook als de richting 's avonds richting aanlandig draait.
- Getij (Windfinder): hoogwater ~01:00 (1,98m), laagwater ~07:00 (0,50m), hoogwater ~13:00 (1,79m), laagwater ~19:00 (0,29m).
- Bronnen: windwaarnemingen leidend (zelfde patroon als vandaag); Windfinder en Soarcast samen hoger (vooral vroege ochtend), onbevestigd.

### Maandag — Slecht
- Wind (alle drie bronnen eens over "zwak", onderling iets uiteenlopend): windwaarnemingen **2,4-6,3kts gem., gust 4,1-8,6kts** (t/m 15:00 beschikbaar); Windfinder **4,0-11,1kts gem., gust 4,1-19,2kts**; Soarcast **4,9-13,7kts gem., gust 10,3-17,2kts** (t/m 15:00 beschikbaar). Richting draait van noord/noordwest 's nachts (300-352°) via west (254-293°) naar zuidwest aan het einde van de middag (234-260°), 's avonds weer terug naar zuid-zuidoost (163-167°). Gem. blijft bij alle drie bronnen ruim onder de 14kts-ondergrens voor een bruikbaar venster.
- Beste venster: geen — zelfs het hoogste scenario (Windfinder/Soarcast, vroege middag) komt niet boven ~11-14kts gem. uit.
- Golven (Windfinder): 0,20-0,95m / 7,0-8,6s — periode ruim voldoende, maar golfhoogte blijft onder de 1,1m-drempel.
- 🌊 Piervoorkeur: niet van toepassing — richting staat rond 07:00-13:00 wel (licht) aanlandig voor Zandvoort/IJmuiden en golf nadert dan kortstondig 0,8-0,9m, maar de wind is op dat moment met 4-6kts zo zwak dat een piervoordeel irrelevant is.
- Getij (Windfinder): hoogwater ~01:00 (2,03m), laagwater ~10:00 (0,45m), hoogwater ~13:00 (1,91m).
- Bronnen: windwaarnemingen duidelijk laagst, Windfinder/Soarcast iets hoger maar ook niet in de buurt van een venster → alle drie eens over "geen sessie".

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit.

- **Dinsdag 22 december:** zwak en sterk wisselend van richting (136-317°, draaiend via zuid, west naar noordwest), **3,9-10,6kts gem., gust 4,9-18,1kts**. Golf 0,78-0,87m/6,0-6,6s — onder de drempel. **Kans: laag.**
- **Woensdag 23 december — fors neerwaarts bijgesteld t.o.v. gisteren:** gisteren nog gezien als de beste-kans-dag met een stevig avondvenster (17,3kts gem./27,4kts gust 19:00-22:00); **in deze run is dat venster grotendeels verdwenen** — **6,9-12,0kts gem., gust 9,1-19,7kts**, richting overwegend west/noordwest (209-312°, bij Zandvoort rond 01:00-10:00 zelfs pal aanlandig), golf 0,78-1,03m/6,2-7,2s. Gem. komt nergens boven de 14kts-drempel. **Kans: laag** — scherp voorbeeld van hoe sterk dag+4-voorspellingen nog kunnen kantelen.
- **Donderdag 24 december — nieuwe beste-kans-dag:** **12,7-14,9kts gem., gust 21,4-25,2kts**, richting stabiel zuidwest/zuid-zuidwest (198-219°, side-shore). Golf 1,04-1,09m/6,2-7,1s — net aan of net onder de 1,1m-drempel. Venster ca. **10:00-19:00** is daarmee een **Goed(a)-grensgeval met Optimaal**. **Kans: gemiddeld.**
- **Vrijdag 25 december (eerste kerstdag):** **9,9-13,6kts gem., maar ongewoon gustig: gust 15,4-24,8kts** vrijwel de hele dag (gust vaak >20kts terwijl het gemiddelde onder de 14kts blijft) — minder voorspelbaar dan de gemiddelde waarde doet vermoeden. Richting zuidwest (203-225°, side-shore). Golf 0,69-1,04m/5,7-6,5s, net onder de drempel. **Kans: laag**, met gustrisico als extra kanttekening.
- **Zaterdag 26 december (tweede kerstdag):** zwak, **8,6-10,9kts gem., gust 13,0-19,3kts**, richting zuid-zuidwest (192-218°). Golf 0,68-0,76m — ruim onder de drempel. **Kans: laag.**
- **Zondag 27 december:** overdag zwak en sterk draaiend van richting (353° nacht/ochtend → 328° → 265° → 251°, mogelijk een frontpassage), **3,5-9,9kts gem.** — geen venster. 's Avonds (rond 22:00) bouwt het iets op: **12,6kts gem., gust 17,4kts**, richting 251° (licht aanlandig voor Zandvoort) met golf opgelopen tot **1,12m/7,4s** — dat tikt net een **Goed(b)-grensgeval** aan. Bij deze richting (250-280°) liggen Noordpier en Zuidpier qua piervoordeel in elkaars verlengde — geen duidelijk piervoordeel voor IJmuiden of Wijk aan Zee. **Kans: laag-tot-gemiddeld**, uitsluitend voor het late avondvenster.

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, met name **woensdag 23 december** (fors neerwaarts bijgesteld t.o.v. gisteren) en **donderdag 24 december** (nieuwe beste-kans-dag, nog niet door een tweede bron te bevestigen).

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
