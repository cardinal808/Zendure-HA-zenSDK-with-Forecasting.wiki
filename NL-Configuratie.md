# Configuratie

*Geldt voor Forecasting 2026.11.1 · gebaseerd op Gielz v20261007*

## Modus kiezen

Kies op het tabblad **Zendure** de modus **Dynamisch NOM + Forecasting**. In alle andere modi rekent de planner wel door, maar laadt hij niet; het dashboard meldt dan dat het plan een simulatie is.

## Configuratie (Forecasting)

Op het tabblad **Configuratie**, blok **Configuratie (Forecasting)**:

| Instelling | Wat het doet | Advies |
|---|---|---|
| **Zon resterend vandaag sensor** | Entiteit (kWh) met de zon die vandaag nog verwacht wordt. | Solcast: `sensor.solcast_pv_forecast_forecast_remaining_today`. Forecast.Solar werkt ook, maar zonder detail per half uur (zie hieronder). |
| **Zon morgen sensor** | Entiteit (kWh) met de verwachte zon voor morgen. | Solcast: `sensor.solcast_pv_forecast_forecast_tomorrow`. |
| **Zonnepanelen productie sensor (totaal kWh)** | Een oplopende totaalteller van je zonnepanelen. Daarmee berekent hij het zelfverbruik en het dagverbruik. | Bijvoorbeeld de energieteller van je omvormer (SolarEdge, Enphase, …). Wh en MWh worden automatisch omgerekend. |
| **Batterij laadmarge %** | Extra buffer bovenop het verwachte batterijgebruik, als percentage van de accucapaciteit. Vangt fouten in de voorspelling op. | 10% is een goed midden. Hoger: minder kans op dure inkoop, maar vaker onnodig laden (met verlies). Lager: scherper, meer risico. |
| **Betrouwbaarheid zonvoorspelling %** | De zonvoorspelling wordt met dit percentage vermenigvuldigd. 0 = 100%. | 80% als je voorspelling vaak te optimistisch is. Zet hem op 100% als hij goed klopt. |
| **Niet ontladen in goedkoop dal** | Houdt de accu vast tijdens een goedkoop dal als er nog bijgeladen moet worden (zie [Hoe de forecasting werkt](NL-Forecasting-werking#goedkoop-dal-ontladen-vasthouden-optioneel)). De pad-check houdt er rekening mee. | Aan als je prijzen een duidelijk dal en duidelijke pieken hebben. |

**Waarom Solcast?** Solcast geeft per half uur een voorspelling (`detailedForecast`). Daarmee weet de planner wanneer de zon je verbruik gaat dekken, en dat gebruikt de pad-check. Zonder detail rekent hij met zonsopkomst + 3 uur. Ook de rij "Zon" in de Plan Tijdlijn heeft de detailvoorspelling nodig.

## Configuratie (Besparing)

Op het tabblad **Configuratie**, blok **Configuratie (Besparing)**. Vul all-in prijzen per kWh in (inclusief energiebelasting en btw).

| Instelling | Wat het doet |
|---|---|
| **Vast tarief levering** | De leveringsprijs van een vast of variabel contract, om mee te vergelijken. |
| **Vast tarief teruglevering** | De terugleverprijs bij dat contract. Bij volledige saldering gelijk aan levering. |
| **Dynamisch opslag levering** | Opslag bovenop de prijs uit de Nord Pool-sensor. Is je sensor al all-in, laat dit op 0. |
| **Dynamisch opslag teruglevering** | Vast bedrag per kWh bij teruglevering; negatief als de leverancier iets inhoudt. |
| **Dynamisch bonus teruglevering %** | Percentage van de marktprijs dat er bij teruglevering bijkomt, alleen als die prijs positief is. |
| **Accu aanschafprijs** | Wat de accu met omvormer en installatie kostte. Nodig voor de terugverdientijd. |
| **Accu al terugverdiend (vóór de meting)** | Optioneel: wat de accu opbracht vóórdat deze meting begon. |
| **Totaal opnieuw beginnen** | Zet alleen het totaal op nul; dag, maand en jaar lopen door. |

De besparing telt vanaf het moment dat het pakket draait; eerdere periodes worden niet achteraf berekend.

## Wat niet (meer) ingesteld hoeft te worden

| Wat | Hoe het nu gaat |
|---|---|
| Zelfverbruik zon | Berekend vanaf dag 1 uit je eigen metingen. |
| Standaard dagverbruik | Berekend vanaf ongeveer 2 uur na installatie; elke dag nauwkeuriger. |
| P1-tellers | Automatisch herkend: SlimmeLezer/ESPHome DSMR (`sensor.energy_consumed_tariff_1/2`, `sensor.energy_produced_tariff_1/2`), HomeWizard P1 (`sensor.p1_meter_energy_import/export`) en de DSMR-integratie. |
| Rendement | Uit RTE totaal van Gielz. |
| Werkdag of weekend | Maandag tot en met vrijdag, of de Workday-integratie als die er is. |

## Instellingen van Gielz die de forecasting gebruikt

| Instelling (Gielz) | Gebruik in de forecasting |
|---|---|
| **Max. oplaadvermogen** | Vermogen waarmee in een laadslot uit het net geladen wordt; bepaalt hoeveel kWh een slot oplevert. |
| **Max. ontlaadvermogen** | Wordt gebruikt in de Plan Tijdlijn. |
| **Minimale spread** | Minimaal prijsverschil voor scenario B en voor een laadslot (na verlies). |
| **15-minuten-prijzen** | Rekenen per kwartier of per uur. |
| **Nord Pool-sensor** | De prijzen van vandaag en morgen (ook voor de besparing). |
| **Min./max. laadpercentage** | Bepalen de bruikbare capaciteit van de accu. |

## Configuratie (Dashboard)

- **Forecasting Tonen Op Dashboard**: toont of verbergt de forecasting-secties en de configuratieblokken voor Forecasting en Besparing.
- De algemene **helpteksten** van Gielz gelden ook voor de forecasting- en besparingssecties.

## Vaste waarden

Bovenaan de planner in `zendure_forecasting.yaml` staan vaste waarden met het voorvoegsel `c_`, met uitleg erbij. Bijvoorbeeld de drempel om te beginnen met laden (0,3 kWh), de minimale grootte van een gat voor de pad-check (15 minuten, 0,2 kWh) en de startwaarden. Je hoeft ze normaal niet aan te passen.

## Recorder

Sluit de grafieksensor uit van de recorder. De attributen zijn groter dan de limiet van de recorder (16 kB), en de historie heb je niet nodig:

```yaml
recorder:
  exclude:
    entities:
      - sensor.zendure_forecast_grafiek
```

Daarna is een herstart van Home Assistant nodig.

Zie ook: [Hoe de forecasting werkt](NL-Forecasting-werking) · [Dashboard](NL-Dashboard) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
