# Accessibility-Aware GCP Optimization

**Evolutionary AI and WebGIS for ground control point placement in UAV photogrammetric surveys.**

Research team project · SAE 2026 · Vietnam

## Project overview

A ground control point (GCP) that is well positioned for photogrammetry may still be difficult for a field survey team to reach. Selecting only easily accessible points, on the other hand, risks leaving parts of the survey area poorly represented.

This research combines **evolutionary optimization, spatial analysis and road-network routing** to support GCP placement and ground survey planning. Instead of treating these as separate manual tasks, the WebGIS brings them together so that survey teams can evaluate the spatial quality and practical accessibility of candidate configurations before fieldwork. The approach is relevant to UAV-based agricultural mapping, where terrain and road access can vary considerably.

## My contribution

- **Spatial data preparation:** Prepared and processed input geospatial data for candidate GCP generation and accessibility assessment.
- **Fitness evaluation:** Contributed to defining and implementing evaluation criteria for GCP distribution, spatial coverage and accessibility, translating survey requirements into measurable optimization objectives.
- **Genetic Algorithm (GA):** Contributed to developing the GA-based search for GCP configurations and incorporating placement criteria into fitness evaluation.
- **Multi-objective optimization (NSGA-II):** Worked on Pareto-based refinement to examine competing GCP placement objectives and support the selection of suitable configurations.
- **Testing & system development:** Tested and compared optimization methods, evaluated candidate layouts, and contributed to improving the WebGIS workflow and features.
- **Research communication:** Co-authored the study and served as the **primary presenter at SAE 2026**, explaining the research problem, methodology and optimization workflow.

## Research workflow

<p align="center">
  <img src="methodology.svg" alt="Research workflow from survey inputs and geographic data through candidate generation, GA, NSGA-II, evaluation, ground survey routing and WebGIS output." width="850" />
</p>

The workflow combines the survey area and requirements with road, terrain and administrative data. Candidate locations form the search space for the optimization methods. The resulting configurations are evaluated before being presented with a planned ground survey route.

## Spatial analysis & evolutionary optimization

The approach considers **where GCPs should be placed** separately from **how the field team should visit them**. The placement problem involves multiple criteria that may conflict: spatial coverage, uniformity, accessibility and terrain suitability. The survey routing problem concerns the sequence of ground visits.

| Planning task | Method | Role in the research workflow |
| :--- | :--- | :--- |
| Generate GCP candidates | Spatial data preparation | Establish candidate locations within the survey area and geographic context for evaluation. |
| Search for an initial layout | Genetic Algorithm (GA) | Explore candidate combinations and select a configuration using weighted placement criteria. |
| Explore competing objectives | Non-dominated Sorting Genetic Algorithm II (NSGA-II) | Refine solutions and identify Pareto alternatives for comparing trade-offs among placement criteria. |
| Plan ground survey visits | Ant Colony Optimization (ACO) | Support visit-order optimization using road-network information. |

The research evaluates spatial coverage, uniformity, boundary–interior balance, accessibility and terrain suitability as complementary criteria. GA searches for a weighted solution, while NSGA-II explores alternatives with different trade-offs. The ground survey route is a separate planning task, not a UAV flight path.

## Validation & practical application

The WebGIS links the optimization workflow to map-based decision support. Survey teams can delineate the study area, review candidate and selected GCP locations, examine reported evaluation criteria and visualize the planned ground survey route.

The SAE research demonstration presents optimized layouts, Pareto alternatives and modeled ground travel estimates. Subsequent local software validation compared GA, NSGA-II and their hybrid across synthetic scenarios under consistent scoring criteria and approximately matched evaluation budgets. The comparison illustrates that a higher weighted score and better performance on an individual criterion need not identify the same solution. The upgraded local build also includes automated checks and interface validation.

These results support planning decisions, not claims of measured fieldwork savings or photogrammetric accuracy. Actual accessibility requires field verification, and independent checkpoints and photogrammetric post-processing are needed to assess positional accuracy.

## Demonstration

### Survey area and planning interface

The map provides the spatial context for defining the survey area and reviewing its planning information before optimization.

<p align="center">
  <img src="demo-survey-area.png" alt="WebGIS survey area and delineation interface." width="850" />
</p>

### GCP configuration and survey route

The results interface presents selected GCPs, optimization criteria, alternative solutions and the modeled ground survey route.

<p align="center">
  <img src="demo-gcp-optimization.png" alt="WebGIS results displaying selected GCPs, optimization metrics and the modeled survey route." width="850" />
</p>

[Explore the SAE research WebGIS demonstration](https://uav-gcp-webgis.onrender.com/)

The linked demonstration is the SAE research deployment; the later validated local archive has not been deployed to that instance.

## Technology stack

| Layer | Technologies & methods |
| :--- | :--- |
| Evolutionary optimization | Genetic Algorithm (GA), NSGA-II, hybrid GA–NSGA-II; ACO for ground survey visit ordering |
| Spatial data & analysis | DEM, administrative boundaries, OpenStreetMap, OSRM, road-network routing, spatial suitability |
| WebGIS application | Python, FastAPI, Leaflet, REST API, GeoJSON |
| Data storage | PostgreSQL/PostGIS support; SQLite for local operation |
| Languages | Python, JavaScript, SQL, HTML, CSS |

