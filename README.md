<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Abiodun Ayo-Bali, geoscientist and machine learning engineer" width="100%">
</picture>

<a href="https://bali-earth-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-bali--earth--portfolio-1a7f37?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/ayobali-abiodun"><img src="https://img.shields.io/badge/LinkedIn-ayobali--abiodun-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:abiodun.ayobalies@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<img src="https://komarev.com/ghpvc/?username=Wallostonite&style=for-the-badge&color=3fb950&label=PROFILE+VIEWS" alt="Profile views">

</div>

## Hi there, I'm Abiodun 👋

I'm a geoscientist turned ML/AI engineer, applying machine learning to pressing environmental and geological problems. I'm a Ph.D. candidate in Geological and Environmental Sciences at the University of Pittsburgh (M.S. Ohio University, B.S. Geology University of Benin), and before graduate school I spent two years as a GIS mapper at an electricity utility. That background gives me deep domain knowledge and a data-driven mindset where Earth science meets artificial intelligence.

🌍 **From field observations to data insights.** I've spent more than a decade studying Earth systems, from arsenic in Central American estuaries to landslides in Appalachian coal country. Now I build models that predict, classify, and uncover patterns in geospatial and environmental data, and the pipelines that keep that data honest.

> [!TIP]
> This page is interactive. Click any ▸ heading to expand it, drag and zoom the map of my field sites, and hover the diagram below.

### 🗺️ The path so far

```mermaid
flowchart LR
    A["🪨 B.S. Geology<br/>University of Benin<br/>2012"] --> B["🛰️ GIS Mapper<br/>Benin Electricity Distribution Co.<br/>2015 to 2017"]
    B --> C["🧪 M.S. Geological Sciences<br/>Ohio University<br/>2019"]
    C --> D["🌵 Graduate research<br/>UTEP Critical Zone<br/>2019 to 2021"]
    D --> E["⛰️ Ph.D. candidate<br/>University of Pittsburgh<br/>expected 2027"]
    E --> F["🤖 ML and data engineering<br/>for Earth systems"]
    classDef geo fill:#d6e3c8,stroke:#1a7f37,color:#1f2328
    classDef ml fill:#ddf4ff,stroke:#0969da,color:#1f2328
    class A,B,C,D,E geo
    class F ml
```

### 🔭 Currently working on

