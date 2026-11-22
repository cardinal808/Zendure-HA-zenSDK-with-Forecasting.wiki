# Hoe de forecasting werkt

*Geldt voor Forecasting 2026.11.8 · gebaseerd op Gielz v20261113*

De modus **Dynamisch NOM + Forecasting** werkt als Dynamisch NOM (nul op de meter), met één verschil: de accu laadt uit het net alleen **zoveel als nodig is** en alleen op de **momenten waarop dat loont**. Daarvoor kijkt de planner naar je zonvoorspelling, je eigen verbruik en de stroomprijzen van vandaag en morgen.

## Het idee in één zin

> Laad goedkoop precies genoeg om de dure uren te overbruggen tot er weer goedkope stroom of genoeg zon is, en laat de rest over aan de zon.

## De planner

> **Sinds 2026.11.8 stuurt standaard de [nieuwe planner](NL-Nieuwe-planner).** Die rekent één plan over alle bekende prijzen en kiest per kwartier Laden, Vasthouden, Leveren of (optioneel) Terugleveren. Pad-check, scenario A/B, slim vasthouden, vasthouden tussen laadslots, goedkoop dal en *Accu ontladen bij* hieronder horen bij de **oude planner**: die stuurt alleen als je *Nieuwe planner* uitzet, en blijft nog één versie bestaan als terugval. Wat de planner leert, de betrouwbaarheid per maand, kalibratieladen (bij de nieuwe planner zit dat in de berekening), de terugleverprijs en de besparing gelden voor beide.

De planner (`sensor.zendure_forecast_plan`) rekent **elk kwartier** opnieuw (net na de prijswissel), en direct na een wijziging in de instellingen of prijzen. Sinds 2026.11.8 niet meer bij elke procent laadpercentage: binnen een kwartier verandert het plan niet. Wel rekent hij direct opnieuw zodra de accu op 1% onder het max. laadpercentage zit, zodat het laden op tijd stopt. Met de knop **Herberekenen** op het dashboard forceer je een nieuwe berekening.

Bij elke berekening doorloopt hij deze stappen:

