# Pymdu_Lyon — urban microclimate pipeline for a Lyon case study

This repository is an adaptation of **[PyMDU](https://github.com/rupeelab17/pymdu)** (Python Urban Data Model) for a
microscale case study in **Lyon, France**. It builds every input of the urban microclimate chain (buildings,
land cover, terrain, trees, sky view factor, weather) and runs SOLWEIG, URock and UTCI, as part of research on
iterative two-way coupling between urban microclimate (UCM) and building energy (BEM) models and on indoor/outdoor
thermal comfort.

## Study area

| | |
|---|---|
| Bounding box (lon/lat, WGS84) | `[4.803815, 45.763751, 4.807109, 45.766041]` |
| Working CRS | EPSG:2154 (Lambert-93) |
| Weather | Lyon-Bron TMYx 2004–2018 (`FRA_AR_Lyon-Bron.AP.074800_TMYx.2004-2018.txt`) |
| Representative summer day | day 181 (30 June) |

## Pipeline

The steps follow the notebook **`Demo_PyMDU_Atelier.ipynb`**:

| # | Step | Output |
|---|---|---|
| 1 | Building extraction (IGN BD TOPO: footprints and heights) | buildings layer |
| 2 | Land cover (IGN COSIA, département 69, 2023) | land-cover raster |
| 3 | Digital elevation model | `DEM` |
| 4 | Tree extraction from IGN LiDAR HD | tree crowns / tree tops |
| 5 | Digital surface model | `DSM.tif` |
| 6 | Canopy and trunk-zone models | `CDSM` / `TDSM` |
| 7 | Wall height and aspect | wall rasters |
| 8 | Sky view factor | SVF rasters |
| 9 | SOLWEIG | mean radiant temperature (Tmrt) |
| 10 | URock | wind field |
| 11 | UTCI | outdoor thermal comfort |

Results are written to `results_demo/`, which is not versioned.

## Changes compared with upstream PyMDU

- **`pymdu/image/Lidar.py`** – the IGN LiDAR HD WFS endpoint was moved to `/wfs/ows` with the layer
  `IGNF_NUAGES-DE-POINTS-LIDAR-HD:dalle`, and `,EPSG:2154` is appended to the bbox string. The old endpoint
  (`/private/wfs`, layer `IGNF_LIDAR-HD_TA:nuage-dalle`) is discontinued.
- **Weather** – EPW → UMEP conversion (via `pvlib`) into the 24-column, space-separated format read by SOLWEIG.
- **UTCI** – `.utci` is taken from the object returned by `pythermalcomfort.models.utci()`.

## Repository structure

```
pymdu/                       the PyMDU package (collect, geometric, image, meteo, physics, plotting…)
Demo_PyMDU_Atelier.ipynb     Lyon pipeline, steps 1–11
FRA_AR_Lyon-Bron…txt         weather file for Lyon-Bron
DSM.tif, DTM.tif, CHM.tif,   Lyon rasters and land cover (stored with Git LFS)
cdsm.tif, landcover.geojson
tree_crowns.*, tree_tops.*   tree crowns and tree tops shapefiles
notebook4windows.ipynb       upstream example notebook
example/                     upstream example inputs (La Rochelle)
docs/                        upstream MkDocs documentation (French)
docker/, Dockerfile, docker-compose.yml   Jupyter container from upstream
scripts/                     build script for the C++ LiDAR rasterizer
environment.yml, pyproject.toml           conda environment and Poetry package definition
```

## Installation

Requirements: Git with **Git LFS**, Miniforge/conda, **Java 11** (for GeoClimate) and, on Windows, the
Visual Studio C/C++ build tools.

```bash
git lfs install
git clone https://github.com/lkaucz/Pymdu_Lyon.git
cd Pymdu_Lyon
conda env create -f environment.yml
conda activate pymdu
pip install poetry
python -m poetry install
```

Then check these points, which break the pipeline if they are wrong:

1. **numpy must stay at 1.26.4** – UMEP 2025a does not work with numpy 2.x:
   ```bash
   conda install -c conda-forge -y "numpy=1.26.4"
   ```
2. **After every `poetry install`**, reinstall rasterio, pyproj and shapely from conda-forge to avoid a PROJ
   conflict between pip and conda builds:
   ```bash
   pip uninstall -y rasterio pyproj shapely
   conda install -c conda-forge -y rasterio pyproj shapely
   ```
3. `JAVA_HOME` must point to the JVM of the `pymdu` environment (`<env>/Library/lib/jvm` on Windows).
4. The QGIS **UMEP** processing plugin (`processing_umep`) must be installed in the QGIS profile.

The full upstream installation guide is in [`docs/installation.md`](docs/installation.md).

---

## About PyMDU

Pymdu (Urban Data Model) is a Python package designed to collect, post-process, model, and analyze urban data. It draws
inspiration from and reuses tools like [GeoClimate][4], [UWG][3], [UMEP-DEV][2], [t4gpd][1], and [pythermalcomfort][5]
to offer a complete solution for urban environmental analysis. A key application of pymdu is outdoor thermal comfort
analysis, enabling the simulation and optimization of urban spaces to improve the well-being of residents.

Upstream repository: https://github.com/rupeelab17/pymdu · Authors: see [AUTHORS.md](AUTHORS.md).

### Citations

If you reuse or adapt any of the work from this GitHub repository, please ensure to properly cite this reference. Proper
attribution helps maintain the integrity of the original work and supports the contributors.
Thank you!

```Martinez, S., Vellei, M., Rendu, M., Brangeon, B., Griffon, C., & Bozonnet, E. (2025). A methodology to bridge urban shade guidelines with climate metrics. Sustainable Cities and Society, 124``` [link][6]

```Martinez, S., Bozonnet, E., Rendu, M., & Brangeon, B. (2024). Modèle de données urbain pour l’étude de la surchauffe des quartiers.``` [link][7]

[1]: https://github.com/thomas-leduc/t4gpd

[2]: https://github.com/UMEP-dev/UMEP

[3]: https://urbanmicroclimate.scripts.mit.edu/umc.php

[4]: https://github.com/orbisgis/geoclimate

[5]: https://github.com/CenterForTheBuiltEnvironment/pythermalcomfort

[6]: https://www.sciencedirect.com/science/article/pii/S2210670725001994?via%3Dihub

[7]: https://hal.science/EC-NANTES/hal-04599209v1

## License

GPL-3.0 – see [LICENSE](LICENSE).

<img src="figures/logo-pymdu.png" alt="PyMDU" width="80"/>  <img src="figures/logo-lasie.png" alt="LaSIE" width="80"/>  <img src="figures/logo-zerocarbone.svg" alt="Zéro Carbone" width="80"/>  <img src="figures/Logo_France_Relance_vert.png" alt="France Relance" width="80"/>  <img src="figures/logo_tipee.jpeg" alt="Tipee" width="80"/>  <img src="figures/logo_rupeelab.jpg" alt="RupeeLab" width="80"/>
