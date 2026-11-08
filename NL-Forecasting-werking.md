# Hoe de forecasting werkt

*Geldt voor Forecasting 2026.11.3 · gebaseerd op Gielz v20261007*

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
4. **Wanneer laden?** De goedkoopste prijsslots die door het **rendementsfilter** en de **minimale spread** komen. Wat er niet door komt, koopt het huis later direct uit het net: dat is dan goedkoper dan eerst opslaan.
5. **Pad-check:** wanneer raakt de accu leeg, en welke dure kwartieren vallen daarna nog? Daarvoor plant hij laadslots vóór die kwartieren. Zodra de prijzen van morgen bekend zijn, kijkt hij ook voorbij de nacht, tot de zon van morgen het verbruik dekt.
6. **Vooraf ontladen** (optioneel): komt er een venster met negatieve terugleverprijzen en zon-overschot, dan maakt hij vooraf ruimte in de accu.

De geplande slots worden samengevoegd tot **laadblokken** (attribuut `laadblokken`): per blok de dag, begin en eind, het aantal minuten, ongeveer hoeveel kWh en de gemiddelde prijs. Bij een blok dat al bezig is, is `minuten` de resterende tijd en staat `bezig` aan. Het dashboard toont die als *Laden vandaag HH:MM–HH:MM*.

### Scenario A en B

| Scenario | Wanneer | Wat de planner doet |
|---|---|---|
| **A** | Morgen is goedkoper of even duur, of de prijzen van morgen zijn nog niet bekend (het patroon van vandaag wordt dan aangehouden) | Alleen **overbruggen**: genoeg laden tot het goedkope moment van morgen of tot er voldoende zon is, plus de marge. |
| **B** | Morgen is duurder (verschil groter dan je minimale spread) | **Zo vol mogelijk** laden, mits de prijs nu lager is dan het goedkoopste laadmoment van morgen. |

De prijzen van morgen zijn meestal rond 14:00 bekend. Daarna rekent de planner met de echte prijzen in plaats van het patroon van vandaag.

### Rendementsfilter en minimale spread

Een laadslot moet door **twee** toetsen:

1. **Rendementsfilter.** Opgeslagen energie levert minder op dan je erin stopt, door het laad- en ontlaadverlies (de *round trip*). Een laadslot telt alleen mee als het **na dat verlies nog goedkoper** is dan de stroom die het later vervangt. In scenario A moet het slot bovendien onder het daggemiddelde liggen.
2. **Minimale spread.** Het bruto prijsverschil tussen het dure kwartier en het laadkwartier, (duur − goedkoop) / goedkoop, moet minstens de minimale spread van Gielz zijn. Dat is dezelfde berekening als bij Gielz zelf.

Het rendement komt uit **RTE totaal** van Gielz: alle kWh die de accu heeft geleverd, gedeeld door alle kWh die erin zijn gegaan. Dat wordt gelijk verdeeld over laden en ontladen. Bij een RTE van 88,6% is dat 94,1% per richting. Is RTE totaal (nog) niet bruikbaar, dan gebruikt de planner de 24-uursgemiddelden van de efficiëntie, en anders 92% per richting.

**Voorbeeld.** Nachtprijs €0,41, ochtendprijs €0,55, round trip 88,6%, minimale spread 25%.

- Rendement: één geleverde kWh uit de nacht kost €0,41 / 0,886 = €0,46. Dat is goedkoper dan €0,55. ✅
- Spread: (0,55 − 0,41) / 0,41 = 34%. Dat is meer dan 25%. ✅

Laden loont dus. Was de ochtendprijs €0,49 geweest, dan haalt het slot het rendement nog net (€0,46 < €0,49), maar niet de spread (20%). Dan laadt hij niet.

Beide toetsen gelden voor álle laadmomenten: de laadslots van vandaag, de pad-check, de laadmarge en de indicatie voor morgen.

> Tot 2026.11.3 trok de planner eerst het verlies af en eiste daarna nóg de minimale spread. Het verlies telde dus dubbel, en op vlakke dagen werd niets gepland terwijl Gielz voldoende spread toonde. Had je de spread daarom verlaagd, zet hem dan terug op je gewone waarde.

### Pad-check

Een totale energiebalans zegt niets over het **moment**. De accu kan 's avonds of 's ochtends leeg zijn, terwijl de zon het verbruik pas uren later dekt. In dat *gat* koopt het huis stroom in, vaak tegen de ochtend- of avondpiek. De pad-check:

