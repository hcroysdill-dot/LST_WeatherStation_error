# Satellite land-surface temperature vs. air temperature across Australia

This is a model of the expected LST − air temperature difference, 
useful for flagging anomalous pixels and as a first step towards estimating 
air temperature from LST This project. 
This model matches ECOSTRESS overpasses to ~[N] Australian weather stations and trains
a small neural network to predict the LST minus air temperature difference
from solar time and ............. <other features I can test>.

LST is a skin temperature, while stations measure air temperature at 2 m,
so the two are not expected to agree. The aim is to understand where and
when the difference is large, not to calibrate LST itself (needing
ground radiometer measurements).

## Workflow
1. `01_station_data.ipynb`: Australian stations from Meteostat, coordinates
   corrected with the BoM station list (stations that moved more than 8 km
   are dropped as mismatches), hourly temperatures (measured values only,
   no model gap-filling).
2. `02_match_ecostress.ipynb`: ECOSTRESS LST from NASA AppEEARS, filtered
   for quality and cloud, matched to station readings within 30 minutes.
3. `03_model.ipynb`: neural network adapted from ECMWF's ML training course.

## Results
[One figure and 2-3 sentences, added later]

## Limitations
- A 70 m pixel is not the same surface as the station site (e.g. runways
  next to grass at airports).
- Coastal and island stations can have partly-water pixels.
- [Period covered: Dec 2025 - Dec 2026]

## Data sources
- ECOSTRESS ECO_L2T_LSTE v002, NASA LP DAAC, doi:10.5067/ECOSTRESS/ECO_L2T_LSTE.002
- Station observations: Meteostat and its data providers (CC BY 4.0)
- Station coordinates: Bureau of Meteorology station list (IDCJMC0014),
  downloaded from bom.gov.au; not redistributed here

## Credits
`03_model.ipynb` is adapted from "Surface Observation Postprocessing with
Machine Learning" by Jesper Dramsch, Matthew Chantry and Fenwick Cooper,
adapted by Bouke Hefting, from ECMWF's ML training materials (Apache-2.0).
Changes: [new dataset and target, station-based train/test split, ...]

## Author
Hannah Croysdill
