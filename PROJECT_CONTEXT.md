# Project Context: Formula 1 World Championship Analysis

## Folder Structure

```text
DEV mini/
├── .venv/                  # Python 3.11.9 virtual environment (includes f1-analysis kernelspec)
├── data/
│   ├── raw/                # 14 raw CSV files from Kaggle (rohanrao/formula-1-world-championship-1950-2020, version 24)
│   └── processed/          # Empty; reserved for cleaned/processed outputs
├── figures/                # Empty; reserved for saved visualizations
├── notebooks/
│   └── f1_analysis.ipynb   # Empty starter notebook configured with kernel "Python (f1-analysis)" and verified imports
├── PROJECT_CONTEXT.md      # This setup summary and dataset inventory
├── README.md               # Project overview
└── requirements.txt        # Pinned package versions from pip freeze
```

## Environment Activation

Python version: `3.11.9`

- **Windows PowerShell:**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```
- **Windows Command Prompt (`cmd.exe`):**
  ```cmd
  .venv\Scripts\activate.bat
  ```
- **Launch Jupyter with the project kernel:**
  ```powershell
  .\.venv\Scripts\jupyter.exe notebook notebooks\f1_analysis.ipynb
  ```
- **Optional (if using a global Jupyter outside `.venv`):**
  ```powershell
  .\.venv\Scripts\python.exe -m ipykernel install --user --name f1-analysis --display-name "Python (f1-analysis)"
  ```

Installed key packages (exact versions in `requirements.txt`):
`pandas==3.1.2`, `numpy==2.4.6`, `matplotlib==3.11.2`, `seaborn==0.13.2`, `scikit-learn==1.9.1`, `shap==0.51.0`, `scipy==1.17.1`, `jupyter==1.1.1`, `ipykernel==7.4.0`, `kagglehub==1.0.3`.

## Raw CSV Dataset Inventory (`data/raw/`)

Source: `rohanrao/formula-1-world-championship-1950-2020` (version 24, downloaded via `kagglehub`).
All files use `\N` to represent missing values (load with `pd.read_csv(..., na_values=[r"\N"])`).

| File | Rows | Columns | `\N` Counts per Column (non-zero only) |
| --- | ---: | --- | --- |
| `circuits.csv` | 77 | `circuitId`, `circuitRef`, `name`, `location`, `country`, `lat`, `lng`, `alt`, `url` | None (all 0) |
| `constructor_results.csv` | 12,625 | `constructorResultsId`, `raceId`, `constructorId`, `points`, `status` | `status`: 12,608 |
| `constructor_standings.csv` | 13,391 | `constructorStandingsId`, `raceId`, `constructorId`, `points`, `position`, `positionText`, `wins` | None (all 0) |
| `constructors.csv` | 212 | `constructorId`, `constructorRef`, `name`, `nationality`, `url` | None (all 0) |
| `driver_standings.csv` | 34,863 | `driverStandingsId`, `raceId`, `driverId`, `points`, `position`, `positionText`, `wins` | None (all 0) |
| `drivers.csv` | 861 | `driverId`, `driverRef`, `number`, `code`, `forename`, `surname`, `dob`, `nationality`, `url` | `number`: 802, `code`: 757 |
| `lap_times.csv` | 589,081 | `raceId`, `driverId`, `lap`, `position`, `time`, `milliseconds` | None (all 0) |
| `pit_stops.csv` | 11,371 | `raceId`, `driverId`, `stop`, `lap`, `time`, `duration`, `milliseconds` | None (all 0) |
| `qualifying.csv` | 10,494 | `qualifyId`, `raceId`, `driverId`, `constructorId`, `number`, `position`, `q1`, `q2`, `q3` | `q1`: 156, `q2`: 4,625 (plus 22 empty strings `""`), `q3`: 6,819 (plus 46 empty strings `""`) |
| `races.csv` | 1,125 | `raceId`, `year`, `round`, `circuitId`, `name`, `date`, `time`, `url`, `fp1_date`, `fp1_time`, `fp2_date`, `fp2_time`, `fp3_date`, `fp3_time`, `quali_date`, `quali_time`, `sprint_date`, `sprint_time` | `time`: 731, `fp1_date`: 1,035, `fp1_time`: 1,057, `fp2_date`: 1,035, `fp2_time`: 1,057, `fp3_date`: 1,053, `fp3_time`: 1,072, `quali_date`: 1,035, `quali_time`: 1,057, `sprint_date`: 1,107, `sprint_time`: 1,110 |
| `results.csv` | 26,759 | `resultId`, `raceId`, `driverId`, `constructorId`, `number`, `grid`, `position`, `positionText`, `positionOrder`, `points`, `laps`, `time`, `milliseconds`, `fastestLap`, `rank`, `fastestLapTime`, `fastestLapSpeed`, `statusId` | `number`: 6, `position`: 10,953, `time`: 19,079, `milliseconds`: 19,079, `fastestLap`: 18,507, `rank`: 18,249, `fastestLapTime`: 18,507, `fastestLapSpeed`: 18,507 |
| `seasons.csv` | 75 | `year`, `url` | None (all 0) |
| `sprint_results.csv` | 360 | `resultId`, `raceId`, `driverId`, `constructorId`, `number`, `grid`, `position`, `positionText`, `positionOrder`, `points`, `laps`, `time`, `milliseconds`, `fastestLap`, `fastestLapTime`, `statusId` | `position`: 15, `time`: 20, `milliseconds`: 20, `fastestLap`: 9, `fastestLapTime`: 9 |
| `status.csv` | 139 | `statusId`, `status` | None (all 0) |

## Problems Found & Notes

1. **Empty strings alongside `\N` in `qualifying.csv`:** In addition to literal `\N` markers, `qualifying.csv` contains 22 empty strings (`""`) in `q2` and 46 empty strings (`""`) in `q3`. Loading with `pd.read_csv(..., na_values=[r"\N"])` treats both `\N` and empty strings as `NaN` (giving 4,647 missing in `q2` and 6,865 missing in `q3`).
2. **Jupyter kernelspec scope:** The `f1-analysis` kernelspec was registered with `--sys-prefix` inside `.venv\share\jupyter\kernels\f1-analysis` rather than `--user` in `%APPDATA%\jupyter` because user-home writes were blocked in the setup sandbox. Launching Jupyter from `.venv` (or selecting `.venv` in VS Code) resolves `f1-analysis` automatically; global Jupyter installs outside `.venv` require running the `--user` `ipykernel install` command above.

Setup complete. Analysis not started.
