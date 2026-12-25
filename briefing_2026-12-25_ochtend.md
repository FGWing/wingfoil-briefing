# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_25-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder is deze run rechtstreeks via de ingebedde JSON-datablokken op de forecast-pagina gehaald (één enkele paginahaal leverde 3-uurs data voor de volledige periode van vandaag t/m 3 januari, dus zowel de 72 uur als de outlook dag 4-9 in één keer, inclusief golfdata en getij). Soarcast: via de onderliggende `scapi.php`-tabel (`mv_forecast_location_markers`, station IJmond/133, Referer-header vereist) kregen we uurdata voor wind/gust/richting van nu tot 27 december 15:00 — de grens van het Harmonie-model-bereik. windwaarnemingen.nl: de `vsp_vdg_wstats.php`/`vsp_mrg_wstats.php`-endpoints (station IJmuiden, suffix "1"=vandaag/"2"=morgen+overmorgen) gaven de 10-minuten-actuals van vandaag (tot 06:20) plus de eigen uur-vsp voor vandaag t/m 27 december.

**Vandaag (vrijdag, eerste kerstdag) is een degelijke grensgeval-dag: stevige, stabiele wind (12,5-13,7 kts, pittige gusts 23-27 kts) met golf die de hele dag net rond de Optimaal-drempel hangt (1,0-1,3m) — de richting draait van licht aanlandig 's ochtends naar side-shore in de middag/avond, en Wijk aan Zee is de hele dag de veiligere keuze dankzij de Noordpier.** De realitycheck van vanochtend laat zien dat de gemiddelde wind ongeveer klopt, maar dat de gust bij alle drie de bronnen flink wordt overschat. Zaterdag (tweede kerstdag) is de opsteker van de komende 72 uur: een opbouwende side-shore dag die vanaf 16:00 stevig Optimaal wordt. Zondag valt terug naar overwegend Slecht door pal-aanlandige wind met hoge golf, met alleen aan het einde van de avond een kort Optimaal-moment. Verderop in de outlook springt **dinsdag 29 december** er opnieuw uit als de beste dag — dezelfde conclusie als gisteravond, en dat nu over twee opeenvolgende modelruns heen, wat het vertrouwen in die dag wat vergroot.

---

## ⚡ Snel overzicht
- **Vrijdag (vandaag):** **Goed** (grensgeval met Optimaal, 10:00-16:00) — stevige stabiele wind, golf net onder de drempel
- **Zaterdag:** **Optimaal** (16:00-22:00) — opbouwende side-shore dag
- **Zondag:** **Slecht** (branding, met kort Optimaal-moment 22:00)
- **Beste dag in de 7 dagen erna:** dinsdag 29 december (lang en stevig Optimaal-blok, side-shore)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 04:00-06:00): wind **14,0-15,1 kts gem.**, gust **15,6-16,4 kts**, richting **ZW (218-222°)**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's eigen vsp **14,0-14,6 kts gem., gust 19,4-20,2 kts**; Windfinder (04:00/07:00) **12,7-12,8 kts gem., gust 23,3-23,5 kts**; Soarcast (04:00/06:00) **16,4-17,0 kts gem., gust 20,8-21,1 kts**.
- Conclusie: de gemiddelde wind **klopt ongeveer** (tussen Windfinder en windwaarnemingen's eigen vsp in, iets onder Soarcast), maar de **gust loopt bij alle drie bronnen duidelijk ACHTER** — in werkelijkheid amper boven het gemiddelde (gustfactor ~1,1 i.p.v. de voorspelde ~1,5-1,6). Rest-van-de-dag inschatting: **licht bijgesteld** — de gemiddelde wind blijft waarschijnlijk betrouwbaar, maar reken niet op de stevige pieken (bv. 27 kts om 16:00) die Windfinder voor vanmiddag laat zien; met name de verwachte gust-pieken verdienen een korrel zout.

---

## 📅 Komende 72 uur

### Vrijdag (vandaag) — Goed (grensgeval met Optimaal)
- Ochtend (bevestigd door realitycheck, iets lager getempo dan voorspeld qua gust): wind **12,5-12,9 kts gem., gust 22,7-24,0 kts**, richting **licht aanlandig (248-252°)**, golf **1,09-1,34m / 5,5-6,2s** — ruim boven de golfdrempel, maar de richting is net niet side-shore/aflandig genoeg voor een nette Optimaal-classificatie.
- Middag/avond: richting draait geleidelijk naar **side-shore (231-238°)**, wind blijft stabiel **12,5-13,7 kts gem., gust 24,7-27,2 kts**, golf zakt licht naar **0,92-1,05m / 5,3-5,4s** — net onder de 1,1m-drempel, dus hier is het juist de golf die een harde Optimaal-classificatie net mist.
- Per saldo: de hele dag een grensgeval tussen Goed(a) en Optimaal — nooit een harde misser op wind, richting óf golf, maar nooit alle drie tegelijk precies goed.
- Beste venster: **10:00-16:00** (daglicht) — stevige wind met pittige gusts (tot 27 kts om 16:00) en golf die 's ochtends nog het dichtst bij de drempel zit.
- 🌊 Piervoorkeur: **Wijk aan Zee (Noordpier)** de hele dag — de wind komt recht uit het zuidwesten (231-252°), wat bij IJmuiden's eigen pierzone-hoek (aanlandig ≈240°) vrijwel pal aanlandig is, terwijl de Noordpier bij Wijk aan Zee deze hoek juist goed blokkeert.
- Getij (Windfinder): laagwater ~00:14 (0,3m), hoogwater ~04:10 (2,0m), laagwater ~12:09 (0,3m), hoogwater ~16:25 (2,3m).
- Bronnen: Windfinder en windwaarnemingen's eigen vsp zijn het eens over de richting (licht aanlandig/side-shore, ZW); Soarcast ziet een duidelijk hogere gemiddelde wind (13-20 kts, vooral 's nachts/vroege ochtend fors hoger) bij vergelijkbare richting → **richting eens, gemiddelde wind wijkt af** (bevestigd door de realitycheck, die dichter bij windwaarnemingen/Windfinder uitkomt dan bij Soarcast).

