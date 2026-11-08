# Air conditioning (HVAC)

*Applies to Forecasting 2026.11.3 · optional package `zendure_hvac_global.yaml` (NL: `zendure_hvac.yaml`)*

An AC unit or heat pump can draw 1–2 kW for hours on end. In a Smart Matching mode the battery supplies that, and in winter the battery is then empty before the evening peak starts. With this package you decide per AC mode whether the AC may run from the battery.

## What the package does

1. The package looks at **what the AC is doing**: Off, Standby, Heating, Cooling, Drying, Fan or Auto.
2. Per mode you choose whether the AC **may run from the battery**. By default it may not in any mode.
3. If it may not, you choose with **Approach** what happens:
   - **No discharging**: the battery does not discharge at all while the AC runs.
   - **AC not from battery**: the battery keeps powering the rest of the house; only the AC's power is subtracted from the grid meter.
4. With a power measurement, the AC's usage during that time **does not count** in the planner's usage profile.

Charging, from solar or from the grid, always keeps working.

**Standby does not count.** If the AC has reached its temperature (the climate entity reports `hvac_action: idle`), the battery discharges as usual.

### Example: per season

- **Summer:** the AC cools, and that coincides with plenty of sun. Turn **Cooling** on: the AC may run from the battery, which fills up again anyway.
- **Winter:** the AC heats, and there is little sun. Leave **Heating** off: the battery keeps its charge for the expensive hours and the AC runs on grid power.

## Approach: No discharging or AC not from battery

| | No discharging | AC not from battery |
|---|---|---|
| What the battery does when the AC may not run from it | Does not discharge. The whole house runs on the grid (or the sun). | Discharges for the rest of the house; the AC runs on the grid (or the sun). |
| How | `binary_sensor.hvac_discharge_blocked` turns on; the Smart Matching discharge blocks skip discharging. | `sensor.hvac_discharge_correction` is the AC's power; the Smart Matching discharge blocks subtract it from the grid meter, just like for the [car](EN-EV). |
| Needs | An HVAC sensor. | Also a **power measurement** of the AC. Without a measurement *No discharging* applies. |

**Example.** The house uses 500 W, the AC 1,400 W. The grid meter sees 1,900 W.

- *No discharging*: the battery supplies 0 W. You buy 1,900 W.
- *AC not from battery*: the automation works with 1,900 − 1,400 = 500 W. The battery supplies 500 W and you buy 1,400 W.

*AC not from battery* is therefore almost always better: the battery keeps covering your normal usage. *No discharging* is the default because it works without a power measurement.

## Setting up

**Settings** tab, block **Forecasting Configuration (HVAC)**. The block appears by itself once the package is loaded.

| Setting | What it does |
|---|---|
| **HVAC sensor** | The AC. A `climate.*` (recommended: then the mode is known), a power sensor (W or kW) or a `switch.*`. Empty = feature off. |
| **Threshold power W (power sensor only, 0 = 50 W)** | Only with a power sensor as HVAC sensor: above this power the AC counts as *On*. |
| **Power sensor** | The power measurement for *AC not from battery* and separate counting. W or kW, for example a Shelly, or a kWh counter (see below). Empty = the HVAC sensor, if that is a power sensor. |
| **Approach when the AC may not run from the battery** | *No discharging* (default) or *AC not from battery*. |
| **Allow the AC from the battery when:** Heating, Cooling, Drying, Fan, Auto | Per mode: on = the AC may run from the battery in that mode. |
| **Expensive hour (in any mode)** | On = during Gielz's most expensive periods (`sensor.dynamic_highest_price_period` = Yes) the AC may run from the battery in any mode. That is exactly when stored energy is cheapest. |

With a power sensor or switch as HVAC sensor the mode is unknown. The AC is then *On* or *Off*, and *On* always counts as *not from the battery*.

### A kWh counter as power measurement

If your AC only has an energy counter (for example *Total energy consumption* from the AC integration), fill that in under **Power sensor**. The package calculates the power from the counter's steps (`sensor.hvac_power_from_counter`):

- last step divided by the time since the previous step, or since the AC switched on;
- if no new step comes, the power drops accordingly;
- 0 when the AC is off or in standby;
- until the first step after switching on, the power of the previous run applies.

The power therefore lags a few minutes. Use the **total counter**, not a counter per cycle or per day.

## On the dashboard

Under *Status* in the block:

| Line | Meaning |
|---|---|
| **AC mode** | Off, Standby, Heating, Cooling, Drying, Fan, Auto or On. |
| **AC active** | Is the AC really running (not off and not in standby)? |
| **AC power** | The power measurement, if there is one. |
| **AC not from battery** | On = the AC may not run from the battery right now. |
| **Subtracted from grid meter** | What the automation now subtracts from the grid meter (only with *AC not from battery*). |
| **Discharge blocked** | On = the battery does not discharge at all right now. |
| **Counted separately (7 days)** | AC usage the planner kept out of the usage profile over the last 7 days. |
| **Reason** | In plain language why. |

## Counting usage separately

While the AC may not run from the battery, its usage does not count in:

- the usage profile per hour and per quarter;
- the average daily usage;
- the solar self-consumption.

This works with both approaches, but only with a power measurement. That way the planner does not count on energy the battery won't supply anyway: otherwise it would charge too much on cold days for an AC that runs from the grid anyway.

The counters: `sensor.hvac_separate_total`, `sensor.hvac_separate_from_solar_total` and the 7-day figures `sensor.hvac_separate_7_days` and `sensor.hvac_separate_from_solar_7_days`. The **Reset usage data** button also clears these counters.

## Upgrading from the complete set

- The times *Only charge from/until* are gone: you now set it per mode.
- The *HVAC Show Settings* switch no longer exists and can go.
- After the update the approach *No discharging* applies, as before.

## Dutch (NL)

In the Dutch version the main entities are `input_text.hvac_sensor`, `input_text.hvac_vermogen_sensor`, `input_select.hvac_aanpak` (*Niet ontladen*, *Airco niet uit accu*), `sensor.hvac_modus`, `binary_sensor.hvac_niet_uit_accu` and `sensor.hvac_ontlaad_correctie`. See [HVAC (Nederlands)](NL-HVAC).

See also: [Optional packages](EN-Optional-packages) · [EV](EN-EV) · [How the forecasting works](EN-How-forecasting-works)
