# 🌧️ DRAIN OUT
### Street-Level Urban Flood Nowcasting System for Chennai

**SIH 2025 · Problem Statement SIH26085 · Team Tech Sprints**

<p align="center">
  <img src="https://img.shields.io/badge/Status-Live%20Prototype-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Forecast-0--3%20Hours-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Location-Chennai-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-English%20%7C%20தமிழ்%20%7C%20हिन्दी-purple?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://street-level-flood-forecasting.vercel.app">
    <img src="https://img.shields.io/badge/🚀_LIVE_DEMO-Open_Prototype-black?style=for-the-badge" />
  </a>
  <a href="https://github.com/Mubeenunnisa/NowCasting-Drainage">
    <img src="https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github" />
  </a>
</p>

> **🔴 Latest Live Prototype:** https://street-level-flood-forecasting.vercel.app  
> **💻 Source Code:** https://github.com/Mubeenunnisa/NowCasting-Drainage
>
> **Important:** The link in our submitted PPT points to an earlier build. Please use the live prototype above, which is the latest, complete version.

---

## 🌊 01. The Problem

Chennai floods every north-east monsoon (2015, 2021, Cyclone Michaung 2023).

Warnings today stop at the ward level or come from pre-computed scenarios. People need to know:

- **WHERE** will the flooding happen?
- **HOW DEEP** will the water get?
- **WHEN** will the street become flooded?
- **HOW LONG** will the flooding last?
- **HOW** can people safely reach their destination?

People need street-level flood intelligence, not just general rainfall warnings.

## 💡 02. Our Solution

**DRAIN OUT** is a web-based urban flood nowcasting dashboard that forecasts street-by-street flooding across Chennai for the next **0–3 hours**.

The system models how rainfall becomes surface runoff, how storm-water drains transport water, and how excess water surcharges through manholes and spreads across streets.

For every street, the dashboard displays:

- Expected flood arrival time.
- Predicted water depth in centimetres.
- Flood duration and clearance time.
- Flood-safe routes that avoid inundated streets.

### Explore the Dashboard

| Module | Features |
|:---|:---|
| **Overview** | Live weather, rain forecast, storm-water drain network (10,257 drains) |
| **Route** | Flood-safe routing between two places, leaving now or up to 2.5 hours later (A* / Dijkstra) |
| **Alerts** | Streets expected to flood within the next 3 hours, including depth and timing |
| **What-if** | Simulate any storm (15–100 mm/h) with drains at full, half, quarter or no capacity |
| **Streets** | Water depth on every street over time |

**Supported Languages:** English · தமிழ் · हिन्दी

---

## 🚀 03. Key Innovations

### 1. Street-by-Street Flood Prediction
Unlike traditional ward-level warnings, DRAIN OUT predicts water depth in centimetres for individual street stretches, every 5 minutes, over the next 3 hours.

### 2. Integrated Rainfall, Terrain and Drainage Model
Combines SCS curve-number runoff, a 30 m terrain model, Manning drain capacity and manhole surcharge into one coupled simulation.

### 3. Digitising Chennai's Drainage Infrastructure
Transforms 92 scanned GCC ward sheets into a working drainage network containing 7,951 manholes and 12,566 drains, integrated with the city's 10,257-drain survey.

### 4. Terrain Corrected to the Street
The satellite DEM is checked against 1,644 surveyed points. Rivers and canals are incorporated so that they can carry water through the model.

### 5. Drain Condition Simulation
Evaluates how blocked or poorly maintained drains affect flooding by simulating full, half, quarter and zero drainage capacity.

### 6. Flood-Safe Navigation
Provides flood-aware routing for any trip through an open API that navigation applications and emergency services can call.

---

## 🤖 04. AI Rainfall Nowcasting

### ConvLSTM vs Time-Series Models

Five models were trained on hourly ERA5 rainfall data from September–December 2005–2025.

**Dataset details:**
- Spatial coverage: 7 × 7 grid over Chennai and the sea.
- Resolution: 0.25°.
- Input: Previous 6 hours of rainfall.
- Prediction: Next 3 hours.
- Training period includes the 2015 floods.

The models were evaluated on the **2021 and 2023 monsoons**, including the November 2021 floods and Cyclone Michaung, which were not included in model training.

### Model Performance

| Model | Rain Error (mm/h) ↓ | City 3-h Total Error (mm) ↓ | Rain Caught ≥0.5 mm/h ↑ | Heavy Rain Caught ≥2 mm/h ↑ |
|:---|---:|---:|---:|---:|
| **ConvLSTM (Live Model)** | **0.631** | **0.63** | **0.515** | **0.388** |
| LSTM | 0.675 | 0.72 | 0.466 | 0.343 |
| GRU | 0.677 | 0.73 | 0.468 | 0.345 |
| Linear Autoregression (Ridge) | 0.684 | 0.73 | 0.489 | 0.333 |
| Persistence (Baseline) | 0.763 | 0.83 | 0.484 | 0.364 |

**Result:** ConvLSTM achieves the best performance across all four evaluation metrics.

The live system runs an **ensemble of 5 ConvLSTM models**, and its rainfall predictions drive the flood simulation.

---

## 📊 05. Validation Results

The system was tested against the real **December 2015 Chennai flood record**.

| Rainfall Scenario | Recorded Flood Spots Predicted Wet |
|:---|---:|
| 60 mm/h | **91%** |
| 100 mm/h | **94%** |

These results measure the percentage of recorded flood locations predicted as wet under the respective rainfall scenarios.

---


## ⚙️ 06. System Architecture

DRAIN OUT integrates AI-based rainfall forecasting, hydrological modelling, terrain analysis and drainage simulation into a unified flood prediction pipeline.

