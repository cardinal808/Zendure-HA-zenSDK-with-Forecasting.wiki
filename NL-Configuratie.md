# Configuratie

*Geldt voor Forecasting 2026.11.2 · gebaseerd op Gielz v20261007*

Nieuw? Volg eerst de **[stap-voor-stap-handleiding](#stap-voor-stap)** hieronder. Daarna staat in de [Naslag](#naslag-alle-instellingen) per instelling wat hij doet.

## Stap voor stap

Reken op ongeveer een half uur. Alle voorbeelden gaan uit van een Zendure 2400 AC met twee accu's van 2,88 kWh (samen 5,76 kWh), Solcast en een SolarEdge-omvormer. Gebruik je iets anders, dan werkt het precies hetzelfde; alleen de namen van de sensoren verschillen.

### Stap 0: Controleer wat je nodig hebt

| Nodig | Waarom | Heb je het? |
|---|---|---|
| Het Gielz-pakket, werkend (zit ingebrepend in de download) | De forecasting bouwt erop voort. De modus *Nul op de meter* moet al werken. | Tab **Configuratie**, kaart *Gekoppelde Zendure*: je ziet een foto van je Zendure en een recente **Automatisering Hartslag**. |
| Een P1-meter in Home Assistant | Voor import, export en je verbruik. | HomeWizard P1, Zendure P1, SlimmeLezer/ESPHome, DSMR-integratie of andere werkende P1 meter in HA. |
| Een dynamisch contract en de Nord Pool-integratie (HACS) | Voor de prijzen van vandaag en morgen. | Je hebt een sensor zoals `sensor.nordpool_kwh_nl_eur_3_10_021`. |
| Een zonvoorspelling | Om te weten hoeveel zon er nog komt. | **Solcast PV Forecast** (aanbevolen) of **Forecast.Solar**. |
| Een totaalteller van je zonnepanelen | Om je zelfverbruik en dagverbruik te leren. | Een sensor in kWh die alleen maar oploopt (zie [stap 4](#stap-4-zonnepanelen-teller-invullen)). |
| apexcharts-card en card-mod (HACS) | Voor de grafieken en de Plan Tijdlijn. | Te vinden onder HACS → Frontend. |

Werkt het Gielz-pakket nog niet? Begin dan met de [wiki van Gielz](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki) en kom daarna terug.

### Stap 1: Bestanden plaatsen en herstarten

1. Zet `zendure_forecasting.yaml` en `zendure_besparing.yaml` in dezelfde `packages`-map als `zendure_gielz1986_nl.yaml`, en vervang `zendure_gielz1986_nl.yaml` door de versie uit deze set. Wil je niet terugleveren bij een negatieve prijs, zet er dan ook `zendure_negatieve_prijs.yaml` bij (zie [stap 8](#stap-8-niet-terugleveren-bij-negatieve-prijs-optioneel)).
2. Vervang de automatisering en het dashboard door de versies uit deze set (of voeg de wijzigingen samen met je eigen versie).
3. Herstart Home Assistant (een herstart, niet alleen YAML herladen: er komen nieuwe helpers bij).

**Controle:** onder Ontwikkelhulpmiddelen → Statussen bestaat `sensor.zendure_forecast_plan`.

### Stap 2: De instellingenblokken zichtbaar maken

Een deel van de blokken op de tab **Configuratie** is verborgen tot je ze aanzet. Dit is de meest gemaakte fout: *"ik zie Configuratie (Forecasting) niet"*.

Ga naar tab **Configuratie**, blok **Configuratie (Dashboard)**, en zet aan:

- **Help Tonen Op Dashboard**: toont bij elk blok een korte uitleg. Handig bij de eerste keer instellen.
- **PV Tonen Op Dashboard**: toont onder andere de blokken *Configuratie (PV)* en *Configuratie (Negatieve Prijs)*.
- **Dynamisch Tonen Op Dashboard**: toont onder andere het blok *Configuratie (Dynamisch)*.
- **Forecasting Tonen Op Dashboard**: toont de blokken *Configuratie (Forecasting)* en *Configuratie (Besparing)* en de forecasting-secties op tab Zendure.

### Stap 3: De basis van Gielz nalopen

De forecasting gebruikt een paar instellingen van Gielz. Staan die niet goed, dan rekent de planner verkeerd. Loop ze één keer na. Twijfel je, druk dan eerst op de knop **Standaardinstellingen** bij *Configuratie (Basis)* en pas daarna aan.

| Blok | Instelling | Voorbeeld | Waarom het voor de forecasting telt |
|---|---|---|---|
| Configuratie (Opladen) | **Max. Oplaadvermogen** | 2400 W | Bepaalt hoeveel een laadslot oplevert: 2400 W × 15 minuten = 0,6 kWh per kwartier. Na een paar laadsessies gebruikt de planner het gemeten vermogen als dat lager is. |
| Configuratie (Laadpercentage) | **Min. / Max. Laadpercentage** | 10% / 100% | Bepaalt de bruikbare capaciteit: 5,76 kWh × (100 − 10)% = 5,18 kWh. |
| Configuratie (Dynamisch) | **Nord Pool-sensor** | `sensor.nordpool_kwh_nl_eur_3_10_021` | De prijzen waarmee gepland wordt. |
| Configuratie (Dynamisch) | **15 Minuten Tarieven Actief** | aan bij een kwartiercontract | Rekenen per kwartier of per uur. |
| Configuratie (Dynamisch) | **Minimale Spread** | de standaardwaarde | Minimaal prijsverschil (in %, na verlies) voordat laden uit het net loont. Hoger = alleen laden bij grote verschillen. |

**Controle:** op tab **Zendure** toont de grafiek *Dynamisch Vandaag* de prijzen van vandaag.

### Stap 4: Zonnepanelen-teller invullen

Ga naar tab **Configuratie**, blok **Configuratie (Forecasting)**. Begin met de onderste sensor, die is het lastigst.

**Zonnepanelen productie sensor (totaal kWh)** moet een teller zijn die **sinds de installatie** oploopt en nooit op 0 terugspringt.

| | Voorbeeld | Waarom |
|---|---|---|
| ✅ Goed | `sensor.solaredge_ac_energy_kwh` met als waarde 18432,5 kWh | Totaalteller, loopt alleen op. |
| ❌ Fout | `sensor.solaredge_energy_today` | Springt elke nacht naar 0. |
| ❌ Fout | `sensor.solaredge_ac_power` met als waarde 1850 W | Dit is vermogen (W), geen energie (kWh). |

**Tip:** gebruik dezelfde sensor die je bij *Zonnepanelen* in het Energie-dashboard van Home Assistant hebt staan. Die is per definitie een goede totaalteller. Wh en MWh mogen ook; die worden automatisch omgerekend.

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

**Waarom Solcast?** Solcast geeft een voorspelling per half uur. Daarmee weet de planner hoe laat de zon je verbruik gaat dekken, en hoeveel je tot dat moment nog uit de accu nodig hebt. Met Forecast.Solar werkt alles ook, maar dan schat de planner dat de zon het verbruik 3 uur na zonsopkomst dekt, en blijft de rij *Zon* in de Plan Tijdlijn leeg.

### Stap 6: Laadmarge, betrouwbaarheid en dal kiezen

Deze drie bepalen hoe voorzichtig de planner is. Begin met de startwaarden en stel na een week bij.

| Instelling | Startwaarde | Wat het in het voorbeeld betekent |
|---|---|---|
| **Batterij laadmarge %** | 10% | 10% van 5,76 kWh = **0,58 kWh** extra buffer bovenop wat de planner verwacht nodig te hebben. |
| **Betrouwbaarheid zonvoorspelling %** | 0 (= 100%) | De voorspelling wordt gebruikt zoals hij is. |
| **Niet ontladen in goedkoop dal** | uit | De accu ontlaadt zoals bij gewone NOM. |

**Voorbeeld laadmarge.** De planner verwacht dat je tot morgenvroeg 3,2 kWh uit de accu nodig hebt. Met 10% marge mikt hij op 3,2 + 0,58 = 3,78 kWh. Is je avond onverwacht zwaarder (wasdroger, inductie), dan vangt die 0,58 kWh dat op.

- Koop je 's avonds vaak nog dure stroom in terwijl de accu leeg is? Verhoog de marge naar 15–20%.
- Is de accu 's ochtends vaak nog voor een groot deel vol? Verlaag naar 5%. Elke kWh die je onnodig laadt, kost je laad- en ontlaadverlies.

**Voorbeeld betrouwbaarheid.** Solcast voorspelt morgen 12 kWh. Op 80% rekent de planner met 12 × 0,8 = **9,6 kWh**, en laadt hij iets meer uit het net. Vergelijk na een week de voorspelling met wat je panelen echt opbrachten (Energie-dashboard). Zat Solcast steeds zo'n 20% te hoog, zet hem dan op 80%. Klopt hij goed, laat hem op 0.

**Niet ontladen in goedkoop dal.** Zet deze aan als je prijzen duidelijke dalen en pieken hebben (bijvoorbeeld 's middags goedkoop, 's avonds duur). De accu blijft dan vol tijdens het goedkope dal en levert pas in de dure uren. Haalt de accu het einde van de avond niet en is er geen laadmoment meer, dan bewaart hij zijn lading voor de duurste kwartieren (*slim vasthouden*). Laat hem de eerste week uit, zodat je eerst ziet hoe het gewone plan zich gedraagt. Zie [Hoe de forecasting werkt](NL-Forecasting-werking#goedkoop-dal-ontladen-vasthouden-optioneel).

### Stap 7: Besparing invullen (optioneel)

Wil je zien wat zon, accu en je dynamische contract opleveren, vul dan het blok **Configuratie (Besparing)** in. Gebruik all-in bedragen per kWh (met energiebelasting en btw). De bedragen hieronder zijn alleen voorbeelden; neem die van je eigen leverancier.

| Instelling | Voorbeeld | Toelichting |
|---|---|---|
| **Vast tarief levering** | € 0,28 | Wat je bij een vast contract zou betalen, om mee te vergelijken. |
| **Vast tarief teruglevering** | € 0,28 | Met volledige saldering gelijk aan levering. |
| **Dynamisch opslag levering** | € 0,00 | Laat op 0 als je Nord Pool-sensor al all-in prijzen toont. Toont hij alleen de kale marktprijs, vul dan de opslag in die je leverancier rekent (inkoopvergoeding, energiebelasting, btw). |
| **Dynamisch opslag teruglevering** | € −0,02 | Negatief als je leverancier per teruggeleverde kWh iets inhoudt. |
| **Dynamisch bonus teruglevering %** | 0% | Alleen als je leverancier een percentage bovenop de marktprijs geeft. |
| **Accu aanschafprijs** | € 1.800 | Accu, omvormer en installatie samen. |

**Controle:** hoe zie je of je sensor all-in is? Kijk naar de prijs van nu op tab Zendure. Ligt hij rond € 0,20–0,35, dan is hij waarschijnlijk all-in. Ligt hij rond € 0,05–0,15, dan is het de kale marktprijs.

### Stap 8: Niet terugleveren bij negatieve prijs (optioneel)

Alleen nodig als je `zendure_negatieve_prijs.yaml` hebt geplaatst (stap 1). De module berekent de **terugleverprijs** per kwartier: marktprijs + bonus % (alleen bij een positieve marktprijs) + opslag teruglevering, met de bedragen uit stap 7. Vul die dus eerst in. Is de terugleverprijs negatief, dan levert de installatie niet terug.

Ga naar tab **Configuratie**, blok **Configuratie (Negatieve Prijs)** (onder *Configuratie (PV)*; zichtbaar met **PV Tonen Op Dashboard**).

1. Zet **Niet terugleveren bij negatieve prijs** aan. Vanaf nu zet de module bij een negatieve prijs Gielz' **PV Export Uitgeschakeld** aan en daarna weer uit. Laden uit zon en ontladen naar het huis blijven werken.
2. Heb je ook een **externe omvormer** (bijvoorbeeld SolarEdge naast de Zendure)? Kies bij **Aantal externe omvormers** 1 of 2 en vul per omvormer in:

| Type begrenzing | Voor | Limiter-entiteit | Wat de module doet |
|---|---|---|---|
| **Productielimiet** | SolarEdge, OpenDTU/Hoymiles, APsystems, Fronius Modbus | een `number.*`, bv. `number.solaredge_modbus_active_power_limit` | Regelt elke 10 s op de P1-meter: de omvormer voedt het huis maar levert niet terug. Vul ook de **vermogenssensor** in (W, bv. `sensor.solaredge_modbus_ac_power`). |
| **Exportlimiet** | GoodWe, Growatt | een `number.*` met de exportlimiet | Zet de exportlimiet op 0; de omvormer regelt zelf op zijn eigen meter. |
| (alleen aan/uit) | Enphase | een `switch.*` | Zet de schakelaar uit en daarna weer aan. |
| (via acties) | Huawei, Sofar | een `script.*` | Start het script met `blokkeren: true` of `false`. Een voorbeeld staat bovenin `zendure_negatieve_prijs.yaml`. |

De externe omvormer wordt pas begrensd als de Zendure het overschot niet meer kan opnemen (accu vol of laden op maximaal vermogen). Bij **2 omvormers** regelt de primaire (kies die met een productielimiet) op de P1-meter en gaat de secundaire helemaal naar het minimum. Na afloop zet de module alles terug zoals het was.

**SolarEdge Modbus Multi:** zet in de opties van de integratie *power control* aan, anders bestaat de limiet-entiteit niet.

**Controle:** de badge **Teruglevering** in het blok toont de terugleverprijs van nu. Bij een negatieve prijs verschijnt de rode badge **Export geblokkeerd** en staat er een regel in het logboek.

### Stap 9: De grafieksensor uitsluiten van de recorder

Zet dit in `configuration.yaml` en herstart Home Assistant:

```yaml
recorder:
  exclude:
    entities:
      - sensor.zendure_forecast_grafiek
```

Zonder deze regel krijg je in het logboek een waarschuwing dat de attributen te groot zijn. Er gaat niets mis, maar je database groeit onnodig.

### Stap 10: Modus kiezen en controleren

Kies op tab **Zendure** de modus **Dynamisch NOM + Forecasting**. Kijk daarna op dezelfde tab bij **Forecasting**:

| Controle | Goed | Niet goed → wat te doen |
|---|---|---|
| Meldingen bovenaan | Geen meldingen. | *Modus niet actief*: kies de modus. *Een zon-forecast sensor is niet ingevuld*: controleer stap 5. |
| **Status** | Laden, Wachten, Niet nodig of Niet gunstig. | *Geen prijzen*: controleer de Nord Pool-sensor (stap 3). *Geen batterijdata*: de Zendure is niet bereikbaar, controleer het IP-adres. |
| **Plan** | Een zin in gewone taal, bijvoorbeeld *"Volgende laadmoment: 13:00–14:30 (90 min, ongeveer 3,2 kWh, gemiddeld €0,189)"*. | Leeg of foutmelding: druk op **Herberekenen** en wacht een minuut. |
| *Verzamelde gegevens* → **Net** | *P1-meter (kWh-tellers)* | *Berekend uit vermogen*: je P1-tellers zijn niet herkend. Het werkt, maar iets minder precies; meld welke P1 je hebt. |
| *Verzamelde gegevens* → **Zonproductie** | Loopt op na een paar zonnige uren. | Blijft 0: de zonnepanelen-teller klopt niet (stap 4). |

Je hoeft na het aanpassen van een instelling niet op **Herberekenen** te drukken: de planner rekent bij elke wijziging en verder elke minuut opnieuw.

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

### Veelgemaakte fouten

| Wat je ziet | Oorzaak | Oplossing |
|---|---|---|
| Blok *Configuratie (Forecasting)* ontbreekt | Verborgen. | Zet **Forecasting Tonen Op Dashboard** aan (stap 2). |
| Blok *Configuratie (Negatieve Prijs)* ontbreekt | Verborgen, of het pakket is niet geplaatst. | Zet **PV Tonen Op Dashboard** aan (stap 2) en controleer stap 1. |
| Oranje melding over de zon-forecast | Weergavenaam of typefout ingevuld. | Kopieer het entiteit-ID, beginnend met `sensor.` (stap 5). |
| Plan laadt veel meer dan verwacht | Zonsensor niet gevonden: die zon telt dan als 0 kWh. | Controleer de melding en stap 5. |
| Zonproductie en zelfverbruik blijven 0 | Dagteller of vermogenssensor ingevuld. | Gebruik een totaalteller in kWh (stap 4). |
| Status *Geen prijzen* | Nord Pool-sensor leeg of onjuist. | Stap 3. |
| *"Onderstaand plan is een simulatie"* | De modus staat nog op iets anders. | Kies **Dynamisch NOM + Forecasting** (stap 10). |
| Plan Tijdlijn blijft op *Loading…* | apexcharts-card of card-mod ontbreekt, of de planner moet nog rekenen. | Installeer beide via HACS en druk op **Herberekenen**. |

Meer vragen: [Veelgestelde vragen](NL-Veelgestelde-vragen).

## Naslag: alle instellingen

### Modus kiezen

Kies op het tabblad **Zendure** de modus **Dynamisch NOM + Forecasting**. In alle andere modi rekent de planner wel door, maar laadt hij niet; het dashboard meldt dan dat het plan een simulatie is.

### Configuratie (Forecasting)

Op het tabblad **Configuratie**, blok **Configuratie (Forecasting)**:

| Instelling | Wat het doet | Advies |
|---|---|---|
| **Zon resterend vandaag sensor** | Entiteit (kWh) met de zon die vandaag nog verwacht wordt. | Solcast: `sensor.solcast_pv_forecast_forecast_remaining_today`. Forecast.Solar werkt ook, maar zonder detail per half uur (zie hieronder). |
| **Zon morgen sensor** | Entiteit (kWh) met de verwachte zon voor morgen. | Solcast: `sensor.solcast_pv_forecast_forecast_tomorrow`. |
| **Zonnepanelen productie sensor (totaal kWh)** | Een oplopende totaalteller van je zonnepanelen. Daarmee berekent hij het zelfverbruik en het dagverbruik. | Bijvoorbeeld de energieteller van je omvormer (SolarEdge, Enphase, …). Wh en MWh worden automatisch omgerekend. Geen dagteller. |
| **Batterij laadmarge %** | Extra buffer bovenop het verwachte batterijgebruik, als percentage van de accucapaciteit (0–50%). Vangt fouten in de voorspelling op. | 10% is een goed midden. Hoger: minder kans op dure inkoop, maar vaker onnodig laden (met verlies). Lager: scherper, meer risico. |
| **Betrouwbaarheid zonvoorspelling %** | De zonvoorspelling wordt met dit percentage vermenigvuldigd. 0 = 100%. | 80% als je voorspelling vaak te optimistisch is. Laat op 0 als hij goed klopt. |
| **Niet ontladen in goedkoop dal** | Houdt de accu vast tijdens een goedkoop dal als er nog bijgeladen moet worden, en bewaart de lading voor de duurste kwartieren als de accu het niet haalt (zie [Hoe de forecasting werkt](NL-Forecasting-werking#goedkoop-dal-ontladen-vasthouden-optioneel)). De pad-check houdt er rekening mee. | Aan als je prijzen een duidelijk dal en duidelijke pieken hebben. |

**Waarom Solcast?** Solcast geeft per half uur een voorspelling (`detailedForecast`). Daarmee weet de planner wanneer de zon je verbruik gaat dekken, en dat gebruikt de pad-check. Zonder detail rekent hij met zonsopkomst + 3 uur. Ook de rij "Zon" in de Plan Tijdlijn heeft de detailvoorspelling nodig.

### Configuratie (Besparing)

Op het tabblad **Configuratie**, blok **Configuratie (Besparing)**. Vul all-in prijzen per kWh in (inclusief energiebelasting en btw).

| Instelling | Wat het doet |
|---|---|
| **Vast tarief levering** | De leveringsprijs van een vast of variabel contract, om mee te vergelijken. |
| **Vast tarief teruglevering** | De terugleverprijs bij dat contract. Bij volledige saldering gelijk aan levering. |
| **Dynamisch opslag levering** | Opslag bovenop de prijs uit de Nord Pool-sensor. Is je sensor al all-in, laat dit op 0. |
| **Dynamisch opslag teruglevering** | Vast bedrag per kWh bij teruglevering; negatief als de leverancier iets inhoudt. Telt ook mee voor de terugleverprijs bij *Negatieve Prijs*. |
| **Dynamisch bonus teruglevering %** | Percentage van de marktprijs dat er bij teruglevering bijkomt, alleen als die prijs positief is. Telt ook mee voor de terugleverprijs bij *Negatieve Prijs*. |
| **Accu aanschafprijs** | Wat de accu met omvormer en installatie kostte. Nodig voor de terugverdientijd. |
| **Accu al terugverdiend (vóór de meting)** | Optioneel: wat de accu opbracht vóórdat deze meting begon. |
| **Totaal opnieuw beginnen** | Zet alleen het totaal op nul; dag, maand en jaar lopen door. |

De besparing telt vanaf het moment dat het pakket draait; eerdere periodes worden niet achteraf berekend.

### Configuratie (Negatieve Prijs)

Op het tabblad **Configuratie**, blok **Configuratie (Negatieve Prijs)**, onder *Configuratie (PV)*. Alleen met `zendure_negatieve_prijs.yaml`.

| Instelling | Wat het doet |
|---|---|
| **Niet terugleveren bij negatieve prijs** | Aan: bij een negatieve terugleverprijs gaat Gielz' *PV Export Uitgeschakeld* aan, en daarna weer uit. |
| **Aantal externe omvormers** | 0 = alleen de Zendure. 1 of 2 = ook externe omvormers begrenzen. |
| **Type begrenzing** | *Productielimiet* (regelt op de P1-meter) of *Exportlimiet* (gaat naar 0). Geldt voor de primaire omvormer met een `number.*`. |
| **Omvormer limiter entiteit** | `number.*`, `switch.*` of `script.*` van de (primaire) omvormer. |
| **Vermogenssensor externe omvormer (W)** | Alleen bij productielimiet; maakt het regelen sneller en nauwkeuriger. Zonder sensor regelt hij in stappen van 5%. |
| **Omvormer limiter entiteit (secundair)** | Alleen bij 2 omvormers. Gaat helemaal naar het minimum zodra de Zendure het overschot niet kan opnemen. |

De module zet alleen terug wat hij zelf heeft omgezet. Zet je het aantal op 0 terwijl er iets begrensd is, dan wordt dat eerst teruggezet.

### Wat niet (meer) ingesteld hoeft te worden

| Wat | Hoe het nu gaat |
|---|---|
| Zelfverbruik zon | Berekend vanaf dag 1 uit je eigen metingen. |
| Standaard dagverbruik | Berekend vanaf ongeveer 2 uur na installatie; elke dag nauwkeuriger. |
| Verbruik per uur en per kwartier | Geleerd uit je eigen meting (zie [Hoe de forecasting werkt](NL-Forecasting-werking#wat-de-planner-leert)). |
| P1-tellers | Automatisch herkend: SlimmeLezer/ESPHome DSMR (`sensor.energy_consumed_tariff_1/2`, `sensor.energy_produced_tariff_1/2`), HomeWizard P1 (`sensor.p1_meter_energy_import/export`) en de DSMR-integratie. |
| Rendement | Uit RTE totaal van Gielz. |
| Werkdag of weekend | Maandag tot en met vrijdag, of de Workday-integratie als die er is. |

### Instellingen van Gielz die de forecasting gebruikt

| Instelling (Gielz) | Gebruik in de forecasting |
|---|---|
| **Max. oplaadvermogen** | Vermogen waarmee in een laadslot uit het net geladen wordt; bepaalt hoeveel kWh een slot oplevert. Ook gebruikt door *Negatieve Prijs* om te zien of de Zendure op vol vermogen laadt. |
| **Max. ontlaadvermogen** | Wordt gebruikt in de Plan Tijdlijn. |
| **Oplaadmarge** | *Negatieve Prijs* mikt bij een productielimiet net onder deze marge, zodat de Zendure op vol vermogen blijft laden. |
| **PV Export Uitgeschakeld** | Wordt door *Negatieve Prijs* automatisch aan- en uitgezet. |
| **Minimale spread** | Minimaal prijsverschil voor scenario B en voor een laadslot (na verlies). |
| **15-minuten-prijzen** | Rekenen per kwartier of per uur. |
| **Nord Pool-sensor** | De prijzen van vandaag en morgen (ook voor de besparing en de terugleverprijs). |
| **Min./max. laadpercentage** | Bepalen de bruikbare capaciteit van de accu. |

### Configuratie (Dashboard)

- **Forecasting Tonen Op Dashboard**: toont of verbergt de forecasting-secties en de configuratieblokken voor Forecasting en Besparing.
- **PV Tonen Op Dashboard** (Gielz): toont ook het blok *Configuratie (Negatieve Prijs)*.
- De algemene **helpteksten** van Gielz gelden ook voor de forecasting-, besparings- en negatieve-prijssecties.

### Vaste waarden

Bovenaan de planner in `zendure_forecasting.yaml` staan vaste waarden met het voorvoegsel `c_`, met uitleg erbij. Bijvoorbeeld de drempel om te beginnen met laden (0,3 kWh), de minimale grootte van een gat voor de pad-check (15 minuten, 0,2 kWh), hoe snel de verdeling per kwartier volledig meetelt en de startwaarden. Je hoeft ze normaal niet aan te passen.

### Recorder

Sluit de grafieksensor uit van de recorder. De attributen zijn groter dan de limiet van de recorder (16 kB), en de historie heb je niet nodig:

```yaml
recorder:
  exclude:
    entities:
      - sensor.zendure_forecast_grafiek
```

Daarna is een herstart van Home Assistant nodig.

Zie ook: [Hoe de forecasting werkt](NL-Forecasting-werking) · [Dashboard](NL-Dashboard) · [Veelgestelde vragen](NL-Veelgestelde-vragen)
