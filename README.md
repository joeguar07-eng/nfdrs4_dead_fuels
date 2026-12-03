# NFDRS4 dead fuel moisture: forecasts, spin-up and validation

Scripts for the Smoke Planner dead fuel moisture work: 1-h, 10-h, 100-h and 1000-h dead fuel
moisture from NFDRS4, driven by RRFS 3 km forecasts (CONUS) and UW 4 km WRF forecasts (Pacific
Northwest), with spin-up and initialization tests and comparisons against Washington RAWS weather.

The model is the Nelson dead fuel moisture model in the USFS Fire Lab
[NFDRS4](https://github.com/firelab/NFDRS4) library (commit `c6368b0`), called through its SWIG
Python module. Each hour it moves each stick from its previous moisture toward the equilibrium
moisture content set by the current temperature and humidity (or toward saturation during rain),
with a 60% ceiling. There is no reset; only the starting value at the beginning of a run is preset.

The 1981-2025 ERA5-driven historical run (0.25 deg, 13,213 CONUS land cells) lives on aura under
`~/smoke-planner/fuels/scripts/dead_fuels/` and is not included here.

## Layout

```
hercules/                           run on Hercules (forecast data lives there)
  build_nfdrs4.sh                   build the optimized NFDRS4 Python module
  rrfs/
    rrfs_extract_3km.py             one RRFS run's GRIB2 -> hourly T, RH, solar, rain, snow on the 3 km grid
    rrfs_extract_3km_all.sbatch     convert every stored RRFS run (20 at a time)
    clim_init_3km.py                starting values: 1991-2025 climatology interpolated to the 3 km grid
    rrfs_fuel_forecast.py           fuel moisture on the 3 km grid: start, carry forward daily, 84-h forecasts
    rrfs_fuel_forecast.sbatch       full run (all stored days)
    rrfs_fuel_check.py              maps and point time series vs climatology
  uw_forecast_point.py              one UW point: ~2-week spin-up from stored runs + newest forecast
  uw_era5_spinup_point.py           same, with a long ERA5 (ARCO) spin-up, compared with UW-only
  uw_forecast_skill.py              forecast vs "what happened" and vs persistence, days 1-3
  uw_extract_stations.py            UW 4 km T/RH (2010-2020 archive) at Washington RAWS locations
aura/
  spinup/base_case_2015.py          cold start Oct 2015 vs the continuous run, 12 months
  spinup/spinup_compare_2015.py     cold start vs 1-year spin-up vs continuous run
  spinup/clim_init_test.py          30% start vs climatology start, 7 points, 4 start dates, 1992-2024
  spinup/clim_spread_map.py         CONUS map of typical start error, climatology vs 30% start
  spinup/build_climatology.py       daily climatology file (1991-2025, +/-15 days, 00 UTC) for initialization
  raws/get_wa_stations.py           WA RAWS locations from the FEMS API
  raws/raws_compare.py              NFDRS4 on station weather vs the ERA5 run, 2001-2022
  raws/raws_uw_compare.py           station vs ERA5 vs UW 4 km (T/RH and hybrid fuel moisture), 2011-2020
  raws/raws_elev_adjust*.py         ERA5 adjusted to station elevation (two variants)
tools/
  nfdrs4_check.py                   confirms two NFDRS4 builds give identical results
```

## Folders on the servers

**aura**
- Scripts: `~/smoke-planner/fuels/scripts/dead_fuels/{spinup,raws,tools}/`
- Results: `~/smoke-planner/fuels/outputs/dead_fuels/`
- Data: `/storage/jg7024/` (ERA5 inputs and run), `~/raws_wa/` (station data)

**Hercules** (`/work2/noaa/firewxtool/joeguar/dead_fuels/`)
- `scripts/` holds all Hercules scripts. The RRFS scripts must sit together, because they import `clim_init_3km`.
- `data/` holds the climatology file, `rrfs_grid_3km.nc`, `rrfs_3km/` (converted RRFS runs) and `init/`.
- `outputs/` holds `rrfs_fuel_3km/` (fuel moisture runs and `check/` plots), `uw_point/`, `forecast_skill/` and `raws_uw/`.

## Setup

**aura:** miniconda Python (`~/miniconda3/bin/python`), NFDRS4 built at `~/NFDRS4/swig_O3`.

**Hercules:** conda env `/work2/noaa/firewxtool/joeguar/envs/akdl` (needs xarray, pandas, numpy,
netCDF4, eccodes, zarr, gcsfs, dask, matplotlib), NFDRS4 built at
`/work2/noaa/firewxtool/joeguar/NFDRS4/swig_O3`:

```bash
bash hercules/build_nfdrs4.sh
PY=/work2/noaa/firewxtool/joeguar/envs/akdl/bin/python
$PY tools/nfdrs4_check.py /work2/noaa/firewxtool/joeguar/NFDRS4/swig_O3
```

The check should print `1h 0.1477754616, 10h 0.1013532133, 100h 0.1384828077, 1000h 0.2550984430`,
identical to the aura build. Single-point tests run fine on a login node. Full-domain runs go
through `sbatch`.

## Data

| Data | Location | Notes |
|---|---|---|
| RRFS forecasts | Hercules `/work2/noaa/firewxtool/smoke_planner/RRFS/forecast/<YYYYMMDD00>/grib2/` | `rrfs.t00z.2dfld.3km.fXXX.conus.grib2`, daily 00Z, forecast hours 10-84 stored, 1059 x 1799 grid. Uses `2t`, `2r`, `avg_sdswrf` (hourly mean), `tp` (1-h accumulation), `snowc`, `sde`, `lsm`, `orog`. The netCDF copies have no precip, so GRIB2 is used |
| UW 4 km WRF forecasts | Hercules `/work2/noaa/firewxtool/smoke_planner/UW_4km_WRF/forecast_dev/netcdf/<YYYYMMDD00>/hourly/` | Per-point files with TEMP2 (K), RH2 (%), DSWR (W m-2, mislabeled "m s-1"), RAINR (mm in last hour). Daily 00Z runs, forecast hours 11-84. Only ~13 days kept |
| UW 4 km archive | Hercules `.../UW_4km_WRF/hourly_time_series/<year>/` | 2010-2020, TEMP2 and RH2 only (no solar or hourly rain) |
| UW grid lat/lon | Hercules `/home/chiodi/smoke_planner/UW_4km_WRF/forecast_dev/wrf.latlon.nc` | 405 x 282, Pacific Northwest; 1-based i = west-east, j = south-north |
| ERA5 (spin-up) | `gs://gcp-public-data-arco-era5/ar/full_37-1h-0p25deg-chunk-1.zarr-v3` | Final ERA5 to ~6 months ago, ERA5T to ~1 week ago |
| ERA5 inputs and run | aura `/storage/jg7024/time_series_deadfuel/`, `/storage/jg7024/dead_fuels_nfdrs4_rain0254/` | 0.25 deg, 13,213 land cells, 1981-2025 |
| Fuel moisture climatology | aura `~/smoke-planner/fuels/outputs/dead_fuels/clim_init_test/`, Hercules `dead_fuels/data/` | `dead_fuel_climatology_1991_2025.nc`: 366 days x 0.25 deg grid, fraction, 00 UTC, +/-15-day mean (index 59 = Feb 29) |
| RAWS weather | aura `~/raws_wa/WA/*.fw21` (from Andy, `RAWSfw21-WA-V1-20230224.zip`) | 39 WA stations, hourly 2000-2022, weather only. Flags: 0 real, 1 gap-filled, 2 suspicious but kept |

All runs set hourly rain below 0.254 mm (0.01 in, trace) to zero, as in the historical run.

## Running

```bash
# aura
~/miniconda3/bin/python spinup/clim_init_test.py
~/miniconda3/bin/python spinup/clim_spread_map.py
~/miniconda3/bin/python spinup/build_climatology.py        # then copy the .nc to Hercules dead_fuels/data/
~/miniconda3/bin/python raws/raws_compare.py
~/miniconda3/bin/python raws/raws_uw_compare.py             # needs the UW extract in ~/raws_wa/uw/

# Hercules, RRFS 3 km (from dead_fuels/scripts/)
$PY rrfs_extract_3km.py 2026112400                          # test one run; also saves the 3 km grid
sbatch rrfs_extract_3km_all.sbatch                          # all stored runs
$PY clim_init_3km.py 20260914                               # optional: write starting values for a date
$PY rrfs_fuel_forecast.py --stride 200 --ncycles 3 --workers 8   # quick test (1 in 200 points)
sbatch rrfs_fuel_forecast.sbatch                            # full run
$PY rrfs_fuel_check.py                                      # maps and point series

# Hercules, UW 4 km
$PY uw_forecast_point.py 100 100                            # Oregon coast
$PY uw_era5_spinup_point.py 158 106                         # Bend, OR, 3-month ERA5 spin-up
$PY uw_forecast_skill.py 100,100 158,106
$PY uw_extract_stations.py
```

Hercules and aura can't reach each other directly, so copy files through a laptop
(aura via the jump host: `scp -J jg7024@haze.airfire.org jg7024@128.208.123.108:...`;
Hercules: `joeguar@hercules-login.hpc.msstate.edu`).

## How the RRFS 3 km run works

1. **Inputs:** each RRFS run's GRIB2 files give hourly temperature, RH, hourly-mean solar and 1-h
   rain on the native 3 km grid (~1.2 million land points).
2. **Start (first day only):** every land point starts at the 1991-2025 usual value for that date,
   bilinearly interpolated from the 0.25 deg climatology. Ocean cells are filled from neighboring
   land first. Points outside the ERA5 domain (25-50 N, 125-66 W; parts of Canada and Mexico) take
   the nearest edge value and are flagged.
3. **Carry forward:** the first 24 hours of each run (forecast hours 10-33) move the sticks to the
   start of the next day's run. A missing day is filled from the previous run's later hours.
4. **Forecast:** an exact copy of each stick (NFDRS4's assignment operator, full internal moisture
   profile) runs on to hour 84, so the forecast never changes the carried-forward state. Updates
   use NFDRS4's elapsed-time `update(et, ...)`, which gives results identical to the date version.
5. **Output:** `fuel_3km.<cycle>.nc`, hourly moisture (%) for each size at every land point.

Runtime on one Hercules node (76 workers): ~95 s per day carried forward, ~4.3 min per day with a
full 84-h forecast.

## Findings

**Spin-up** (`spinup_compare_2015.py`, Bend, OR, Oct 2015). A cold start (default 30%) needs
under a day (1-h), 2 days (10-h), 9 days (100-h) and 89 days (1000-h) to match the long-running
result. A 1-year spin-up is identical to the run spun up since 1981.

**Climatology start** (`clim_init_test.py`, 7 points, Jan 1/Apr 1/Jul 1/Oct 1 starts, 1992-2024,
120-day runs vs the continuous ERA5 run; climatology leaves out the test year). Starting from the
1991-2025 usual value instead of 30% cuts the first-hour error by ~80% (1000-h 10.4 -> 2.2 pts,
100-h 13.0 -> 2.7) and halves the time to stay within 1 pt (1000-h median 30 -> 15 days, 90th
percentile 73 -> 47; 100-h 5 -> 2 days). 1-h and 10-h converge within a day either way. The
largest gains are in dry places (Phoenix, Bend, Colorado, Kansas). The climatology start was worse
than 30% in 14% of runs (unusual years), but its worst case (20 pts) beat the 30% worst case (25).
Across all CONUS land cells (`clim_spread_map.py`) the typical start error is ~2 pts vs ~10.

**RRFS 3 km run** (Sep 14 - Dec 1, 2026, 78 runs). The fuels respond to individual rain events and
dry at the expected rates, and each site follows its actual fall weather. Phoenix 1000-h ended
~5 pts above climatology after a very wet fall (October ~2x normal, plus the Halloween storm).
Bend stayed below climatology during the central Oregon drought. Central PA was wet after the
October rains, then dried below climatology through November. On Dec 1, 1000-h was wetter than
usual across the West/Southwest and drier in the Pacific Northwest and East. CONUS mean difference
was +0.4 pts, with most points within +/-8.

**UW forecast spin-up** (`uw_era5_spinup_point.py`). ~2 weeks of stored UW runs are enough for 1-h,
10-h and 100-h. For 1000-h the UW-only start was ~9-10 pts too wet at Bend (~1 pt on the Oregon
coast). A 3-month ERA5 spin-up fixes this.

**UW forecast skill** (`uw_forecast_skill.py`, 2 points, ~11 forecasts each, Nov 2026). Forecasts
beat persistence on days 2 and 3 for all sizes. Day-2 MAE: 1-h coast 5.6 vs persistence 11.9,
Bend 3.9 vs 9.4; 10-h coast 2.9 vs 10.6, Bend 1.6 vs 5.8. Verified against the model's own later
runs, not observations.

**RAWS vs ERA5** (`raws_compare.py`, 38 WA stations, 2001-2022, full year). Same model on station
weather vs ERA5 weather, on days with >= 90% usable station hours. Usable means flags 0 or 2:
requiring flag 0 removed nearly all summer days, because flag 2 is common in summer. With the fix,
54-74% of days are kept in every month.

| | 1-h | 10-h | 100-h | 1000-h |
|---|---|---|---|---|
| Mean bias | under 1 pt | under 1 pt | under 1 pt | under 1 pt |
| MAE (pts) | 5.7 | 4.1 | 2.7 | 3.0 |
| r | 0.73 | 0.83 | 0.88 | 0.90 |

ERA5 runs slightly drier west of the Cascades and wetter east. ERA5 weather vs stations: RH
-1.8 pts, solar +12 W/m2, rain x1.22. The average daily cycle matches in timing (1-h wettest
~5 am, driest ~5-6 pm local) and range; ERA5 1-h is ~1-1.5 pts drier overnight.

**UW 4 km vs ERA5 at stations** (`raws_uw_compare.py`, 2011-2020). UW 4 km was not better than
ERA5: RH MAE 11.7 vs 9.2. The hybrid run (UW T/RH + ERA5 solar/rain) was slightly worse than
ERA5. This is likely because a reanalysis assimilates observations and a forecast does not.

**Elevation adjustment** (`raws_elev_adjust*.py`). Adjusting ERA5 to station elevation
(constant moisture, or a 2 C/km dewpoint lapse) made fuel moisture worse (1000-h MAE 3.0 -> 3.6
and 4.0). Plain ERA5's bias is only weakly tied to elevation (1000-h r = 0.21).

## Known limitations

- No snow handling. NFDRS4's full calculator substitutes 0 C, 99.9% RH, no sun and no rain on
  snow-covered days; that option is not used. Above ~2,000 m the trace-rain filter also removes
  real light snow.
- 25 km ERA5 cells smooth terrain and coastal humidity; site-level values can be off by several pts.
- The RRFS climatology start comes from ERA5 while the weather comes from RRFS, so real start
  errors may be somewhat larger than in the ERA5-only test.
- Canada/Mexico 3 km points use edge climatology values on the first day.
- The RRFS run keeps the stick state in memory during one job. Daily operation needs the state
  saved to disk between days.

## Next steps

- Save the stick state each day and run the RRFS forecast as a daily job.
- Verify RRFS-driven fuel moisture against RAWS-driven runs and measured 10-h fuel sticks.
- Snow handling.
- Daily burn-period metrics from the 1991-2025 run.
