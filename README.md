# Abiodun Ayo-Bali

Geoscientist (Ph.D. candidate, University of Pittsburgh) who builds data pipelines, APIs, and machine learning models,
mostly for environmental and earth-science data. Before graduate school I spent two years as a GIS mapper at an
electricity utility.

## Featured projects

**[HydroGeoChem Explorer](https://github.com/Wallostonite/hydrogeochem)**
Water-chemistry modeling service built on USGS Water Data for the Nation. FastAPI, Celery workers on Redis,
PostgreSQL, and a Streamlit client, all in Docker Compose. PHREEQC runs in isolated worker processes because the C
library is not thread-safe, and every result stores the thermodynamic database's SHA-256 so it can be reproduced.
CI runs ruff, mypy, pytest, and a Docker build.

**[Manufacturing ETL pipeline](https://github.com/Wallostonite/manufacturing-etl-project)**
Configuration-driven extract, profile, validate, transform, and load stages with YAML schemas, idempotent output, and
baseline statistics for drift detection. 51 tests and GitHub Actions CI. Same design in the
[healthcare](https://github.com/Wallostonite/healthcare-etl-project) and
[e-commerce](https://github.com/Wallostonite/ecommerce-etl-project) pipelines.

**[USGS earthquake pipeline](https://github.com/Wallostonite/usgs-data-pipeline)**
Object-oriented ETL from the USGS Earthquake API into PostgreSQL: retry with backoff, idempotent upserts, Slack
alerts on failure, scheduled runs in a non-root Docker container, and a Metabase dashboard.

**[Clairton Coke Works emissions dashboard](https://github.com/Wallostonite/clairton-dashboard)**
EPA Toxics Release Inventory data for one plant, 1988 to 2024, behind a validation gate and atomic writes, with a
Streamlit front end and a pytest suite.

**[FanPass](https://fifa-2026-app.vercel.app)**
FIFA World Cup 2026 companion app on web and mobile (Expo), sharing one TypeScript core.

## Research

Landslide susceptibility modeling over 1.44 million map cells in southwestern Pennsylvania (LightGBM, spatial
cross-validation), legacy metal contamination in sediment cores, and road-salt effects on clay-rich slopes.
Six peer-reviewed papers.

## Tools

Python, SQL, R, TypeScript · PostgreSQL, Redis, Celery, FastAPI · pandas, scikit-learn, LightGBM, PyTorch ·
Docker, GitHub Actions, pytest · React, Expo · ArcGIS Pro, QGIS, geopandas, rasterio

## Contact

[LinkedIn](https://www.linkedin.com/in/ayobali-abiodun) · [Website](https://geobalies2019.github.io/) ·
abiodun.ayobalies@gmail.com
