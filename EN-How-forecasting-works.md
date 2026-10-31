# How the forecasting works

*Applies to Forecasting 2026.11.1 · based on Gielz v20261007*

The mode **Dynamic Smart Matching + Forecasting** works like Dynamic Smart Matching (zero on the meter), with one difference: the battery charges from the grid **only as much as needed** and only at the **moments when it pays off**. To do so, the planner looks at your solar forecast, your own usage and the electricity prices of today and tomorrow.

## The idea in one sentence

> Charge cheaply exactly enough to bridge the expensive hours until there is cheap power or enough sun again, and leave the rest to the sun.

## The planner

The planner (`sensor.zendure_forecast_plan`) recalculates **every minute**, and immediately after a change in settings, prices or state of charge. The **Recalculate** button on the dashboard forces a new calculation.

Each calculation goes through these steps:

1. **How much energy is needed?**
   - Until when does today's plan run? That is the *bridge until* moment (on the dashboard: *Today's plan runs until*): tomorrow's cheapest charging moment or, if there will be enough sun tomorrow, 2 hours after sunrise.
   - How much do you use in that time? That comes from your **usage profile per hour** (workday or weekend) or, while that is still being learned, from your average daily usage.
   - How much of it does the sun cover directly, and how much solar surplus goes to the battery?
2. **What is the target?** The expected battery usage plus the **charge margin**, at most a full battery. In scenario B (see below): as full as possible.
3. **How much from the grid?** The target minus what is already in the battery, minus the expected solar to the battery, corrected for charging loss. This is the *energy balance*.
4. **When to charge?** The cheapest price slots that pass the **efficiency filter**. What does not pass the filter, the house later buys directly from the grid: that is then cheaper than storing it first.
5. **Path check:** when does the battery run empty, and which expensive quarter hours still follow? It plans charge slots before those quarter hours.

The planned slots are merged into **charge blocks** (attribute `charge_blocks`): per block the day, start and end, the number of minutes, about how many kWh and the average price. The dashboard shows them as *Charge today HH:MM–HH:MM*.

### Scenario A and B

| Scenario | When | What the planner does |
|---|---|---|
| **A** | Tomorrow is cheaper or equal, or tomorrow's prices are not known yet (today's pattern is assumed) | **Bridge** only: charge enough until tomorrow's cheap moment or until there is enough sun, plus the margin. |
| **B** | Tomorrow is more expensive (difference larger than your minimal spread) | Charge **as full as possible**, provided the price now is lower than tomorrow's cheapest charging moment. |

Tomorrow's prices are usually known around 14:00. From then on the planner uses the real prices instead of today's pattern.

### Efficiency filter

Stored energy yields less than you put in, because of charging and discharging loss (the *round trip*). A charge slot only counts if it is **still cheaper after that loss** than the power it replaces later. In scenario A the slot must also be below the day average.

The efficiency comes from Gielz's **total RTE**: all kWh the battery delivered divided by all kWh that went in. It is split equally over charging and discharging; with an RTE of 88.6% that is 94.1% per direction. If the total RTE is not usable (yet), the planner uses the 24-hour efficiency averages, and otherwise 92% per direction.

**Example.** Night price €0.41, morning price €0.55, round trip 88.6%. One delivered kWh from the night then costs €0.41 / 0.886 = €0.46. That is cheaper than €0.55, so charging pays off.

### Path check

A total energy balance says nothing about **timing**. The battery can be empty in the evening or morning while the sun only covers usage hours later. In that *gap* the house buys power, often at the morning or evening peak. The path check:

1. calculates when the battery runs **empty** (with your usage profile per hour);
2. looks from there until **the sun covers usage** (from the Solcast detailed forecast, otherwise 3 hours after sunrise) or until the end of the bridge, whichever comes first;
3. looks at which quarters in that gap are **expensive**;
4. for each expensive quarter, plans the cheapest charge slots that lie **before** it and are cheaper after loss. A charge slot after the peak does not help the peak.

The path check also works when nothing else needs to be charged, and it also looks at tomorrow's prices once they are known. A gap shorter than 15 minutes, or with less than 0.2 kWh in expensive quarters, is ignored.

With **Hold discharge in cheap dip** on, the path check assumes the battery supplies nothing in those dips: the battery then runs empty later and less charging is needed. The dip is determined per day.

### Estimate for tomorrow

For tomorrow the planner follows the same rules as the path check: which expensive quarter hours the battery covers, what the house buys directly from the grid (because storing would be more expensive) and which charge slots that needs. Those charge blocks appear on the dashboard as *Charge tomorrow*. It is an estimate: the definitive plan for tomorrow is made after midnight.

### Cheap dip: hold discharge (optional)

With **Hold discharge in cheap dip** on, the battery holds its energy when the price is in a dip right now and it still needs to charge from the grid. The house then uses the cheap grid power, and the battery keeps its charge for the expensive hours.

A dip is a price below (lowest day price / efficiency) and below the day average.

## States

| State | Meaning | What the automation does |
|---|---|---|
| **Charge** | The current price slot is a planned charge slot. | Charges from the grid at the configured maximum charge power. |
| **Waiting** | Charge slots are planned, but not now. | Zero on the meter: solar surplus to the battery, shortfall from the battery. |
| **Not needed** | Battery and expected solar are enough; less than 0.3 kWh grid charging needed. | Zero on the meter. |
| **Not favorable** | Grid charging is needed, but no slot is cheaper (after loss) than the power it replaces. | Zero on the meter; the house buys directly where needed, because that is cheaper than storing first. |
| **No prices** | Nord Pool prices are not available. | Nothing is planned. |
| **No battery data** | Capacity or state of charge of the battery is unknown. | Nothing is planned. |

While charging, the threshold to continue (0.05 kWh) is lower than the threshold to start (0.3 kWh). That way it does not keep switching on and off around the boundary.

## What the planner learns

| Data | Source | When usable |
|---|---|---|
| **Daily usage** | Import − export + solar production − battery charge + battery discharge, over the available history (max. 7 days) | From about 2 hours after installation; more accurate every day. The first 2 hours a starting value of 8 kWh applies. |
| **Usage profile per hour** | Every full hour the usage of the past hour, as a moving average per hour of the day, separately for workdays and weekends | Per hour after 3 workday or 2 weekend measurements; until then the day average for that hour. After that each new measurement counts for 10% on workdays (memory about 2 weeks) and 20% at weekends (about 2.5 weeks, as there are fewer weekend days). |
| **Solar self-consumption** | Solar production − export from solar − charging from solar | Day 1 as a percentage of production; from 1 day of history in kWh per day. Until the first solar production: 30%. |
| **Grid import and export** | The kWh counters of your P1 meter (detected automatically), recorded every quarter hour | Immediately. Without a detected meter: calculated from power. |
| **Efficiency** | Gielz's total RTE | Immediately, once the total RTE is between 60% and 100%. |

Holidays: if you have the Workday integration (`binary_sensor.workday_sensor`), it decides what a workday is. Otherwise Monday to Friday counts as a workday.

## Savings

The package `zendure_savings_global.yaml` uses the same quarter-hour counters. Every quarter hour it calculates what that quarter hour would have cost in six situations (no solar or battery, solar only, solar + battery; each with a fixed and a dynamic tariff) and adds that up per day, month, year and total. The differences between the situations show what solar, the dynamic tariff and the battery with smart charging bring in. The battery payback time extrapolates the battery's savings to a year and compares that with the purchase price. See [Dashboard](EN-Dashboard#savings-tab).

See also: [Configuration](EN-Configuration) · [Dashboard](EN-Dashboard) · [FAQ](EN-FAQ)
