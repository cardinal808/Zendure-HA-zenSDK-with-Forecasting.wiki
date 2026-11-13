# Veelgestelde vragen

*Geldt voor Forecasting 2026.11.5 · gebaseerd op Gielz v20261113*

## Het plan

**De status staat op "Niet gunstig", maar de accu is leeg. Klopt dat?**
Meestal wel. Er is geen enkel laadslot meer dat na het laad- en ontlaadverlies goedkoper is dan direct inkopen, of het prijsverschil is kleiner dan je minimale spread. Het huis koopt dan direct in, en dat is goedkoper. De regel **Plan** legt uit wat er gebeurt en wanneer er weer gepland wordt (na middernacht of na 14:00).

**Waarom laadt hij niet in het goedkoopste uur van de nacht?**
Mogelijke redenen:
- Het is na verlies niet goedkoper dan de uren waarin je die energie gebruikt.
- Het prijsverschil is kleiner dan de minimale spread.
- De zon dekt het verbruik op tijd.
- De accu redt het tot het volgende goedkope moment.
- Het is nu goedkoper dan de nacht: dan laadt hij al 's middags voor de ochtendpiek (pad-check voorbij de nacht).

De pad-check plant alleen laadslots die **vóór** een duur gat liggen en lonen.

**Waarom laadt hij 's middags al voor de ochtendpiek van morgen?**
Zodra de prijzen van morgen bekend zijn, kijkt de pad-check tot de zon van morgen het verbruik dekt. Is laden nu goedkoper dan in de nacht én (na verlies) goedkoper dan inkopen in de ochtendpiek, dan laadt hij nu. Zie [Pad-check voorbij de nacht](NL-Forecasting-werking#voorbij-de-nacht).

**Er wordt niets gepland terwijl Gielz 30% spread toont.**
Vóór 2026.11.3 telde de planner het verlies dubbel. Sinds 2026.11.3 toetst hij de minimale spread op het bruto prijsverschil, net als Gielz. Had je de spread daarom verlaagd (bijvoorbeeld naar 3–6%), zet hem dan terug op je gewone waarde.

**"Nog uit het net laden" toont veel kWh, maar er zijn weinig slots gepland.**
Dat getal is de energiebalans tot het *overbruggen tot*-moment. Gepland wordt alleen wat loont; de rest koopt het huis direct in, of wordt na middernacht gepland, als de prijzen van de nieuwe dag meetellen.

**De accu ontlaadt 's nachts niet, terwijl de prijs niet laag is.**
Dat is *vasthouden tussen laadslots* (onderdeel van slim vasthouden). Ligt er later een laadslot en is de prijs nu lager dan dat slot na verlies, dan levert de accu nu niet: wat hij nu levert, moet daar met verlies weer worden bijgeladen. *Prijs nu* op het dashboard legt het uit. Zie [Slim vasthouden](NL-Forecasting-werking#vasthouden-tussen-laadslots).

**De regel Planning zegt "zonder bijladen leeg rond 08:21", maar er is laden gepland.**
Klopt: die regel rekent bewust zónder bijladen. Hij laat zien hoe groot het tekort zou zijn, en daarna wat er daarom geladen wordt en hoeveel ruimte vrij blijft voor de zon. Het moment waarop de accu mét het plan leeg raakt, staat bij *Plan*.

**Waarom laadt hij de accu ineens tot 100%?**
Kalibratieladen: de accu heeft 14 dagen (of je eigen drempel) geen 100% gehaald. De Zendure kalibreert en balanceert alleen bij 100%. De regel **Kalibratie** onder *Plan* toont het. Uitzetten met **Kalibratieladen uit**. Zie [Kalibratieladen](NL-Forecasting-werking#kalibratieladen).

**Hoe vaak moet de accu tot 100%?**
Zendure noemt geen vast interval. Advies: elke 1 tot 2 weken, uiterlijk elke 30 dagen (Gielz' *Laatste Kalibratie* toont tot 28 dagen een duim omhoog). Standaard laadt de planner na 14 dagen.

**Ik heb "Niet ontladen in goedkoop dal" aan, maar in de zomer ontlaadt de accu toch in het dal. Klopt dat?**
Ja. De accu houdt alleen vast als er nog uit het net bijgeladen moet worden. Redden de accu en de zon het samen, dan zou vasthouden betekenen dat je netstroom koopt terwijl de accu daarna toch weer volloopt met zon. Dat is ook in een dal zonde.

**Op het dashboard staat "accu leeg om 21:20", maar de accu houdt vast voor de ochtend.**
Sinds 2026.11.3 houdt *accu leeg* rekening met de zon, slim vasthouden en vooraf ontladen, net als het plan zelf. Zie je dit nog, controleer dan of je het nieuwe dashboard hebt geplakt.

**Ontlaadt vooraf ontladen de accu ook als de zon de accu al kan vullen?**
Alleen voor het deel dat niet past. Voorbeeld: het venster brengt 8 kWh overschot; zonder ingevulde betrouwbaarheid telt dat voor 75%, dus moet er 6 kWh ruimte zijn. Is de accu na de nacht 80% vol (2,2 kWh ruimte bij 11 kWh), dan ontlaadt hij tot ongeveer 45%. Is er al 6 kWh ruimte, of laadt de zon de accu vóór het venster toch weer vol, dan doet hij niets. Zie [Vooraf ontladen](NL-Forecasting-werking#vooraf-ontladen-voor-negatieve-prijzen-optioneel).

## Gegevens

**De verbruikslijn in de tijdlijn is een vlakke lijn.**
Het verbruiksprofiel wordt nog geleerd. Per uur van de dag zijn 3 werkdag- of 2 weekendmetingen nodig. Tot dan rekent hij met je gemiddelde dagverbruik. Het profiel per weekdag heeft 3 weken nodig om volledig mee te tellen; tot dan wordt het gemengd met werkdag of weekend.

**Gemeten laadvermogen staat veel lager dan mijn echte laadvermogen.**
Tot 2026.11.5 telden ook de balanceer-staart aan het eind van een lading en, met zon van een andere omvormer, laden uit zon mee. De planner plant dan te veel kwartieren. Oude metingen vallen binnen 14 dagen weg. Sneller: Ontwikkelhulpmiddelen → Acties, `recorder.purge_entities` met `entity_id: sensor.forecast_netladen_vermogen` en `keep_days: 0`, en ongeveer 15 seconden later `statistics.reload`. Tot de volgende netlading rekent de planner met je ingestelde laadvermogen.

**Hoe weet ik welke betrouwbaarheid de planner nu gebruikt?**
Met een maandwaarde ingevuld toont *Forecasting Configuratie (Basis)* *Betrouwbaarheid zonvoorspelling nu (maandwaarde)*. Het attribuut `betrouwbaarheid_bron` van `sensor.zendure_forecast_plan` zegt *Maand (nov)*, *Algemeen* of *Niet ingevuld (100%)*.

**De netcijfers bij Verzamelde gegevens wijken af van het energiedashboard.**
Kijk naar de bron achter "Net". Staat daar *P1-meter (kWh-tellers)* of je eigen tellers, dan zijn de cijfers gelijk aan die van het energiedashboard, behalve de eerste week na een update: de oude waarden lopen dan nog uit het 7-daagse venster. Staat er *Berekend uit vermogen*, dan is je P1-meter niet herkend. Vul dan je eigen kWh-tellers in bij *Forecasting Configuratie (Basis)* (zie [Configuratie](NL-Configuratie#eigen-net-tellers-alleen-als-nodig)).

**Mijn zonproductie of gemiddeld gebruik over 7 dagen is veel te hoog.**
Waarschijnlijk een sprong in de zonnepanelen-teller vóór 2026.11.3 (een andere sensor ingevuld, of een teller die even 0 meldde). Sinds 2026.11.3 telt de set alleen de toename, dus nieuwe sprongen tellen niet meer mee. Druk één keer op **Verbruiksgegevens resetten** om de oude historie te wissen.

**"Historie beschikbaar: 0 van 7 dagen" en de planner rekent met startwaarden.**
Controleer of `sensor.forecast_teller_zon_productie` een waarde heeft. Na een herstart 's nachts wacht de teller tot de omvormer een waarde geeft. Zonder zonnepanelen telt de historie van net-import en accu laden.

**Het rendement is lager of hoger dan ik verwacht.**
De planner gebruikt **RTE totaal** van Gielz: alle kWh eruit gedeeld door alle kWh erin. Dat is energie-gewogen en betrouwbaarder dan de 24-uursgemiddelden van de efficiëntie, die te laag uitvallen. De energie die nu in de accu zit, telt als "erin, nog niet eruit". Over een langere periode valt dat weg.

**Telt het laden van mijn auto mee als verbruik?**
Zonder het [EV-pakket](NL-EV) wel: dan ontlaadt de accu ook in de auto en lijkt je verbruik op laaddagen veel hoger. Met het EV-pakket en een vermogensmeting niet.

## Negatieve prijs

**"Niet terugleveren" grijpt pas in bij een flink negatieve prijs.**
Je Nord Pool-sensor is waarschijnlijk all-in (met energiebelasting en opslag). Vul bij **Marktprijs sensor** een sensor met de kale marktprijs in, of gebruik het [Nordpool-pakket](NL-Nordpool): dat vult hem vanzelf in.

**Ik heb een Zendure Pro, maar "PV-export uitschakelen bij negatieve prijzen" ontbreekt.**
Die regel is alleen zichtbaar bij een Zendure met zon-ingangen (Pro, Plus of Hyper). Staat hij er niet, ook na een herstart, dan staat het oude dashboard nog in Home Assistant. Plak het nieuwe dashboard via de Raw configuratie-editor.

## Optionele pakketten

**Welke pakketten heb ik nodig?**
Vereist zijn `zendure_gielz1986_nl.yaml`, `zendure_forecasting.yaml` en `zendure_negatieve_prijs.yaml`. De rest is optioneel. Zie [Optionele pakketten](NL-Optionele-pakketten).

**Na de update start Home Assistant de configuratie niet.**
Waarschijnlijk staat er een oude `zendure_besparing.yaml` naast de nieuwe `zendure_negatieve_prijs.yaml`. Vervang beide samen. Kopieerde je alleen de nieuwe map `packages`, vervang dan ook je oude optionele bestanden door die uit `optional packages`.

**Hoe stuur ik mijn gegevens mee bij een vraag?**
Met de [diagnose-export](NL-Diagnose-export): één JSON-bestand met instellingen, sensoren en logs.

## Updaten

**Moet ik Home Assistant herstarten na een update?**
Kijk in de [changelog](https://github.com/cardinal808/Zendure-HA-zenSDK-with-Forecasting/blob/main/CHANGELOG.nl.md) bij **Upgraden**. Vaak is het herladen van de **Sjabloon-entiteiten** genoeg. Bij nieuwe helpers, integratiesensoren of de recorder-instelling is een herstart nodig.

**Na de update zie ik de nieuwe velden niet.**
Het dashboard staat in Home Assistant zelf; een herstart werkt het niet bij. Plak het nieuwe dashboard via **Dashboard bewerken → Raw configuratie-editor**.

**De Plan Tijdlijn blijft op "Loading…" staan.**
- Na het herladen van de sjabloon-entiteiten rekent de planner pas bij het volgende kwartier. Druk op **Herberekenen** of wacht even.
- Controleer of `sensor.zendure_forecast_grafiek` het attribuut `tijdlijn` heeft (Ontwikkelhulpmiddelen → Statussen).
- Controleer of apexcharts-card en card-mod geïnstalleerd en bijgewerkt zijn.

Zie ook: [Hoe de forecasting werkt](NL-Forecasting-werking) · [Configuratie](NL-Configuratie) · [Dashboard](NL-Dashboard)
