# Transmission alarm handbook

Bilingual (Mongolian / English) field reference of common transmission alarms:

- Huawei WDM/OTN (OSN 1800/6800/8800/9800), microwave (RTN 900/300), PTN (OptiX PTN 900/3900/7900)
- ZTE WDM/OTN (ZXONE/ZXWM), PTN (ZXCTN), microwave (ZXMW NR)

Each alarm card lists meaning, likely causes, how to check, how to resolve and how it clears.
Also includes: alarm propagation chains (WDM / MW / PTN), cross-vendor name map,
typical optical and radio values, and a general troubleshooting workflow.

## Files

- `index.html` — the whole site (HTML, CSS, JS and data in one file, no build step, no database)

## Deploy on Vercel

1. Create a GitHub repo and upload `index.html` and `README.md`.
2. On vercel.com: Add New → Project → import the repo.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Deploy.

## Edit alarms

Alarm data is in the `<script>` at the bottom of `index.html`:
- `EN` / `MN` — original alarm list (same order, English and Mongolian)
- `E(...)` calls — extra alarms, English and Mongolian together
- `POWER`, `CH`, `MAP` — typical values table, alarm chains, vendor name map

Alarm names, severities and thresholds vary by software release — confirm against the vendor
Alarm and Performance Event Reference for your version.