1. **Hoeveel energie is er nodig?**
   - Tot wanneer loopt het plan van vandaag? Dat is het *overbruggen tot*-moment (op het dashboard: *Plan van vandaag loopt tot*): het goedkoopste laadmoment van morgen, of, als er morgen genoeg zon komt, 2 uur na zonsopkomst.
   - Hoeveel verbruik je in die tijd? Dat komt uit je **verbruiksprofiel per uur** (per weekdag, gemengd met werkdag of weekend), of, zolang dat nog geleerd wordt, uit je gemiddelde dagverbruik.
   - Hoeveel daarvan dekt de zon direct, en hoeveel zon-overschot gaat naar de accu? De zonvoorspelling gaat eerst door de [betrouwbaarheid](#betrouwbaarheid-zonvoorspelling-per-maand) (per maand of algemeen).
2. **Wat is het doel?** Het verwachte batterijgebruik plus de **laadmarge**, hooguit een volle accu. In scenario B (zie hieronder): zo vol mogelijk.
3. **Hoeveel moet er uit het net?** Het doel min wat er al in de accu zit, min de verwachte zon naar de accu, gecorrigeerd voor het laadverlies. Dit is de *energiebalans*.
4. **Wanneer laden?** De goedkoopste prijsslots die door het **rendementsfilter** en de **minimale spread** komen. Wat er niet door komt, koopt het huis later direct uit het net: dat is dan goedkoper dan eerst opslaan.
5. **Pad-check** (op het dashboard de regel **Planning**): wanneer raakt de accu leeg, en welke dure kwartieren vallen daarna nog? Daarvoor plant hij laadslots vóór die kwartieren. Zodra de prijzen van morgen bekend zijn, kijkt hij ook voorbij de nacht, tot de zon van morgen het verbruik dekt.
6. **Accu ontladen bij** (optioneel): komt er een venster met negatieve terugleverprijzen en zon-overschot, dan maakt hij vooraf ruimte in de accu door terug te leveren; vult de zon de accu toch vol, dan levert hij het overschot vóór de zon terug (zie [negatieve prijzen](#accu-ontladen-bij-negatieve-prijzen-optioneel) en [zonoverschot](#accu-ontladen-bij-zonoverschot-optioneel)).
7. **Kalibratieladen:** heeft de accu lang geen 100% gehaald, dan laadt hij hem één keer vol (zie [Kalibratieladen](#kalibratieladen)).

De geplande slots worden samengevoegd tot **laadblokken** (attribuut `laadblokken`): per blok de dag, begin en eind, het aantal minuten, ongeveer hoeveel kWh en de gemiddelde prijs. Bij een blok dat al bezig is, is `minuten` de resterende tijd en staat `bezig` aan. Het dashboard toont die als *Laden vandaag HH:MM–HH:MM*.

**Minder laadstarts** (sinds 2026.11.8). De toewijzing kiest per kwartier het goedkoopste. Daardoor kon er een los gaatje van één kwartier tussen twee laadblokken vallen, terwijl het verschil vaak maar een honderdste cent was (bijvoorbeeld 01:30–01:45 en 02:00–05:45). De planner ruilt daarom een kwartier aan de rand van een blok, of een los kwartier, tegen een kwartier dat het gat dicht of aan een blok aansluit. Dat mag hooguit €0,005/kWh duurder zijn, en er mag tussen die twee geen duurder kwartier liggen: zo blijft het laden vóór het dure kwartier waarvoor het bedoeld is. Het aantal kwartieren en de kWh blijven gelijk, het lopende kwartier blijft staan. Dit geldt ook voor de indicatie van morgen.

### Gedeeld accumodel

Sinds 2026.11.8 zet de [nieuwe planner](NL-Nieuwe-planner) het gedeelde accumodel vanzelf aan; de schakelaar staat niet meer op het dashboard. Met de oude planner rekent de planner zonder dit model (attribuut `accumodel`: `klassiek`).

Waarom: de planner rekende het verloop van de accu op zes plekken los uit, elk met eigen aannames (vier verschillende zonbronnen, wel of geen vasthouden, wel of geen gepland laden). Daardoor konden het plan, de regel *Planning*, "accu leeg" en de Plan Tijdlijn elkaar tegenspreken.

Met het gedeelde accumodel rekent de planner eerst één lijst: per prijsslot het verwachte verbruik, de direct verbruikte zon, het zon-overschot en of het een goedkoop dal is. Daaruit lezen:

- het **begin van het tekort** (de regel *Planning*), nu altijd met de zon erbij;
- de **pad-check**: hoeveel ruimte er per kwartier in de accu is. Hij rekent nu ook met vasthouden tussen laadslots, net als de automation, zodat hij niet met te veel ruimte rekent en 's middags geen laadslots plant die een kwartier later weer vervallen;
- **slim vasthouden**: de grensprijs telt het zon-overschot mee dat nog komt, en slaat de dal-kwartieren over (daar levert de accu toch niet). Komt er genoeg zon, dan spaart de accu 's ochtends niet meer voor niets;
- de **Plan Tijdlijn**;
- **"accu leeg"** op het dashboard, nu uit de tijdlijn: met het geplande laden en het vasthouden, zoals in de grafiek.

Het attribuut `accumodel` van de planner zegt welk model actief is (`klassiek` of `gedeeld`), `rekentijd_s` hoe lang de berekening duurde. Beide staan ook in de [diagnose-export](NL-Diagnose-export).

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

Op het dashboard heet de uitkomst van de pad-check **Planning** (tot 2026.11.5: *Pad-check*). Een totale energiebalans zegt niets over het **moment**. De accu kan 's avonds of 's ochtends leeg zijn, terwijl de zon het verbruik pas uren later dekt. In dat *gat* koopt het huis stroom in, vaak tegen de ochtend- of avondpiek. De pad-check:

1. berekent wanneer de accu **leeg** raakt (met je verbruik per kwartier, zie [Wat de planner leert](#wat-de-planner-leert)); de laadmarge telt mee, dus de accu geldt als leeg als alleen de marge nog over is;
2. kijkt van daar tot het moment dat de **zon het verbruik dekt** (uit de detailvoorspelling van Solcast of Helios, anders 3 uur na zonsopkomst) of tot het einde van de *horizon* (zie hieronder), wat het eerst komt;
3. kijkt welke kwartieren in dat gat **duur** zijn;
4. plant voor elk duur kwartier de goedkoopste laadslots die **ervóór** liggen en door het rendementsfilter en de minimale spread komen. Een laadslot ná de piek helpt de piek niet. De lading moet in de accu passen **op het moment zelf**: de planner rekent per kwartier hoe vol de accu dan is (verbruik eruit, zon erin). Zo kan hij 's middags laden voor de avondpiek én 's nachts voor de ochtendpiek (sinds 2026.11.8; eerder telde alleen de ruimte van nu). Bij gelijke prijs kiest hij het laatste kwartier vóór de piek.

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

Staat **Niet ontladen in goedkoop dal** of **Slim vasthouden** aan, dan rekent de pad-check ermee dat de accu in die dalen niets levert: de accu raakt dan later leeg en er is minder bijladen nodig. Het dal wordt per dag bepaald.

De attributen `padcheck_horizon`, `padcheck_voorbij_nacht` en `padcheck_zon_dekt_morgen_vanaf` laten zien tot wanneer hij kijkt. *Plan vandaag* toont dan *voorbij de nacht*.

### Indicatie voor morgen

Voor morgen volgt de planner dezelfde regels als de pad-check: welke dure kwartieren de accu dekt, wat het huis direct uit het net koopt (omdat opslaan dan duurder is) en welke laadslots daarvoor nodig zijn. Die laadblokken staan op het dashboard als *Voorlopige planning: laden morgen*. Het is een indicatie zonder laadmarge: het definitieve plan voor morgen maakt hij na middernacht, met de marge erbij. Valt al het laden van het plan van vandaag na middernacht, dan toont de regel *Plan* deze voorlopige planning (sinds 2026.11.8).

### Goedkoop dal: ontladen vasthouden (optioneel)

Met **Niet ontladen in goedkoop dal (accu sparen)** aan houdt de accu zijn energie vast als de prijs nu in een dal zit **en er nog uit het net bijgeladen moet worden**. Het huis gebruikt dan de goedkope netstroom, en de accu bewaart zijn lading voor de dure uren.

Een dal is een prijs onder (laagste dagprijs / rendement) en onder het daggemiddelde.

Hoeft er niet uit het net geladen te worden, omdat de accu en de zon het samen redden, dan houdt hij **niet** vast. In de zomer, met een volle accu en genoeg zon voor morgen, ontlaadt de accu dus ook in een goedkoop dal: netstroom kopen terwijl de accu toch weer volloopt met zon, is ook in een dal zonde.

### Slim vasthouden

Een eigen schakelaar **Slim vasthouden**, standaard **aan** (tot 2026.11.5 hing het aan *Niet ontladen in goedkoop dal*). Haalt de accu het einde van het gat niet, dan krijgt de lading de **duurste kwartieren** tot dat einde. Het einde is de zon-dekking, het einde van de horizon of (sinds 2026.11.8) het eerstvolgende geplande laden van minstens 0,5 kWh: daar wordt de accu weer bijgeladen, dus een nachtlading ná de avondpiek zet het vasthouden voor de avondpiek niet uit. Een klein restje gepland laden telt mee in wat de accu kan leveren. De accu houdt vast zolang de prijs nu minstens €0,01 lager is dan de *grensprijs*: het goedkoopste kwartier dat de accu dan nog dekt. Vasthouden kost geen extra verlies (de stroom gaat er later net zo goed uit), dus het loont altijd zodra de prijs nu lager is.

**Voorbeeld.** Om 14:30 zit de accu op 25%, de prijs is nu €0,46 en vanaf 16:30 €0,50. De accu houdt het niet vol tot de ochtend. Hij houdt dan vast tot 16:30 en levert in de duurdere uren. Bij 70% is dat niet nodig en ontlaadt hij gewoon.

#### Vasthouden tussen laadslots

Staat sinds 2026.11.8 los van de schakelaar *Slim vasthouden*: het voorkomt alleen verlies en kost zelf niets (daarvoor hoorde het bij slim vasthouden). Is er later netladen gepland en is de prijs nu lager dan dat laden na laad- en ontlaadverlies (duurste latere laadslot / rendement), dan levert de accu nu niet: wat hij nu levert, moet daar met verlies weer worden bijgeladen. Direct inkopen is dan goedkoper.

Twee drempels voorkomen dat hij vasthoudt voor een klein bijlaadslot (sinds 2026.11.7):

- er moet later minstens **0,5 kWh** netladen gepland zijn;
- de prijs nu moet minstens **€0,01** onder die grens liggen.

Zonder die drempels hield een accu bij een prijs van €0,407 vast omdat er later één kwartier van 0,24 kWh voor €0,357 gepland stond (€0,357 / 0,845 = €0,423).

**Voorbeeld.** Het is 00:45, de prijs is €0,327. Om 02:30 staat een laadblok gepland voor gemiddeld €0,298. Na verlies (rendement 85,6%) kost een kWh uit dat blok €0,348. Nu leveren en straks bijladen is dus duurder dan nu inkopen: de accu houdt vast tot het laadblok. Het attribuut `tussen_laden_vasthouden` staat dan aan, en de regel *Accu houdt nu vast* op het dashboard legt het uit.

### Accu ontladen bij negatieve prijzen (optioneel)

Bij een negatieve terugleverprijs levert de installatie niet terug (zie [hieronder](#niet-terugleveren-bij-negatieve-prijs)). Is de accu dan al vol, dan kan het zon-overschot nergens heen en moeten de omvormers knijpen. Met **Negatieve prijzen (terugleveren voordat)** (tot 2026.11.7: *Vooraf ontladen*) maakt de planner vooraf ruimte, en levert hij die energie terug zolang de terugleverprijs nog positief is.

Nodig: de modus *Dynamisch NOM + Forecasting*, een zon-detailvoorspelling (Solcast of Helios) en de schakelaar in de sectie *Accu ontladen bij* van *Forecasting Configuratie (Accu ontladen en Negatieve Prijs)*. Staat standaard uit.

Zo werkt het:

1. De planner zoekt het eerstvolgende **venster** met een negatieve terugleverprijs waarin de zon meer levert dan het huis gebruikt.
2. Hij schat het **zon-overschot** in dat venster en neemt dat als doel: zoveel ruimte moet er bij het begin van het venster in de accu zijn. Heb je een eigen [betrouwbaarheid](#betrouwbaarheid-zonvoorspelling-per-maand) ingevuld (per maand, of algemeen anders dan 100%), dan telt het overschot volledig, want de correctie zit dan al in de voorspelling. Anders telt het voor 75% (*zonkrediet*). Zon die de accu vóór het venster al bijvult, telt mee: wat er dan niet meer in past, moet er vooraf uit.
3. Zit er bij het begin van het venster meer in de accu dan het doel, dan **levert de accu het verschil met vol vermogen terug** aan het net, in de kwartieren met de hoogste positieve terugleverprijs vóór het venster. Daar vervalt het vasthouden (goedkoop dal, slim vasthouden).
4. Netladen vóór het venster blijft alleen staan als het binnen de ruimte past (goedkoopste slots eerst), bijvoorbeeld 's nachts laden voor een dure ochtendpiek.

**Voorbeeld.** Morgen tussen 12:00 en 15:00 is de terugleverprijs negatief. Solcast verwacht in dat venster 8 kWh zon-overschot. Zonder eigen betrouwbaarheid (75%) moet er om 12:00 6 kWh ruimte in de accu zijn. Na de nacht is de accu 80% vol (8,8 kWh van 11 kWh), dus er is maar 2,2 kWh ruimte. De accu levert daarom in de ochtendkwartieren met de hoogste terugleverprijs terug, zodat hij om 12:00 op ongeveer 45% staat. In het venster laadt de zon hem weer vol.

Is je voorspelling vaak te optimistisch, vul dan de betrouwbaarheid in: die corrigeert de hele planner. Valt de zon toch tegen, dan heb je de accu voor niets leeggemaakt en koop je de rest in het venster in (bij een negatieve prijs kost dat weinig of levert het zelfs op).

Grenzen:

- Het minimale laadpercentage blijft altijd staan.
- Opslag en zonnebonus tellen mee in de terugleverprijs.
- Staat Gielz' *PV Export Uitgeschakeld* aan (`gridReverse` = verboden), dan kan de Zendure niet terugleveren en voedt het ontladen alleen het huis.

*Plan vandaag* toont de regel **Negatieve prijzen** met het venster, het doel en het terugleveren. Attributen: `vooraf_ontladen`, `vooraf_venster_start`/`_eind`, `vooraf_zon_overschot_kwh`, `vooraf_doel_kwh`, `vooraf_terugleveren_nu`, `vooraf_terugleveren_kwh`, `vooraf_terugleveren_slots`, `vooraf_terugleverprijs` en `vooraf_netladen_vervallen`.

### Accu ontladen bij zonoverschot (optioneel)

Nieuw in 2026.11.7, schakelaar **Zonoverschot (terugleveren vóór de zon)** (`input_boolean.zonoverschot_ontladen`) in de sectie *Accu ontladen bij*. Staat standaard uit. Nodig: de modus *Dynamisch NOM + Forecasting* en een zon-detailvoorspelling.

Vult de zon de accu straks toch vol, dan levert de accu wat het huis tot de zon niet nodig heeft (plus marge) **vóór de zon** terug aan het net: in de kwartieren met de hoogste terugleverprijs, met het maximale ontlaadvermogen. Die stroom zou anders in de accu blijven en tijdens de zon tegen een lagere prijs worden teruggeleverd.

**Voorbeeld.** Accu 40%, tot de zon is 20% nodig, en de zon vult de accu daarna vol. Dan levert hij ongeveer 20% terug in de duurste kwartieren vóór de zon.

- Alleen als het loont: terugleverprijs nu > terugleverprijs tijdens de zon / rendement (+ €0,01).
- Niet als er vóór de zon netladen gepland is.
- Zonder eigen betrouwbaarheid telt 75% van het verwachte overschot.
- Niet tijdens een laadslot; stopt bij het minimale laadpercentage of als er geen kwartier meer is.

*Plan vandaag* toont de regel **Terugleveren vóór de zon** met kWh, tijden, prijs en geschatte opbrengst. Attributen `zonoverschot_*`; de automation stuurt op `binary_sensor.forecast_zonoverschot_terugleveren` (attribuut `reden`; staat ook aan bij terugleveren vóór negatieve prijzen). De Plan Tijdlijn toont het terugleveren nog niet.

### Laden bij een negatieve inkoopprijs

Is de all-in leveringsprijs negatief, dan krijg je betaald om stroom af te nemen. De planner laadt de accu dan in al die kwartieren tot vol, met vol vermogen. Dat gaat buiten het rendementsfilter en de minimale spread, en de zon van later telt niet mee: afnemen levert nu geld op. Alleen in de modus *Dynamisch NOM + Forecasting*.

*Plan vandaag* toont dan de regel **Negatieve inkoopprijs** met de kwartieren en de gemiddelde prijs. Attributen: `negatief_inkoop_laden`, `negatief_inkoop_kwartieren`, `negatief_inkoop_van`/`_tot`, `negatief_inkoop_prijs`.

### Accu leeg op het dashboard

*Plan vandaag* toont wanneer de accu leeg raakt. Dat moment houdt rekening met de zon, slim vasthouden en vooraf ontladen, net als het plan zelf. Bewaart de accu zijn lading voor de ochtendpiek, dan staat er dus niet "leeg om 21:20".

De regel **Planning** toont iets anders: wanneer de accu **zonder bijladen** leeg zou zijn, dus het begin van het tekort waarvoor de pad-check laadt (attribuut `padcheck_gat_start`). Daarna: wat het huis tot het einde van het tekort zou inkopen (en hoeveel daarvan duur), wat er daarom geladen wordt, en hoeveel ruimte vrij blijft voor de zon. Bijvoorbeeld: *Planning: zonder bijladen is de accu vandaag rond 08:21 leeg. Tot morgen 01:45 zou het huis dan 9,5 kWh inkopen, waarvan 7,9 kWh duur (gem. €0,428). Daarom 5,5 kWh laden 02:30–05:00 (10 kwartieren); 3,7 kWh ruimte blijft vrij voor de zon.*

## Statussen

Met de nieuwe planner (standaard) is de status de actie van het lopende kwartier: **Laden**, **Vasthouden**, **Leveren** of **Terugleveren**, plus *Geen prijzen* en *Geen batterijdata*. Zie [Nieuwe planner](NL-Nieuwe-planner#statussen). De tabel hieronder geldt voor de oude planner.

| Status | Betekenis | Wat de automation doet |
|---|---|---|
| **Laden** | Het huidige prijsslot is een gepland laadslot. | Laadt uit het net met het ingestelde maximale oplaadvermogen. |
| **Wachten** | Er zijn laadslots gepland, maar niet nu. | Nul op de meter: zon-overschot naar de accu, tekort uit de accu (behalve als de accu vasthoudt). |
| **Niet nodig** | Accu en verwachte zon zijn genoeg; minder dan 0,3 kWh netladen nodig. | Nul op de meter. |
| **Niet gunstig** | Er is wel netladen nodig, maar geen enkel slot komt door het rendementsfilter en de minimale spread. | Nul op de meter; het huis koopt waar nodig direct in, want dat is goedkoper dan eerst opslaan. |
| **Geen prijzen** | Er is geen prijs voor het lopende kwartier, niet van Nord Pool en niet uit de reserve (zie hieronder). | Er wordt niets gepland: niet laden, niet terugleveren, niet vasthouden. Nul op de meter. |
| **Geen batterijdata** | Capaciteit of laadpercentage van de accu is onbekend. | Er wordt niets gepland. |

**Prijzen na middernacht.** Soms geeft de Nord Pool-sensor na middernacht uren geen prijs voor vandaag, of staat `raw_today` nog op gisteren. Daarom:

- **Rechtstreeks uit Nord Pool** (sinds 2026.11.9). `sensor.forecast_prijzen` leest `raw_today` en `raw_tomorrow` rechtstreeks uit de sensor in Gielz' veld *Dynamisch Nordpool Sensor*, niet via Gielz' `sensor.dynamisch_nordpool` (die bleef na middernacht soms uren leeg). Beide lijsten samen worden op datum verdeeld: schuift Nord Pool na 00:00 niet direct door, dan staan de prijzen van vandaag nog in `raw_tomorrow` en kloppen ze toch. Zonder *15 Minuten Tarieven Actief* gemiddeld per uur, net als Gielz. Planner, reserve, besparing en EV lezen deze sensor.
- **Reserve** (sinds 2026.11.8). `sensor.forecast_prijzen_reserve` bewaart elke 5 minuten de prijzen van morgen zodra ze bekend zijn. Heeft Nord Pool geen prijs voor nu, dan rekent de planner met die reserve en laadt hij gewoon.
- **Geen prijs voor nu** (sinds 2026.11.9): ook niet in de reserve, dan status *Geen prijzen*: niet laden, niet terugleveren en niet vasthouden. Tot 2026.11.9 rekende hij dan met de lijst van gisteren en kon hij gaan laden zonder prijs.

Attribuut `prijzen_bron`: `nordpool`, `reserve` of `none`. Na 5 minuten zonder prijs van Nord Pool verschijnt een melding op het dashboard: oranje als de reserve het overneemt, rood als ook de reserve leeg is. Herlaad dan de Nord Pool-integratie of herstart Home Assistant.

Tijdens het laden geldt een lagere drempel om door te gaan (0,05 kWh) dan om te beginnen (0,3 kWh). Zo blijft hij niet aan- en uitschakelen rond de grens.

**Beslissingslog.** Stopt de automation het ontladen, dan staat de echte reden in het logboek: *slim vasthouden, accu bewaard voor prijzen vanaf €0,405 (nu €0,397)*, *vasthouden tot het volgende laadslot, bijladen kost na verlies €0,423*, *goedkoop dal (onder €0,316)* of *airco aan*.

**Laadcontrole.** Loopt het laden nog terwijl de planner al een minuut geen *Laden* meer zegt (bijvoorbeeld na een herstart van Home Assistant midden in een laadslot), dan stopt de automation het laden en gaat terug naar nul op de meter. Het logboek toont dan *Dynamisch NOM + Forecasting laden loopt nog, maar er is geen laadslot*. Gielz' eigen controle (*Dynamisch laden loopt status is foutief*) geldt niet in deze modus: de planner kiest zijn eigen laadslots, ook buiten Gielz' goedkoopste periode.

## Wat de planner leert

| Gegeven | Bron | Wanneer bruikbaar |
|---|---|---|
| **Dagverbruik** | Import − export + zonproductie − accu laden + accu ontladen, over de beschikbare historie (max. 7 dagen) | Vanaf ongeveer 2 uur na installatie; elke dag nauwkeuriger. De eerste 2 uur geldt een startwaarde van 8 kWh. |
| **Verbruiksprofiel per uur** | Elk heel uur het verbruik van het afgelopen uur, als voortschrijdend gemiddelde per uur van de dag, apart voor werkdag en weekend, en daarnaast per weekdag (maandag tot en met zondag) | Per uur na 3 werkdag- of 2 weekendmetingen; tot dan gemengd met het daggemiddelde (1 van 3 metingen = een derde profiel, twee derde daggemiddelde). Daarna weegt elke nieuwe meting 10% mee op werkdagen (geheugen ongeveer 2 weken) en 20% in het weekend (ongeveer 2,5 week, want er zijn minder weekenddagen). **Per weekdag:** elk uur van een weekdag komt één keer per week langs; tot er 3 metingen zijn, mengt de planner het met het werkdag- of weekendprofiel (1 meting = een derde). Zo ziet hij bijvoorbeeld een vaste thuiswerkdag. |
| **Verdeling per kwartier** | Elk kwartier het verbruik van het afgelopen kwartier. Zijn alle vier kwartieren van een uur gemeten, dan leert hij hoe het verbruik binnen dat uur verdeeld is (bijv. koken vanaf half zes), apart voor werkdag en weekend. Het totaal per uur blijft uit het uurprofiel komen. | Leert langzaam (5% per meting op werkdagen, 10% in het weekend), zodat één keer koken of wassen hem niet verschuift. Telt geleidelijk mee: volledig na 10 werkdagen of 5 weekenddagen. Uren met minder dan 0,1 kWh tellen niet mee. |
| **Zelfverbruik zon** | Zonproductie − teruglevering uit zon − laden uit zon | Dag 1 als percentage van de productie; vanaf 1 dag historie in kWh per dag. Tot de eerste zonproductie: 30%. |
| **Zonproductie** | De **toename** van je zonnepanelen-teller, elk kwartier. Sprongen (een andere sensor, een teller die even 0 meldt, een vervangen omvormer) tellen niet mee. | Direct. |
| **Net-import en -export** | De kWh-tellers van je P1-meter (automatisch herkend of zelf ingevuld), elk kwartier vastgelegd | Direct. Zonder teller: berekend uit het vermogen. |
| **Laadvermogen** (alleen informatief) | Het laadvermogen van de Zendure terwijl *Dynamisch laden loopt* aan staat (netladen door Forecasting of Gielz), boven 300 W en tot 10% onder het maximale laadpercentage (de balanceer-staart aan het eind telt niet mee). 90e percentiel over 14 dagen; houdt zijn laatste meting, ook na een herstart. | Na een paar laadsessies. De planner rekent sinds 2026.11.7 met Gielz' **Max. Oplaadvermogen**; de meting staat alleen op het dashboard. |
| **Rendement** | RTE totaal van Gielz | Direct, zodra RTE totaal tussen 60% en 100% ligt. |
| **Betrouwbaarheid zon per maand** | Elke dag om 23:58 de werkelijke zon (zon-teller) tegen de voorspelling van de dag ervoor (`sensor.forecast_zon_maandmeting`) | Na afloop van een maand, met minstens 10 dagen en 5 kWh voorspeld; vult de waarde voor volgend jaar in (zie [hieronder](#betrouwbaarheid-zonvoorspelling-per-maand)). |

**Historie:** het aantal dagen historie is de grootste dekking van zonproductie, net-import en accu laden. Zonder zonnepanelen telt dus de historie van de andere tellers. Is een 7-dagen-sensor even niet beschikbaar (bijvoorbeeld net na een herstart), dan gebruikt de planner de vorige waarde; de bron toont dan *deels vorige waarden*. Is de zonnepanelen-teller leeg of bestaat hij niet, dan leert het profiel door met 0 zonproductie.

**Wat niet meetelt als verbruik:**

- het laden van een elektrische auto, met het [EV-pakket](NL-EV);
- het verbruik van de airco zolang die niet uit de accu mag, met het [HVAC-pakket](NL-HVAC) en een vermogensmeting;
- de pieken van een Quooker of waterkoker boven de drempel, met het [Quooker-pakket](NL-Quooker).

Dat verbruik komt niet in het verbruiksprofiel, het gemiddelde dagverbruik of het zelfverbruik van de zon. Een laaddag of een koude dag trekt de verwachting voor de accu dus niet scheef.

De verdeling per kwartier wordt gebruikt waar de planner per prijsslot rekent: zon-dekking, *accu leeg*, pad-check, slim vasthouden, vooraf ontladen, de indicatie voor morgen en de Plan Tijdlijn. De energiebalans (hoeveel er in totaal geladen moet worden) blijft per uur. Op het dashboard staat bij *Verzamelde gegevens* hoe ver de verdeling per kwartier geleerd is.

Feestdagen: heb je de Workday-integratie (`binary_sensor.workday_sensor`), dan bepaalt die wat een werkdag is. Anders geldt maandag tot en met vrijdag.

### Bijsturen op het verbruik

Sinds 2026.11.8. Het profiel is een gemiddelde; op een dag met gasten of een dag van huis wijkt het verbruik af. Het verbruiksprofiel bewaart daarom de laatste 6 gemeten uren, met wat het profiel voor die uren verwachtte (attribuut `recente_uren`, alleen uren met een geleerd profiel). Vanaf 3 zulke uren rekent de planner de komende 6 uur met een factor:

- factor = gemeten ÷ verwacht, begrensd op 0,7 tot 1,5;
- gedempt naar het aantal uren: met 3 van de 6 uren telt de helft van de afwijking;
- het eerste uur volledig, daarna aflopend tot 100% na 6 uur.

**Voorbeeld.** De laatste 4 uren verbruikte je 3,9 kWh, het profiel verwachtte 2,0 kWh. Dat is 195%, begrensd op 150%; met 4 van de 6 uren wordt dat 133%. De planner rekent dit uur met 133% van het profiel, over 3 uur met 117%, en na 6 uur weer met het profiel.

De factor staat in het attribuut `verbruik_bijsturing`. Wijkt hij minstens 5% af, dan staat er een regel op de plankaart.

**Opnieuw beginnen:** de knop **Verbruiksgegevens resetten** (Forecasting Configuratie (Basis)) wist het verbruiksprofiel en de historie van 7 dagen. Sinds 2026.11.5 wist hij ook de metingen van het gemeten laadvermogen. De planner rekent daarna eerst met startwaarden en leert alles opnieuw. De besparing blijft bewaard.

## Betrouwbaarheid zonvoorspelling per maand

Een zonvoorspelling zit er per seizoen anders naast: in de winter vaak te optimistisch (laag zonnetje, sneeuw, mist), in de zomer beter. Daarom kun je de betrouwbaarheid per maand instellen.

- Zet **Betrouwbaarheid per maand tonen** aan (Forecasting Configuratie (Basis)). Je ziet dan 12 maandvelden (0–150%), de meting van deze maand en de schakelaar **Maandwaarde automatisch invullen** (standaard aan).
- De planner vermenigvuldigt de zonvoorspelling met de waarde van de **huidige maand**. Staat die op 0, dan geldt het algemene veld **Betrouwbaarheid zonvoorspelling %** (standaard 100%). Is er een maandwaarde ingevuld, dan toont het dashboard in plaats van het algemene veld de betrouwbaarheid die nu geldt.
- **Meten en invullen:** `sensor.forecast_zon_maandmeting` telt elke dag om 23:58 de werkelijke zon (de toename van je zonnepanelen-teller) tegen wat de *Zon morgen sensor* de avond ervoor voorspelde. De state is de verhouding deze maand (%). Na afloop van de maand (minstens 10 dagen en 5 kWh voorspeld, uitkomst tussen 10% en 150%) vult een automatisering die waarde in het veld van die maand in, voor volgend jaar. Wil je je eigen waarden houden, zet dan **Maandwaarde automatisch invullen** uit.

**Voorbeeld.** In november 2026 voorspelde Solcast samen 80 kWh, je panelen brachten 48 kWh op. Op 1 december staat november op 60%. In november 2027 rekent de planner dan met 60% van de voorspelling.

De attributen `betrouwbaarheid_pct` en `betrouwbaarheid_bron` (*Maand (nov)*, *Algemeen* of *Niet ingevuld (100%)*) van de planner tonen welke waarde nu geldt.

## Kalibratieladen

De Zendure kalibreert het laadpercentage en balanceert de accucellen als de accu **100%** haalt. Met de forecasting laadt de accu alleen wat nodig is, dus in de winter haalt hij zelden 100%. Gielz' sensor *Laatste Kalibratie (Dagen)* telt hoe lang dat geleden is.

| Dagen sinds de laatste kalibratie | Wat de planner doet (drempel 21) |
|---|---|
| 0–10 | Niets. |
| 11–20 | Wacht op de zon: vult de zon de accu vandaag of morgen, dan doet hij niets. Komt de accu met het geplande netladen toch op minstens **85%**, dan laadt hij meteen door tot 100% (zie hieronder). |
| 21 en meer | Laadt de accu één keer tot 100% uit het net, in de goedkoopste kwartieren van vandaag en morgen. |

- Het kalibratieladen gaat **buiten het rendementsfilter en de minimale spread**: het is onderhoud, geen besparing. Kosten: meestal enkele tientallen centen per keer.
- **Vroeg doorladen** (sinds 2026.11.7): vanaf de halve drempel kijkt de planner of het geplande netladen de accu toch al op minstens 85% brengt, of dat hij nu laadt en al op 85% zit. Dan laadt hij door tot 100%, in de goedkoopste kwartieren rond dat laadblok (tot een uur erna). Het laatste stuk kost weinig extra (bij een accu van 11 kWh ~1,5 kWh, waarvan ~0,2 kWh verlies) en de teller begint eerder opnieuw. Niet als de zon de accu vandaag vult. De regel **Kalibratie** zegt dan: *komt met het geplande laden toch op ongeveer 90%: hij laadt door tot 100%*. Attribuut `kalibratie_vroeg_soc`.
- Zodra Gielz een nieuwe kalibratie ziet (*Laatste Kalibratie* op 0 dagen), stopt het vanzelf.
- Staat Gielz' *Max. Laadpercentage* onder 100%, dan meldt het dashboard dat; de planner past die instelling niet zelf aan.
- *Plan vandaag* toont de regel **Kalibratie** met het aantal dagen en wat de planner doet. Attributen: `kalibratie_status`, `kalibratie_dagen`, `kalibratie_drempel`, `kalibratie_extra_kwh`.
- Instellen: **Kalibratie na dagen** (standaard 21; tot 2026.11.7 was dat 14, een eigen waarde blijft staan) en **Kalibratieladen** (standaard aan) in Forecasting Configuratie (Basis). Advies: uiterlijk elke 30 dagen.

## Niet terugleveren bij negatieve prijs

Het pakket `zendure_negatieve_prijs.yaml` hoort bij de basis en staat los van de planner. Het berekent elk kwartier de **terugleverprijs**:

> terugleverprijs = marktprijs + opslag teruglevering + zonnebonus (+ energiebelasting tot en met 2026)

De zonnebonus is het bonus % over (kale marktprijs zonder btw + opslag), alleen tussen zonsopkomst en zonsondergang en alleen als dat positief is. Tot en met 31-12-2026 telt de saldering: marktprijs met btw plus de energiebelasting. Vanaf 1 januari 2027 00:00 rekent de set vanzelf met de marktprijs zonder btw en zonder energiebelasting. De btw van de marktprijs-sensor haalt de set uit de sensornaam.

De marktprijs komt uit de **Marktprijs sensor** (een kale Nord Pool-sensor, met het [Nordpool-pakket](NL-Nordpool) vanzelf ingevuld), of anders uit de Nord Pool-sensor van Gielz.

Is de terugleverprijs negatief en staat de functie aan, dan:

- zet het bij een Zendure met zon-ingangen Gielz' *PV Export Uitgeschakeld* aan (als **PV-export uitschakelen bij negatieve prijzen** aan staat);
- begrenst het optioneel één of twee externe omvormers, maar pas als de Zendure het overschot niet kan opnemen.

Zie [Configuratie](NL-Configuratie#stap-8-accu-ontladen-en-negatieve-prijs). Wil je dat de accu vooraf ruimte maakt, zie [Accu ontladen bij negatieve prijzen](#accu-ontladen-bij-negatieve-prijzen-optioneel).

## Besparing

Het optionele pakket `zendure_besparing.yaml` gebruikt dezelfde kwartiertellers. Elk kwartier rekent het uit wat dat kwartier had gekost in zes situaties (zonder zon en accu, alleen zon, zon + accu; elk met een vast en een dynamisch tarief) en telt dat op per dag, maand, jaar en totaal.

Het verschil tussen de situaties laat zien wat de **zonnepanelen**, het **dynamische tarief** en de **accu en slim laden** opleveren. Zonnestroom die via de accu gaat, telt bij de zonnepanelen: het pakket houdt per kwartier bij welk deel van de accu-inhoud zonnestroom is, en waardeert dat deel bij ontladen tegen de prijs die het dan uitspaart. Bij *accu en slim laden* blijft over wat het laden uit het net oplevert, min het verlies daarvan.

De terugverdientijd van de accu rekent alles wat de accu oplevert (opgeslagen zonnestroom én slim laden) om naar een jaar en vergelijkt dat met de aanschafprijs. Zie [Dashboard](NL-Dashboard#tabblad-besparing).

Zie ook: [Configuratie](NL-Configuratie) · [Dashboard](NL-Dashboard) · [Optionele pakketten](NL-Optionele-pakketten) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
