# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_11-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening (geen blokkade, wel belangrijk voor de interpretatie):** Windfinder's forecast-pagina laadt deze keer wél zonder probleem — de volledige GFS-data t/m 20 december bleek direct ingebed te staan in de hoofdpagina (als hydration-JSON bij een `ForecastSection`/`ForecastDataInit`-component), dus geen aparte Superforecast-fetch nodig. Soarcast is opgehaald via `/sc/plotPerLocAndUnitReact.php?json&jsonOnly&unit=m/s|deg&location=133&day=...` (twee calls per dag, zoals eerder al vastgesteld). windwaarnemingen.nl via `vsp_vdg_wstats.php?st=IJmuiden1` (vandaag + actuals) en `vsp_mrg_wstats.php?st=IJmuiden2` (meerdaagse eigen voorspelling, loopt t/m zondag 15:00).

**Inhoudelijk belangrijker dan de techniek: voor de derde ochtend op rij is er een forse modeldivergentie, en de actuals bevestigen opnieuw de lagere kant.** Windfinder (GFS) en Soarcast (Harmonie) voorspellen voor vrijdag (vandaag) en zondag allebei een stevige bries (17-26kts gem., gust 24-39kts), maar windwaarnemingen.nl's **eigen** vsp-model zit voor dezelfde uren op nog maar de halve waarde (8-13kts gem., gust 12-18kts) — en de net binnengekomen actuals van vanochtend vroeg (05:00-06:10) liggen duidelijk bij die lagere windwaarnemingen-kant. Deze briefing classificeert daarom primair op de lagere, door de actuals bevestigde cijfers, met Windfinder/Soarcast als vermoedelijk te hoge tweede opinie (zie Realitycheck hieronder voor het bewijs). **Netto beeld: een wisselvallige vrijdag en zondag met vooral bij IJmuiden (pierbeschutting bij de aanlandige NW-richting) korte bruikbare vensters, een zwakke zaterdag zonder venster, en zaterdag 19 december als enige serieuze kanshebber in de outlook (dag 4-9) — zij het met hetzelfde voorbehoud over mogelijke overschatting.**

---

## ⚡ Snel overzicht
- **Vrijdag:** **Wisselvallig, overwegend Slecht** — enige bruikbare momenten **09:00-12:00 bij IJmuiden** (Goed(b), pierbeschutting) en kort **19:00** overal (Goed(b))
- **Zaterdag:** **Slecht** (zwak de hele dag, windwaarnemingen 4-7kts/6-10kts gust — geen bruikbaar venster)
- **Zondag:** **Wisselvallig, overwegend Slecht** — terugkerende **IJmuiden-only Goed(b)**-vensters **07:00-08:00 en 13:00-15:00** (NW-richting + pierbeschutting)
- **Beste dag in de 7 dagen erna:** zaterdag 19 december (voorlopig **Optimaal**-kandidaat, maar zie voorbehoud bij de outlook-sectie)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen): **05:00 8,0kts / gust 10,5kts / 329° → 05:30 11,1kts / 13,2kts / 330° → 06:00 11,9kts / 15,2kts / 323° → 06:10 9,4kts / 14,1kts / 347°** (richting NW/NNW, consistent).
- Was voorspeld voor diezelfde uren: windwaarnemingen's **eigen** vsp zag voor 05:00 **10,2kts / gust 14,2kts / 326°** en voor 06:00 **10,5kts / gust 14,6kts / 318°**. Windfinder (GFS) voorspelde voor het 07:00-raster **21,1kts / gust 26,6kts / 323°**, en Soarcast (Harmonie) voor 06:00 **22,5kts / gust 28,6kts / 318°**.
- Conclusie: gemeten wind en gust liggen **ruwweg conform windwaarnemingen's eigen (lagere) voorspelling**, maar **fors ACHTER op Windfinder en Soarcast**, die voor dezelfde uren ongeveer het dubbele voorspelden. Richting klopt bij alle drie goed (NW-ish). Dit is al de derde ochtend op rij met deze divergentie (zie ook de briefings van 9 en 10 december) — rest-van-de-dag inschatting daarom **fors neerwaarts bijgesteld t.o.v. Windfinder/Soarcast**: de rest van deze briefing gebruikt windwaarnemingen's eigen cijfers als leidend voor wind/gust/richting, met Windfinder/Soarcast als tweede opinie die vermoedelijk te hoog uitvalt. Golfdata (alleen van Windfinder beschikbaar) wordt ongewijzigd gebruikt, met hetzelfde voorbehoud dat de onderliggende windaanname daar ook te hoog kan zijn.

---

## 📅 Komende 72 uur

