# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_10-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** Windfinder's extra data (alles voorbij de eerste 2 dagen — dus de Superforecast-pagina voor dag 4-9, én dag 3/zaterdag op de gewone forecast-pagina) wordt bij deze sessie geladen via `cdn.windfinder.net`, en die host wordt door het netwerkbeleid van deze omgeving geblokkeerd (403, beleidsmatig — niet opnieuw geprobeerd). Daardoor dit keer: **geen golfdata voor zaterdag** (enige golfbron is Windfinder) en **geen lange-termijn outlook (dag 4-9)** — die sectie ontbreekt hieronder in plaats van gegokt te worden. Zaterdag is wel gedekt voor wind/gust/richting via Soarcast (`/sc/plotPerLocAndUnitReact.php`, location=133) en windwaarnemingen.nl's eigen multi-dag voorspeleindpoint (`/database/vsp_mrg_wstats.php?st=IJmuiden2`, loopt door tot zaterdag 15:00) — beide bronnen liepen onderling vrijwel gelijk. windwaarnemingen.nl actuals via `/database/vsp_vdg_wstats.php?st=IJmuiden1`.

**Netto beeld — een wisselvallige donderdag (vandaag) waarbij de beste plek letterlijk door de dag heen omslaat, gevolgd door een stabiele, sterke vrijdag en een duidelijk verzwakkende zaterdag.** Vandaag draait de wind van side-shore (vroege ochtend, Zandvoort/Wijk aan Zee gunstig, IJmuiden juist onbeschut) via een pal-aanlandige "slechte periode voor iedereen" rond het middaguur, naar een stevige namiddag waarin de Zuidpier IJmuiden juist beschut terwijl Zandvoort/Wijk aan Zee in de onbeschutte branding zitten — met wind/golf de hele dag ruim voldoende (tot 2,2m/7s) en gust die het grootste deel van de dag boven de Reddingsbrigade-sluitingsdrempel zit. De Realitycheck bevestigt het beeld grotendeels: het gemiddelde loopt vanochtend vroeg al licht vóór op de voorspelling, de gust juist iets erachter — en voor het eerst in dagen liepen alle drie de bronnen vandaag goed met elkaar in de pas. Vrijdag is de meest betrouwbare dag van het blok: bij **IJmuiden** is het dankzij de Zuidpier-beschutting de hele dag **Optimaal** (wind ~18-23kts, golf 2,0-2,4m/8-9s, side-shore), terwijl Zandvoort/Wijk aan Zee vooral overdag (10:00-17:00) in de onbeschutte pal-aanlandige branding zitten. Zaterdag zwakt snel af (van ~15kts 's nachts naar 7-9kts rond het middaguur) — overwegend **Slecht/Matig**, met een mogelijk kort lichtpuntje bij IJmuiden rond 08:00-09:00 dat door het ontbreken van golfdata niet hard te bevestigen is.

---

## ⚡ Snel overzicht
- **Donderdag:** **Wisselvallig** — korte Optimaal-opening **08:00-09:00** (Zandvoort/Wijk aan Zee, side-shore), daarna Slecht voor iedereen rond het middaguur, en vanaf **13:00-16:00** Optimaal bij **IJmuiden** (Zuidpier-beschutting) terwijl Zandvoort/Wijk aan Zee dan juist Slecht zijn
- **Vrijdag:** **Optimaal bij IJmuiden** (hele dag, sterkst **09:00-13:00**) — Zandvoort/Wijk aan Zee overdag (10:00-17:00) Slecht door onbeschutte branding
- **Zaterdag:** **Slecht/Matig** (verzwakkend, geen bruikbaar venster; golfdata ontbreekt deze run)
- **Beste dag in de 7 dagen erna:** niet beschikbaar deze run — zie technische kanttekening (Windfinder lange-termijn-data geblokkeerd)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen): **gem. 13,3kts (05:00) → 14,9 (05:40) → 15,9 (05:50) → 16,6kts (06:00) → 15,3kts (06:10)**; gust **15,6 → 16,5 → 18,5 → 18,6 → 17,1kts**; richting **239° → 235° → 237° → 237,5° → 236°** (stabiel WZW/west).
- Was voorspeld voor diezelfde uren: windwaarnemingen's eigen vsp zag **11,9kts (05:00) → 13,6kts (06:00)**, gust **16,3 → 20,2kts**, richting 246° → 239°. Windfinder's geïnterpoleerde lijn tussen 04h (11kts/19gust/256°) en 07h (18kts/28gust/244°) komt voor dit tijdstip uit op ruwweg 14kts/~23gust/~250°. Soarcast heeft voor dit vroege tijdstip geen datapunt (grafiek begint om 08:00).
- Conclusie: het gemiddelde loopt **licht VOOR** op zowel windwaarnemingen's eigen voorspelling als de Windfinder-interpolatie (vooral rond 06:00: 16,6kts gemeten tegen ~13,6-14kts voorspeld), maar de **gust loopt ACHTER** op beide (17-18,6kts gemeten tegen 20,2-23kts voorspeld). Richting klopt goed. Rest-van-de-dag inschatting: **licht opwaarts bijgesteld voor het gemiddelde** (het Optimaal-venster 08:00-09:00 hieronder is dus eerder een ondergrens dan een bovengrens), maar de zeer hoge gust-pieken die Windfinder/Soarcast voor de namiddag voorspellen (tot 35-37kts) behandelen we met iets meer onzekerheid — relevant voor de inschatting van de Reddingsbrigade-pierensluiting.