### Zaterdag (tweede kerstdag) — Optimaal
- Ochtend/middag: opbouwend, side-shore (**204-221°**), wind **12,6-18,3 kts gem., gust 21,9-30,8 kts**, golf nog net onder de drempel (**0,90-1,06m / 5,1-5,6s**) — grensgeval Goed(b)/Optimaal, steeds dichter bij de drempel naarmate de dag vordert.
- Vanaf 16:00: golf komt stevig boven de drempel (**1,15-1,51m / 6,0-7,0s**), wind blijft stabiel **18,4-19,5 kts gem., gust 31,7-34,0 kts**, richting blijft side-shore (**196-202°**) — overtuigend **Optimaal**.
- Beste venster: **16:00-22:00** — de krachtigste en meest volledige Optimaal-periode van de komende 72 uur.
- 🌊 Piervoorkeur: **Wijk aan Zee (Noordpier)** — de wind valt de hele dag in de 170-250°-band (zuid/zuidwest), vooral 's ochtends (211-221°) duidelijk gunstig voor de Noordpier; ook al is het bij Zandvoort/Wijk aan Zee zelf al side-shore, bij IJmuiden's eigen (rotere) pierhoek is dit nog grotendeels aanlandig.
- Getij (Windfinder): laagwater ~00:55 (0,4m), hoogwater ~04:59 (2,0m), laagwater ~12:53 (0,2m), hoogwater ~17:13 (2,3m).
- Bronnen: Windfinder en Soarcast zijn het eens over de richting (side-shore, zuid-zuidwest) en de opbouw door de dag, maar Soarcast ziet 's avonds (18:00-23:00) een aanzienlijk hogere gemiddelde wind (24-28 kts tegen Windfinders 18-19,5 kts) bij vergelijkbare gust → **richting eens, avond-gemiddelde wijkt fors af** (met voorbehoud lezen: als Soarcast gelijk heeft, kan het nog krachtiger worden dan hier beschreven).

