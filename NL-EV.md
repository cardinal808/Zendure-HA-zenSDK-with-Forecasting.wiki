# Elektrische auto (EV)

*Geldt voor Forecasting 2026.11.5 · optioneel pakket `zendure_ev.yaml` (Global: `zendure_ev_global.yaml`)*

Laad je een elektrische auto thuis, dan ziet de Zendure het laden van de auto als verbruik van het huis. In een NOM-modus probeert hij dat uit de accu te leveren: je 11 kWh gaat dan in een paar uur de auto in, en voor de avondpiek is er niets meer over. Dit pakket voorkomt dat.

## Voor wie

Voor een lader **zonder eigen slimme aansturing**:

- een grannylader (stekker in het stopcontact);
- een wallbox achter een slimme schakelaar.

Je hebt een **vermogensmeting** van de lader nodig, bijvoorbeeld een Shelly 1PM of Pro 1PM in de groep van de lader. Wil je ook een **laadsessie** plannen, dan moet de lader aan en uit kunnen, bijvoorbeeld met de schakelaar van diezelfde Shelly.

Heb je een slimme wallbox met eigen planning (bijvoorbeeld via de app van de fabrikant), dan kun je alleen de vermogensmeting gebruiken. Dan ontlaadt de accu niet in de auto; de planning laat je aan de wallbox.

## Wat het pakket doet

### 1. De accu ontlaadt niet in de auto

Dit werkt **altijd** zodra de vermogenssensor is ingevuld, ook zonder laadsessie.

`sensor.ev_ontlaad_correctie` is het laadvermogen van de auto zodra dat boven de drempel komt (standaard 300 W). De NOM-ontlaadblokken in de automation trekken dat af van de P1-meter. De accu ziet dan alleen het verbruik van het huis; de auto laadt uit het net of uit de zon.

**Voorbeeld.** Het huis gebruikt 600 W en de auto laadt met 2.300 W. De P1-meter ziet 2.900 W. Zonder dit pakket ontlaadt de accu 2.400 W (zijn maximum). Met dit pakket rekent de automation met 2.900 − 2.300 = 600 W: de accu levert 600 W voor het huis en de auto komt uit het net.

### 2. Het laden van de auto telt niet mee als verbruik

Het pakket telt het laden van de auto apart (`sensor.ev_geladen_totaal`, `sensor.ev_geladen_uit_zon_totaal` en de 7-daagse cijfers). De planner haalt dat uit:

- het verbruiksprofiel per uur en per kwartier;
- het gemiddelde dagverbruik;
- het zelfverbruik van de zon.

Een avond waarop de auto 20 kWh laadt, maakt het verwachte verbruik van het huis dus niet ineens veel hoger. Zonder dit pakket zou de planner de volgende weken op die avonden te veel laden.

### 3. Laadsessie (optioneel)

Met een ingevulde **schakelaar** kun je de auto gepland laden. Kies het **laadmoment** en vul de **benodigde energie** in.

| Laadmoment | Wat er gebeurt |
|---|---|
| **Uit** | Geen laadsessie. De lader blijft aan; punt 1 en 2 werken gewoon. |
| **Nacht (goedkoopste uren)** | De lader gaat alleen aan in de goedkoopste prijsslots tot **Klaar om**. Zijn de prijzen van morgen nog niet bekend, dan rekent hij met het patroon van vandaag en plant hij opnieuw zodra ze er zijn (rond 14:00). Zonder prijzen laadt hij direct. |
| **Overdag (zon)** | De lader staat aan zolang de zon op is, tot de benodigde energie geladen is of de zon ondergaat. Kies je dit na zonsondergang, dan geldt de volgende dag. |

Bij **Overdag** trekt de planner de kWh die de auto nog nodig heeft af van het verwachte zon-overschot voor de accu. Komt de accu daardoor tekort, dan laadt de planner dat tekort op het goedkoopste moment uit het net. *Plan vandaag* op de tab Zendure toont een regel over de kWh die de auto overdag nog van de zon vraagt.

**Klaar:** is de benodigde energie geladen of is de tijd voorbij, dan gaat het laadmoment terug naar **Uit** en gaat de lader weer aan.

