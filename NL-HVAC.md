# Airco (HVAC)

*Geldt voor Forecasting 2026.11.3 · optioneel pakket `zendure_hvac.yaml` (Global: `zendure_hvac_global.yaml`)*

Een airco of warmtepomp kan uren achter elkaar 1–2 kW vragen. In een NOM-modus levert de accu dat, en 's winters is de accu dan leeg voordat de avondpiek begint. Met dit pakket bepaal je per airco-modus of de airco uit de accu mag draaien.

## Wat het pakket doet

1. Het pakket kijkt **wat de airco doet**: Uit, Stand-by, Verwarmen, Koelen, Drogen, Ventileren of Auto.
2. Per modus kies je of de airco **uit de accu mag**. Standaard mag dat in geen enkele modus.
3. Mag het niet, dan kies je met **Aanpak** wat er gebeurt:
   - **Niet ontladen**: de accu ontlaadt helemaal niet zolang de airco draait.
   - **Airco niet uit accu**: de accu voedt de rest van het huis gewoon; alleen het vermogen van de airco wordt van de P1-meter afgetrokken.
4. Met een vermogensmeting telt het verbruik van de airco in die tijd **niet mee** in het verbruiksprofiel van de planner.

Laden, uit zon of uit het net, werkt altijd gewoon door.

**Stand-by telt niet.** Staat de airco op temperatuur (de climate-entiteit meldt `hvac_action: idle`), dan ontlaadt de accu gewoon.

### Voorbeeld: per seizoen

- **Zomer:** de airco koelt, en dat valt samen met veel zon. Zet **Koelen** aan: de airco mag uit de accu, die toch weer volloopt.
- **Winter:** de airco verwarmt, en er is weinig zon. Laat **Verwarmen** uit: de accu bewaart zijn lading voor de dure uren, de airco draait op netstroom.

## Aanpak: Niet ontladen of Airco niet uit accu

| | Niet ontladen | Airco niet uit accu |
|---|---|---|
| Wat de accu doet als de airco niet uit de accu mag | Ontlaadt niet. Het hele huis draait op het net (of de zon). | Ontlaadt voor de rest van het huis; de airco draait op het net (of de zon). |
| Hoe | `binary_sensor.hvac_ontladen_geblokkeerd` gaat aan; de NOM-ontlaadblokken slaan het ontladen over. | `sensor.hvac_ontlaad_correctie` is het vermogen van de airco; de NOM-ontlaadblokken trekken dat af van de P1-meter, net als bij de [auto](NL-EV). |
| Nodig | Een HVAC sensor. | Ook een **vermogensmeting** van de airco. Zonder meting geldt *Niet ontladen*. |

**Voorbeeld.** Het huis gebruikt 500 W, de airco 1.400 W. De P1-meter ziet 1.900 W.

- *Niet ontladen*: de accu levert 0 W. Je koopt 1.900 W in.
- *Airco niet uit accu*: de automation rekent met 1.900 − 1.400 = 500 W. De accu levert 500 W en je koopt 1.400 W in.

*Airco niet uit accu* is dus bijna altijd beter: de accu blijft je gewone verbruik dekken. *Niet ontladen* is de standaard, omdat het zonder vermogensmeting werkt.

## Instellen

Tab **Configuratie**, blok **Forecasting Configuratie (HVAC)**. Het blok verschijnt vanzelf zodra het pakket geladen is.

| Instelling | Wat het doet |
|---|---|
| **HVAC sensor** | De airco. Een `climate.*` (aanbevolen: dan is de modus bekend), een vermogenssensor (W of kW) of een `switch.*`. Leeg = functie uit. |
| **Drempel vermogen W (0 = 50 W)** | Alleen bij een vermogenssensor als HVAC sensor: boven dit vermogen telt de airco als *Aan*. |
| **Vermogen sensor** | De vermogensmeting voor *Airco niet uit accu* en het apart tellen. W of kW, bijvoorbeeld een Shelly, of een kWh-teller (zie hieronder). Leeg = de HVAC sensor, als dat een vermogenssensor is. |
| **Aanpak als de airco niet uit de accu mag** | *Niet ontladen* (standaard) of *Airco niet uit accu*. |
| **Airco uit de accu toestaan bij:** Verwarmen, Koelen, Drogen, Ventileren, Auto | Per modus: aan = de airco mag in die modus uit de accu. |
| **Duur uur (in elke modus)** | Aan = in de duurste periodes van Gielz (`sensor.dynamisch_duurste_periode` = Ja) mag de airco in elke modus uit de accu. Dan is opgeslagen stroom juist het goedkoopst. |

