# Dashboard

*Geldt voor Forecasting 2026.11.5 · gebaseerd op Gielz v20261113*

De forecasting voegt het volgende toe aan het dashboard van Gielz:

- op het tabblad **Zendure**: de secties **Forecasting**, **Verbruiksprofiel** en **Plan Tijdlijn**;
- het tabblad **Besparing** (met het optionele besparingspakket);
- op het tabblad **Configuratie**: de blokken **Forecasting Configuratie (…)**, **Diagnose-export** en de kaart **Optionele pakketten**.

De forecasting-secties zijn te tonen of te verbergen met **Forecasting Tonen Op Dashboard**. De blokken van de optionele pakketten tonen zich vanzelf als het pakket geladen is.

**Dashboard bijwerken na een update:** het dashboard staat in Home Assistant zelf. Een herstart werkt het dus niet bij. Plak de nieuwe versie via **Dashboard bewerken → Raw configuratie-editor**.

## Kop van de sectie Forecasting

- **Status** (`sensor.zendure_forecast_plan`): Laden, Wachten, Niet nodig, Niet gunstig, Geen prijzen of Geen batterijdata. Zie [statussen](NL-Forecasting-werking#statussen).
- **Netladen**: hoeveel kWh er vandaag nog uit het net geladen moet worden.
- **Herberekenen**: forceert direct een nieuwe berekening, anders gebeurt dat elk kwartier (en bij wijzigingen in instellingen, prijzen of laadpercentage).

Een blauwe melding betekent dat de modus *Dynamisch NOM + Forecasting* niet actief is: het plan is dan een simulatie. Een oranje melding betekent dat een zon-forecast sensor ontbreekt; die zon telt dan als 0 kWh. Een melding verschijnt ook als de zonnepanelen-teller of een eigen net-teller niet naar een bestaande sensor wijst.

## Het plan

- **Scenario**: A (overbruggen) of B (zo vol mogelijk), en of de prijzen van morgen al bekend zijn.
- **Plan**: het plan in gewone taal: wat er nu gebeurt, het volgende laadblok (wanneer, hoe lang en hoeveel), of waarom laden nu niet loont, en wat er na middernacht of na 14:00 gebeurt. Is er een laadblok al bezig, dan toont de regel van dat blok de resterende tijd (*nog 4 minuten*). Met vooraf ontladen of het [EV-pakket](NL-EV) staat hier ook wat daarvoor gebeurt.
- **Kalibratie**: hoeveel dagen geleden de accu 100% haalde en wat de planner doet: wachten op zon, laden tot 100% gepland, of een melding als *Max. Laadpercentage* onder 100% staat. Zie [Kalibratieladen](NL-Forecasting-werking#kalibratieladen).

### Vandaag

- **Batterij nu**: bruikbare energie in de accu, boven het minimale laadpercentage, en het maximum.
- **Plan van vandaag loopt tot**: het begin van de goedkope uren van morgen (of 2 uur na zonsopkomst als er genoeg zon komt). Daarna plant hij opnieuw met de prijzen van morgen.
- **Verwacht verbruik tot einde overbrugging (na directe zon)**: wat het huis tot dan nodig heeft, na aftrek van de zon die direct verbruikt wordt. De accu en het geplande laden dekken de dure uren; de rest koopt het huis direct uit het net.
- **Verwachte zon naar batterij**: zon-overschot dat de accu nog kan opnemen; tussen haakjes de zon die nog verwacht wordt en het deel dat direct verbruikt wordt.
- **Prijs nu**: de prijs van dit moment. Houdt de accu nu vast (goedkoop dal, slim vasthouden of tussen twee laadslots), dan staat dat erbij, met de reden.
- **Uit het net laden**: hoeveel kWh er gepland is, met welk vermogen en de geschatte kosten, of *niets gepland*. Is de energiebalans groter dan wat er gepland is, dan staat erbij waarom de rest niet wordt opgeslagen: direct uit het net kopen is dan goedkoper.
- **Planning** (tot 2026.11.5 *Pad-check*): alleen als er een tekort is. Wanneer de accu **zonder bijladen** leeg zou zijn, tot wanneer het tekort loopt, hoeveel kWh het huis dan zou inkopen en hoeveel daarvan duur (met de gemiddelde prijs), wat er daarom geladen wordt (kWh, tijden, aantal kwartieren) en hoeveel ruimte vrij blijft voor de zon. Zie [Accu leeg op het dashboard](NL-Forecasting-werking#accu-leeg-op-het-dashboard).
- **Laden vandaag HH:MM–HH:MM**: één regel per laadblok (aaneengesloten slots samengevoegd): hoeveel minuten, ongeveer hoeveel kWh en de gemiddelde prijs.

### Morgen

- **Prijzen morgen bekend**: ja vanaf ongeveer 14:00; tot dan rekent hij met het patroon van vandaag.
- **Goedkoopste uren morgen t.o.v. vandaag**: het prijsverschil. Positief = morgen duurder (scenario B).
- **Zon morgen**: verwachte zon (na de betrouwbaarheidscorrectie), hoeveel daarvan direct verbruikt wordt en hoeveel naar de accu gaat.
- **Verwacht verbruik morgen (na directe zon)**: hoeveel daarvan uit de accu komt (in de dure kwartieren) en hoeveel het huis direct uit het net koopt, omdat dat in die uren goedkoper is dan eerst opslaan.
- **Indicatie netladen morgen**: hoeveel er morgen waarschijnlijk uit het net geladen wordt voor de dure kwartieren, of *niets*. Daaronder per laadblok een regel **Laden morgen**, met minuten, kWh en gemiddelde prijs. Dezelfde blokken zie je als blauw laden in de Plan Tijdlijn. Indicatief: het echte plan voor morgen maakt hij na middernacht.

## Verzamelde gegevens (afgelopen 7 dagen)

Een eigen kaart onder het plan. Getallen in het plan en in deze kaart staan met een komma.

| Regel | Betekenis |
|---|---|
| **Historie beschikbaar** | Hoeveel van de 7 dagen er al gemeten zijn (de grootste dekking van zonproductie, net-import en accu laden). |
| **Zonproductie** | Totale productie, en hoe die verdeeld is: direct verbruikt, naar de accu, teruggeleverd. |
| **Net** | Import en export, met de bron: *P1-meter (kWh-tellers)*, je eigen ingevulde tellers, of *Berekend uit vermogen* als er geen kWh-teller gevonden of ingevuld is. |
| **Accu** | Geladen en ontladen kWh. |
| **Gemiddeld gebruik** | Je dagverbruik, met de bron en hoeveel dagen historie. *Deels vorige waarden* betekent dat een 7-dagen-sensor even niet beschikbaar was. Zonder auto en (niet toegestane) airco, met de pakketten EV en HVAC. |
| **Direct zonverbruik** | Direct verbruikte zon in kWh per dag, en het toegepaste percentage voor vandaag en morgen. |
| **Rendement** | Laden, ontladen en samen (round trip), met de bron (RTE totaal). |
| **Verbruik per uur** | Of het profiel al gebruikt wordt, het verwachte verbruik voor de komende 24 uur, hoeveel van de 48 uren (24 werkdag + 24 weekend) al geleerd zijn, per weekdag hoeveel uren geleerd zijn, en de laatste meting. |
| **Verbruik per kwartier** | Hoe ver de verdeling binnen het uur geleerd is, en de laatste kwartiermeting. |

## Verbruiksprofiel

In de tweede sectie (onder Import | Export). Staafgrafiek met je gemiddelde verbruik per uur, voor werkdagen (groen) en het weekend (grijs). Na een paar dagen zie je je eigen patroon, bijvoorbeeld de piek rond etenstijd.

## Plan Tijdlijn

In de eerste kolom onder PV, als één kaart (nodig: apexcharts-card en card-mod). Vier rijen op één tijdas, 36 uur vooruit, met een stippellijn voor nu. De tijdas toont elke 3 uur een label (03:00, 06:00 …); middernacht staat als dagnaam, met een stippellijn in alle vier de rijen. Ga met de muis over een rij voor de waarden.

| Rij | Wat je ziet |
|---|---|
| **Prijs €/kWh** | **Blauw = gepland laden uit het net**, rood = duur (de duurste periodes van Gielz), grijs = overig, lichtgrijs = prijs nog onbekend (patroon van vandaag). |
| **Zon en verbruik** | Gele kolommen: verwachte zon. Lijn: verwacht verbruik (uit het profiel). |
| **Accu en laadpercentage** | Blauw = laden uit het net, geel = laden uit zon, oranje = ontladen. Witte lijn = verwacht laadpercentage, op een eigen as waarvan 0% op de nullijn van de kW-kolommen ligt. |
| **Net** | Blauw = accu laden uit het net, paars = huis uit het net, grijs = teruglevering. |

De tijdlijn is een voorspelling. Het laden van morgen is indicatief, de dal-blokkade zit er niet in, en zon verschijnt alleen met een Solcast-detailvoorspelling.

## Tabblad Besparing

Alleen met het optionele pakket `zendure_besparing.yaml`. Zonder dat pakket toont het tabblad alleen een melding.

Elk kwartier wordt je verbruik verrekend tegen het vaste tarief en tegen de dynamische prijs van dat moment, met en zonder zon en accu. Teruglevering telt tegen de terugleverprijs (met de Marktprijs sensor, opslag en bonus teruglevering). Vaste kosten (vastrecht, netbeheer, heffingskorting) zitten er niet in; die zijn in alle situaties gelijk.

- **Tegels Vandaag, Deze maand, Dit jaar, Totaal**: wat je bespaart ten opzichte van een vast contract zonder zon en accu.
- **Overzicht**: de besparing per periode, opgesplitst naar:
  - **zonnepanelen**, met de deelregels *direct verbruik en teruglevering* en *opgeslagen in de accu*;
  - **dynamische tarief**;
  - **accu en slim laden**: wat overblijft, dus laden uit het net, het laad- en ontlaadverlies daarvan en stroom die nog in de accu zit;
  - wat je op een vast contract zonder zon en accu had betaald, en de **werkelijke kosten**.

  Daaronder verbruik, zon, import, export en *zon de accu in / uit* in kWh.
- **Kosten per situatie**: wat je per maand, jaar en totaal had betaald in zes situaties (zonder zon en accu, alleen zon, zon + accu; elk vast en dynamisch). Jouw situatie staat vet.
- **Besparing per dag en per maand**: grafieken uit de statistieken; die lopen gemiddeld een uur achter.
- **Terugverdientijd**: hoeveel de accu al terugverdiend heeft (met de deelregels *waarvan opgeslagen zonnestroom* en *waarvan slim laden*), de totale terugverdientijd, hoeveel jaar nog te gaan en een voortgangsbalk. Na een jaar meten het betrouwbaarst. Is de opbrengst na meer dan een dag meten negatief, dan staat er *Nog geen terugverdientijd*.

Opgeslagen zonnestroom telt vanaf de upgrade naar 2026.11.3; de accu-inhoud op dat moment telt als stroom uit het net.

De tabellen worden mooier opgemaakt met [card-mod](https://github.com/thomasloven/lovelace-card-mod) (aanbevolen). Tarieven en accuprijs vul je in bij [Forecasting Configuratie (Besparing)](NL-Configuratie#forecasting-configuratie-besparing).

## Tabblad Configuratie

| Blok | Pakket | Zie |
|---|---|---|
| Forecasting Configuratie (Basis) | basis | [Configuratie](NL-Configuratie#forecasting-configuratie-basis) |
| Forecasting Configuratie (Negatieve Prijs) | basis | [Configuratie](NL-Configuratie#forecasting-configuratie-negatieve-prijs) |
| Forecasting Configuratie (Nordpool) | Nordpool | [Nordpool](NL-Nordpool) |
| Forecasting Configuratie (Besparing) | Besparing | [Configuratie](NL-Configuratie#forecasting-configuratie-besparing) |
| Forecasting Configuratie (EV) | EV | [EV](NL-EV) |
| Forecasting Configuratie (HVAC) | HVAC | [HVAC](NL-HVAC) |
| Diagnose-export | Diagnose-export | [Diagnose-export](NL-Diagnose-export) |
| Optionele pakketten | – | [Optionele pakketten](NL-Optionele-pakketten) |

In *Forecasting Configuratie (Negatieve Prijs)* staat onder de titel de badge **Teruglevering** met de terugleverprijs van nu, en bij een negatieve prijs de rode badge **Export geblokkeerd**.

## Versie

Op het tabblad **Configuratie**, blok **Versiebeheer**, onder de versie van Gielz, staat **Forecasting**:

- **Versie in gebruik**: `sensor.forecasting_versie` (attribuut `pakketten`: de actieve optionele pakketten);
- **Versie op GitHub**: de nieuwste release;
- **Releasecheck**: Up-to-date, Nieuwe release op GitHub, Pre-release actief of Onbekend.

De releasenotes staan op het tabblad **Releasenotes**.

Zie ook: [Hoe de forecasting werkt](NL-Forecasting-werking) · [Configuratie](NL-Configuratie) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
