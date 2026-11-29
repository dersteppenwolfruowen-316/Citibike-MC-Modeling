# Citibike-MC-Modeling

ORIE 5530 (Fall 2026) project: Markov chain modeling and simulation of bike availability at three NYC Citi Bike stations during the weekday morning and evening peaks of August 2026.

- **Model I:** a time-homogeneous Markov chain for station inventory, driven by empirical 10-minute net flows.
- **Model II:** an augmented Markov chain that generates individual trips and tracks bikes in transit to the station.

## Repository structure

| File | Purpose |
|---|---|
| `warm-up.ipynb` | Data cleaning and warm-up questions; saves `trips_clean_202608.parquet` |
| `station-selection.ipynb` | Selection of the three study stations |
| `stochastic-mobility-modeling.ipynb` | **Main notebook**: peak-window selection, Model I (Part I and Part II), Model II (Part I and Part II) |

## Requirements

Python 3.13 with the packages below; the versions are those used for the reported results.

| Package | Version |
|---|---|
| numpy | 2.1.3 |
| pandas | 2.2.3 |
| scipy | 1.15.3 |
| matplotlib | 3.10.0 |
| pyarrow | 23.0.0 |
| jupyter | any recent version |

```bash
pip install numpy==2.1.3 pandas==2.2.3 scipy==1.15.3 matplotlib==3.10.0 pyarrow==23.0.0 jupyter
```

## Data

The data are not included in this repository (see `.gitignore`).

1. Download `202608-citibike-tripdata.zip` (NYC archive, not the `JC-` file) from https://s3.amazonaws.com/tripdata/index.html.
2. Unzip it into the repository root, so the CSV files are in `202608-citibike-tripdata/`.

## How to reproduce

1. Run `warm-up.ipynb` with `SAVE_CLEAN = True` (last cell). This writes `trips_clean_202608.parquet` to the repository root.
2. (Optional) Run `station-selection.ipynb`.
3. Run `stochastic-mobility-modeling.ipynb` from top to bottom. It produces all figures and tables in the report. The full run takes about one minute.

## Settings and random seeds

| Setting | Value |
|---|---|
| Data | August 2026, weekdays only (21 days) |
| Stations (ID, capacity) | A: 9 Ave & W 33 St (6492.08, 94); B: W 43 St & 10 Ave (6756.01, 117); C: Central Park S & 6 Ave (6876.04, 73) |
| Peak windows | Morning 08:10–09:10, Evening 16:50–17:50 |
| Time step / horizon | 10 minutes / 6 transitions |
| Initial inventory | ⌊C/2⌋ (A 47, B 58, C 36) |
| Cost | 1 per 10-minute interval in which the station is empty or full |
| Simulation runs | 10,000 per station-period |
| Random seed | 5530 (Model I and Model II) |
| Optimal-inventory tolerance | 0.01 expected unavailable intervals (`TOL_J`) |
| Model II: minimum sample size | 30 trips per conditional distribution (`N_MIN`) |
| Model II: duration scaling | α ∈ {0.75, 1.0, 1.25} |
| Model II: lookback for initial in-transit bikes | 240 minutes |
| Model II: maximum lag | 24 intervals |
| Window-selection weights | 0.40 intensity, 0.25 imbalance, 0.15 consistency, 0.20 homogeneity |
| Trip cleaning | Remove rides with negative duration, rides longer than 180 minutes, unparseable times and duplicate `ride_id`s |

## AI use

The research questions, overall approach and mathematical models (including all definitions and assumptions) were developed by the group. Generative AI was used only to assist with coding, with identifying popular stations that differ in their usage patterns, and with editing the report text. All results and conclusions were reviewed and verified by the group.
