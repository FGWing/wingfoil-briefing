# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_03-12-2026 · Ochtendbriefing_

⚠️ **Technische kanttekening:** alle drie bronnen rechtstreeks via API/endpoints opgehaald (geen handmatige navigatie). Windfinder: dag 1-2 uit de gerenderde pagina (`/forecast/zandvoort_south_beach`, richting via de `alt`-tekst op de wind-/golfpijl-iconen, bv. `alt="86.52°"`); dag 3 t/m 9 uit de ingebedde `ForecastDataInit`-JSON op diezelfde pagina (GFS, tot 9 dagen vooruit — geen aparte Superforecast-fetch nodig, want die dekt zelf maar 3 dagen). Soarcast: de grafiekdata zelf opgehaald via `/sc/plotPerLocAndUnitReact.php?json&jsonOnly&unit=...&location=133&day=today/tomorrow/dayaftertomorrow` (wind in kts, richting apart in graden). windwaarnemingen.nl: `database/vsp_vdg_wstats.php?st=IJmuiden1` (vandaag, 10-min actuals t/m 06:10 + uurlijkse vsp) en `database/vsp_mrg_wstats.php?st=IJmuiden2` (morgen + overmorgen t/m 15:00).

**Netto beeld — drie uitgesproken zwakke/windstille dagen voor de deur.** Vandaag (donderdag) draait de wind in de loop van de nacht van zuidwest naar oost/oost-noordoost en blijft de hele dag te zwak voor een goede sessie (gem. 4-11,6kts, gust tot ~15kts) — een grensgeval net onder de Matig-drempel, dus Slecht maar niet ver verwijderd van Matig. Vrijdag is duidelijker Slecht (4-7,7kts) en zaterdag nagenoeg windstil. De Realitycheck laat zien dat de actuele metingen bij IJmuiden duidelijk harder lopen dan windwaarnemingen's eigen voorspelling, maar goed in lijn liggen met Windfinder/Soarcast — gebruik dus die laatste twee als leidraad voor de rest van de dag; de classificatie (Slecht) verandert daardoor niet. In de outlook (dag 4-9) is het beeld tot en met dinsdag 8 december zwak, maar vanaf woensdag 9 december bouwt een westelijke stroming op die op **donderdag 10 december** en **vrijdag 11 december** voor duidelijk sterkere wind (12-17kts, gust tot 25-28kts) en goede golven (1,0-1,2m/6s+) zorgt — met als kanttekening dat de richting dan aanlandig is (west/westnoordwest), dus de pier-keuze (Wijk aan Zee resp. IJmuiden) relevant wordt.

---

## ⚡ Snel overzicht
- **Donderdag:** **Slecht** (grensgeval met Matig, hele dag te zwak)
- **Vrijdag:** **Slecht**
- **Zaterdag:** **Slecht** (nagenoeg windstil)
- **Beste dag in de 7 dagen erna:** donderdag 10 december — duidelijk de sterkste en meest aanhoudende wind van het blok (12-17kts gem., gust tot ~25kts) met goede golven (1,0-1,2m/6s+), al is de richting aanlandig (west), waardoor Wijk aan Zee de rustigere kant is.

---

## ⏰ Realitycheck vandaag
- Laatste actuele uren (04:00-06:10, windwaarnemingen.nl/IJmuiden, omgerekend m/s→kts): **gem. 5,0kts (04h) → 9,1kts (05h) → 9,6kts (06h)**, dus duidelijk toenemend; gust **6,7 → 11,0 → 11,7kts**; richting draaiend van zeer wisselvallig (28,8-97°, NNO/OOST) naar stabieler ONO (62-77°) tegen 06:00.
- Was voorspeld voor diezelfde uren: windwaarnemingen's eigen vsp zag voor 04h-06h slechts **3,1-3,9kts gem.** (gust **5,4-5,8kts**), richting 77-112°. Windfinder (GFS) voorspelde voor 04h/07h **5-9kts gem., 7-12kts gust**, richting 59-70°. Soarcast (Harmonie) had voor deze vroege uren geen daglicht-datapunten (grafiek begint om 08:00), maar het eerste punt (08:00: 8kts/gust 10,2kts, richting 62°) sluit goed aan bij de net-voor-06:10 waargenomen trend.
- Conclusie: het gemiddelde loopt duidelijk **VOOR** op windwaarnemingen's eigen (lage) voorspelling (+4 à +6kts), maar komt juist goed overeen met **Windfinder** (en met Soarcast's eerste daglicht-punt). Richting komt ook beter overeen met Windfinder (59-70°) dan met windwaarnemingen's eigen vsp (77-112°) voor dit tijdstip. Rest-van-de-dag inschatting: **bijgesteld** — ga uit van het Windfinder/Soarcast-niveau (8-11,6kts gem., gust 10-15kts) in plaats van windwaarnemingen's eigen lagere lijn. Dit verandert de classificatie niet: ook op het hogere niveau blijft gust onder 16kts en gemiddelde onder 14kts, dus **Slecht** blijft staan — wel een grensgeval, dicht bij de Matig-drempel.

