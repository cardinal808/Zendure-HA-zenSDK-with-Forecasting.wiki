# Hoe de forecasting werkt

*Geldt voor Forecasting 2026.11.2 · gebaseerd op Gielz v20261007*

De modus **Dynamisch NOM + Forecasting** werkt als Dynamisch NOM (nul op de meter), met één verschil: de accu laadt uit het net alleen **zoveel als nodig is** en alleen op de **momenten waarop dat loont**. Daarvoor kijkt de planner naar je zonvoorspelling, je eigen verbruik en de stroomprijzen van vandaag en morgen.

## Het idee in één zin

> Laad goedkoop precies genoeg om de dure uren te overbruggen tot er weer goedkope stroom of genoeg zon is, en laat de rest over aan de zon.

## De planner

De planner (`sensor.zendure_forecast_plan`) rekent **elke minuut** opnieuw, en direct na een wijziging in de instellingen, prijzen of het laadpercentage. Met de knop **Herberekenen** op het dashboard forceer je een nieuwe berekening.

Bij elke berekening doorloopt hij deze stappen:

1. **Hoeveel energie is er nodig?**
   - Tot wanneer loopt het plan van vandaag? Dat is het *overbruggen tot*-moment (op het dashboard: *Plan van vandaag loopt tot*): het goedkoopste laadmoment van morgen, of, als er morgen genoeg zon komt, 2 uur na zonsopkomst.
   - Hoeveel verbruik je in die tijd? Dat komt uit je **verbruiksprofiel per uur** (werkdag of weekend), of, zolang dat nog geleerd wordt, uit je gemiddelde dagverbruik.
   - Hoeveel daarvan dekt de zon direct, en hoeveel zon-overschot gaat naar de accu?
2. **Wat is het doel?** Het verwachte batterijgebruik plus de **laadmarge**, hooguit een volle accu. In scenario B (zie hieronder): zo vol mogelijk.
3. **Hoeveel moet er uit het net?** Het doel min wat er al in de accu zit, min de verwachte zon naar de accu, gecorrigeerd voor het laadverlies. Dit is de *energiebalans*.
4. **Wanneer laden?** De goedkoopste prijsslots die door het **rendementsfilter** komen. Wat niet door het filter komt, koopt het huis later direct uit het net: dat is dan goedkoper dan eerst opslaan.
5. **Pad-check:** wanneer raakt de accu leeg, en welke dure kwartieren vallen daarna nog? Daarvoor plant hij laadslots vóór die kwartieren.

De geplande slots worden samengevoegd tot **laadblokken** (attribuut `laadblokken`): per blok de dag, begin en eind, het aantal minuten, ongeveer hoeveel kWh en de gemiddelde prijs. Het dashboard toont die als *Laden vandaag HH:MM–HH:MM*.

### Scenario A en B

| Scenario | Wanneer | Wat de planner doet |
|---|---|---|
| **A** | Morgen is goedkoper of even duur, of de prijzen van morgen zijn nog niet bekend (het patroon van vandaag wordt dan aangehouden) | Alleen **overbruggen**: genoeg laden tot het goedkope moment van morgen of tot er voldoende zon is, plus de marge. |
| **B** | Morgen is duurder (verschil groter dan je minimale spread) | **Zo vol mogelijk** laden, mits de prijs nu lager is dan het goedkoopste laadmoment van morgen. |

De prijzen van morgen zijn meestal rond 14:00 bekend. Daarna rekent de planner met de echte prijzen in plaats van het patroon van vandaag.

### Rendementsfilter

Opgeslagen energie levert minder op dan je erin stopt, door het laad- en ontlaadverlies (de *round trip*). Een laadslot telt alleen mee als het **na dat verlies nog goedkoper** is dan de stroom die het later vervangt. In scenario A moet het slot bovendien onder het daggemiddelde liggen.

Het rendement komt uit **RTE totaal** van Gielz: alle kWh die de accu heeft geleverd, gedeeld door alle kWh die erin zijn gegaan. Dat wordt gelijk verdeeld over laden en ontladen. Bij een RTE van 88,6% is dat 94,1% per richting. Is RTE totaal (nog) niet bruikbaar, dan gebruikt de planner de 24-uursgemiddelden van de efficiëntie, en anders 92% per richting.

**Voorbeeld.** Nachtprijs €0,41, ochtendprijs €0,55, round trip 88,6%. Eén geleverde kWh uit de nacht kost dan €0,41 / 0,886 = €0,46. Dat is goedkoper dan €0,55, dus laden loont.