### Vrijdag — Wisselvallig, overwegend Slecht (uitzondering: IJmuiden 09:00-12:00)
- Wind (windwaarnemingen eigen vsp, leidend): **8,3-12,7kts gem., gust 11,7-17,8kts**, hele dag uit NW/NNW (315-347°). Nergens boven de Optimaal-ondergrens van 14kts — veel lager dan Windfinder (17,5-22,5kts gem./24-28kts gust) en Soarcast (17,7-26,8kts/19,2-34,2kts gust) voor dezelfde uren voorspellen.
- **00:00-08:00 en 13:00-18:00, 20:00-24:00**: wind te zwak (gust<16kts én gem<14kts) → **Slecht**, ongeacht richting of golf.
- **09:00-12:00**: wind iets hoger (gem 10,4-12,7kts, gust 16,3-17,8kts) en richting 315-317° — dat is **pal aanlandig** in Zandvoort/Wijk aan Zee's eigen hoek, met golf (Windfinder) rond 2,0-2,2m/8s (ruim boven 0,8m) → **Slecht bij Zandvoort/Wijk aan Zee** (grote onbeschutte branding). 🌊 **Piervoorkeur: IJmuiden** — deze NW-richting (280-360°-bucket) valt binnen de Zuidpier-beschutting, én is in IJmuiden's eigen pierzone-hoek (330°) juist side-shore, niet pal aanlandig → **Goed(b) bij IJmuiden** (wind<15kts/gust<19kts, golf>1,1m & periode≥5s, niet pal aanlandig).
- **19:00**: wind 8,7kts/gust 17,2kts, richting 326° (licht aanlandig voor Zandvoort/Wijk aan Zee, niet pal aanlandig) met golf nog ~2,0m/8,3s → **Goed(b) overal**, IJmuiden als vanouds net iets rustiger door de Zuidpier.
- Beste venster: **09:00-12:00 bij IJmuiden** — wind 10,4-12,7kts, gust 16,3-17,8kts, richting 315-317° (side-shore in IJmuiden's eigen hoek), golf ~2,0-2,2m/8s (Windfinder).
- Golven (Windfinder, enige bron, mogelijk te hoog door dezelfde windoverschatting): 1,74-2,16m / 7,6-8,8s, richting 334-340° (NNW).
- ⚠️ Gust blijft volgens windwaarnemingen (11,7-17,8kts) ruim onder de Reddingsbrigade-sluitingsdrempel (>27kts) — op basis van deze lagere, actueel bevestigde cijfers dus waarschijnlijk **geen pierensluiting** vandaag, in tegenstelling tot wat Windfinder/Soarcast (gust tot 34kts) alleen zouden suggereren.
- Getij (Windfinder): laagwater 00:50 (0,5m) en 12:51 (0,3m), hoogwater 05:03 (1,9m) en 17:10 (2,1m); het IJmuiden-venster (09:00-12:00) valt rond het laagwater — rustiger shorebreak, ook aan de beschutte kant.
- Bronnen: windwaarnemingen.nl (eigen vsp) vs. Windfinder/Soarcast wijken fors af in windkracht (ca. factor 1,8-2x) — zie Realitycheck. Richting sluit bij alle drie goed aan.

### Zaterdag — Slecht (zwak, geen bruikbaar venster)
- Wind (windwaarnemingen eigen vsp, leidend): **3,8-7,4kts gem., gust 5,6-10,4kts**, de hele dag — ruim onder elke bruikbare drempel. Richting draait van NNW/NW ('s nachts, 298-347°) via WNW/WEST (overdag, 262-308°) naar ZW/ZUID ('s avonds, 184-228°).
- Windfinder en Soarcast zien ook deze dag beduidend hoger (Windfinder 8,2-18,3kts/11,7-30,5kts gust; Soarcast 7,8-19,4kts/11,7-24,7kts gust) — zelfde patroon als vrijdag, en gezien de treffende match van vanochtends actuals met windwaarnemingen's eigen (lagere) model, wordt ook hier de lagere kant als waarschijnlijker beschouwd. Zelfs in het gunstigste geval (Windfinder/Soarcast's hogere avondcijfers rond 22:00, ~18-19kts/24-30kts gust) blijft dit onbevestigd en geen harde aanrader.
- Geen venster dat aan Matig of beter voldoet op basis van de leidende (lagere) cijfers → **Slecht, hele dag**.
- Golven (Windfinder): niet apart vermeld — bij deze zwakke wind is golf niet het beperkende criterium.
- Getij (Windfinder): laagwater 01:14 (0,5m) en 13:22 (0,2m), hoogwater 05:37 (1,9m) en 17:45 (2,1m).
- Geen pier-logica van toepassing (wind te zwak om het verschil te laten uitmaken).
- Bronnen: wederom grote divergentie windwaarnemingen vs. Windfinder/Soarcast (richting sluit goed aan, kracht niet) — zie toelichting boven.