---

## 📅 Komende 72 uur

### Donderdag — Slecht
- Windfinder (3-uurlijks, hele dag): wind **4-9 kts gem.**, gust **7-14 kts**, richting draait 's nachts snel van zuidwest (200°) via zuid/oost naar oost-noordoost, en rond het ochtenduur geleidelijk van side-shore (±59-65°) naar licht aflandig (±70-77°) en later pal aflandig (±85-99°). Golf **0,4-0,7m**, periode **5-6s** (ruim onder de Optimaal-drempel).
- Soarcast (Harmonie, IJmond, enkel daglicht 08:00-17:00): iets hoger — **8-11,6 kts gem., gust 10,2-15,2 kts**, richting 62-102° (zelfde geleidelijke draai naar pal aflandig, bevestigt het beeld).
- windwaarnemingen.nl (eigen Harmonie-vsp, IJmuiden, hele dag): **3,1-9,7 kts gem., gust 5,4-15,0 kts**, richting 66-123°; de Realitycheck wijst uit dat de actuals dit keer duidelijk boven deze eigen voorspelling uitkomen — gebruik dus de Windfinder/Soarcast-cijfers.
- Netto — alle drie bronnen zijn het eens over de richting (geleidelijke draai naar pal aflandig) en over het feit dat het gemiddelde de hele dag onder de 14kts-grens blijft en de gust onder 16kts (zelfs op het hoogste, Soarcast-niveau: 11,6kts/15,2kts) → **Slecht**, maar een grensgeval dat dicht tegen de Matig-drempel aan zit (vooral rond het middaguur/vroege middag, wanneer wind en gust het hoogst zijn).
- 🌊 Piervoorkeur: niet van toepassing (richting (licht) aflandig, niet aanlandig; golf ook ruim onder 0,8m).
- Getij: hoogwater ±23:42 (gisteravond, 2,0m, nog net aflopend), laagwater ±07:06 (0,4m), hoogwater ±10:59 (1,7m), laagwater ±18:58 (0,2m).
- Bronnen: Windfinder Slecht · Soarcast Slecht (hoger) · windwaarnemingen.nl Slecht (lager, zie Realitycheck) → eens over classificatie en richting, wijkt af in absolute niveaus.

### Vrijdag — Slecht
- Windfinder (3-uurlijks, hele dag): wind **4-7 kts gem.**, gust **4-10 kts**, richting stabiel pal aflandig tot licht aflandig (**85-112°**). Golf zwak **0,2-0,4m**, periode **5-7s**.
- Soarcast (Harmonie, IJmond, 08:00-17:00): vergelijkbaar — **5-7,7 kts gem., gust 6,8-10,4 kts**, richting 78-121° (zelfde aflandige beeld).
- windwaarnemingen.nl (eigen vsp, hele dag): **4,5-7,2 kts gem., gust 7,4-11,1 kts**, richting 77-123°.
- Netto — alle drie bronnen zijn het eens: een zwakke, aflandige bries die de hele dag ruim onder de Slecht-drempel (gust<16 ÉN gem<14) blijft. Golf te laag om iets te compenseren. **Slecht**, de hele dag, duidelijker dan donderdag.
- 🌊 Piervoorkeur: niet van toepassing (richting aflandig, golf ruim onder 0,8m).
- Getij: hoogwater ±23:42 (gisteravond), laagwater ±08:02 (0,4m), hoogwater ±12:05 (1,7m), laagwater ±20:00 (0,2m).
- Bronnen: Windfinder Slecht · Soarcast Slecht · windwaarnemingen.nl Slecht → eens.

### Zaterdag — Slecht
- Windfinder/GFS (ingebedde data, hele dag): wind **1-5,2 kts gem.**, gust **1,2-9,6 kts**, richting overdag pal aflandig tot licht aflandig (**114-149°**, ZO), 's nachts kort en zwak draaiend naar noord/noordoost. Golf zeer laag en afnemend **0,13-0,21m**, periode **5,4-7,1s**.
- Soarcast (Harmonie, IJmond, 08:00-15:00): iets hoger — **4,2-6,5 kts gem., gust 6,7-9,0 kts**, richting 124-154° (ZO/ZZO, bevestigt het beeld, iets meer richting side-shore tegen de middag).
- windwaarnemingen.nl (eigen vsp, hele dag t/m 15:00): tussenin — **2,7-5,1 kts gem., gust 5,6-9,3 kts**, richting 111-150°.
- Netto — alle drie bronnen zijn het eens: een zeer zwakke, nagenoeg windstille dag, aflandig tot licht side-shore. Golf veel te laag. **Slecht**, de zwakste van de drie dagen.
- 🌊 Piervoorkeur: niet van toepassing (richting aflandig/side-shore, golf ruim onder 0,8m).
- Getij: hoogwater ±00:44 (2,0m), laagwater ±08:55 (0,4m), hoogwater ±13:03 (1,8m), laagwater ±21:02 (0,25m).
- Bronnen: Windfinder Slecht · Soarcast Slecht (hoger) · windwaarnemingen.nl Slecht (tussenin) → eens over classificatie en richting.

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
Windfinder (GFS, enige bron zo ver vooruit) voor **zondag 6 december t/m vrijdag 11 december**.

