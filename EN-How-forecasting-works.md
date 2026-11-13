# How the forecasting works

*Applies to Forecasting 2026.11.5 · based on Gielz v20261113*

The mode **Dynamic Smart Matching + Forecasting** works like Dynamic Smart Matching (zero on the meter), with one difference: the battery charges from the grid **only as much as needed** and only at the **moments when it pays off**. To do so, the planner looks at your solar forecast, your own usage and the electricity prices of today and tomorrow.

## The idea in one sentence

> Charge cheaply exactly enough to bridge the expensive hours until there is cheap power or enough sun again, and leave the rest to the sun.

## The planner

The planner (`sensor.zendure_forecast_plan`) recalculates **every quarter hour** (right after the price change), and immediately after a change in settings, prices or state of charge. That way charging also stops right away when the battery is full. The **Recalculate** button on the dashboard forces a new calculation.

Each calculation goes through these steps:

1. **How much energy is needed?**
   - Until when does today's plan run? That is the *bridge until* moment (on the dashboard: *Today's plan runs until*): tomorrow's cheapest charging moment or, if there will be enough sun tomorrow, 2 hours after sunrise.
   - How much do you use in that time? That comes from your **usage profile per hour** (per weekday, blended with workday or weekend) or, while that is still being learned, from your average daily usage.
   - How much of it does the sun cover directly, and how much solar surplus goes to the battery? The solar forecast first goes through the [reliability](#solar-forecast-reliability-per-month) (per month or general).
2. **What is the target?** The expected battery usage plus the **charge margin**, at most a full battery. In scenario B (see below): as full as possible.
3. **How much from the grid?** The target minus what is already in the battery, minus the expected solar to the battery, corrected for charging loss. This is the *energy balance*.
4. **When to charge?** The cheapest price slots that pass the **efficiency filter** and the **minimal spread**. Whatever does not pass, the house later buys directly from the grid: that is then cheaper than storing it first.
5. **Path check** (the **Planning** line on the dashboard): when does the battery run empty, and which expensive quarter hours still follow? It plans charge slots before those quarter hours. Once tomorrow's prices are known, it also looks past the night, until tomorrow's sun covers usage.
6. **Pre-discharge** (optional): when a window with negative feed-in prices and solar surplus is coming, it makes room in the battery beforehand.
7. **Calibration charging:** if the battery has not reached 100% for a long time, it charges it full once (see [Calibration charging](#calibration-charging)).

The planned slots are merged into **charge blocks** (attribute `charge_blocks`): per block the day, start and end, the number of minutes, about how many kWh and the average price. For a block that is already running, `minutes` is the remaining time and `running` is true. The dashboard shows them as *Charge today HH:MM–HH:MM*.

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
2. looks from there until **the sun covers usage** (from the Solcast detailed forecast, otherwise 3 hours after sunrise) or until the end of the *horizon* (see below), whichever comes first;
3. looks at which quarters in that gap are **expensive**;
4. for each expensive quarter, plans the cheapest charge slots that lie **before** it and pass the efficiency filter and the minimal spread. A charge slot after the peak does not help the peak.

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

For tomorrow the planner follows the same rules as the path check: which expensive quarter hours the battery covers, what the house buys directly from the grid (because storing would be more expensive) and which charge slots that needs. Those charge blocks appear on the dashboard as *Charge tomorrow*. It is an estimate without the charge margin: the definitive plan for tomorrow is made after midnight, with the margin added.

### Cheap dip: hold discharge (optional)

With **Hold discharge in cheap dip (save the battery)** on, the battery holds its energy when the price is in a dip right now **and grid charging is still needed**. The house then uses the cheap grid power, and the battery keeps its charge for the expensive hours.

A dip is a price below (lowest day price / efficiency) and below the day average.

If no grid charging is needed, because the battery and the sun make it together, it does **not** hold. In summer, with a full battery and enough sun for tomorrow, the battery therefore also discharges in a cheap dip: buying grid power while the battery fills up with solar again anyway is a waste, even in a dip.

### Smart hold

A switch of its own, **Smart hold**, on by default (up to 2026.11.5 it depended on *Hold discharge in cheap dip*). If the battery will not last until the end of the gap (solar coverage or end of the horizon) and less than 0.5 kWh of grid charging is planned before that end, its charge goes to the **most expensive quarter hours**. A small planned top-up counts towards what the battery can deliver. The battery holds as long as the price now is at least €0.01 below the *threshold price*: the cheapest quarter the battery still covers. Holding costs no extra loss (the energy comes out later just the same), so it pays off whenever the price now is lower.

**Example.** At 14:30 the battery is at 25%, the price now is €0.46 and from 16:30 €0.50. The battery will not last until the morning. It then holds until 16:30 and delivers in the more expensive hours. At 70% that is not needed and it discharges as normal.

#### Hold between charge slots

Part of smart hold. If a charge slot is planned later and the price now is lower than that slot after charge and discharge losses (slot price / efficiency), the battery does not deliver now: what it delivers now would have to be charged back there with loss. Buying directly is cheaper then.

**Example.** It is 00:45, the price is €0.327. A charge block is planned at 02:30 at €0.298 on average. After losses (efficiency 85.6%) a kWh from that block costs €0.348. Delivering now and topping up later is therefore more expensive than buying now: the battery holds until the charge block. The attribute `between_charge_hold` is then on, and *Price now* on the dashboard explains it.

### Pre-discharge ahead of negative prices (optional)

At a negative feed-in price the installation does not export (see [below](#no-export-at-a-negative-price)). If the battery is already full by then, the solar surplus has nowhere to go and the inverters have to throttle. With **Pre-discharge** the planner makes room beforehand.

Needs: the mode *Dynamic Smart Matching + Forecasting*, a detailed solar forecast (Solcast) and the **Pre-discharge** switch in *Forecasting Configuration (Negative Price)*.

How it works:

1. The planner looks for the next **window** with a negative feed-in price in which the sun supplies more than the house uses.
2. It estimates the **solar surplus** in that window and takes it as the target: that much room must be in the battery at the start of the window. If you have filled in a [reliability](#solar-forecast-reliability-per-month) (per month or general), the surplus counts in full, because the correction is already in the forecast. Otherwise it counts for 75% (*solar credit*).
3. To get there it discharges, only for the house (no export), in the **most expensive quarter hours before the window**. Holding (cheap dip, smart hold) is dropped there. If it cannot reach the target even by discharging everywhere, it discharges in all quarters.
4. Grid charging before the window only stays if it fits within the room (cheapest slots first), for example charging at night for an expensive morning peak.

**Example.** Tomorrow between 12:00 and 15:00 the feed-in price is negative. Solcast expects 8 kWh solar surplus in that window. Without a filled-in reliability (75%) there must be 6 kWh of room in the battery at 12:00. After the night the battery is 80% full (8.8 kWh of 11 kWh), so there is only 2.2 kWh of room. The planner therefore discharges in the most expensive morning quarters, so the battery is at about 45% at 12:00. In the window the sun fills it up again.

The *Solar credit* setting no longer exists since 2026.11.5. If your forecast is often too optimistic, fill in the reliability: it corrects the whole planner, pre-discharge included. If the sun still disappoints, you emptied the battery for nothing and buy the rest in the window (at a negative price that costs little or even pays).

Limits:

- If the sun fills the battery again before the window anyway, it does nothing.
- The minimum state of charge always stays.
- The feed-in markup and bonus count in the feed-in price.

*Plan today* explains what it does. The attributes `pre_discharge`, `pre_discharge_now`, `pre_discharge_window_start`/`_end`, `pre_discharge_solar_surplus_kwh`, `pre_discharge_target_kwh`, `pre_discharge_expected_kwh`, `pre_discharge_price_limit`, `pre_discharge_solar_credit_pct` and `pre_discharge_grid_dropped` give the details.

### Battery empty on the dashboard

*Plan today* shows when the battery runs empty. That moment takes the sun, smart hold and pre-discharge into account, just like the plan itself. If the battery keeps its charge for the morning peak, it therefore does not say "empty at 21:20".

The **Planning** line shows something else: when the battery would be empty **without topping up**, so the start of the shortfall the path check charges for (attribute `pathcheck_gap_start`). Then: what the house would buy until the end of the shortfall (and how much of it expensive), what is charged for it, and how much room stays free for the sun. For example: *Planning: without topping up, the battery is empty today around 08:21. Until tomorrow 01:45 the house would then buy 9.5 kWh, of which 7.9 kWh expensive (avg. €0.428). So 5.5 kWh charging 02:30–05:00 (10 quarter hours); 3.7 kWh of room stays free for the sun.*

## States

| State | Meaning | What the automation does |
|---|---|---|
| **Charging** | The current price slot is a planned charge slot. | Charges from the grid at the configured maximum charge power. |
| **Waiting** | Charge slots are planned, but not now. | Zero on the meter: solar surplus to the battery, shortfall from the battery (unless the battery is holding). |
| **Not needed** | Battery and expected solar are enough; less than 0.3 kWh grid charging needed. | Zero on the meter. |
| **Not favorable** | Grid charging is needed, but no slot passes the efficiency filter and the minimal spread. | Zero on the meter; the house buys directly where needed, because that is cheaper than storing first. |
| **No prices** | Nord Pool prices are not available. | Nothing is planned. |
| **No battery data** | Capacity or state of charge of the battery is unknown. | Nothing is planned. |

While charging, the threshold to continue (0.05 kWh) is lower than the threshold to start (0.3 kWh). That way it does not keep switching on and off around the boundary.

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
| **Charging power** | The Zendure's charging power while *Dynamic charging running* is on (grid charging by Forecasting or Gielz), above 300 W and up to 10% below the maximum state of charge (the balancing tail at the end does not count). Median over 14 days; keeps its last measurement, also after a restart. | After a few charging sessions. If the measured power is lower than the configured one, the planner uses it. |
| **Efficiency** | Gielz's total RTE | Immediately, once the total RTE is between 60% and 100%. |
| **Solar reliability per month** | Every day at 23:58 the actual solar (solar counter) against the forecast of the day before (`sensor.forecast_solar_month_measurement`) | After a month ends, with at least 10 days and 5 kWh forecast; fills in the value for next year (see [below](#solar-forecast-reliability-per-month)). |

**History:** the number of days of history is the largest coverage of solar production, grid import and battery charging. Without solar panels the history of the other counters counts. If a 7-day sensor is briefly unavailable (for example right after a restart), the planner uses the previous value; the source then says *partly previous values*. If the solar counter is empty or does not exist, the profile keeps learning with 0 solar production.

**What does not count as usage:**

- charging an electric car, with the [EV package](EN-EV);
- the AC's usage while it may not run from the battery, with the [HVAC package](EN-HVAC) and a power measurement.

That usage does not go into the usage profile, the average daily usage or the solar self-consumption. A charging day or a cold day therefore does not skew the battery forecast.

The spread per quarter hour is used where the planner works per price slot: solar coverage, *battery empty*, the path check, smart hold, pre-discharge, the estimate for tomorrow and the Plan Timeline. The energy balance (how much to charge in total) stays per hour. On the dashboard, *Collected data* shows how far the spread per quarter hour has been learned.

Holidays: if you have the Workday integration (`binary_sensor.workday_sensor`), it decides what a workday is. Otherwise Monday to Friday counts as a workday.

**Starting over:** the **Reset usage data** button (Forecasting Configuration (Basic)) clears the usage profile and the 7-day history. Since 2026.11.5 it also clears the measured charging power readings. The planner then first uses starting values and learns everything again. The savings are kept.

## Solar forecast reliability per month

A solar forecast is off by a different amount per season: in winter often too optimistic (low sun, snow, fog), in summer better. That is why you can set the reliability per month.

- Turn on **Show reliability per month** (Forecasting Configuration (Basic)). You then see 12 month fields (0–150%), this month's measurement and the switch **Do not fill in the monthly value automatically**.
- The planner multiplies the solar forecast by the value of the **current month**. If that is 0, the general field **Solar forecast reliability %** (0 = 100%) applies. If a month value is filled in, the dashboard shows the reliability that applies now instead of the general field.
- **Measuring and filling in:** `sensor.forecast_solar_month_measurement` counts every day at 23:58 the actual solar (the increase of your solar counter) against what the *Solar tomorrow sensor* forecast the evening before. The state is the ratio this month (%). After the month ends (at least 10 days and 5 kWh forecast, result between 10% and 150%) an automation fills that value into the field of that month, for next year. To keep your own values, turn on **Do not fill in the monthly value automatically**.

**Example.** In November 2026 Solcast forecast 80 kWh in total, your panels produced 48 kWh. On 1 December, November is set to 60%. In November 2027 the planner then uses 60% of the forecast.

The planner attributes `reliability_pct` and `reliability_source` (*Month (nov)*, *General* or *Not filled in (100%)*) show which value applies now.

## Calibration charging

The Zendure calibrates the state of charge and balances the battery cells when the battery reaches **100%**. With the forecasting the battery only charges what is needed, so in winter it rarely reaches 100%. Gielz's sensor *Zendure Last Calibration (Days)* counts how long ago that was.

| Days since the last calibration | What the planner does (threshold 14) |
|---|---|
| 0–6 | Nothing. |
| 7–13 | Waits for the sun: if the sun fills the battery today or tomorrow, it does nothing. |
| 14 and more | Charges the battery once to 100% from the grid, in the cheapest quarter hours of today and tomorrow. |

- Calibration charging bypasses the **efficiency filter and the minimum spread**: it is maintenance, not saving. Cost: usually a few tens of cents each time.
- As soon as Gielz sees a new calibration (*Last Calibration* at 0 days), it stops by itself.
- If Gielz's *Max. State Of Charge* is below 100%, the dashboard says so; the planner does not change that setting itself.
- *Plan today* shows the **Calibration** line with the number of days and what the planner does. Attributes: `calibration_status`, `calibration_days`, `calibration_threshold`, `calibration_extra_kwh`.
- Settings: **Calibration after days** (0 = 14) and **Calibration charging off** in Forecasting Configuration (Basic). Advice: every 1 to 2 weeks, at most every 30 days.

## No export at a negative price

The package `zendure_negative_price_global.yaml` is part of the core and separate from the planner. Every quarter hour it calculates the **feed-in price**:

> feed-in price = market price + bonus % (only with a positive market price) + feed-in markup

The market price comes from the **Market price sensor** (a bare Nord Pool sensor, filled in automatically with the [Nordpool package](EN-Nordpool)), or otherwise from Gielz's Nord Pool sensor.

When the feed-in price is negative and the feature is on, it:

- turns on Gielz's *PV Export Disabled* for a Zendure with solar inputs (when **Disable PV export at negative prices** is on);
- optionally limits one or two external inverters, but only when the Zendure cannot absorb the surplus.

See [Configuration](EN-Configuration#step-8-no-export-at-negative-price). If you want the battery to make room beforehand, see [Pre-discharge](#pre-discharge-ahead-of-negative-prices-optional).

## Savings

The optional package `zendure_savings_global.yaml` uses the same quarter-hour counters. Every quarter hour it calculates what that quarter hour would have cost in six situations (no solar or battery, solar only, solar + battery; each with a fixed and a dynamic tariff) and adds that up per day, month, year and total.

The differences between the situations show what the **solar panels**, the **dynamic tariff** and the **battery and smart charging** bring in. Solar energy that goes through the battery counts towards the solar panels: per quarter the package tracks what share of the battery content is solar energy, and values that share on discharge at the price it saves at that moment. *Battery and smart charging* is what remains for charging from the grid, minus its loss.

The battery payback time extrapolates everything the battery brings in (stored solar energy and smart charging) to a year and compares that with the purchase price. See [Dashboard](EN-Dashboard#savings-tab).

See also: [Configuration](EN-Configuration) · [Dashboard](EN-Dashboard) · [Optional packages](EN-Optional-packages) · [FAQ](EN-FAQ)
