# NFDRS4 dead fuel moisture: forecasts and RAWS validation

Scripts for the Smoke Planner dead fuel moisture work: forecasting 1-h, 10-h, 100-h and 1000-h
dead fuel moisture with NFDRS4 driven by the UW 4 km WRF forecasts, spin-up tests, and comparisons
with Washington RAWS station weather.

The model is the Nelson dead fuel moisture model in the USFS Fire Lab
[NFDRS4](https://github.com/firelab/NFDRS4) library (commit `c6368b0`), called through its SWIG
Python module. Each hour it moves each stick from its previous moisture toward the equilibrium
moisture content set by the current temperature and humidity (or toward saturation during rain),
with a 60% ceiling. There is no reset; only the initial value at the start of a run is preset.

The 1981-2025 ERA5-driven historical run itself (data extraction, reshaping, continuous run) lives
on aura under `~/smoke-planner/fuels/scripts/dead_fuels/` and is not included here.

## Layout

```
hercules/                         run on Hercules (UW forecast data lives there)
  build_nfdrs4.sh                 build the optimized NFDRS4 Python module
  uw_forecast_point.py            one UW point: ~2-week spin-up from stored runs + newest forecast
  uw_era5_spinup_point.py         same, with a long ERA5 (ARCO) spin-up, compared with UW-only
  uw_forecast_skill.py            forecast vs "what happened" and vs persistence, days 1-3
  uw_extract_stations.py          UW 4 km T/RH (2010-2020 archive) at Washington RAWS locations
aura/
  spinup/base_case_2015.py        cold start Oct 2015 vs the continuous run, 12 months
  spinup/spinup_compare_2015.py   cold start vs 1-year spin-up vs continuous run
  raws/get_wa_stations.py         WA RAWS locations from the FEMS API
  raws/raws_compare.py            NFDRS4 on station weather vs the ERA5 run, 2001-2022
  raws/raws_uw_compare.py         station vs ERA5 vs UW 4 km (T/RH and hybrid fuel moisture), 2011-2020
tools/
  nfdrs4_check.py                 confirms two NFDRS4 builds give identical results
```

Paths are hard-coded for aura (`/storage/jg7024`, `~/NFDRS4/swig_O3`) and Hercules
(`/work2/noaa/firewxtool/joeguar`); edit the constants at the top of each script to run elsewhere.

## Setup

**aura:** miniconda Python (`~/miniconda3/bin/python`), NFDRS4 built at `~/NFDRS4/swig_O3`.

**Hercules:** conda env `/work2/noaa/firewxtool/joeguar/envs/akdl` (needs xarray, pandas, numpy,
netCDF4, zarr, gcsfs, dask, matplotlib), then

```bash
bash hercules/build_nfdrs4.sh
PY=/work2/noaa/firewxtool/joeguar/envs/akdl/bin/python
$PY tools/nfdrs4_check.py /work2/noaa/firewxtool/joeguar/NFDRS4/swig_O3
```

The check should print `1h 0.1477754616, 10h 0.1013532133, 100h 0.1384828077, 1000h 0.2550984430`,
identical to the aura build.

Single-point tests run fine on a login node. Full-domain runs should go through `sbatch`.

## Data

| Data | Location | Notes |
|---|---|---|
| UW 4 km WRF forecasts | Hercules `/work2/noaa/firewxtool/smoke_planner/UW_4km_WRF/forecast_dev/netcdf/<YYYYMMDD00>/hourly/` | Per-point files with TEMP2 (K), RH2 (%), DSWR (W m-2, mislabeled "m s-1"), RAINR (mm in last hour). Daily 00Z runs, forecast hours 11-84. Only ~13 days kept |
| UW 4 km archive | Hercules `.../UW_4km_WRF/hourly_time_series/<year>/` | 2010-2020, TEMP2 and RH2 only (no solar or hourly rain) |
| UW grid lat/lon | Hercules `/home/chiodi/smoke_planner/UW_4km_WRF/forecast_dev/wrf.latlon.nc` | 405 x 282, Pacific Northwest; 1-based i = west-east, j = south-north |
| ERA5 (spin-up) | `gs://gcp-public-data-arco-era5/ar/full_37-1h-0p25deg-chunk-1.zarr-v3` | Final ERA5 to ~6 months ago, ERA5T to ~1 week ago |
| ERA5 inputs and run | aura `/storage/jg7024/time_series_deadfuel/`, `/storage/jg7024/dead_fuels_nfdrs4_rain0254/` | 0.25 deg, 13,213 land cells, 1981-2025 |
| RAWS weather | aura `~/raws_wa/WA/*.fw21` (from Andy, `RAWSfw21-WA-V1-20230224.zip`) | 39 WA stations, hourly 2000-2022, weather only. Flags: 0 real, 1 gap-filled, 2 suspicious |

All runs set hourly rain below 0.254 mm (0.01 in, trace) to zero, as in the historical run.

## Running

```bash
# Hercules
$PY hercules/uw_forecast_point.py 100 100                 # Oregon coast
$PY hercules/uw_era5_spinup_point.py 158 106              # Bend, OR, 3-month ERA5 spin-up
$PY hercules/uw_era5_spinup_point.py 158 106 2025-11-05   # 1-year spin-up
$PY hercules/uw_forecast_skill.py 100,100 158,106
$PY hercules/uw_extract_stations.py                       # needs wa_stations.csv in raws_uw/

# aura
~/miniconda3/bin/python aura/spinup/spinup_compare_2015.py
~/miniconda3/bin/python aura/raws/get_wa_stations.py
~/miniconda3/bin/python aura/raws/raws_compare.py
~/miniconda3/bin/python aura/raws/raws_uw_compare.py      # needs the UW extract copied to ~/raws_wa/uw/
```

Hercules and aura can't reach each other directly; copy files through a laptop
(aura via the `haze.airfire.org` jump host: `scp -J jg7024@haze.airfire.org ...`).

## Findings so far

**Spin-up** (`spinup_compare_2015.py`, Bend, OR, Oct 2015). A cold start (default ~30%) needs
under a day (1-h), 2 days (10-h), 9 days (100-h) and 89 days (1000-h) to match the long-running
result. A 1-year spin-up is identical to the run spun up since 1981 (0.00 pts difference).
Convergence time grows about tenfold per size class; wet events speed it up.

**Forecast spin-up** (`uw_era5_spinup_point.py`). The ~2 weeks of stored UW runs are enough for
1-h, 10-h and 100-h. For 1000-h, the UW-only start was about 9-10 pts too wet at Bend (about 1 pt
on the Oregon coast, where the real value happens to be near the 30% default). A 3-month ERA5
spin-up fixes this; 1 year is the safe choice.

**Forecast skill** (`uw_forecast_skill.py`, 2 points, ~11 forecasts each, Nov 2026). Forecasts
beat persistence on days 2 and 3 for all sizes. Day-2 mean absolute error for 1-h was 4-6 pts and
for 10-h 2-3 pts, about half of persistence's. Verified against the UW model's own next-day runs,
not observations, so this is a first look.

**RAWS vs ERA5** (`raws_compare.py`, 38 WA stations, 2001-2022). Same model on station weather vs
ERA5 weather. Mean bias under 1 pt for all sizes (r = 0.60 for 1-h up to 0.84 for 1000-h), but
individual stations range from about -6 to +9 pts. ERA5 runs drier west of the Cascades and
wetter east of them and at high sites. ERA5 air is about 5 pts drier in RH and sunnier, but rains
~30% more; the errors partly cancel. Station elevation above the ERA5 cell explains part of the
1000-h spread (+3.4 pts per 1,000 m, r = 0.35) but not the 1-h errors.

**Not yet done:** `raws_uw_compare.py` results; checking the daily-cycle plot from `raws_compare.py`;
comparison with measured 10-h fuel sticks (the only check against real fuel moisture).

## Known limitations

- No snow-cover handling in the runs. NFDRS4's full calculator substitutes 0 C, 99.9% RH, no sun
  and no rain on snow-covered days; that option is not used here.
- Above ~2,000 m the trace-rain filter also removes real light snow, lowering day-to-day agreement
  with gridMET outside summer.
- 25 km ERA5 cells smooth terrain and coastal humidity; site-level values can be off by several pts.
- The UW forecasts cover the Pacific Northwest only (RRFS would cover CONUS).
