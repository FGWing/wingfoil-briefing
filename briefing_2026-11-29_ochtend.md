# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_29-11-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** alle drie bronnen rechtstreeks via curl/API opgehaald (geen interactieve browser nodig, consistent met de vorige run). Windfinder: de Astro-forecastpagina leverde dit keer zowel voor vandaag/morgen (hoofdwidget) als voor de preview-cards (dag 3 t/m 10, dus t/m 8 december) volledige uurlijkse wind+golf+getij-data — geen interpolatie nodig deze keer. Soarcast: endpoint `sc/plotPerLocAndUnitReact.php?json&jsonOnly&unit=m/s|deg&location=133&day=0/1/2&forecastToShow=harm`, geen actuele waarnemingen in de dataset van vandaag (alleen "voorspelling"-reeksen gevuld). windwaarnemingen.nl: `database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min actuals t/m 06:10 + uurlijkse vsp terugwerkend/vooruit) en `vsp_mrg_wstats.php?st=IJmuiden2` (morgen + overmorgen t/m 15:00 vsp) — windsnelheid/gust in m/s, omgerekend naar knopen.

**Netto beeld — een zondag (vandaag) die al zijn beste moment vannacht had (01:00, inmiddels gepasseerd) en voor de rest van de dag in een matige, vlagerige categorie blijft hangen, een maandag die pas in de late avond richting Optimaal kruipt, en een dinsdag die de hele dag stevig en stabiel side-shore waait — net onder de golfhoogte-grens voor Optimaal. De drie bronnen lopen dinsdag flink uiteen in de gust (Windfinder tot 33kts, Soarcast en windwaarnemingen ruim lager, 20-24kts) — expliciet geen gemiddelde, zie per dag. In de outlook is woensdag 2 december opnieuw de uitschieter: een groot deel van de dag voldoet letterlijk aan Optimaal.** De Realitycheck van vanochtend laat zien dat zowel het gemiddelde als vooral de gust duidelijk achterblijven bij Windfinder's voorspelling, en dichter bij windwaarnemingen's eigen (lagere) model liggen — gebruik daarom de ondergrens voor de rest van de dag.

---

## ⚡ Snel overzicht
- **Zondag:** **Matig** (±07:00-13:00)
- **Maandag:** **Goed** (grensgeval, richting Optimaal) (±17:00-22:00)
- **Dinsdag:** **Goed** (grensgeval, richting Optimaal) (±16:00-22:00)
- **Beste dag in de 7 dagen erna:** woensdag 2 december — grote delen van de dag voldoen letterlijk aan Optimaal, duidelijk de sterkste dag van het hele dag 4-9-blok.

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (04:00-06:10, windwaarnemingen.nl/IJmuiden, omgerekend m/s→kts): **gem. 12,0-12,9 kts**, gust **16,3-18,2 kts**, richting **162-167° (ZZO, side-shore/licht aflandig)**.
- Was voorspeld: windwaarnemingen's eigen uurlijkse vsp voor 04:00/05:00/06:00 zag **12,6 / 11,1 / 11,7 kts gem.** (gust 20,8 / 19,0 / 17,5 kts), richting 165/170/167°. Windfinder (GFS) voorspelde voor diezelfde uren juist fors hoger: **13,7-13,6 kts gem., 22,5-22,9 kts gust**.
- Conclusie: het gemiddelde loopt licht **ACHTER** bij windwaarnemingen's eigen vsp (-0,6 tot +0,3kts, dus ongeveer conform) maar duidelijk **ACHTER** bij Windfinder (-0,7 tot -1,7kts), en de gust loopt het hele venster **ACHTER** bij beide bronnen, het sterkst bij Windfinder (actuele gust 16,3-18,2kts tegen Windfinder's 22,5-22,9kts voorspeld, een verschil van 5-6,5kts). Richting komt vrijwel exact overeen met de voorspelling. Rest-van-de-dag inschatting: **naar onder bijgesteld**, vooral voor de gust. Windwaarnemingen's eigen (lagere) vsp voor de rest van de dag blijkt een veel betere gids dan Windfinder's GFS-cijfers — ga voor de rest van de dag uit van de windwaarnemingen-bandbreedte (gem. 9-12kts, gust 15-18kts) in plaats van Windfinder's hogere cijfers (gem. tot 17,5kts, gust tot 29kts).

---

## 📅 Komende 72 uur

