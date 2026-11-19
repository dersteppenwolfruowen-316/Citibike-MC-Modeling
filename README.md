# Citi Bike Markov-chain modeling — ORIE 5530, Fall 2026

NYC Citi Bike trip data for **August 2026**: warm-up probability questions, a Markov-chain model of bike availability at three stations (Part I), and a simulation study (Part II).

Group members: _(add names)_

---

## Modeling choices at a glance

### Stations

| Label | Station | Station ID | Docks | Type | Selection rule (among the 50 busiest weekday stations) |
|---|---|---|---|---|---|
| **A** | 9 Ave & W 33 St | 6492.08 | 94 | Work / transit hub (Penn Station, Hudson Yards) | Largest morning (7–10 am) net **inflow** per weekday |
| **B** | W 43 St & 10 Ave | 6756.01 | 117 | Residential origin | Largest morning (7–10 am) net **outflow** per weekday |
| **C** | 12 Ave & W 40 St | 6765.01 | 76 | Evening leisure (Hudson River Greenway, Pier 84) | Among stations with casual-rider share ≥ 30%, the highest share of activity between 5 and 10 pm |

- Selection details and figures: `station-selection.ipynb`.
- Each station name maps to a single station ID in the August data (checked in `part1-markov.ipynb`, Section 1).
- **Docks** come from Citi Bike's public station feed (GBFS `station_information.json`, retrieved November 2026). The assignment asks for Google Maps; cross-check before submitting. August capacity may differ slightly.

### Time blocks and time step

| Block | Hours (weekdays only) | Step | Steps per block | Observations per station (21 weekdays × steps) |
|---|---|---|---|---|
| **AM** | 06:00–09:00 | 5 min | 36 | 756 |
| **PM** | 15:00–21:00 | 5 min | 72 | 1,512 |

- Weekdays = Monday–Friday in August 2026: **21 days** (no holidays). Weekends are not used in Part I.

### Data cleaning (all notebooks)

- Combine all CSV files in `202608-citibike-tripdata/` (NYC archive, not the `JC-` file).
- Remove rides with negative duration and rides longer than 3 hours (180 min).
- Result: 5,246,236 rides → 5,240,216 (6,020 removed, all > 3 hours; none negative).

### Part I model

- **State**: number of bikes at the station, $X_n \in \{0, 1, \dots, C\}$, $C$ = docks.
- **Net flow** per 5-minute interval: $\Delta_n$ = arrivals (rides ending at the station) − departures (rides starting there). Intervals with no rides count as 0.
- **Transition**: $X_{n+1} = \min(C, \max(0, X_n + \Delta_n))$, with $\Delta_n$ i.i.d. from the empirical distribution $\hat p$ of that station and block.
- **Estimation**: $\hat p(k)$ = share of the station-block's intervals with $\Delta = k$. One transition matrix per station and block (6 in total).

---

## Repository structure

| Path | What it is |
|---|---|
| `warm-up.ipynb` | Data cleaning and warm-up questions 1–6 |
| `station-selection.ipynb` | Exploratory analysis and the choice of the three stations |
| `part1-markov.ipynb` | **Part I main notebook**: Markov-chain estimation, transition matrices, stationary distributions, within-block behaviour, model validation, bootstrap intervals |
| `figures/` | Figures produced by `part1-markov.ipynb` (`part1_*.png`) |
| `results/` | Part I estimates saved for Part II (see below) |
| `202608-citibike-tripdata/` | Raw data — **not in the repository** (see Data) |

---

## Data

1. Download `202608-citibike-tripdata.zip` from <https://s3.amazonaws.com/tripdata/index.html>.
2. Unzip it in the repository root so that the CSV files are in `202608-citibike-tripdata/` (6 files, `202608-citibike-tripdata_1.csv` … `_6.csv`).

Raw data, CSV and parquet files are excluded by `.gitignore`.

## Software

Python 3 with:

- `numpy`, `pandas`, `scipy`, `matplotlib`
- `pyarrow` (fast CSV reading; the Part I notebook falls back to the default reader if it is missing)
- `openpyxl` (writes the Excel copy of the results)
- Jupyter to run the notebooks

`part1-markov.ipynb` was last run with numpy 2.5.3, pandas 3.0.5 and scipy 1.18.1.

## How to reproduce

Run each notebook from the repository root with *Run All*, in this order:

1. `warm-up.ipynb` — warm-up answers and the cleaning counts.
2. `station-selection.ipynb` — station selection tables and figures.
3. `part1-markov.ipynb` — all Part I tables and figures (about 1 minute). Writes `figures/part1_*.png` and the files in `results/`.

All Part I settings (stations, docks, blocks, step, bootstrap) are in **Section 0** of `part1-markov.ipynb`; change them there and re-run.

## Settings and random seeds

| Setting | Value | Where |
|---|---|---|
| Time step | 5 minutes | `STEP_MIN` |
| Blocks | AM 6–9, PM 15–21 | `BLOCKS` |
| Mixing-time threshold | total-variation distance 0.25 | `TV_EPS` |
| Bootstrap replications / seed | 300 / **5530** | `N_BOOT`, `BOOT_SEED` (Section 10e) |
| Part II simulation seed | _to be added_ | Part II notebook |

The Part I estimates (transition matrices, stationary distributions, hitting and mixing times) involve no randomness: the same data and settings always give the same numbers. Only the bootstrap intervals use random numbers, with the seed above.

## Part I outputs (`results/`)

| File | Content | Load with |
|---|---|---|
| `part1_transition_matrices.npz` | The six transition matrices, keys `A_AM`, `A_PM`, `B_AM`, `B_PM`, `C_AM`, `C_PM` | `np.load("results/part1_transition_matrices.npz")["A_AM"]` |
| `part1_stationary.npz` | The six stationary distributions, same keys | `np.load("results/part1_stationary.npz")["A_AM"]` |
| `part1_transition_matrices.xlsx` | Readable copy: one sheet per matrix (full precision), plus sheets `stationary`, `delta_pmf`, `parameters` | Excel, or `pd.read_excel(..., sheet_name="P_A_AM", index_col=0)` |
| `part1_model.json` | Settings, list of weekdays, $\hat p$, stationary distributions, parameter summary | `json.load(open("results/part1_model.json"))` |
| `part1_interval_obs.pkl` | Every 5-minute interval used: arrivals, departures, Δ | `pd.read_pickle("results/part1_interval_obs.pkl")` |

## Notes

- `station-selection.ipynb` divides some per-weekday averages by 22 days, because the trip file contains 1,366 rides that started on Friday 31 July. August 2026 has 21 weekdays, so those averages are about 5% too low; the station choice is not affected. `part1-markov.ipynb` uses 21.

## Use of AI tools

_To be completed by the group before submission (required by the assignment): describe which tools were used and for what, e.g. help with code and with streamlining the writing._
