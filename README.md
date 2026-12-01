# Investigating Regional Electricity Consumption Across Europe: A Spatial Analysis

Replication material for:

> Bellocca, G. P., & Mwenda, K. M. (2026). Investigating Regional Electricity Consumption Across Europe: A Spatial Analysis. *Spatial Economic Analysis*, 1–17. https://doi.org/10.1080/17421772.2026.2713736

Preprint available on [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5289637).

This repository provides the code and input files needed to construct the analytical sample and reproduce the empirical analysis in the paper: spatial statistics, GWR and MGWR models, clustering analysis, tables and figures.

The regional electricity consumption dataset (**EU-REC**) is publicly available on Figshare: [doi:10.6084/m9.figshare.25864429](https://doi.org/10.6084/m9.figshare.25864429).

## Quick start

Run the two notebooks in this order:

1. `create_analytical_sample.ipynb` builds the analytical sample from the input data.
2. `analysis.ipynb` reproduces all the results, tables and figures in the paper.

Figures and maps are saved in the `plots/` folder.

## Repository structure

```text
regional-elc-europe/
│
├── data/
│   ├── ELC_dataset.xlsx            # EU-REC electricity consumption dataset (Figshare)
│   ├── gdp.csv                     # regional GDP per capita
│   ├── real_compensation.csv       # regional real compensation per employee
│   ├── population.csv              # regional population
│   ├── HDD.csv                     # regional Heating Degree Days
│   ├── CDD.csv                     # regional Cooling Degree Days
│   ├── dd.csv                      # HDD and CDD for the United Kingdom and Switzerland
│   ├── NUTS_RG_20M_2021_3035.gpkg  # Eurostat NUTS regional boundaries
│   └── analytical_sample.csv       # output of create_analytical_sample.ipynb
│
├── plots/                          # figures and maps
│
├── create_analytical_sample.ipynb
├── analysis.ipynb
└── README.md
```

## Data

- **Electricity consumption:** `ELC_dataset.xlsx` is the public EU-REC dataset, collected and harmonised from national and European sources. Its Figshare page documents country coverage, sources, territorial granularity, time coverage and data transformations.
- **Covariates:** the socioeconomic and climate variables are not part of EU-REC. They come from the European Commission's Annual Regional Database (ARDECO), as described in the paper, and are provided as separate CSV files.
- **Geometries:** `NUTS_RG_20M_2021_3035.gpkg` contains the Eurostat NUTS boundaries used to build the spatial dataset and the maps.

## Workflow

**1. Dataset construction** (`create_analytical_sample.ipynb`)

The notebook loads the electricity consumption data, the covariates and the NUTS geometries, merges them, applies the sample restrictions described in the paper and saves the 2021–2023 analytical sample as `data/analytical_sample.csv`. It also reports the description and unit of measurement of every variable.

**2. Empirical analysis** (`analysis.ipynb`)

Starting from `data/analytical_sample.csv`, the notebook reproduces the spatial statistics, the GWR and MGWR results, the clustering analysis, and all the tables and figures in the paper.

## Citation

If you use this replication material, please cite the paper:

> Bellocca, G. P., & Mwenda, K. M. (2026). Investigating Regional Electricity Consumption Across Europe: A Spatial Analysis. *Spatial Economic Analysis*, 1–17.  https://doi.org/10.1080/17421772.2026.2713736

If you use the electricity consumption data, please also cite the EU-REC dataset: [doi:10.6084/m9.figshare.25864429](https://doi.org/10.6084/m9.figshare.25864429).
