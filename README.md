# A Global Open-Source Dataset of Monthly Irrigated and Rainfed Cropped Areas (MIRCA-OS) for the 21st Century

MIRCA-OS is an update of MIRCA2000. Using a library of subnational crop-specific irrigated and rainfed harvested-area statistics combined with global gridded land-cover products, we developed a global gridded (5-arcminute) dataset of irrigated and rainfed cropped areas for 23 crop classes for the years 2000 to 2015.

This repository provides the code used to downscale subnational harvested-area statistics to 5-arcminute grid cells, mosaic the results into global maps, and validate them.

## Repository overview

```text
code/
  Final_downscaling_framework.zip   Command-line downscaling framework (recommended starting point)
  Pre-Processing.ipynb              Grid-cell area, clipping/reprojection, crop calendar extraction
  Downscaling_Functions.ipynb       Functions for the original notebook implementation
  Main_Downscaling_Code.ipynb       Driver for the original notebook implementation
  Mosaicking.ipynb                  Per-unit rasters -> global monthly and annual maps
  Validation-*.ipynb, US-Validation.ipynb,
  Europe validation.ipynb, Brazil_validation-.ipynb
                                    Validation against global and regional datasets
```

Input datasets are not included in this repository. The published MIRCA-OS dataset and its inputs are available on HydroShare (see [Data citation](#data-citation)).

## Downscaling framework (command line)

`code/Final_downscaling_framework.zip` contains a standalone Python implementation of the hierarchical seven-step downscaling algorithm (`mirca_downscale.py`). It is a cleaned-up, reproducible version of the notebook workflow, designed to run on a workstation or an HPC cluster. Unzip it and see its own `README.md` for full details.

**What it does**

- Allocates administrative crop-calendar demands to the global 5-arcminute grid (4320 × 2160, EPSG:4326), in hectares, for 2000, 2005, 2010, 2015 and 2020.
- Allocates irrigated records first, then rainfed records. Within each, crops are ranked by type (perennial, other perennial, fodder, annual, other annual), then by descending growing area.
- Runs four irrigated steps (I1–I4) and three rainfed steps (R5–R7). Monthly irrigated area is capped by the area equipped for irrigation (AEI), and combined monthly area by physical grid-cell area. Cropland extent (CLE) and annual harvested area (AH) are preferential constraints, relaxed in ordered sub-passes when necessary.
- Records unallocated demand and deviations from the reference areas, and can reconcile overlapping administrative units.

**Scope.** This framework is the baseline implementation *before* the selective AEI adjustment and crop-area recovery steps. It does not perform demand-based AEI expansion, calendar shortening or selective recovery, so its output is not identical to the published MIRCA-OS Version 3 product. It has been tested on synthetic inputs and has not been rerun globally on the production data.

**Quick start**

```bash
unzip Final_downscaling_framework.zip && cd MIRCA-OS_pre_AEI_scaling
python -m pip install -r requirements.txt
python mirca_downscale.py selftest
python test_downscaling.py

ROOT=/path/to/MIRCA-OS      # input data (layout described in the framework README)
RUN=/path/to/new_run        # new output directory
python mirca_downscale.py prep  --root "$ROOT" --run "$RUN" --years 2015
for shard in $(seq 0 199); do
    python mirca_downscale.py run --run "$RUN" --year 2015 --shard "$shard" || exit 1
done
python mirca_downscale.py merge  --run "$RUN" --year 2015 --reconcile-overlaps
python mirca_downscale.py report --run "$RUN" --years 2015
```

The 200 shards are independent and can be submitted as scheduler array tasks.

**Outputs** include 12-band monthly irrigated and rainfed GeoTIFFs per crop, annual harvested-area diagnostics, allocation logs, QA reports and a run-level `global_QA_summary.csv`.

## Original notebook workflow

The notebooks document the workflow as it was originally developed. Paths are hard-coded to the authors' machines and need to be edited before use.

### Pre-processing

We used several gridded inputs: the GAEZ annual harvested-area map (HA), area equipped for irrigation (AEI), HYDE cropland extent (CE), a gridded crop calendar, and the area of each grid cell. [Pre-Processing.ipynb](code/Pre-Processing.ipynb):

- generates a 5-arcminute grid-cell area raster in hectares;
- clips and reprojects all inputs to each target area;
- extracts the planting and maturity month of each spatial unit from the gridded crop calendar.

### Downscaling

[Downscaling_Functions.ipynb](code/Downscaling_Functions.ipynb) contains the functions and [Main_Downscaling_Code.ipynb](code/Main_Downscaling_Code.ipynb) runs them. The procedure loads the crop calendar, ranks crops by priority, and runs seven sequential steps: four for irrigated and three for rainfed areas. The highest priority is that the sum of crop-specific irrigated areas in each grid cell does not exceed the AEI. Remaining area is then distributed to keep each cell's irrigated and rainfed areas consistent with CE and HA.

### Mosaicking

Downscaling writes one raster per spatial unit, named by unit code. [Mosaicking.ipynb](code/Mosaicking.ipynb) mosaics these into global maps and converts monthly rasters into annual ones.

### Validation

MIRCA-OS was validated against available global and regional crop-specific irrigated-area datasets:

- Global: [MIRCA2000](code/Validation-Global_MIRCA2000.ipynb) and [GloRice (I)](code/Validation-Global-GlORICE(I).ipynb)
- Regional: [EIM2010 (Europe)](code/Europe%20validation.ipynb)
- National: [MIRAD-CropScape (United States)](code/US-Validation.ipynb) and [GLAD (Brazil)](code/Brazil_validation-.ipynb)

## Contributors

Endalkachew Abebe Kebede

Kevin Ong’are Oluoch

Kyle Frankel Davis

## Contact

Please contact Endalkachew Kebede (endiabe@udel.edu) or Kyle Davis (kfdavis@udel.edu) with any questions.

## Data citation

Kebede, E., K. O. Oluoch, S. Siebert, P. Mehta, S. Hartman, J. Jägermeyr, D. Ray, T. Ali, K. A. Brauman, Q. Deng, W. Xie, K. F. Davis (2024). A global open-source dataset of monthly irrigated and rainfed cropped areas (MIRCA-OS) for the 21st century, HydroShare, https://doi.org/10.4211/hs.60a890eb841c460192c03bb590687145

## Report citation

Kebede, E.A., Oluoch, K.O., Siebert, S. et al. A global open-source dataset of monthly irrigated and rainfed cropped areas (MIRCA-OS) for the 21st century. Sci Data 12, 208 (2025). https://doi.org/10.1038/s41597-024-04313-w
