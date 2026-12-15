# URBAN-15

**Inclusive 15-Minute City Accessibility Analysis and Network-Based Decision Support System**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-0f766e?style=flat-square)](https://danyalbabur.github.io/urban15-kapsayici-sehirler/)
[![Engine](https://img.shields.io/badge/GIS_Engine-Leaflet_%2B_MapLibre_3D-18181b?style=flat-square)](#technology-stack)
[![Standards](https://img.shields.io/badge/Standards-TSE_9111_%7C_ADA-2563eb?style=flat-square)](#inclusive-profiles-and-engineering-standards)
[![Architecture](https://img.shields.io/badge/Architecture-Client--Side_Zero--Backend-3f3f46?style=flat-square)](#system-architecture)

---

**URBAN-15** is a fully client-side Geographic Information System (GIS) and inclusive routing platform designed to move beyond the Euclidean (straight-line) buffers and uniform-pedestrian assumptions of conventional "15-Minute City" analyses. By integrating OpenStreetMap pedestrian networks with high-resolution Digital Elevation Model (DEM) data, it evaluates real-world urban accessibility and spatial equity across street topography, directional slope, surface weather conditions, and individual physiological parameters.

**Live Application:** [danyalbabur.github.io/urban15-kapsayici-sehirler](https://danyalbabur.github.io/urban15-kapsayici-sehirler/)

---

## Core Capabilities

| Module | Technical Scope |
| :--- | :--- |
| **Network Analysis Engine** | Client-side directed Dijkstra algorithm optimized with a Binary Min-Heap; traverses thousands of intersections and street segments in milliseconds with zero external backend dependencies. |
| **Inclusive Profiles & Adaptive UI** | Six mobility profiles: Standard (Unimpaired), Wheelchair (Manual / Electric), Stroller / Pregnant, Cane / Elderly, Visually Impaired, and Cyclist (City / E-Bike). Interface scaling (`--ui-scale`), high-contrast borders, and voice/haptic guidance adapt automatically for elderly and visually impaired users. |
| **Dual Map Engine (2D + 3D WebGL)** | Seamless toggle between a 60 FPS Leaflet Canvas 2D analytical map and a MapLibre GL 3D WebGL scene featuring 3D building extrusions, AWS Terrarium DEM terrain relief, and Architectural / Satellite 3D basemaps. |
| **Wet / Slippery Surface Physics** | Wet-ground mode reduces base travel speed by 14% and dynamically tightens maximum safe slope thresholds across vulnerable mobility profiles. |
| **Spatial Equity Comparison** | Overlays the selected profile's reachable isochrone against the Standard (baseline) accessibility boundary from the same origin, quantifying area (km²) and reachable amenity loss in real time. |
| **Crowdsourced Barrier Reporting** | Allows users to temporarily close any street segment on the map (Construction, Sidewalk Parking, Broken Surface / Elevator Outage); isochrones and optimal routes recalculate instantaneously around the obstruction. |
| **Interactive Elevation & Grade Profile** | Renders a slope-color-coded SVG distance-elevation chart for the active route; hovering or scrubbing synchronizes the inspected coordinate simultaneously across both 2D and 3D views. |
| **Turn-by-Turn Navigation & Simulation** | Orientation-aware navigation puck, Tobler-speed walk/ride simulation (1x–12x), live GPS and device compass tracking, voice turn-by-turn guidance (`Web Speech API`), and maneuver/barrier vibration alerts (`Vibration API`). |

---

## System Architecture

The system operates on a two-stage data and computation pipeline engineered to eliminate routing API quotas and server overhead.

```mermaid
flowchart LR
    subgraph PIPELINE["1. Offline Data Pipeline (Python)"]
        OSM["OpenStreetMap<br/>Walk Network, Steps, Tactile Paving"] --> OSMNX["OSMnx Graph Extraction"]
        DEM["AWS Terrarium DEM<br/>USGS 3DEP / SRTM"] --> OSMNX
        OSMNX --> JSON["Compact Graph JSON<br/>besiktas_graph.json<br/>sf_graph.json"]
    end

    subgraph CORE["2. Client-Side Analysis Engine (JavaScript)"]
        JSON --> ADJ["Adjacency List &<br/>Snap-to-Network"]
        BIO["Biometrics, Profile &<br/>Surface Conditions"] --> COST["Directional Tobler &<br/>TSE 9111 Cost Model"]
        USERBAR["User Barrier Reports<br/>localStorage"] --> COST
        ADJ --> DIJKSTRA["Binary Min-Heap<br/>Dijkstra Engine"]
        COST --> DIJKSTRA
    end

    subgraph RENDER["3. Visualization & Navigation"]
        DIJKSTRA --> ISO["Turf.js Concave Hull<br/>Multi-Band Isochrones & Buffers"]
        DIJKSTRA --> METRICS["Urban Equity Score &<br/>Baseline Comparison"]
        DIJKSTRA --> NAV["Turn-by-Turn Routing,<br/>SVG Elevation Chart, Voice/Haptics"]
        ISO --> M2D["2D Map (Leaflet Canvas)"]
        ISO --> M3D["3D Scene (MapLibre GL + DEM)"]
    end
```

---

## Inclusive Profiles and Engineering Standards

Edge traversal constraints and safe slope limits are parameterized per mobility profile based on **TSE 9111** and **ADA** accessibility guidelines.

| Profile | Sub-Type | Steps Traversal | Max Grade (Dry) | Max Grade (Wet) | UI & Routing Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Standard** | Unimpaired | Open | Unlimited | Unlimited | Reference walking speed and equity baseline |
| **Wheelchair** | Manual | Blocked | 6.0% | 4.5% | High climb resistance, scaled UI (`1.05x`) |
| **Wheelchair** | Electric | Blocked | 10.0% | 8.5% | Motor-assisted low grade penalty, zero steps |
| **Stroller / Pregnant** | Standard | Blocked | 13.0% | 10.0% | Elevated uphill effort penalty |
| **Cane / Elderly** | Standard | Blocked | 10.0% | 8.0% | Enlarged typography (`1.07x`), high slope sensitivity |
| **Visually Impaired** | Tactile-First | Untactiled Steps Blocked | Unlimited | 12.0% | Tactile paving (`tactile_paving`) priority, high contrast (`1.09x`), automated voice/haptic guidance |
| **Cyclist** | City / E-Bike | Blocked | 14.0% / 18.0% | 10.0% / 14.0% | Cycling-specific uphill/downhill speed physics and energy model |

### Edge Cost Evaluation Logic

```mermaid
flowchart TD
    IN["Street Segment: length (L), directional grade (s), steps, tactile paving"] --> CHECK1{"Closed by user<br/>barrier report?"}
    CHECK1 -- Yes --> BLOCK["Cost = Infinity (Blocked)<br/>Render on Barrier Layer"]
    CHECK1 -- No --> CHECK2{"Complies with profile<br/>step & slope thresholds?"}
    CHECK2 -- No --> BLOCK
    CHECK2 -- Yes --> SPEED["Compute Effective Speed<br/>Directional Tobler / Cycling + Surface + Tactile Factor"]
    SPEED --> OUT["Segment Cost = L / Effective Speed (seconds)"]
```

---

## Mathematical and GIS Methodology

### 1. Biomechanical Speed Model
Baseline flat-ground walking speed ($V_0$) is calculated from user age, height, Body Mass Index ($\text{BMI}$), sex, and activity level using Bohannon and Knoblauch empirical walking-speed coefficients. Input fields enforce programmatic clamping (**Age:** 6–95, **Height:** 100–220 cm, **Weight:** 25–180 kg) to maintain physiological validity.

### 2. Directional Tobler Hiking Function
Graph edges are evaluated directionally ($u \to v$). Segment slope $s = \frac{\Delta z}{L}$ applies asymmetric ascent ($s > 0$) and descent ($s < 0$) speed adjustments:

$$V(s) = V_{\text{base}} \cdot \frac{e^{-k \cdot \vert{}s + 0.05\vert{}}}{e^{-3.5 \cdot 0.05}}$$

The slope sensitivity coefficient $k$ adapts to both the selected profile and travel direction (Standard: $3.5$; Stroller uphill/downhill: $6.2 / 4.8$; Cane uphill/downhill: $7.0 / 5.4$; Manual Wheelchair uphill/downhill: $8.5 / 5.5$).

### 3. Urban Equity Score
Defined as the ratio of independently accessible amenities to the total number of amenities across active categories within the target travel-time threshold:

$$\text{Urban Equity Score} = \text{round}\left(\frac{N_{\text{independently accessible}}}{N_{\text{selected total}}} \times 100\right)$$

For the Visually Impaired profile, meeting the travel-time limit alone is insufficient for full independent accessibility: the route must include at least 10% tactile paving coverage or the destination must provide tactile/audio accessibility infrastructure; otherwise, the amenity is classified as *Companion Recommended*.

---

## Pilot Study Areas

The model has been validated across two topographically demanding and morphologically contrasting urban environments.

| Parameter | Istanbul — Beşiktaş | San Francisco — Nob Hill |
| :--- | :--- | :--- |
| **Center Coordinates** | `41.0442° N, 29.0038° E` | `37.7925° N, 122.4145° W` |
| **Graph Scale** | 2,848 nodes (intersections) | 8,300+ nodes (intersections) |
| **Elevation Range (DEM)** | `0.0 m – 125.7 m` | `1.9 m – 114.4 m` |
| **Amenity Dataset (6 Categories)** | 36 POIs | 31 POIs |
| **Urban Morphology** | Organic historic street fabric, coastal-to-ridge climb, dense stairways | Orthogonal street grid, extreme steep grades, high tactile paving density |

---

## Interface Previews

Place application screenshots inside the `assets/` directory to render the preview gallery below.

| 2D Isochrone & Buffer Analysis | 3D Buildings & Terrain Relief | Route Elevation Profile & Mobile View |
| :---: | :---: | :---: |
| ![2D Analysis View](assets/screenshot-2d.png) | ![3D WebGL View](assets/screenshot-3d.png) | ![Route & Mobile View](assets/screenshot-mobile.png) |

---

## Technology Stack

| Layer | Technology / Data Source | Role |
| :--- | :--- | :--- |
| **2D Mapping** | Leaflet.js 1.9.4 (Canvas Renderer) | Layered street network, buffer corridors, and interactive barrier rendering |
| **3D Mapping** | MapLibre GL JS 4.7.1 | WebGL 3D building extrusions, 3D terrain relief, and camera controls |
| **Spatial Geometry** | Turf.js 6 | Concave Hull isochrone polygon generation and geodesic km² area calculation |
| **3D Basemap & DEM** | OpenFreeMap + AWS Terrarium DEM | Vector 3D building heights and USGS 3DEP / SRTM elevation tiles |
| **2D Basemaps** | Esri ArcGIS Tile Services | Topographic, Dark Gray Canvas, and World Imagery tile layers |
| **Data Pipeline** | Python, OSMnx, Pillow | OpenStreetMap pedestrian graph extraction and DEM elevation sampling |
| **Client & Accessibility** | HTML5, CSS3, ES6+, Web Speech API, Vibration API | Single-file, zero-dependency, responsive web architecture |

---

## Project Structure and Local Setup

No build step, backend server, or API key is required. Because browsers restrict `fetch()` requests over `file://`, serve the repository through a local HTTP server when testing locally.

```text
urban15-kapsayici-sehirler/
├── index.html             # Core application (UI + Dijkstra + 2D/3D Engines)
├── besiktas_graph.json    # Beşiktaş directed walk graph, DEM grades, and accessibility tags
├── sf_graph.json          # San Francisco (Nob Hill) directed walk graph and DEM grades
└── README.md
```

```bash
git clone [https://github.com/danyalbabur/urban15-kapsayici-sehirler.git](https://github.com/danyalbabur/urban15-kapsayici-sehirler.git)
cd urban15-kapsayici-sehirler
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

---

## Roadmap

- [ ] **PWA & Native Mobile Packaging:** Offline caching via Service Workers and native iOS / Android distribution using Ionic Capacitor.
- [ ] **Dedicated Cycling Network:** Separate OSM graph layer incorporating `bicycle=yes`, dedicated bike lanes, and `oneway` directional restrictions.
- [ ] **Live Municipal Open Data Integration:** Real-time roadwork, sidewalk closure, and elevator outage feeds via municipal open data APIs.
- [ ] **Multi-District Expansion:** Dynamic graph loading for additional metropolitan districts.

---

## Project Team

| Name | Role |
| :--- | :--- |
| **Danyal Babur** | Co-Author & Developer |
| **Onur Durmaz** | Co-Author & Developer |
| **Sadık Teymur** | Co-Author & Developer |