Bij een vermogenssensor of schakelaar als HVAC sensor is de modus onbekend. De airco staat dan *Aan* of *Uit*, en *Aan* telt altijd als *niet uit de accu*.

### Een kWh-teller als vermogensmeting

Heeft je airco alleen een energieteller (bijvoorbeeld *Energieverbruik totaal* van de airco-integratie), vul die dan in bij **Vermogen sensor**. Het pakket berekent het vermogen uit de stappen van de teller (`sensor.hvac_vermogen_uit_teller`):

- laatste stap gedeeld door de tijd sinds de vorige stap, of sinds de airco aanging;
- komt er geen nieuwe stap, dan zakt het vermogen mee;
- 0 als de airco uit of in stand-by staat;
- tot de eerste stap na het aangaan geldt het vermogen van de vorige keer.

Het vermogen loopt zo een paar minuten achter. Neem de **totaalteller**, niet een teller per cyclus of per dag.

## Op het dashboard

Onder *Status* in het blok:

| Regel | Betekenis |
|---|---|
| **Airco modus** | Uit, Stand-by, Verwarmen, Koelen, Drogen, Ventileren, Auto of Aan. |
| **Airco actief** | Draait de airco echt (niet uit en niet in stand-by)? |
| **Airco vermogen** | De vermogensmeting, als die er is. |
| **Airco niet uit accu** | Aan = de airco mag nu niet uit de accu. |
| **Afgetrokken van P1** | Wat de automation nu van de P1-meter aftrekt (alleen bij *Airco niet uit accu*). |
| **Ontladen geblokkeerd** | Aan = de accu ontlaadt nu helemaal niet. |
| **Apart geteld (7 dagen)** | Airco-verbruik dat de planner de afgelopen 7 dagen buiten het verbruiksprofiel hield. |
| **Reden** | In gewone taal waarom, bijvoorbeeld *Verwarmen: accu ontlaadt voor het huis, niet voor de airco (1400 W)*. |

## Verbruik apart tellen

Zolang de airco niet uit de accu mag, telt zijn verbruik niet mee in:

- het verbruiksprofiel per uur en per kwartier;
- het gemiddelde dagverbruik;
- het zelfverbruik van de zon.

Dat werkt in beide aanpakken, maar alleen met een vermogensmeting. De planner rekent zo niet met stroom die de accu toch niet levert: anders zou hij op koude dagen te veel laden voor een airco die toch uit het net draait.

De tellers: `sensor.hvac_apart_totaal`, `sensor.hvac_apart_uit_zon_totaal` en de 7-daagse cijfers `sensor.hvac_apart_7_dagen` en `sensor.hvac_apart_uit_zon_7_dagen`. De knop **Verbruiksgegevens resetten** wist ook deze tellers.

## Upgraden van de complete set

- De tijden *Alleen laden vanaf/tot* zijn vervallen: je stelt nu per modus in.
- De schakelaar *HVAC Instellingen Tonen* (`input_boolean.hvac_tonen_op_dashboard`) bestaat niet meer en kan weg.
- Na de update geldt de aanpak *Niet ontladen*, zoals voorheen.

## Engels (Global)

In de Global-versie heten de belangrijkste entiteiten `input_text.hvac_sensor`, `input_text.hvac_power_sensor`, `input_select.hvac_approach` (*No discharging*, *AC not from battery*), `sensor.hvac_mode`, `binary_sensor.hvac_not_from_battery` en `sensor.hvac_discharge_correction`. Zie [HVAC (English)](EN-HVAC).

Zie ook: [Optionele pakketten](NL-Optionele-pakketten) · [EV](NL-EV) · [Hoe de forecasting werkt](NL-Forecasting-werking)
