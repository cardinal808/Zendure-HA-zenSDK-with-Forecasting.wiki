# Diagnose-export

*Geldt voor Forecasting 2026.11.8 · optioneel pakket `zendure_export.yaml` (Global: `zendure_export_global.yaml`)*

Doet de planner iets wat je niet verwacht, of wil je een vraag stellen of een issue melden? Met de diagnose-export sla je in één keer alles op wat nodig is om te zien wat er gebeurde: één JSON-bestand op je eigen apparaat.

## Wat erin staat

- versies van de set, van Gielz en van Home Assistant, en welke optionele pakketten actief zijn;
- `meta.ontbrekende_helpers`: verwachte instellingen die niet bestaan (bijvoorbeeld een pakket dat maar half is bijgewerkt), en `meta.ingevuld_maar_bestaat_niet`: ingevulde entiteiten die niet bestaan (bijvoorbeeld een typefout);
- `meta.accumodel` en `meta.planner_rekentijd_s`: welk accumodel de planner gebruikt (`klassiek` of `gedeeld`) en hoe lang de laatste berekening duurde;
- `meta.meldingen`: de meldingen die bovenaan de plan-kaart staan (zie [Dashboard](NL-Dashboard#kop-van-de-sectie-forecasting));
- alle instellingen van de set;
- de stand van alle sensoren van de set, met hun attributen;
- de details van de planner (`sensor.zendure_forecast_plan` en de tijdlijn van het plan: per kwartier laden, accu, verbruik, zon en SOC);
- de verzamelde gegevens: alle tellers en 7-dagen-statistieken met hun attributen;
- de spread-sensoren van Gielz (verschil, gemiddelde goedkope en dure prijs);
- de ingevulde externe sensoren (zonvoorspelling, zonnepanelen, P1, Nord Pool), ook als je meerdere sensoren met een komma hebt ingevuld; de zon-detailvoorspelling van Solcast gaat altijd mee. Bij de Nord Pool-sensor staat `raw_voorbeeld`: het aantal regels van `raw_today` en `raw_tomorrow`, de eerste en laatste regel en of de tijden tekst of datetime zijn (de lijsten zelf zijn te groot);
- de status van de Zendure-automatiseringen;
- drie logs (zie hieronder);
- `flash_schrijfacties`: per dag hoe vaak de Zendure naar *Opslaan in Flash* ging (14 dagen, uit `sensor.zendure_flash_schrijfacties`; regel *Omzetten naar Flash (vandaag)* in het blok). Gielz zet de opslagmodus op Flash als de accu een tijd stilstaat, bv. tijdens vasthouden; tientallen per dag is veel.

**Privacy:** IP-adressen en serienummers worden vervangen door `x.x.x.x` of `***`. Er staan geen wachtwoorden of tokens in de set. Kijk het bestand toch even door voordat je het deelt.

In Home Assistant wordt niets opgeslagen: het script geeft de export als antwoord terug en je browser maakt er een bestand van.

## De logs

Het pakket houdt zelf drie logs bij, zodat de export ook laat zien wat er de afgelopen uren gebeurde:

| Log | Sensor | Inhoud |
|---|---|---|
| **Beslissingen** | `sensor.zendure_diagnose_beslissingen` | Elke regel die de automation en de pakketten in het logboek zetten, met tijd, modus en SOC. De laatste 50. Herhalingen van dezelfde melding (alleen de getallen anders, bijvoorbeeld *Ontladen balanceren* elke 5 seconden) worden samengevoegd tot één regel met van, tot en aantal; de tekst is die van de **laatste** melding in de groep. |
| **Momentopnames** | `sensor.zendure_diagnose_momentopnames` | Elk kwartier: modus, SOC, P1, vermogen van de Zendure, zon, prijs, gepland netladen, HVAC-blokkade, EV-correctie en Quooker-correctie, en sinds 2026.11.9 ook de status van de planner, de bron van de prijzen (`nordpool`, `reserve` of `none`), de actie van het lopende kwartier en of *Dynamisch laden loopt* aan staat. De laatste 24 uur. Zo is een nacht achteraf te volgen met een export van de middag. |
| **Foutmeldingen** | `sensor.zendure_diagnose_fouten` | Waarschuwingen en fouten uit het Home Assistant-log die over deze set gaan. De laatste 20; dezelfde melding wordt samengevoegd tot één regel met van, tot en aantal (plus niveau, logger en bron). Lange meldingen (bijvoorbeeld een templatefout met de hele template erin) houden begin en eind, want de oorzaak staat achteraan. |

Voor de foutmeldingen zet het pakket `system_log: fire_event: true` aan. **Heb je zelf al `system_log:` in `configuration.yaml`?** Haal dan het blok `system_log` onderaan het pakket weg en zet `fire_event: true` in je eigen configuratie. Twee keer `system_log:` geeft een configuratiefout.

## Installeren

1. Zet `zendure_export.yaml` in je `packages`-map en herstart Home Assistant.
2. Voor de downloadknop: installeer [button-card](https://github.com/custom-cards/button-card) via HACS. Alleen dit blok gebruikt button-card; zonder werkt de rest van het dashboard gewoon.

Het blok **Diagnose-export** verschijnt vanzelf op de tab **Configuratie**. De automation hoeft niet aangepast te worden.

## Exporteren

**Met de knop:** tab **Configuratie**, blok **Diagnose-export**, knop **Export downloaden**. Het bestand komt in je downloads, bijvoorbeeld `zendure_export_20261108_1432.json`.

**Zonder button-card, of als downloaden in de app niet lukt:**

1. Ga naar **Ontwikkelhulpmiddelen → Acties**.
2. Kies **Zendure Diagnose Exporteren** (`script.zendure_diagnose_export`).
3. Klik op **Actie uitvoeren**.
4. Kopieer het antwoord en sla het op als tekstbestand.

In de Home Assistant-app op een telefoon lukt downloaden niet altijd. Gebruik dan een browser, of de route via Ontwikkelhulpmiddelen.

## Automatiseringen indelen

In hetzelfde blok staat de knop **Automatiseringen indelen**. Die zet alle automatiseringen van de set in één categorie, **Zendure zenSDK Forecasting** (Instellingen → Automatiseringen), ook Gielz' automatisering *Zendure zenSDK (Gielz)*. Een categorie kan niet in YAML worden vastgelegd, daarom deze knop. Na een update met nieuwe automatiseringen druk je er gewoon nog een keer op.

- Een automatisering waar je zelf al een andere categorie aan gaf, blijft staan; de melding noemt welke.
- Nodig: een beheerder-account en button-card.
- Zonder button-card: Instellingen → Automatiseringen, selectiemodus aan, de automatiseringen aanvinken, **Categorie → Nieuwe categorie**.

## Grootte

Een antwoord van een script mag in Home Assistant maximaal 256 kB zijn. Wordt de export groter, dan vallen eerst de grootste losse attributen weg. De attributen van de planner en de prijzen van Nord Pool (`raw_today`, `raw_tomorrow`) gaan als laatste. `meta.ingekort` in de export noemt wat is weggelaten. Pas als dat niet genoeg is, blijven alleen de namen van de attributen over.

## Wat je ermee kunt

- Meesturen bij een vraag of [issue op GitHub](https://github.com/cardinal808/Zendure-HA-zenSDK-with-Forecasting/issues).
- Zelf het plan narekenen buiten Home Assistant, met de planner-simulatie in de map `tools` van de repository: `planner_sim.py` rekent het plan uit met de standen uit een export, `vergelijk.py` zet twee versies van de planner naast elkaar op dezelfde export. Zie `tools/README.md`. Bijgewerkt voor de planner van 2026.11.7; een NL-export werkt alleen met de NL-planner.

## Engels (Global)

In de Global-versie heet het script `script.zendure_diagnostics_export` (*Zendure Diagnostics Export*), heten de meldingen `meta.notices` en de logsensoren `sensor.zendure_diagnostics_decisions`, `..._snapshots` en `..._errors`. Zie [Diagnostics export (English)](EN-Diagnostics-export).

Zie ook: [Optionele pakketten](NL-Optionele-pakketten) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