**Voorbeeld.** Je komt om 18:00 thuis en wilt morgen om 07:30 30 kWh in de auto. Kies *Nacht (goedkoopste uren)*, vul 30 kWh in en zet *Klaar om* op 07:30. Bij 2,3 kW is dat ongeveer 13 uur laden. Het pakket kiest de 53 goedkoopste kwartieren tussen nu en 07:30 en zet de lader alleen dan aan.

> **Let op:** niet elke auto hervat het laden vanzelf als de stroom terugkomt. Test dat eerst: zet de schakelaar met de hand uit en na een minuut weer aan, en kijk of de auto verder laadt.

## Instellen

Tab **Configuratie**, blok **Forecasting Configuratie (EV)**. Het blok verschijnt vanzelf zodra het pakket geladen is.

| Instelling | Wat het doet | Voorbeeld |
|---|---|---|
| **Laadmoment** | Uit, Nacht (goedkoopste uren) of Overdag (zon). Zie hierboven. | Nacht |
| **Benodigde energie (kWh aan het stopcontact)** | Hoeveel er geladen moet worden. Gemeten aan het stopcontact, dus inclusief het laadverlies van de auto. | 30 kWh |
| **Klaar om (00:00 = 07:00)** | Alleen bij *Nacht*: wanneer de auto klaar moet zijn. | 07:30 |
| **Vermogenssensor lader (W of kW)** | De vermogensmeting van de lader. Verplicht. | `sensor.shelly_lader_power` |
| **Schakelaar lader (optioneel)** | De schakelaar die de lader aan- en uitzet. Nodig voor een laadsessie. | `switch.shelly_lader` |
| **Laadvermogen kW (0 = 2,3 kW)** | Waarmee de laadsessie rekent om te bepalen hoeveel kwartieren nodig zijn. | 0 (grannylader 10 A), of 3,7 / 11 bij een wallbox |
| **Drempel W (0 = 300 W)** | Onder dit vermogen telt de lader niet als *laden*. Voorkomt dat het stand-byverbruik van de lader wordt afgetrokken. | 0 |

Zonder schakelaar berekent het pakket wel het laadplan, maar zet het de lader niet aan of uit. Het dashboard toont dan een waarschuwing.

## Op het dashboard

In het blok **Forecasting Configuratie (EV)**:

- badge **Laadplan**: *Uit*, *Laden*, *Wachten* of *Klaar*;
- badge **Auto**: het laadvermogen van nu;
- tijdens een laadsessie: hoeveel er geladen is, tot wanneer, en per laadblok de tijd, ongeveer hoeveel kWh en de gemiddelde prijs;
- als de auto nu laadt: hoeveel vermogen er van de P1-meter wordt afgetrokken.

## Entiteiten

| Entiteit | Wat |
|---|---|
| `sensor.ev_laadvermogen` | Het laadvermogen van de auto (W), uit de vermogenssensor. |
| `sensor.ev_ontlaad_correctie` | Wat de automation van de P1-meter aftrekt: het laadvermogen boven de drempel, anders 0. |
| `sensor.ev_laadplan` | Uit / Laden / Wachten / Klaar, met attributen `laden_nu`, `laadblokken`, `geladen_kwh`, `eind`, `overdag_kwh` en `prijzen_morgen_bekend`. |
| `sensor.ev_geladen_totaal`, `sensor.ev_geladen_uit_zon_totaal` | Totaalteller van het laden, en het deel uit zon. |
| `sensor.ev_geladen_7_dagen`, `sensor.ev_geladen_uit_zon_7_dagen` | Hetzelfde over 7 dagen; gebruikt door de planner. |

De knop **Verbruiksgegevens resetten** (Forecasting Configuratie (Basis)) wist ook de historie van de EV-tellers.

## Engels (Global)

Dezelfde functie heet in de Global-versie `zendure_ev_global.yaml`, met onder andere `input_select.ev_charge_moment` (*Off*, *Night (cheapest hours)*, *Daytime (solar)*), `input_text.ev_power_sensor`, `input_text.ev_charger_switch` en `sensor.ev_discharge_correction`. Zie [EV (English)](EN-EV).

Zie ook: [Optionele pakketten](NL-Optionele-pakketten) · [HVAC](NL-HVAC) · [Hoe de forecasting werkt](NL-Forecasting-werking)