Het filter geldt voor álle laadmomenten, ook voor de pad-check en de laadmarge: er wordt nooit uit het net geladen als direct inkopen later goedkoper is.

### Pad-check

Een totale energiebalans zegt niets over het **moment**. De accu kan 's avonds of 's ochtends leeg zijn, terwijl de zon het verbruik pas uren later dekt. In dat *gat* koopt het huis stroom in, vaak tegen de ochtend- of avondpiek. De pad-check:

1. berekent wanneer de accu **leeg** raakt (met je verbruik per kwartier, zie [Wat de planner leert](#wat-de-planner-leert)); de laadmarge telt mee, dus de accu geldt als leeg als alleen de marge nog over is;
2. kijkt van daar tot het moment dat de **zon het verbruik dekt** (uit de Solcast-detailvoorspelling, anders 3 uur na zonsopkomst) of tot het einde van de overbrugging, wat het eerst komt;
3. kijkt welke kwartieren in dat gat **duur** zijn;
4. plant voor elk duur kwartier de goedkoopste laadslots die **ervóór** liggen en na verlies goedkoper zijn. Een laadslot ná de piek helpt de piek niet.

Is de accu leger dan de laadmarge, dan telt het tekort mee als extra verbruik in het eerste dure kwartier, zodat ook de marge vóór de dure kwartieren wordt bijgeladen (als dat loont).

De pad-check werkt ook als er verder niets geladen hoeft te worden. Hij kijkt ook naar de prijzen van morgen, zodra die bekend zijn. Een gat korter dan 15 minuten, of met minder dan 0,2 kWh in dure kwartieren, wordt genegeerd.

Staat **Niet ontladen in goedkoop dal** aan, dan rekent de pad-check ermee dat de accu in die dalen niets levert: de accu raakt dan later leeg en er is minder bijladen nodig. Het dal wordt per dag bepaald.

### Indicatie voor morgen

Voor morgen volgt de planner dezelfde regels als de pad-check: welke dure kwartieren de accu dekt, wat het huis direct uit het net koopt (omdat opslaan dan duurder is) en welke laadslots daarvoor nodig zijn. Die laadblokken staan op het dashboard als *Laden morgen*. Het is een indicatie zonder laadmarge: het definitieve plan voor morgen maakt hij na middernacht, met de marge erbij.

### Goedkoop dal: ontladen vasthouden (optioneel)

Met **Niet ontladen in goedkoop dal** aan houdt de accu zijn energie vast als de prijs nu in een dal zit en er nog uit het net bijgeladen moet worden. Het huis gebruikt dan de goedkope netstroom, en de accu bewaart zijn lading voor de dure uren.

Een dal is een prijs onder (laagste dagprijs / rendement) en onder het daggemiddelde.

### Slim vasthouden

Met dezelfde schakelaar aan doet de planner nog iets: haalt de accu het einde van het gat (zon-dekking of einde overbrugging) niet, en is er geen laadmoment meer gepland, dan krijgt de lading de **duurste kwartieren**. De accu houdt vast zolang de prijs nu minstens €0,01 lager is dan de *grensprijs*: het goedkoopste kwartier dat de accu dan nog dekt. Vasthouden kost geen extra verlies (de stroom gaat er later net zo goed uit), dus het loont altijd zodra de prijs nu lager is.

**Voorbeeld.** Om 14:30 zit de accu op 25%, de prijs is nu €0,46 en vanaf 16:30 €0,50. De accu houdt het niet vol tot de ochtend. Hij houdt dan vast tot 16:30 en levert in de duurdere uren. Bij 70% is dat niet nodig en ontlaadt hij gewoon.

## Statussen

| Status | Betekenis | Wat de automation doet |
|---|---|---|
| **Laden** | Het huidige prijsslot is een gepland laadslot. | Laadt uit het net met het ingestelde maximale oplaadvermogen. |
| **Wachten** | Er zijn laadslots gepland, maar niet nu. | Nul op de meter: zon-overschot naar de accu, tekort uit de accu. |
| **Niet nodig** | Accu en verwachte zon zijn genoeg; minder dan 0,3 kWh netladen nodig. | Nul op de meter. |
| **Niet gunstig** | Er is wel netladen nodig, maar geen enkel slot is (na verlies) goedkoper dan de stroom die het vervangt. | Nul op de meter; het huis koopt waar nodig direct in, want dat is goedkoper dan eerst opslaan. |
| **Geen prijzen** | De prijzen van Nord Pool zijn niet beschikbaar. | Er wordt niets gepland. |
| **Geen batterijdata** | Capaciteit of laadpercentage van de accu is onbekend. | Er wordt niets gepland. |

Tijdens het laden geldt een lagere drempel om door te gaan (0,05 kWh) dan om te beginnen (0,3 kWh). Zo blijft hij niet aan- en uitschakelen rond de grens.

## Wat de planner leert

| Gegeven | Bron | Wanneer bruikbaar |
|---|---|---|
| **Dagverbruik** | Import − export + zonproductie − accu laden + accu ontladen, over de beschikbare historie (max. 7 dagen) | Vanaf ongeveer 2 uur na installatie; elke dag nauwkeuriger. De eerste 2 uur geldt een startwaarde van 8 kWh. |
| **Verbruiksprofiel per uur** | Elk heel uur het verbruik van het afgelopen uur, als voortschrijdend gemiddelde per uur van de dag, apart voor werkdag en weekend | Per uur na 3 werkdag- of 2 weekendmetingen; tot dan gemengd met het daggemiddelde (1 van 3 metingen = een derde profiel, twee derde daggemiddelde). Daarna weegt elke nieuwe meting 10% mee op werkdagen (geheugen ongeveer 2 weken) en 20% in het weekend (ongeveer 2,5 week, want er zijn minder weekenddagen). |
| **Verdeling per kwartier** | Elk kwartier het verbruik van het afgelopen kwartier. Zijn alle vier kwartieren van een uur gemeten, dan leert hij hoe het verbruik binnen dat uur verdeeld is (bijv. koken vanaf half zes), apart voor werkdag en weekend. Het totaal per uur blijft uit het uurprofiel komen. | Leert langzaam (5% per meting op werkdagen, 10% in het weekend), zodat één keer koken of wassen hem niet verschuift. Telt geleidelijk mee: volledig na 10 werkdagen of 5 weekenddagen. Uren met minder dan 0,1 kWh tellen niet mee. |
| **Zelfverbruik zon** | Zonproductie − teruglevering uit zon − laden uit zon | Dag 1 als percentage van de productie; vanaf 1 dag historie in kWh per dag. Tot de eerste zonproductie: 30%. |
| **Net-import en -export** | De kWh-tellers van je P1-meter (automatisch herkend), elk kwartier vastgelegd | Direct. Zonder herkende meter: berekend uit het vermogen. |
| **Rendement** | RTE totaal van Gielz | Direct, zodra RTE totaal tussen 60% en 100% ligt. |

De verdeling per kwartier wordt gebruikt waar de planner per prijsslot rekent: zon-dekking, *accu leeg*, pad-check, slim vasthouden, de indicatie voor morgen en de Plan Tijdlijn. De energiebalans (hoeveel er in totaal geladen moet worden) blijft per uur. Op het dashboard staat bij *Verzamelde gegevens* hoe ver de verdeling per kwartier geleerd is.

Feestdagen: heb je de Workday-integratie (`binary_sensor.workday_sensor`), dan bepaalt die wat een werkdag is. Anders geldt maandag tot en met vrijdag.

## Niet terugleveren bij negatieve prijs (optioneel)

Het pakket `zendure_negatieve_prijs.yaml` staat los van de planner. Het berekent elk kwartier de **terugleverprijs** (marktprijs + bonus % bij een positieve marktprijs + opslag teruglevering, uit *Configuratie (Besparing)*). Is die negatief en staat de functie aan, dan zet het Gielz' *PV Export Uitgeschakeld* aan, en optioneel begrenst het één of twee externe omvormers. Externe omvormers worden pas begrensd als de Zendure het overschot niet kan opnemen. Zie [Configuratie](NL-Configuratie#stap-8-niet-terugleveren-bij-negatieve-prijs-optioneel).

## Besparing

Het pakket `zendure_besparing.yaml` gebruikt dezelfde kwartiertellers. Elk kwartier rekent het uit wat dat kwartier had gekost in zes situaties (zonder zon en accu, alleen zon, zon + accu; elk met een vast en een dynamisch tarief) en telt dat op per dag, maand, jaar en totaal. Het verschil tussen de situaties laat zien wat de zon, het dynamische tarief en de accu met slim laden opleveren. De terugverdientijd van de accu rekent de besparing door de accu om naar een jaar en vergelijkt die met de aanschafprijs. Zie [Dashboard](NL-Dashboard#tabblad-besparing).

Zie ook: [Configuratie](NL-Configuratie) · [Dashboard](NL-Dashboard) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
