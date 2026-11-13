# Dashboard

*Applies to Forecasting 2026.11.5 · based on Gielz v20261113*

The forecasting adds the following to Gielz's dashboard:

- on the **Zendure** tab: the sections **Forecasting**, **Usage Profile** and **Plan Timeline**;
- the **Savings** tab (with the optional savings package);
- on the **Settings** tab: the blocks **Forecasting Configuration (…)**, **Diagnostics export** and the **Optional packages** card.

The forecasting sections can be shown or hidden with **Show Forecasting On Dashboard**. The blocks of the optional packages show themselves when the package is loaded.

**Updating the dashboard after an update:** the dashboard is stored in Home Assistant itself, so a restart does not update it. Paste the new version via **Edit dashboard → Raw configuration editor**.

## Header of the Forecasting section

- **State** (`sensor.zendure_forecast_plan`): Charging, Waiting, Not needed, Not favorable, No prices or No battery data. See [states](EN-How-forecasting-works#states).
- **Grid charge**: how many kWh still need to be charged from the grid today.
- **Recalculate**: forces a new calculation right away; otherwise it happens every quarter hour (and on changes in settings, prices or state of charge).

A blue notice means the mode *Dynamic Smart Matching + Forecasting* is not active: the plan is then a simulation. An orange notice means a solar forecast sensor is missing; that solar then counts as 0 kWh. A notice also appears when the solar counter or an own grid counter does not point to an existing sensor.

## The plan

- **Scenario**: A (bridge) or B (as full as possible), and whether tomorrow's prices are known yet.
- **Plan**: the plan in plain language: what is happening now, the next charge block (when, how long and how much), or why charging does not pay off now, and what happens after midnight or after 14:00. If a charge block is already running, its line shows the remaining time (*4 minutes left*). With pre-discharge or the [EV package](EN-EV) it also says what happens for that.
- **Calibration**: how many days ago the battery reached 100% and what the planner does: waiting for the sun, charging to 100% planned, or a notice when *Max. State Of Charge* is below 100%. See [Calibration charging](EN-How-forecasting-works#calibration-charging).

### Today

- **Battery now**: usable energy in the battery, above the minimum state of charge, and the maximum.
- **Today's plan runs until**: the start of tomorrow's cheap hours (or 2 hours after sunrise if enough sun is coming). After that it plans again with tomorrow's prices.
- **Expected usage until end of bridge (after direct solar)**: what the house needs until then, after the solar used directly. The battery and the planned charging cover the expensive hours; the house buys the rest directly from the grid.
- **Expected solar to battery**: solar surplus the battery can still take; in brackets the solar still expected and the part used directly.
- **Price now**: the price at this moment. If the battery is holding now (cheap dip, smart hold or between two charge slots), it says so, with the reason.
- **Charge from the grid**: how many kWh are planned, at what power and the estimated cost, or *nothing planned*. If the energy balance is larger than what is planned, it explains why the rest is not stored: buying directly from the grid is then cheaper.
- **Planning** (up to 2026.11.5 *Path check*): only when there is a shortfall. When the battery would be empty **without topping up**, until when the shortfall runs, how many kWh the house would then buy and how much of it expensive (with the average price), what is charged for it (kWh, times, number of quarter hours) and how much room stays free for the sun. See [Battery empty on the dashboard](EN-How-forecasting-works#battery-empty-on-the-dashboard).
- **Charge today HH:MM–HH:MM**: one line per charge block (adjacent slots merged): how many minutes, about how many kWh and the average price.

### Tomorrow

- **Tomorrow's prices known**: yes from about 14:00; until then it uses today's pattern.
- **Cheapest hours tomorrow vs. today**: the price difference. Positive = tomorrow more expensive (scenario B).
- **Solar tomorrow**: expected solar (after the reliability correction), how much of it is used directly and how much goes to the battery.
- **Expected usage tomorrow (after direct solar)**: how much of it comes from the battery (in the expensive quarter hours) and how much the house buys directly from the grid, because in those hours that is cheaper than storing first.
- **Estimated grid charge tomorrow**: how much will probably be charged from the grid tomorrow for the expensive quarter hours, or *nothing*. Below it one **Charge tomorrow** line per charge block, with minutes, kWh and average price. The same blocks show as blue charging in the Plan Timeline. Indicative: the real plan for tomorrow is made after midnight.

## Collected data (last 7 days)

A separate card below the plan.

| Line | Meaning |
|---|---|
| **History available** | How many of the 7 days have been measured (the largest coverage of solar production, grid import and battery charging). |
| **Solar production** | Total production and how it is split: used directly, to the battery, exported. |
| **Grid** | Import and export, with the source: *P1 meter (kWh counters)*, *Entered counter (kWh)*, or *Calculated from power* when no kWh counter was found or entered. |
| **Battery** | Charged and discharged kWh. |
| **Average usage** | Your daily usage, with the source and how many days of history. *Partly previous values* means a 7-day sensor was briefly unavailable. Without the car and the (not allowed) AC, with the EV and HVAC packages. |
| **Direct solar usage** | Directly used solar in kWh per day, and the applied percentage for today and tomorrow. |
| **Efficiency** | Charging, discharging and combined (round trip), with the source (total RTE). |
| **Usage per hour** | Whether the profile is used yet, the expected usage for the next 24 hours, how many of the 48 hours (24 workday + 24 weekend) have been learned, how many hours have been learned per weekday, and the last measurement. |
| **Usage per quarter** | How far the spread within the hour has been learned, and the last quarter-hour measurement. |

## Usage Profile

In the second section (below Import | Export). Bar chart with your average usage per hour, for workdays (green) and weekends (grey). After a few days you will see your own pattern, for example the peak around dinner time.

## Plan Timeline

In the first column below PV, as one card (needs apexcharts-card and card-mod). Four rows on one time axis, 36 hours ahead, with a dotted line for now. The time axis shows a label every 3 hours (03:00, 06:00 …); midnight shows as the day name, with a dotted line in all four rows. Hover over a row for the values.

| Row | What you see |
|---|---|
| **Price €/kWh** | **Blue = planned grid charging**, red = expensive (Gielz's most expensive periods), grey = other, light grey = price not known yet (today's pattern). |
| **Solar and usage** | Yellow columns: expected solar. Line: expected usage (from the profile). |
| **Battery and state of charge** | Blue = charging from the grid, yellow = charging from solar, orange = discharging. White line = expected state of charge, on its own axis with 0% on the zero line of the kW columns. |
| **Grid** | Blue = battery charging from the grid, purple = house from the grid, grey = export. |

The timeline is a forecast. Tomorrow's charging is indicative, the dip hold is not included, and solar only appears with a Solcast detailed forecast.

## Savings tab

Only with the optional package `zendure_savings_global.yaml`. Without that package the tab only shows a notice.

Every quarter hour your usage is settled at the fixed tariff and at the dynamic price of that moment, with and without solar and battery. Export counts at the feed-in price (with the market price sensor, feed-in markup and bonus). Fixed costs (standing charges, grid fees, tax credits) are not included; they are the same in every situation.

- **Tiles Today, This month, This year, Total**: what you save compared with a fixed contract without solar and battery.
- **Overview**: the savings per period, split into:
  - **solar panels**, with the sub-lines *direct use and export* and *stored in the battery*;
  - **dynamic tariff**;
  - **battery and smart charging**: what remains, so charging from the grid, its charge and discharge loss and energy still in the battery;
  - what you would have paid on a *Fixed contract, no solar or battery*, and the **Actual costs**.

  Below it usage, solar, import, export and solar into / out of the battery in kWh.
- **Cost per situation**: what you would have paid per month, year and total in six situations (no solar or battery, solar only, solar + battery; each fixed and dynamic). Your situation is in bold.
- **Savings per day and per month**: charts from the statistics; they run about an hour behind on average.
- **Payback time**: how much the battery has earned back (with the sub-lines *of which stored solar energy* and *of which smart charging*), the total payback time, how many years to go and a progress bar. Most reliable after a year of measuring. If the result is negative after more than a day of measuring, it says *No payback time yet*.

Stored solar energy counts from the upgrade to 2026.11.3; the battery content at that moment counts as grid energy.

The tables look better with [card-mod](https://github.com/thomasloven/lovelace-card-mod) (recommended). Enter tariffs and battery price under [Forecasting Configuration (Savings)](EN-Configuration#forecasting-configuration-savings).

## Settings tab

| Block | Package | See |
|---|---|---|
| Forecasting Configuration (Basic) | core | [Configuration](EN-Configuration#forecasting-configuration-basic) |
| Forecasting Configuration (Negative Price) | core | [Configuration](EN-Configuration#forecasting-configuration-negative-price) |
| Forecasting Configuration (Nordpool) | Nordpool | [Nordpool](EN-Nordpool) |
| Forecasting Configuration (Savings) | Savings | [Configuration](EN-Configuration#forecasting-configuration-savings) |
| Forecasting Configuration (EV) | EV | [EV](EN-EV) |
| Forecasting Configuration (HVAC) | HVAC | [HVAC](EN-HVAC) |
| Diagnostics export | Diagnostics export | [Diagnostics export](EN-Diagnostics-export) |
| Optional packages | – | [Optional packages](EN-Optional-packages) |

In *Forecasting Configuration (Negative Price)* the **Feed-in** badge below the title shows the current feed-in price, and at a negative price the red **Export blocked** badge appears.

## Version

On the **Settings** tab, block **Version**, below Gielz's version, there is **Forecasting**:

- **Installed Version**: `sensor.forecasting_version` (attribute `packages`: the active optional packages);
- **Available Version**: the latest release on GitHub;
- **Release Check**: Up-to-date, New release on GitHub, Pre-release Active or Unknown.

The release notes are on the **Releasenotes** tab.

See also: [How the forecasting works](EN-How-forecasting-works) · [Configuration](EN-Configuration) · [FAQ](EN-FAQ)
