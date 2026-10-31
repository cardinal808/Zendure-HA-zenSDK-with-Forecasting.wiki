# Dashboard

*Applies to Forecasting 2026.11.1 · based on Gielz v20261007*

The forecasting adds the sections **Forecasting**, **Usage Profile** and **Plan Timeline** to the **Zendure** tab, a **Savings** tab, and the blocks **Configuration (Forecasting)** and **Configuration (Savings)** to the **Settings** tab. Everything can be shown or hidden with **Show Forecasting On Dashboard**.

## Header of the Forecasting section

- **State** (`sensor.zendure_forecast_plan`): Charge, Waiting, Not needed, Not favorable, No prices or No battery data. See [states](EN-How-forecasting-works#states).
- **Grid charge**: how many kWh still need to be charged from the grid today.
- **Recalculate**: forces a new calculation right away; otherwise it happens every minute.

A blue notice means the mode *Dynamic Smart Matching + Forecasting* is not active: the plan is then a simulation. An orange notice means a solar forecast sensor is missing; that solar then counts as 0 kWh.

## The plan

- **Scenario**: A (bridge) or B (as full as possible), and whether tomorrow's prices are known yet.
- **Plan**: the plan in plain language: what is happening now, the next charge block (when, how long and how much), or why charging does not pay off now, and what happens after midnight or after 14:00.

### Today

- **Battery now**: usable energy in the battery, above the minimum state of charge, and the maximum.
- **Today's plan runs until**: the start of tomorrow's cheap hours (or 2 hours after sunrise if enough sun is coming). After that it plans again with tomorrow's prices.
- **Expected usage until end of bridge (after direct solar)**: what the house needs until then, after the solar used directly. The battery and the planned charging cover the expensive hours; the house buys the rest directly from the grid.
- **Expected solar to battery**: solar surplus the battery can still take; in brackets the solar still expected and the part used directly.
- **Price now**: the price at this moment. In a cheap dip with the dip hold on, it says the battery is being saved.
- **Charge from the grid**: how many kWh are planned, at what power and the estimated cost, or *nothing planned*. If the energy balance is larger than what is planned, it explains why the rest is not stored: buying directly from the grid is then cheaper after losses.
- **Path check**: only when there is a gap: when the battery runs empty, until when it looks, whether and from when the sun covers usage, how many kWh are bought in the gap, how much of that in expensive quarters, and how many charge slots are planned for it.
- **Charge today HH:MM–HH:MM**: one line per charge block (adjacent slots merged): how many minutes, about how many kWh and the average price.

### Tomorrow

- **Tomorrow's prices known**: yes from about 14:00; until then it uses today's pattern.
- **Cheapest hours tomorrow vs. today**: the price difference. Positive = tomorrow more expensive (scenario B).
- **Solar tomorrow**: expected solar (after the reliability correction), how much of it is used directly and how much goes to the battery.
- **Expected usage tomorrow (after direct solar)**: how much of it comes from the battery (in the expensive quarter hours) and how much the house buys directly from the grid, because in those hours that is cheaper than storing first.
- **Estimated grid charge tomorrow**: how much will probably be charged from the grid tomorrow for the expensive quarter hours, or *nothing*. Below it one **Charge tomorrow** line per charge block, with minutes, kWh and average price. The same blocks show as green charging in the Plan Timeline. Indicative: the real plan for tomorrow is made after midnight.

## Collected data (last 7 days)

A separate card below the plan.

| Line | Meaning |
|---|---|
| **History available** | How many of the 7 days have been measured. |
| **Solar production** | Total production and how it is split: used directly, to the battery, exported. |
| **Grid** | Import and export, with the source: the P1 meter or a calculation from power. |
| **Battery** | Charged and discharged kWh. |
| **Average usage** | Your daily usage, with the source and how many days of history. |
| **Direct solar usage** | Directly used solar in kWh per day, and the applied percentage for today and tomorrow. |
| **Efficiency** | Charging, discharging and combined (round trip), with the source (total RTE). |
| **Usage per hour** | Whether the profile is used yet, the expected usage for the next 24 hours, how many of the 48 hours (24 workday + 24 weekend) have been learned, and the last measurement. |

## Usage Profile

In the second section (below Import | Export). Bar chart with your average usage per hour, for workdays (green) and weekends (grey). After a few days you will see your own pattern, for example the peak around dinner time.

## Plan Timeline

Four rows on one time axis, 36 hours ahead, with a dotted line for now. Hover over a row for the values.

| Row | What you see |
|---|---|
| **Price €/kWh** | Colours as in Gielz: **green = planned charging**, red = expensive (Gielz's most expensive periods), grey = other, light grey = price not known yet (today's pattern). |
| **Solar and usage** | Yellow columns: expected solar. Line: expected usage (from the profile). |
| **Battery and state of charge** | Blue = charging from the grid, yellow = charging from solar, orange = discharging. White line = expected state of charge. |
| **Grid** | Purple = import, grey = export. |

The timeline is a forecast. Tomorrow's charging is indicative, the dip hold is not included, and solar only appears with a Solcast detailed forecast.

## Savings tab

Every quarter hour your usage is settled at the fixed tariff and at the dynamic price of that moment, with and without solar and battery. Export counts at the feed-in price. Fixed costs (standing charges, grid fees, tax credits) are not included; they are the same in every situation.

- **Tiles Today, This month, This year, Total**: what you save compared with a fixed contract without solar and battery.
- **Overview**: the savings per period, split into *by solar*, *by dynamic tariff* and *by battery and smart charging*, with what you would have paid on a fixed contract without solar and battery and what you actually paid. Below it usage, solar, import and export in kWh.
- **Cost per situation**: what you would have paid per month, year and total in six situations (no solar or battery, solar only, solar + battery; each fixed and dynamic). Your situation is in bold.
- **Savings per day and per month**: charts from the statistics; they run about an hour behind on average.
- **Battery payback time**: the total payback time, how many years to go, a progress bar and the amounts. Based on the savings by battery and smart charging with a dynamic contract; most reliable after a year of measuring.

The tables look better with [card-mod](https://github.com/thomasloven/lovelace-card-mod) (optional). Enter tariffs and battery price under [Configuration (Savings)](EN-Configuration#configuration-savings).

## Version

On the **Settings** tab, below Gielz's version, there is a **Forecasting** block:

- **Version in use**: `sensor.forecasting_version`;
- **Version on GitHub**: the latest release;
- **Release check** (`sensor.forecasting_release_check`): Up-to-date, New release on GitHub, Pre-release Active or Unknown.

The release notes are on the **Releasenotes** tab.

See also: [How the forecasting works](EN-How-forecasting-works) · [Configuration](EN-Configuration) · [FAQ](EN-FAQ)
