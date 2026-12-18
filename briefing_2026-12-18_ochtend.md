# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_18-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder rechtstreeks via de ingebedde JSON-datablokken op de forecast-pagina gehaald (`fcData`-blok voor vrijdag+zaterdag, `fcSectionData`-blok voor zondag t/m de volgende zondag) — dit gaf in één keer 3-uurs data incl. golf/getij voor de volledige 72-uursperiode én dag 4-9. Soarcast: het directe `/sc/plotPerLocAndUnitReact.php`-endpoint gaf zonder geldige Referer-header een lege/foutmelding-respons; in plaats daarvan is het onderliggende kaart-endpoint `/sc/scapi.php?table=mv_forecast_location_markers` gebruikt (met Referer-header) en gefilterd op `location_id=133` (IJmond/KNMI) — dit gaf uur-data t/m zondag 15:00. windwaarnemingen.nl: `database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min-actuals t/m 06:10 + eigen uur-vsp) en `database/vsp_mrg_wstats.php?st=IJmuiden2` (eigen vsp t/m zondag 15:00) rechtstreeks opgehaald.

**Inhoudelijk: een grote ommekeer t.o.v. de voorgaande dagen — ditmaal zijn het Soarcast én windwaarnemingen.nl die een zwak scenario zien, bevestigd door de actuals van vanochtend, terwijl Windfinder als enige een fors steviger, tot dusver onbevestigd scenario voorspelt.** De actuals van vanochtend vroeg (04:00-06:10) kwamen nagenoeg exact overeen met zowel windwaarnemingen's eigen voorspelling als met Soarcast's curve (beide ~5-7kts/8-9kts gust), terwijl Windfinder voor diezelfde uren 2-3x zoveel wind voorspelde (12-13kts/20-25kts gust) — dat scenario is niet uitgekomen. Omdat dit patroon (2 van de 3 bronnen eens, laag) zich ook voor zaterdag en zondag herhaalt, wordt het zwakke scenario voor de hele 72-uursperiode leidend genomen: vrijdag, zaterdag én zondag worden hierdoor **Slecht** (geen bruikbaar venster), met Windfinder's veel stevigere alternatieve scenario's expliciet als onbevestigd voorbehoud per dag. Verder vooruit is **dinsdag 22 december** — gisteren nog de beste kans — in deze run juist fors verzwakt, terwijl **woensdag 23 december** van bijna windstil naar een stevig (maar zeer gustig) avondvenster is omgeslagen: een scherp voorbeeld van hoe weinig stabiel dag+5-voorspellingen zijn.

---

## ⚡ Snel overzicht
- **Vrijdag:** **Slecht** — geen venster
- **Zaterdag:** **Slecht** — geen venster
- **Zondag:** **Slecht** — geen venster
- **Beste dag in de 7 dagen erna:** woensdag 23 december (grensgeval Goed(a), zeer onzeker — zie outlook)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen, 04:00-06:10): wind **4,0-6,5kts gem., gust 6,4-9,4kts**, richting **ZO/ZZO (131-153°)**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's **eigen** vsp (04:00-06:00: 146-153°, 5,7-6,1kts, gust 9,0-9,1kts) en Soarcast's modelcurve (04:00-06:00: 134-152°, 6,7-7,3kts, gust 8,5-9,4kts) lagen beide zeer dicht bij de actuals. Windfinder (GFS) voorspelde voor dezelfde uren een fors steviger beeld (01:00-07:00: 152-159°, 11,8-13,4kts, gust 20,2-25,0kts) dat niet is uitgekomen.
- Conclusie: windwaarnemingen en Soarcast **kloppen vrijwel exact (conform)**, Windfinder loopt daarentegen fors **ACHTER** op zijn eigen (veel hogere) voorspelling. Rest-van-de-dag inschatting: **bijgesteld** — het zwakke, nu dubbel bevestigde scenario (windwaarnemingen + Soarcast) wordt voor de rest van vandaag én voor zaterdag/zondag leidend genomen i.p.v. Windfinder's stevigere, tot nu toe onbevestigde scenario — met als gevolg een forse neerwaartse bijstelling t.o.v. de losse dagclassificaties die uit Windfinder alleen zouden volgen.

---

## 📅 Komende 72 uur

### Vrijdag — Slecht
- Wind (windwaarnemingen eigen vsp + Soarcast, bevestigd door de actuals van vanochtend): de hele dag zwak, **4,0-8,5kts gem., gust 6,4-11,4kts**, richting **ZO/ZZO/ZUID (131-188°)**, side-shore. Ruim binnen de Slecht-drempel (gust <16 én gem. <14) de volledige dag.
- Beste venster: geen.
- Golven (Windfinder): 0,51-0,92m / 5,2-6,7s — met voldoende wind was dit richting een Optimaal-grensgeval gegaan, maar de wind blijft te zwak om dat te benutten.
- ⚠️ Windfinder (GFS) ziet een veel steviger, side-shore scenario (**11,8-15,9kts gem., gust 20,2-27,5kts**, richting 150-187°) dat voor de vroege uren van vanochtend al is weerlegd door de actuals — dit scenario wordt niet als leidend genomen voor de rest van de dag.
- 🌊 Piervoorkeur: niet van toepassing — richting staat de hele dag side-shore, niet aanlandig.
- Bronnen: windwaarnemingen en Soarcast eens (zwak, bevestigd door de actuals) → leidend; Windfinder fors hoger, weerlegd.

