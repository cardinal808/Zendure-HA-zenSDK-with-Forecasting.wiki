# Nord Pool-sensoren

*Geldt voor Forecasting 2026.11.3 · optioneel pakket `zendure_nordpool.yaml` (Global: `zendure_nordpool_global.yaml`)*

Bij een dynamisch contract betaal je voor **levering** meer dan de marktprijs: energiebelasting, de opslag van je leverancier en btw. Voor **teruglevering** krijg je meestal alleen de marktprijs (met of zonder btw). De set heeft daarom twee prijzen nodig:

| Prijs | Gebruikt door | Bevat |
|---|---|---|
| **All-in prijs** (levering) | Gielz *Dynamisch*, de planner, de besparing | marktprijs + energiebelasting + opslag, met btw |
| **Kale marktprijs** (teruglevering) | *Niet terugleveren bij negatieve prijs*, *Vooraf ontladen*, de besparing | marktprijs, met btw |

Dit pakket maakt beide sensoren met de Nord Pool-integratie, met invoervelden voor de bedragen. Je hoeft dus geen eigen YAML voor Nord Pool te schrijven.

## Nodig

- De **Nord Pool**-integratie uit HACS (`custom-components/nordpool`).
- Heb je Nord Pool al zelf in YAML ingesteld met dezelfde instellingen? Haal dat dan weg. Twee keer dezelfde sensor geeft een foutmelding.

## De sensoren

| Sensor | Wat | Invullen bij |
|---|---|---|
| `sensor.nordpool_kwh_nl_eur_5_09_0` | All-in prijs voor levering = (marktprijs + energiebelasting + opslag) × (1 + btw) | **Gielz Configuratie (Dynamisch)**, veld *Dynamisch Nordpool Sensor*. Dit doe je zelf. |
| `sensor.nordpool_kwh_nl_eur_5_10_021` | Kale marktprijs inclusief btw | **Forecasting Configuratie (Negatieve Prijs)**, veld *Marktprijs sensor*. Dit gaat vanzelf (zie hieronder). |

Controleer de namen na een herstart bij **Ontwikkelhulpmiddelen → Statussen**. De namen volgen uit de instellingen in het pakket; verander je die, dan veranderen de namen mee.

**Vergoedt je leverancier de marktprijs zónder btw?** Zet dan in het pakket bij sensor 2 `VAT: False`. De sensor heet dan `sensor.nordpool_kwh_nl_eur_5_10_0`.

**Andere regio dan Nederland?** Pas `region` (en eventueel `currency`) aan. Ook dan veranderen de namen mee.

## Instellen

1. Zet `zendure_nordpool.yaml` in je `packages`-map en herstart Home Assistant.
2. Ga naar tab **Configuratie**, blok **Forecasting Configuratie (Nordpool)**, en vul in, allemaal **zonder btw** (de btw rekent de sensor erbij):

| Instelling | Voorbeeld |
|---|---|
| **Energiebelasting (zonder btw)** | € 0,09161 per kWh (2026; € 0,11085 met btw) |
| **Opslag leverancier (zonder btw)** | Zie je contract, bijvoorbeeld € 0,02 |
| **Btw %** | 21 |

3. Vul bij **Gielz Configuratie (Dynamisch)** de sensor `sensor.nordpool_kwh_nl_eur_5_09_0` in.
4. Laat bij **Forecasting Configuratie (Besparing)** de opslag levering op 0. Met dit pakket geladen is dat veld verborgen: de sensor is al all-in.

Onder *Sensoren* in het blok zie je de all-in prijs, de marktprijs met btw en de terugleverprijs van nu (met opslag en bonus teruglevering).

## Marktprijs sensor automatisch ingevuld

Een automatisering in het pakket vult het veld **Marktprijs sensor** (Forecasting Configuratie (Negatieve Prijs)) in met `sensor.nordpool_kwh_nl_eur_5_10_021`, of `..._5_10_0` met `VAT: False`. Dat gebeurt alleen als het veld **leeg** is: bij het opstarten, als je het veld leegmaakt, of als de sensor beschikbaar wordt.

- Zo laat het veld altijd zien welke sensor gebruikt wordt.
- Vul je zelf een andere sensor in, dan blijft die staan.

## Waarom twee sensoren?

Gebruik je één all-in sensor voor alles, dan wordt teruglevering te hoog gewaardeerd. Een voorbeeld met de bedragen van hierboven:

| | Levering | Teruglevering |
|---|---|---|
| Marktprijs | € 0,106 | € 0,106 |
| + energiebelasting | € 0,092 | – |
| + opslag leverancier | € 0,020 | – |
| Samen, met 21% btw | **€ 0,263** | **€ 0,128** |

Met alleen de all-in sensor zou de set teruglevering waarderen op € 0,263 in plaats van € 0,128. Erger: *Niet terugleveren bij negatieve prijs* zou pas ingrijpen als de all-in prijs onder 0 zakt, dus als de marktprijs onder ongeveer −€ 0,11 komt, in plaats van onder € 0.

## Engels (Global)

In de Global-versie heten de invoervelden `input_number.nordpool_setting_energy_tax`, `..._supplier_markup` en `..._vat_percentage`; de sensoren hebben dezelfde namen. Zie [Nordpool (English)](EN-Nordpool).

Zie ook: [Optionele pakketten](NL-Optionele-pakketten) · [Configuratie](NL-Configuratie#stap-8-niet-terugleveren-bij-negatieve-prijs)
