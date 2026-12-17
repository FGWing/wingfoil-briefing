# 🌊 Wingfoil-briefing Zandvoort–Wijk aan Zee
_17-12-2026 · Avondbriefing_

⚠️ **Correctie eenheden windwaarnemingen.nl:** de ruwe data-endpoints (`database/vsp_vdg_wstats.php` / `database/vsp_mrg_wstats.php`) leveren windsnelheid in **m/s**, niet in knopen (de site rekent in de browser om met ×3,6/1,852 ≈ ×1,944). In eerdere briefings zijn deze waarden als knopen gelezen, waardoor windwaarnemingen structureel ~half zo hard leek als Windfinder/Soarcast. Omgerekend zit windwaarnemingen juist dicht bij Soarcast (beide KNMI Harmonie). Ook de "realitycheck" van vanochtend klopt daardoor niet: de nacht van 16 op 17 december was gemeten ~22kts (11,2-11,6 m/s), dus de stevige Windfinder/Soarcast-voorspelling kwam wél uit. Vanaf deze briefing alles in knopen omgerekend.

Windfinder (GFS) en Windfinder-golfdata via het ingebedde `fcData`-blok (ws/wg in m/s, omgerekend naar kts). Soarcast via `plotPerLocAndUnitReact.php` (unit=m/s en deg, omgerekend). Let op: in december is het licht van ~08:45 tot ~16:30 — vensters hieronder zijn op daglicht afgestemd.

---

## ⚡ Snel overzicht
- **Vrijdag:** Goed (12:00-16:30)
- **Zaterdag:** Goed, grensgeval met Optimaal (09:00-14:00, buiig met gusts tot ~30kts)
- **Zondag:** Slecht (pal aflandig en te zwak)
- **Beste dag in de 7 dagen erna:** woensdag 23 december (maar hooguit Matig; kans laag)

---

## 📅 Komende 72 uur

### Vrijdag — Goed
- Beste venster: **12:00-16:30** — wind 14-17 kts, gust 19-27 kts, richting 170-188° (side-shore)
- Golven: 0,78-0,85m / 6,2-6,7s (onder de 1,1m-drempel → geen Optimaal)
- Bronnen: Windfinder 16-17kts/26-27 gust · Soarcast 14-16kts/18-20 gust · windwaarnemingen 12-15kts/19-21 gust → eens over 's middags 14-16kts; gust bij Windfinder duidelijk hoger dan de twee Harmonie-bronnen
- Getij: hoogwater 09:58, laagwater 17:55

### Zaterdag — Goed (grensgeval met Optimaal)
- Beste venster: **09:00-14:00** — wind 16-23 kts, gust 24-33 kts, richting 150-168° (side-shore tot licht aflandig)
- Golven: 0,88-0,91m / 6,3-6,6s (net onder 1,1m → grensgeval)
- Na 14:00 zakt de wind naar 12-14kts. Gusts 28-33kts rond 10:00-13:00: buiig, groot verschil tussen gemiddeld en gust.
- Bronnen: Windfinder 19-20kts/29-33 gust · Soarcast 20-23kts/26-31 gust · windwaarnemingen 16-19kts/24-30 gust → alle drie eens
- Getij: laagwater 06:32, hoogwater 11:05

### Zondag — Slecht
- Geen venster: 's ochtends 12-13 kts (gust 20-22) uit 124-131° = **pal aflandig** (de wind waait je van de kust af), 's middags zakt het naar 4-10 kts
- Golven: 0,3-0,6m / 5,3-5,9s
- Bronnen: Windfinder 12-13kts aflandig · windwaarnemingen (t/m 07:00) 10-13kts 132-150° → eens · Soarcast valt buiten de 3-dagen-reeks

---

## 🔭 Kans op mooie sessies daarna (dag 4-9)
**Flinke wijziging t.o.v. vanochtend:** het stevige ZZO-venster dat Windfinder voor dinsdag 22 december zag (16-18kts) is helemaal verdwenen; nu nog maar ~7kts. Maandag 21 t/m zaterdag 26 december blijft alles zwak (0-10kts). **Woensdag 23 december** is relatief het best: NNW 10kts (gust ~16), side-shore, met een golf van ~1,0m / 6,5s. Dat is hooguit Matig (grensgeval met Slecht). Rond kerst is het nagenoeg windstil; pas laat op zaterdag 26 december begint de wind uit het ZZW weer wat aan te trekken. **Kans: laag.**
⚠️ Onzeker op 4+ dagen — check dichter bij de tijd opnieuw.

---
_Bronnen: Windfinder (GFS) · Soarcast (KNMI Harmonie) · windwaarnemingen.nl (KNMI, IJmuiden)_
