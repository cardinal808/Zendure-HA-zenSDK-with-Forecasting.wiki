# Optionele pakketten

*Geldt voor Forecasting 2026.11.5 · gebaseerd op Gielz v20261113*

De set bestaat uit een **basis** die je altijd nodig hebt en vijf **optionele pakketten**. Een optioneel pakket voegt één functie toe. Laat je het weg, dan werkt de rest gewoon: de automation, de planner en het dashboard werken met en zonder de optionele pakketten.

## Wat staat waar

In de repository staan de bestanden in twee mappen:

| Map in de repository | Inhoud |
|---|---|
| `Dutch (NL) Integration/packages` | De basis: `zendure_gielz1986_nl.yaml`, `zendure_forecasting.yaml` en `zendure_negatieve_prijs.yaml`. |
| `Dutch (NL) Integration/optional packages` | De optionele pakketten: `zendure_besparing.yaml`, `zendure_ev.yaml`, `zendure_hvac.yaml`, `zendure_nordpool.yaml` en `zendure_export.yaml`. |

In Home Assistant komt alles in **één** map: je eigen `packages`-map. Wat daar staat, wordt geladen.

Bovenaan elk bestand, direct onder de versiekop, staat `# VEREIST PAKKET` of `# OPTIONEEL PAKKET` (met wat het pakket nodig heeft). Zo zie je in je eigen map meteen wat je mag weglaten.

## Overzicht

| Pakket | Bestand | Wat het doet | Nodig | Zonder dit pakket |
|---|---|---|---|---|
| **Besparing** | `zendure_besparing.yaml` | Tab Besparing: wat zon, dynamisch tarief en accu opleveren, en de terugverdientijd van de accu. | card-mod voor de opmaak (aanbevolen) | De tab Besparing toont alleen een melding. |
| **[EV](NL-EV)** | `zendure_ev.yaml` | De accu ontlaadt niet in de auto; optioneel een laadsessie 's nachts of overdag. | Vermogensmeting van de lader (bv. Shelly 1PM); voor een laadsessie ook een schakelaar | De accu kan in de auto ontladen, en het laden telt mee in het verbruiksprofiel. |
| **[HVAC](NL-HVAC)** | `zendure_hvac.yaml` | De airco draait niet uit de accu, per airco-modus instelbaar. | Een `climate.*`, vermogenssensor of schakelaar van de airco; voor aftrekken een vermogensmeting | De accu ontlaadt gewoon als de airco draait. |
| **[Nordpool](NL-Nordpool)** | `zendure_nordpool.yaml` | Twee Nord Pool-sensoren: de all-in prijs voor levering en de kale marktprijs voor teruglevering. | De Nord Pool-integratie (HACS) | Je stelt de Nord Pool-sensor(en) zelf in. |
| **[Diagnose-export](NL-Diagnose-export)** | `zendure_export.yaml` | Eén JSON-bestand met instellingen, sensoren en logs, om mee te sturen bij een vraag of issue. | button-card (HACS) voor de downloadknop | Geen export. |

De Engelse (Global) versies heten `zendure_savings_global.yaml`, `zendure_ev_global.yaml`, `zendure_hvac_global.yaml`, `zendure_nordpool_global.yaml` en `zendure_export_global.yaml`.

## Een pakket toevoegen

1. Kopieer het bestand uit de map `optional packages` op GitHub naar je eigen `packages`-map (dezelfde map als `zendure_gielz1986_nl.yaml`).
2. **Herstart** Home Assistant. Sjabloon-entiteiten herladen is niet genoeg: er komen nieuwe helpers bij.
3. Het blok met de instellingen verschijnt vanzelf op de tab **Configuratie**, bijvoorbeeld *Forecasting Configuratie (EV)*.

## Een pakket weghalen

Haal het bestand uit je `packages`-map en herstart Home Assistant. De functie staat dan uit en het blok verdwijnt van het dashboard.

**Let op bij Besparing:** opslag en bonus teruglevering staan sinds 2026.11.3 in `zendure_negatieve_prijs.yaml`. Haal je `zendure_besparing.yaml` weg, dan blijven die velden dus werken; je vult ze in bij *Forecasting Configuratie (Negatieve Prijs)*.

## Welke pakketten zijn geladen?

Op de tab **Configuratie** staat de kaart **Optionele pakketten**. Per pakket zie je:

- ✅ geladen of ➖ niet geïnstalleerd;
- het bestand;
- wat het pakket doet.

Ook `sensor.forecasting_versie` heeft een attribuut `pakketten` met de actieve optionele pakketten. Dat staat ook in de [diagnose-export](NL-Diagnose-export).

## Upgraden van een versie vóór 2026.11.3

Vóór 2026.11.3 stonden de optionele pakketten in dezelfde map als de basis. Kopieer je nu alleen de nieuwe map `packages`, dan blijven je oude optionele bestanden in je eigen map staan.

- Vervang `zendure_besparing.yaml`, `zendure_ev.yaml`, `zendure_hvac.yaml` en `zendure_export.yaml` door de versies uit `optional packages`, of haal ze weg als je ze niet gebruikt.
- Vervang `zendure_besparing.yaml` en `zendure_negatieve_prijs.yaml` altijd **samen**. Een oude `zendure_besparing.yaml` naast de nieuwe `zendure_negatieve_prijs.yaml` definieert opslag en bonus teruglevering dubbel, en dan start Home Assistant de configuratie niet.
- Gebruikte je de complete set: `input_boolean.hvac_tonen_op_dashboard` bestaat niet meer en kan weg. Er is geen aparte complete set meer.

Zie ook: [Configuratie](NL-Configuratie) · [Dashboard](NL-Dashboard) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