### Zaterdag — Slecht
- Wind (windwaarnemingen eigen vsp + Soarcast): zwak de hele dag, **4,6-11,0kts gem., gust 8,5-14,4kts**, richting **ZO/ZZO/ZUID (127-188°)**, side-shore.
- Beste venster: geen.
- Golven (Windfinder): 0,71-0,96m / 6,3-7,0s.
- ⚠️ Windfinder ziet een zeer stevig, mogelijk stormachtig scenario (**12,4-20,9kts gem., gust tot 34,8kts(!)** rond 10:00, richting 152-196°) dat — als het alsnog uitkomt — een breed Optimaal-venster zou opleveren, maar dit wijkt extreem af van de twee andere bronnen en is tot dusver niet bevestigd (zelfde patroon als vandaag).
- 🌊 Piervoorkeur: niet van toepassing — richting side-shore, niet aanlandig.
- Bronnen: windwaarnemingen en Soarcast eens (zwak) → leidend; Windfinder extreem hoger, onbevestigd.

### Zondag — Slecht
- Wind (windwaarnemingen eigen vsp + Soarcast, beide t/m 15:00 beschikbaar): zwak en verder afnemend, **2,9-7,7kts gem., gust 4,6-10,2kts**, richting **ZO (127-149°)**, grens side-shore/licht aflandig. Voor de avonduren (na 15:00) ontbreekt een cross-check — zie Windfinder-voorbehoud.
- Beste venster: geen.
- Golven (Windfinder): 0,15-0,65m / 5,4-7,5s — golfhoogte valt in de loop van de dag ook grotendeels weg.
- ⚠️ Windfinder ziet 's ochtends nog een matig-sterk scenario (**12,5-15,7kts gem., gust 21,0-26,5kts**, 01:00-10:00, richting 141-150° side-shore) dat in de loop van de dag wegvalt naar vrijwel windstil (16:00-22:00: 3,2-6,9kts) en waarbij de richting draait naar (licht) aflandig (94-125°). Ook dit scenario is onbevestigd, en voor de avond ontbreekt zelfs de Soarcast/windwaarnemingen-tegencheck.
- 🌊 Piervoorkeur: niet van toepassing — richting draait richting aflandig, niet aanlandig.
- Getij (Windfinder): laagwater ~07:52 (0,50m) en ~20:07 (0,29m), hoogwater ~12:09 (1,79m, na een hoogwater van 1,98m rond 23:39 de nacht ervoor).
- Bronnen: windwaarnemingen en Soarcast eens (zwak, t/m 15:00) → leidend; Windfinder hoger (vooral ochtend), onbevestigd en voor de avond zonder tegencheck.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit. Geen cross-check met Soarcast/windwaarnemingen mogelijk, dus gegeven de forse divergentie deze week voor dag 1-3 is voorzichtigheid dubbel op zijn plaats.

- **Maandag 21 december:** wind zwak en wisselend van richting (ONO 85° 's nachts, draaiend via ZZO/zuid 160-209°), **2,6-6,7kts gem., gust 2,8-10,7kts**. Golf laag (0,15-0,81m). **Kans: laag.**
- **Dinsdag 22 december — fors verzwakt t.o.v. gisteren:** gisteren nog de beste-kans-dag van het blok (breed Optimaal-venster, 16-18kts); **vandaag is dat vrijwel helemaal verdwenen** — wind blijft de hele dag zwak, **4,9-7,4kts gem., gust 7,0-12,7kts**, richting ZZO/zuid (169-230°). Golf 0,88-1,1m (nadert de drempel, maar wind ruim onvoldoende). **Kans: laag** — forse neerwaartse bijstelling.
- **Woensdag 23 december — grote opwaartse bijstelling t.o.v. gisteren:** gisteren zag Windfinder deze dag nog als bijna windstil (NNO, 5-7kts); **vandaag bouwt de wind juist gestaag op** van zwak/variabel 's ochtends (NNW/west, 5,8-9,5kts) naar **17,3-17,4kts gem., gust 27,4-27,8kts** 's avonds (19:00-22:00), met de richting gedraaid naar licht aanlandig (224-244°, WZW/ZW). Golf 0,72-1,01m / 5,9-6,7s. Het avondvenster (19:00-22:00) is een **Goed(a)-grensgeval** (licht aanlandig, golf net onder 1,1m) maar met pittige, extreme gust. **Kans: laag-tot-gemiddeld** — scherp voorbeeld van hoe sterk dag+5-voorspellingen nog kunnen kantelen (van windstil naar dit, binnen één etmaal).
- **Donderdag 24 december:** sterke start rond 01:00 (**18,6kts/gust 29,5kts**, licht aanlandig 252°) — technisch een Goed(a)-grensgeval, maar op een onpraktisch tijdstip met extreme gust. Overdag (07:00-16:00) draait de richting naar **pal aanlandig** (266-283°, WNW) bij afnemende kracht (10,7-13,2kts, gust 18-22kts) — ongunstig voor het open strand; golf (0,69-0,74m) blijft net onder de 0,8m-pierdrempel, dus geen uitgesproken IJmuiden-voordeel. 's Avonds valt de wind verder weg. **Kans: laag** (het enige kansrijke venster valt midden in de nacht).
- **Vrijdag 25 december (eerste kerstdag):** vrijwel windstil de hele dag, **3,0-5,4kts gem., gust 3,1-5,5kts**. **Kans: laag.**
- **Zaterdag 26 december (tweede kerstdag):** zwak tot licht oplopend richting de avond, **2,9-8,5kts gem., gust 2,9-16,3kts**, richting ZO/licht aflandig (125-152°). **Kans: laag.**

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, met name **woensdag 23 december** (binnen één etmaal van windstil naar een stevig avondvenster gekanteld) en **dinsdag 22 december** (van beste-kans-dag naar zwak).

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
