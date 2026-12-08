# HDX Signals Map

An interactive map visualizing [HDX Signals](https://data.humdata.org/signals) — automated alerts generated when significant, negative changes are detected in key humanitarian datasets.

Signal, location, and indicator data are loaded at runtime from CSVs published in the [hdx-signals-alerts](https://github.com/OCHA-DAP/hdx-signals-alerts) repo (`src/lib/data.js`) and plotted on a Mapbox GL map (`src/lib/Map.svelte`) as bubbles sized by alert count per country. Users can filter signals by region, indicator/dataset, date range, and HRP (priority humanitarian) location from the side panel (`src/App.svelte`), and click a country bubble to view its individual signals in a popup (`src/lib/Popup.svelte`), each linking back to the original alert email. Filter and viz interactions are tracked via Mixpanel.

Built with Svelte + Vite.

## Development

```
npm install
npm run dev
```

Map tiles are served via a `data.humdata.org` proxy in production. For local development, set a real Mapbox token in `.env.local`:

```
VITE_MAPBOX_TOKEN=pk.your_token_here
```

## Adding a new indicator

The indicator filters in the side panel are built from [`metadata/signals_indicators.csv`](https://github.com/OCHA-DAP/hdx-signals-alerts/blob/main/metadata/signals_indicators.csv) in the hdx-signals-alerts repo. Each row creates a checkbox, and its `indicator_subject` is used as the label in the filter list and in signal popups.

To add an indicator, open a PR on hdx-signals-alerts that adds a row to that file:

```
indicator_id,indicator_subject
seas5_anomaly,Seasonal rainfall forecast
```

- `indicator_id` must exactly match the `indicator_id` used for the signals in `metadata/signals.csv`.
- The file is comma-separated (`signals.csv` uses semicolons).

No code change or redeploy is needed in this repo. The CSV is fetched from `main` at runtime, so the new filter appears once the PR is merged (allow a few minutes for GitHub's raw file cache). Signals whose `indicator_id` has no row in this file can't be matched by any indicator filter.
