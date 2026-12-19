# EV Route Charging Planner

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/felixthecat-123/ev-planner/blob/main/ev_route_planner.ipynb)

A proof of concept that plans EV charging stops between two places in the **UK and Australia**. Give it a start,
an end and your car's battery, consumption, max charge rate and starting charge. It finds chargers along the route,
attaches a price per kWh to each, and chooses the stops that minimise **charging cost + the value of your time**.

It returns three plans for the same trip:

| Plan | Optimises for |
|---|---|
| Fastest | Shortest total trip time, cost is secondary |
| Balanced | Your own value of time (pounds or dollars per hour) |
| Cheapest | Lowest charging cost, time is secondary |

## Quick start (Google Colab)

1. Click the **Open in Colab** badge above.
2. Run all cells (**Runtime > Run all**). Demo mode works immediately with no keys.
3. Edit the **Parameters** cell to change the route, car and preferences, then re-run the cells below it.

> If the badge shows a 404, check that the notebook is named `ev_route_planner.ipynb` on the `main` branch in the
> repo root, or adjust the link.

## What you get

- Comparison table of the Fastest, Balanced and Cheapest plans (stops, total time, charging cost, energy, arrival charge)
- Stop-by-stop table: where, how long, arrive/leave charge, price per kWh and where that price came from
- Route map with candidate chargers and numbered stops (plus an interactive `folium` map when installed)
- State-of-charge chart along the route
- What-if sweeps: value of time, starting charge, and a side-by-side comparison of several cars

## Demo mode and live mode

| Mode | Route | Chargers and prices | Needs |
|---|---|---|---|
| `demo` (default) | 3 presets: London to Edinburgh, Sydney to Melbourne, Melbourne to Adelaide | **Synthetic**, for testing the optimiser only | Nothing |
| `live` | Any two places in the UK or Australia | Real chargers from Open Charge Map | Free [Open Charge Map API key](https://openchargemap.org/site/develop/api) |

To use live mode, set `EV_MODE = "live"` in the Parameters cell and provide your key. In Colab, store the key in the
**Secrets** panel (key icon) rather than pasting it into the notebook:

```python
from google.colab import userdata
os.environ["OCM_API_KEY"] = userdata.get("OCM_API_KEY")
```

Locally, set it as an environment variable instead: `export OCM_API_KEY=your_key`.

Live mode uses OpenStreetMap Nominatim (geocoding) and the public OSRM server (routing). Both are fair-use demo
services. Set `EV_POC_CONTACT` to your email so requests identify you.

## Run locally

```bash
pip install numpy pandas matplotlib requests jupyter   # optional: folium
jupyter notebook ev_route_planner.ipynb
```

The setup cells write a small `evpoc/` package next to the notebook, then import it.

## How it works

1. **Route and chargers:** get the route polyline, fetch chargers near it (sampled every ~20 km in live mode), and
   project each onto its distance along the route.
2. **Pricing:** use a per-kWh price parsed from the charger's listed cost; otherwise a network estimate; otherwise a
   country estimate.
3. **Optimiser:** Dijkstra over (charger, state of charge, charged-here) on a 1% grid. It models detours, a
   per-stop overhead, a charge-rate taper above 80%, charging efficiency, and a hard arrival reserve. The chosen
   plan is then re-simulated with exact numbers for reporting.

## Limitations

- **Prices are indicative.** The network and country tables in `pricing.py` are placeholders, not live tariffs.
  Open Charge Map's cost field is free text and often blank. Treat all costs as rough estimates.
- **Live mode is untested.** The optimiser and demo mode are tested; the live data path has not been run end to end.
- **Charger data is crowd-sourced** with no live availability or reliability information.
- **Flat consumption** (kWh/100km), with no elevation, weather or speed model, and a simple taper rather than a
  per-model charge curve.

## Where to get real price data

| Region | Options |
|---|---|
| UK | The Public Charge Point Regulations 2023 require operators to publish pricing as open data in OCPI 2.2.1 (free, Open Government Licence, applies since 24 Nov 2024). There is no central free feed, so each operator is integrated separately. See the [DfT guidance](https://www.gov.uk/government/publications/the-public-charge-point-regulations-2023-guidance/public-charge-point-regulations-2023-guidance) and the [OSM wiki list of operator data sources](https://wiki.openstreetmap.org/wiki/EV_charge_points_in_the_United_Kingdom). |
| UK (paid) | [Zapmap Spark Search API](https://www.zapmap.com/for-business/products/zapmap-spark/search-api) lists a kWh price field and live availability; contact sales. |
| Australia | No open price feed found. Chargefox offers OCPI tariffs only under commercial roaming agreements. Practical options: partner access from Chargefox or Evie, or a manually maintained table of network headline prices. |
| Aggregators (paid) | [Chargeprice](https://chargeprice.github.io/chargeprice-api-docs), [HERE EV](https://docs.here.com/ev-products/docs/tutorial-tariffs), [Plugsurfing](https://plugsurfing.com/api). UK and Australia coverage not confirmed. |

## Roadmap

- OCPI tariff client for UK operators (Ionity, Gridserve, Tesla, BP Pulse and Shell via Eco Movement, and others)
- Per-model charge curves
- Elevation and temperature-aware consumption
- Live availability and network membership discounts
- Caching of charger data

## Data attribution

Charger data from [Open Charge Map](https://openchargemap.org) (crowd-sourced, various licences, see their site).
Map data from OpenStreetMap contributors.
