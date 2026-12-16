# Where Should Brooklyn Put Its Next Ambulances?

Course project for **MIT 15.C57 Optimization Methods**.

## The problem

In New York City, how fast an ambulance arrives depends a lot on where it waits between calls. Brooklyn already has 66 FDNY firehouses, but EMS calls are not spread evenly: some neighborhoods generate far more calls than others, and the busiest areas change from season to season.

We ask: **if the city could add 5 new ambulance standby posts, chosen from 20 candidate street locations, where should they go to cut drive times to EMS calls the most?**

## Approach

- **Demand.** We use 2025 weekday daytime EMS calls (9am–9pm) from NYC Open Data, grouped into Brooklyn's 37 ZIP areas.
- **Travel times.** Drive times from every candidate post and existing firehouse to every demand point come from real road routing on OpenStreetMap, via the Valhalla routing engine.
- **Model 1: adding to the existing network.** This is a p-median model, a mixed-integer program that minimizes call-weighted drive time when each ZIP is served by its fastest site, existing or new. It picks 5 posts out of the 20 candidates.
- **Model 2: robust model by quarter.** Demand varies week to week, so for each quarter of 2025 we solve a robust version with a Bertsimas–Sim budget. It protects against up to $\Gamma$ ZIPs being $k$ standard deviations busier than usual at the same time.
- **Benchmarks.** Both models are compared against the status quo, a "busiest ZIPs first" rule and a greedy heuristic.

## Results

| | Status quo | With 5 new posts |
|---|---|---|
| Model 1: average drive time per call | 2.55 min | **2.43 min** (6.9 s saved) |
| Model 2: average per call, Q1 2025 | 2.41 min | **2.31 min** |

- **Where the posts go.** Model 2 keeps choosing posts in East New York/Brownsville, Cypress Hills, the Flatbush/Bed-Stuy border, Bay Ridge/Sunset Park and Canarsie. The picks are almost the same in every quarter.
- **The gains are modest.** Brooklyn's existing firehouses already cover most ZIPs well, so the new posts help mainly in a few underserved areas.
- **Robustness changes little.** On this data, the robust and nominal models choose the same sites.

The project proposal and interim report are in `Interim_reportProject_Proposal_15.C57.pdf`.

## Running it

Data prep and routing are in Python (`pandas`, `geopandas`, `matplotlib`). The models are Julia notebooks using `JuMP` with Gurobi, so a Gurobi license is required. The main notebooks are:

- `TravelTimes_Routed.ipynb`: routed travel times
- `Modelling_with_existing.ipynb`: Model 1
- `modelling_quarterly.ipynb`: Model 2

Inputs are in `data/` and outputs in `results/`. Run everything from the repository root.

## Data and credits

- EMS calls, the FDNY firehouse listing and ZIP-area boundaries come from NYC Open Data.
- NYC street map: [fillerwriter/nyc-streets](https://github.com/fillerwriter/nyc-streets).
- Routing: [Valhalla](https://valhalla.github.io/valhalla/) via FOSSGIS. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

**Authors:** Lika Mikhelashvili, Varun Ram Narayanan, and Niharika Lal. [MIT License](LICENSE).
