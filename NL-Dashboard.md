# Dashboard

*Geldt voor Forecasting 2026.10.2 · gebaseerd op Gielz v20261007*

De forecasting voegt op het tabblad **Zendure** de secties **Forecasting** en **Plan Tijdlijn** toe, en op het tabblad **Configuratie** het blok **Configuratie (Forecasting)**. Alles is te tonen of te verbergen met **Forecasting Tonen Op Dashboard**.

## Kop van de sectie Forecasting

- **Status** (`sensor.zendure_forecast_plan`): Laden, Wachten, Niet nodig, Niet gunstig, Geen prijzen of Geen batterijdata. Zie [statussen](NL-Forecasting-werking#statussen).
- **Netladen**: hoeveel kWh er vandaag nog uit het net geladen moet worden.
- **Herberekenen**: forceert direct een nieuwe berekening, anders gebeurt dat elke minuut.

Een blauwe melding betekent dat de modus *Dynamisch NOM + Forecasting* niet actief is: het plan is dan een simulatie. Een oranje melding betekent dat een zon-forecast sensor ontbreekt; die zon telt dan als 0 kWh.

## Het plan

| Regel | Betekenis |
|---|---|
| **Scenario** | A (overbruggen) of B (zo vol mogelijk), en of de prijzen van morgen al bekend zijn. |
| **Plan** | Het plan in gewone taal: wat er nu gebeurt, het volgende laadmoment, of waarom laden nu niet loont, en wat er na middernacht of na 14:00 gebeurt. |

### Vandaag

| Regel | Betekenis |
|---|---|
| **Batterij nu** | Bruikbare energie in de accu, boven het minimale laadpercentage, en het maximum. |
| **Overbruggen tot** | Tot wanneer de accu het huis moet voeden: het goedkoopste moment van morgen, of 2 uur na zonsopkomst als er genoeg zon komt. |
| **Verwacht batterijgebruik** | Wat de accu (of het net) in die tijd moet leveren, na aftrek van de zon die direct verbruikt wordt. |
| **Verwachte zon naar batterij** | Zon-overschot dat de accu nog kan opnemen; tussen haakjes de zon die nog verwacht wordt en het deel dat direct verbruikt wordt. |
| **Laadvermogen in planning** | Vermogen per laadslot, de prijs van nu, en "(goedkoop dal)" als de prijs nu in een dal zit. |
| **Nog uit het net laden** | Volgens de energiebalans, met de geplande slots, de prijs per slot en de geschatte kosten. "Laden loont nu niet" = er is geen slot dat na verlies goedkoper is. |
| **Pad-check** | Alleen als er een gat is: wanneer de accu leeg raakt, tot wanneer het gat duurt, vanaf wanneer de zon het verbruik dekt (en de bron daarvan), hoeveel kWh er in het gat ingekocht wordt, hoeveel daarvan in dure kwartieren, en hoeveel extra laadslots ervoor gepland zijn. |

### Morgen

| Regel | Betekenis |
|---|---|
| **Prijzen morgen bekend** | Ja vanaf ongeveer 14:00; tot dan rekent hij met het patroon van vandaag. |
| **Goedkoopste laadmoment** | Begin van de goedkoopste periode van morgen, en het prijsverschil met vandaag. Positief = morgen duurder (scenario B). |
| **Zon morgen** | Verwachte zon (na de betrouwbaarheidscorrectie) en hoeveel daarvan direct verbruikt wordt. |
| **Verwacht batterijgebruik** | Wat de accu morgen moet leveren, en hoeveel zon er naar de accu gaat. |
| **Indicatie netladen morgen** | Hoeveel er morgen waarschijnlijk uit het net geladen wordt, met de laadmomenten (aaneengesloten kwartieren samengevoegd, met de gemiddelde prijs per blok). Dezelfde momenten zie je als blauw laden in de Plan Tijdlijn. Indicatief: het echte plan voor morgen maakt hij na middernacht. |

## Forecast Instellingen (tegels)

Zon resterend vandaag, Zon morgen, Zelfverbruik zon (met bron), Laadmarge, Gemiddeld gebruik per dag, Verwacht batterijgebruik en Zon naar batterij. Dezelfde waarden als in het plan, maar als losse sensoren met historie.

## Verzamelde gegevens (afgelopen 7 dagen)

| Regel | Betekenis |
|---|---|
| **Historie beschikbaar** | Hoeveel van de 7 dagen er al gemeten zijn. |
| **Zonproductie** | Totale productie, en hoe die verdeeld is: direct verbruikt, naar de accu, teruggeleverd. |
| **Net** | Import en export, met de bron: de P1-meter of een berekening uit het vermogen. |
| **Accu** | Geladen en ontladen kWh. |
| **Gemiddeld gebruik** | Je dagverbruik, met de bron en hoeveel dagen historie. |
| **Direct zonverbruik** | Direct verbruikte zon in kWh per dag, en het toegepaste percentage voor vandaag en morgen. |
| **Rendement** | Laden, ontladen en samen (round trip), met de bron (RTE totaal). |
| **Verbruik per uur** | Of het profiel al gebruikt wordt, het verwachte verbruik voor de komende 24 uur, hoeveel van de 48 uren (24 werkdag + 24 weekend) al geleerd zijn, en de laatste meting. |

## Verbruiksprofiel

Staafgrafiek met je gemiddelde verbruik per uur, voor werkdagen (groen) en het weekend (grijs). Na een paar dagen zie je je eigen patroon, bijvoorbeeld de piek rond etenstijd.

## Plan Tijdlijn

Vier rijen op één tijdas, 36 uur vooruit, met een stippellijn voor nu. Ga met de muis over een rij voor de waarden.

| Rij | Wat je ziet |
|---|---|
| **Prijs €/kWh** | Groen = goedkoopste derde, oranje = midden, rood = duurste derde, **blauw = gepland laden**, grijs = prijs nog onbekend (patroon van vandaag). |
| **Zon en verbruik** | Gele kolommen: verwachte zon. Lijn: verwacht verbruik (uit het profiel). |
| **Accu en laadpercentage** | Blauw = laden uit het net, geel = laden uit zon, oranje = ontladen. Witte lijn = verwacht laadpercentage. |
| **Net** | Paars = import, grijs = export. |

De tijdlijn is een voorspelling. Het laden van morgen is indicatief, de dal-blokkade zit er niet in, en zon verschijnt alleen met een Solcast-detailvoorspelling.

## Versie

Op het tabblad **Configuratie**, onder de versie van Gielz, staat het blok **Forecasting**:

- **Versie in gebruik**: `sensor.forecasting_versie`;
- **Versie op GitHub**: de nieuwste release;
- **Releasecheck**: Up-to-date, Nieuwe release op GitHub, Pre-release actief of Onbekend.

De releasenotes staan op het tabblad **Releasenotes**.

Zie ook: [Hoe de forecasting werkt](NL-Forecasting-werking) · [Configuratie](NL-Configuratie) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
