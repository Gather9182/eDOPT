<div align="center">
  <img
    src="assets/edopt-repository-banner.png"
    alt="eDOPT Electric Depot Optimization Tool repository banner"
    width="100%"
  />
</div>

<br>

<div align="center">

# eDOPT

**Electric Depot Optimization & Planning Tool**

A web-based research prototype for analyzing electricity procurement and charging schedules in battery-electric bus depots.

[![License](https://img.shields.io/badge/License-Non--Commercial-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-green.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF.svg)](https://vitejs.dev/)
[![SMARD](https://img.shields.io/badge/Prices-SMARD%20AT-orange.svg)](https://www.smard.de/)
[![aWATTar API](https://img.shields.io/badge/API-aWATTar%20Market-orange.svg)](https://www.awattar.at/)
[![Open-Meteo API](https://img.shields.io/badge/API-Open--Meteo%20Weather-skyblue.svg)](https://open-meteo.com/)
[![PuLP Solver](https://img.shields.io/badge/Solver-PuLP%20MILP-purple.svg)](https://coin-or.github.io/pulp/)

[Research Context](#research-context) • [Purpose and Scope](#purpose-and-scope) • [Main Functions](#main-functions) • [Architecture](#architecture) • [Quick Start](#quick-start) • [License](#license)

</div>

---

## Research Context

eDOPT was originally developed by **Martin Pfeiffer, MSc. BSc.** as the software artifact of the master's thesis:

> *Electricity Procurement Cost Minimization for Depot Charging of Electric Buses: An Optimization-Based Decision-Support Framework*

The thesis was conducted at the **Vienna University of Economics and Business (WU Vienna)**, within the **Institute for Data, Energy, and Sustainability (IDEaS)** at the Department of Information Systems and Operations Management.

Academic supervision was provided by **Behnam Zakeri, DSc.**, with **Dr. Amin Anjomshoaa** as co-supervisor. The project was developed in cooperation with the **ÖBB Open Innovation** and **Postbus GmbH**. The industry partners contributed to the underlying problem definition, provided operational context and case-study data, and supported the applied development of the framework.

The repository contains the original thesis-based decision-support tool and its subsequent development. Confidential operational data used in the Wels case study are not included.

### Development after the thesis

**The current repository has evolved beyond the version used in the master's thesis. All updates described in the recent development work were introduced after completion of the thesis.** These include the expanded charging-location and switching rules, optional charging trips, refined route diagnostics, historical price caching and averaging, flat-rate analysis and comparisons, parallel Daily Cyclic analysis with PV/BESS and cached historical weather, and the revised results, progress and export interfaces.

The feature descriptions and usage instructions below document the current application. They must not be interpreted as a list of features implemented or evaluated in the thesis. The thesis findings refer to the implementation, assumptions and case-study runs used at that time; subsequent enhancements are further developments and are not retroactively part of its empirical evaluation.

---

## Purpose and Scope

Electric bus depots must supply the energy required by their fleets within charging windows defined by fixed vehicle circulation plans. At the same time, charging is constrained by vehicle availability, battery limits, charger capacity, and the depot grid connection. When electricity prices vary over time, the allocation of charging demand across feasible periods can influence procurement costs.

eDOPT represents this problem as a mixed-integer linear programming model. The model determines charging schedules within the available depot windows while respecting bus-level and depot-level constraints. Optional scenario extensions include photovoltaic generation and a stationary battery energy storage system.

The tool is intended for:

- scenario analysis and research
- evaluation of charging schedules under time-varying electricity prices
- comparison of charge-on-arrival and optimized charging strategies
- analysis of PV and BESS integration under defined assumptions
- preparation of operational cost estimates for further planning or investment analysis

The tool is **not** a real-time charging controller. It does not communicate with physical chargers, modify vehicle timetables, or provide a complete investment appraisal. Results depend on the uploaded operational data and the selected technical, economic, and infrastructure assumptions.

---

## Main Functions

### Optimization and route feasibility

| Feature | What it provides |
| :--- | :--- |
| **MILP smart charging** | PuLP/CBC schedules charging power under the configured operational and infrastructure constraints. |
| **Route energy checks** | Distinguishes timetable feasibility from feasibility including Start SoC = End SoC; identifies trip-energy and final-energy shortfalls under the current assumptions. |
| **Battery and SoC policies** | Battery capacity, efficiency, initial/final energy, operating SoC limits and readiness requirements. |
| **SoC-dependent charging power** | Optional configurable percentage bands relative to the available charger power, with bus and location limits still enforced. |
| **Run controls** | Configurable solver time limits, live backend status, cancellation and retained partial long-term results. |

### Timetables and charging infrastructure

| Feature | What it provides |
| :--- | :--- |
| **Vehicle circulation import** | Compatible Excel timetables become bus-specific availability windows and trip-energy profiles, with worksheet/day filters and vehicle-group settings. |
| **Multiple charging locations** | Independent site grid limits, connector counts, charger ratings and aggregate charging-power limits. |
| **Switching restrictions** | No-switch windows preserve parked connections; arrivals may use a free socket and timetable departures remain possible. |
| **Optional charging trips** | The solver can select charging detours during timetable breaks, accounting for travel time, distance, energy and shared infrastructure. |
| **Route exclusions and diagnostics** | Explicit exclusions retain their cause: energetic proof, missing charging availability or manual exclusion. |

### Prices, local generation and storage

| Feature | What it provides |
| :--- | :--- |
| **Austrian market prices** | SMARD AT with persistent cache by default; aWATTar as an explicit alternative and optional Energy-Charts access for remaining historical gaps. |
| **Price averaging and components** | Selectable 15/30/60-minute averaging plus configurable procurement fees, taxes and VAT. |
| **Flat-rate analysis** | A fixed EUR/kWh price in every time slot while all operating constraints remain active. |
| **Additional arrival comparison** | Optional flat-rate valuation alongside the existing charge-on-arrival comparison in market-price runs. |
| **PV and stationary BESS** | Baseline, PV, BESS and combined PV+BESS scenarios, including curtailment and storage operation. PV/BESS are assigned to one energy site. |
| **Historical weather cache** | Explicit ERA5 or ECMWF IFS selection through Open-Meteo, reusable raw weather and traceable Daily Cyclic PV profiles. |

### Long-term analysis, results and export

| Feature | What it provides |
| :--- | :--- |
| **Flexible simulation** | Sequential chunks with inherited bus energy and connector states. |
| **Daily Cyclic simulation** | Repeated daily timetable with daily bus/BESS energy equality, up to four independent day jobs after verification, and clearly marked incomplete dates. |
| **Interactive results** | Charging profiles, SoC trajectories, prices, costs and source flows; absolute-kWh daily energy mix with source visibility and synchronized zoom. |
| **Grouped model information** | Collapsed **Analysis details & checks** group containing individual diagnostic cards and comparison limitations. |
| **Complete analysis package** | Background ZIP/CSV export of saved results, settings, exact requests and evidence, with progress and cancellation. |
| **Long-term route summary** | Excel-compatible route CSV with distance, vehicle group, feasibility, energy and charging locations. PDF reporting is currently disabled. |

---

## Simulation Modes and Current Limits

### Choose a simulation mode

| | Short-Term | Long-Term / Flexible | Long-Term / Daily Cyclic |
| :--- | :--- | :--- | :--- |
| **Calculation** | One configured horizon | Sequential chunks | One complete 24-hour solve per supported historical date |
| **Scenarios** | Baseline, PV, BESS, PV+BESS; comparison options in the UI | Selected scenario | Baseline, PV, BESS or PV+BESS; Compare All is not supported |
| **Bus boundary** | Daily Start SoC = End SoC for complete cyclic 24-hour runs | Energy and connections inherited by the next chunk | Start SoC = End SoC every day; connector continuity checked |
| **BESS boundary** | Configured horizon assumptions | Existing Flexible storage behavior | Final energy equals the same configured initial energy every day |
| **Execution** | One horizon | Chunks run in sequence | Verified reference day, then up to four independent day jobs |
| **Calendar** | Configured horizon | Configured date range and chunks | Same daily timetable on every date; both endpoints included |

**Daily Cyclic scope:** independent daily solutions are not a global annual optimum. BESS energy is
not shifted between independent dates. Temperature-dependent BESS derating, overnight optional
charging visits and calendar-specific weekday/holiday timetables are not supported in this mode.

### Parallel execution and incomplete dates

| Topic | Behavior |
| :--- | :--- |
| **Worker limit** | Minimum of the selected count, backend CPU/RAM capacity and `EDOPT_DAILY_WORKERS`, capped at four. |
| **Reference day** | Must prove repeatable necessary midnight connector states before independent jobs start. |
| **Serial fallback** | May be necessary for model continuity even with free RAM. The actual reference-day error and measured capacity are shown separately; inactive saved PV/BESS settings do not affect the proof. |
| **Solver timeout** | Configured under **Advanced Solver Settings**. More workers do not shorten an individual solve. Running optimization can be cancelled. |
| **DST dates** | Europe/Vienna 23/25-hour transition days are skipped and clearly marked. |
| **Failed dates** | Each retains its reason; remaining dates continue. Completed partial results open in Results. |
| **Totals and comparisons** | Only completed dates contribute to costs, energy, peaks and comparisons. No zero replacements or extrapolation to a full year. |
| **Optional retry** | Targets remaining historical-input gaps after the first pass; does not relax infeasible solver constraints. |

### Prices and flat-rate comparisons

| Setting | Behavior |
| :--- | :--- |
| **Market source** | Applies across simulation modes. SMARD AT is the default; aWATTar is an explicit alternative. |
| **Remaining historical gaps** | Energy-Charts can be enabled in the SMARD access path. Original source intervals and provenance are retained. |
| **Averaging window** | Duration-weighted 15/30/60-minute spot-price averages. Solver time step and cached original prices are unchanged. |
| **Availability** | Incomplete coverage remains visible. Future day-ahead prices may not yet be published; no repeated-day replacement is generated. |
| **Flat-rate main analysis** | Enter EUR/kWh; existing fees and taxes are added. Every time slot uses the same price and no market-price download is required. All operating constraints remain active; charging times may be non-unique. |
| **Additional flat-rate comparison** | A market-price run can separately value the existing charge-on-arrival schedule at a flat rate, retaining the original arrival comparison. Disabled for flat-rate main runs. |
| **Invalid arrival reference** | Explicitly non-comparable when the reference schedule violates operating conditions. |

### Historical weather and PV/BESS

Both weather models are accessed through **Open-Meteo Archive**. Select a model, check its coverage
or load missing data. Runs also prepare missing weather automatically.

| Weather model | Coverage / freshness | Cache behavior |
| :--- | :--- | :--- |
| **ERA5 — default** | Reanalysis with approximately five days archive delay | Cached separately by model and location |
| **ECMWF IFS** | Historical model archive from 2017, with more recent coverage | Requires its own preparation; existing ERA5 data remains reusable |

- **Transparent availability:** the UI distinguishes cached dates, loading, incomplete dates, archive cutoffs and provider errors. Current/recent days may still lack hourly observations.
- **No implicit substitution:** no automatic model mixing or fabricated replacement irradiance.
- **One energy site:** PV and stationary BESS supply only their assigned charging location; they cannot supply other sites.
- **Reproducible Daily PV:** raw irradiance/temperature is reusable after changing PV capacity. Daily requests record source/model, timestamps, units and snapshot evidence.

The Daily Cyclic PV approximation is:

```text
PV kW = installed kWp × irradiance W/m² / 1000 × performance ratio
```

The performance ratio defaults to **0.85**. This horizontal-irradiance model does not represent
orientation, shading or cell temperature and does not normalize output to the selected period's
peak. Existing Short-Term and Flexible PV generation paths are unchanged.

<details>
<summary><strong>Cache paths, persistence and deployment</strong></summary>

| Setting | Default / purpose |
| :--- | :--- |
| `EDOPT_PRICE_CACHE_PATH` | `backend/data/historical_prices.sqlite3`; persistent historical price observations. |
| `EDOPT_WEATHER_CACHE_PATH` | `backend/data/historical_weather.sqlite3`; persistent raw weather per location/model. |
| `EDOPT_DAILY_WORKERS` | Backend worker ceiling, capped at four and reduced by measured resource capacity. |

- **Local data:** root `data/` holds operational inputs and exports; these are not needed to start the application and are excluded from Git.
- **Generated caches:** `backend/data/` is also excluded from Git. Local caches are reused after restart.
- **Deployment:** set cache paths to files on a persistent mounted volume. Deployment persistence cannot be inferred automatically.
- **Cancellation:** a shared preparation job may finish in the background after a user stops waiting.

</details>

### Export formats

| Export | Contents / availability |
| :--- | :--- |
| **Complete Analysis Package — ZIP** | Saved results, settings, exact archived requests, input evidence and detailed CSV tables. Daily runs also include historical weather and BESS start/end checks. |
| **Route Summary — CSV** | Available on Results and Export for long-term analyses; Excel-compatible, with the fields below. |
| **PDF report** | Currently disabled. |

**Route Summary columns:** route ID · vehicle group · scheduled diesel-equivalent distance · electric
distance including selected charging detours · electrical feasibility · grid energy · semicolon-separated
charging sites · energy-source explanation.

Exports run in a browser worker to keep the page responsive, with progress and cancellation.
PV/BESS assignments in route summaries are documented allocations, not per-bus metering. Only
evaluated days contribute; year-labelled columns do not imply extrapolation of missing dates.

### Detailed documentation

| Topic | Reference |
| :--- | :--- |
| Daily PV/BESS, weather provenance and boundaries | [Daily Cyclic energy](docs/daily-cyclic-energy.md) |
| Day workers and midnight checks | [Daily Cyclic parallelization](docs/daily-cyclic-parallelization.md) |
| Price sources, cache and coverage | [Historical price cache](docs/historical-price-cache.md) |
| Fixed prices and arrival comparisons | [Flat-rate analysis](docs/flat-rate-analysis.md) |
| Route feasibility and exclusion causes | [Route validation](docs/route-validation.md) |
| Switching locks and arrivals | [Charging lock arrivals](docs/charging-lock-arrivals.md) |
| Route-level long-term accounting | [Long-term route summary](docs/long-term-route-summary.md) |
| Export responsiveness and cancellation | [Background export](docs/background-export.md) |

---

## Architecture

The application follows a modular client-server architecture:

```text
┌───────────────────────────────────────────────────────────────────┐
│                    React + Vite Web Interface                     │
│        Input configuration, scenario setup, charts, tables        │
└─────────────────────────────────┬─────────────────────────────────┘
                                  │ REST API (JSON)
┌─────────────────────────────────▼─────────────────────────────────┐
│                         FastAPI Backend                           │
│       Request handling, preprocessing, external data services     │
└─────────────────────────────────┬─────────────────────────────────┘
                                  │ Model data and constraints
┌─────────────────────────────────▼─────────────────────────────────┐
│                       MILP Model with PuLP                        │
│            Charging, grid, PV, BESS, and SoC constraints          │
└─────────────────────────────────┬─────────────────────────────────┘
                                  │ CBC solver
┌─────────────────────────────────▼─────────────────────────────────┐
│                    Structured Results and Exports                 │
│       Costs, charging schedules, SoC profiles, energy flows       │
└───────────────────────────────────────────────────────────────────┘
```

The frontend is responsible for user interaction and result presentation. The backend prepares uploaded data, retrieves external inputs where required, constructs the selected optimization scenario, executes the solver, and returns structured results.

---

## Quick Start

### Prerequisites

- **Node.js** 20.19+ (20.x) or 22.12+ and **npm** (Vite 8 requirement)
- **Python** 3.10 or higher
- Windows for the provided `.cmd` setup and start scripts

### 1. Installation

Clone the repository and run the provided dependency installer:

```bash
git clone https://github.com/Gather9182/eDOPT.git
cd eDOPT
install_dependencies.cmd
```

The script creates the backend virtual environment and installs the frontend and backend dependencies.

Manual installation is also possible:

```bash
# Frontend
cd frontend
npm install
cd ..

# Backend
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Running the Application

Start the frontend and backend using:

```bash
start_all.cmd
```

The default local services are:

- **Frontend:** [http://localhost:5173](http://localhost:5173)
- **Backend:** [http://localhost:8000](http://localhost:8000)
- **API documentation:** [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Repository Structure

```text
eDOPT/
├── backend/
│   ├── app/
│   │   ├── main.py                  # FastAPI entry point and API endpoints
│   │   ├── models.py                # Request and response data models
│   │   ├── services/
│   │   │   ├── solver.py            # MILP model and optimization logic
│   │   │   ├── price_service.py     # Electricity price retrieval and processing
│   │   │   ├── historical_prices.py # Strict historical price preparation
│   │   │   ├── historical_weather.py # Cached ERA5/IFS and Daily PV profiles
│   │   │   └── pv_service.py        # Legacy Short-Term/Flexible PV profiles
│   │   └── utils/
│   │       ├── excel_processor.py   # Vehicle circulation plan processing
│   │       └── excel_exporter.py    # Result export generation
│   └── requirements.txt             # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── pages/                   # Main application views
│   │   ├── components/              # Interface components and charts
│   │   ├── services/                # Backend API client
│   │   └── App.jsx                  # Application state and routing
│   ├── package.json                 # Frontend dependencies and scripts
│   └── vite.config.js               # Vite configuration
├── assets/
│   └── edopt-repository-banner.png  # README and repository banner
├── install_dependencies.cmd         # Dependency installation script
├── start_all.cmd                    # Frontend and backend launcher
├── start_backend.cmd                # Backend launcher
├── start_frontend.cmd               # Frontend launcher
├── LICENSE                          # License terms
└── README.md                        # Repository documentation
```

---

## Workflow

1. **Upload operational data:** Provide a compatible vehicle circulation plan or use the included non-confidential example input.
2. **Configure and continue:** Configure import options, vehicle types and charging locations, then click **Continue to Settings**. The current timetable is processed and applied automatically before navigation; generating a preprocessing preview is optional.
3. **Configure the depot:** Define vehicle assumptions, charger capacity, charging sockets, grid connection limits, and state-of-charge requirements.
4. **Configure prices:** Select time-varying or fixed electricity prices and define additional variable procurement components.
5. **Select a scenario:** Run the optimized baseline, PV, BESS, or combined PV-BESS model.
6. **Execute the optimization:** Solve the configured model and review solver and feasibility information.
7. **Analyze the results:** Inspect charging schedules, state-of-charge profiles, costs, grid imports, PV utilization, and BESS operation.
8. **Compare and export:** Compare scenarios and export relevant result data.

---

## Data Availability and Reproducibility

### Timetable import and synchronization

1. **Choose a worksheet and operating days.** The import summary reports retained/excluded rows. For `Mo-Do Schule`, all operating-day labels are selected by default.
2. **Configure vehicle types and locations.** A preprocessing preview is optional; vehicle specifications are editable immediately after upload.
3. **Select Continue to Settings.** The current Excel source is processed with all current settings, returned bus profiles are applied, and optimization settings open. There is no separate timetable-apply step.
4. **Review errors before continuing.** Processing errors keep the input screen open with an explanation. Malformed times cause an error; a notation such as `00:19[+1]` retains its day offset.

| Persistence / synchronization | Behavior |
| :--- | :--- |
| **Original Excel source** | Retained locally in browser storage so location/vehicle edits regenerate profiles, including after reload. Projects predating source caching may require one re-upload. |
| **Price assumptions** | Saved as edited and applied when fetching prices. A newly selected market date is synchronized on Continue if not already applied. |
| **Timetable reprocessing** | Uses current mappings and specifications, and clears prior route exclusions so corrected routes are reconsidered. |

<details>
<summary><strong>Distance conventions and vehicle-group overrides</strong></summary>

Select the distance convention explicitly and check it against the source export.

| Mode | Interpretation |
| :--- | :--- |
| **Previous detection** | Original Wels interpretation. |
| **Metres / kilometres** | All unlabelled values use the selected unit. |
| **Mixed export** | Fractional values and integers below the configured threshold are kilometres; integers at/above it are metres. |

With threshold **50**, `21` means **21 km**, `94` means **94 m**, and `86.16` means **86.16 km**.
Explicit `m`/`km` suffixes take precedence in the explicit modes.

- **Vehicle-type override:** applies one configured type to every trip of an Umlauf.
- **First-type option:** takes the label before the first slash (`NGB/RB12` → `NGB`); consumption and battery specifications use that resulting type.
- **Explicit per-Umlauf choice:** takes precedence over the first-type option and retains its selected label.

</details>

### Route validation and exclusions

**Run Check** distinguishes an energetically feasible timetable from one that also satisfies
**Start SoC = End SoC**. Passing an optimistic individual-route check does not prove fleet feasibility
under shared connectors and switching rules.

| Diagnostic / action | Interpretation |
| :--- | :--- |
| **`BUS_ENERGY_INFEASIBLE`** | Energetic proof only under current model assumptions, with a specific trip-minimum or final-energy shortfall. Numerical tolerances handle small deficits without hiding genuine infeasibility. |
| **`NO_CHARGING_AVAILABILITY`** | Warning; may indicate a missing charging-site assignment. Alone, it does not prove a route is undrivable. |
| **Explicit exclusion** | Offered where applicable; records energetic proof, missing availability or manual exclusion as the cause. |
| **Remaining fleet** | Unrelated errors still block optimization; at least one route must remain included. Imported routes and their settings are retained. |

### Optional charging trips during timetable breaks

The solver can choose charging detours within actual pauses between fixed movements. Original route
movements and their energy remain unchanged. New workbooks start with optional trips **disabled**.

<details>
<summary><strong>Mapping worksheet and connection configuration</strong></summary>

The optional **Mapping Lademöglichkeiten** worksheet is read automatically during upload. The source
workbook is not edited.

| Column / input | Meaning |
| :--- | :--- |
| `Haltestelle`, `Ladestandort` | Required stop and charging destination. |
| `Hinweg`, `Rückweg` | Required outward/return travel times in minutes, e.g. `15 min`. |
| `Hinweg (km)`, `Rückweg (km)` | Optional distance columns; otherwise enter distances under **Ladeorte & Sperrzeiten → Zusätzliche Lademöglichkeiten mit Hin- und Rückfahrt**. |
| **Missing distance** | Remains missing; affected connections are skipped with an explanation. A zero-minute link defaults to zero kilometres. |

1. Enable optional trips and link each destination to an existing physical charging site.
2. Review suggested assignments: zero-minute mappings to depot A/E nodes can suggest a site automatically. Shared destinations use the same connector, power and grid limits.
3. Edit stop nodes, site assignments, outward/return times and distances as needed.
4. Set minimum charging time, buffer per direction, minimum net battery-energy gain and minimum power during counted slots. Minimum time and buffer can also be overridden per connection.
5. Optionally restrict transfer windows; an empty window list allows driving throughout the day.

</details>

<details>
<summary><strong>Detour feasibility, accounting and horizon boundaries</strong></summary>

| Rule | Model behavior |
| :--- | :--- |
| **Visit generation** | Continue to Settings regenerates candidates from gaps between fixed movements. |
| **Selection** | Solver chooses whether to visit and when to depart/return; at most one destination per pause. |
| **Pause fit** | Both travel legs and minimum charging duration must fit. Durations round up, pause boundaries inward to the time grid. |
| **Energy** | Both legs count only when selected. The bus must already have enough energy to reach the charger; net gain is after travel consumption and charging losses. |
| **Counted charging time** | Only slots at/above the configured minimum power count toward minimum charging duration. |
| **During travel** | No charging and no occupation of the original connector. |
| **Switching locks** | Site locks and arrival rules apply; optional departures cannot bypass a lock. |
| **Reference comparison** | Charge-on-arrival does not use optional trips. Single-run audit inputs record realized transfer energy/trips while retaining original reference inputs. |
| **Non-cyclic chunks** | Visits must finish within the chunk. Cross-chunk visits are omitted rather than leaving unfinished travel or losing energy; choose a longer continuous chunk for midnight-spanning breaks. |
| **Cyclic single-day horizons** | Can support overnight visits across the repeating boundary; **Daily Cyclic long-term analysis currently excludes overnight optional visits**. |
| **Result evidence** | Results and Excel/JSON exports show chosen departures, charger arrival, return, extra distance and travel energy. |

</details>

### Charging sites, presence and switching windows

1. Enable separate locations under **Ladeorte & Sperrzeiten**.
2. Import suggested A/E node pairs or add sites manually, then assign every timetable node belonging to each physical site. Suggestions are candidates, not evidence of installed infrastructure.
3. Use **Ausgewählte A/E-Knoten übernehmen** to transfer only nodes selected in the Umlaufplan selector. Existing capacities/windows remain; missing nodes join matching sites without duplicates.
4. Enter actual connector counts, per-connector power, aggregate charging power and grid limits. Intermediate stops do not require A/E trip markers.
5. Continue to Settings regenerates the timetable after mapping changes.

| Infrastructure rule | Behavior |
| :--- | :--- |
| **Site limits** | Each separate location uses its own grid, aggregate-power and connector limits. Legacy global limits apply to single-site mode, not as an additional multi-site cap. |
| **Charging availability** | Only full slots within a stay, without driving overlap. Every positive-duration movement, including type B, blocks charging. |
| **Physical presence** | Includes partial boundary slots, preventing socket reassignment before departure. |
| **Repeated timetable** | Includes arrivals after midnight; does not select different Monday/Tuesday or public-holiday timetables. |
| **Energy-site assignment** | PV and stationary BESS belong to one location and cannot supply other sites. |
| **Infeasible site model** | Reported as failure; no legacy heuristic fallback, because it cannot represent physical connections. |
| **Charge-on-arrival** | Uses the same site/connection rules. Unmet operating requirements invalidate the cost comparison. |
| **Export evidence** | Site power, grid import, occupied connectors, bus connection schedules and site settings appear in Results and Excel exports. |

<details>
<summary><strong>No-switch windows and midnight connection continuity</strong></summary>

| Situation | Behavior |
| :--- | :--- |
| **Window definition** | Multiple daily windows, including midnight-spanning windows; equal start/end blocks switching all day. |
| **Parked connected bus** | Keeps its connector even at zero charging power. |
| **Power allocation** | Depending on configured lock mode, power remains optimized or is distributed as evenly as possible across chargeable buses within configured power/SoC limits. |
| **New arrival** | May connect to a free socket; cannot displace another parked bus or manually disconnect before the lock ends. |
| **Timetable departure** | Always permitted. |
| **Boundary within a slot** | Switching is conservatively blocked for that slot. |
| **Connector identity** | Interchangeable within a site; connectors at one site share the same power rating. |
| **Repeated full-day horizon** | Overnight connections remain consistent across the horizon boundary. |
| **Sequential long-term chunks** | Carry connection states and bus SoC into the next chunk. |

</details>

### Focused verification

Use the checks relevant to a changed feature rather than running every regression module by default.

<details>
<summary><strong>Daily PV/BESS checks and frontend build commands</strong></summary>

From `backend`, using PowerShell:

```powershell
$env:PYTHONPATH='.;tests'
.venv\Scripts\python.exe -m unittest test_historical_weather test_daily_energy
```

From `frontend`:

```bash
node --test tests/dailyEnergy.test.mjs tests/dailyParallel.test.mjs
npm run build
```

Other regression modules are in `backend/tests` and `frontend/tests`.

</details>

---

## Source Data

The original vehicle circulation plan used for the Wels case study is not included because it contains depot-specific operational information provided by the industry partners. The exact empirical case study therefore cannot be reproduced from this repository alone.

A non-confidential example input is provided to demonstrate the input structure and application workflow. The tool can also be applied to other compatible vehicle circulation plans. Depending on the data source, depot identifiers, operating-day filters, vehicle assumptions, and scenario parameters may need to be adjusted.

Electricity price and weather-related inputs can be retrieved from external services integrated into the application. Availability, formats, and values returned by these services may change over time.

---

## Methodological Notes

The optimization results should be interpreted as scenario-based outputs under the selected assumptions. In particular:

- the vehicle circulation plan is treated as fixed
- charging is optimized only within the derived availability windows
- the model uses deterministic input data for each optimization run
- results depend on the selected planning horizon and end-of-horizon requirements
- PV and BESS scenarios represent operational energy flows, not complete investment cases
- capital expenditure, financing, maintenance, degradation, and replacement costs are outside the model scope
- PV export and BESS electricity sales are not represented in the current formulation

The current implementation includes diagnostic functions and subsequent extensions for scenario exploration. The thesis results refer to successful runs of the MILP formulation and implementation used for the thesis. They do not constitute validation of features introduced after its completion.

---

## License

The repository is provided for non-commercial academic, research, educational, and evaluation purposes under the terms stated in the [LICENSE](LICENSE) file.

Commercial use, redistribution as part of a paid service, or incorporation into commercial software requires prior written permission from the author.

---

## Acknowledgements

The original thesis project was developed at WU Vienna under the supervision of **Behnam Zakeri, DSc.**, with **Dr. Amin Anjomshoaa** as co-supervisor.

The practical problem setting and case-study context were developed in cooperation with the **ÖBB Open Innovation** and **Postbus GmbH**. Particular thanks are due to **Jan Hilmar, PhD**, and **Felix Grossar, MA**, for their guidance, operational insights, and support with the case-study data.

<div align="center">
  <sub>Thesis-based tool and subsequent development by Martin Pfeiffer, MSc. BSc. | Original thesis: WU Vienna, in cooperation with ÖBB Open Innovation and Postbus GmbH</sub>
</div>
