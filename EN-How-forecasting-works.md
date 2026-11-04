# How the forecasting works

*Applies to Forecasting 2026.11.2 · based on Gielz v20261007*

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

The filter applies to every charging moment, including the path check and the charge margin: it never charges from the grid when buying directly later is cheaper.

### Path check

A total energy balance says nothing about **timing**. The battery can be empty in the evening or morning while the sun only covers usage hours later. In that *gap* the house buys power, often at the morning or evening peak. The path check:

1. calculates when the battery runs **empty** (with your usage per quarter hour, see [What the planner learns](#what-the-planner-learns)); the charge margin counts, so the battery counts as empty once only the margin is left;
2. looks from there until **the sun covers usage** (from the Solcast detailed forecast, otherwise 3 hours after sunrise) or until the end of the bridge, whichever comes first;
3. looks at which quarters in that gap are **expensive**;
4. for each expensive quarter, plans the cheapest charge slots that lie **before** it and are cheaper after loss. A charge slot after the peak does not help the peak.

If the battery holds less than the charge margin, the shortfall counts as extra usage in the first expensive quarter, so the margin is also charged before the expensive quarters (when worthwhile).

The path check also works when nothing else needs to be charged, and it also looks at tomorrow's prices once they are known. A gap shorter than 15 minutes, or with less than 0.2 kWh in expensive quarters, is ignored.

With **Hold discharge in cheap dip** on, the path check assumes the battery supplies nothing in those dips: the battery then runs empty later and less charging is needed. The dip is determined per day.

### Estimate for tomorrow

For tomorrow the planner follows the same rules as the path check: which expensive quarter hours the battery covers, what the house buys directly from the grid (because storing would be more expensive) and which charge slots that needs. Those charge blocks appear on the dashboard as *Charge tomorrow*. It is an estimate without the charge margin: the definitive plan for tomorrow is made after midnight, with the margin added.

### Cheap dip: hold discharge (optional)

With **Hold discharge in cheap dip** on, the battery holds its energy when the price is in a dip right now and it still needs to charge from the grid. The house then uses the cheap grid power, and the battery keeps its charge for the expensive hours.

A dip is a price below (lowest day price / efficiency) and below the day average.

### Smart hold

With the same switch on, the planner does one more thing: if the battery will not last until the end of the gap (solar coverage or end of the bridge) and no charge moment is planned any more, its charge goes to the **most expensive quarter hours**. The battery holds as long as the price now is at least €0.01 below the *threshold price*: the cheapest quarter the battery still covers. Holding costs no extra loss (the energy comes out later just the same), so it pays off whenever the price now is lower.

**Example.** At 14:30 the battery is at 25%, the price now is €0.46 and from 16:30 €0.50. The battery will not last until the morning. It then holds until 16:30 and delivers in the more expensive hours. At 70% that is not needed and it discharges as normal.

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
| **Usage profile per hour** | Every full hour the usage of the past hour, as a moving average per hour of the day, separately for workdays and weekends | Per hour after 3 workday or 2 weekend measurements; until then blended with the day average (1 of 3 measurements = one third profile, two thirds day average). After that each new measurement counts for 10% on workdays (memory about 2 weeks) and 20% at weekends (about 2.5 weeks, as there are fewer weekend days). |
| **Spread per quarter hour** | Every quarter hour the usage of the past quarter. Once all four quarters of an hour are measured, it learns how usage is spread within that hour (e.g. cooking from half past five), separately for workdays and weekends. The total per hour still comes from the hourly profile. | Learns slowly (5% per measurement on workdays, 10% at weekends), so cooking or a washing machine once does not shift it. Counts gradually: fully after 10 workdays or 5 weekend days. Hours with less than 0.1 kWh do not count. |
| **Solar self-consumption** | Solar production − export from solar − charging from solar | Day 1 as a percentage of production; from 1 day of history in kWh per day. Until the first solar production: 30%. |
| **Grid import and export** | The kWh counters of your P1 meter (detected automatically), recorded every quarter hour | Immediately. Without a detected meter: calculated from power. |
| **Efficiency** | Gielz's total RTE | Immediately, once the total RTE is between 60% and 100%. |

The spread per quarter hour is used where the planner works per price slot: solar coverage, *battery empty*, the path check, smart hold, the estimate for tomorrow and the Plan Timeline. The energy balance (how much to charge in total) stays per hour. On the dashboard, *Collected data* shows how far the spread per quarter hour has been learned.

Holidays: if you have the Workday integration (`binary_sensor.workday_sensor`), it decides what a workday is. Otherwise Monday to Friday counts as a workday.

## No export at a negative price (optional)

The package `zendure_negative_price_global.yaml` is separate from the planner. Every quarter hour it calculates the **feed-in price** (market price + bonus % when the market price is positive + feed-in markup, from *Configuration (Savings)*). When it is negative and the feature is on, it turns on Gielz's *PV Export Disabled*, and optionally limits one or two external inverters. External inverters are only limited when the Zendure cannot absorb the surplus. See [Configuration](EN-Configuration#step-8-no-export-at-a-negative-price-optional).

## Savings

The package `zendure_savings_global.yaml` uses the same quarter-hour counters. Every quarter hour it calculates what that quarter hour would have cost in six situations (no solar or battery, solar only, solar + battery; each with a fixed and a dynamic tariff) and adds that up per day, month, year and total. The differences between the situations show what solar, the dynamic tariff and the battery with smart charging bring in. The battery payback time extrapolates the battery's savings to a year and compares that with the purchase price. See [Dashboard](EN-Dashboard#savings-tab).

See also: [Configuration](EN-Configuration) · [Dashboard](EN-Dashboard) · [FAQ](EN-FAQ)