```mermaid
flowchart TD
    A["🌧️ RAINFALL INPUT<br/>ConvLSTM Nowcast (Ensemble of 5)<br/>Open-Meteo / OpenWeather"]

    B["SCS-CN RUNOFF MODEL"]

    subgraph C["COUPLED FLOOD SIMULATION"]
        direction LR
        D["2D SURFACE MODEL<br/>DEM · 30 m Terrain"]
        E["1D DRAINAGE NETWORK<br/>Manning Drain Capacity"]
        D <-->|Water Exchange| E
        E --> F["MANHOLE SURCHARGE"]
    end

    G["STREET-LEVEL FLOOD PREDICTION<br/>Water Depth in cm<br/>Every 5 Minutes · 0–3 Hours"]

    subgraph H["DASHBOARD OUTPUTS"]
        direction LR
        I["🚨 ALERTS<br/>Flood Warnings"]
        J["🌧️ WHAT-IF<br/>Storm Simulation"]
        K["🛣️ STREETS<br/>Depth Timeline"]
    end

    L["🧭 FLOOD-SAFE ROUTING<br/>A* / Dijkstra"]

    A --> B
    B --> C
    C --> G
    G --> I
    G --> J
    G --> K
    G --> L

    classDef input fill:#292524,stroke:#f97316,color:#ffffff,stroke-width:2px
    classDef process fill:#27272a,stroke:#a1a1aa,color:#ffffff
    classDef output fill:#292524,stroke:#22c55e,color:#ffffff,stroke-width:2px
    classDef route fill:#292524,stroke:#eab308,color:#ffffff,stroke-width:2px

    class A input
    class B,D,E,F,G process
    class I,J,K output
    class L route
```

### What improves?

1. **Better visual balance:** Uses the available width instead of leaving large empty spaces.
2. **Clear model integration:** Shows the 2D surface model and 1D drainage network exchanging water.
3. **Separate outputs:** Alerts, What-if and Streets appear as three distinct modules.
4. **Routing visibility:** Flood-safe routing is shown as a separate output.
5. **Professional appearance:** Different colours distinguish input, processing, outputs and routing.

**My recommendation:** Use this Mermaid version instead of the ASCII diagram. It will look much cleaner in your GitHub README while preserving your actual architecture and workflow.
```

### Technology Stack

| Category | Technologies |
|:---|:---|
| Programming | Python |
| Backend | FastAPI |
| Numerical Computing | NumPy, SciPy |
| AI / Deep Learning | PyTorch (training only) |
| Mapping | Leaflet |
| Automation | GitHub Actions |
| Deployment | Vercel |

### Hosting and Deployment

**Free, always-on hosting architecture:**

- GitHub Actions runs the model on a schedule and publishes forecasts and route data to GitHub Pages.
- The website runs on Vercel (FastAPI).
- GitHub's free scheduler can run hours late.
- When the last live forecast has ended, the dashboard clearly indicates that the data is out of date instead of presenting it as live.

---

## 🗺️ 07. Data Sources

The system combines multiple geospatial, meteorological and infrastructure datasets.

| Data Source | Purpose |
|:---|:---|
| GCC Storm-Water Drain Survey | Drainage infrastructure |
| GCC / SECON Ward Base Maps (92 sheets) | Manhole and drain digitisation |
| GEDTM30 and Copernicus COP30 DEM | Terrain elevation |
| OpenStreetMap | Roads, waterways and buildings |
| Chennai Basin Drainage Maps | Drainage network information |
| ERA5 Reanalysis | Historical rainfall training data |
| Open-Meteo | Weather and rainfall data |
| OpenWeather | Current weather and weather map tiles |
| Chennai Historical Flood Records (2015) | Flood validation |

For complete dataset information, refer to **[DATA_SOURCES.md](DATA_SOURCES.md)**.

---

## 💻 08. Run Locally

### Prerequisites

- Python installed.
- Git installed.
- Required API keys (where applicable).

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Mubeenunnisa/NowCasting-Drainage
```

**2. Navigate to the project directory**

```bash
cd DrainAge
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Start the application**

```bash
python app/main.py
```

**5. Open the application**

```text
http://localhost:8000
```

### Environment Configuration

Copy `.env.example` into `.env` and configure the required variables.

| Variable | Purpose |
|:---|:---|
| `OPENWEATHER_API_KEY` | Current weather and weather map tiles |
| `OPENTOPOGRAPHY_API_KEY` | `scripts/fetch_dem.py` only |
| `DEM_SOURCE` | Optional: `GEDTM30`, `COP30` or `tiles` |

**Note:** The first startup builds the drain network, terrain and coupled model, which takes a few minutes. Subsequent startups take seconds.

---

## 🧪 09. Testing

Install development dependencies:

```bash
pip install -r requirements-dev.txt
```

Run the test suite:

```bash
pytest
```

Run tests against the real Chennai dataset:

```bash
pytest -m city
```

**Test coverage includes:**
- Mathematical and hydrological formulas.
- Synthetic terrain scenarios.
- Web application layer.
- Real Chennai city data.

---

## 🌍 10. Live Demo

Experience street-level flood prediction and flood-safe navigation through our live prototype.

<p align="center">
  <a href="https://street-level-flood-forecasting.vercel.app">
    <img src="https://img.shields.io/badge/OPEN_LIVE_PROTOTYPE-Click_Here-success?style=for-the-badge&logo=vercel" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/Mubeenunnisa/NowCasting-Drainage">
    <img src="https://img.shields.io/badge/VIEW_SOURCE_CODE-GitHub-black?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center">
  <b>DRAIN OUT – Making Chennai's Streets Flood-Ready.</b>
  <br/>
  Predict. Prepare. Navigate Safely.
  <br/><br/>
  <i>Developed by Team Tech Sprints | SIH 2025 | SIH26085</i>
</p>
