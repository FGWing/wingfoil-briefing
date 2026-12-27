# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_27-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder gaf via de reguliere forecast-pagina alleen vandaag (zondag) + morgen (maandag) in 3-uurs stappen; dinsdag t/m 4 januari kwam uit het ingebedde `ForecastDataInit`-JSON-blok op diezelfde pagina (uurresolutie) — let op: de wind/gust-waarden daarin staan in **m/s**, niet kts, en zijn omgerekend (×1,94384). Soarcast's React-pagina toont zelf geen tekst/tabeldata; de cijfers komen rechtstreeks van de onderliggende API (`/sc/plotPerLocAndUnitReact.php`, met `unit=m/s&windUnits=kts` voor wind/gust en `unit=deg` voor richting, station IJmond/133) — geeft alleen daguren (07:00-16:00/17:00), geen nacht. windwaarnemingen.nl: rechtstreeks via `database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min actuals tot 06:10 + eigen uur-vsp) en `vsp_mrg_wstats.php?st=IJmuiden2` (morgen+overmorgen, eigen uur-vsp) — ook deze zijn in m/s en omgerekend naar kts.

**Vandaag (zondag) is grotendeels een branding-dag (pal aanlandige wind tot in de avond), maar vanaf 22:00 draait de richting naar side-shore en wordt het overtuigend Optimaal — en de realitycheck laat zien dat de wind vannacht al duidelijk harder waaide dan voorspeld, wat het vertrouwen in een stevige avondsessie vergroot.** Maandag is bij het open strand de hele dag Slecht door forse WNW-branding, maar bij IJmuiden zelf wordt dezelfde richting side-shore in plaats van aanlandig — een mogelijke uitwijkplek, met de nodige voorzichtigheid (windkracht 7). Dinsdag is ochtend/middag nog Slecht, maar draait vanaf 16:00 naar Optimaal, met Wijk aan Zee als favoriet dankzij de Noordpier. In de outlook springt **donderdag 31 december (oudejaarsdag)** eruit met het langste en meest consistente Optimaal-blok van de week — en in tegenstelling tot woensdag's extreme piek is dit venster goed behapbaar.

---

## ⚡ Snel overzicht
- **Zondag (vandaag):** **Slecht** (branding tot in de avond, **Optimaal vanaf 22:00**)
- **Maandag:** **Slecht** (branding bij open strand, hele dag — bij IJmuiden mogelijke uitwijk 07:00-19:00)
- **Dinsdag:** **Slecht** (branding ochtend/middag, **Optimaal vanaf 16:00-22:00**)
- **Beste dag in de 7 dagen erna:** donderdag 31 december (lang, consistent en behapbaar Optimaal-blok, vrijwel de hele dag)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 04:00-06:10): wind **22,1-25,1 kts gem.**, gust **26,7-30,9 kts**, richting **W (259-270°)**.
- Was voorspeld voor diezelfde uren: windwaarnemingen's eigen vsp (04:00-06:00) **19,4-20,4 kts gem., gust 27,6-32,9 kts**, richting W (265-270°); Windfinder (04:00/07:00) **17-19 kts gem., gust 22-25 kts**, richting W (265-275°); Soarcast heeft voor deze nachtelijke uren geen data (alleen 07:00-16:00).
- Conclusie: de gemiddelde wind loopt bij **beide** bronnen duidelijk **VOOR** (harder dan voorspeld — vooral t.o.v. Windfinder, een gat van 3-6 kts), terwijl de **gust ongeveer klopt t.o.v. windwaarnemingen's eigen vsp maar wel voorloopt t.o.v. Windfinder**. De richting klopt juist bij alle bronnen goed. Rest-van-de-dag inschatting: **licht opwaarts bijgesteld**, vooral het vertrouwen in een stevige avondsessie (het Optimaal-venster vanaf 22:00) neemt toe. Voor de Slecht-periode overdag verandert dit weinig, want die wordt bepaald door golf+richting (pal aanlandig, golf 1,5-1,9m), niet door windkracht.

---

## 📅 Komende 72 uur

