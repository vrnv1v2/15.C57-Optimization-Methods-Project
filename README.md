# Ambulance Standby Siting in Brooklyn

Course project for **MIT 15.C57 Optimization Methods**. We use mixed-integer optimization to pick where to put new ambulance standby posts in Brooklyn, NYC. The goal is to cut drive times to EMS calls, given that the existing FDNY firehouses stay open.

There are two models:

1. **Adding to the existing network** (`Modelling_with_existing.ipynb`): a p-median model (each demand area is served by its nearest site, and we minimise total call-weighted drive time). It chooses **P = 5** new posts out of the 20 v2 candidates, with one demand point per ZIP (`demand.csv`, 37 areas) and the 66 existing Brooklyn firehouses. Each ZIP area is served by whichever is fastest: an existing firehouse or a new post.
2. **Robust model by quarter** (`modelling_quarterly.ipynb`): one model per calendar quarter of 2025. Weekly demand is uncertain and is handled with a **Bertsimas–Sim budget**: each ZIP can be up to $k$ standard deviations busier than average, but at most $\Gamma$ ZIPs at once. LP duality turns this into a single MIP. The notebook also sweeps $\Gamma$ and compares the result against the status quo, a busiest-first rule and a greedy rule.

## Pipeline

```mermaid
flowchart LR
    A[weekday_daytime_calls.csv] --> B[Analysis.ipynb]
    B --> C[call_weights_by_zip.csv]
    C --> D[Geography.ipynb]
    D --> E[demand.csv]
    A --> Q[quarterly_demand.py]
    C --> Q
    Q --> QD[quarterly_demand_v1.csv]
    S[candidate_sites_v2.csv] --> SC[screen_candidate_sites.py]
    SC --> SA[candidate_sites_v2_audit / _screened]
    S --> T[TravelTimes_Routed.ipynb]
    P[demand_points_185.csv] --> T
    T --> TT[travel_times_*_routed*.csv]
    E --> M1[Modelling_with_existing.ipynb]
    TT --> M1
    M1 --> R1[results/*_with_existing_P5.csv]
    P --> M2[modelling_quarterly.ipynb]
    QD --> M2
    S --> M2
    M2 --> R2[results/quarterly_*.csv]
```

## Repository layout

| File | What it does | Reads → writes |
|---|---|---|
| `Analysis.ipynb` | Filters EMS calls and weights them by ZIP | `weekday_daytime_calls.csv` → `call_weights_by_zip.csv` |
| `Geography.ipynb` | Joins call weights to ZIP polygons and builds one demand point per area | `call_weights_by_zip.csv`, `modzcta.csv`, `modzcta.geojson` → `demand.csv`, `demand_centroids.csv` |
| `screen_candidate_sites.py` | Checks that each candidate post is reachable by road (Valhalla `locate`) | `candidate_sites_v2.csv` → `candidate_sites_v2_audit.csv`, `candidate_sites_v2_screened.csv` |
| `build_demand_samples.py` | Spreads each ZIP's demand over street points and routes every site to them | `demand.csv`, `modzcta.geojson`, `nyc-streets.geojson`, sites → `demand_samples.csv`, `travel_times_samples_routed.csv` |
| `TravelTimes_Routed.ipynb` | Driving-time matrix from candidate posts and existing firehouses to demand points (Valhalla, 15 mph) | `candidate_sites_v2.csv`, `demand_points_185.csv`, FDNY listing → `travel_times_routed_185.csv`, `travel_times_existing_routed_185.csv` |
| `quarterly_demand.py` | Mean and standard deviation of weekly calls per ZIP and quarter | `weekday_daytime_calls.csv`, `call_weights_by_zip.csv` → `quarterly_demand_v1.csv` |
| `Modelling_with_existing.ipynb` | p-median model, P = 5 new posts plus the 66 existing firehouses, one demand point per ZIP (Julia) | `demand.csv`, `candidate_sites_v2.csv`, FDNY listing, `travel_times_routed.csv`, `travel_times_existing_routed.csv` → `results/*_with_existing_P5.csv` |
| `modelling_quarterly.ipynb` | Robust model for each quarter (Julia) | `demand_points_185.csv`, `quarterly_demand_v1.csv`, `weekly_calls_by_zip.csv`, `candidate_sites_v2.csv`, FDNY listing, `modzcta.geojson` → `results/quarterly_*.csv` |
| `firehouse_illustration.ipynb` | Map of the existing Brooklyn firehouses | `modzcta.geojson`, FDNY listing → `firehouses_map_brooklyn.png` |
| `Interim_reportProject_Proposal_15.C57.pdf` | Project proposal and interim report | |

