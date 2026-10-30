# Veelgestelde vragen

*Geldt voor Forecasting 2026.10.1 · gebaseerd op Gielz v20261007*

**De status staat op "Niet gunstig", maar de accu is leeg. Klopt dat?**
Meestal wel. Er is geen enkel laadslot meer dat na het laad- en ontlaadverlies goedkoper is dan direct inkopen. Het huis koopt dan direct in, en dat is goedkoper. De regel **Plan** legt uit wat er gebeurt en wanneer er weer gepland wordt (na middernacht of na 14:00).

**Waarom laadt hij niet in het goedkoopste uur van de nacht?**
Mogelijke redenen:
- Het is na verlies niet goedkoper dan de uren waarin je die energie gebruikt.
- De zon dekt het verbruik op tijd.
- De accu redt het tot het volgende goedkope moment.

De pad-check plant alleen laadslots die **vóór** een duur gat liggen en na verlies goedkoper zijn.

**"Nog uit het net laden" toont veel kWh, maar er zijn weinig slots gepland.**
Dat getal is de energiebalans tot het *overbruggen tot*-moment. Gepland wordt alleen wat loont; de rest koopt het huis direct in, of wordt na middernacht gepland, als de prijzen van de nieuwe dag meetellen.

**De Plan Tijdlijn blijft op "Loading…" staan.**
- Na het herladen van de sjabloon-entiteiten rekent de planner pas bij de volgende minuut. Druk op **Herberekenen** of wacht even.
- Controleer of `sensor.zendure_forecast_grafiek` het attribuut `tijdlijn` heeft (Ontwikkelhulpmiddelen → Statussen).
- Controleer of apexcharts-card geïnstalleerd en bijgewerkt is.

**De verbruikslijn in de tijdlijn is een vlakke lijn.**
Het verbruiksprofiel wordt nog geleerd. Per uur van de dag zijn 3 werkdag- of 2 weekendmetingen nodig. Tot dan rekent hij met je gemiddelde dagverbruik.

**De netcijfers bij Verzamelde gegevens wijken af van het energiedashboard.**
Kijk naar de bron achter "Net". Staat daar *P1-meter (kWh-tellers)*, dan zijn de cijfers gelijk aan die van het energiedashboard, behalve de eerste week na een update: de oude waarden lopen dan nog uit het 7-daagse venster. Staat er *Berekend uit vermogen*, dan is je P1-meter niet herkend. Laat in dat geval weten welke energietellers je P1 heeft.

**Het rendement is lager of hoger dan ik verwacht.**
De planner gebruikt **RTE totaal** van Gielz: alle kWh eruit gedeeld door alle kWh erin. Dat is energie-gewogen en betrouwbaarder dan de 24-uursgemiddelden van de efficiëntie, die te laag uitvallen. De energie die nu in de accu zit, telt als "erin, nog niet eruit". Over een langere periode valt dat weg.

**Moet ik Home Assistant herstarten na een update?**
Kijk in de [changelog](https://github.com/cardinal808/Zendure-HA-zenSDK-with-Forecasting/blob/main/CHANGELOG.nl.md) bij **Upgraden**. Vaak is het herladen van de **Sjabloon-entiteiten** genoeg. Bij nieuwe helpers, integratiesensoren of de recorder-instelling is een herstart nodig.

Zie ook: [Hoe de forecasting werkt](NL-Forecasting-werking) · [Configuratie](NL-Configuratie) · [Dashboard](NL-Dashboard)