---

## 📅 Komende 72 uur

### Donderdag — Wisselvallig (drie fases, locatie-afhankelijk)
- **08:00-09:00** (net na zonsopkomst): richting 236-238° — **side-shore** bij Zandvoort/Wijk aan Zee, maar **pal aanlandig** in IJmuiden's eigen pierzone-hoek (de zuidwestelijke golfslag wordt daar niet door de Zuidpier geblokkeerd — die bucket bevoordeelt juist Wijk aan Zee). Wind 18,7-22,2kts gem., gust 26,0-29,7kts, golf ~1,4-1,5m/6s (Windfinder, geïnterpoleerd). → **Optimaal bij Zandvoort/Wijk aan Zee, Slecht (onbeschutte branding) bij IJmuiden.**
- **10:00-12:00**: richting draait via 257° naar 263-264° — bij alle drie de plekken inmiddels (grens tot) pal aanlandig, en de windrichting valt in de neutrale pierzone (250-280°, geen van beide pieren helpt). Wind nog altijd fors: 22,5-23,9kts gem., gust 31,5-33,2kts, golf 1,7-1,9m/6-7s. → **Slecht (grote branding) overal**, ondanks de sterke wind.
- **13:00-16:00** (tot zonsondergang ±16:30): richting schuift door naar 280-291°. Bij Zandvoort/Wijk aan Zee blijft dit pal aanlandig (golf 1,9-2,2m, geen beschutting) → **Slecht**. Bij **IJmuiden** kantelt de pierzone-hoek naar licht aanlandig/side-shore mét Zuidpier-beschutting tegen deze noordwestelijke golfslag → **Optimaal** (wind 21,8-23,1kts, gust 30,9-35,4kts, golf 1,9-2,2m/7s).
- Na zonsondergang (19:00+): richting draait verder naar side-shore (336-349°) voor alle plekken, golf tot 2,2m/8s — op papier nogmaals Optimaal, maar buiten daglicht dus geen bruikbaar venster.
- ⚠️ Gust zit vrijwel de hele dag boven de Reddingsbrigade-pierensluitingsdrempel (>27kts, uit W/ZW/NW) — pieren bij IJmuiden waarschijnlijk grotendeels gesloten voor wandelaars.
- Getij (Windfinder): hoogwater 04:28 (1,9m) en 16:34 (2,1m), laagwater 00:20 (0,5m) en 12:20 (0,3m); bij vloed (net in het IJmuiden-venster, 13:00-16:00) zwaardere shorebreak, ook aan de beschutte kant.
- Bronnen: Windfinder, Soarcast en windwaarnemingen.nl liepen vandaag ongewoon goed met elkaar in de pas (zie Realitycheck) — in tegenstelling tot de grote divergentie van gisteren.

