# AGENTS.md

## Cursor Cloud specific instructions

### Overview
This repo (`ai-hedge-fund`) has three parts that share one root Poetry environment:
- CLI / core engine: `src/` (LangGraph agents, `src/main.py`, backtester).
- Web app: `app/backend` (FastAPI) + `app/frontend` (React + Vite).
- `v2/`: work-in-progress quant package (no runnable service).

Python is managed with Poetry (root `pyproject.toml`); the frontend uses npm (`app/frontend`). The environment already has Poetry installed and on `PATH` (symlinked into `/usr/local/bin`), Python 3.12 (satisfies the `^3.11` constraint), and Node 22.

### Running services (dev mode)
Both web-app services must run on their default ports because the frontend calls the backend at `http://localhost:8000` and the backend CORS allowlist only permits `http://localhost:5173` / `http://127.0.0.1:5173`.

- Backend (port 8000), run from the repo root so `app.backend` imports resolve:
  `poetry run uvicorn app.backend.main:app --reload --host 127.0.0.1 --port 8000`
- Frontend (port 5173): `cd app/frontend && npm run dev`
- API docs: `http://localhost:8000/docs`. SQLite DB (`app/backend/hedge_fund.db`) is auto-created on backend startup — no migration step needed to boot.

The `app/run.sh` helper also starts both, but it is interactive (prompts to install Poetry) and tries to open a browser, so prefer the explicit commands above in headless/cloud runs.

### Lint / test / build
- Python lint: `poetry run flake8 src v2 app` (repo has no flake8 config, so default rules flag many pre-existing whitespace/style issues — non-blocking).
- Python format check: `poetry run black --check .` / `poetry run isort --check .` (black line-length is 420).
- Python tests: `poetry run pytest`. The suite in `tests/` (backtesting, cache, rate limiting) passes offline. The `v2/data/test_client.py` tests hit the live Financial Datasets API and require `FINANCIAL_DATASETS_API_KEY` + network; they fail with "No prices for ..." when the key is absent (expected, not a setup problem).
- Frontend lint: `cd app/frontend && npm run lint` (reports many pre-existing mixed-tabs/spaces errors — non-blocking).
- Frontend build: `cd app/frontend && npm run build` (tsc + vite build).

### Gotchas
- Case-sensitive filesystem: `app/frontend/src/components/` contains both a `Layout.tsx` file and a `layout/` directory. Imports that reference `./components/Layout` must match the exact case, otherwise Vite resolves to the `layout/` directory (which has no index) and the build fails only on Linux. Keep import case exact.
- Running an actual hedge-fund analysis (CLI `src/main.py`, or the web app's Run action) requires at least one LLM provider key (e.g. `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GROQ_API_KEY`, `DEEPSEEK_API_KEY`) set in the root `.env` or via the app's Settings page. Building/saving flows in the UI works without any keys.
- Free tickers (AAPL, GOOGL, MSFT, NVDA, TSLA) work without `FINANCIAL_DATASETS_API_KEY`; any other ticker needs that key.
- Ollama is optional (only for local models); the backend logs a harmless "Ollama is not installed" message on startup.