**`data/`** holds the raw inputs (EMS calls, FDNY firehouse listing, ZIP boundaries, street network), the candidate site lists, and the intermediate files listed above. Files ending in `_old` are the first set of candidate sites (pins 1–20), kept for reference. `_v2` is the current set (pins 24–43), used by every model. `travel_times_routed.csv` / `travel_times_existing_routed.csv` route to the one-point-per-ZIP `demand.csv`; the `_185` versions route to the 185 street points in `demand_points_185.csv`.

**`results/`** holds the model outputs. `quarterly_points_<hash>.csv` is a routing cache that `modelling_quarterly.ipynb` writes and reuses.

## Setup

**Python 3** (data prep and routing): `pandas`, `geopandas`, `matplotlib`. The routing scripts use only the standard library.

**Julia 1.11+** (models): `CSV`, `DataFrames`, `JuMP`, `Gurobi`, `JSON3`, `SHA` (`Printf` and `Downloads` ship with Julia).

```julia
using Pkg; Pkg.add(["CSV", "DataFrames", "JuMP", "Gurobi", "JSON3", "SHA"])
```

The models need a **Gurobi license** (free academic licenses are available).

**Routing** calls the public FOSSGIS Valhalla server (`valhalla1.openstreetmap.de`). It is rate-limited, so the first run of a routing step can take several minutes. Results are cached where noted.

## How to run

Run everything from the repository root, in this order. You can skip any step whose output is already in `data/`.

1. `Analysis.ipynb` → `Geography.ipynb`
2. `python quarterly_demand.py`
3. `python screen_candidate_sites.py data/candidate_sites_v2.csv`
4. `TravelTimes_Routed.ipynb`
5. Optional: `python build_demand_samples.py sample`, then `python build_demand_samples.py route`
6. `Modelling_with_existing.ipynb` and `modelling_quarterly.ipynb` (Julia kernel)

## Data sources

- **EMS calls** (`weekday_daytime_calls.csv`): the columns match NYC Open Data's *EMS Incident Dispatch Data*, filtered to weekdays 9am–9pm in 2025. *Source link to be confirmed.*
- **Firehouses** (`FDNY_Firehouse_Listing_20261115.csv`): NYC Open Data *FDNY Firehouse Listing*, downloaded 2026-11-15. *Source link to be confirmed.*
- **ZIP areas** (`modzcta.csv`, `modzcta.geojson`): Modified ZIP Code Tabulation Areas (MODZCTA). *Source link to be confirmed.*
- **Streets** (`nyc-streets.geojson`): https://github.com/fillerwriter/nyc-streets/blob/master/nyc-streets.geojson
- **Routing**: [Valhalla](https://valhalla.github.io/valhalla/) via FOSSGIS. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

## Known gaps

- No script in this repo produces `data/demand_points_185.csv` or `data/weekly_calls_by_zip.csv`.
- The intro of `modelling_quarterly.ipynb` mentions `quarterly_demand_by_zip.csv`, but the code reads `quarterly_demand_v1.csv`.

## Authors

Lia Mikhelashvili and Varun. Released under the [MIT License](LICENSE).
