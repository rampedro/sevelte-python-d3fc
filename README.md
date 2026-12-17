# Svelte + FastAPI Interactive Data Dashboard

A local dashboard prototype that combines a FastAPI backend serving CSV-backed JSON endpoints with a Svelte frontend for interactive maps and charts. The checked-in sample datasets cover cities, sales, stock prices, and population.

## Architecture

```mermaid
flowchart LR
    A[CSV files<br/>backend/data] --> B[FastAPI routes<br/>/api/cities, /api/sales, etc.]
    B -->|JSON over HTTP| C[Svelte frontend]
    C --> D[MapLibre map]
    C --> E[D3FC charts]
    C --> F[Deck.gl overlay]
```

## Requirements

- Python 3.8 or later
- Node.js 18 or later
- npm

## Quick start

From the repository root:

```bash
git clone https://github.com/rampedro/sevelte-python-d3fc.git
cd sevelte-python-d3fc

python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
python -m pip install -r backend/requirements.txt
npm --prefix frontend ci
./start.sh
```

The startup script selects available local ports, starts the API and frontend, and writes the selected API URL to `frontend/.env`. Use the URLs printed by the script. Stop both processes with `Ctrl+C`.

## API example

The API reads the checked-in CSV files and returns JSON. With the backend running, request the cities endpoint (replace the port with the one printed by the startup script):

```bash
curl http://localhost:<backend-port>/api/cities
```

Example record:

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

Other available endpoints are `GET /api/sales`, `GET /api/stock-prices`, and `GET /api/population`.

## Project layout

- `backend/main.py` — FastAPI application and CSV-backed endpoints
- `backend/data/` — sample CSV datasets
- `frontend/src/routes/` — Svelte pages
- `frontend/src/lib/components/` — map and chart components
- `start.sh` — local development launcher

## Development

Install backend and frontend dependencies using the commands above. For frontend checks, run:

```bash
npm --prefix frontend run check
npm --prefix frontend run build
```

## Deployment note

This repository is configured as a development demo: the API currently allows cross-origin requests from any origin and binds to `0.0.0.0` in the launcher. Add environment-specific CORS restrictions, authentication, and production server settings before exposing it beyond a trusted local environment.

## License

See [LICENSE](LICENSE).
