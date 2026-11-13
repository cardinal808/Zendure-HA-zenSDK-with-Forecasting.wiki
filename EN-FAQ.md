# FAQ

*Applies to Forecasting 2026.11.5 · based on Gielz v20261113*

## The plan

**The state says "Not favorable", but the battery is empty. Is that right?**
Usually, yes. No charge slot is left that is cheaper after charge and discharge loss than buying directly, or the price difference is smaller than your minimal spread. The house then buys directly, and that is cheaper. The **Plan** line explains what happens and when it will plan again (after midnight or after 14:00).

**Why doesn't it charge in the cheapest hour of the night?**
Possible reasons:
- After loss it is not cheaper than the hours in which you use that energy.
- The price difference is smaller than the minimal spread.
- The sun covers usage in time.
- The battery lasts until the next cheap moment.
- Now is cheaper than the night: then it already charges in the afternoon for the morning peak (path check beyond the night).

The path check only plans charge slots that lie **before** an expensive gap and pay off.

**Why does it already charge in the afternoon for tomorrow's morning peak?**
Once tomorrow's prices are known, the path check looks until tomorrow's sun covers usage. If charging now is cheaper than at night *and* (after loss) cheaper than buying in the morning peak, it charges now. See [Path check beyond the night](EN-How-forecasting-works#beyond-the-night).

**Nothing is planned while Gielz shows 30% spread.**
Before 2026.11.3 the planner counted the loss twice. Since 2026.11.3 it checks the minimal spread on the gross price difference, just like Gielz. If you lowered the spread because of this (for example to 3–6%), set it back to your normal value.

**"Still to charge from the grid" shows many kWh, but few slots are planned.**
That number is the energy balance until the *bridge until* moment. Only what pays off is planned; the house buys the rest directly, or it is planned after midnight, when the prices of the new day count.

**The battery does not discharge at night, while the price is not low.**
That is *hold between charge slots* (part of smart hold). If a charge slot follows later and the price now is lower than that slot after losses, the battery does not deliver now: what it delivers now would have to be charged back there with loss. *Price now* on the dashboard explains it. See [Smart hold](EN-How-forecasting-works#hold-between-charge-slots).

**The Planning line says "without topping up empty around 08:21", but charging is planned.**
Right: that line deliberately calculates *without* topping up. It shows how big the shortfall would be, then what is charged for it and how much room stays free for the sun. The moment the battery runs empty *with* the plan is shown at *Plan*.

**Why does it suddenly charge the battery to 100%?**
Calibration charging: the battery has not reached 100% for 14 days (or your own threshold). The Zendure only calibrates and balances at 100%. The **Calibration** line below *Plan* shows it. Turn it off with **Calibration charging off**. See [Calibration charging](EN-How-forecasting-works#calibration-charging).

**How often should the battery reach 100%?**
Zendure gives no fixed interval. Advice: every 1 to 2 weeks, at most every 30 days (Gielz's *Last Calibration* shows a thumbs-up up to 28 days). By default the planner charges after 14 days.

**I have "Hold discharge in cheap dip" on, but in summer the battery still discharges in the dip. Is that right?**
Yes. The battery only holds when grid charging is still needed. If the battery and the sun make it together, holding would mean buying grid power while the battery fills up with solar again afterwards. That is a waste, even in a dip.

**The dashboard says "battery empty at 21:20", but the battery is holding for the morning.**
Since 2026.11.3 *battery empty* takes the sun, smart hold and pre-discharge into account, just like the plan itself. If you still see this, check whether you pasted the new dashboard.

**Does pre-discharge also discharge when the sun can already fill the battery?**
Only for the part that does not fit. Example: the window brings 8 kWh surplus, without a filled-in reliability it counts for 75%, so there must be 6 kWh of room. If the battery is 80% full after the night (2.2 kWh of room with 11 kWh), it discharges to about 45%. If there is already 6 kWh of room, or the sun fills the battery again before the window anyway, it does nothing. See [Pre-discharge](EN-How-forecasting-works#pre-discharge-ahead-of-negative-prices-optional).

## Data

**The usage line in the timeline is flat.**
The usage profile is still being learned. Per hour of the day it needs 3 workday or 2 weekend measurements. Until then it uses your average daily usage. The profile per weekday needs 3 weeks to count fully; until then it is blended with workday or weekend.

**Measured charge power is much lower than my real charging power.**
Up to 2026.11.5 the balancing tail at the end of a charge and, with solar from another inverter, charging from solar also counted. The planner then plans too many quarter hours. Old readings drop out within 14 days. Faster: Developer tools → Actions, `recorder.purge_entities` with `entity_id: sensor.forecast_grid_charge_power` and `keep_days: 0`, and about 15 seconds later `statistics.reload`. Until the next grid charge the planner uses your configured charge power.

**How do I know which reliability the planner uses now?**
With a month value filled in, *Forecasting Configuration (Basic)* shows *Solar forecast reliability now (month value)*. The attribute `reliability_source` of `sensor.zendure_forecast_plan` says *Month (nov)*, *General* or *Not filled in (100%)*.

**The grid figures under Collected data differ from the Energy dashboard.**
Look at the source after "Grid". If it says *P1 meter (kWh counters)* or *Entered counter (kWh)*, the figures equal those of the Energy dashboard, except during the first week after an update: the old values are still leaving the 7-day window. If it says *Calculated from power*, your grid meter was not detected. Then fill in your own kWh counters under *Forecasting Configuration (Basic)* (see [Configuration](EN-Configuration#your-own-grid-counters-only-if-needed)).

**My solar production or average usage over 7 days is much too high.**
Probably a jump in the solar panel counter before 2026.11.3 (a different sensor entered, or a counter that briefly reported 0). Since 2026.11.3 the set only counts the increase, so new jumps no longer count. Press **Reset usage data** once to clear the old history.

**"History available: 0 of 7 days" and the planner uses starting values.**
Check whether `sensor.forecast_counter_solar_production` has a value. After a restart at night the counter waits until the inverter reports a value. Without solar panels the history of grid import and battery charging counts.

**The efficiency is lower or higher than I expect.**
The planner uses Gielz's **total RTE**: all kWh out divided by all kWh in. That is energy-weighted and more reliable than the 24-hour efficiency averages, which come out too low. The energy currently in the battery counts as "in, not out yet". Over a longer period that evens out.

**Does charging my car count as usage?**
Without the [EV package](EN-EV) it does: the battery then also discharges into the car and your usage looks much higher on charging days. With the EV package and a power measurement it does not.

## Negative price

**"No export" only kicks in at a clearly negative price.**
Your Nord Pool sensor is probably all-in (with energy tax and markup). Fill in a sensor with the bare market price under **Market price sensor**, or use the [Nordpool package](EN-Nordpool): it fills it in automatically.

**I have a Zendure Pro, but "Disable PV export at negative prices" is missing.**
That line is only visible with a Zendure with solar inputs (Pro, Plus or Hyper). If it is missing, even after a restart, the old dashboard is still in Home Assistant. Paste the new dashboard via the Raw configuration editor.

## Optional packages

**Which packages do I need?**
Required are `zendure_gielz1986_global.yaml`, `zendure_forecasting_global.yaml` and `zendure_negative_price_global.yaml`. The rest is optional. See [Optional packages](EN-Optional-packages).

**After the update Home Assistant does not start the configuration.**
Probably an old `zendure_savings_global.yaml` is next to the new `zendure_negative_price_global.yaml`. Replace both together. If you copied only the new `packages` folder, also replace your old optional files with those from `optional packages`.

**How do I send my data with a question?**
With the [diagnostics export](EN-Diagnostics-export): one JSON file with settings, sensors and logs.

## Updating

**Do I need to restart Home Assistant after an update?**
Check **Upgrading** in the [changelog](https://github.com/cardinal808/Zendure-HA-zenSDK-with-Forecasting/blob/main/CHANGELOG.md). Often reloading the **Template entities** is enough. New helpers, integration sensors or the recorder setting need a restart.

**After the update I don't see the new fields.**
The dashboard is stored in Home Assistant itself; a restart does not update it. Paste the new dashboard via **Edit dashboard → Raw configuration editor**.

**The Plan Timeline stays on "Loading…".**
- After reloading the template entities the planner only calculates at the next quarter hour. Press **Recalculate** or wait a moment.
- Check whether `sensor.zendure_forecast_chart` has the attribute `timeline` (Developer tools → States).
- Check whether apexcharts-card and card-mod are installed and up to date.

See also: [How the forecasting works](EN-How-forecasting-works) · [Configuration](EN-Configuration) · [Dashboard](EN-Dashboard)