- **Zondag 6 december** (dag 4): **4,4-8,6 kts gem.**, gust **5,0-15,1 kts**, richting draaiend van noordoost (±45-73°) naar steeds meer oost/west tegen de avond. Golf zwak **0,11-0,32m**. Wind blijft de hele dag te zwak. **Slecht**.
- **Maandag 7 december** (dag 5): **3,1-7,6 kts gem.**, gust **4,1-13,0 kts**, piek 's nachts (±01:00), richting draait van noordoost naar noord/noordwest tegen de avond. Golf oplopend naar **0,35-0,43m**, periode rond 5,8-7,1s. Nog steeds te zwak. **Slecht**.
- **Dinsdag 8 december** (dag 6): wind bouwt overdag op — **5,2-13,4 kts gem.**, gust **8,3-20,3 kts** (duidelijk gustier dan de dagen ervoor), richting draait van zuidwest/west (±245-293°, dus steeds meer aanlandig) naar westnoordwest/noordwest tegen de avond. Golf blijft echter laag (**0,41-0,59m**, onder de pier-logica-drempel van 0,8m). Grensgeval Matig/Goed rond het middaguur (hoge gust maar gemiddelde net onder 14-15kts en golf te laag voor meer), daarbuiten **Slecht/Matig**.
- **Woensdag 9 december** (dag 7): wind valt terug — **1,4-7,4 kts gem.**, gust **1,4-13,0 kts**, richting overdag zuid/zuidoost (±147-258° via een brede draai), golf oplopend naar **0,41-0,99m** tegen de avond. Wind blijft te zwak om het oplopende golfbeeld te benutten. **Slecht**.
- **Donderdag 10 december** (dag 8): duidelijke opbouw — **6,7-16,6 kts gem.**, gust **9,3-24,7 kts**, richting vrij stabiel west/westzuidwest (**240-261°**) — dat is aanlandig (zowel bij Zandvoort als, nog sterker, bij IJmuiden's pierzone). Golf **1,01-1,22m**, periode **5,8-6,4s** — ruim boven de Optimaal-golfdrempel. Qua wind/golf is dit grensgeval **Goed/Optimaal**, maar de aanlandige richting houdt het op **Goed** (mooiste venster ±13:00-22:00, 13-17kts/gust 20-26kts). 🌊 Piervoorkeur: windrichting 240-261° valt in de ~170-250°-zuidwestbucket → **Wijk aan Zee** rustiger (Noordpier breekt de golfslag); bij vloed (hoogwater ±16:34) wel zwaardere shorebreak, ook aan de beschutte kant.
- **Vrijdag 11 december** (dag 9): wind blijft hoog maar wordt gustier — **10,5-17,4 kts gem.**, gust **17,2-28,5 kts** (grote spreiding tussen gem. en gust, minder controleerbaar), richting draait verder door naar west/westnoordwest (**278-303°**) — vrijwel pal aanlandig bij Zandvoort. Golf **1,04-1,14m**, periode **6,5-6,7s**. Grensgeval **Goed**, met name 's avonds (19:00-22:00) sterk maar erg vlagerig. 🌊 Piervoorkeur: richting 278-303° valt in de ~280-360°-bucket → **IJmuiden** (Zuidpier) rustiger — let op: dit is het spiegelbeeld van donderdag.

**Beste dag: donderdag 10 december** — de meest aanhoudende en best beheersbare sterke wind van het blok, met golven die ruim boven de Optimaal-drempel liggen; vrijdag 11 december is een goede tweede optie maar met fors hogere en minder voorspelbare vlagen. Beide dagen hebben aanlandige wind, dus de pierkeuze (Wijk aan Zee donderdag, IJmuiden vrijdag) is relevant. Kans op een mooie sessie: **gemiddeld tot hoog** voor deze twee dagen, **laag** voor de rest van het blok (zondag t/m woensdag). ⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie, IJmond) · windwaarnemingen.nl (KNMI, IJmuiden)_
