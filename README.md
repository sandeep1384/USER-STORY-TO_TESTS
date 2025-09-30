# User Story → Test Cases (Generate App)

This repository contains a small web app that generates test cases from user stories using an LLM backend. It has a frontend (Vite + React + TypeScript) and a backend (Express + TypeScript) which calls an LLM service.

This README explains how to run the project locally, where to put the logo image, and describes the features added (category checkboxes, test count, Add/reset, and LLM `note` handling).

## Prerequisites

- Node.js (>=16) and npm installed
- A working LLM API key (configured in the root `.env` as `groq_API_KEY`) if you want full end-to-end LLM generation. The project includes a Groq client that relies on these env vars.

## Project structure (important paths)

- `frontend/` — Vite + React app
  - `frontend/src/App.tsx` — main UI (story form, categories, testCount, results)
  - `frontend/.env` — frontend environment (overrides API base URL for dev)
  - `frontend/src/assets/logo.png` — place your top-center logo here
- `backend/` — Express server + prompt builder
  - `backend/src/prompt.ts` — builds the LLM prompt (now accepts `testCount`)
  - `backend/src/routes/generate.ts` — POST `/api/generate-tests`
  - `backend/.env` or root `.env` — backend environment (PORT, groq API keys)

## Key features (implemented)

- Categories (Positive / Negative / Edge Cases) checkboxes in the UI.
- Choose the number of test cases to generate (`testCount`). The UI provides a numeric input (1–20).
- `Add` button (clears the form). It now shows a confirmation before clearing.
- When `testCount` is provided, the backend prompt requests exactly that number; if the LLM cannot produce as many, it should return as many as it can and include a top-level `note` explaining why.
- The frontend displays that `note` as a yellow banner above the results.

## Environment variables

At the repository root there's a `.env` used by the backend. Example keys used in this project:

```
PORT=8090
CORS_ORIGIN=http://localhost:5173
groq_API_BASE=https://api.groq.com/openai/v1
groq_API_KEY=YOUR_GROQ_API_KEY
groq_MODEL=openai/gpt-oss-120b
```

Frontend also has `frontend/.env` which may set `VITE_API_BASE_URL` (defaults to `http://localhost:8081/api` if absent). In this repo the frontend `.env` is configured to `http://localhost:8090/api` to match the root `.env`.

## How to run (development)

Open two terminals (PowerShell) — one for backend, one for frontend.

Backend (dev):

```powershell
cd "C:\user-story-to-tests\backend"
npm install
npm run dev
```

Frontend (dev):

```powershell
cd "C:\user-story-to-tests\frontend"
npm install
npm run dev
```

Open the app: http://localhost:5173/

Health check (backend):

```
http://localhost:8090/api/health
```

If the frontend shows `failed to fetch` when trying to call `/generate-tests`, ensure:

- The backend dev server is running and logging startup messages.
- `VITE_API_BASE_URL` in `frontend/.env` matches the backend address (e.g., `http://localhost:8090/api`).
- CORS is configured (development mode allows origins by default in the dev server changes included in this repo).

## Where to place the logo

Put the logo image file at:

```
frontend/src/assets/logo.png
```

Vite imports use that path; if the file is missing the UI will show a simple inline SVG fallback.

Recommended size: height up to ~96px; the CSS will scale it responsively.

## API contract (client → backend)

POST `/api/generate-tests`

Body (JSON):

```json
{
  "storyTitle": "...",
  "acceptanceCriteria": "...",
  "description": "...",
  "additionalInfo": "...",
  "categories": ["Positive","Negative","Edge"],
  "testCount": 5
}
```

Response (example):

```json
{
  "cases": [ { "id": "TC-001", "title": "...", "steps": ["..."], "expectedResult": "...", "category": "Positive" } ],
  "note": "LLM could only produce 3 cases because input was too narrow",
  "model": "...",
  "promptTokens": 0,
  "completionTokens": 0
}
```

The `note` field is optional and used to explain why fewer cases were produced than requested.

## Development notes / troubleshooting

- If you edit `backend/src/prompt.ts`, remember the prompt instructs the LLM to return strict JSON. The server expects valid JSON and will return a 502 on malformed responses.
- If the frontend cannot resolve `/src/assets/logo.png` during the build, ensure the file exists and Vite dev server is running.
- On Windows, if port 8090 appears busy, find the PID using `netstat -ano | findstr 8090` and terminate the process if needed (example: `taskkill /PID 12345 /F`).

## Tests and validation

Basic builds have been validated locally:

```powershell
cd frontend
npm run build

cd ../backend
npm run build
```

Both should complete without TypeScript errors.