### Zondag (vandaag) — Slecht (branding), Optimaal vanaf 22:00
- Nacht/ochtend/middag (01:00-13:00): richting **pal aanlandig (W, 263-275°)**, wind **13-21 kts gem., gust 17-28 kts**, golf **1,5-1,9m / 7s** — ondanks prima wind blijft dit **Slecht (branding)**, onbeschut aan het open strand.
- 16:00: richting draait naar **licht aanlandig (WZW, 248°)**, wind zwakker (13 kts gem./18 kts gust), golf nog 1,4m/7s — grensgeval **Goed(b)**.
- 19:00: richting blijft **licht aanlandig (WZW, 244°)**, wind weer sterker (17 kts gem./24 kts gust), golf 1,4m/6s — grensgeval tussen **Optimaal en Goed(a)**: wind en golf zitten al op Optimaal-niveau, alleen de richting is nog net niet side-shore.
- 22:00: richting draait door naar **side-shore (WZW, 237°)**, wind **22 kts gem./32 kts gust**, golf **1,6m/6s** — overtuigend **Optimaal**, en dankzij de realitycheck (wind loopt voor) wellicht nog iets steviger dan de kale cijfers laten zien.
- Beste venster: **vanaf 22:00** (mogelijk doorlopend na middernacht, maar daar hebben we nog geen cijfers voor).
- 🌊 Piervoorkeur: tijdens de Slecht-periode (01:00-13:00, 262-275°) ligt dit in de **neutrale pierzone (250-280°)** — geen van beide pieren duidelijk in het voordeel. Bij 16:00-19:00 (244-248°) schuift dit net de **Wijk aan Zee-zone (170-250°)** in, dus daar iets rustiger. Bij het Optimaal-venster om 22:00 is de richting side-shore (niet meer aanlandig) — pier-logica dan niet meer relevant.
- Getij (Windfinder): laagwater ~01:33 (0,4m), hoogwater ~05:48 (2,0m), laagwater ~13:39 (0,1m), hoogwater ~18:03 (2,3m) — bij vloed (05:48/18:03) is de shorebreak tijdens de Slecht-uren overal zwaarder.
- Bronnen: Windfinder en Soarcast zijn het eens over de richting (W, 260-280°) door de ochtend/middag; Soarcast ziet overdag (07:00-16:00) een hoger gemiddelde (15,2-20,7 kts) dan Windfinder (13-17 kts) bij vergelijkbare gust, en de realitycheck (windwaarnemingen, nacht) bevestigt dat beeld → **richting eens, gemiddelde wind wijkt af (Soarcast en de realitycheck steunen de hogere kant t.o.v. Windfinder)**.

### Maandag — Slecht (branding bij open strand, hele dag)
- 01:00-22:00: richting blijft **WNW, pal aanlandig** voor Zandvoort/open strand (**260-297°**), wind **18-22 kts gem., gust 24-34 kts**, golf fors en aanhoudend **1,8-2,1m / 6-8s** — ondanks uitstekende wind de hele dag **Slecht (onbeschutte branding)** bij het open strand.
- ⚠️ Expliciete uitzondering: bij **IJmuiden zelf** (eigen pierzone-hoek 150°/330°) is deze WNW-richting van ~07:00 tot 19:00 **side-shore in plaats van pal aanlandig** (rond 07:00 nog grensgeval licht aanlandig/side-shore) — met wind 18-22 kts en golf 1,9-2,1m/7-8s zou dat daar potentieel **Optimaal** zijn. Wel: gust tot 34 kts (windkracht 7) betekent dat de Reddingsbrigade IJmuiden de pieren voor wandelaars kan sluiten — dus met de nodige voorzichtigheid en ervaring.
- Beste venster: geen bruikbaar venster bij het open strand; **IJmuiden** is de enige kans, **07:00-19:00**, met voorbehoud vanwege de forse golf en wind.
- 🌊 Piervoorkeur (Noord- vs. Zuidpier, voor de keuze IJmuiden vs. Wijk aan Zee): bij Wijk aan Zee's eigen hoek (vrijwel gelijk aan Zandvoort) is dit ook pal aanlandig, dus de pier-logica is apart relevant: 01:00-04:00 (260-276°) neutrale zone; vanaf 07:00-19:00 (285-297°) schuift de richting de **IJmuiden-gunstige zone (280-360°)** in — dus wie toch bij de havenmond rijdt, zit dan ook via de pier-logica aan de Zuidpier-kant (IJmuiden) goed, los van de eigen-hoek-redenering hierboven.
- Getij (Windfinder): laagwater ~02:15 (0,4m), hoogwater ~06:38 (1,9m), laagwater ~14:26 (0,1m), hoogwater ~18:55 (2,2m).
- Bronnen: Windfinder, Soarcast en windwaarnemingen's eigen vsp zijn het volledig eens over de WNW-richting (284-297° door de dag); Soarcast en windwaarnemingen zien door de dag een hoger gemiddelde (20,6-26,5 kts) dan Windfinder (18-22 kts) bij vergelijkbare/hogere gust → **richting eens, Soarcast/windwaarnemingen zien het iets steviger** (ondersteunt het voorbehoud bij IJmuiden).

