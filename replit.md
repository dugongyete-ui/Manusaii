# AI Manus - Replit Setup

## Overview
AI Manus adalah sistem AI Agent yang memungkinkan user berinteraksi dengan AI agent yang dapat:
- Browse web (via Chromium dalam sandbox)
- Execute shell commands
- Manage files
- Perform web search (Bing)
- Real-time visualization via VNC/noVNC
- MCP (Model Context Protocol) support

## Architecture
- **Frontend**: Vue 3 + Vite (port 5000)
- **Backend**: FastAPI (port 8000)
- **Sandbox**: FastAPI + Supervisord + Chrome + Xvfb (port 8080)
- **Database**: MongoDB Atlas (cloud)
- **Cache/Queue**: Redis Labs (cloud)

## Tech Stack
- **Backend**: Python 3.11, FastAPI, MongoDB (Atlas), Redis, Beanie ODM
- **Frontend**: Vue 3, TypeScript, Vite, Tailwind CSS, noVNC, Monaco Editor, vue-i18n
- **Sandbox**: Supervisord, Xvfb, Chromium, x11vnc, websockify, socat, Playwright
- **AI/LLM**: Pollinations AI API (https://text.pollinations.ai/v1) - OpenAI-compatible, free
- **Auth**: Local JWT auth (email + password)

## Services / Workflows
1. **Start application** (Frontend) - port 5000, webview
   - Script: `start_frontend.sh`
   - Proxies `/api` requests to backend on port 8000
   - Vite config: `frontend/vite.config.ts` with `allowedHosts: 'all'`

2. **Backend** - port 8000, console
   - Script: `start_backend.sh`
   - Config: `backend/.env`
   - API prefix: `/api/v1/`

3. **Sandbox** - port 8080, console
   - Script: `start_sandbox.sh`
   - Uses supervisord config: `sandbox/supervisord-replit.conf`
   - Auto-kills orphaned uvicorn processes on port 8080 at startup

## Configuration (backend/.env)
- `API_KEY=pollinations` (dummy key - Pollinations API doesn't require real key)
- `API_BASE=https://text.pollinations.ai/v1` (Pollinations API endpoint)
- `MODEL_NAME=openai` (model name for Pollinations)
- `MONGODB_URI=mongodb+srv://...` (MongoDB Atlas)
- `REDIS_HOST=redis-16364.c279.us-central1-1.gce.cloud.redislabs.com`
- `REDIS_PORT=16364` (non-SSL port)
- `REDIS_SSL=false`
- `SANDBOX_ADDRESS=127.0.0.1` (local sandbox)
- `AUTH_PROVIDER=local`
- `LOCAL_AUTH_EMAIL=admin@example.com`
- `LOCAL_AUTH_PASSWORD=admin123`
- `JWT_SECRET_KEY=Namakamusiapa123`

## Login Credentials
- Email: admin@example.com
- Password: admin123

## Key API Endpoints
- Auth Status: `GET /api/v1/auth/status`
- Auth Login: `POST /api/v1/auth/login` (body: `{email, password}`)
- Create Session: `PUT /api/v1/sessions`
- Session Chat: `POST /api/v1/sessions/{id}/chat` (body: `{message}`, SSE stream)
- List Sessions: `GET /api/v1/sessions`
- Files: `POST /api/v1/files/upload`

## Bug Fixes Applied
1. **Vite Host Blocking** (`frontend/vite.config.ts`): `allowedHosts: true` (boolean) to allow all Replit domains — fixes "Blocked request" error when accessing from external domains
2. **Blank Page - Critical Fix** (`frontend/vite.config.ts`): Removed `@novnc/novnc` from `optimizeDeps.exclude`. The novnc library is CommonJS (CJS), not ESM. When excluded from Vite's pre-bundler, browsers can't load it (no `require()`/`exports` in browser). Since `MainLayout.vue → TakeOverView.vue → VNCViewer.vue → @novnc/novnc` is an eager import chain, the CJS module caused the entire app to fail silently → blank page.
3. **Agent Service NullPointerError** (`backend/app/application/services/agent_service.py`): Fixed `message[:50]` to `(message or '')[:50]` to handle optional `None` message
4. **Sandbox Port Conflict** (`start_sandbox.sh`): Added `pkill -f "uvicorn.*8080"` to clean orphaned sandbox processes before restart
5. **Sandbox NullPointerError** (`backend/app/domain/services/agent_task_runner.py`): Added null checks for `shell_result.data` and `file_read_result.data` when sandbox returns 400/404 errors — fixes `'NoneType' object has no attribute 'get'` crash
6. **Sandbox Wrong Home Dir** (`sandbox/app/services/shell.py`): Fixed default `exec_dir` fallback — if `~` expands to a non-existent path (e.g., `/home/ubuntu`), now falls back to `/home/runner` then `/`. Also handles tilde expansion for user-supplied paths.
7. **AI System Prompt** (`backend/app/domain/services/prompts/system.py`, `execution.py`, `agent_task_runner.py`): Updated all `/home/ubuntu` references to `/home/runner` so the AI uses the correct working directory from the start
8. **CRITICAL: Tool Name Corruption** (`backend/app/infrastructure/external/llm/openai_llm.py`): Pollinations.ai proxy API was returning malformed tool call function names like `file_write?commentary=...<|end|><|start|>assistant`. Fixed by regex sanitizing — extract only `[a-zA-Z_][a-zA-Z0-9_]*` from raw name. Also removed `parallel_tool_calls=False` (not supported by all API providers).
9. **CRITICAL: response_format + tools conflict** (`backend/app/infrastructure/external/llm/openai_llm.py`): When `tools` are provided, `response_format=json_object` is now suppressed. Sending both simultaneously confused the pollinations.ai model, causing it to output JSON inside tool call parameters → malformed tool names. System prompt already instructs model to output JSON when done with tools.
10. **Tool Calling Logic** (`backend/app/domain/services/agents/base.py`): Added graceful handling for unknown tool names — instead of crashing with ValueError and killing the task, the error is logged and a failure tool response is sent back to the LLM so it can recover.
11. **Rate Limit (429) Handling** (`backend/app/infrastructure/external/llm/openai_llm.py`): Added specific RateLimitError catch with 30-second wait between retries (instead of exponential backoff starting from 1s). Pollinations.ai limits 1 queued request per IP.
12. **Planner Conversational Logic** (`backend/app/domain/services/prompts/planner.py`): Added explicit rule — if user's message is purely conversational (greetings, small talk, simple questions), return empty steps `[]` and answer directly in the `message` field. Prevents AI from creating unnecessary file/shell steps for simple messages.
13. **Deployment Config** (`start.sh`, `.replit`): Updated `start.sh` to use supervisord-based sandbox startup (with Xvfb/Chrome/VNC). Configured `vm` deployment target pointing to `bash start.sh`.
14. **CRITICAL: Deployment Build Fix** (`build.sh`): Changed `pip install` to `pip install --user` for both backend and sandbox deps. The Replit Nix store (`/nix/store/...`) is read-only — plain `pip install` causes "Permission denied (os error 13)" during deployment build stage. Using `--user` writes packages to `~/.local/lib/python3.11/site-packages/` which is writable. Also added `npm run build` step to pre-build the frontend.
15. **Production Frontend Serving** (`start.sh`, `frontend/vite.config.ts`): Updated `start.sh` to use `vite preview` (serves the pre-built `dist/` folder) when a production build exists, falling back to dev server otherwise. Added `preview` section to `vite.config.ts` with same proxy and host config as `server` section.
16. **Deployment Target** (`.replit`): Changed from broken `cloudrun` target (wrong run command `python3 $file`) to `vm` target with `build = ["bash", "build.sh"]` and `run = ["bash", "start.sh"]`.
17. **Startup Stability** (`start.sh`): Added backend health-check wait loop (polls `/api/v1/auth/status` up to 30s), extended sandbox wait to 60s with clearer logs, added cleanup for more orphaned processes on startup.
18. **Dependency Sync Fix** (`sandbox/requirements.txt`): Added missing `supervisor>=4.3.0` and `websockify>=0.13.0` — these are Python packages required to run the sandbox (supervisord + VNC proxy). Were in `pyproject.toml` but missing from `sandbox/requirements.txt`, so `build.sh` wasn't installing them.
19. **pyproject.toml Sync** (`pyproject.toml`): Fixed `pyjwt[crypto]>=2.8.0` (was missing the `[crypto]` extra needed for RS256 support). `pyproject.toml` now serves as the combined manifest of all backend + sandbox Python deps.
20. **setup.sh Refactor** (`setup.sh`): Replaced hardcoded inline package list with `pip install --user -r requirements.txt` references — now automatically stays in sync with `backend/requirements.txt` and `sandbox/requirements.txt`. Added `--user` flag to avoid Nix store permission errors.
21. **File Cleanup**: Removed unused files — `main.py` (root stub), `package.json` (root, frontend has its own), `package-lock.json` (root), `mockserver/` directory (dev mock server, not used in Replit workflows).
22. **CRITICAL: Removed pyproject.toml + uv.lock from root**: Replit's deployment auto-detects any `pyproject.toml` at root and runs `uv pip install --system` BEFORE the custom `build.sh` runs. Since the Nix store is read-only, this caused "exit status 2" build failure. Fix: delete `pyproject.toml` and `uv.lock` from root. `build.sh` already handles deps via `backend/requirements.txt` and `sandbox/requirements.txt` directly — `pyproject.toml` was redundant.

## Per-User Isolation (Important!)

Sessions are **fully isolated per user** at the data layer:
- Each user gets their own sessions (filtered by `user_id` in MongoDB)
- JWT authentication required for all session operations
- Users cannot access each other's session history/files

**Sandbox limitation in Replit**: The sandbox service (Xvfb + Chrome + VNC, port 8080) is a **single shared instance** in the Replit environment (no Docker per-session). This means:
- Multiple concurrent users share the same visual desktop and file system
- Shell commands from different sessions may interfere on the file system
- For true isolation, the original Docker-per-session design is required (not available in Replit)
- Best practice: use for single-user or low-concurrency scenarios in Replit deployment

## AI Chat Flow (SSE)
1. Login → GET access_token
2. PUT /api/v1/sessions → get session_id
3. POST /api/v1/sessions/{session_id}/chat with `{"message": "..."}` → SSE stream
4. SSE events: `title`, `message`, `plan`, `step`, `tool`

## Startup Order
Start in this order: Sandbox → Backend → Frontend (Start application)

## Dependencies
- Python: fastapi, uvicorn, openai, pydantic, motor, pymongo, beanie, redis, playwright, markdownify, mcp, pyjwt, supervisor, websockify
- Node: vue, vite, axios, @novnc/novnc, monaco-editor, vue-router, vue-i18n, vue-gtag, lucide-vue-next
- System (Nix): chromium, xorg.xorgserver, x11vnc, socat
