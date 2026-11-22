# How the forecasting works

*Applies to Forecasting 2026.11.8 · based on Gielz v20261113*

The mode **Dynamic Smart Matching + Forecasting** works like Dynamic Smart Matching (zero on the meter), with one difference: the battery charges from the grid **only as much as needed** and only at the **moments when it pays off**. To do so, the planner looks at your solar forecast, your own usage and the electricity prices of today and tomorrow.

## The idea in one sentence

> Charge cheaply exactly enough to bridge the expensive hours until there is cheap power or enough sun again, and leave the rest to the sun.

## The planner

> **Since 2026.11.8 the [new planner](EN-New-planner) is in control by default.** It calculates one plan over all known prices and picks Charge, Hold, Supply or (optionally) Export per quarter hour. The path check, scenario A/B, smart hold, holding between charge slots, cheap dip and *Discharge battery at* below belong to the **old planner**: it only runs when you turn *New planner* off, and stays for one more version as a fallback. What the planner learns, the reliability per month, calibration charging (with the new planner it is part of the calculation), the feed-in price and the savings apply to both.

The planner (`sensor.zendure_forecast_plan`) recalculates **every quarter hour** (right after the price change), and immediately after a change in settings or prices. Since 2026.11.8 no longer on every percent of state of charge: the plan does not change within a quarter hour. It does recalculate right away as soon as the battery is 1% below the max. state of charge, so charging stops in time. The **Recalculate** button on the dashboard forces a new calculation.

Each calculation goes through these steps:

