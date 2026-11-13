# Nord Pool sensors

*Applies to Forecasting 2026.11.5 · optional package `zendure_nordpool_global.yaml` (NL: `zendure_nordpool.yaml`)*

With a dynamic contract you pay more than the market price for **supply**: energy tax, your supplier's markup and VAT. For **export** you usually only get the market price (with or without VAT). The set therefore needs two prices:

| Price | Used by | Contains |
|---|---|---|
| **All-in price** (supply) | Gielz *Dynamic*, the planner, the savings | market price + energy tax + markup, with VAT |
| **Bare market price** (export) | *No export at negative price*, *Pre-discharge*, the savings | market price, with VAT |

This package creates both sensors with the Nord Pool integration, with input fields for the amounts. So you don't have to write your own YAML for Nord Pool.

## Needs

- The **Nord Pool** integration from HACS (`custom-components/nordpool`).
- Already set up Nord Pool in YAML yourself with the same settings? Remove that. The same sensor twice gives an error.

## The sensors

| Sensor | What | Fill in under |
|---|---|---|
| `sensor.nordpool_kwh_nl_eur_5_09_0` | All-in price for supply = (market price + energy tax + markup) × (1 + VAT) | **Gielz Configuration (Dynamic)**, field *Dynamic Nordpool Sensor*. You do this yourself. |
| `sensor.nordpool_kwh_nl_eur_5_10_021` | Bare market price including VAT | **Forecasting Configuration (Negative Price)**, field *Market price sensor*. This happens by itself (see below). |

Check the names after a restart under **Developer tools → States**. The names follow from the settings in the package; change those and the names change too.

**Your supplier pays the market price without VAT?** Then set `VAT: False` on sensor 2 in the package. The sensor is then called `sensor.nordpool_kwh_nl_eur_5_10_0`.

**Region other than the Netherlands?** Change `region` (and `currency` if needed). The names change accordingly.

## Setting up

1. Put `zendure_nordpool_global.yaml` in your `packages` folder and restart Home Assistant.
2. Go to the **Settings** tab, block **Forecasting Configuration (Nordpool)**, and fill in, all **excluding VAT** (the sensor adds the VAT):

| Setting | Example (NL) |
|---|---|
| **Energy tax (excl. VAT)** | € 0.09161 per kWh (2026; € 0.11085 incl. VAT) |
| **Supplier markup (excl. VAT)** | See your contract, for example € 0.02 |
| **VAT %** | 21 |

3. Under **Gielz Configuration (Dynamic)** fill in the sensor `sensor.nordpool_kwh_nl_eur_5_09_0`.
4. Under **Forecasting Configuration (Savings)** leave the supply markup at 0. With this package loaded that field is hidden: the sensor is already all-in.

Under *Sensors* in the block you see the all-in price, the market price with VAT and the current feed-in price (with feed-in markup and bonus).

## Market price sensor filled in automatically

An automation in the package fills the **Market price sensor** field (Forecasting Configuration (Negative Price)) with `sensor.nordpool_kwh_nl_eur_5_10_021`, or `..._5_10_0` with `VAT: False`. It only does so when the field is **empty**: at startup, when you clear the field, or when the sensor becomes available.

- That way the field always shows which sensor is used.
- If you fill in a different sensor yourself, it stays.

## Why two sensors?

If you use one all-in sensor for everything, export is valued too high. An example with the amounts above:

| | Supply | Export |
|---|---|---|
| Market price | € 0.106 | € 0.106 |
| + energy tax | € 0.092 | – |
| + supplier markup | € 0.020 | – |
| Total, with 21% VAT | **€ 0.263** | **€ 0.128** |

With only the all-in sensor the set would value export at € 0.263 instead of € 0.128. Worse: *No export at negative price* would only step in when the all-in price drops below 0, so when the market price goes below about −€ 0.11, instead of below € 0.

## Dutch (NL)

In the Dutch version the input fields are `input_number.nordpool_energiebelasting`, `..._opslag_leverancier` and `..._btw_percentage`; the sensors have the same names. See [Nordpool (Nederlands)](NL-Nordpool).

See also: [Optional packages](EN-Optional-packages) · [Configuration](EN-Configuration#step-8-no-export-at-negative-price)