### Zondag — Slecht (branding, met kort Optimaal-moment 22:00)
- Ochtend/middag (01:00-16:00): richting blijft vrijwel de hele tijd **pal aanlandig (267-301°)** met hoge golf (**1,47-1,68m / 6,6-7,0s**) — valt grotendeels in de **IJmuiden-gunstige band (280-360°)** tot ~07:00, daarna in de **neutrale pierzone (250-280°)** zonder voordeel voor beide pieren. Wind zakt geleidelijk van **25,1 naar 11,9 kts gem.** (gust 15,3-29,6 kts) — rond 16:00 valt de wind te zwak weg (Slecht door windzwakte, niet alleen branding).
- ⚠️ 's Nachts/vroege ochtend (01:00-04:00, WNW 283-301°, gust 27,3-29,6 kts): windkracht 6-grens uit het WNW — de Reddingsbrigade IJmuiden kan de pieren dan sluiten voor wandelaars.
- Avond: om **19:00** draait de wind naar **licht aanlandig (246°)**, zwakker (13,1 kts gem./18,2 kts gust) maar met prima golf (1,39m/6,6s) — grensgeval **Goed(b)**. Om **22:00** draait de richting door naar **side-shore (237°)** met weer meer wind (19,6 kts gem./27,0 kts gust) en golf 1,38m/6,3s — kort maar duidelijk **Optimaal**.
- Beste venster: **22:00** — het enige overtuigende moment van de dag, kort en laat.
- 🌊 Piervoorkeur: 's nachts/vroege ochtend (tot ~07:00) **IJmuiden (Zuidpier)**; overdag (10:00-16:00) neutrale zone, geen voordeel; 's avonds bij het Goed(b)-moment (19:00) weer **Wijk aan Zee (Noordpier)**.
- Getij (Windfinder): laagwater ~01:30-03:00 (circa 0,35-0,38m), hoogwater ~05:48 (2,0m), laagwater ~13:39 (0,1m), hoogwater ~18:03 (2,3m) — let op: bij hoogwater is de shorebreak overal zwaarder, ook aan de beschutte kant.
- Bronnen: Windfinder en Soarcast zijn het eens over de WNW/W-richting 's ochtends en de draai naar zuidwest/side-shore in de avond; Soarcast ziet door de dag heen vergelijkbare tot licht hogere pieken (gust tot 34,0 kts rond 02:00 bij Soarcast) → **grotendeels eens**, kleine spreiding in de gust-pieken.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit.

- **Maandag 28 december:** Vrijwel de hele dag **Slecht (branding)** door aanhoudend pal-aanlandige wind (266-297°) met hoge golf (1,55-1,74m). Alleen de eerste nachtelijke uren (01:00, side-shore 242°, 22,3 kts gem.) zijn **Optimaal**. **Kans: laag**, op een kort nachtelijk venster na.
- **Dinsdag 29 december:** ⚠️ **Opnieuw verreweg de beste dag van de outlook** (zelfde conclusie als gisteravond, nu over twee modelruns heen). 's Ochtends nog grensgeval licht aanlandig met hoge golf (18,1-18,3 kts, 1,75-1,81m), maar vanaf **13:00 tot 22:00** stevig en consequent **Optimaal**: wind **19,0-24,8 kts gem.**, gust **27,4-36,0 kts**, richting side-shore (**230-238°**), golf **1,74-1,85m / 6,8s** de hele periode ruim boven de drempel. Geen pierkwestie (nooit aanlandig). **Kans: hoog** — zet 'm in de agenda, al blijft dit op deze afstand onzeker.
- **Woensdag 30 december:** Wisselvallig — 's ochtends (01:00-10:00) nog een grensgeval licht aanlandig/side-shore met hoge golf maar matige wind (11,6-17,8 kts), daarna valt de wind vanaf 13:00 vrijwel helemaal weg (5,9-10,8 kts) — **Slecht** door windzwakte. **Kans: laag-tot-gemiddeld**, alleen in de vroege ochtend.
- **Donderdag 31 december (oudejaarsdag):** Overwegend **Slecht**, wisselend tussen te weinig wind (10,9-14,5 kts) en pal-aanlandige branding (255-317°, golf 1,55-1,85m). Geen bruikbaar venster van betekenis. **Kans: laag.**
- **Vrijdag 1 januari (nieuwjaarsdag):** Interessante maar zeer krachtige dag — vanaf **10:00 tot 22:00** grotendeels **Optimaal**, side-shore (202-257°), wind bouwt op van **21,1 naar 27,0 kts gem.**, gust tot **41,1 kts**, golf **1,33-1,64m / 6,8-8,1s** (mooie lange periode). Let op: dit is windkracht 6-8-gebied, met gusts die in de avond richting stormachtig gaan — alleen voor gevorderden met klein materiaal; om 13:00 en 22:00 net buiten de Optimaal-bandbreedte door te veel wind. **Kans: hoog, maar alleen voor sterke riders.**
- **Zaterdag 2 januari:** Vrijwel de hele dag **Slecht (branding)** door aanhoudend pal-aanlandige wind (262-289°) met golf rond 1,26-1,33m, aflopend naar te weinig wind in de avond. **Kans: laag.**

**Beste dag: dinsdag 29 december** — kans hoog, het meest volledige en betrouwbaarst ogende Optimaal-blok van de hele periode (en dat twee dagen op rij voorspeld).
⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
