# Zendure zenSDK (Gielz) + Forecasting

Wiki for the **Forecasting** extension of [Gielz1986/Zendure-HA-zenSDK](https://github.com/Gielz1986/Zendure-HA-zenSDK). For everything else (other modes, installation of the integration, support), see the [Gielz wiki](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki).

**Current version:** 2026.11.3 · based on Gielz v20261007 · [Changelog (EN)](https://github.com/cardinal808/Zendure-HA-zenSDK-with-Forecasting/blob/main/CHANGELOG.md) · [Changelog (NL)](https://github.com/cardinal808/Zendure-HA-zenSDK-with-Forecasting/blob/main/CHANGELOG.nl.md)

## 🇳🇱 Nederlands

**Belangrijkste functies**

*Basis (vereist)*
- **Dynamisch NOM + Forecasting**: laadt uit het net alleen zoveel als nodig is, op de goedkoopste momenten die lonen. De planner kijkt daarvoor naar je zonvoorspelling, je eigen verbruik en de prijzen van vandaag en morgen.
- **Scenario A/B**: overbruggen tot het goedkope moment of de zon van morgen, of zo vol mogelijk als morgen duurder is.
- **Rendementsfilter en minimale spread**: laadt alleen als het na laad- en ontlaadverlies goedkoper is én het bruto prijsverschil groot genoeg is (zoals bij Gielz).
- **Pad-check**: ziet wanneer de accu leeg raakt en laadt vóór de dure kwartieren die daarna komen; kijkt ook voorbij de nacht, tot de ochtendpiek.
- **Accu sparen in een goedkoop dal en slim vasthouden**: bewaart de lading voor de duurste kwartieren, maar alleen als de zon het niet redt.
- **Leert je huis**: verbruiksprofiel per uur en kwartier (werkdag/weekend), dagverbruik, zelfverbruik van de zon en het gemeten laadvermogen; met een resetknop.
- **Niet terugleveren bij negatieve prijs**: Zendure Pro PV-export uit en/of 1–2 externe omvormers begrenzen, op basis van de echte terugleverprijs.
- **Vooraf ontladen**: maakt vóór een negatief venster ruimte in de accu voor het zon-overschot.
- **Dashboard**: plan in gewone taal, Plan Tijdlijn (36 uur), verzamelde gegevens en verbruiksprofiel.

*Optionele pakketten*
- **Besparing**: wat zon, dynamisch tarief en accu opleveren, plus de terugverdientijd van de accu.
- **[EV](NL-EV)**: de accu ontlaadt niet in de auto; laadsessie 's nachts in de goedkoopste uren of overdag op zon.
- **[HVAC](NL-HVAC)**: de airco niet uit de accu, per modus: niet ontladen of alleen het airco-vermogen aftrekken.
- **[Nordpool](NL-Nordpool)**: de all-in prijssensor voor levering en de kale marktprijssensor voor teruglevering, zonder eigen YAML.
- **[Diagnose-export](NL-Diagnose-export)**: instellingen, sensoren en logs in één JSON-bestand, voor een vraag of issue.

**Pagina's**
- [Hoe de forecasting werkt](NL-Forecasting-werking): het plan, scenario's, rendementsfilter en spread, pad-check, vasthouden, vooraf ontladen, statussen en wat de planner leert
- [Configuratie](NL-Configuratie): stap voor stap instellen, en alle instellingen uitgelegd
- [Dashboard](NL-Dashboard): plan, vandaag, morgen, verzamelde gegevens, verbruiksprofiel, Plan Tijdlijn en Besparing
- [Optionele pakketten](NL-Optionele-pakketten): wat er is, toevoegen en weghalen
- [EV](NL-EV) · [HVAC](NL-HVAC) · [Nordpool](NL-Nordpool) · [Diagnose-export](NL-Diagnose-export)
- [Veelgestelde vragen](NL-Veelgestelde-vragen)

## 🌍 English

**Key features**

*Core (required)*
- **Dynamic NOM + Forecasting**: charges from the grid only as much as needed, at the cheapest moments that pay off, based on your solar forecast, your own usage and today's and tomorrow's prices.
- **Scenario A/B**: bridge to tomorrow's cheap moment or tomorrow's sun, or charge as full as possible when tomorrow is more expensive.
- **Efficiency filter and minimum spread**: charges only when it is cheaper after charge and discharge losses and the gross price difference is large enough (as in Gielz).
- **Path check**: sees when the battery runs empty and charges before the expensive quarters that follow; also looks past the night, up to the morning peak.
- **Save the battery in a cheap dip and smart hold**: keeps the charge for the most expensive quarters, but only when the sun won't make it.
- **Learns your house**: usage profile per hour and quarter (workday/weekend), daily usage, solar self-consumption and measured charging power; with a reset button.
- **No export at negative prices**: turns off Zendure Pro PV export and/or limits 1–2 external inverters, based on the real feed-in price.
- **Pre-discharge**: makes room in the battery ahead of a negative-price window for the solar surplus.
- **Dashboard**: plan in plain language, Plan Timeline (36 hours), collected data and usage profile.

*Optional packages*
- **Savings**: what solar, the dynamic tariff and the battery earn you, plus the battery payback time.
- **[EV](EN-EV)**: the battery does not discharge into the car; charging session at night in the cheapest hours or during the day on solar.
- **[HVAC](EN-HVAC)**: the AC does not run from the battery, per mode: no discharging, or subtract only the AC power.
- **[Nordpool](EN-Nordpool)**: the all-in price sensor for supply and the bare market price sensor for export, without your own YAML.
- **[Diagnostics export](EN-Diagnostics-export)**: settings, sensors and logs in one JSON file, for a question or issue.

**Pages**
- [How the forecasting works](EN-How-forecasting-works): the plan, scenarios, efficiency filter and spread, path check, holding, pre-discharge, states and what the planner learns
- [Configuration](EN-Configuration): step-by-step setup, and all settings explained
- [Dashboard](EN-Dashboard): plan, today, tomorrow, collected data, usage profile, Plan Timeline and Savings
- [Optional packages](EN-Optional-packages): what there is, adding and removing
- [EV](EN-EV) · [HVAC](EN-HVAC) · [Nordpool](EN-Nordpool) · [Diagnostics export](EN-Diagnostics-export)
- [FAQ](EN-FAQ)
