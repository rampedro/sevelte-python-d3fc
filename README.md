# Svelte, FastAPI, and Interactive Data Visualization

A local full-stack dashboard prototype that connects CSV-backed FastAPI endpoints to a Svelte interface using MapLibre GL, D3, D3FC, and Deck.gl. The included data covers world cities, monthly sales, stock prices, and population trends.

The project emphasizes readable data flow and component boundaries: the browser requests JSON from a local Python API, each visualization consumes a focused endpoint, and the Svelte route switches between map, chart, and overlay views.

## Current architecture

```mermaid
flowchart LR
    A[CSV datasets<br/>backend/data] --> B[FastAPI routes]
    B -->|HTTP JSON| C[Svelte route]
    C --> D[MapLibre GL map]
    C --> E[D3 and D3FC charts]
    C --> F[Deck.gl overlay]
    D --> G[Browser interaction]
    E --> G
    F --> G
```

## Implemented data views

- **World city map:** population-scaled MapLibre circles with hover and click popups
- **Sales charts:** D3FC/SVG visualizations of sample monthly sales and profit data
- **Stock visualization:** a mapped or overlay view backed by `stock_prices.csv`
- **Population trends:** D3 and SVG line/point charts grouped by country

The source components are in `frontend/src/lib/components/`, and tab selection is controlled in `frontend/src/routes/+page.svelte`.

## Setup and run

### Requirements

- Python 3.8 or later
- Node.js 18 or later
- npm

Create the Python environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r backend/requirements.txt
npm --prefix frontend ci
```

Start the local backend and frontend with the checked-in launcher:

```bash
./start.sh
```

The launcher finds available ports from 8000 and 5173, starts Uvicorn, writes `VITE_API_URL` to `frontend/.env`, and starts Vite. Use the URLs printed in the terminal. Stop both processes with `Ctrl+C`.

## Sample API input and output

Request the city dataset from the backend port printed by `start.sh`:

```bash
curl http://localhost:<backend-port>/api/cities
```

Illustrative response:

```json
[
  {
    "name": "New York",
    "latitude": 40.7128,
    "longitude": -74.006,
    "population": 8336817,
    "country": "USA"
  }
]
```

Available endpoints:

```text
GET /api/cities
GET /api/sales
GET /api/stock-prices
GET /api/population
```

## Development checks

```bash
npm --prefix frontend run check
npm --prefix frontend run build
```

Backend checks are not currently automated in this repository. Before exposing the demo, verify the API contract, CSV parsing, CORS policy, and frontend build in the target environment.

## HCI and visual analytics design

The interface should keep each view legible, operable from the keyboard, and available as more than a visual-only representation. For future refinement:

- Keep the active tab, selection, and hover state visible through text or icons as well as color.
- Add visible, keyboard-operable filters and reset controls for map, chart, and population views.
- Pair SVG/D3 chart details with a compact data table or accessible summary.
- Use direct labels for key values instead of relying only on legends or hover tooltips.
- Preserve reduced-motion behavior and avoid decorative animation in data updates.
- Use the Cyber-Gold/Emerald-Leaf palette for selected values and status accents, with strong neutral backgrounds and sufficient contrast. Glassmorphism or shimmer should be restrained and never used to communicate data validity or loading failure.

For larger datasets, move dense point rendering to Canvas or WebGL with Deck.gl and retain a DOM/SVG fallback for accessible exploration. A D3/WebGL split may work well: D3 handles scales, labels, and interactions; Deck.gl handles high-density spatial rendering.

## Proposed developer observability view

A production-grade implementation could expose API latency and data quality alongside visualization status:

```mermaid
flowchart LR
    A[CSV or source event] --> B[FastAPI ingest and validation]
    B --> C[Typed JSON response]
    C --> D[Svelte data store]
    D --> E[Map and chart components]
    D --> F[Validation and freshness panel]
    F --> G[Human operator review]
    E --> G
```

The observability panel could show row counts, schema failures, stale timestamps, endpoint latency, and missing geographic coordinates. It should provide plain-language status and a downloadable diagnostic table in addition to any graphical summary.

## Project layout

- `backend/main.py` — FastAPI application and CSV-backed endpoints
- `backend/data/` — checked-in sample datasets
- `frontend/src/routes/` — Svelte route and tab shell
- `frontend/src/lib/components/` — map and chart components
- `start.sh` — local development launcher

## Deployment note

This repository is configured for local development. The API allows cross-origin requests from all origins and the launcher binds Uvicorn to `0.0.0.0`. Before deployment, add environment-specific CORS policy, authentication if needed, input and schema validation, logging, and production server settings.

## License

See [LICENSE](LICENSE).