### Vrijdag — Optimaal bij IJmuiden (hele dag), Zandvoort/Wijk aan Zee overdag Slecht
- Richting ligt de hele dag tussen 310-344° (NW/NNW). Voor **IJmuiden**'s eigen pierzone-hoek is dit de hele dag **side-shore**, en de richting valt continu in de 280-360°-bucket waarin de Zuidpier de golfslag blokkeert → **Optimaal, van middernacht tot middernacht**, geen enkel moment van de dag een zwak punt.
- Voor **Zandvoort/Wijk aan Zee** schuift de hoek tussen licht aanlandig (nacht/vroege ochtend 00:00-09:00, en avond 18:00-23:00) en pal aanlandig (overdag, ±10:00-17:00) — in dat laatste blok (midden in het daglichtvenster) is er geen pierbeschutting → **Slecht (grote branding)** overdag bij Zandvoort/Wijk aan Zee, met alleen de randen van de dag een grensgeval Optimaal/Goed(a) (golf is te goed voor een echte Goed(a), richting net te veel aanlandig voor een schone Optimaal).
- Wind (windwaarnemingen/Soarcast/Windfinder, alle drie goed op elkaar aansluitend): **17,5-22,7kts gem.**, gust **26,6-32,1kts** — bovenkant van de bandbreedte iets boven de 25kts-Optimaal-grens, maar het gemiddelde blijft er grotendeels binnen. Golf (Windfinder): **2,0-2,4m / 8-9s** — ruim boven de Optimaal-drempel de hele dag.
- Beste venster: **09:00-13:00** bij IJmuiden — wind 21,4-22,7kts, gust 29,7-32,1kts, golf 2,1-2,2m/8-9s, richting 317-318° (side-shore).
- 🌊 Piervoorkeur: richting (310-344°) valt de hele dag in de NW-bucket → **IJmuiden** favoriet, Zuidpier blokkeert de aanhoudende golfslag — net als gisteren voorspeld, nu bevestigd met iets hogere piekwaarden.
- ⚠️ Gust ruim boven de Reddingsbrigade-pierensluitingsdrempel (>27kts) vrijwel de hele dag — pieren waarschijnlijk dicht voor wandelaars.
- Getij (Windfinder): hoogwater 05:03 (1,9m) en 17:10 (2,1m), laagwater 00:50 (0,5m) en 12:51 (0,3m).
- Bronnen: Windfinder, Soarcast (08:00-17:00) en windwaarnemingen.nl (eigen multi-dag voorspelling) liepen zeer goed gelijk op — hoge betrouwbaarheid voor deze dag.

### Zaterdag — Slecht/Matig (verzwakkend, golfdata ontbreekt)
- Wind zwakt de hele dag af: van ~15kts gem./23kts gust rond middernacht naar **9,7-12,5kts gem./14,2-17,2kts gust** in de ochtend (08:00-10:00), door naar **6,8-9,5kts gem./10,1-14,2kts gust** rond het middaguur (11:00-14:00), met een korte oplever naar 12,6-15,4kts/17,1-18,9kts gust om 15:00.
- Richting draait van NNW/NW (320-340°, nacht/vroege ochtend) via WNW (301-324°, ochtend) naar WEST (261-278°, middag) — dat is **side-shore bij IJmuiden** tot ±09:00 (daarna neutraal/pal aanlandig), en **licht aanlandig → pal aanlandig** bij Zandvoort/Wijk aan Zee vanaf ±10:00.
- Soarcast en windwaarnemingen.nl's eigen voorspelling (die als enige twee tot zaterdag 15:00 reikt) liepen zeer dicht bij elkaar — hoge consistentie, maar **geen van beide meet golfhoogte/-periode**, en Windfinder (de enige golfbron) was voor deze dag niet bereikbaar (zie technische kanttekening). Daardoor geen harde classificatie mogelijk op de golfcriteria.
- 08:00-09:00: wind net binnen de Goed(b)/Matig-bandbreedte (<15kts, gust<19kts) en bij IJmuiden side-shore (dus "niet pal aanlandig") → **mogelijk een kort Goed(b)-venster bij IJmuiden**, maar dit is niet te bevestigen zonder golfdata — behandel als onzeker lichtpuntje, niet als harde aanrader.
- 11:00-14:00: wind ruim onder de Slecht-drempel (gust<16kts én gem<14kts) → **Slecht**, ongeacht golf of richting.
- 15:00: wind net rond de Matig/Goed(b)-grens, maar richting dan pal aanlandig bij Zandvoort/Wijk aan Zee en bij IJmuiden → **Matig op z'n best**.
- Geen pier-logica van toepassing voor het grootste deel van de dag (golfhoogte onbekend, en vanaf 10:00 vooral te weinig wind om het verschil te laten uitmaken).
- Bronnen: alleen Soarcast + windwaarnemingen.nl (Windfinder niet bereikbaar voor deze dag, zie technische kanttekening) — desondanks hoge onderlinge consistentie.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
**Niet beschikbaar deze run.** Windfinder is de enige bron die zo ver vooruitkijkt, en de benodigde data (Superforecast-pagina, dag 4-9) wordt in deze sessie geladen via `cdn.windfinder.net` — een host die door het netwerkbeleid van deze omgeving wordt geblokkeerd (HTTP 403, beleidsmatig geweigerd, niet opnieuw geprobeerd). Er is geen alternatieve bron die zo ver vooruitkijkt. Advies: bij de volgende briefing opnieuw proberen, of handmatig windfinder.com/weatherforecast/zandvoort_south_beach raadplegen voor dag 4-9.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