1. **How much energy is needed?**
   - Until when does today's plan run? That is the *bridge until* moment (on the dashboard: *Today's plan runs until*): tomorrow's cheapest charging moment or, if there will be enough sun tomorrow, 2 hours after sunrise.
   - How much do you use in that time? That comes from your **usage profile per hour** (per weekday, blended with workday or weekend) or, while that is still being learned, from your average daily usage.
   - How much of it does the sun cover directly, and how much solar surplus goes to the battery? The solar forecast first goes through the [reliability](#solar-forecast-reliability-per-month) (per month or general).
2. **What is the target?** The expected battery usage plus the **charge margin**, at most a full battery. In scenario B (see below): as full as possible.
3. **How much from the grid?** The target minus what is already in the battery, minus the expected solar to the battery, corrected for charging loss. This is the *energy balance*.
4. **When to charge?** The cheapest price slots that pass the **efficiency filter** and the **minimal spread**. Whatever does not pass, the house later buys directly from the grid: that is then cheaper than storing it first.
5. **Path check** (the **Planning** line on the dashboard): when does the battery run empty, and which expensive quarter hours still follow? It plans charge slots before those quarter hours. Once tomorrow's prices are known, it also looks past the night, until tomorrow's sun covers usage.
6. **Discharge battery at** (optional): when a window with negative feed-in prices and solar surplus is coming, it makes room in the battery beforehand by exporting; if the sun fills the battery anyway, it exports the surplus before the sun (see [negative prices](#discharge-battery-at-negative-prices-optional) and [solar surplus](#discharge-battery-at-solar-surplus-optional)).
7. **Calibration charging:** if the battery has not reached 100% for a long time, it charges it full once (see [Calibration charging](#calibration-charging)).

The planned slots are merged into **charge blocks** (attribute `charge_blocks`): per block the day, start and end, the number of minutes, about how many kWh and the average price. For a block that is already running, `minutes` is the remaining time and `running` is true. The dashboard shows them as *Charge today HH:MM–HH:MM*.

**Fewer charge starts** (since 2026.11.8). The allocation picks the cheapest per quarter hour. That could leave a single-quarter gap between two charge blocks, while the difference was often only a hundredth of a cent (for example 01:30–01:45 and 02:00–05:45). The planner therefore swaps a quarter at the edge of a block, or a lone quarter, for a quarter that closes the gap or joins a block. That may be at most €0.005/kWh more expensive, and no more expensive quarter may lie between the two: that way charging stays before the expensive quarter it is meant for. The number of quarters and the kWh stay the same, the running quarter stays. This also applies to the estimate for tomorrow.

### Shared battery model

Since 2026.11.8 the [new planner](EN-New-planner) turns the shared battery model on by itself; the switch is no longer on the dashboard. With the old planner the planner calculates without this model (attribute `battery_model`: `classic`).

Why: the planner worked out the battery trajectory in six places separately, each with its own assumptions (four different solar sources, with or without holding, with or without planned charging). As a result the plan, the *Planning* line, "battery empty" and the Plan Timeline could contradict each other.

With the shared battery model, the planner first calculates one list: per price slot the expected usage, the solar used directly, the solar surplus and whether it is a cheap dip. From it read:

- the **start of the shortfall** (the *Planning* line), now always including the sun;
- the **path check**: how much room there is in the battery per quarter. It now also accounts for holding between charge slots, like the automation, so it does not count with too much room and does not plan afternoon slots that drop out a quarter later;
- **smart hold**: the threshold price counts the solar surplus still to come, and skips the dip quarters (the battery does not supply there anyway). If enough sun is coming, the battery no longer saves in the morning for nothing;
- the **Plan Timeline**;
- **"battery empty"** on the dashboard, now from the timeline: with the planned charging and the holding, as in the chart.

The planner attribute `battery_model` says which model is active (`classic` or `shared`), `calculation_time_s` how long the calculation took. Both are also in the [diagnostics export](EN-Diagnostics-export).

### Scenario A and B

| Scenario | When | What the planner does |
|---|---|---|
| **A** | Tomorrow is cheaper or equal, or tomorrow's prices are not known yet (today's pattern is assumed) | **Bridge** only: charge enough until tomorrow's cheap moment or until there is enough sun, plus the margin. |
| **B** | Tomorrow is more expensive (difference larger than your minimal spread) | Charge **as full as possible**, provided the price now is lower than tomorrow's cheapest charging moment. |

Tomorrow's prices are usually known around 14:00. From then on the planner uses the real prices instead of today's pattern.

### Efficiency filter and minimal spread

A charge slot has to pass **two** tests:

1. **Efficiency filter.** Stored energy yields less than you put in, because of charging and discharging loss (the *round trip*). A charge slot only counts if it is **still cheaper after that loss** than the power it replaces later. In scenario A the slot must also be below the day average.
2. **Minimal spread.** The gross price difference between the expensive quarter and the charge quarter, (expensive − cheap) / cheap, must be at least Gielz's minimal spread. That is the same calculation as in Gielz itself.

The efficiency comes from Gielz's **total RTE**: all kWh the battery delivered divided by all kWh that went in. It is split equally over charging and discharging; with an RTE of 88.6% that is 94.1% per direction. If the total RTE is not usable (yet), the planner uses the 24-hour efficiency averages, and otherwise 92% per direction.

**Example.** Night price €0.41, morning price €0.55, round trip 88.6%, minimal spread 25%.

- Efficiency: one delivered kWh from the night costs €0.41 / 0.886 = €0.46. That is cheaper than €0.55. ✅
- Spread: (0.55 − 0.41) / 0.41 = 34%. That is more than 25%. ✅

So charging pays off. Had the morning price been €0.49, the slot would just pass the efficiency test (€0.46 < €0.49), but not the spread (20%). Then it does not charge.

Both tests apply to every charging moment: today's charge slots, the path check, the charge margin and the estimate for tomorrow.

> Until 2026.11.3 the planner first subtracted the loss and then still required the minimal spread on top. The loss was counted twice, and on flat days nothing was planned while Gielz showed enough spread. If you lowered the spread because of that, set it back to your normal value.

### Path check

On the dashboard the result of the path check is called **Planning** (up to 2026.11.5: *Path check*). A total energy balance says nothing about **timing**. The battery can be empty in the evening or morning while the sun only covers usage hours later. In that *gap* the house buys power, often at the morning or evening peak. The path check:

1. calculates when the battery runs **empty** (with your usage per quarter hour, see [What the planner learns](#what-the-planner-learns)); the charge margin counts, so the battery counts as empty once only the margin is left;
2. looks from there until **the sun covers usage** (from the Solcast or Helios detailed forecast, otherwise 3 hours after sunrise) or until the end of the *horizon* (see below), whichever comes first;
3. looks at which quarters in that gap are **expensive**;
4. for each expensive quarter, plans the cheapest charge slots that lie **before** it and pass the efficiency filter and the minimal spread. A charge slot after the peak does not help the peak. The charge has to fit in the battery **at that moment**: the planner works out per quarter how full the battery is then (usage out, solar in). That way it can charge in the afternoon for the evening peak *and* at night for the morning peak (since 2026.11.8; before, only the room of now counted). At an equal price it picks the latest quarter before the peak.

If the battery holds less than the charge margin, the shortfall counts as extra usage in the first expensive quarter, so the margin is also charged before the expensive quarters (when worthwhile).

The path check also works when nothing else needs to be charged. A gap shorter than 15 minutes, or with less than 0.2 kWh in expensive quarters, is ignored.

#### Beyond the night

| When | Horizon of the path check |
|---|---|
| After midnight, or while tomorrow's prices are unknown | The end of the bridge (like the energy balance). |
| Once tomorrow's prices are known (around 14:00) | Until **tomorrow's** sun covers usage. If the sun does not cover usage tomorrow (winter), until sunrise + 3 hours: it is about the morning peak, not tomorrow evening. |

This way an expensive morning peak already counts in the afternoon. If charging now is (after loss) cheaper than buying in that peak *and* cheaper than charging at night, it charges now. If the night is cheaper, it plans the night.

**Example.** It is 15:00 and the battery is half full. Tomorrow 07:00–09:00 costs €0.47, the night €0.42 and now €0.39. The battery runs empty at 05:30 and the sun covers usage from 10:15. The expensive morning quarters fall in the gap. Charging now (€0.39) is cheaper than the night (€0.42), so it plans the charge slots for that morning peak now. Had the night been €0.36, it would have planned the night.

When looking ahead, today's sun counts towards the moment the battery runs empty (direct usage and surplus to the battery). The energy balance (bridge, scenario A/B) does not change.

With **Hold discharge in cheap dip** or **Smart hold** on, the path check assumes the battery supplies nothing in those dips: the battery then runs empty later and less charging is needed. The dip is determined per day.

The attributes `pathcheck_horizon`, `pathcheck_beyond_night` and `pathcheck_solar_covers_tomorrow_from` show how far it looks. *Plan today* then shows *beyond the night*.

### Estimate for tomorrow

For tomorrow the planner follows the same rules as the path check: which expensive quarter hours the battery covers, what the house buys directly from the grid (because storing would be more expensive) and which charge slots that needs. Those charge blocks appear on the dashboard as *Provisional plan: charge tomorrow*. It is an estimate without the charge margin: the definitive plan for tomorrow is made after midnight, with the margin added. When all charging of today's plan falls after midnight, the *Plan* line shows this provisional plan (since 2026.11.8).

### Cheap dip: hold discharge (optional)

With **Hold discharge in cheap dip (save the battery)** on, the battery holds its energy when the price is in a dip right now **and grid charging is still needed**. The house then uses the cheap grid power, and the battery keeps its charge for the expensive hours.

A dip is a price below (lowest day price / efficiency) and below the day average.

If no grid charging is needed, because the battery and the sun make it together, it does **not** hold. In summer, with a full battery and enough sun for tomorrow, the battery therefore also discharges in a cheap dip: buying grid power while the battery fills up with solar again anyway is a waste, even in a dip.

### Smart hold

A switch of its own, **Smart hold**, on by default (up to 2026.11.5 it depended on *Hold discharge in cheap dip*). If the battery will not last until the end of the gap, its charge goes to the **most expensive quarter hours** before that end. The end is solar coverage, the end of the horizon or (since 2026.11.8) the next planned charging of at least 0.5 kWh: there the battery is charged again, so night charging after the evening peak does not turn off holding for the evening peak. A small planned top-up counts towards what the battery can deliver. The battery holds as long as the price now is at least €0.01 below the *threshold price*: the cheapest quarter the battery still covers. Holding costs no extra loss (the energy comes out later just the same), so it pays off whenever the price now is lower.

**Example.** At 14:30 the battery is at 25%, the price now is €0.46 and from 16:30 €0.50. The battery will not last until the morning. It then holds until 16:30 and delivers in the more expensive hours. At 70% that is not needed and it discharges as normal.

#### Hold between charge slots

Since 2026.11.8 independent of the *Smart hold* switch: it only prevents loss and costs nothing itself (before, it was part of smart hold). If grid charging is planned later and the price now is lower than that charging after charge and discharge losses (most expensive later charge slot / efficiency), the battery does not deliver now: what it delivers now would have to be charged back there with loss. Buying directly is cheaper then.

Two thresholds stop it from holding for a small top-up slot (since 2026.11.7):

- at least **0.5 kWh** of grid charging must be planned later;
- the price now must be at least **€0.01** below that limit.

Without these thresholds a battery held at a price of €0.407 because one quarter of 0.24 kWh at €0.357 was planned later (€0.357 / 0.845 = €0.423).

**Example.** It is 00:45, the price is €0.327. A charge block is planned at 02:30 at €0.298 on average. After losses (efficiency 85.6%) a kWh from that block costs €0.348. Delivering now and topping up later is therefore more expensive than buying now: the battery holds until the charge block. The attribute `between_charge_hold` is then on, and the line *Battery is holding now* on the dashboard explains it.

### Discharge battery at negative prices (optional)

At a negative feed-in price the installation does not export (see [below](#no-export-at-a-negative-price)). If the battery is already full by then, the solar surplus has nowhere to go and the inverters have to throttle. With **Negative prices (export before)** (up to 2026.11.7: *Pre-discharge*) the planner makes room beforehand, and exports that energy while the feed-in price is still positive.

Needs: the mode *Dynamic Smart Matching + Forecasting*, a detailed solar forecast (Solcast or Helios) and the switch in the section *Discharge battery at* of *Forecasting Configuration (Battery discharge and Negative Price)*. Off by default.

How it works:

1. The planner looks for the next **window** with a negative feed-in price in which the sun supplies more than the house uses.
2. It estimates the **solar surplus** in that window and takes it as the target: that much room must be in the battery at the start of the window. If you have filled in a [reliability](#solar-forecast-reliability-per-month) of your own (per month, or general other than 100%), the surplus counts in full, because the correction is already in the forecast. Otherwise it counts for 75% (*solar credit*). Solar that already tops up the battery before the window counts too: whatever no longer fits must come out beforehand.
3. If the battery holds more than the target at the start of the window, **it exports the difference at full power** to the grid, in the quarter hours with the highest positive feed-in price before the window. Holding (cheap dip, smart hold) is dropped there.
4. Grid charging before the window only stays if it fits within the room (cheapest slots first), for example charging at night for an expensive morning peak.

**Example.** Tomorrow between 12:00 and 15:00 the feed-in price is negative. Solcast expects 8 kWh solar surplus in that window. Without a reliability of your own (75%) there must be 6 kWh of room in the battery at 12:00. After the night the battery is 80% full (8.8 kWh of 11 kWh), so there is only 2.2 kWh of room. The battery therefore exports in the morning quarters with the highest feed-in price, so it is at about 45% at 12:00. In the window the sun fills it up again.

If your forecast is often too optimistic, fill in the reliability: it corrects the whole planner. If the sun still disappoints, you emptied the battery for nothing and buy the rest in the window (at a negative price that costs little or even pays).

Limits:

- The minimum state of charge always stays.
- The feed-in markup and solar bonus count in the feed-in price.
- With Gielz's *PV Export Disabled* on (`gridReverse` = forbidden), the Zendure cannot export and the discharge only powers the house.

*Plan today* shows the **Negative prices** line with the window, the target and the export. Attributes: `pre_discharge`, `pre_discharge_window_start`/`_end`, `pre_discharge_solar_surplus_kwh`, `pre_discharge_target_kwh`, `pre_discharge_export_now`, `pre_discharge_export_kwh`, `pre_discharge_export_slots`, `pre_discharge_export_price` and `pre_discharge_grid_dropped`.

### Discharge battery at solar surplus (optional)

New in 2026.11.7, switch **Solar surplus (export before the sun)** (`input_boolean.solar_surplus_discharge`) in the section *Discharge battery at*. Off by default. Needs: the mode *Dynamic Smart Matching + Forecasting* and a detailed solar forecast.

If the sun will fill the battery anyway, the battery exports what the house does not need until the sun (plus margin) **before the sun**: in the quarter hours with the highest feed-in price, at maximum discharge power. That energy would otherwise stay in the battery and be exported during the sun at a lower price.

**Example.** Battery 40%, 20% needed until the sun, and the sun fills the battery afterwards. Then it exports about 20% in the most expensive quarter hours before the sun.

- Only when it pays: feed-in price now > feed-in price during the sun / efficiency (+ €0.01).
- Not when grid charging is planned before the sun.
- Without a reliability of your own, 75% of the expected surplus counts.
- Not during a charge slot; stops at the minimum state of charge or when no quarter is left.

*Plan today* shows the line **Export before the sun** with kWh, times, price and estimated revenue. Attributes `solar_surplus_*`; the automation acts on `binary_sensor.forecast_solar_surplus_export` (attribute `reason`; also on when exporting ahead of negative prices). The Plan Timeline does not show the export yet.

### Charging at a negative purchase price

When the all-in supply price is negative, you get paid to take power. The planner then charges the battery in all those quarter hours until full, at full power. This bypasses the efficiency filter and the minimal spread, and later solar does not count: taking power earns money now. Only in the mode *Dynamic Smart Matching + Forecasting*.

*Plan today* then shows the **Negative purchase price** line with the quarter hours and the average price. Attributes: `negative_purchase_charge`, `negative_purchase_quarters`, `negative_purchase_from`/`_until`, `negative_purchase_price`.

### Battery empty on the dashboard

*Plan today* shows when the battery runs empty. That moment takes the sun, smart hold and pre-discharge into account, just like the plan itself. If the battery keeps its charge for the morning peak, it therefore does not say "empty at 21:20".

The **Planning** line shows something else: when the battery would be empty **without topping up**, so the start of the shortfall the path check charges for (attribute `pathcheck_gap_start`). Then: what the house would buy until the end of the shortfall (and how much of it expensive), what is charged for it, and how much room stays free for the sun. For example: *Planning: without topping up, the battery is empty today around 08:21. Until tomorrow 01:45 the house would then buy 9.5 kWh, of which 7.9 kWh expensive (avg. €0.428). So 5.5 kWh charging 02:30–05:00 (10 quarter hours); 3.7 kWh of room stays free for the sun.*

## States

With the new planner (default) the state is the action of the current quarter hour: **Charge**, **Hold**, **Supply** or **Export**, plus *No prices* and *No battery data*. See [New planner](EN-New-planner#states). The table below applies to the old planner.

| State | Meaning | What the automation does |
|---|---|---|
| **Charging** | The current price slot is a planned charge slot. | Charges from the grid at the configured maximum charge power. |
| **Waiting** | Charge slots are planned, but not now. | Zero on the meter: solar surplus to the battery, shortfall from the battery (unless the battery is holding). |
| **Not needed** | Battery and expected solar are enough; less than 0.3 kWh grid charging needed. | Zero on the meter. |
| **Not favorable** | Grid charging is needed, but no slot passes the efficiency filter and the minimal spread. | Zero on the meter; the house buys directly where needed, because that is cheaper than storing first. |
| **No prices** | There is no price for the current quarter hour, not from Nord Pool and not from the backup (see below). | Nothing is planned: no charging, no export, no holding. Zero on the meter. |
| **No battery data** | Capacity or state of charge of the battery is unknown. | Nothing is planned. |

**Prices after midnight.** Sometimes the Nord Pool sensor gives no price for today for hours after midnight, or `raw_today` still holds yesterday. Therefore:

- **Straight from Nord Pool** (since 2026.11.9). `sensor.forecast_prices` reads `raw_today` and `raw_tomorrow` straight from the sensor in Gielz's field *Dynamic Nordpool Sensor*, not via Gielz's `sensor.dynamic_nordpool` (which sometimes stayed empty for hours after midnight). Both lists together are split by date: if Nord Pool does not shift right after 00:00, today's prices are still in `raw_tomorrow` and are right anyway. Without the *15 Minute Interval* averaged per hour, like Gielz. Planner, backup, savings and EV read this sensor.
- **Backup** (since 2026.11.8). `sensor.forecast_price_backup` stores tomorrow's prices every 5 minutes as soon as they are known. When Nord Pool has no price for now, the planner uses that backup and keeps charging.
- **No price for now** (since 2026.11.9): not in the backup either, then state *No prices*: no charging, no export and no holding. Up to 2026.11.9 it used yesterday's list and could start charging without a price.

Attribute `price_source`: `nordpool`, `reserve` or `none`. After 5 minutes without a Nord Pool price a notice appears on the dashboard: orange when the backup takes over, red when the backup is empty too. Then reload the Nord Pool integration or restart Home Assistant.

While charging, the threshold to continue (0.05 kWh) is lower than the threshold to start (0.3 kWh). That way it does not keep switching on and off around the boundary.

**Decision log.** When the automation stops discharging, the logbook gives the real reason: *smart hold, battery saved for prices from €0.405 (now €0.397)*, *holding until the next charge slot, topping up costs €0.423 after losses*, *cheap dip (below €0.316)* or *AC on*.

**Charging check.** If charging is still running while the planner has not said *Charging* for a minute (for example after a Home Assistant restart in the middle of a charge slot), the automation stops charging and returns to Smart Matching. The logbook then shows *Dynamic Smart Matching + Forecasting charging still running, but there is no charge slot*. Gielz's own check (*Dynamic charging running status is incorrect*) does not apply in this mode: the planner chooses its own charge slots, also outside Gielz's cheapest period.

## What the planner learns

| Data | Source | When usable |
|---|---|---|
| **Daily usage** | Import − export + solar production − battery charge + battery discharge, over the available history (max. 7 days) | From about 2 hours after installation; more accurate every day. The first 2 hours a starting value of 8 kWh applies. |
| **Usage profile per hour** | Every full hour the usage of the past hour, as a moving average per hour of the day, separately for workdays and weekends, and also per weekday (Monday to Sunday) | Per hour after 3 workday or 2 weekend measurements; until then blended with the day average (1 of 3 measurements = one third profile, two thirds day average). After that each new measurement counts for 10% on workdays (memory about 2 weeks) and 20% at weekends (about 2.5 weeks, as there are fewer weekend days). **Per weekday:** each hour of a weekday comes by once a week; until there are 3 measurements, the planner blends it with the workday or weekend profile (1 measurement = one third). That way it sees, for example, a regular work-from-home day. |
| **Spread per quarter hour** | Every quarter hour the usage of the past quarter. Once all four quarters of an hour are measured, it learns how usage is spread within that hour (e.g. cooking from half past five), separately for workdays and weekends. The total per hour still comes from the hourly profile. | Learns slowly (5% per measurement on workdays, 10% at weekends), so cooking or a washing machine once does not shift it. Counts gradually: fully after 10 workdays or 5 weekend days. Hours with less than 0.1 kWh do not count. |
| **Solar self-consumption** | Solar production − export from solar − charging from solar | Day 1 as a percentage of production; from 1 day of history in kWh per day. Until the first solar production: 30%. |
| **Solar production** | The **increase** of your solar panel counter, every quarter hour. Jumps (a different sensor, a counter briefly reporting 0, a replaced inverter) do not count. | Immediately. |
| **Grid import and export** | The kWh counters of your grid meter (detected automatically or entered yourself), recorded every quarter hour | Immediately. Without a counter: calculated from power. |
| **Charging power** (information only) | The Zendure's charging power while *Dynamic charging running* is on (grid charging by Forecasting or Gielz), above 300 W and up to 10% below the maximum state of charge (the balancing tail at the end does not count). 90th percentile over 14 days; keeps its last measurement, also after a restart. | After a few charging sessions. Since 2026.11.7 the planner uses Gielz's **Max. Charge Power**; the measurement is only shown on the dashboard. |
| **Efficiency** | Gielz's total RTE | Immediately, once the total RTE is between 60% and 100%. |
| **Solar reliability per month** | Every day at 23:58 the actual solar (solar counter) against the forecast of the day before (`sensor.forecast_solar_month_measurement`) | After a month ends, with at least 10 days and 5 kWh forecast; fills in the value for next year (see [below](#solar-forecast-reliability-per-month)). |

**History:** the number of days of history is the largest coverage of solar production, grid import and battery charging. Without solar panels the history of the other counters counts. If a 7-day sensor is briefly unavailable (for example right after a restart), the planner uses the previous value; the source then says *partly previous values*. If the solar counter is empty or does not exist, the profile keeps learning with 0 solar production.

**What does not count as usage:**

- charging an electric car, with the [EV package](EN-EV);
- the AC's usage while it may not run from the battery, with the [HVAC package](EN-HVAC) and a power measurement;
- the peaks of a Quooker or kettle above the threshold, with the [Quooker package](EN-Quooker).

That usage does not go into the usage profile, the average daily usage or the solar self-consumption. A charging day or a cold day therefore does not skew the battery forecast.

The spread per quarter hour is used where the planner works per price slot: solar coverage, *battery empty*, the path check, smart hold, pre-discharge, the estimate for tomorrow and the Plan Timeline. The energy balance (how much to charge in total) stays per hour. On the dashboard, *Collected data* shows how far the spread per quarter hour has been learned.

Holidays: if you have the Workday integration (`binary_sensor.workday_sensor`), it decides what a workday is. Otherwise Monday to Friday counts as a workday.

### Adjusting to usage

Since 2026.11.8. The profile is an average; on a day with guests or a day away usage deviates. The usage profile therefore keeps the last 6 measured hours, with what the profile expected for those hours (attribute `recent_hours`, only hours with a learned profile). From 3 such hours the planner uses a factor for the coming 6 hours:

- factor = measured ÷ expected, limited to 0.7 to 1.5;
- damped by the number of hours: with 3 of the 6 hours half of the deviation counts;
- the first hour in full, then fading to 100% after 6 hours.

**Example.** Over the last 4 hours you used 3.9 kWh, the profile expected 2.0 kWh. That is 195%, limited to 150%; with 4 of the 6 hours it becomes 133%. The planner uses 133% of the profile for this hour, 117% in 3 hours, and the profile again after 6 hours.

The factor is in the attribute `usage_adjustment`. If it deviates by at least 5%, there is a line on the plan card.

**Starting over:** the **Reset usage data** button (Forecasting Configuration (Basic)) clears the usage profile and the 7-day history. Since 2026.11.5 it also clears the measured charging power readings. The planner then first uses starting values and learns everything again. The savings are kept.

## Solar forecast reliability per month

A solar forecast is off by a different amount per season: in winter often too optimistic (low sun, snow, fog), in summer better. That is why you can set the reliability per month.

- Turn on **Show reliability per month** (Forecasting Configuration (Basic)). You then see 12 month fields (0–150%), this month's measurement and the switch **Fill in the monthly value automatically** (on by default).
- The planner multiplies the solar forecast by the value of the **current month**. If that is 0, the general field **Solar forecast reliability %** (default 100%) applies. If a month value is filled in, the dashboard shows the reliability that applies now instead of the general field.
- **Measuring and filling in:** `sensor.forecast_solar_month_measurement` counts every day at 23:58 the actual solar (the increase of your solar counter) against what the *Solar tomorrow sensor* forecast the evening before. The state is the ratio this month (%). After the month ends (at least 10 days and 5 kWh forecast, result between 10% and 150%) an automation fills that value into the field of that month, for next year. To keep your own values, turn **Fill in the monthly value automatically** off.

**Example.** In November 2026 Solcast forecast 80 kWh in total, your panels produced 48 kWh. On 1 December, November is set to 60%. In November 2027 the planner then uses 60% of the forecast.

The planner attributes `reliability_pct` and `reliability_source` (*Month (nov)*, *General* or *Not filled in (100%)*) show which value applies now.

## Calibration charging

The Zendure calibrates the state of charge and balances the battery cells when the battery reaches **100%**. With the forecasting the battery only charges what is needed, so in winter it rarely reaches 100%. Gielz's sensor *Zendure Last Calibration (Days)* counts how long ago that was.

| Days since the last calibration | What the planner does (threshold 21) |
|---|---|
| 0–10 | Nothing. |
| 11–20 | Waits for the sun: if the sun fills the battery today or tomorrow, it does nothing. If planned grid charging brings the battery to at least **85%** anyway, it continues to 100% right away (see below). |
| 21 and more | Charges the battery once to 100% from the grid, in the cheapest quarter hours of today and tomorrow. |

- Calibration charging bypasses the **efficiency filter and the minimum spread**: it is maintenance, not saving. Cost: usually a few tens of cents each time.
- **Continue early** (since 2026.11.7): from half the threshold the planner checks whether planned grid charging brings the battery to at least 85% anyway, or whether it is charging now and already at 85%. Then it continues to 100%, in the cheapest quarter hours around that charge block (up to an hour after it). The last part costs little extra (for an 11 kWh battery ~1.5 kWh, of which ~0.2 kWh loss) and the counter restarts earlier. Not when the sun fills the battery today. The **Calibration** line then says: *planned charging brings the battery to about 90% anyway: it continues to 100%*. Attribute `calibration_early_soc`.
- As soon as Gielz sees a new calibration (*Last Calibration* at 0 days), it stops by itself.
- If Gielz's *Max. State Of Charge* is below 100%, the dashboard says so; the planner does not change that setting itself.
- *Plan today* shows the **Calibration** line with the number of days and what the planner does. Attributes: `calibration_status`, `calibration_days`, `calibration_threshold`, `calibration_extra_kwh`.
- Settings: **Calibration after days** (default 21; up to 2026.11.7 it was 14, a value of your own is kept) and **Calibration charging** (on by default) in Forecasting Configuration (Basic). Advice: at most every 30 days.

## No export at a negative price

The package `zendure_negative_price_global.yaml` is part of the core and separate from the planner. Every quarter hour it calculates the **feed-in price**:

> feed-in price = market price + feed-in markup + solar bonus (+ energy tax until the end of 2026)

The solar bonus is the bonus % of (bare market price excl. VAT + markup), only between sunrise and sunset and only when positive. Until 31-12-2026 Dutch net metering counts: market price with VAT plus the energy tax. From 1 January 2027 00:00 the set calculates by itself with the market price without VAT and without energy tax. The set takes the VAT of the market price sensor from the sensor name.

The market price comes from the **Market price sensor** (a bare Nord Pool sensor, filled in automatically with the [Nordpool package](EN-Nordpool)), or otherwise from Gielz's Nord Pool sensor.

When the feed-in price is negative and the feature is on, it:

- turns on Gielz's *PV Export Disabled* for a Zendure with solar inputs (when **Disable PV export at negative prices** is on);
- optionally limits one or two external inverters, but only when the Zendure cannot absorb the surplus.

See [Configuration](EN-Configuration#step-8-battery-discharge-and-negative-price). If you want the battery to make room beforehand, see [Discharge battery at negative prices](#discharge-battery-at-negative-prices-optional).

## Savings

The optional package `zendure_savings_global.yaml` uses the same quarter-hour counters. Every quarter hour it calculates what that quarter hour would have cost in six situations (no solar or battery, solar only, solar + battery; each with a fixed and a dynamic tariff) and adds that up per day, month, year and total.

The differences between the situations show what the **solar panels**, the **dynamic tariff** and the **battery and smart charging** bring in. Solar energy that goes through the battery counts towards the solar panels: per quarter the package tracks what share of the battery content is solar energy, and values that share on discharge at the price it saves at that moment. *Battery and smart charging* is what remains for charging from the grid, minus its loss.

The battery payback time extrapolates everything the battery brings in (stored solar energy and smart charging) to a year and compares that with the purchase price. See [Dashboard](EN-Dashboard#savings-tab).

See also: [Configuration](EN-Configuration) · [Dashboard](EN-Dashboard) · [Optional packages](EN-Optional-packages) · [FAQ](EN-FAQ)
