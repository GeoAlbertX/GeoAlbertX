### Geospatial Planner for Climate Resilience | Flood & Erosion Susceptibility, Exposure and Infrastructure Access Analysis

*Mapping where the land floods and gives way, and who loses access when it does.*

I'm a geographer and urban planner in Lagos. I use satellite imagery, climate data and GIS to understand how land-use change and rainfall shape flood and gully-erosion risk in West Africa, and what planners can realistically do about it. Before research, I spent years on the ground: site surveys and environmental impact work in Uyo, then managing estate projects in Lagos, including one that reclaimed wetland by dredging and sand-filling. That's the process I now study from above.

**Specialties:** Remote sensing · Land-cover change · Urban flood risk · Gully erosion susceptibility · Infrastructure access analysis · Climate risk for energy supply chains · Spatial planning

**Try my work (Lagos wetland study):**

| | |
|---|---|
| 🗺️ Interactive web map | [geoalbertx.github.io/lagos-wetland-reclamation](https://geoalbertx.github.io/lagos-wetland-reclamation/) |
| 🛰️ Earth Engine App (2014 vs 2025 swipe) | [Open the app](https://shining-rampart-514608-s9.projects.earthengine.app/view/lagos-wetland-change) |
| 📦 Open data (STAC + Cloud-Optimized GeoTIFF) | [Browse in STAC Browser](https://radiantearth.github.io/stac-browser/#/external/geoalbertx.github.io/lagos-wetland-reclamation/stac/catalog.json) |
| 💻 Reproduce the results in your browser | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GeoAlbertX/lagos-wetland-reclamation/blob/main/notebooks/reproduce_lagos_results.ipynb) |
| 📄 Preprint | [EarthArXiv 10.31223/X5Z82M](https://doi.org/10.31223/X5Z82M) |
| 🔖 Code and data archive | [Zenodo 10.5281/zenodo.24658032](https://doi.org/10.5281/zenodo.24658032) |
| 📖 Story map | [Where did Lagos' wetlands go?](https://storymaps.arcgis.com/stories/ffafbbe317ca40dd8478cdd1a879a65b) |

**Current work:**

- **[Lagos wetland reclamation](https://github.com/GeoAlbertX/lagos-wetland-reclamation)**: Random Forest land-cover maps of Lagos State for 2014 and 2025 in Google Earth Engine (95.5 % and 86.8 % accuracy), cross-checked with Sentinel-2. About 290 km² became built-up land or sand fill in eleven years, including about 33 km² of wetland and mangrove. On converted land a 100 mm storm now sheds about 74 mm of runoff instead of 49 mm; filled wetland warmed about 2.7 °C more than intact wetland; and Sentinel-1 radar shows reclaimed wetland still floods about 4× as often as other new urban land, a result I reproduced independently on the Copernicus Data Space Ecosystem with openEO (3.1×). A small CNN (PyTorch) on Sentinel-2 patches matched Random Forest (83 %) under repeated and spatial cross-validation (all provisional until the stratified validation is finished). Released as a tested Python package, Cloud-Optimized GeoTIFFs with a STAC catalogue, and a Colab notebook. DOI: [10.5281/zenodo.24658032](https://doi.org/10.5281/zenodo.24658032) · Preprint (EarthArXiv): [10.31223/X5Z82M](https://doi.org/10.31223/X5Z82M)
- **[Climate-risk screening of Lagos energy supply](https://github.com/GeoAlbertX/lagos-energy-climate-risk)**: a geospatial prototype for procurement decisions. I scored 509 fuel stations, depots, substations and power plants on five climate hazards and modelled delivery routes: 20 of 22 depots score C or worse on an A–E scale, and closing 9 % of low-lying main roads cuts 22 % of fuel stations off from every depot. The results become supplier pre-qualification and contract recommendations. DOI: [10.5281/zenodo.24686938](https://doi.org/10.5281/zenodo.24686938)
- **[Rainfall, urban growth and flood risk in Lagos](https://github.com/GeoAlbertX/climate-flood-research)**: 44 years of daily rainfall (1981–2024) from three datasets. No trend holds across all three, so rain alone can't explain worsening floods. The land has changed, though: in the Lekki–Ajah corridor, built-up land rose from 16 % to 26 % (2005–2024) and the share of rain running off rose by about a third. DOI: [10.5281/zenodo.24658035](https://doi.org/10.5281/zenodo.24658035)
- **[Flood exposure screening, Sangotedo–Ogombo](https://github.com/GeoAlbertX/sangotedo-flood-exposure)**: Sentinel-1 radar flood frequency after seven heavy-rain events and a Random Forest flood-susceptibility model with spatial cross-validation (accuracy 0.85, kappa 0.44). About 1,900 buildings, 4,000 people and 20 km of road lie in medium or high susceptibility, mainly along the Omu Creek valley. DOI: [10.5281/zenodo.24678674](https://doi.org/10.5281/zenodo.24678674)
- **Where the Ground Gives Way: gully erosion risk to roads, clinics and schools in Akwa Ibom** *(in progress)*: a hand-labelled gully inventory from 2016 and 2026 imagery, a Random Forest gully-susceptibility model in Google Earth Engine with spatial-block cross-validation, and road-network analysis of how many people lose 30-minute access to a clinic or school when roads on unstable ground fail. It builds on my 2015 Eroflod fieldwork sampling a gully on the University of Uyo campus.
- **[Uyo rainfall–terrain flood model (AHP)](https://github.com/GeoAlbertX/uyo-rainfall-terrain-flood-model-ahp)**: an open framework for mapping flood susceptibility in Uyo with CHIRPS rainfall trends and an AHP-weighted terrain overlay in QGIS and Python (analysis in progress).
- **[ServiceScapeAI](https://github.com/GeoAlbertX/ServiceScapeAI)**: machine learning and spatial optimisation for rural service planning. In Ogun State, rural residents walk 44 minutes on average to a public health facility, against 10 minutes in cities; twenty well-placed facilities would bring about 66,000 more rural residents within an hour's walk.
- **Who floods whom?** *(proposed)*: hydrodynamic modelling of compound rainfall and coastal flooding in Lagos, to estimate how much flood risk land reclamation shifts onto neighbouring communities.

**Research focus:**

- Wetland and mangrove loss to land reclamation in coastal cities
- Urban flooding, runoff and stormwater management
- Gully erosion geomorphology and its impact on roads and access to services
- Rainfall variability and climate extremes in West Africa
- Earth observation for climate-resilient urban planning
- Climate risk in energy infrastructure, supply chains and procurement
- Nature-based solutions: wetlands, green infrastructure, SuDS

**Approach:** Open data, code anyone can rerun, and results reported with their limits. When a result doesn't hold up, I say so and update it.

🌍 Based in Lagos, Nigeria

🗺️ Story map: [Where did Lagos' wetlands go?](https://storymaps.arcgis.com/stories/ffafbbe317ca40dd8478cdd1a879a65b)

✉️ Contact: albertsecurx@gmail.com

🤝 Open to collaborating on flood risk, gully erosion, wetlands and Earth observation in Africa

⚡ Volunteer mapper on the HOT Tasking Manager · Member, OSGeo Africa Local Chapter

**Capabilities & Stack:**

- **Remote sensing:** Google Earth Engine · Copernicus Data Space (openEO) · Landsat 8/9 · Sentinel-2 · Sentinel-1 SAR flood mapping · Flood susceptibility modelling · NDVI / MNDWI / NDBI · Random Forest classification · CNN (deep learning) on satellite image patches · Accuracy assessment
- **GIS & mapping:** QGIS · ArcGIS Online · ArcGIS StoryMaps · OpenStreetMap · GHSL · JRC Global Surface Water
- **Climate & hydrology:** CHIRPS · ERA5 · NASA POWER · ETCCDI indices · Mann-Kendall / Sen's slope · Gumbel extreme values · SCS Curve Number runoff
- **Open data & reproducibility:** Cloud-Optimized GeoTIFF · STAC (PySTAC) · Zenodo DOIs · GitHub Actions automated tests · Google Colab
- **Programming:** Python (pandas, NumPy, SciPy, scikit-learn, PyTorch, GeoPandas, rasterio, Matplotlib) · SciPy network routing · PuLP · Git
- **Field & planning:** Site surveys · EIA / EIS · Soil sampling · Gully erosion fieldwork (Eroflod, 2015) · Flood vulnerability assessment · Project management · Procurement and supplier risk
