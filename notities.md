# 📓 Notities & logboek — wingfoil-briefing

Dit bestand is bedoeld om bij te houden waar de briefing goed zat en waar niet,
zodat `instructies.md` gericht bijgesteld kan worden. Voeg per sessie een
regel toe. Hoe concreter, hoe beter (welke drempel voelde verkeerd, niet
alleen "klopte niet").

## Hoe te gebruiken
1. Na een sessie op het water: voeg hieronder een nieuwe regel toe onder
   "Log".
2. Zodra een patroon zichtbaar wordt (bv. "golfperiode-drempel van 5s voelt
   vaak te streng aan"), zet dat om in een concrete aanpassing van
   `instructies.md` en noteer de wijziging onder "Doorgevoerde aanpassingen".

---

## Log

| Datum | Briefing zei | Werkelijkheid op het water | Vermoedelijke oorzaak | Actie nodig? |
|18-08-2026|Goed (grensgeval met optimaal)|Optimaal|Golfhoogte en tijd tussen golven was voldoende|Ja: Golfhoogte drempel omlaag naar 1m en tijd naar 4,5s|
| | | | | |
| | | | | |

---

## Doorgevoerde aanpassingen aan instructies.md

| Datum | Wijziging | Reden |
|---|---|---|
| _voorbeeld_ | — | — |
| 17-12-2026 | Eenhedenwaarschuwing toegevoegd bij windwaarnemingen.nl (ruwe endpoints in m/s, ×1,944 naar kts) | Eerdere briefings lazen m/s als kts, waardoor windwaarnemingen ~half zo hard leek en de realitycheck ten onrechte concludeerde dat de modellen overschatten |
| | | |

---

## Open vragen / ideeën voor later
- [ ] Screenshot/grafiek van Windwaarnemingen of Soarcast meesturen naar Slack
      — voorlopig geparkeerd; alternatief: routine genereert zelf een
      grafiek (bv. met Python/matplotlib) op basis van de opgehaalde cijfers,
      met de eigen drempelwaarden als lijnen erin, en upload die naar Slack.
- [ ] Getij-informatie (eb/vloed) explicieter meenemen bij de pier-keuze
- [ ] Checken of de golfperiode-drempel (5s) en golfhoogte-drempel (1,1m)
      na een paar weken observatie nog kloppen
- [ ] Overwegen of een vierde categorie "Uitstekend" nuttig is voor de
      allerbeste omstandigheden (bv. wind >20kts + golf >1,3m + optimale hoek)
