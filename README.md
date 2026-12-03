# Forest carbon from public data: Duke Forest pine stand

A reproducible Python workflow built to estimate carbon stock of existing forest stands using **publicly
available data**: airborne lidar, NAIP imagery, USDA soil surveys and the USFS Forest Inventory and
Analysis (FIA) database, with uncertainty quantified by Monte Carlo simulation.

Applied here to a 14.9 ha planted loblolly pine stand in the Duke Forest (Durham County, NC). This is
**v1.0, a frozen public-data baseline** for a planned follow-up project using terrestrial (handheld)
lidar to estimate carbon with high precision.

**Author:** Nick Werner · **Course:** ENVS 859 · **Date:** December 9th, 2026

## Key results

| | Mg C/ha (95 % CI) | Stand total, Mg C (95 % CI) | Mg CO₂e |
|---|---|---|---|
| **Vegetation + dead wood + litter** | **138.6 (87.9–229.5)** | **2,063 (1,308–3,416)** | **7,564** |
| Live trees, aboveground | 84.1 (41.8–158.0) | | |
| Soil organic carbon, 0–30 cm (reported separately) | 15.5 | 230 | 843 |

![Crown identification](outputs/figures/tree_detection_check.png)

- **One source dominates the uncertainty:** the stand-level offset in the height→DBH relationship explains
  **97.9 %** of the variance in the stand total.
- **Measuring DBH directly would cut the uncertainty about 9-fold**, from ±51 % to ±5.7 %. This is the gap
  terrestrial lidar is meant to close.

![Uncertainty contributions](outputs/figures/uncertainty_contributions.png)

Full results, methods and discussion: [`notebooks/02_carbon_analysis.ipynb`](notebooks/02_carbon_analysis.ipynb).

## Workflow

1. **Lidar processing** (PDAL): crop to the stand, height above ground, 1 m DTM and 0.5 m canopy height model.
2. **Individual tree detection**: variable-window tree tops and watershed crowns.
3. **DBH from height**: a log-log model fitted to FIA loblolly pine in the same ecological section (231I).
4. **Tree carbon**: the USFS National Scale Volume and Biomass (NSVB) equations, via the `nsvb` package.
5. **Correction for trees lidar cannot see**: the FIA crown-class carbon share on height-matched reference plots.
6. **Other pools**: roots, dead wood, litter and understory from FIA reference plots; soil from gSSURGO.
7. **Uncertainty**: Monte Carlo (1,000 runs) plus a one-at-a-time contribution analysis.

## Repository structure

```
├── README.md
├── LICENSE
├── environment.yml              # conda environment (dfcarbon)
├── notebooks/
│   ├── 01_data_prep.ipynb       # lidar → DTM/CHM; NAIP and soil clipped to stand (run once)
│   └── 02_carbon_analysis.ipynb # analysis and results (deliverable)
├── data/
│   ├── aoi/                     # stand boundary (see Data below)
│   ├── raw/                     # downloaded data: lidar, naip, soil, fia (git-ignored)
│   └── processed/               # derived layers (git-ignored)
├── outputs/
│   ├── figures/                 # all figures in the notebook
│   └── tables/                  # result tables (CSV)
└── docs/
    ├── data_log.md              # what was downloaded, from where, when
    └── NAIPMetadata.FGDC        # NAIP scene metadata from EarthExplorer
```

Raw and processed data are not committed. Rebuild them by following the steps below.

## Data

| Dataset | Source | How to get it | Put it in |
|---|---|---|---|
| Stand boundary | Office of the Duke Forest | By request | `data/aoi/` |
| Airborne lidar, 2024, all classes (LAZ) | NC Spatial Data Download, https://sdd.nc.gov | Free NCID login; select tiles covering the stand | `data/raw/lidar/` |
| NAIP 4-band imagery, [year] | USGS EarthExplorer, https://earthexplorer.usgs.gov | Free login; Aerial Imagery → NAIP GeoTIFF | `data/raw/naip/` |
| gSSURGO, North Carolina | USDA NRCS (gSSURGO state databases) | Download the NC geodatabase | `data/raw/soil/` |
| FIA tables, North Carolina | FIA DataMart, https://apps.fs.usda.gov/fia/datamart/datamart.html | CSV: `NC_TREE`, `NC_COND`, `NC_PLOT`, `NC_PLOTGEOM` | `data/raw/fia/` |

**One manual GIS step:** in ArcGIS Pro or QGIS, clip gSSURGO `MUPOLYGON` to the stand, join it to the `Valu1`
table on `MUKEY`, and export the result to `data/processed/soil.gdb` as `soil_stand_valu1`.

Exact collections, tile IDs and download dates are recorded in [`docs/data_log.md`](docs/data_log.md).

## Setup

1. Install [Miniforge](https://github.com/conda-forge/miniforge).
2. Create and activate the environment:

   ```bash
   conda env create -f environment.yml
   conda activate dfcarbon
   python -m ipykernel install --user --name dfcarbon --display-name "Python (dfcarbon)"
   ```

3. In VS Code or Jupyter, select the **Python (dfcarbon)** kernel.

**Windows notes:** use `conda` rather than `mamba` if package extraction fails. The environment uses
`matplotlib-base` (no Qt) and omits JupyterLab to avoid Windows long-path errors.

## Running

1. Download the data (above).
2. Run `notebooks/01_data_prep.ipynb` once (lidar processing takes a few minutes).
3. Run `notebooks/02_carbon_analysis.ipynb`. The Monte Carlo and contribution analysis take about 5–10 minutes.

**To run another stand:** change the **Settings** cell at the top of notebook 02 (boundary file, FIA
species, forest type, ecological section, stand origin, NSVB ecoregion). No other cells need editing.
Mixed-hardwood stands need further changes; see Future work in notebook 02, Section 8.

## Main limitations

- **No field data:** no local calibration or validation; checks are against FIA only.
- **Height-only DBH model:** the main source of uncertainty; crown size could not be used.
- **Leaf-off lidar and tree detection:** possible crown merging and height under-reading, included as assumed ranges.
- **Modeled pools:** dead wood, litter, understory and roots come from FIA models, not stand measurements.
- **Soil:** gSSURGO and FIA disagree almost three-fold, so soil is reported separately and excluded from the interval.

The output of this project was scaled based on these data limitations and the time constraints of the project deadline. It demonstrates a proof of concept, but the most difficult issues encountered revolved around reproducibility adn universality of application to stands. Mixed stands pose the most significant challenge and further development will be necessary to apply this tool to to broader contexts.

The full list of limitations can be viewed in notebook 02, Section 8.

## Key references

- Westfall, J. A., et al. (2024). *A national-scale tree volume, biomass, and carbon modeling system for the
  United States.* Gen. Tech. Rep. WO-104. USDA Forest Service. https://doi.org/10.2737/WO-GTR-104
- Popescu, S. C., & Wynne, R. H. (2004). Seeing the trees in the forest. *Photogrammetric Engineering &
  Remote Sensing*, 70(5), 589–604.
- USDA Forest Service, Forest Inventory and Analysis Program. FIADB 2.0, North Carolina.

The complete reference list is in notebook 02, Section 9.

## AI Usage
This project was completed with the assitance of Claude and VS Code's inline Cowork assistant for code assistance. All decisions and analyses are my own.

## License and data use

Code: see [LICENSE](LICENSE). The Duke Forest stand boundary is obtained through internal Duke University access and is not covered by this license; do not redistribute it without permission. Public datasets
are subject to their providers' terms.