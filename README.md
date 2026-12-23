# Satellite land-surface temperature vs. air temperature across Australia

A model of the expected difference between ECOSTRESS land-surface
temperature (LST, 70 m) and near-surface air temperature, useful for
flagging anomalous pixels and as a first step towards estimating air
temperature from LST. The project matches ECOSTRESS overpasses (Dec 2018 to
Dec 2026) to 95 Australian weather stations, about 18,000 matched pairs, and
trains a small neural network to predict the LST minus air temperature
difference from solar time, emissivity and season.

LST is a skin temperature, while stations measure air temperature at 2 m,
so the two are not expected to agree. The aim is to understand where and
when the difference is large, not to calibrate LST itself (needing
ground radiometer measurements).

## Workflow
The notebooks are in `notebooks/` and are meant to be run in order, in Google
Colab or locally. Data is not stored in this repo: each notebook saves its
outputs to a data folder (your Google Drive in Colab, `data/` otherwise).

1. `01_station_data.ipynb`: Australian stations from Meteostat, coordinates
   corrected with the BoM station list (stations that moved more than 8 km
   are dropped as mismatches), hourly temperatures (measured values only,
   no model gap-filling).
2. `02_match_ecostress.ipynb`: ECOSTRESS LST from NASA AppEEARS, filtered
   for quality and cloud, matched to station readings within 30 minutes.
3. `03_model.ipynb`: neural network adapted from ECMWF's ML training course.

## Results
- **LST is a poor stand-in for air temperature during the day, and a
  reasonable one at night.** At night the two agree to within about 1 °C on
  average; around midday the ground is typically 10 °C hotter than the air,
  and up to 20 °C, more so in summer.
- **Solar time alone halves the error** of assuming LST = air temperature
  (MSE 61.3 → 29.5 °C²; typical error 7.8 → 5.4 °C), with no overfitting.
- **Season adds a further 18 %** (MSE 24.3 °C², typical error 4.9 °C);
  **emissivity adds only ~2 %**, within run-to-run noise.
- **Ground data catches what quality flags miss:** pixels at 70–100 °C around
  dawn and dusk (likely fire) and pixels far colder than the air (likely
  undetected cloud) passed all ECOSTRESS quality flags with normal reported
  uncertainty.

![Daily cycle of LST minus air temperature with the model fit](figures/daily_cycle.png)

*Test data density (blue) and the solar-time model (red).*

| Data | Model (solar time + season) |
|---|---|
| ![Data by solar time and day of year](figures/season_data.png) | ![Model by solar time and day of year](figures/season_model.png) |

*Mean LST − air temperature by solar time and day of year. The midday
difference is largest in the Australian summer (both edges of the x-axis).
The data are patchy because ECOSTRESS, on the International Space Station,
observes each place at times that drift through the day over ~2 months.*

## Limitations
- A 70 m pixel is not the same surface as the station site (e.g. runways
  next to grass at airports).
- Coastal and island stations can have partly-water pixels (removed with the
  ECOSTRESS water mask; Troughton Island excluded).
- Only 106 of ~685 stations have *measured* hourly temperature in Meteostat.
  The rest are available only with model gap-filling (e.g. ERA5), which was
  excluded so the satellite is compared against measurements, not a model.
- Some pixels with physically implausible LST (above 75 °C at dawn or dusk,
  or far colder than the air) passed all product quality flags with normal
  reported uncertainty. They were removed with physically based limits.
- The train/test split is currently random, so results describe stations
  the model has already seen; a station-based split is the next step.
- ECOSTRESS's drifting overpass time means time of day and season are partly
  entangled in the sampling.
- Period covered: Dec 2018 to Dec 2026.

## Data sources
- ECOSTRESS ECO_L2T_LSTE v002, NASA LP DAAC, doi:10.5067/ECOSTRESS/ECO_L2T_LSTE.002
- Station observations: Meteostat and its data providers (CC BY 4.0)
- Station coordinates: Bureau of Meteorology station list (IDCJMC0014),
  downloaded from bom.gov.au; not redistributed here

## Credits
`03_model.ipynb` is adapted from "Surface Observation Postprocessing with
Machine Learning" by Jesper Dramsch, Matthew Chantry and Fenwick Cooper,
adapted by Bouke Hefting, from ECMWF's ML training materials (Apache-2.0).
Changes: new dataset (ECOSTRESS LST matched to Australian stations), new
target (LST − air temperature), solar time, emissivity and season as
predictors, longer training, and rewritten text and conclusions.

## Author
Hannah Croysdill