- **Geospatial foundation models for landslides.** Benchmarking TabPFN v2, Prithvi-EO, and SatCLIP against engineered terrain covariates with leakage-aware spatial cross-validation ([landslide-foundation-models](https://github.com/Wallostonite/landslide-foundation-models)).
- **Satellite-informed flood intelligence.** Fusing Sentinel-1/2 perception, a physics-regularized downscaler, and a causal model for "what if" scenarios in the Pittsburgh three-rivers region ([satpi](https://github.com/Wallostonite/satpi)).
- **End-to-end ML projects** that combine satellite imagery, sensor data, and public datasets, while deepening my computer vision, time series forecasting, and MLOps practice.

<details>
<summary><b>🌱 What I'm learning</b></summary>
<br>

- Advanced deep learning with PyTorch and TensorFlow
- Model deployment with Docker, FastAPI, and cloud platforms (AWS and GCP)
- Best practices in ML engineering and reproducible research

</details>

<details>
<summary><b>💞️ Looking to collaborate on</b></summary>
<br>

- Open-source projects in climate tech, geospatial AI, or environmental monitoring
- Any project that uses data to protect our planet

</details>

---

## 🧰 Featured work

<details open>
<summary><b>⛰️ Geohazards and geospatial ML</b></summary>
<br>

| Project | What it does | Stack |
|---|---|---|
| [**SW Pennsylvania landslide susceptibility**](https://github.com/Wallostonite/swpa-landslide-susceptibility) | 12-county model over 1.44 million H3 hexagons (21,500 km²), trained on the IRISE regional landslide inventory with PASDA predictors | LightGBM, H3, rasterio |
| [**Landslide foundation models**](https://github.com/Wallostonite/landslide-foundation-models) | Do foundation models beat engineered terrain for predicting landslide recurrence across 6,129 mapped slides? After removing leakage, they don't | TabPFN, Prithvi-EO, SatCLIP |
| [**SatPI**](https://github.com/Wallostonite/satpi) | Satellite-informed, physics-consistent, causal flood intelligence platform | Sentinel-1/2, PyTorch, causal models |

</details>

<details>
<summary><b>🧪 Environmental data services</b></summary>
<br>

| Project | What it does | Stack |
|---|---|---|
| [**HydroGeoChem Explorer**](https://github.com/Wallostonite/hydrogeochem) | Water-chemistry modeling on USGS Water Data for the Nation. PHREEQC runs in isolated workers (the C library is not thread-safe) and every result stores its database SHA-256 for reproducibility | FastAPI, Celery, Redis, PostgreSQL, Streamlit |
| [**Clairton Coke Works emissions**](https://github.com/Wallostonite/clairton-dashboard) | EPA Toxics Release Inventory data for one plant, 1988 to 2024, behind a validation gate and atomic writes | Streamlit, pandas, pytest |
| [**USGS earthquake pipeline**](https://github.com/Wallostonite/usgs-data-pipeline) | OOP ETL from the USGS Earthquake API with retry and backoff, idempotent upserts, Slack alerts, and a Metabase dashboard | Python, PostgreSQL, Docker |

</details>

<details>
<summary><b>🏗️ Data engineering and analytics</b></summary>
<br>

| Project | What it does |
|---|---|
| [**Manufacturing ETL**](https://github.com/Wallostonite/manufacturing-etl-project) | Configuration-driven extract, profile, validate, transform, and load with YAML schemas, drift baselines, 51 tests, and CI |
| [**Healthcare ETL**](https://github.com/Wallostonite/healthcare-etl-project) · [**E-commerce ETL**](https://github.com/Wallostonite/ecommerce-etl-project) | The same idempotent, fully logged design applied to patient, billing, and order data |
| [**Manufacturing EDA**](https://github.com/Wallostonite/manufacturing-eda-) · [**Healthcare billing EDA**](https://github.com/Wallostonite/healthcare-billing-eda) · [**Retail EDA**](https://github.com/Wallostonite/retail-eda) | Hypothesis tests, feature ranking, anomaly flags, and forecasting on operational data |

</details>

<details>
<summary><b>📱 Apps</b></summary>
<br>

- [**FanPass**](https://fifa-2026-app.vercel.app): FIFA World Cup 2026 companion app on web and mobile (Expo), sharing one TypeScript core.
- [**Bali Earth Portfolio**](https://bali-earth-portfolio.vercel.app): my research portfolio, built as a fly-through of seven places.

</details>

---

## 🌍 Where the data comes from

Every model starts with a place. Drag, zoom, and click a pin to see what I studied there.

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {"type": "Feature", "properties": {"title": "Southwestern Pennsylvania", "description": "Ph.D. research: landslide susceptibility and recurrence, road salt and clay mineralogy on hillslopes (University of Pittsburgh)", "marker-color": "#1a7f37", "marker-symbol": "mountain"}, "geometry": {"type": "Point", "coordinates": [-79.9959, 40.4406]}},
    {"type": "Feature", "properties": {"title": "Clairton area, PA", "description": "Catfish Pond sediment cores: legacy trace-metal contamination and source apportionment", "marker-color": "#b9805a", "marker-symbol": "industry"}, "geometry": {"type": "Point", "coordinates": [-79.8817, 40.2923]}},
    {"type": "Feature", "properties": {"title": "Athens, OH", "description": "M.S. at Ohio University", "marker-color": "#0969da", "marker-symbol": "college"}, "geometry": {"type": "Point", "coordinates": [-82.1013, 39.3292]}},
    {"type": "Feature", "properties": {"title": "El Paso, TX", "description": "UTEP Critical Zone research: CO2 efflux and pedogenic carbonate in drylands", "marker-color": "#d4a72c", "marker-symbol": "college"}, "geometry": {"type": "Point", "coordinates": [-106.5049, 31.7719]}},
    {"type": "Feature", "properties": {"title": "Barra de Santiago Estuary, El Salvador", "description": "Arsenic and heavy-metal contamination in estuarine sediments (2025 paper, invited talk at CENSALUD)", "marker-color": "#0969da", "marker-symbol": "water"}, "geometry": {"type": "Point", "coordinates": [-90.017, 13.698]}},
    {"type": "Feature", "properties": {"title": "Benin City, Nigeria", "description": "B.S. Geology, laterite geotechnics, and GIS mapping of an electricity distribution network", "marker-color": "#1a7f37", "marker-symbol": "star"}, "geometry": {"type": "Point", "coordinates": [5.6037, 6.335]}}
  ]
}
```

---

## 📚 Research

<details>
<summary><b>Six peer-reviewed publications (click to expand)</b></summary>
<br>

1. **Ayo-Bali, A. E.**, Lopez, D. L., Bain, D. J., et al. (2025). Contamination assessment of La Barra de Santiago Estuary, El Salvador. *Water, Air, & Soil Pollution.* [doi](https://doi.org/10.1007/s11270-025-08157-x)
2. Elliott, E. M., et al., **Ayo-Bali, A. E.**, et al. (2025). Geochemical and sediment dynamics during an experimental high-flow pulse event on the Allegheny River. *Biogeochemistry.*
3. **Ayo-Bali, A. E.**, & Ajayi, K. M. (2024). Characterization of rock fractures for fractal modeling of radon gas transport. *Journal of Environmental Radioactivity*, 280, 107543. [doi](https://doi.org/10.1016/j.jenvrad.2024.107543)
4. Johnson, T. D., et al., **Ayo-Bali, A. E.**, et al. (2024). Elemental geochemistry of Cretaceous deposits in the Dahomey Basin (Nigeria). *Journal of African Earth Sciences.*
5. Avkopashvili, M., et al., & **Ayo-Bali, A. E.** (2024). 50 years of mining-induced environmental changes in Kazreti, Georgia. *Environmental Research Communications.*
6. Ajayi, T., Lopez, D. L., & **Ayo-Bali, A. E.** (2021). Using an artificial neural network to model water discharge and chemistry in a river impacted by acid mine drainage. *American Journal of Water Resources*, 9. [doi](https://doi.org/10.12691/ajwr-9-2-4)

</details>

<details>
<summary><b>Awards and service</b></summary>
<br>

- Andrew W. Mellon Predoctoral Fellowship (2023)
- Henry Leighton Memorial Graduate Award, University of Pittsburgh (2023)
- National Association of Black Geoscientists Scholarship (2020, 2022)
- Reviewer for *Sustainable Water Resources Management*, *Mining, Metallurgy & Exploration*, and *Materials Research Express*

</details>

---

## 🛠️ Languages and tools

**Languages and ML**

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white)
![R](https://img.shields.io/badge/-R-276DC3?style=flat&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/-LightGBM-02569B?style=flat)
![pandas](https://img.shields.io/badge/-pandas-150458?style=flat&logo=pandas&logoColor=white)

**Geospatial**

![ArcGIS Pro](https://img.shields.io/badge/-ArcGIS_Pro-2C7AC3?style=flat&logo=arcgis&logoColor=white)
![QGIS](https://img.shields.io/badge/-QGIS-589632?style=flat&logo=qgis&logoColor=white)
![GeoPandas](https://img.shields.io/badge/-GeoPandas-139C5A?style=flat)
![rasterio](https://img.shields.io/badge/-rasterio-4B8BBE?style=flat)
![H3](https://img.shields.io/badge/-H3-1a7f37?style=flat)

**Engineering and deployment**

![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/-Expo-000020?style=flat&logo=expo&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white)

---

## 🐍 Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Wallostonite/Wallostonite/output/github-snake-dark.svg">
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/Wallostonite/Wallostonite/output/github-snake.svg" width="100%">
</picture>

---

⚡ **Fun fact:** I once mapped an electricity grid one GPS point at a time across Benin City. Now I map landslide risk across 1.44 million hexagons, and I use code to understand the Earth even better.

📫 **Reach me:** [LinkedIn](https://www.linkedin.com/in/ayobali-abiodun) · [abiodun.ayobalies@gmail.com](mailto:abiodun.ayobalies@gmail.com) · [Portfolio](https://bali-earth-portfolio.vercel.app)
