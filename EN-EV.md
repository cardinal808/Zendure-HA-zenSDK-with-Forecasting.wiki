# Electric car (EV)

*Applies to Forecasting 2026.11.5 · optional package `zendure_ev_global.yaml` (NL: `zendure_ev.yaml`)*

If you charge an electric car at home, the Zendure sees the car's charging as household usage. In a Smart Matching mode it tries to supply that from the battery: your 11 kWh goes into the car within a few hours, and nothing is left for the evening peak. This package prevents that.

## Who it is for

For a charger **without its own smart control**:

- a granny charger (plugged into a socket);
- a wallbox behind a smart switch.

You need a **power measurement** of the charger, for example a Shelly 1PM or Pro 1PM in the charger's circuit. If you also want to plan a **charging session**, the charger must be switchable, for example with the switch of that same Shelly.

If you have a smart wallbox with its own scheduling (for example via the manufacturer's app), you can use just the power measurement. The battery then does not discharge into the car; you leave the scheduling to the wallbox.

## What the package does

### 1. The battery does not discharge into the car

This works **always** once the power sensor is filled in, also without a charging session.

`sensor.ev_discharge_correction` is the car's charging power as soon as it exceeds the threshold (300 W by default). The Smart Matching discharge blocks in the automation subtract it from the grid meter. The battery then only sees the household usage; the car charges from the grid or from the sun.

**Example.** The house uses 600 W and the car charges at 2,300 W. The grid meter sees 2,900 W. Without this package the battery discharges 2,400 W (its maximum). With this package the automation works with 2,900 − 2,300 = 600 W: the battery supplies 600 W for the house and the car comes from the grid.

### 2. Charging the car does not count as usage

The package counts the car's charging separately (`sensor.ev_charged_total`, `sensor.ev_charged_from_solar_total` and the 7-day figures). The planner removes it from:

- the usage profile per hour and per quarter;
- the average daily usage;
- the solar self-consumption.

An evening on which the car charges 20 kWh therefore does not suddenly make the expected household usage much higher. Without this package the planner would charge too much on those evenings for the following weeks.

### 3. Charging session (optional)

With a **switch** filled in you can charge the car on a schedule. Choose the **charge moment** and fill in the **required energy**.

| Charge moment | What happens |
|---|---|
| **Off** | No charging session. The charger stays on; points 1 and 2 work as usual. |
| **Night (cheapest hours)** | The charger is only switched on in the cheapest price slots until **Ready by**. If tomorrow's prices are not known yet, it uses today's pattern and replans as soon as they are (around 14:00). Without prices it charges right away. |
| **Daytime (solar)** | The charger is on while the sun is up, until the required energy is charged or the sun sets. If you choose this after sunset, it applies to the next day. |

With **Daytime** the planner subtracts the kWh the car still needs from the expected solar surplus for the battery. If the battery then falls short, the planner charges that shortfall from the grid at the cheapest moment. *Plan today* on the Zendure tab shows a line about the kWh the car still asks from the sun during the day.

**Done:** once the required energy is charged or the time has passed, the charge moment goes back to **Off** and the charger is switched on again.

**Example.** You get home at 18:00 and want 30 kWh in the car by 07:30 tomorrow. Choose *Night (cheapest hours)*, fill in 30 kWh and set *Ready by* to 07:30. At 2.3 kW that is about 13 hours of charging. The package picks the 53 cheapest quarter hours between now and 07:30 and only switches the charger on then.

> **Note:** not every car resumes charging by itself when the power comes back. Test this first: switch the switch off by hand and back on after a minute, and check whether the car continues charging.

## Setting up

**Settings** tab, block **Forecasting Configuration (EV)**. The block appears by itself once the package is loaded.

| Setting | What it does | Example |
|---|---|---|
| **Charge moment** | Off, Night (cheapest hours) or Daytime (solar). See above. | Night |
| **Required energy (kWh at the socket)** | How much needs to be charged. Measured at the socket, so including the car's charging loss. | 30 kWh |
| **Ready by (00:00 = 07:00)** | Only with *Night*: when the car has to be ready. | 07:30 |
| **Charger power sensor (W or kW)** | The charger's power measurement. Required. | `sensor.shelly_charger_power` |
| **Charger switch (optional)** | The switch that turns the charger on and off. Needed for a charging session. | `switch.shelly_charger` |
| **Charging power kW (0 = 2.3 kW)** | What the charging session uses to work out how many quarter hours are needed. | 0 (granny charger 10 A), or 3.7 / 11 for a wallbox |
| **Threshold W (0 = 300 W)** | Below this power the charger does not count as *charging*. Prevents the charger's standby usage from being subtracted. | 0 |

Without a switch the package still calculates the charge plan, but does not switch the charger. The dashboard then shows a warning.

## On the dashboard

In the block **Forecasting Configuration (EV)**:

- badge **Plan**: *Off*, *Charging*, *Waiting* or *Done*;
- badge **Car**: the current charging power;
- during a charging session: how much has been charged, until when, and per charge block the time, about how many kWh and the average price;
- when the car is charging: how much power is subtracted from the grid meter.

## Entities

| Entity | What |
|---|---|
| `sensor.ev_charging_power` | The car's charging power (W), from the power sensor. |
| `sensor.ev_discharge_correction` | What the automation subtracts from the grid meter: the charging power above the threshold, otherwise 0. |
| `sensor.ev_charge_plan` | Off / Charging / Waiting / Done, with attributes `charging_now`, `charge_blocks`, `charged_kwh`, `end`, `daytime_kwh` and `tomorrow_prices_known`. |
| `sensor.ev_charged_total`, `sensor.ev_charged_from_solar_total` | Total counter of the charging, and the part from solar. |
| `sensor.ev_charged_7_days`, `sensor.ev_charged_from_solar_7_days` | The same over 7 days; used by the planner. |

The **Reset usage data** button (Forecasting Configuration (Basic)) also clears the history of the EV counters.

## Dutch (NL)

In the Dutch version the same feature is `zendure_ev.yaml`, with among others `input_select.ev_laadmoment`, `input_text.ev_vermogen_sensor` and `sensor.ev_ontlaad_correctie`. See [EV (Nederlands)](NL-EV).

See also: [Optional packages](EN-Optional-packages) · [HVAC](EN-HVAC) · [How the forecasting works](EN-How-forecasting-works)