### Zondag — Matig
- Windfinder (ForecastSection, hourly GFS): wind **7,0-17,5 kts gem.** (hoogste punt 01:00 's nachts, al gepasseerd; daarna geleidelijk dalend door de dag), gust **9,4-29,2 kts**, richting overwegend **side-shore (163-196°)**, kort aanlandig (265°) in de late avond bij zeer zwakke wind (7,0kts). Golf **0,55-0,75m**, periode **4,75-6,48s** (ruim boven 5s behalve het laatste uur).
- Soarcast (Harmonie, IJmond): structureel hoger — **7,0-22,4 kts gem., gust 10,7-29,7 kts**, richting 159-247° (vergelijkbaar patroon, 2-5kts boven Windfinder).
- windwaarnemingen.nl (eigen Harmonie-vsp, IJmuiden, hele dag): sluit het dichtst aan bij de actuals van vanochtend — **5,6-17,5 kts gem., gust 11,3-26,6 kts**, richting 158-250°; voor de resterende ochtend/middag duidelijk lager dan Windfinder (zie Realitycheck).
- Netto — het sterkste moment van de dag (01:00, 17,5kts/29,2kts) is al gepasseerd. Voor de rest van de dag: de Realitycheck wijst uit dat zowel het gemiddelde als vooral de gust lager uitvallen dan Windfinder voorspelt, en dichter bij windwaarnemingen's eigen (lagere) lijn liggen. Daarmee valt de ochtend/vroege middag (±07:00-13:00) in de **Matig**-categorie (wind <15kts met gust <19kts, golf <1,1m), zonder het vlagerige grensgeval dat Windfinder's hogere cijfers zouden suggereren. De middag/avond zakt verder weg (11,1-9,0kts) en wordt tegen de avond **Slecht** (gust <16 én gem <14 vanaf ±19:00), met een kort aanlandig uitje om 19:00 dat door de zwakke wind irrelevant is.
- Pier-logica: niet van toepassing (de enige aanlandige periode is te zwak en de golf te laag, <0,8m, om relevant te zijn).
- Getij: laagwater ±02:27 (0,39m), hoogwater ±06:50 (1,89m), laagwater ±14:38 (0,21m), hoogwater ±19:05 (2,18m).
- Beste venster: **±07:00-13:00** — wind 10-14 kts (Windfinder/Soarcast hoger, windwaarnemingen en de Realitycheck wijzen op de onderkant), gust 15-20 kts (zie Realitycheck voor de correctie naar onder), richting 164-186° (side-shore). Zwak maar bruikbaar moment van een overwegend matige dag.

### Maandag — Goed (grensgeval, richting Optimaal)
- Windfinder (ForecastSection, hourly): wind **8,9-14,5 kts gem.** (geleidelijk stijgend door de dag), gust **15,5-25,3 kts**, richting de hele dag **side-shore (184-203°)**. Golf bouwt op van **0,56m** 's nachts naar **0,88-0,91m** in de avond, periode stijgt van **4,3s naar 5,9-6,0s** (periode haalt de 5s-grens pas vanaf ±13:00, hoogte komt nooit boven 1,1m).
- Soarcast (Harmonie, IJmond): hoger door de hele dag — **10,1-18,3 kts gem., gust 13,8-22,9 kts**, richting 172-203° (vergelijkbaar patroon, 1-5kts boven Windfinder in het gemiddelde).
- windwaarnemingen.nl (eigen Harmonie-vsp, IJmuiden, hele dag): laagste van de drie — **8,7-13,0 kts gem., gust 13,6-18,5 kts**, richting 172-199°; vooral in de gust een flink verschil met Windfinder (tot 7kts lager) — expliciet vermelden, niet middelen.
- Netto — alle drie bronnen bevestigen de stijgende lijn en de stabiele side-shore richting. Ochtend/vroege middag blijft **Matig/vlagerig grensgeval** (wind net onder 14kts, gust wisselend 16-23kts afhankelijk van bron). Vanaf ±17:00 komt het gemiddelde bij Windfinder in de 14-25kts-band, blijft de richting ideaal side-shore, en nadert de periode de 6s — maar de golf blijft net onder de 1,1m-Optimaal-grens (max 0,91m). Netto **Goed, grensgeval** voor de avond — had Optimaal kunnen zijn met iets meer golfhoogte. Let op de brede spreiding in de gust tussen bronnen voor dit venster.
- Pier-logica: niet van toepassing (windrichting de hele dag side-shore, niet aanlandig).
- Getij: laagwater ±03:16 (0,42m), hoogwater ±07:50 (1,8m), laagwater ±15:29 (0,2m), hoogwater ±20:14 (2,11m).
- Beste venster: **±17:00-22:00** — wind 13,5-14,5 kts (Soarcast tot 18,3 kts), gust 18,5 kts (windwaarnemingen) tot 25,3 kts (Windfinder) — brede spreiding, richting 184-188° (side-shore), golf 0,88-0,91m / periode 5,9-6,0s.

### Dinsdag — Goed (grensgeval, richting Optimaal)
- Windfinder (ForecastSection, hourly): wind **14,4-17,8 kts gem.** (stabiel hoog, de hele dag binnen de optimale band), gust **27,1-32,9 kts**, richting de hele dag stabiel **side-shore (178-194°)**. Golf **0,94-1,06m** (oplopend, net onder de 1,1m-Optimaal-grens), periode **6,03-6,56s** (ruim boven de 5s-grens).
- Soarcast (Harmonie, IJmond, data t/m 15:00): gemiddelde vergelijkbaar/iets hoger — **14,4-18,5 kts gem.**, maar de gust duidelijk **lager** dan Windfinder — **20,6-24,1 kts**, richting 171-186°. Grote modeldivergentie in de gust (Windfinder 27-33kts vs Soarcast 21-24kts) — expliciet vermelden, niet middelen.
- windwaarnemingen.nl (eigen Harmonie-vsp, IJmuiden, data t/m 15:00): laagste van de drie — **11,3-13,8 kts gem., gust 17,1-20,8 kts**, richting 172-183°.
- Netto — alle drie bronnen zijn het eens over de richting (stabiel side-shore) en de algemene trend (een sterke, stabiele dag), maar lopen flink uiteen in de absolute waarden: Windfinder voorspelt zowel het hoogste gemiddelde als de hoogste gust, windwaarnemingen juist het laagste van beide, Soarcast zit voor het gemiddelde ertussenin maar heeft de laagste gust samen met windwaarnemingen. Neem voor de planning het midden: wind waarschijnlijk 13-17kts, gust 20-28kts. De golf blijft de hele dag net onder de 1,1m-Optimaal-grens. Netto **Goed, grensgeval richting Optimaal** — de hele dag door, geen uitgesproken beste moment; lichte voorkeur voor de avond omdat de golf dan het hoogst is.
- Pier-logica: niet van toepassing (richting de hele dag side-shore, niet aanlandig).
- Getij: laagwater ±04:17 (0,46m), hoogwater ±08:53 (1,73m), laagwater ±16:29 (0,22m), hoogwater ±21:28 (2,06m).
- Beste venster: **±16:00-22:00** — wind 15,1-17,8 kts (Windfinder; windwaarnemingen lager, zie boven), gust 28,6-32,9 kts (Windfinder; Soarcast/windwaarnemingen beduidend lager — zie modeldivergentie hierboven), richting 178-184° (side-shore), golf 1,03-1,06m / periode 6,55s — net onder Optimaal.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Windfinder (GFS, enige bron zo ver vooruit) voor **woensdag 2 december t/m maandag 7 december**. Dit keer leverde de forecastpagina voor alle dagen in dit blok volledige golfdata (geen interpolatie nodig).

- **Woensdag 2 december** (dag 4): **14,2-18,6 kts gem.** overdag (hoog en stabiel), gust **21,0-34,3 kts**, richting overdag side-shore (**186-202°**). Golf **1,11-1,23m**, periode **6,0-6,7s** — ruim boven de Optimaal-drempel. Van ±01:00 tot ±13:00 voldoet dit letterlijk aan **Optimaal**: wind in band, side-shore, golf >1,1m én periode ≥5s. Vanaf ±16:00 zwenkt de richting naar **311-333° (NW, aanlandig)** bij iets afnemende wind (14,2-16,6kts) en golf die rond 1,16-1,21m blijft — nog altijd fors. Pier-logica van toepassing voor deze avondzwenking: richting NW + golf ≥0,8m → **IJmuiden (Zuidpier) rustiger**.
- **Donderdag 3 december** (dag 5): **5,8-12,7 kts gem.** (sterkst vroeg in de nacht, neemt daarna snel af), gust **9,1-18,5 kts**, richting **329-339° (NW/NNW)** 's nachts, draaiend naar side-shore/noord overdag. Golf **0,83-1,16m** (afnemend door de dag), periode **6,15-6,40s**. 's Nachts (01:00-04:00: 11,4-12,7kts, gust 16,9-18,5kts, golf 1,16m, richting licht aanlandig/side-shore): **Goed(b)**, een prima nachtvenster. Pier-logica van toepassing: richting NW/NNW (licht aanlandig) + golf ≥0,8m → **IJmuiden (Zuidpier) rustiger**. Vanaf ±07:00 valt de wind terug en wordt de rest van de dag **Slecht**.
- **Vrijdag 4 december** (dag 6): **5,4-8,4 kts gem.**, gust **5,4-15,2 kts** — duidelijk te zwak. Golf nog behoorlijk (0,50-0,77m) maar irrelevant zonder wind. **Slecht**.
- **Zaterdag 5 december** (dag 7): **7,7-9,9 kts gem.**, gust **12,4-17,4 kts**, golf **0,30-0,47m** — zwakke, vlakke dag. Rond 19:00 een kort **Matig**-moment (9,9kts/17,4kts), voor het overige **Slecht**.
- **Zondag 6 december** (dag 8): **8,3-8,9 kts gem.**, gust **13,1-14,6 kts**, golf **0,25-0,29m** — constant te zwak. **Slecht**.
- **Maandag 7 december** (dag 9): **2,2-7,4 kts gem.**, gust **3,2-11,2 kts**, golf **0,26-0,33m** — kalvend naar vrijwel windstil in de middag. **Slecht**.

**Beste dag: woensdag 2 december** — duidelijk de sterkste en stabielste dag van de hele dag 4-9-periode, met een venster van ±12 uur (01:00-13:00) dat letterlijk aan de Optimaal-criteria voldoet, en een avond die dankzij de pierbescherming bij IJmuiden ook nog goed bruikbaar blijft. Kans: **hoog**. Donderdagnacht 3 december is een secundair alternatief dankzij golf en pierbescherming, al met duidelijk zwakkere wind (Goed(b)). Vrijdag t/m maandag (4-7 december) is nagenoeg windstil — niet de moeite. ⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