1. berekent wanneer de accu **leeg** raakt (met je verbruik per kwartier, zie [Wat de planner leert](#wat-de-planner-leert)); de laadmarge telt mee, dus de accu geldt als leeg als alleen de marge nog over is;
2. kijkt van daar tot het moment dat de **zon het verbruik dekt** (uit de Solcast-detailvoorspelling, anders 3 uur na zonsopkomst) of tot het einde van de *horizon* (zie hieronder), wat het eerst komt;
3. kijkt welke kwartieren in dat gat **duur** zijn;
4. plant voor elk duur kwartier de goedkoopste laadslots die **ervóór** liggen en door het rendementsfilter en de minimale spread komen. Een laadslot ná de piek helpt de piek niet.

Is de accu leger dan de laadmarge, dan telt het tekort mee als extra verbruik in het eerste dure kwartier, zodat ook de marge vóór de dure kwartieren wordt bijgeladen (als dat loont).

De pad-check werkt ook als er verder niets geladen hoeft te worden. Een gat korter dan 15 minuten, of met minder dan 0,2 kWh in dure kwartieren, wordt genegeerd.

#### Voorbij de nacht

| Wanneer | Horizon van de pad-check |
|---|---|
| Na middernacht, of zolang de prijzen van morgen onbekend zijn | Het einde van de overbrugging (zoals de energiebalans). |
| Zodra de prijzen van morgen bekend zijn (rond 14:00) | Tot de zon van **morgen** het verbruik dekt. Dekt de zon morgen het verbruik niet (winter), dan tot zonsopkomst + 3 uur: het gaat om de ochtendpiek, niet om de avond van morgen. |

Daardoor telt een dure ochtendpiek al 's middags mee. Is laden nu (na verlies) goedkoper dan inkopen in die piek én goedkoper dan laden in de nacht, dan laadt hij nu bij. Is de nacht goedkoper, dan plant hij de nacht.

**Voorbeeld.** Het is 15:00, de accu is half vol. Morgen kost 07:00–09:00 €0,47, de nacht €0,42 en nu €0,39. De accu raakt om 05:30 leeg en de zon dekt het verbruik vanaf 10:15. In het gat vallen de dure ochtendkwartieren. Nu laden (€0,39) is goedkoper dan de nacht (€0,42), dus hij plant nu de laadslots voor die ochtendpiek. Was de nacht €0,36 geweest, dan had hij de nacht gepland.

Bij het doorkijken telt de zon van vandaag mee voor het moment dat de accu leeg is (direct verbruik en overschot naar de accu). De energiebalans (overbrugging, scenario A/B) verandert niet.

Staat **Niet ontladen in goedkoop dal** aan, dan rekent de pad-check ermee dat de accu in die dalen niets levert: de accu raakt dan later leeg en er is minder bijladen nodig. Het dal wordt per dag bepaald.

De attributen `padcheck_horizon`, `padcheck_voorbij_nacht` en `padcheck_zon_dekt_morgen_vanaf` laten zien tot wanneer hij kijkt. *Plan vandaag* toont dan *voorbij de nacht*.

### Indicatie voor morgen

Voor morgen volgt de planner dezelfde regels als de pad-check: welke dure kwartieren de accu dekt, wat het huis direct uit het net koopt (omdat opslaan dan duurder is) en welke laadslots daarvoor nodig zijn. Die laadblokken staan op het dashboard als *Laden morgen*. Het is een indicatie zonder laadmarge: het definitieve plan voor morgen maakt hij na middernacht, met de marge erbij.

### Goedkoop dal: ontladen vasthouden (optioneel)

Met **Niet ontladen in goedkoop dal (accu sparen)** aan houdt de accu zijn energie vast als de prijs nu in een dal zit **en er nog uit het net bijgeladen moet worden**. Het huis gebruikt dan de goedkope netstroom, en de accu bewaart zijn lading voor de dure uren.

Een dal is een prijs onder (laagste dagprijs / rendement) en onder het daggemiddelde.

Hoeft er niet uit het net geladen te worden, omdat de accu en de zon het samen redden, dan houdt hij **niet** vast. In de zomer, met een volle accu en genoeg zon voor morgen, ontlaadt de accu dus ook in een goedkoop dal: netstroom kopen terwijl de accu toch weer volloopt met zon, is ook in een dal zonde.

### Slim vasthouden

Met dezelfde schakelaar aan doet de planner nog iets: haalt de accu het einde van het gat (zon-dekking of einde horizon) niet, en is er geen laadmoment meer gepland, dan krijgt de lading de **duurste kwartieren**. De accu houdt vast zolang de prijs nu minstens €0,01 lager is dan de *grensprijs*: het goedkoopste kwartier dat de accu dan nog dekt. Vasthouden kost geen extra verlies (de stroom gaat er later net zo goed uit), dus het loont altijd zodra de prijs nu lager is.

**Voorbeeld.** Om 14:30 zit de accu op 25%, de prijs is nu €0,46 en vanaf 16:30 €0,50. De accu houdt het niet vol tot de ochtend. Hij houdt dan vast tot 16:30 en levert in de duurdere uren. Bij 70% is dat niet nodig en ontlaadt hij gewoon.

### Vooraf ontladen voor negatieve prijzen (optioneel)

Bij een negatieve terugleverprijs levert de installatie niet terug (zie [hieronder](#niet-terugleveren-bij-negatieve-prijs)). Is de accu dan al vol, dan kan het zon-overschot nergens heen en moeten de omvormers knijpen. Met **Vooraf ontladen** maakt de planner vooraf ruimte.

Nodig: de modus *Dynamisch NOM + Forecasting*, een zon-detailvoorspelling (Solcast) en de schakelaar **Vooraf ontladen** in *Forecasting Configuratie (Negatieve Prijs)*.

Zo werkt het:

1. De planner zoekt het eerstvolgende **venster** met een negatieve terugleverprijs waarin de zon meer levert dan het huis gebruikt.
2. Hij schat het **zon-overschot** in dat venster en neemt daarvan het **zonkrediet** (standaard 75%) als doel: zoveel ruimte moet er bij het begin van het venster in de accu zijn.
3. Hij ontlaadt daarvoor, alleen voor het huis (geen teruglevering), in de **duurste kwartieren vóór het venster**. Daar vervalt het vasthouden (goedkoop dal, slim vasthouden). Haalt hij het doel ook met overal ontladen niet, dan ontlaadt hij in alle kwartieren.
4. Netladen vóór het venster blijft alleen staan als het binnen de ruimte past (goedkoopste slots eerst), bijvoorbeeld 's nachts laden voor een dure ochtendpiek.

**Voorbeeld.** Morgen tussen 12:00 en 15:00 is de terugleverprijs negatief. Solcast verwacht in dat venster 8 kWh zon-overschot. Met 75% zonkrediet moet er om 12:00 6 kWh ruimte in de accu zijn. Na de nacht is de accu 80% vol (8,8 kWh van 11 kWh), dus er is maar 2,2 kWh ruimte. De planner ontlaadt daarom in de duurste ochtendkwartieren, zodat de accu om 12:00 op ongeveer 45% staat. In het venster laadt de zon hem weer vol.

Het **zonkrediet** stel je in met **Zonkrediet (%, 0 = 75%)**. Hoger = dieper ontladen en meer ruimte voor de zon. Lager = voorzichtiger, voor als de voorspelling vaak te optimistisch is: valt de zon tegen, dan heb je de accu voor niets leeggemaakt en koop je de rest in het venster in (bij een negatieve prijs kost dat weinig of levert het zelfs op).

Grenzen:

- Laadt de zon de accu vóór het venster toch weer vol, dan doet hij niets.
- Het minimale laadpercentage blijft altijd staan.
- Opslag en bonus teruglevering tellen mee in de terugleverprijs.

*Plan vandaag* legt uit wat hij doet. De attributen `vooraf_ontladen`, `vooraf_ontladen_nu`, `vooraf_venster_start`/`_eind`, `vooraf_zon_overschot_kwh`, `vooraf_doel_kwh`, `vooraf_verwacht_kwh`, `vooraf_grensprijs`, `vooraf_zonkrediet_pct` en `vooraf_netladen_vervallen` geven de details.

### Accu leeg op het dashboard

*Plan vandaag* en de pad-check-regel tonen wanneer de accu leeg raakt. Dat moment houdt rekening met de zon, slim vasthouden en vooraf ontladen, net als het plan zelf. Bewaart de accu zijn lading voor de ochtendpiek, dan staat er dus niet "leeg om 21:20".

## Statussen

| Status | Betekenis | Wat de automation doet |
|---|---|---|
| **Laden** | Het huidige prijsslot is een gepland laadslot. | Laadt uit het net met het ingestelde maximale oplaadvermogen. |
| **Wachten** | Er zijn laadslots gepland, maar niet nu. | Nul op de meter: zon-overschot naar de accu, tekort uit de accu (behalve als de accu vasthoudt). |
| **Niet nodig** | Accu en verwachte zon zijn genoeg; minder dan 0,3 kWh netladen nodig. | Nul op de meter. |
| **Niet gunstig** | Er is wel netladen nodig, maar geen enkel slot komt door het rendementsfilter en de minimale spread. | Nul op de meter; het huis koopt waar nodig direct in, want dat is goedkoper dan eerst opslaan. |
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
| **Zonproductie** | De **toename** van je zonnepanelen-teller, elk kwartier. Sprongen (een andere sensor, een teller die even 0 meldt, een vervangen omvormer) tellen niet mee. | Direct. |
| **Net-import en -export** | De kWh-tellers van je P1-meter (automatisch herkend of zelf ingevuld), elk kwartier vastgelegd | Direct. Zonder teller: berekend uit het vermogen. |
| **Laadvermogen** | Gemeten tijdens netladen; de sensor houdt zijn laatste meting, ook na een herstart. | Na een paar laadsessies. Is het gemeten vermogen lager dan het ingestelde, dan rekent de planner daarmee. |
| **Rendement** | RTE totaal van Gielz | Direct, zodra RTE totaal tussen 60% en 100% ligt. |

**Historie:** het aantal dagen historie is de grootste dekking van zonproductie, net-import en accu laden. Zonder zonnepanelen telt dus de historie van de andere tellers. Is een 7-dagen-sensor even niet beschikbaar (bijvoorbeeld net na een herstart), dan gebruikt de planner de vorige waarde; de bron toont dan *deels vorige waarden*.

**Wat niet meetelt als verbruik:**

- het laden van een elektrische auto, met het [EV-pakket](NL-EV);
- het verbruik van de airco zolang die niet uit de accu mag, met het [HVAC-pakket](NL-HVAC) en een vermogensmeting.

Dat verbruik komt niet in het verbruiksprofiel, het gemiddelde dagverbruik of het zelfverbruik van de zon. Een laaddag of een koude dag trekt de verwachting voor de accu dus niet scheef.

De verdeling per kwartier wordt gebruikt waar de planner per prijsslot rekent: zon-dekking, *accu leeg*, pad-check, slim vasthouden, vooraf ontladen, de indicatie voor morgen en de Plan Tijdlijn. De energiebalans (hoeveel er in totaal geladen moet worden) blijft per uur. Op het dashboard staat bij *Verzamelde gegevens* hoe ver de verdeling per kwartier geleerd is.

Feestdagen: heb je de Workday-integratie (`binary_sensor.workday_sensor`), dan bepaalt die wat een werkdag is. Anders geldt maandag tot en met vrijdag.

**Opnieuw beginnen:** de knop **Verbruiksgegevens resetten** (Forecasting Configuratie (Basis)) wist het verbruiksprofiel en de historie van 7 dagen. De planner rekent daarna eerst met startwaarden en leert alles opnieuw. De besparing en het gemeten laadvermogen blijven bewaard.

## Niet terugleveren bij negatieve prijs

Het pakket `zendure_negatieve_prijs.yaml` hoort bij de basis en staat los van de planner. Het berekent elk kwartier de **terugleverprijs**:

> terugleverprijs = marktprijs + bonus % (alleen bij een positieve marktprijs) + opslag teruglevering

De marktprijs komt uit de **Marktprijs sensor** (een kale Nord Pool-sensor, met het [Nordpool-pakket](NL-Nordpool) vanzelf ingevuld), of anders uit de Nord Pool-sensor van Gielz.

Is de terugleverprijs negatief en staat de functie aan, dan:

- zet het bij een Zendure met zon-ingangen Gielz' *PV Export Uitgeschakeld* aan (als **PV-export uitschakelen bij negatieve prijzen** aan staat);
- begrenst het optioneel één of twee externe omvormers, maar pas als de Zendure het overschot niet kan opnemen.

Zie [Configuratie](NL-Configuratie#stap-8-niet-terugleveren-bij-negatieve-prijs). Wil je dat de accu vooraf ruimte maakt, zie [Vooraf ontladen](#vooraf-ontladen-voor-negatieve-prijzen-optioneel).

## Besparing

Het optionele pakket `zendure_besparing.yaml` gebruikt dezelfde kwartiertellers. Elk kwartier rekent het uit wat dat kwartier had gekost in zes situaties (zonder zon en accu, alleen zon, zon + accu; elk met een vast en een dynamisch tarief) en telt dat op per dag, maand, jaar en totaal.

Het verschil tussen de situaties laat zien wat de **zonnepanelen**, het **dynamische tarief** en de **accu en slim laden** opleveren. Zonnestroom die via de accu gaat, telt bij de zonnepanelen: het pakket houdt per kwartier bij welk deel van de accu-inhoud zonnestroom is, en waardeert dat deel bij ontladen tegen de prijs die het dan uitspaart. Bij *accu en slim laden* blijft over wat het laden uit het net oplevert, min het verlies daarvan.

De terugverdientijd van de accu rekent alles wat de accu oplevert (opgeslagen zonnestroom én slim laden) om naar een jaar en vergelijkt dat met de aanschafprijs. Zie [Dashboard](NL-Dashboard#tabblad-besparing).

Zie ook: [Configuratie](NL-Configuratie) · [Dashboard](NL-Dashboard) · [Optionele pakketten](NL-Optionele-pakketten) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
