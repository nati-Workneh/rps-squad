# RPS Squad

A tactical browser-based Rock-Paper-Scissors game where two squads fight on a grid board — player vs computer. Built as a full-stack project by Team 10.

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React + TypeScript + Vite | Game UI, board rendering, animations |
| Backend | Python + FastAPI | Game logic, move validation, AI opponent |
| Testing | Vitest + Playwright + pytest | Unit, integration, and E2E tests |
| Infra | Docker + docker-compose | One-command deployment |

---

## Project Structure

```
frontend/
  app/                    ← Vite entry point
  modules/
    shared/src/           ← Types, constants, utils
    game/src/
      components/         ← GameScreen, GameBoard, BoardCell, UnitSprite, Sidebar
      hooks/              ← useGame
backend/
  python_api/
    app.py                ← FastAPI routes
    config.py             ← Board constants
    tests/                ← pytest suite
assets/                   ← Audio and image assets
docs/                     ← PRD, architecture, sprint notes
tests/                    ← Playwright E2E tests
```

---

## Key Features

- **Tactical grid board** — units move and battle on a 2D grid
- **RPS combat system** — Rock beats Scissors, Scissors beats Paper, Paper beats Rock
- **AI opponent** — computer-controlled enemy squad with game logic in FastAPI
- **Animated sprites** — character jump and battle animations
- **Full test coverage** — unit tests (Vitest), backend tests (pytest), E2E tests (Playwright)
- **Docker-ready** — deploy the full stack with a single command

---

## Getting Started

### Local Development

```bash
# Terminal 1 — Backend
python -m uvicorn backend.python_api.app:app --host 127.0.0.1 --port 8000 --reload

# Terminal 2 — Frontend
npm --prefix frontend/app install   # first time only
npm --prefix frontend/app run dev
# → http://localhost:5173
```

### Docker (full stack)

```bash
docker-compose up --build
# → http://localhost
```

---

## Running Tests

```bash
# Frontend unit tests + coverage
npm --prefix frontend/app run test

# Backend tests
python -m pytest backend/python_api/tests/ -v

# E2E tests (both servers must be running)
npx playwright test
```

---

## Environment Variables

Copy `.env.example` to `.env` and fill in values as needed.

| Variable | Description | Required |
|----------|-------------|----------|
| `ANTHROPIC_API_KEY` | Enables Claude-powered squad generation | Optional |
| `BACKEND_URL` | Backend URL for nginx routing | Optional |
