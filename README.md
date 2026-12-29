# Accessibility-Aware GCP Optimization

Evolutionary AI and WebGIS for planning ground control point layouts in UAV photogrammetric surveys.

[Live WebGIS demo](https://uav-gcp-webgis.onrender.com/) · SAE 2026 · Research team project

## Project overview

A ground control point (GCP) that is geometrically useful is not necessarily easy to reach in the field. Conversely, selecting only points near roads may leave important parts of the survey area underrepresented. This trade-off is particularly relevant to agricultural mapping, where terrain and access conditions can vary across a large area.

Our research integrates evolutionary optimization, geospatial analysis and road-network routing into a WebGIS decision-support system. The system brings the selection of GCP configurations and planning of ground survey visits into one workflow, allowing survey teams to assess alternatives before collecting field data.

## My contribution

- Worked on Genetic Algorithm (GA) and NSGA-II methods for optimizing GCP configurations.
- Contributed to developing and improving the system's features.
- Co-authored the research and served as the primary presenter at SAE 2026.

## Methodology

![Research workflow: spatial data and survey profile feed candidate generation, GA and NSGA-II; GCP evaluation and ground survey routing feed the WebGIS planning output.](methodology.svg)

The research distinguishes **where reference points should be placed** from **in what order a field team should visit them**. These are related decisions, but they have different objectives.

| Method | Role in the presented research |
| --- | --- |
| Genetic Algorithm (GA) | Search candidate GCP combinations for an initial configuration. |
| NSGA-II | Explore trade-offs among competing placement criteria instead of relying on a single composite objective. |
| Ant Colony Optimization (ACO) | Support ordering of ground survey stops on the road network. |

A GCP configuration is evaluated in terms of spatial coverage, uniformity, accessibility and terrain suitability. The research makes these considerations visible together, helping users understand why a layout may be preferable in a particular survey context.

## From optimization to field planning

The WebGIS provides an interactive environment for delineating the survey area, reviewing candidate and optimized GCP locations, examining optimization results and visualizing a planned ground survey route. The presented workflow uses road-network information, terrain data and administrative boundaries to add geographic context to the planning process.

The GA prototype uses a weighted fitness function, with road proximity treated as a continuous preference rather than a hard exclusion rule. It connects a Python/FastAPI service, Leaflet interface and PostgreSQL/PostGIS project storage. The broader research workflow presented at SAE extends this approach with multi-objective refinement and survey-route planning.

## Results and evaluation

The conference case study illustrates candidate generation, selected GCPs, Pareto alternatives and a modeled ground survey route. The displayed experiment reported the same composite fitness for GA and NSGA-II. This illustrates why alternatives and individual criteria are important; it is not evidence that one algorithm consistently outperforms the other.

The planning metrics and route estimates do not establish actual accessibility, fieldwork savings or photogrammetric accuracy. Independent checkpoints, field validation and post-processing accuracy assessment are needed to establish mapping performance. The project provides a basis for comparing placement strategies under explicit planning criteria.

## Demonstration

### Survey area and planning interface

![WebGIS survey area and delineation interface.](demo-survey-area.png)

### Optimized GCP configuration and planned ground survey route

![WebGIS results displaying selected GCPs, optimization metrics and the modeled survey route.](demo-gcp-optimization.png)

Explore the [live WebGIS](https://uav-gcp-webgis.onrender.com/).

## Technologies and methods

| Area | Tools and methods |
| --- | --- |
| Evolutionary optimization | GA, NSGA-II, ACO (research workflow) |
| Geospatial analysis | GCP placement, spatial distribution, terrain suitability, road accessibility |
| WebGIS prototype | Python, FastAPI, Leaflet, JavaScript, PostgreSQL/PostGIS |
| Spatial data | DEM, administrative boundaries, OpenStreetMap, road-network routing |

## Research presentation

*Applying Artificial Intelligence to Optimize Ground Control Point Placement Based on Accessibility for UAV Image Surveys* — The 6th International Conference on Sustainable Agriculture and Environment (SAE 2026), Ho Chi Minh City, Vietnam.

Co-authors: Tri M. Nguyen, Thi N. H. Le, Tram T. K. Vo and Thiet V. Nguyen.

### Selected references

- Martínez-Carricondo et al. (2018). [Assessment of UAV-photogrammetric mapping accuracy based on variation of ground control points](https://doi.org/10.1016/j.jag.2018.05.015).
- Deb et al. (2002). [A fast and elitist multiobjective genetic algorithm: NSGA-II](https://doi.org/10.1109/4235.996017).
- Dorigo & Gambardella (1997). [Ant colony system: a cooperative learning approach to the traveling salesman problem](https://doi.org/10.1109/4235.585892).
