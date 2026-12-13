# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_13-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** alle drie bronnen rechtstreeks via endpoints opgehaald (geen screenshots nodig). Windfinder: de hoofdpagina bevat een ingebed `fcSectionData`-blok (JSON, via de ForecastDataInit-component) dat zondag t/m 22 december dekt op 3-uurs resolutie inclusief golf- en getijdata — gecombineerd met de zichtbare forecast-tabel voor dag 1-2. Soarcast: `/sc/plotPerLocAndUnitReact.php?json&jsonOnly&unit=m/s|deg&location=133&day=today|tomorrow|dayaftertomorrow` — de "Windsnelheid/Windvlaag"-actuals stonden om 06:00 nog overal op 0 (geen sensordata binnen, zelfde probleem als eerder deze week). windwaarnemingen.nl: `/database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min-actuals t/m 06:10 + eigen uur-vsp voor de rest van de dag) en `/database/vsp_mrg_wstats.php?st=IJmuiden2` (meerdaagse eigen voorspelling, loopt t/m dinsdag 15:00).

**Inhoudelijk: voor de zoveelste ochtend op rij een forse modeldivergentie, en de actuals van vanochtend bevestigen opnieuw windwaarnemingen's eigen (lagere) model — zelfs de gust daarvan bleek nog iets te optimistisch.** Windfinder (GFS) en Soarcast (Harmonie) zien voor vandaag en maandag een flinke storm (tot 28kts gem./36kts gust op sommige momenten), maar windwaarnemingen.nl's **eigen** vsp-model en de gerealiseerde metingen van vanochtend vroeg (04:00-06:10) blijven daar ver onder (6,6-13,8kts gem., gust 9,2-16,4kts). **Netto beeld: een zondag (vandaag) met alleen een inmiddels voorbije nachtelijke rand-sessie en voor de rest van de dag niets bruikbaars, een zwakke maandag en dinsdag zonder venster op de leidende cijfers, en vrijdag 18 december als meest kansrijke dag van de outlook (dag 4-9) — zij het met extreme gust-waarden die om voorzichtigheid vragen.** Ook valt op dat het model voor zondag 20/maandag 21 december deze keer een heel andere (en voor het open strand ongunstiger) windrichting laat zien dan de vorige briefing: van side-shore zuid naar pal aanlandig WNW — nog een extra reden om die dagen dichter bij de tijd te herchecken.

---

## ⚡ Snel overzicht
- **Zondag:** **Slecht** — enig bruikbaar venster was **00:00-03:00 bij Zandvoort/Wijk aan Zee** (Goed(b), side-shore), maar dat ligt al achter ons; vanaf nu geen venster meer
- **Maandag:** **Slecht** (windwaarnemingen eigen vsp zwak, 4,3-8,9kts/gust 7,2-11,9kts) — ⚠️ Windfinder/Soarcast zien een beduidend sterkere dag (tot 15,6kts/27kts gust), zie voorbehoud onder "Maandag"
- **Dinsdag:** **Slecht** (windwaarnemingen eigen vsp t/m 15:00, 7,9-10,8kts/gust 10,9-15,1kts) — avond (16:00-24:00) onbevestigd, alleen Windfinder beschikbaar en wijkt weer naar boven af
- **Beste dag in de 7 dagen erna:** vrijdag 18 december (sterke, side-shore zuidwester — maar met gust tot bijna 50kts een stuk voorzichtiger lezen dan anders)

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (windwaarnemingen.nl, IJmuiden, 10-min metingen, 04:00-06:10): **gemiddeld ~10,6-11,8kts, gust gemiddeld ~13,2-14,3kts (piek 15,5kts)**, richting draaiend van WZW/WEST (239-271°) naar WNW (283-284°).
- Was voorspeld voor diezelfde uren: windwaarnemingen's **eigen** vsp zag voor 04:00-06:00 **10,1-11,6kts gem. / 15,6-19,2kts gust** (dir 234-292° ZW→WNW). Windfinder (GFS) voorspelde voor het 04h-raster **21kts/33kts gust** (dir 263° WEST). Soarcast (Harmonie) voorspelde voor 04:00-06:00 gemiddeld **~21,4kts gem. / ~30,5kts gust** (dir 280-290°).
- Conclusie: het gemeten **gemiddelde loopt ongeveer conform windwaarnemingen's eigen voorspelling** (iets erboven vroeg in de nacht, iets erbij in de pas rond 05:00-06:00), maar de gemeten **gust loopt duidelijk ACHTER** — ook op windwaarnemingen's eigen (al lagere) gustvoorspelling, en nog veel verder achter op Windfinder en vooral Soarcast (die ongeveer het dubbele voorspelden). Richting komt bij alle drie bronnen goed overeen. Dit is al de zoveelste ochtend op rij dat Windfinder/Soarcast fors te hoog uitvallen t.o.v. de werkelijkheid. Rest-van-de-dag inschatting: ongewijzigd gebaseerd op windwaarnemingen's eigen (lagere) cijfers, met het extra voorbehoud dat zelfs die cijfers de gust nog iets te hoog kunnen inschatten — dus zo mogelijk nog iets voorzichtiger lezen dan de tabel hieronder al suggereert. Golfdata (alleen van Windfinder beschikbaar) wordt ongewijzigd gebruikt, met hetzelfde voorbehoud dat de onderliggende windaanname daar ook te hoog kan zijn.

