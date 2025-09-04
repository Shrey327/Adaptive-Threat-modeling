# Adaptive Threat Modeler

Continuous, AI-powered, context-aware threat modeling for modern codebases. This project provides:

- Backend (Go/Fiber) for analysis, detection, and reporting
- Frontend (Vite + React + TypeScript + Tailwind) for an interactive UI
- Optional MCP-based analysis helpers (Python / LangChain) under `mcp/`

## Project Structure

```
backend/   # Go Fiber API server (PORT default 8000)
frontend/  # Vite React app with proxy to backend
mcp/       # Optional MCP/agent utilities (Python)
```

## Quick Start

### Prerequisites
- Go 1.21+ (module sets toolchain; target runtime uses PORT 8000 by default)
- Node.js 18+ (for the frontend)
- Python 3.10+ (only if using `mcp/` utilities)

### Backend
1) Install dependencies
```bash
cd backend
go mod tidy
```

2) Configure environment (optional)
```bash
cp env.example .env
# Edit .env as needed (PORT defaults to 8000)
```

3) Run the server
```bash
go run main.go
```

Server runs at `http://localhost:8000` with endpoints like `/health`, `/api/v1/*`.

Docker (optional):
```bash
cd backend
docker build -t adaptive-threat-modeler .
docker run -p 8080:8080 adaptive-threat-modeler
```

### Frontend
The frontend proxies API calls to `http://localhost:8000` in development (see `frontend/vite.config.ts`).

1) Install dependencies and start dev server
```bash
cd frontend
npm install
npm run dev
```

App runs at `http://localhost:3000`.

### MCP (optional)
Utilities and agent examples live in `mcp/`.

- Using `uv`/PEP 621 (preferred):
```bash
cd mcp
uv pip install -e .
python api.py
```

- Using `pip`/requirements.txt:
```bash
cd mcp
pip install -r requirements.txt
python api.py
```

Note: `mcp/api.py` expects the backend reachable at `http://localhost:8000`.

## Key Endpoints (Backend)
- `GET /health` — service health
- `POST /api/v1/analyze/github` — analyze a GitHub repo
- `POST /api/v1/analyze/upload` — analyze a ZIP upload
- `GET /api/v1/analysis/{id}` — get analysis result
- `GET /api/v1/analysis/{id}/status` — poll analysis status

## Configuration
Backend environment variables (see `backend/env.example`):
- `PORT` (default: 8000)
- `TEMP_DIR` (default: /tmp)
- `MAX_FILE_SIZE` (default: 100MB)
- `ALLOWED_ORIGINS` (defaults include `http://localhost:3000`, `http://localhost:5173`)
- Optional: `GITHUB_TOKEN`, etc.

## Development
- Backend: `go test ./...`, `go build -o adaptive-threat-modeler .`
- Frontend: `npm run dev`, `npm run build`, `npm run preview`

## Troubleshooting
- Frontend cannot reach API: ensure backend is on `:8000` and Vite proxy is active.
- CORS in non-dev setups: adjust backend CORS and/or frontend proxy accordingly.
- Docker image exposes `8080` per `backend/Dockerfile` final stage; map accordingly.

## License
Add your license information here.