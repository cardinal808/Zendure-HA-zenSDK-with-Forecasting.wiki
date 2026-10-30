# Dashboard

*Applies to Forecasting 2026.10.2 · based on Gielz v20261007*

The forecasting adds the sections **Forecasting** and **Plan Timeline** to the **Zendure** tab, and the block **Configuration (Forecasting)** to the **Settings** tab. Everything can be shown or hidden with **Show Forecasting On Dashboard**.

## Header of the Forecasting section

- **State** (`sensor.zendure_forecast_plan`): Charge, Waiting, Not needed, Not favorable, No prices or No battery data. See [states](EN-How-forecasting-works#states).
- **Grid charge**: how many kWh still need to be charged from the grid today.
- **Recalculate**: forces a new calculation right away; otherwise this happens every minute.

A blue notice means the mode *Dynamic Smart Matching + Forecasting* is not active, so the plan is a simulation. An orange notice means a solar forecast sensor is missing; that solar then counts as 0 kWh.

## The plan

| Line | Meaning |
|---|---|
| **Scenario** | A (bridge) or B (as full as possible), and whether tomorrow's prices are known. |
| **Plan** | The plan in plain language: what is happening now, the next charge moment, or why charging does not pay off now, and what happens after midnight or after 14:00. |

### Today

| Line | Meaning |
|---|---|
| **Battery now** | Usable energy in the battery (above the minimum state of charge) and the maximum. |
| **Bridge until** | Until when the battery must power the house: tomorrow's cheapest moment, or 2 hours after sunrise if there will be enough sun. |
| **Expected battery usage** | What the battery (or the grid) must supply in that time, after the solar that is used directly. |
| **Expected solar to battery** | Solar surplus the battery can still absorb; in brackets the solar still expected and the share used directly. |
| **Charge power in plan** | Power per charge slot, the current price, and "(cheap dip)" if the price is in a dip right now. |
| **Still to charge from the grid** | According to the energy balance, with the planned slots, price per slot and estimated cost. "Charging does not pay off now" = no slot is cheaper after loss. |
| **Path check** | Only when there is a gap: when the battery runs empty, until when the gap lasts, from when the sun covers usage (and its source), how many kWh are bought in the gap, how much of that in expensive quarters, and how many extra charge slots are planned before it. |

### Tomorrow

| Line | Meaning |
|---|---|
| **Tomorrow's prices known** | Yes from about 14:00; until then today's pattern is used. |
| **Cheapest charging moment** | Start of tomorrow's cheapest period, and the price difference with today. Positive = tomorrow more expensive (scenario B). |
| **Solar tomorrow** | Expected solar (after the reliability correction) and how much of it is used directly. |
| **Expected battery usage** | What the battery must supply tomorrow, and how much solar goes to the battery. |
| **Estimated grid charge tomorrow** | How much will probably be charged from the grid tomorrow, with the charging moments (adjacent quarters merged, with the average price per block). The same moments show as blue charging in the Plan Timeline. Indicative: the real plan for tomorrow is made after midnight. |

## Forecast Settings (tiles)

Solar remaining today, Solar tomorrow, Solar self-consumption (with source), Charge margin, Average usage per day, Expected battery usage and Solar to battery. The same values as in the plan, but as separate sensors with history.

## Collected data (last 7 days)

| Line | Meaning |
|---|---|
| **History available** | How many of the 7 days have been measured. |
| **Solar production** | Total production and how it was split: used directly, to the battery, exported. |
| **Grid** | Import and export, with the source: the P1 meter or a calculation from power. |
| **Battery** | Charged and discharged kWh. |
| **Average usage** | Your daily usage, with the source and how many days of history. |
| **Direct solar usage** | Directly used solar in kWh per day, and the applied percentage for today and tomorrow. |
| **Efficiency** | Charging, discharging and combined (round trip), with the source (total RTE). |
| **Usage per hour** | Whether the profile is used yet, the expected usage for the next 24 hours, how many of the 48 hours (24 workday + 24 weekend) have been learned, and the last measurement. |

## Usage Profile

Bar chart with your average usage per hour, for workdays (green) and weekends (grey). After a few days you see your own pattern, for example the peak around dinner time.

## Plan Timeline

Four rows on one time axis, 36 hours ahead, with a dotted line for now. Hover over a row for the values.

| Row | What you see |
|---|---|
| **Price €/kWh** | Green = cheapest third, orange = middle, red = most expensive third, **blue = planned charging**, grey = price not known yet (today's pattern). |
| **Solar and usage** | Yellow columns: expected solar. Line: expected usage (from the profile). |
| **Battery and state of charge** | Blue = charging from the grid, yellow = charging from solar, orange = discharging. White line = expected state of charge. |
| **Grid** | Purple = import, grey = export. |

The timeline is a forecast. Tomorrow's charging is indicative, the cheap-dip hold is not included, and solar only appears with a Solcast detailed forecast.

## Version

On the **Settings** tab, below Gielz's version, there is a **Forecasting** block:

- **Installed Version**: `sensor.forecasting_version`;
- **Available Version**: the latest release;
- **Release Check**: Up-to-date, New release on GitHub, Pre-release Active or Unknown.

The release notes are on the **Releasenotes** tab.

See also: [How the forecasting works](EN-How-forecasting-works) · [Configuration](EN-Configuration) · [FAQ](EN-FAQ)
