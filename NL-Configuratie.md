# Configuratie

*Geldt voor Forecasting 2026.11.5 · gebaseerd op Gielz v20261113*

Nieuw? Volg eerst de **[stap-voor-stap-handleiding](#stap-voor-stap)** hieronder. Daarna staat in de [Naslag](#naslag-alle-instellingen) per instelling wat hij doet.

## Stap voor stap

Reken op ongeveer een half uur. Alle voorbeelden gaan uit van een Zendure 2400 AC met twee accu's van 2,88 kWh (samen 5,76 kWh), Solcast en een SolarEdge-omvormer. Gebruik je iets anders, dan werkt het precies hetzelfde; alleen de namen van de sensoren verschillen.

### Stap 0: Controleer wat je nodig hebt

| Nodig | Waarom | Heb je het? |
|---|---|---|
| Het Gielz-pakket, werkend | De forecasting bouwt erop voort. De modus *Nul op de meter* moet al werken. | Tab **Configuratie**, kaart *Gekoppelde Zendure*: je ziet een foto van je Zendure en een recente **Automatisering Hartslag**. |
| Een P1-meter in Home Assistant | Voor import, export en je verbruik. | HomeWizard P1, SlimmeLezer/ESPHome, de DSMR-integratie, of een andere meter met kWh-tellers (zie [stap 4](#stap-4-zonnepanelen-teller-invullen)). |
| Een dynamisch contract en de Nord Pool-integratie (HACS) | Voor de prijzen van vandaag en morgen. | Je hebt een sensor zoals `sensor.nordpool_kwh_nl_eur_3_10_021`. Nog niet? Het optionele [Nordpool-pakket](NL-Nordpool) maakt de sensoren voor je. |
| Een zonvoorspelling | Om te weten hoeveel zon er nog komt. | **Solcast PV Forecast** (aanbevolen) of **Forecast.Solar**. |
| Een totaalteller van je zonnepanelen | Om je zelfverbruik en dagverbruik te leren. | Een sensor in kWh die alleen maar oploopt (zie [stap 4](#stap-4-zonnepanelen-teller-invullen)). |
| apexcharts-card en card-mod (HACS) | Voor de grafieken en de Plan Tijdlijn. | Te vinden onder HACS → Frontend. |

Werkt het Gielz-pakket nog niet? Begin dan met de [wiki van Gielz](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki) en kom daarna terug.

### Stap 1: Bestanden plaatsen en herstarten

De set bestaat uit een basis en vijf optionele pakketten (zie [Optionele pakketten](NL-Optionele-pakketten)). In de repository staat de basis in de map `packages` en de rest in `optional packages`.

1. Zet de **drie vereiste** bestanden in je eigen `packages`-map:
   - `zendure_gielz1986_nl.yaml` (vervangt je huidige Gielz-pakket);
   - `zendure_forecasting.yaml`;
   - `zendure_negatieve_prijs.yaml`.
2. Wil je de tab **Besparing**? Zet dan ook `zendure_besparing.yaml` uit `optional packages` in dezelfde map. De andere optionele pakketten komen in [stap 9](#stap-9-optionele-pakketten).
3. Vervang de automation en het dashboard door de versies uit deze set (of voeg de wijzigingen samen met je eigen versie). Het dashboard plak je in Home Assistant via **Dashboard bewerken → Raw configuratie-editor**.
4. **Herstart** Home Assistant: een herstart, niet alleen YAML herladen, want er komen nieuwe helpers bij.

**Controle:** onder Ontwikkelhulpmiddelen → Statussen bestaat `sensor.zendure_forecast_plan`.

### Stap 2: De instellingenblokken zichtbaar maken

Een deel van de blokken op de tab **Configuratie** is verborgen tot je ze aanzet. Dit is de meest gemaakte fout: *"ik zie Forecasting Configuratie niet"*.

Ga naar tab **Configuratie**, blok **Configuratie (Dashboard)**, en zet aan:

- **Help Tonen Op Dashboard**: toont bij elk blok een korte uitleg. Handig bij de eerste keer instellen.
- **PV Tonen Op Dashboard**: toont onder andere *Gielz Configuratie (PV)* en *Forecasting Configuratie (Negatieve Prijs)*.
- **Dynamisch Tonen Op Dashboard**: toont onder andere *Gielz Configuratie (Dynamisch)*.
- **Forecasting Tonen Op Dashboard**: toont *Forecasting Configuratie (Basis)* en *(Besparing)* en de forecasting-secties op tab Zendure.

De blokken van de optionele pakketten (EV, HVAC, Nordpool, Diagnose-export) verschijnen vanzelf zodra het pakket geladen is.

### Stap 3: De basis van Gielz nalopen

De forecasting gebruikt een paar instellingen van Gielz. Staan die niet goed, dan rekent de planner verkeerd. Loop ze één keer na. Twijfel je, druk dan eerst op de knop **Standaardinstellingen** bij *Gielz Configuratie (Basis)* en pas daarna aan.

| Blok | Instelling | Voorbeeld | Waarom het voor de forecasting telt |
|---|---|---|---|
| Gielz Configuratie (Opladen) | **Max. Oplaadvermogen** | 2400 W | Bepaalt hoeveel een laadslot oplevert: 2400 W × 15 minuten = 0,6 kWh per kwartier. Na een paar laadsessies gebruikt de planner het gemeten vermogen als dat lager is. |
| Gielz Configuratie (Laadpercentage) | **Min. / Max. Laadpercentage** | 10% / 100% | Bepaalt de bruikbare capaciteit: 5,76 kWh × (100 − 10)% = 5,18 kWh. |
| Gielz Configuratie (Dynamisch) | **Nord Pool-sensor** | `sensor.nordpool_kwh_nl_eur_3_10_021`, of met het [Nordpool-pakket](NL-Nordpool) `sensor.nordpool_kwh_nl_eur_5_09_0` | De prijzen waarmee gepland wordt. Gebruik een all-in prijs (met energiebelasting, opslag en btw). |
| Gielz Configuratie (Dynamisch) | **15 Minuten Tarieven Actief** | aan bij een kwartiercontract | Rekenen per kwartier of per uur. |
| Gielz Configuratie (Dynamisch) | **Minimale Spread** | 25% | Minimaal prijsverschil tussen duur en goedkoop voordat laden uit het net loont, net als bij Gielz: (duur − goedkoop) / goedkoop. Daarnaast toetst de planner apart dat laden na verlies goedkoper blijft. Hoger = alleen laden bij grote verschillen. |

**Had je de minimale spread verlaagd** (bijvoorbeeld naar 3–6%) omdat de planner vóór 2026.11.3 niets plande? Zet hem terug op je gewone waarde. Tot 2026.11.3 telde de planner het verlies dubbel; nu betekent de spread hetzelfde als bij Gielz.

**Controle:** op tab **Zendure** toont de grafiek *Dynamisch Vandaag* de prijzen van vandaag.

### Stap 4: Zonnepanelen-teller invullen

Ga naar tab **Configuratie**, blok **Forecasting Configuratie (Basis)**. Begin met de zonnepanelen-teller, die is het lastigst.

**Zonnepanelen productie sensor (totaal kWh)** moet een teller zijn die **sinds de installatie** oploopt en nooit op 0 terugspringt.

| | Voorbeeld | Waarom |
|---|---|---|
| ✅ Goed | `sensor.solaredge_ac_energy_kwh` met als waarde 18432,5 kWh | Totaalteller, loopt alleen op. |
| ❌ Fout | `sensor.solaredge_energy_today` | Springt elke nacht naar 0. |
| ❌ Fout | `sensor.solaredge_ac_power` met als waarde 1850 W | Dit is vermogen (W), geen energie (kWh). |

**Tip:** gebruik dezelfde sensor die je bij *Zonnepanelen* in het Energie-dashboard van Home Assistant hebt staan. Die is per definitie een goede totaalteller. Wh en MWh mogen ook; die worden automatisch omgerekend.

De set telt de **toename** van deze teller op. Een teller die even 0 meldt of terugspringt, een andere sensor invullen of een vervangen omvormer telt dus niet als productie. Zo'n genegeerde sprong zie je in het attribuut `laatste_sprong` van `sensor.forecast_teller_zon_productie`.

#### Eigen net-tellers (alleen als nodig)

De kWh-tellers van je P1-meter worden automatisch herkend bij SlimmeLezer/ESPHome DSMR, HomeWizard P1 en de DSMR-integratie. Heb je een andere meter, zoals een Shelly Pro 3EM (stroomtangen), P1 Monitor of DSMR Reader? Vul dan in hetzelfde blok in:

| Veld | Voorbeeld |
|---|---|
| **Net import teller (kWh, leeg = automatisch)** | `sensor.meter_import_tarief_1, sensor.meter_import_tarief_2` |
| **Net export teller (kWh, leeg = automatisch)** | `sensor.meter_export_tarief_1, sensor.meter_export_tarief_2` |

De namen hierboven zijn voorbeelden; zoek de kWh-tellers van je eigen meter op bij **Instellingen → Entiteiten**.

Meerdere sensoren met een komma worden opgeteld (bijvoorbeeld tarief 1 en 2). Wh en MWh worden omgerekend. Wisselen van bron geeft geen sprong in de tellers.

Zonder herkende of ingevulde teller rekent de set import en export uit het vermogen. Dat werkt, maar is minder nauwkeurig.

### Stap 5: Zonvoorspelling invullen

Vul in hetzelfde blok de twee voorspellingssensoren in.

| Veld | Solcast (aanbevolen) | Forecast.Solar |
|---|---|---|
| **Zon resterend vandaag sensor** | `sensor.solcast_pv_forecast_forecast_remaining_today` | `sensor.energy_production_today_remaining` |
| **Zon morgen sensor** | `sensor.solcast_pv_forecast_forecast_tomorrow` | `sensor.energy_production_tomorrow` |

De namen kunnen bij jou iets anders zijn (bijvoorbeeld met `_2` erachter). Zo vind je de juiste:

1. Ga naar **Instellingen → Apparaten en diensten → Entiteiten**.
2. Zoek op `solcast` (of `energy_production`).
3. Klik op de sensor, open het tandwiel en kopieer het **Entiteit-ID**.

**Let op:** vul het entiteit-ID in (begint met `sensor.`), niet de weergavenaam.

| | Wat je invult |
|---|---|
| ✅ Goed | `sensor.solcast_pv_forecast_forecast_tomorrow` |
| ❌ Fout | `Forecast Tomorrow` (de weergavenaam) |
| ❌ Fout | `solcast_pv_forecast_forecast_tomorrow` (zonder `sensor.`) |

**Waarom Solcast?** Solcast geeft een voorspelling per half uur. Daarmee weet de planner hoe laat de zon je verbruik gaat dekken, en hoeveel je tot dat moment nog uit de accu nodig hebt. Met Forecast.Solar werkt het meeste ook, maar dan schat de planner dat de zon het verbruik 3 uur na zonsopkomst dekt, blijft de rij *Zon* in de Plan Tijdlijn leeg en werkt *Vooraf ontladen* niet.

### Stap 6: Laadmarge, betrouwbaarheid en vasthouden kiezen

Deze instellingen bepalen hoe voorzichtig de planner is. Begin met de startwaarden en stel na een week bij.

| Instelling | Startwaarde | Wat het in het voorbeeld betekent |
|---|---|---|
| **Batterij laadmarge %** | 10% | 10% van 5,76 kWh = **0,58 kWh** extra buffer bovenop wat de planner verwacht nodig te hebben. |
| **Betrouwbaarheid zonvoorspelling %** | 0 (= 100%) | De voorspelling wordt gebruikt zoals hij is. |
| **Niet ontladen in goedkoop dal (accu sparen)** | uit | De accu ontlaadt zoals bij gewone NOM. |
| **Slim vasthouden** | aan | Haalt de accu het niet, dan bewaart hij zijn lading voor de duurste kwartieren. |
| **Kalibratie na dagen** | 0 (= 14) | Na 14 dagen zonder 100% laadt de planner de accu één keer vol. |

**Voorbeeld laadmarge.** De planner verwacht dat je tot morgenvroeg 3,2 kWh uit de accu nodig hebt. Met 10% marge mikt hij op 3,2 + 0,58 = 3,78 kWh. Is je avond onverwacht zwaarder (wasdroger, inductie), dan vangt die 0,58 kWh dat op.

- Koop je 's avonds vaak nog dure stroom in terwijl de accu leeg is? Verhoog de marge naar 15–20%.
- Is de accu 's ochtends vaak nog voor een groot deel vol? Verlaag naar 5%. Elke kWh die je onnodig laadt, kost je laad- en ontlaadverlies.

**Voorbeeld betrouwbaarheid.** Solcast voorspelt morgen 12 kWh. Op 80% rekent de planner met 12 × 0,8 = **9,6 kWh**, en laadt hij iets meer uit het net. Vergelijk na een week de voorspelling met wat je panelen echt opbrachten (Energie-dashboard). Zat Solcast steeds zo'n 20% te hoog, zet hem dan op 80%. Klopt hij goed, laat hem op 0. Verschilt het per seizoen, zet dan **Betrouwbaarheid per maand tonen** aan en vul per maand een waarde in; na afloop van een maand vult de set de gemeten waarde zelf in voor volgend jaar (zie [Hoe de forecasting werkt](NL-Forecasting-werking#betrouwbaarheid-zonvoorspelling-per-maand)).

**Niet ontladen in goedkoop dal.** Zet deze aan als je prijzen duidelijke dalen en pieken hebben (bijvoorbeeld 's middags goedkoop, 's avonds duur). De accu houdt dan zijn lading vast tijdens het goedkope dal, maar **alleen als er nog uit het net bijgeladen moet worden**. Redt de accu het met de zon, bijvoorbeeld in de zomer met een volle accu, dan ontlaadt hij gewoon: netstroom kopen terwijl de accu toch weer volloopt, is ook in een dal zonde. Laat hem de eerste week uit, zodat je eerst ziet hoe het gewone plan zich gedraagt. Zie [Hoe de forecasting werkt](NL-Forecasting-werking#goedkoop-dal-ontladen-vasthouden-optioneel).

**Slim vasthouden** staat los van de dal-schakelaar en standaard aan. Haalt de accu het einde van de avond niet en is er geen laadmoment meer, dan bewaart hij zijn lading voor de duurste kwartieren. Ligt er later een laadslot, dan levert hij nu niet als bijladen daar (na verlies) duurder is dan nu inkopen. Het kost geen extra verlies; zet hem alleen uit als je het gedrag van vóór 2026.11.5 wilt. Zie [Slim vasthouden](NL-Forecasting-werking#slim-vasthouden).

**Kalibratie na dagen.** De Zendure kalibreert bij 100%. Na zoveel dagen zonder 100% laadt de planner de accu één keer vol in de goedkoopste kwartieren (vanaf de helft wacht hij eerst op de zon). Laat op 0 (= 14 dagen); uitzetten met **Kalibratieladen uit**. Zie [Kalibratieladen](NL-Forecasting-werking#kalibratieladen).

### Stap 7: Besparing invullen (optioneel)

Alleen met het pakket `zendure_besparing.yaml`. Wil je zien wat zon, accu en je dynamische contract opleveren, vul dan het blok **Forecasting Configuratie (Besparing)** in. Gebruik all-in bedragen per kWh (met energiebelasting en btw). De bedragen hieronder zijn alleen voorbeelden; neem die van je eigen leverancier.

| Instelling | Voorbeeld | Toelichting |
|---|---|---|
| **Vast contract tarief levering** | € 0,28 | Wat je bij een vast contract zou betalen, om mee te vergelijken. |
| **Vast contract tarief teruglevering** | € 0,28 | Met volledige saldering gelijk aan levering. |
| **Dynamisch opslag levering** | € 0,00 | Laat op 0 als je Nord Pool-sensor al all-in prijzen toont. Toont hij alleen de kale marktprijs, vul dan de opslag in die je leverancier rekent (inkoopvergoeding, energiebelasting, btw). Met het Nordpool-pakket is dit veld verborgen. |
| **Accu aanschafprijs** | € 1.800 | Accu, omvormer en installatie samen. |

Opslag en bonus teruglevering vul je in bij *Forecasting Configuratie (Negatieve Prijs)* (stap 8): ze tellen ook mee voor de besparing.

**Controle:** hoe zie je of je sensor all-in is? Kijk naar de prijs van nu op tab Zendure. Ligt hij rond € 0,20–0,35, dan is hij waarschijnlijk all-in. Ligt hij rond € 0,05–0,15, dan is het de kale marktprijs.

### Stap 8: Niet terugleveren bij negatieve prijs

Ga naar tab **Configuratie**, blok **Forecasting Configuratie (Negatieve Prijs)** (onder *Gielz Configuratie (PV)*; zichtbaar met **PV Tonen Op Dashboard**). Het blok heeft vier delen.

#### Terugleverprijs

De module berekent per kwartier de **terugleverprijs**: marktprijs + bonus % (alleen bij een positieve marktprijs) + opslag teruglevering. Is die negatief, dan levert de installatie niet terug. De badge **Teruglevering** onder de titel toont de terugleverprijs van nu.

| Instelling | Voorbeeld | Toelichting |
|---|---|---|
| **Marktprijs sensor (kale marktprijs incl. btw)** | `sensor.nordpool_kwh_nl_eur_5_10_021` | Een Nord Pool-sensor zónder energiebelasting en opslag: die betaal je alleen bij levering. Met het [Nordpool-pakket](NL-Nordpool) wordt hij vanzelf ingevuld. Leeg = de Nord Pool-sensor van Gielz; dat klopt alleen als die de kale marktprijs toont. |
| **Opslag teruglevering (incl. btw)** | € −0,02 | Negatief als je leverancier per teruggeleverde kWh iets inhoudt. Bereik −0,50 tot 0,50; buiten −0,10 tot 0,10 toont het blok een waarschuwing (een opslag van −1,00 blokkeert teruglevering altijd). |
| **Bonus teruglevering % (over marktprijs)** | 0% | Alleen als je leverancier een percentage bovenop de marktprijs geeft. |

#### Zendure Pro (PV-ingangen)

Alleen zichtbaar bij een Zendure met zon-ingangen (Pro, Plus of Hyper).

1. Zet **Niet terugleveren bij negatieve prijs** aan.
2. **PV-export uitschakelen bij negatieve prijzen** gaat dan vanzelf aan. Bij een negatieve prijs zet de module Gielz' *PV Export Uitgeschakeld* aan en daarna weer uit. Laden uit zon en ontladen naar het huis blijven werken.

Heeft je Zendure geen zonnepanelen, of wil je alleen externe omvormers begrenzen? Zet **PV-export uitschakelen bij negatieve prijzen** dan uit.

#### Accu ontladen voor negatieve prijzen

| Instelling | Wat het doet |
|---|---|
| **Vooraf ontladen** | Komt er een venster met een negatieve terugleverprijs én zon-overschot, dan zorgt de planner dat de accu bij het begin leeg genoeg is om dat overschot op te nemen. Alleen in de modus *Dynamisch NOM + Forecasting*, en alleen met een zon-detailvoorspelling (Solcast). Staat standaard uit. |

Het zon-overschot telt volledig als er een betrouwbaarheid is ingevuld (per maand of algemeen), anders voor 75%. Het veld *Zonkrediet* bestaat sinds 2026.11.5 niet meer.

Zie [Hoe de forecasting werkt](NL-Forecasting-werking#vooraf-ontladen-voor-negatieve-prijzen-optioneel).

#### Externe omvormer (optioneel) managen bij negatieve prijzen

Heb je ook een **externe omvormer** (bijvoorbeeld SolarEdge naast de Zendure)? Kies bij **Aantal externe omvormers** 1 of 2 en vul per omvormer in:

| Type begrenzing | Voor | Limiter-entiteit | Wat de module doet |
|---|---|---|---|
| **Productielimiet** | SolarEdge, OpenDTU/Hoymiles, APsystems, Fronius Modbus | een `number.*`, bv. `number.solaredge_modbus_active_power_limit` | Regelt elke 10 s op de P1-meter: de omvormer voedt het huis maar levert niet terug. Vul ook de **vermogenssensor** in (W, bv. `sensor.solaredge_modbus_ac_power`). |
| **Exportlimiet** | GoodWe, Growatt | een `number.*` met de exportlimiet | Zet de exportlimiet op 0; de omvormer regelt zelf op zijn eigen meter. |
| (alleen aan/uit) | Enphase | een `switch.*` | Zet de schakelaar uit en daarna weer aan. |
| (via acties) | Huawei, Sofar | een `script.*` | Start het script met `blokkeren: true` of `false`. Een voorbeeld staat bovenin `zendure_negatieve_prijs.yaml`. |

De externe omvormer wordt pas begrensd als de Zendure het overschot niet meer kan opnemen (accu vol of laden op maximaal vermogen). Bij **2 omvormers** regelt de primaire (kies die met een productielimiet) op de P1-meter en gaat de secundaire helemaal naar het minimum. Na afloop zet de module alles terug zoals het was.

**SolarEdge Modbus Multi:** zet in de opties van de integratie *power control* aan, anders bestaat de limiet-entiteit niet.

**Controle:** bij een negatieve prijs verschijnt de rode badge **Export geblokkeerd** en staat er een regel in het logboek.

### Stap 9: Optionele pakketten

Elk optioneel pakket heeft een eigen pagina met de instellingen:

| Pakket | Wanneer zinvol |
|---|---|
| [EV](NL-EV) | Je laadt een auto thuis met een grannylader of een wallbox achter een slimme schakelaar. |
| [HVAC](NL-HVAC) | Je hebt een airco of warmtepomp die je niet (altijd) uit de accu wilt laten draaien. |
| [Nordpool](NL-Nordpool) | Je wilt de Nord Pool-sensoren voor levering en teruglevering niet zelf instellen. |
| [Diagnose-export](NL-Diagnose-export) | Je wilt een vraag stellen of een issue melden en alle gegevens in één keer meesturen. |

Zie [Optionele pakketten](NL-Optionele-pakketten) voor toevoegen en weghalen.

### Stap 10: De grafieksensor uitsluiten van de recorder

Zet dit in `configuration.yaml` en herstart Home Assistant:

```yaml
recorder:
  exclude:
    entities:
      - sensor.zendure_forecast_grafiek
```

Zonder deze regel krijg je in het logboek een waarschuwing dat de attributen te groot zijn. Er gaat niets mis, maar je database groeit onnodig.

### Stap 11: Modus kiezen en controleren

Kies op tab **Zendure** de modus **Dynamisch NOM + Forecasting**. Kijk daarna op dezelfde tab bij **Forecasting**:

| Controle | Goed | Niet goed → wat te doen |
|---|---|---|
| Meldingen bovenaan | Geen meldingen. | *Modus niet actief*: kies de modus. *Een zon-forecast sensor is niet ingevuld*: controleer stap 5. |
| **Status** | Laden, Wachten, Niet nodig of Niet gunstig. | *Geen prijzen*: controleer de Nord Pool-sensor (stap 3). *Geen batterijdata*: de Zendure is niet bereikbaar, controleer het IP-adres. |
| **Plan** | Een zin in gewone taal, bijvoorbeeld *"Volgende laadmoment: 13:00–14:30 (90 min, ongeveer 3,2 kWh, gemiddeld €0,189)"*. | Leeg of foutmelding: druk op **Herberekenen** en wacht een minuut. |
| *Verzamelde gegevens* → **Net** | *P1-meter (kWh-tellers)* | *Berekend uit vermogen*: je P1-tellers zijn niet herkend. Vul je eigen net-tellers in (stap 4). |
| *Verzamelde gegevens* → **Zonproductie** | Loopt op na een paar zonnige uren. | Blijft 0: de zonnepanelen-teller klopt niet (stap 4). |

Je hoeft na het aanpassen van een instelling niet op **Herberekenen** te drukken: de planner rekent bij elke wijziging en verder elk kwartier opnieuw.

### Wat je de eerste week kunt verwachten

De planner leert van je eigen huis. De eerste dagen is hij daarom voorzichtiger en minder precies.

| Wanneer | Wat er gebeurt |
|---|---|
| Direct | Het plan werkt met startwaarden: 8 kWh verbruik per dag en 30% direct zonverbruik. |
| Na ongeveer 2 uur | Je eigen dagverbruik wordt berekend. |
| Na de eerste zonnige uren | Je eigen direct zonverbruik wordt berekend. |
| Na 3 werkdagen en 1 weekend | Het verbruiksprofiel per uur is grotendeels gevuld: de planner ziet je avondpiek. Tot dan mengt hij de metingen met je daggemiddelde. |
| Na 7 dagen | Alle gegevens zijn op volle sterkte. Een goed moment om laadmarge en betrouwbaarheid bij te stellen (stap 6). |
| Na 2 werkweken en 5 weekenddagen | De verdeling van het verbruik binnen elk uur (per kwartier) telt volledig mee. Daarvoor schuift de planner geleidelijk van gelijk verdeeld naar je eigen patroon. |

Zijn de geleerde gegevens scheef geraakt, bijvoorbeeld door een verkeerde zonnepanelen-teller? Druk dan op **Verbruiksgegevens resetten** (zie [Naslag](#forecasting-configuratie-basis)). De planner begint dan opnieuw met startwaarden.

### Veelgemaakte fouten

| Wat je ziet | Oorzaak | Oplossing |
|---|---|---|
| Blok *Forecasting Configuratie (Basis)* ontbreekt | Verborgen. | Zet **Forecasting Tonen Op Dashboard** aan (stap 2). |
| Blok *Forecasting Configuratie (Negatieve Prijs)* ontbreekt | Verborgen, of het pakket is niet geplaatst. | Zet **PV Tonen Op Dashboard** aan (stap 2) en controleer stap 1. |
| Nieuwe velden of blokken ontbreken na een update | Het oude dashboard staat nog in Home Assistant. Een herstart werkt het dashboard niet bij. | Plak het nieuwe dashboard via de Raw configuratie-editor (stap 1). |
| Home Assistant start de configuratie niet na een update | Een oude `zendure_besparing.yaml` naast de nieuwe `zendure_negatieve_prijs.yaml`. | Vervang beide bestanden samen (zie [Optionele pakketten](NL-Optionele-pakketten#upgraden-van-een-versie-vóór-2026113)). |
| Oranje melding over de zon-forecast | Weergavenaam of typefout ingevuld. | Kopieer het entiteit-ID, beginnend met `sensor.` (stap 5). Hoofdletters en spaties (bv. `Sensor .solcast_…` door autocorrectie) haalt de set sinds 2026.11.5 zelf weg. |
| Melding *zonnepanelen-teller* of *net-teller bestaat niet* (tab Zendure) | Het ingevulde veld wijst niet naar een bestaande sensor. | Vul het juiste entiteit-ID in (stap 4). |
| Plan laadt veel meer dan verwacht | Zonsensor niet gevonden: die zon telt dan als 0 kWh. | Controleer de melding en stap 5. |
| Zonproductie en zelfverbruik blijven 0 | Dagteller of vermogenssensor ingevuld. | Gebruik een totaalteller in kWh (stap 4). |
| Gemiddeld gebruik of zonproductie over 7 dagen veel te hoog | Een sprong in een teller vóór 2026.11.3. | Druk één keer op **Verbruiksgegevens resetten**. |
| Status *Geen prijzen* | Nord Pool-sensor leeg of onjuist. | Stap 3. |
| *Niet terugleveren* grijpt pas in bij een flink negatieve prijs | De marktprijs-sensor is all-in. | Vul een kale marktprijs in bij **Marktprijs sensor** (stap 8). |
| *"Onderstaand plan is een simulatie"* | De modus staat nog op iets anders. | Kies **Dynamisch NOM + Forecasting** (stap 11). |
| Plan Tijdlijn blijft op *Loading…* | apexcharts-card of card-mod ontbreekt, of de planner moet nog rekenen. | Installeer beide via HACS en druk op **Herberekenen**. |
| *Gemeten laadvermogen* veel lager dan je echte laadvermogen | Oude metingen van vóór 2026.11.5 (balanceer-staart, zon van een andere omvormer). | Zie [Veelgestelde vragen](NL-Veelgestelde-vragen#gegevens). |

Meer vragen: [Veelgestelde vragen](NL-Veelgestelde-vragen).

## Naslag: alle instellingen

### Modus kiezen

Kies op het tabblad **Zendure** de modus **Dynamisch NOM + Forecasting**. In alle andere modi rekent de planner wel door, maar laadt hij niet; het dashboard meldt dan dat het plan een simulatie is.

### Forecasting Configuratie (Basis)

| Instelling | Wat het doet | Advies |
|---|---|---|
| **Zon resterend vandaag sensor** | Entiteit (kWh) met de zon die vandaag nog verwacht wordt. | Solcast: `sensor.solcast_pv_forecast_forecast_remaining_today`. Forecast.Solar werkt ook, maar zonder detail per half uur (zie hieronder). |
| **Zon morgen sensor** | Entiteit (kWh) met de verwachte zon voor morgen. | Solcast: `sensor.solcast_pv_forecast_forecast_tomorrow`. |
| **Zonnepanelen productie sensor (totaal kWh)** | Een oplopende totaalteller van je zonnepanelen. Daarmee berekent hij het zelfverbruik en het dagverbruik. | Bijvoorbeeld de energieteller van je omvormer (SolarEdge, Enphase, …). Wh en MWh worden automatisch omgerekend. Geen dagteller. |
| **Net import teller (kWh, leeg = automatisch)** | Eigen kWh-teller(s) voor import. Meerdere met een komma worden opgeteld. | Alleen invullen als *Verzamelde gegevens → Net* "Berekend uit vermogen" toont. |
| **Net export teller (kWh, leeg = automatisch)** | Idem voor export. | Idem. |
| **Batterij laadmarge %** | Extra buffer bovenop het verwachte batterijgebruik, als percentage van de accucapaciteit (0–50%). Vangt fouten in de voorspelling op. | 10% is een goed midden. Hoger: minder kans op dure inkoop, maar vaker onnodig laden (met verlies). Lager: scherper, meer risico. |
| **Betrouwbaarheid zonvoorspelling % (0 = 100%)** | De zonvoorspelling wordt met dit percentage vermenigvuldigd. Geldt voor maanden zonder eigen waarde; is er voor deze maand een waarde, dan toont het dashboard hier *Betrouwbaarheid zonvoorspelling nu (maandwaarde)*. | 80% als je voorspelling vaak te optimistisch is. Laat op 0 als hij goed klopt. |
| **Betrouwbaarheid per maand tonen** | Toont 12 maandvelden (*Januari % (0 = algemene waarde)* …), de meting van deze maand en **Maandwaarde niet automatisch invullen**. | Aan als de voorspelling per seizoen anders afwijkt. De gemeten waarde wordt na afloop van een maand vanzelf ingevuld, tenzij *niet automatisch* aan staat. |
| **Niet ontladen in goedkoop dal (accu sparen)** | Houdt de accu vast tijdens een goedkoop dal als er nog uit het net bijgeladen moet worden (zie [Hoe de forecasting werkt](NL-Forecasting-werking#goedkoop-dal-ontladen-vasthouden-optioneel)). De pad-check houdt er rekening mee. | Aan als je prijzen een duidelijk dal en duidelijke pieken hebben. |
| **Slim vasthouden (lading bewaren voor de duurste kwartieren)** | Haalt de accu het niet, dan bewaart hij zijn lading voor de duurste kwartieren; levert ook niet tussen twee laadslots als bijladen duurder is dan nu inkopen (zie [Slim vasthouden](NL-Forecasting-werking#slim-vasthouden)). | Aan (standaard). |
| **Kalibratie na dagen (0 = 14)** | Na zoveel dagen zonder 100% laadt de planner de accu één keer vol (zie [Kalibratieladen](NL-Forecasting-werking#kalibratieladen)). | 0 (= 14). Elke 1–2 weken, uiterlijk elke 30 dagen. |
| **Kalibratieladen uit** | Zet het kalibratieladen uit. | Uit (standaard). |
| Knop **Verbruiksgegevens resetten** | Wist het geleerde verbruiksprofiel (per uur en per kwartier) en de historie van 7 dagen (zonproductie, net, accu, gemiddeld gebruik, zelfverbruik; ook EV en HVAC). Met een bevestigingsvenster. | Alleen als de gegevens scheef zijn. Wist ook de metingen van het gemeten laadvermogen; de besparing blijft bewaard. |

**Waarom Solcast?** Solcast geeft per half uur een voorspelling (`detailedForecast`). Daarmee weet de planner wanneer de zon je verbruik gaat dekken, en dat gebruiken de pad-check en *Vooraf ontladen*. Zonder detail rekent hij met zonsopkomst + 3 uur. Ook de rij "Zon" in de Plan Tijdlijn heeft de detailvoorspelling nodig.

### Forecasting Configuratie (Negatieve Prijs)

Onder *Gielz Configuratie (PV)*; zichtbaar met **PV Tonen Op Dashboard**. Hoort bij de basis (`zendure_negatieve_prijs.yaml`).

| Instelling | Wat het doet |
|---|---|
| **Niet terugleveren bij negatieve prijs** | Hoofdschakelaar. Aan: bij een negatieve terugleverprijs grijpt de module in. |
| **PV-export uitschakelen bij negatieve prijzen** | Alleen bij een Zendure met zon-ingangen. Aan: Gielz' *PV Export Uitgeschakeld* gaat aan bij een negatieve prijs, en daarna weer uit. Gaat vanzelf aan als je de hoofdschakelaar aanzet. |
| **Vooraf ontladen** | De accu maakt vóór een negatief venster ruimte voor het zon-overschot. |
| **Marktprijs sensor (kale marktprijs incl. btw)** | De marktprijs voor teruglevering. Leeg = de Nord Pool-sensor van Gielz. Ook gebruikt door de besparing. |
| **Opslag teruglevering (incl. btw)** | Vast bedrag per kWh bij teruglevering; negatief als de leverancier iets inhoudt. |
| **Bonus teruglevering % (over marktprijs)** | Percentage van de marktprijs dat erbij komt, alleen als die prijs positief is. |
| **Aantal externe omvormers** | 0 = alleen de Zendure. 1 of 2 = ook externe omvormers begrenzen. |
| **Type begrenzing** | *Productielimiet* (regelt op de P1-meter) of *Exportlimiet* (gaat naar 0). Geldt voor de primaire omvormer met een `number.*`. |
| **Omvormer limiter entiteit** | `number.*`, `switch.*` of `script.*` van de (primaire) omvormer. |
| **Vermogenssensor externe omvormer (W)** | Alleen bij productielimiet; maakt het regelen sneller en nauwkeuriger. Zonder sensor regelt hij in stappen van 5%. |
| **Omvormer limiter entiteit (secundair)** | Alleen bij 2 omvormers. Gaat helemaal naar het minimum zodra de Zendure het overschot niet kan opnemen. |

De module zet alleen terug wat hij zelf heeft omgezet. Zet je het aantal op 0 terwijl er iets begrensd is, dan wordt dat eerst teruggezet.

Opslag en bonus teruglevering staan sinds 2026.11.3 in dit pakket (eerder in de besparing). De entiteiten heten nog `input_number.besparing_dyn_opslag_teruglevering` en `..._bonus_teruglevering`, dus ingestelde waarden zijn bewaard gebleven.

### Forecasting Configuratie (Besparing)

Alleen met `zendure_besparing.yaml`. Vul all-in prijzen per kWh in (inclusief energiebelasting en btw).

| Instelling | Wat het doet |
|---|---|
| **Vast contract tarief levering** | De leveringsprijs van een vast of variabel contract, om mee te vergelijken. |
| **Vast contract tarief teruglevering** | De terugleverprijs bij dat contract. Bij volledige saldering gelijk aan levering. |
| **Dynamisch opslag levering** | Opslag bovenop de prijs uit de Nord Pool-sensor. Is je sensor al all-in, laat dit op 0. Verborgen met het Nordpool-pakket. |
| **Accu aanschafprijs** | Wat de accu met omvormer en installatie kostte. Nodig voor de terugverdientijd. |
| **Accu al terugverdiend (vóór de meting)** | Optioneel: wat de accu opbracht vóórdat deze meting begon. |
| **Totaal opnieuw beginnen** | Zet alleen het totaal op nul; dag, maand en jaar lopen door. |

De besparing telt vanaf het moment dat het pakket draait; eerdere periodes worden niet achteraf berekend.

### Optionele pakketten

- **Forecasting Configuratie (EV)**: zie [EV](NL-EV#instellen).
- **Forecasting Configuratie (HVAC)**: zie [HVAC](NL-HVAC#instellen).
- **Forecasting Configuratie (Nordpool)**: zie [Nordpool](NL-Nordpool#instellen).
- **Diagnose-export**: zie [Diagnose-export](NL-Diagnose-export#exporteren).
- Kaart **Optionele pakketten**: welke pakketten geladen zijn (✅/➖).

### Wat niet (meer) ingesteld hoeft te worden

| Wat | Hoe het nu gaat |
|---|---|
| Zelfverbruik zon | Berekend vanaf dag 1 uit je eigen metingen. |
| Standaard dagverbruik | Berekend vanaf ongeveer 2 uur na installatie; elke dag nauwkeuriger. |
| Verbruik per uur en per kwartier | Geleerd uit je eigen meting (zie [Hoe de forecasting werkt](NL-Forecasting-werking#wat-de-planner-leert)). |
| P1-tellers | Automatisch herkend: SlimmeLezer/ESPHome DSMR (`sensor.energy_consumed_tariff_1/2`, `sensor.energy_produced_tariff_1/2`), HomeWizard P1 (`sensor.p1_meter_energy_import/export`) en de DSMR-integratie. Andere meters: vul de net-tellers in. |
| Rendement | Uit RTE totaal van Gielz. |
| Laadvermogen | Na een paar laadsessies gemeten; de planner gebruikt het gemeten vermogen als dat lager is dan het ingestelde. |
| Werkdag of weekend | Maandag tot en met vrijdag, of de Workday-integratie als die er is. |

### Instellingen van Gielz die de forecasting gebruikt

| Instelling (Gielz) | Gebruik in de forecasting |
|---|---|
| **Max. oplaadvermogen** | Vermogen waarmee in een laadslot uit het net geladen wordt; bepaalt hoeveel kWh een slot oplevert. Ook gebruikt door *Negatieve Prijs* om te zien of de Zendure op vol vermogen laadt. |
| **Max. ontlaadvermogen** | Wordt gebruikt in de Plan Tijdlijn. |
| **Oplaadmarge** | *Negatieve Prijs* mikt bij een productielimiet net onder deze marge, zodat de Zendure op vol vermogen blijft laden. |
| **PV Export Uitgeschakeld** | Wordt door *Negatieve Prijs* automatisch aan- en uitgezet. |
| **Minimale spread** | Minimaal bruto prijsverschil (duur − goedkoop) / goedkoop, net als bij Gielz. Geldt voor scenario B, de laadslots van vandaag, de pad-check en de indicatie voor morgen. |
| **15-minuten-prijzen** | Rekenen per kwartier of per uur. |
| **Nord Pool-sensor** | De prijzen van vandaag en morgen (ook voor de besparing, en voor de terugleverprijs als de Marktprijs sensor leeg is). |
| **Duurste periodes** | Gebruikt door de [HVAC](NL-HVAC)-optie *Duur uur*. |
| **Min./max. laadpercentage** | Bepalen de bruikbare capaciteit van de accu. |

### Configuratie (Dashboard)

- **Forecasting Tonen Op Dashboard**: toont of verbergt de forecasting-secties en *Forecasting Configuratie (Basis)* en *(Besparing)*.
- **PV Tonen Op Dashboard** (Gielz): toont ook *Forecasting Configuratie (Negatieve Prijs)*.
- De blokken van de optionele pakketten tonen zich vanzelf als het pakket geladen is.
- De algemene **helpteksten** van Gielz gelden ook voor alle forecasting-blokken.

### Vaste waarden

Bovenaan de planner in `zendure_forecasting.yaml` staan vaste waarden met het voorvoegsel `c_`, met uitleg erbij. Bijvoorbeeld de drempel om te beginnen met laden (0,3 kWh), de minimale grootte van een gat voor de pad-check (15 minuten, 0,2 kWh), hoe snel de verdeling per kwartier volledig meetelt, het zonkrediet zonder ingevulde betrouwbaarheid (75%) en de startwaarden. Je hoeft ze normaal niet aan te passen.

### Recorder

Sluit de grafieksensor uit van de recorder. De attributen zijn groter dan de limiet van de recorder (16 kB), en de historie heb je niet nodig:

```yaml
recorder:
  exclude:
    entities:
      - sensor.zendure_forecast_grafiek
```

Daarna is een herstart van Home Assistant nodig.

Zie ook: [Hoe de forecasting werkt](NL-Forecasting-werking) · [Dashboard](NL-Dashboard) · [Optionele pakketten](NL-Optionele-pakketten) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
