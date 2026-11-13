# Configuration

*Applies to Forecasting 2026.11.5 · based on Gielz v20261113*

New? Follow the **[step-by-step guide](#step-by-step)** below first. After that, the [Reference](#reference-all-settings) explains what each setting does.

## Step by step

Allow about half an hour. All examples assume a Zendure 2400 AC with two 2.88 kWh batteries (5.76 kWh together), Solcast and a SolarEdge inverter. If you use something else it works exactly the same; only the sensor names differ.

### Step 0: Check what you need

| Needed | Why | Do you have it? |
|---|---|---|
| The Gielz package, working | The forecasting builds on it. The *Smart Matching* mode must already work. | **Settings** tab, card *Connected Zendure*: you see a photo of your Zendure and a recent **Automation Heartbeat**. |
| A grid (P1) meter in Home Assistant | For import, export and your usage. | HomeWizard P1, SlimmeLezer/ESPHome, the DSMR integration, or another meter with kWh counters (see [step 4](#step-4-fill-in-the-solar-panel-counter)). |
| A dynamic contract and the Nord Pool integration (HACS) | For today's and tomorrow's prices. | You have a sensor like `sensor.nordpool_kwh_nl_eur_3_10_021`. Not yet? The optional [Nordpool package](EN-Nordpool) creates the sensors for you. |
| A solar forecast | To know how much sun is still coming. | **Solcast PV Forecast** (recommended) or **Forecast.Solar**. |
| A total counter of your solar panels | To learn your self-consumption and daily usage. | A sensor in kWh that only goes up (see [step 4](#step-4-fill-in-the-solar-panel-counter)). |
| apexcharts-card and card-mod (HACS) | For the charts and the Plan Timeline. | Under HACS → Frontend. |

Gielz package not working yet? Start with the [Gielz wiki](https://github.com/Gielz1986/Zendure-HA-zenSDK/wiki) and come back afterwards.

### Step 1: Place the files and restart

The set consists of a core and five optional packages (see [Optional packages](EN-Optional-packages)). In the repository the core is in the `packages` folder and the rest in `optional packages`.

1. Put the **three required** files in your own `packages` folder:
   - `zendure_gielz1986_global.yaml` (replaces your current Gielz package);
   - `zendure_forecasting_global.yaml`;
   - `zendure_negative_price_global.yaml`.
2. Want the **Savings** tab? Also put `zendure_savings_global.yaml` from `optional packages` in the same folder. The other optional packages come in [step 9](#step-9-optional-packages).
3. Replace the automation and the dashboard with the versions from this set (or merge the changes into your own version). You paste the dashboard in Home Assistant via **Edit dashboard → Raw configuration editor**.
4. **Restart** Home Assistant: a restart, not just a YAML reload, because new helpers are added.

**Check:** under Developer tools → States, `sensor.zendure_forecast_plan` exists.

### Step 2: Make the settings blocks visible

Some blocks on the **Settings** tab are hidden until you turn them on. This is the most common mistake: *"I can't see Forecasting Configuration"*.

Go to the **Settings** tab, block **Configuration (Dashboard)**, and turn on:

- **Show Help On Dashboard**: shows a short explanation with each block. Handy the first time.
- **Show PV On Dashboard**: shows among others *Gielz Configuration (PV)* and *Forecasting Configuration (Negative Price)*.
- **Show Dynamic On Dashboard**: shows among others *Gielz Configuration (Dynamic)*.
- **Show Forecasting On Dashboard**: shows *Forecasting Configuration (Basic)* and *(Savings)* and the forecasting sections on the Zendure tab.

The blocks of the optional packages (EV, HVAC, Nordpool, Diagnostics export) appear by themselves once the package is loaded.

### Step 3: Check the Gielz basics

The forecasting uses a few Gielz settings. If they are wrong, the planner calculates wrong. Check them once. In doubt, first press **Restore default settings** under *Gielz Configuration (Basic)* and adjust afterwards.

| Block | Setting | Example | Why it matters for the forecasting |
|---|---|---|---|
| Gielz Configuration (Charging) | **Max. Charge Power** | 2400 W | Determines what a charge slot yields: 2400 W × 15 minutes = 0.6 kWh per quarter hour. After a few charging sessions the planner uses the measured power if that is lower. |
| Gielz Configuration (State Of Charge) | **Min. / Max. State Of Charge** | 10% / 100% | Determines the usable capacity: 5.76 kWh × (100 − 10)% = 5.18 kWh. |
| Gielz Configuration (Dynamic) | **Nord Pool sensor** | `sensor.nordpool_kwh_nl_eur_3_10_021`, or with the [Nordpool package](EN-Nordpool) `sensor.nordpool_kwh_nl_eur_5_09_0` | The prices the plan uses. Use an all-in price (with energy tax, markup and VAT). |
| Gielz Configuration (Dynamic) | **15 Minute Interval** | on with a quarter-hour contract | Calculate per quarter hour or per hour. |
| Gielz Configuration (Dynamic) | **Minimal Spread** | 25% | Minimum price difference between expensive and cheap before charging from the grid pays off, just like in Gielz: (expensive − cheap) / cheap. Separately, the planner checks that charging stays cheaper after losses. Higher = only charge at large differences. |

**Did you lower the minimal spread** (for example to 3–6%) because the planner planned nothing before 2026.11.3? Set it back to your normal value. Until 2026.11.3 the planner counted the loss twice; now the spread means the same as in Gielz.

**Check:** on the **Zendure** tab the chart *Dynamic Today* shows today's prices.

### Step 4: Fill in the solar panel counter

Go to the **Settings** tab, block **Forecasting Configuration (Basic)**. Start with the solar panel counter, that one is the trickiest.

**Solar panels production sensor (total kWh)** must be a counter that has been going up **since installation** and never jumps back to 0.

| | Example | Why |
|---|---|---|
| ✅ Good | `sensor.solaredge_ac_energy_kwh` with a value of 18432.5 kWh | Total counter, only goes up. |
| ❌ Wrong | `sensor.solaredge_energy_today` | Jumps to 0 every night. |
| ❌ Wrong | `sensor.solaredge_ac_power` with a value of 1850 W | This is power (W), not energy (kWh). |

**Tip:** use the same sensor you have under *Solar panels* in Home Assistant's Energy dashboard. That is by definition a good total counter. Wh and MWh are fine too; they are converted automatically.

The set adds up the **increase** of this counter. A counter that briefly reports 0 or jumps back, entering a different sensor, or a replaced inverter therefore does not count as production. Such an ignored jump shows in the attribute `last_jump` of `sensor.forecast_counter_solar_production`.

#### Your own grid counters (only if needed)

The kWh counters of your grid meter are detected automatically for SlimmeLezer/ESPHome DSMR, HomeWizard P1 and the DSMR integration. Do you have a different meter, such as a Shelly Pro 3EM (clamps), P1 Monitor or DSMR Reader? Then fill in, in the same block:

| Field | Example |
|---|---|
| **Grid import counter (kWh, empty = automatic)** | `sensor.meter_import_tariff_1, sensor.meter_import_tariff_2` |
| **Grid export counter (kWh, empty = automatic)** | `sensor.meter_export_tariff_1, sensor.meter_export_tariff_2` |

The names above are examples; look up the kWh counters of your own meter under **Settings → Entities**. Several sensors separated by commas are added up (for example tariff 1 and 2). Wh and MWh are converted. Switching source does not cause a jump in the counters.

Without a detected or filled-in counter, the set calculates import and export from power. That works, but is less accurate.

### Step 5: Fill in the solar forecast

Fill in the two forecast sensors in the same block.

| Field | Solcast (recommended) | Forecast.Solar |
|---|---|---|
| **Solar remaining today sensor** | `sensor.solcast_pv_forecast_forecast_remaining_today` | `sensor.energy_production_today_remaining` |
| **Solar tomorrow sensor** | `sensor.solcast_pv_forecast_forecast_tomorrow` | `sensor.energy_production_tomorrow` |

The names may be slightly different for you (for example with `_2` at the end). How to find the right one:

1. Go to **Settings → Devices & services → Entities**.
2. Search for `solcast` (or `energy_production`).
3. Click the sensor, open the cog and copy the **Entity ID**.

**Note:** enter the entity ID (starts with `sensor.`), not the display name.

| | What you enter |
|---|---|
| ✅ Good | `sensor.solcast_pv_forecast_forecast_tomorrow` |
| ❌ Wrong | `Forecast Tomorrow` (the display name) |
| ❌ Wrong | `solcast_pv_forecast_forecast_tomorrow` (without `sensor.`) |

**Why Solcast?** Solcast gives a forecast per half hour. With it the planner knows when the sun will cover your usage, and how much you still need from the battery until then. With Forecast.Solar most things work too, but then the planner assumes the sun covers usage 3 hours after sunrise, the *Solar* row in the Plan Timeline stays empty and *Pre-discharge* does not work.

### Step 6: Choose charge margin, reliability and holding

These settings determine how cautious the planner is. Start with the starting values and adjust after a week.

| Setting | Starting value | What it means in the example |
|---|---|---|
| **Battery charge margin %** | 10% | 10% of 5.76 kWh = **0.58 kWh** extra buffer on top of what the planner expects to need. |
| **Solar forecast reliability %** | 0 (= 100%) | The forecast is used as is. |
| **Hold discharge in cheap dip (save the battery)** | off | The battery discharges as with normal Smart Matching. |
| **Smart hold** | on | If the battery won't make it, it keeps its charge for the most expensive quarter hours. |
| **Calibration after days** | 0 (= 14) | After 14 days without 100% the planner charges the battery full once. |

**Charge margin example.** The planner expects you to need 3.2 kWh from the battery until tomorrow morning. With a 10% margin it aims for 3.2 + 0.58 = 3.78 kWh. If your evening is heavier than expected (tumble dryer, induction), that 0.58 kWh covers it.

- Do you often still buy expensive power in the evening with an empty battery? Raise the margin to 15–20%.
- Is the battery often still largely full in the morning? Lower it to 5%. Every kWh you charge unnecessarily costs you charge and discharge loss.

**Reliability example.** Solcast forecasts 12 kWh tomorrow. At 80% the planner uses 12 × 0.8 = **9.6 kWh**, and charges a little more from the grid. After a week compare the forecast with what your panels actually produced (Energy dashboard). If Solcast was consistently about 20% too high, set it to 80%. If it is accurate, leave it at 0. If it differs per season, turn on **Show reliability per month** and enter a value per month; after a month ends the set fills in the measured value itself for next year (see [How the forecasting works](EN-How-forecasting-works#solar-forecast-reliability-per-month)).

**Hold discharge in cheap dip.** Turn this on if your prices have clear dips and peaks (for example cheap in the afternoon, expensive in the evening). The battery then holds its charge during the cheap dip, but **only when grid charging is still needed**. If the battery makes it with the sun, for example in summer with a full battery, it discharges as usual: buying grid power while the battery fills up again anyway is a waste, even in a dip. Leave it off the first week, so you first see how the normal plan behaves. See [How the forecasting works](EN-How-forecasting-works#cheap-dip-hold-discharge-optional).

**Smart hold** is separate from the dip switch and on by default. If the battery won't make it to the end of the evening and there is no charge moment left, it keeps its charge for the most expensive quarter hours. If a charge slot follows later, it does not deliver now when topping up there (after losses) is more expensive than buying now. It costs no extra loss; only turn it off if you want the behaviour from before 2026.11.5. See [Smart hold](EN-How-forecasting-works#smart-hold).

**Calibration after days.** The Zendure calibrates at 100%. After this many days without 100% the planner charges the battery full once in the cheapest quarter hours (from halfway it first waits for the sun). Leave at 0 (= 14 days); turn it off with **Calibration charging off**. See [Calibration charging](EN-How-forecasting-works#calibration-charging).

### Step 7: Fill in savings (optional)

Only with the `zendure_savings_global.yaml` package. If you want to see what solar, battery and your dynamic contract bring in, fill in the block **Forecasting Configuration (Savings)**. Use all-in amounts per kWh (with energy tax and VAT). The amounts below are only examples; use those of your own supplier.

| Setting | Example | Explanation |
|---|---|---|
| **Fixed contract supply tariff** | € 0.28 | What you would pay on a fixed contract, to compare with. |
| **Fixed contract feed-in tariff** | € 0.28 | Equal to supply with full net metering. |
| **Dynamic supply markup** | € 0.00 | Leave at 0 if your Nord Pool sensor already shows all-in prices. If it shows only the bare market price, enter the markup your supplier charges (purchase fee, energy tax, VAT). Hidden with the Nordpool package. |
| **Battery purchase price** | € 1,800 | Battery, inverter and installation together. |

You fill in the feed-in markup and bonus under *Forecasting Configuration (Negative Price)* (step 8): they count for the savings too.

**Check:** how do you know whether your sensor is all-in? Look at the current price on the Zendure tab. Around € 0.20–0.35 means it is probably all-in. Around € 0.05–0.15 means it is the bare market price.

### Step 8: No export at negative price

Go to the **Settings** tab, block **Forecasting Configuration (Negative Price)** (below *Gielz Configuration (PV)*; visible with **Show PV On Dashboard**). The block has four parts.

#### Feed-in price

The module calculates the **feed-in price** per quarter hour: market price + bonus % (only with a positive market price) + feed-in markup. When it is negative, the installation does not export. The **Feed-in** badge below the title shows the current feed-in price.

| Setting | Example | Explanation |
|---|---|---|
| **Market price sensor (bare market price incl. VAT)** | `sensor.nordpool_kwh_nl_eur_5_10_021` | A Nord Pool sensor *without* energy tax and markup: you only pay those on supply. With the [Nordpool package](EN-Nordpool) it is filled in automatically. Empty = Gielz's Nord Pool sensor; that is only right if it shows the bare market price. |
| **Feed-in markup (incl. VAT)** | € −0.02 | Negative if your supplier deducts something per exported kWh. Range −0.50 to 0.50; outside −0.10 to 0.10 the block shows a warning (a markup of −1.00 always blocks export). |
| **Feed-in bonus % (of market price)** | 0% | Only if your supplier pays a percentage on top of the market price. |

#### Zendure Pro (PV inputs)

Only visible with a Zendure that has solar inputs (Pro, Plus or Hyper).

1. Turn on **No export at negative price**.
2. **Disable PV export at negative prices** then turns on by itself. At a negative price the module turns on Gielz's *PV Export Disabled* and turns it off again afterwards. Charging from solar and discharging to the house keep working.

Does your Zendure have no solar panels, or do you only want to limit external inverters? Then turn **Disable PV export at negative prices** off.

#### Discharge battery ahead of negative prices

| Setting | What it does |
|---|---|
| **Pre-discharge** | When a window with a negative feed-in price *and* solar surplus is coming, the planner makes sure the battery is empty enough at the start to absorb that surplus. Only in the mode *Dynamic Smart Matching + Forecasting*, and only with a detailed solar forecast (Solcast). Off by default. |

The solar surplus counts in full if a reliability is filled in (per month or general), otherwise for 75%. The *Solar credit* field no longer exists since 2026.11.5.

See [How the forecasting works](EN-How-forecasting-works#pre-discharge-ahead-of-negative-prices-optional).

#### External inverter (optional) managed at negative prices

Do you also have an **external inverter** (for example SolarEdge next to the Zendure)? Choose 1 or 2 under **Number of external inverters** and fill in per inverter:

| Limit type | For | Limiter entity | What the module does |
|---|---|---|---|
| **Production limit** | SolarEdge, OpenDTU/Hoymiles, APsystems, Fronius Modbus | a `number.*`, e.g. `number.solaredge_modbus_active_power_limit` | Regulates every 10 s on the grid meter: the inverter powers the house but does not export. Also fill in the **power sensor** (W, e.g. `sensor.solaredge_modbus_ac_power`). |
| **Export limit** | GoodWe, Growatt | a `number.*` with the export limit | Sets the export limit to 0; the inverter regulates on its own meter. |
| (on/off only) | Enphase | a `switch.*` | Turns the switch off and back on afterwards. |
| (via actions) | Huawei, Sofar | a `script.*` | Runs the script with `block: true` or `false`. An example is at the top of `zendure_negative_price_global.yaml`. |

The external inverter is only limited when the Zendure can no longer absorb the surplus (battery full or charging at maximum power). With **2 inverters** the primary (choose the one with a production limit) regulates on the grid meter and the secondary goes all the way to its minimum. Afterwards the module restores everything as it was.

**SolarEdge Modbus Multi:** turn on *power control* in the integration options, otherwise the limit entity does not exist.

**Check:** at a negative price the red **Export blocked** badge appears and a line is written to the logbook.

### Step 9: Optional packages

Each optional package has its own page with the settings:

| Package | When useful |
|---|---|
| [EV](EN-EV) | You charge a car at home with a granny charger or a wallbox behind a smart switch. |
| [HVAC](EN-HVAC) | You have an AC or heat pump that you don't (always) want to run from the battery. |
| [Nordpool](EN-Nordpool) | You don't want to set up the Nord Pool sensors for supply and export yourself. |
| [Diagnostics export](EN-Diagnostics-export) | You want to ask a question or report an issue and attach all data in one go. |

See [Optional packages](EN-Optional-packages) for adding and removing.

### Step 10: Exclude the chart sensor from the recorder

Put this in `configuration.yaml` and restart Home Assistant:

```yaml
recorder:
  exclude:
    entities:
      - sensor.zendure_forecast_chart
```

Without this line you get a warning in the log that the attributes are too large. Nothing goes wrong, but your database grows unnecessarily.

### Step 11: Choose the mode and check

On the **Zendure** tab choose the mode **Dynamic Smart Matching + Forecasting**. Then look at **Forecasting** on the same tab:

| Check | Good | Not good → what to do |
|---|---|---|
| Notices at the top | No notices. | *Mode not active*: choose the mode. *A solar forecast sensor is not filled in*: check step 5. |
| **State** | Charging, Waiting, Not needed or Not favorable. | *No prices*: check the Nord Pool sensor (step 3). *No battery data*: the Zendure is unreachable, check the IP address. |
| **Plan** | A sentence in plain language, for example *"Next charge moment: 13:00–14:30 (90 min, about 3.2 kWh, average €0.189)"*. | Empty or error: press **Recalculate** and wait a minute. |
| *Collected data* → **Grid** | *P1 meter (kWh counters)* | *Calculated from power*: your grid counters were not detected. Fill in your own grid counters (step 4). |
| *Collected data* → **Solar production** | Goes up after a few sunny hours. | Stays 0: the solar panel counter is wrong (step 4). |

You don't need to press **Recalculate** after changing a setting: the planner recalculates on every change and otherwise every quarter hour.

### What to expect the first week

The planner learns from your own house. That is why the first days it is more cautious and less precise.

| When | What happens |
|---|---|
| Immediately | The plan works with starting values: 8 kWh usage per day and 30% direct solar usage. |
| After about 2 hours | Your own daily usage is calculated. |
| After the first sunny hours | Your own direct solar usage is calculated. |
| After 3 workdays and 1 weekend | The usage profile per hour is mostly filled: the planner sees your evening peak. Until then it blends the measurements with your day average. |
| After 7 days | All data at full strength. A good moment to adjust charge margin and reliability (step 6). |
| After 2 work weeks and 5 weekend days | The spread of usage within each hour (per quarter hour) counts fully. Until then the planner gradually moves from an even spread to your own pattern. |

Has the learned data gone off, for example because of a wrong solar panel counter? Press **Reset usage data** (see [Reference](#forecasting-configuration-basic)). The planner then starts again with starting values.

### Common mistakes

| What you see | Cause | Fix |
|---|---|---|
| Block *Forecasting Configuration (Basic)* is missing | Hidden. | Turn on **Show Forecasting On Dashboard** (step 2). |
| Block *Forecasting Configuration (Negative Price)* is missing | Hidden, or the package is not placed. | Turn on **Show PV On Dashboard** (step 2) and check step 1. |
| New fields or blocks are missing after an update | The old dashboard is still in Home Assistant. A restart does not update the dashboard. | Paste the new dashboard via the Raw configuration editor (step 1). |
| Home Assistant does not start the configuration after an update | An old `zendure_savings_global.yaml` next to the new `zendure_negative_price_global.yaml`. | Replace both files together (see [Optional packages](EN-Optional-packages#upgrading-from-a-version-before-2026113)). |
| Orange notice about the solar forecast | Display name or typo entered. | Copy the entity ID, starting with `sensor.` (step 5). Capitals and spaces (e.g. `Sensor .solcast_…` from autocorrect) are removed by the set itself since 2026.11.5. |
| Notice *solar counter* or *grid counter does not exist* (Zendure tab) | The entered field does not point to an existing sensor. | Enter the correct entity ID (step 4). |
| Plan charges much more than expected | Solar sensor not found: that solar then counts as 0 kWh. | Check the notice and step 5. |
| Solar production and self-consumption stay 0 | Daily counter or power sensor entered. | Use a total counter in kWh (step 4). |
| Average usage or solar production over 7 days much too high | A jump in a counter before 2026.11.3. | Press **Reset usage data** once. |
| State *No prices* | Nord Pool sensor empty or wrong. | Step 3. |
| *No export* only kicks in at a clearly negative price | The market price sensor is all-in. | Fill in a bare market price under **Market price sensor** (step 8). |
| *"The plan below is a simulation"* | The mode is still set to something else. | Choose **Dynamic Smart Matching + Forecasting** (step 11). |
| Plan Timeline stays on *Loading…* | apexcharts-card or card-mod missing, or the planner still has to calculate. | Install both via HACS and press **Recalculate**. |
| *Measured charge power* much lower than your real charging power | Old readings from before 2026.11.5 (balancing tail, solar from another inverter). | See the [FAQ](EN-FAQ#data). |

More questions: [FAQ](EN-FAQ).

## Reference: all settings

### Choosing the mode

On the **Zendure** tab choose the mode **Dynamic Smart Matching + Forecasting**. In all other modes the planner still calculates, but does not charge; the dashboard then says the plan is a simulation.

### Forecasting Configuration (Basic)

| Setting | What it does | Advice |
|---|---|---|
| **Solar remaining today sensor** | Entity (kWh) with the solar still expected today. | Solcast: `sensor.solcast_pv_forecast_forecast_remaining_today`. Forecast.Solar works too, but without detail per half hour (see below). |
| **Solar tomorrow sensor** | Entity (kWh) with the expected solar for tomorrow. | Solcast: `sensor.solcast_pv_forecast_forecast_tomorrow`. |
| **Solar panels production sensor (total kWh)** | A rising total counter of your solar panels. Used to calculate self-consumption and daily usage. | For example your inverter's energy counter (SolarEdge, Enphase, …). Wh and MWh are converted automatically. Not a daily counter. |
| **Grid import counter (kWh, empty = automatic)** | Your own kWh counter(s) for import. Several separated by commas are added up. | Only fill in if *Collected data → Grid* shows "Calculated from power". |
| **Grid export counter (kWh, empty = automatic)** | The same for export. | The same. |
| **Battery charge margin %** | Extra buffer on top of the expected battery usage, as a percentage of battery capacity (0–50%). Absorbs forecast errors. | 10% is a good middle. Higher: less chance of expensive purchases, but more often charging unnecessarily (with loss). Lower: sharper, more risk. |
| **Solar forecast reliability % (0 = 100%)** | The solar forecast is multiplied by this percentage. Applies to months without a value of their own; if this month has a value, the dashboard shows *Solar forecast reliability now (month value)* here. | 80% if your forecast is often too optimistic. Leave at 0 if it is accurate. |
| **Show reliability per month** | Shows 12 month fields (*January % (0 = general value)* …), this month's measurement and **Do not fill in the monthly value automatically**. | On if the forecast is off by a different amount per season. The measured value is filled in after the month ends, unless *not automatically* is on. |
| **Smart hold (keep the charge for the most expensive quarter hours)** | If the battery won't make it, it keeps its charge for the most expensive quarter hours; also does not deliver between two charge slots when topping up is more expensive than buying now (see [Smart hold](EN-How-forecasting-works#smart-hold)). | On (default). |
| **Calibration after days (0 = 14)** | After this many days without 100% the planner charges the battery full once (see [Calibration charging](EN-How-forecasting-works#calibration-charging)). | 0 (= 14). Every 1–2 weeks, at most every 30 days. |
| **Calibration charging off** | Turns calibration charging off. | Off (default). |
| **Hold discharge in cheap dip (save the battery)** | Holds the battery during a cheap dip when grid charging is still needed (see [How the forecasting works](EN-How-forecasting-works#cheap-dip-hold-discharge-optional)). The path check takes it into account. | On if your prices have a clear dip and clear peaks. |
| Button **Reset usage data** | Clears the learned usage profile (per hour and per quarter) and the 7-day history (solar production, grid, battery, average usage, self-consumption; also EV and HVAC). With a confirmation dialog. | Only when the data is off. Also clears the measured charging power readings; the savings are kept. |

**Why Solcast?** Solcast gives a forecast per half hour (`detailedForecast`). With it the planner knows when the sun will cover your usage, which the path check and *Pre-discharge* use. Without detail it assumes sunrise + 3 hours. The "Solar" row in the Plan Timeline also needs the detailed forecast.

### Forecasting Configuration (Negative Price)

Below *Gielz Configuration (PV)*; visible with **Show PV On Dashboard**. Part of the core (`zendure_negative_price_global.yaml`).

| Setting | What it does |
|---|---|
| **No export at negative price** | Main switch. On: the module steps in at a negative feed-in price. |
| **Disable PV export at negative prices** | Only with a Zendure with solar inputs. On: Gielz's *PV Export Disabled* turns on at a negative price, and off again afterwards. Turns on by itself when you turn on the main switch. |
| **Pre-discharge** | The battery makes room for the solar surplus ahead of a negative window. |
| **Market price sensor (bare market price incl. VAT)** | The market price for export. Empty = Gielz's Nord Pool sensor. Also used by the savings. |
| **Feed-in markup (incl. VAT)** | Fixed amount per kWh on export; negative if the supplier deducts something. |
| **Feed-in bonus % (of market price)** | Percentage of the market price added, only when that price is positive. |
| **Number of external inverters** | 0 = only the Zendure. 1 or 2 = also limit external inverters. |
| **Limit type** | *Production limit* (regulates on the grid meter) or *Export limit* (goes to 0). Applies to the primary inverter with a `number.*`. |
| **Inverter limiter entity** | `number.*`, `switch.*` or `script.*` of the (primary) inverter. |
| **External inverter power sensor (W)** | Only with a production limit; makes regulating faster and more accurate. Without a sensor it regulates in steps of 5%. |
| **Inverter limiter entity (secondary)** | Only with 2 inverters. Goes all the way to its minimum as soon as the Zendure cannot absorb the surplus. |

The module only restores what it changed itself. If you set the number to 0 while something is limited, that is restored first.

Since 2026.11.3 the feed-in markup and bonus live in this package (previously in the savings package). The entities are still `input_number.savings_setting_dynamic_feedin_markup` and `..._feedin_bonus`, so configured values are kept.

### Forecasting Configuration (Savings)

Only with `zendure_savings_global.yaml`. Enter all-in prices per kWh (including energy tax and VAT).

| Setting | What it does |
|---|---|
| **Fixed contract supply tariff** | The supply price of a fixed or variable contract, to compare with. |
| **Fixed contract feed-in tariff** | The feed-in price on that contract. Equal to supply with full net metering. |
| **Dynamic supply markup** | Markup on top of the price from the Nord Pool sensor. If your sensor is already all-in, leave this at 0. Hidden with the Nordpool package. |
| **Battery purchase price** | What the battery with inverter and installation cost. Needed for the payback time. |
| **Battery already earned back (before measuring)** | Optional: what the battery earned before this measurement started. |
| **Restart total** | Resets only the total; day, month and year continue. |

The savings count from the moment the package runs; earlier periods are not calculated retroactively.

### Optional packages

- **Forecasting Configuration (EV)**: see [EV](EN-EV#setting-up).
- **Forecasting Configuration (HVAC)**: see [HVAC](EN-HVAC#setting-up).
- **Forecasting Configuration (Nordpool)**: see [Nordpool](EN-Nordpool#setting-up).
- **Diagnostics export**: see [Diagnostics export](EN-Diagnostics-export#exporting).
- Card **Optional packages**: which packages are loaded (✅/➖).

### What no longer needs to be set

| What | How it works now |
|---|---|
| Solar self-consumption | Calculated from day 1 from your own measurements. |
| Default daily usage | Calculated from about 2 hours after installation; more accurate every day. |
| Usage per hour and per quarter hour | Learned from your own measurements (see [How the forecasting works](EN-How-forecasting-works#what-the-planner-learns)). |
| Grid counters | Detected automatically: SlimmeLezer/ESPHome DSMR (`sensor.energy_consumed_tariff_1/2`, `sensor.energy_produced_tariff_1/2`), HomeWizard P1 (`sensor.p1_meter_energy_import/export`) and the DSMR integration. Other meters: fill in the grid counters. |
| Efficiency | From Gielz's total RTE. |
| Charging power | Measured after a few charging sessions; the planner uses the measured power if it is lower than the configured one. |
| Workday or weekend | Monday to Friday, or the Workday integration if present. |

### Gielz settings the forecasting uses

| Setting (Gielz) | Use in the forecasting |
|---|---|
| **Max. Charge Power** | Power for grid charging in a charge slot; determines how many kWh a slot yields. Also used by *Negative Price* to see whether the Zendure is charging at full power. |
| **Max Discharge Power** | Used in the Plan Timeline. |
| **Charge Buffer** | *Negative Price* aims just below this buffer with a production limit, so the Zendure keeps charging at full power. |
| **PV Export Disabled** | Turned on and off automatically by *Negative Price*. |
| **Minimal Spread** | Minimum gross price difference (expensive − cheap) / cheap, just like in Gielz. Applies to scenario B, today's charge slots, the path check and the estimate for tomorrow. |
| **15 Minute Interval** | Calculate per quarter hour or per hour. |
| **Nord Pool sensor** | Today's and tomorrow's prices (also for the savings, and for the feed-in price when the Market price sensor is empty). |
| **Most expensive periods** | Used by the [HVAC](EN-HVAC) option *Expensive hour*. |
| **Min. / Max. State Of Charge** | Determine the usable battery capacity. |

### Configuration (Dashboard)

- **Show Forecasting On Dashboard**: shows or hides the forecasting sections and *Forecasting Configuration (Basic)* and *(Savings)*.
- **Show PV On Dashboard** (Gielz): also shows *Forecasting Configuration (Negative Price)*.
- The blocks of the optional packages show themselves when the package is loaded.
- Gielz's general **help texts** also apply to all forecasting blocks.

### Fixed values

At the top of the planner in `zendure_forecasting_global.yaml` there are fixed values with the prefix `c_`, with explanations. For example the threshold to start charging (0.3 kWh), the minimum size of a gap for the path check (15 minutes, 0.2 kWh), how fast the quarter-hour spread counts fully, the solar credit without a filled-in reliability (75%) and the starting values. Normally you don't need to change them.

### Recorder

Exclude the chart sensor from the recorder. Its attributes are larger than the recorder limit (16 kB), and you don't need its history:

```yaml
recorder:
  exclude:
    entities:
      - sensor.zendure_forecast_chart
```

A restart of Home Assistant is needed afterwards.

See also: [How the forecasting works](EN-How-forecasting-works) · [Dashboard](EN-Dashboard) · [Optional packages](EN-Optional-packages) · [FAQ](EN-FAQ)