### Zondag — Wisselvallig, overwegend Slecht (IJmuiden-only vensters 07:00-08:00 en 13:00-15:00)
- Wind (windwaarnemingen eigen vsp, t/m 15:00 — enige bron die zo ver eigen-model-matig vooruitkijkt): **6,2-12,2kts gem., gust 9,0-16,8kts**. Richting begint ZUID/ZZW ('s nachts, 184-220°) en draait vanaf ~05:00 naar WNW/NW (267-292°).
- **00:00-02:00 en 06:00, 09:00-12:00**: wind te zwak (gust<16kts én gem<14kts) → **Slecht**.
- **03:00-05:00**: wind iets hoger (gem 9,6-11,9kts, gust 16,2-16,8kts), richting 214-267° — grotendeels side-shore (niet pal aanlandig) voor Zandvoort/Wijk aan Zee → golf (Windfinder, extrapolatie — zie onder) waarschijnlijk >1,1m/≥5s → **grensgeval Goed(b), maar middenin de nacht** (buiten praktisch daglichtvenster, dus niet bruikbaar).
- **07:00-08:00 en 13:00-15:00**: richting 282-290° (WNW/NW) — dat is **pal aanlandig** voor Zandvoort/Wijk aan Zee (golf ≥0,8m → **Slecht** door onbeschutte branding), maar 🌊 **Piervoorkeur: IJmuiden** — dezelfde NW-richtingsbucket (280-360°) geeft Zuidpier-beschutting, en is in IJmuiden's eigen pierzone-hoek side-shore → **Goed(b) bij IJmuiden** (wind 10,6-12,2kts, gust 15,6-16,8kts, golf naar schatting >1,1m/≥5s).
- **16:00-24:00**: geen eigen windwaarnemingen-voorspelling beschikbaar (hun multidaags endpoint stopt om 15:00). Windfinder's raster (16:00/19:00/22:00) geeft 21,0/20,0/19,6kts gem. en 27,4/32,3/27,6kts gust bij richting 296-319° (WNW/NW, pal aanlandig bij Zandvoort, side-shore + Zuidpier-beschutting bij IJmuiden) — gezien de ~1,8-2x-overschatting die Windfinder deze week laat zien t.o.v. windwaarnemingen/actuals, is de werkelijke wind hier eerder geschat op **~11-12kts gem./~15-17kts gust** (extrapolatie, niet hard bevestigd). Classificatie voor deze uren daarom **onzeker — vermoedelijk vergelijkbaar met de 07:00-15:00-periode** (Slecht bij Zandvoort/Wijk aan Zee, Goed(b) bij IJmuiden), maar niet bevestigd door een eigen-model-bron.
- Beste venster: **07:00-08:00 en 13:00-15:00 bij IJmuiden** — wind 10,6-12,2kts, gust 15,6-16,8kts, richting 282-290° (side-shore in IJmuiden's eigen hoek + Zuidpier-beschutting).
- Golven (Windfinder, 3-uurs raster, zelfde voorbehoud als vrijdag): 1,17-1,81m / 5,3-7,0s, richting draait van 247° ('s nachts) naar 308° (avond) — ruim boven de 1,1m/5s-drempel vanaf de vroege ochtend.
- Getij (Windfinder): laagwater 01:43 (0,5m) en 13:55 (0,2m), hoogwater 06:09 (1,9m) en 18:20 (2,0m).
- Bronnen: windwaarnemingen (eigen vsp, t/m 15:00) duidelijk lager dan Windfinder/Soarcast voor dezelfde uren (zelfde ~1,8-2x patroon); voor 16:00-24:00 alleen Windfinder/Soarcast beschikbaar, dus extra onzeker.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — en gezien de deze week herhaaldelijk aangetoonde overschatting van Windfinder t.o.v. de werkelijkheid, moeten onderstaande cijfers met extra scepsis gelezen worden.

- **Maandag 14 t/m vrijdag 18 december:** overwegend zwak (4,5-18,3kts gem., gust 5,7-24,3kts, aflandig/side-shore richting 143-322°) — **kans laag**, geen dag springt eruit.
- **Zaterdag 19 december:** duidelijke uitschieter — **15,0-25,8kts gem., gust 22,1-39,5kts**, richting 210-256° (ZZW/WZW, **side-shore** voor Zandvoort/Wijk aan Zee), golf 1,08-1,40m/6,0-7,2s (boven de Optimaal-drempel vanaf de ochtend) → op het oog **Optimaal** een groot deel van de dag. **Kans: gemiddeld** — de wind/golf/richting-combinatie is veelbelovend, maar de gust (tot 39,5kts, windkracht 8+) lijkt gezien het patroon van deze week en de absolute hoogte sowieso te extreem, en 4+ dagen vooruit is dit nog zeer onzeker.

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, en let specifiek op of het Windfinder/windwaarnemingen-verschil van deze week tegen die tijd nog aanhoudt.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
