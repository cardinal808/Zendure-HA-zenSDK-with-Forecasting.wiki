# Configuration

*Applies to Forecasting 2026.11.1 · based on Gielz v20261007*

## Choosing the mode

On the **Zendure** tab, choose the mode **Dynamic Smart Matching + Forecasting**. In all other modes the planner still calculates, but it does not charge; the dashboard then says the plan is a simulation.

## Configuration (Forecasting)

On the **Settings** tab, block **Configuration (Forecasting)**:

| Setting | What it does | Advice |
|---|---|---|
| **Solar remaining today sensor** | Entity (kWh) with the solar still expected today. | Solcast: `sensor.solcast_pv_forecast_forecast_remaining_today`. Forecast.Solar also works, but without per-half-hour detail (see below). |
| **Solar tomorrow sensor** | Entity (kWh) with the expected solar for tomorrow. | Solcast: `sensor.solcast_pv_forecast_forecast_tomorrow`. |
| **Solar panels production sensor (total kWh)** | An increasing total counter of your solar panels, used to calculate self-consumption and daily usage. | For example your inverter's energy counter (SolarEdge, Enphase, …). Wh and MWh are converted automatically. |
| **Battery charge margin %** | Extra buffer on top of the expected battery usage, as a percentage of battery capacity. Absorbs forecast errors. | 10% is a good middle ground. Higher: less chance of expensive purchases, but more often unnecessary charging (with loss). Lower: tighter, more risk. |
| **Solar forecast reliability %** | The solar forecast is multiplied by this percentage. 0 = 100%. | 80% if your forecast is often too optimistic. Set it to 100% if it is accurate. |
| **Hold discharge in cheap dip** | Holds the battery during a cheap dip when charging is still needed (see [How the forecasting works](EN-How-forecasting-works#cheap-dip-hold-discharge-optional)). The path check takes it into account. | On if your prices have a clear dip and clear peaks. |

**Why Solcast?** Solcast gives a forecast per half hour (`detailedForecast`). With it the planner knows when the sun will cover your usage, which the path check uses. Without it, it assumes sunrise + 3 hours. The "Solar" row in the Plan Timeline also needs the detailed forecast.

## Configuration (Savings)

On the **Settings** tab, block **Configuration (Savings)**. Enter all-in prices per kWh (including energy tax and VAT).

| Setting | What it does |
|---|---|
| **Fixed supply tariff** | The supply price of a fixed or variable contract, to compare with. |
| **Fixed feed-in tariff** | The feed-in price with that contract. With full net metering equal to the supply price. |
| **Dynamic supply markup** | Markup on top of the price from the Nord Pool sensor. If your sensor is already all-in, leave it at 0. |
| **Dynamic feed-in markup** | Fixed amount per kWh on feed-in; negative if the supplier deducts something. |
| **Dynamic feed-in bonus %** | Percentage of the market price added on feed-in, only when that price is positive. |
| **Battery purchase price** | What the battery with inverter and installation cost. Needed for the payback time. |
| **Battery already earned back (before measuring)** | Optional: what the battery earned before this measurement started. |
| **Restart total** | Only resets the total; day, month and year continue. |

Savings are counted from the moment the package runs; earlier periods are not calculated afterwards.

## What no longer needs to be set

| What | How it works now |
|---|---|
| Solar self-consumption | Calculated from day 1 from your own measurements. |
| Default daily usage | Calculated from about 2 hours after installation; more accurate every day. |
| P1 counters | Detected automatically: SlimmeLezer/ESPHome DSMR (`sensor.energy_consumed_tariff_1/2`, `sensor.energy_produced_tariff_1/2`), HomeWizard P1 (`sensor.p1_meter_energy_import/export`) and the DSMR integration. |
| Efficiency | From Gielz's total RTE. |
| Workday or weekend | Monday to Friday, or the Workday integration if present. |

## Gielz settings used by the forecasting

| Setting (Gielz) | Use in the forecasting |
|---|---|
| **Max. charge power** | Power used to charge from the grid in a charge slot; determines how many kWh a slot yields. |
| **Max. discharge power** | Used in the Plan Timeline. |
| **Minimal spread** | Minimum price difference for scenario B and for a charge slot (after loss). |
| **15-minute prices** | Calculate per quarter or per hour. |
| **Nord Pool sensor** | Today's and tomorrow's prices (also used for the savings). |
| **Min./max. state of charge** | Determine the usable battery capacity. |

## Configuration (Dashboard)

- **Show Forecasting On Dashboard**: shows or hides the forecasting sections and the configuration blocks for Forecasting and Savings.
- Gielz's general **help texts** also apply to the forecasting and savings sections.

## Fixed values

At the top of the planner in `zendure_forecasting_global.yaml` there are fixed values with the prefix `c_`, with an explanation. For example the threshold to start charging (0.3 kWh), the minimum size of a gap for the path check (15 minutes, 0.2 kWh) and the starting values. Normally you do not need to change them.

## Recorder

Exclude the chart sensor from the recorder. Its attributes exceed the recorder limit (16 kB), and you do not need its history:

```yaml
recorder:
  exclude:
    entities:
      - sensor.zendure_forecast_chart
```

A restart of Home Assistant is needed afterwards.

See also: [How the forecasting works](EN-How-forecasting-works) · [Dashboard](EN-Dashboard) · [FAQ](EN-FAQ)