### Dinsdag — Slecht (branding), Optimaal vanaf 16:00
- 01:00-07:00: richting **pal aanlandig (W, 262-269°)**, wind **16,5-18,8 kts gem., gust 23-26 kts**, golf **1,9m / 7s** — **Slecht (branding)**.
- 10:00-13:00: richting draait naar **licht aanlandig (WZW, 255-257°)**, wind 16,3-18,1 kts, golf nog 1,7-1,8m/7s — grensgeval, net op de grens Slecht/Goed(b) (richting niet meer pal aanlandig, maar nog geen side-shore).
- 16:00-22:00: richting draait door naar **side-shore (ZW/WZW, 219-240°)**, wind **17-19 kts gem., gust 24,5-29,6 kts**, golf **1,47-1,67m / 6,1-6,4s** — duidelijk **Optimaal**.
- Beste venster: **16:00-22:00** (en vermoedelijk doorlopend tot in de nacht).
- 🌊 Piervoorkeur: tijdens het Optimaal-venster (16:00-22:00) is de richting bij IJmuiden's eigen (rotere) hoek nog steeds **pal aanlandig** (219-240° valt binnen IJmuiden's aanlandig-zone 210-270°) — dus direct bij de IJmuiden-pier zelf is het lokaal nog steeds branding, terwijl het open strand (Zandvoort/Wijk aan Zee) side-shore en Optimaal is. Omdat Wijk aan Zee's eigen hoek hier ook aanlandig is en de golf ruim boven 0,8m zit, is de Noord/Zuidpier-vergelijking bovendien relevant: 219-240° valt in de **Wijk aan Zee-gunstige zone (170-250°)** → **Wijk aan Zee (Noordpier)** is de rustigere/veiligere kant van de havenmond tijdens dit venster.
- Getij (Windfinder): laagwater ~03:04 (0,4m), hoogwater ~07:29 (1,9m), laagwater ~15:18 (0,1m), hoogwater ~19:51 (2,2m).
- Bronnen: Windfinder, Soarcast (daguren) en windwaarnemingen's eigen vsp zijn het eens over de richting (W/WZW, 252-262° door de daguren); wind komt bij alle drie redelijk overeen (Windfinder 16,3-18,8 kts, Soarcast 19-24,5 kts, windwaarnemingen eigen vsp 17,1-19,4 kts) — Soarcast ligt iets hoger, maar geen grote afwijking → **richting en wind grotendeels eens**.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — lees dit met extra scepsis, zoals altijd bij 4+ dagen vooruit.

- **Woensdag 30 december:** Ochtend (01:00-07:00) **Optimaal**, side-shore (203-220°), wind **21,2-23,4 kts gem., gust 33,3-36,6 kts**, golf **1,5-1,73m / 6,1-6,9s**. Rond **10:00-13:00** loopt de wind fors op (25,5-30 kts gem., gust tot 45,2 kts) — boven de Optimaal-bovengrens (25 kts), dus een grensgeval: krachtig genoeg om niet meer "optimaal" te heten, alleen voor gevorderden. Om 16:00 draait de richting naar pal aanlandig (262°) → kort **Slecht (branding)**. Vanaf 19:00-22:00 weer side-shore (238°) en **Optimaal** (20,7-21,7 kts/28,8-30 kts gust). **Kans: hoog**, maar het middagdeel is alleen voor gevorderden (windkracht 6-7).
- **Donderdag 31 december (oudejaarsdag):** ⚠️ Beste dag van de outlook — vrijwel de hele dag (01:00-22:00) **Optimaal**, side-shore (200-240°), wind **16,3-24,0 kts gem., gust 22,5-31,2 kts**, golf **1,62-1,95m / 6,8-7,4s** — een lang, consistent én behapbaar venster, zonder de extreme pieken van woensdag. **Kans: hoog**, en toegankelijker dan woensdag.
- **Vrijdag 1 januari (nieuwjaarsdag):** Grotendeels **Slecht (branding)**, pal aanlandig (259-280°) tot 19:00, golf 1,66-1,76m; vanaf 22:00 valt de wind weg (10,9 kts gem./14,6 kts gust) → **Slecht door windzwakte**. **Kans: laag**, geen bruikbaar venster.
- **Zaterdag 2 januari:** Nacht/vroege ochtend (01:00-04:00) windzwak/grensgeval. Vanaf **07:00-16:00** stevig **Optimaal**, side-shore (166-211°), wind **16,5-24,2 kts gem., gust 24,6-39,9 kts**, golf **1,48-1,63m / 6,7-7,6s**. Vanaf 19:00 draait het naar pal aanlandig (258-271°) → **Slecht (branding)**. **Kans: hoog**, vooral overdag (07:00-16:00).
- **Zondag 3 januari:** Kort grensgeval rond 01:00-04:00 (licht aanlandig, 249-254°), om 07:00 kort **Optimaal** (side-shore, 238°, 19,4 kts/30,3 kts gust, golf 1,41m/7,9s), maar vanaf 10:00 draait het naar pal aanlandig (270-290°) en blijft dat de rest van de dag → **Slecht (branding)**. **Kans: laag**, alleen een kort venster vroeg in de ochtend.
- **Maandag 4 januari:** Wind valt grotendeels weg (7,9-14,9 kts) en de richting is vrijwel de hele dag pal aanlandig (272-316°) → overwegend **Slecht (windzwakte/branding)**. Kort om 19:00 (344°, side-shore, 12,5 kts/16,8 kts gust, golf 1,38m/7,4s) grensgeval **Goed(b)**. **Kans: laag**.

**Beste dag: donderdag 31 december** — kans hoog, het langste en meest consistente Optimaal-blok van de hele periode, en milder/toegankelijker dan woensdag's extremere venster. Zaterdag 2 januari is de tweede keus (stevig overdag-venster).
⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
