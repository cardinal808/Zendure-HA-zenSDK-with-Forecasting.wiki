# Diagnostics export

*Applies to Forecasting 2026.11.5 · optional package `zendure_export_global.yaml` (NL: `zendure_export.yaml`)*

Is the planner doing something you don't expect, or do you want to ask a question or report an issue? With the diagnostics export you save everything needed to see what happened in one go: one JSON file on your own device.

## What's in it

- versions of the set, of Gielz and of Home Assistant, and which optional packages are active;
- `meta.missing_helpers`: expected settings that do not exist (for example a package that was only half updated), and `meta.filled_in_but_missing`: entered entities that do not exist (for example a typo);
- all settings of the set;
- the state of all sensors of the set, with their attributes;
- the planner details (`sensor.zendure_forecast_plan` and the plan timeline: per quarter charging, battery, usage, solar and SOC);
- the collected data: all counters and 7-day statistics with their attributes;
- Gielz's spread sensors (difference, average cheap and expensive price);
- the external sensors you filled in (solar forecast, solar panels, grid meter, Nord Pool), also when you entered several sensors separated by commas; the Solcast detailed forecast is always included;
- the state of the Zendure automations;
- three logs (see below).

**Privacy:** IP addresses and serial numbers are replaced with `x.x.x.x` or `***`. The set contains no passwords or tokens. Still, have a quick look at the file before you share it.

Nothing is stored in Home Assistant: the script returns the export as a response and your browser turns it into a file.

## The logs

The package keeps three logs itself, so the export also shows what happened over the past hours:

| Log | Sensor | Contents |
|---|---|---|
| **Decisions** | `sensor.zendure_diagnostics_decisions` | Every line the automation and the packages write to the logbook, with time, mode and SOC. The last 50. Repeats of the same message (only the numbers differ, for example *Discharging (Balancing)* every 5 seconds) are merged into one line with from, until and count; the text is that of the **last** message in the group. |
| **Snapshots** | `sensor.zendure_diagnostics_snapshots` | Every quarter hour: mode, SOC, grid meter, Zendure power, solar, price, planned grid charging, HVAC block and EV correction. The last 24 hours. |
| **Errors** | `sensor.zendure_diagnostics_errors` | Warnings and errors from the Home Assistant log that concern this set. The last 20; the same message is merged. Long messages (for example a template error with the whole template in it) keep their start and end, because the cause is at the end. |

For the errors the package turns on `system_log: fire_event: true`. **Do you already have `system_log:` in `configuration.yaml`?** Then remove the `system_log` block at the bottom of the package and put `fire_event: true` in your own configuration. `system_log:` twice gives a configuration error.

## Installing

1. Put `zendure_export_global.yaml` in your `packages` folder and restart Home Assistant.
2. For the download button: install [button-card](https://github.com/custom-cards/button-card) via HACS. Only this block uses button-card; without it the rest of the dashboard works fine.

The **Diagnostics export** block appears by itself on the **Settings** tab. The automation does not need to be changed.

## Exporting

**With the button:** **Settings** tab, block **Diagnostics export**, button **Download export**. The file ends up in your downloads, for example `zendure_export_20261108_1432.json`.

**Without button-card, or if downloading in the app does not work:**

1. Go to **Developer tools → Actions**.
2. Choose **Zendure Diagnostics Export** (`script.zendure_diagnostics_export`).
3. Click **Perform action**.
4. Copy the response and save it as a text file.

Downloading does not always work in the Home Assistant app on a phone. Use a browser then, or the route via Developer tools.

## Size

In Home Assistant a script response may be at most 256 kB. If the export gets larger, the largest individual attributes are dropped first. The planner's attributes and the Nord Pool prices (`raw_today`, `raw_tomorrow`) go last. `meta.shortened` in the export lists what was left out. Only if that is not enough, just the attribute names remain.

## What you can do with it

- Attach it to a question or an [issue on GitHub](https://github.com/cardinal808/Zendure-HA-zenSDK-with-Forecasting/issues).
- Recalculate the plan yourself outside Home Assistant, with the planner simulation in the `tools` folder of the repository: `planner_sim.py` calculates the plan from the states in an export, `vergelijk.py` compares two versions of the planner on the same export. See `tools/README.md`.

## Dutch (NL)

In the Dutch version the script is `script.zendure_diagnose_export` (*Zendure Diagnose Exporteren*) and the log sensors are `sensor.zendure_diagnose_beslissingen`, `..._momentopnames` and `..._fouten`. See [Diagnose-export (Nederlands)](NL-Diagnose-export).

See also: [Optional packages](EN-Optional-packages) · [FAQ](EN-FAQ)
