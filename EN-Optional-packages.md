# Optional packages

*Applies to Forecasting 2026.11.5 · based on Gielz v20261113*

The set consists of a **core** you always need and five **optional packages**. An optional package adds one feature. Leave it out and the rest keeps working: the automation, the planner and the dashboard work with and without the optional packages.

## What is where

In the repository the files are in two folders:

| Folder in the repository | Contents |
|---|---|
| `Global (EN) Integration/packages` | The core: `zendure_gielz1986_global.yaml`, `zendure_forecasting_global.yaml` and `zendure_negative_price_global.yaml`. |
| `Global (EN) Integration/optional packages` | The optional packages: `zendure_savings_global.yaml`, `zendure_ev_global.yaml`, `zendure_hvac_global.yaml`, `zendure_nordpool_global.yaml` and `zendure_export_global.yaml`. |

In Home Assistant everything goes into **one** folder: your own `packages` folder. Whatever is in there gets loaded.

At the top of each file, right below the version header, it says `# REQUIRED PACKAGE` or `# OPTIONAL PACKAGE` (with what the package needs). That way you can see in your own folder straight away what you can leave out.

## Overview

| Package | File | What it does | Needs | Without this package |
|---|---|---|---|---|
| **Savings** | `zendure_savings_global.yaml` | Savings tab: what solar, the dynamic tariff and the battery earn you, and the battery payback time. | card-mod for the layout (recommended) | The Savings tab only shows a notice. |
| **[EV](EN-EV)** | `zendure_ev_global.yaml` | The battery does not discharge into the car; optionally a charging session at night or during the day. | Power measurement of the charger (e.g. Shelly 1PM); for a charging session also a switch | The battery can discharge into the car, and charging counts in the usage profile. |
| **[HVAC](EN-HVAC)** | `zendure_hvac_global.yaml` | The AC does not run from the battery, configurable per AC mode. | A `climate.*`, power sensor or switch of the AC; for subtracting, a power measurement | The battery simply discharges while the AC runs. |
| **[Nordpool](EN-Nordpool)** | `zendure_nordpool_global.yaml` | Two Nord Pool sensors: the all-in price for supply and the bare market price for export. | The Nord Pool integration (HACS) | You set up the Nord Pool sensor(s) yourself. |
| **[Diagnostics export](EN-Diagnostics-export)** | `zendure_export_global.yaml` | One JSON file with settings, sensors and logs, to attach to a question or issue. | button-card (HACS) for the download button | No export. |

The Dutch (NL) versions are called `zendure_besparing.yaml`, `zendure_ev.yaml`, `zendure_hvac.yaml`, `zendure_nordpool.yaml` and `zendure_export.yaml`.

## Adding a package

1. Copy the file from the `optional packages` folder on GitHub to your own `packages` folder (the same folder as `zendure_gielz1986_global.yaml`).
2. **Restart** Home Assistant. Reloading template entities is not enough: new helpers are added.
3. The block with the settings appears by itself on the **Settings** tab, for example *Forecasting Configuration (EV)*.

## Removing a package

Remove the file from your `packages` folder and restart Home Assistant. The feature is then off and its block disappears from the dashboard.

**Note on Savings:** since 2026.11.3 the feed-in markup and bonus live in `zendure_negative_price_global.yaml`. If you remove `zendure_savings_global.yaml`, those fields keep working; you fill them in under *Forecasting Configuration (Negative Price)*.

## Which packages are loaded?

The **Settings** tab has an **Optional packages** card. For each package you see:

- ✅ loaded or ➖ not installed;
- the file;
- what the package does.

`sensor.forecasting_version` also has a `packages` attribute with the active optional packages. That is also included in the [diagnostics export](EN-Diagnostics-export).

## Upgrading from a version before 2026.11.3

Before 2026.11.3 the optional packages were in the same folder as the core. If you now copy only the new `packages` folder, your old optional files stay in your own folder.

- Replace `zendure_savings_global.yaml`, `zendure_ev_global.yaml`, `zendure_hvac_global.yaml` and `zendure_export_global.yaml` with the versions from `optional packages`, or remove them if you don't use them.
- Always replace `zendure_savings_global.yaml` and `zendure_negative_price_global.yaml` **together**. An old savings file next to the new negative price file defines the feed-in markup and bonus twice, and then Home Assistant does not start the configuration.
- There is no separate complete set any more: the HVAC package is now part of the public set.

See also: [Configuration](EN-Configuration) · [Dashboard](EN-Dashboard) · [FAQ](EN-FAQ)