---

## 📅 Komende 72 uur

### Zondag — Slecht (nachtvenster al voorbij, rest van de dag geen bruikbaar venster)
- Wind (windwaarnemingen, actuals 00:00-06:10 + eigen vsp voor de rest van de dag, leidend): **6,6-13,8kts gem., gust 9,2-16,4kts**, richting draait van ZZW ('s nachts, ~207°) via ZW/WZW/WEST (03:00-06:00, 217-284°) naar WNW (overdag en avond, 287-313°) en laat op de middag kort NW (307-313°, 16:00-17:00).
- **00:00-03:00** (inmiddels voorbij): wind 12,5-13,8kts/gust 14,8-16,4kts, richting 207-230° (ZZW/ZW) = **side-shore bij Zandvoort/Wijk aan Zee** → **Goed(b)**, met golf (Windfinder) 1,3-1,5m/5-6s (net over de Optimaal-drempel). 🌊 Piervoorkeur: deze richting is bij **IJmuiden** wél **pal aanlandig** in de eigen pierzone-hoek → daar juist **Slecht** door branding, en de Noordpier (Wijk aan Zee) geeft hier geen zelf-voordeel aan IJmuiden. Netto: Zandvoort/Wijk aan Zee Goed(b), IJmuiden Slecht — maar dit venster is helaas al voorbij.
- **04:00-06:00**: richting draait snel via WZW/WEST naar WNW, wind zakt naar 10,6-11,8kts/gust 13,2-14,3kts → onder de Optimaal/Goed(b)-grens en bovendien overgangsperiode naar pal aanlandig → **Slecht**.
- **07:00-24:00**: wind blijft de hele dag onder de Slecht-drempel (gust<16kts ÉN gem<14kts: 7,6-10,6kts gem., gust 9,2-15,1kts), en de richting is vanaf ~06:00 vrijwel de hele dag **pal aanlandig voor Zandvoort én Wijk aan Zee** (WNW 287-313°) — dus **Slecht** op twee onafhankelijke gronden (te zwak, én branding). Bij IJmuiden is deze WNW-richting in de eigen pierzone-hoek juist side-shore, maar dat helpt niets zolang de wind te zwak blijft.
- ⚠️ Windfinder en Soarcast zien voor de hele dag veel meer wind (Windfinder 17-21kts gem./gust 23-33kts; Soarcast 14-28kts gem./18-36kts gust), zelfde WNW-richting. Als dat scenario toch zou uitkomen, zou dat bij **IJmuiden** (side-shore in de eigen pierzone-hoek, Zuidpier-beschutting bij WNW) een kansrijk Optimaal-venster opleveren — maar gezien de vandaag opnieuw bevestigde overschatting wordt dit hier niet als leidend gebruikt.
- Golven (Windfinder, zelfde voorbehoud): 1,3-2,0m / 5-8s — bij deze zwakke wind niet het beperkende criterium.
- Getij (Windfinder): laagwater 01:43 (0,5m) en 13:55 (0,2m), hoogwater 06:09 (1,9m) en 18:20 (2,0m).
- Bronnen: windwaarnemingen (eigen model + bevestigd door actuals) duidelijk lager dan Windfinder/Soarcast → wijkt fors af.

### Maandag — Slecht (op de leidende cijfers; let op afwijkend sterker scenario)
- Wind (windwaarnemingen eigen vsp, leidend, hele dag): **4,3-8,9kts gem., gust 7,2-11,9kts**, richting WNW ('s nachts/vroege ochtend, 00:00-04:00, 285-289°) draaiend naar WZW/ZW overdag (06:00-23:00, 216-257°) — ruim onder elke bruikbare drempel, geen venster.
- ⚠️ **Windfinder en Soarcast zien voor maandag een beduidend sterkere dag**: Windfinder **11-15,6kts gem./gust 17-27kts**, Soarcast **14,6-19,4kts/gust 17,9-24,3kts**, richting WZW/ZW (233-276°) — bij Zandvoort is dit side-shore (niet aanlandig), wat bij dit hogere windscenario overdag een grensgeval Matig-tot-Goed(b) zou geven, met rond het middaguur mogelijk net genoeg voor Optimaal als de golf (Windfinder: 1,0-1,5m/5-7s, net op de rand) meewerkt. 🌊 Bij dit scenario is deze richting voor **IJmuiden** wel **pal aanlandig** (Zuidpier helpt hier niet) terwijl **Wijk aan Zee** al side-shore is en bovendien bij de Noordpier-kant van een zuidwestelijke golfslag zou liggen — dus in dit (niet-leidende) scenario **Wijk aan Zee de voorkeursplek**. Gezien de vandaag (en voorgaande dagen) herhaaldelijk bevestigde overschatting door beide bronnen wordt dit **niet als leidend scenario** gebruikt, maar is het de moeite van het herchecken waard dichter bij de tijd.
- Beste venster: geen — hele dag **Slecht** op de leidende (lagere) cijfers.
- Golven (Windfinder, zelfde voorbehoud): 1,0-1,5m / 5-7s — grensgeval qua hoogte/periode, niet het beperkende criterium bij deze zwakke wind.
- Getij (Windfinder): laagwater 02:18 (0,5m) en 14:33 (0,2m), hoogwater 06:41 (1,8m) en 18:53 (2,0m).
- Bronnen: windwaarnemingen (eigen vsp) duidelijk lager dan Windfinder/Soarcast — opnieuw fors afwijkend.

### Dinsdag — Slecht (op de leidende cijfers t/m 15:00; avond onbevestigd)
- Wind (windwaarnemingen eigen vsp, t/m 15:00 — hun multidaags endpoint stopt daar; leidend): **7,9-10,8kts gem., gust 10,9-15,1kts**, richting vrij stabiel ZW/WZW (215-241°) — onder de bruikbare drempel, geen venster.
- **16:00-24:00**: alleen Windfinder beschikbaar (windwaarnemingen stopt om 15:00) — **14,6-16,0kts gem./23,1-26,3kts gust**, richting 209-220° (ZW) — dit zou, als het klopt, side-shore en wind+golf-technisch een Optimaal-grensgeval zijn (golf 1,05-1,11m/5,5-5,7s, nét op de drempel). Gezien het patroon van deze week (Windfinder loopt structureel 1,5-2x te hoog t.o.v. windwaarnemingen) wordt dit **niet als leidend** beschouwd, maar kan door het ontbreken van een windwaarnemingen-tegenbron niet hard worden tegengesproken — dus onzeker, en de moeite van het 's avonds opnieuw checken waard.
- Beste venster: geen op de leidende cijfers overdag; avond onbevestigd/onzeker.
- Golven (Windfinder, zelfde voorbehoud): 1,05-1,11m / 5,5-5,7s — grensgeval, vlak onder/op de Optimaal-drempel de hele dag.
- Getij (Windfinder, uurresolutie): laagwater rond 04:00 (0,46m) en 16:00 (0,18m), hoogwater rond 07:00 (1,76m) en 19:00 (1,97m).
- Geen pier-logica van toepassing op de leidende (zwakke) cijfers; in het niet-leidende avondscenario zou (net als maandag) Wijk aan Zee de voorkeursplek zijn bij deze ZW-richting (Noordpier-kant).
- Bronnen: windwaarnemingen (eigen vsp, t/m 15:00) duidelijk lager dan Windfinder voor de avond — wijkt af.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Alleen Windfinder (GFS) kijkt zo ver vooruit — en gezien de deze week herhaaldelijk aangetoonde overschatting van Windfinder (en Soarcast) t.o.v. de werkelijkheid, moeten onderstaande cijfers met extra scepsis gelezen worden, al is dat voorbehoud op 4+ dagen vooruit sowieso al aan de orde.

- **Woensdag 16 en donderdag 17 december:** matig-tot-stevig, side-shore zuid/zuidwest (179-215°), **13,2-19,1kts gem., gust 19,4-30,0kts**, golf net onder de Optimaal-drempel (0,85-1,04m / 5,7-6,1s) — een grensgeval Goed/Optimaal beide dagen. **Kans: gemiddeld.**
- **Vrijdag 18 december — meest kansrijke dag van het blok:** wind trekt flink aan, **19,4-28,8kts gem., gust 32,9-49,4kts(!)**, richting blijft side-shore zuid/zuidwest (174-233°) de hele dag, golf 0,94-1,32m/5,9-6,7s. Qua wind/richting een sterke, veilige hoek (geen branding-risico), maar de gust-waarden zijn extreem (windkracht 9-10) — ook als het model zoals gebruikelijk fors te hoog zit, blijft dit waarschijnlijk een stevige dag. **Kans: gemiddeld** — goede papieren, maar met een duidelijke veiligheidskanttekening bij de gust.
- **Zaterdag 19 december:** zeer wisselvallige, snel draaiende wind (161-280°) met een extreme uitschieter (43kts gem./58kts gust rond 16:00) die op een modelartefact of zeer scherpe storingspassage kan wijzen — te onzeker en potentieel te heftig om als bruikbaar te labelen. **Kans: laag** (tenzij dichter bij de tijd een rustiger beeld ontstaat).
- **Zondag 20 en maandag 21 december:** ⚠️ grote wijziging t.o.v. de vorige briefing — richting is nu WNW (260-289°) in plaats van zuid, en dat is **pal aanlandig voor Zandvoort en Wijk aan Zee** met forse golfslag (1,3-1,8m). Dit valt grotendeels in de neutrale pierzone (250-280°) waar geen van beide pieren duidelijk voordeel biedt, met alleen tegen het einde van zondag en op maandagmiddag een lichte verschuiving richting de IJmuiden (Zuidpier)-gunstige hoek (>280°). Wind zelf is fors (20-26kts gem., gust tot 33kts). Per saldo **Slecht-tot-hooguit-grensgeval door de branding**, een stuk minder kansrijk dan de vorige inschatting. **Kans: laag-tot-gemiddeld**, en dit verdient zeker een hercheck dichter bij de tijd gezien de forse draai t.o.v. gisteren.

⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw, en let specifiek op of de forse modeldivergentie van deze week (Windfinder/Soarcast vs. windwaarnemingen) tegen die tijd nog aanhoudt, en of de richtingsdraai voor zondag/maandag 20-21 december bevestigd wordt.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
