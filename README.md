# Arena

A **reusable 3D agent-operations environment**. A WebGL "diorama" where you watch
and drive a cohort of AI agents: see each group's live status, read each agent's
self-authored witty status line, open a full breakdown, assign tasks, approve/deny
its proposals, run it, and work the client pipeline its Executor builds.

Arena is **project-agnostic**. It renders whatever an `AgentSource` adapter reports.
**The Gym** is tenant #1; adding another project (a trading bot, a venture) later is
one new adapter — zero UI changes.

## Architecture

```
backend/  FastAPI, project-agnostic
  arena/adapters/base.py   AgentSource interface + DTOs (the stable contract)
  arena/adapters/gym.py    GymAdapter — reads/writes gym.db, runs agents via subprocess
  arena/app.py             REST API (every route takes a {project} id)
frontend/ Vite + React + React Three Fiber
  src/three/Scene.jsx        the room, group zones/banners, mode switch
  src/three/Avatar.jsx       procedural low-poly robot (no model assets)
  src/three/AgentStation.jsx pad + avatar + label + queue badge
  src/three/WalkControls.jsx first-person free-roam (pointer lock + drag fallback)
  src/pages/                 Overview (3D) · Agents · AgentDetail · Pipeline · Results
```

## The 3D environment

**Two camera modes**, switched with the toggle top-left of the Overview:

- **🛰 Orbit** — the diorama vantage. Drag to orbit, scroll to zoom, click a robot
  to open its panel. Azimuth is clamped so labels never mirror.
- **🚶 Walk** — first-person free-roam. **WASD/arrows** move, **Shift** runs, and you
  look around with the mouse; movement is clamped to the room. Two look paths:
  *pointer lock* (crosshair in the middle, click to inspect whatever you're aiming
  at, ESC frees the mouse) where the browser allows it, and an automatic
  *drag-to-look* fallback (drag rotates, click selects) where it doesn't — some
  embedded/iframed browser panes refuse the Pointer Lock API, so Arena detects the
  refusal and degrades instead of trapping you in a dead mode.

**Agents are robots, not nodes.** `Avatar.jsx` builds each one procedurally from
primitives — torso tinted by its group accent, a visor + halo + chest light in the
live status color, an idle bob and arm swing that speed up while the agent is
running (and a drooping head when it errored). Each role carries its tool:

| Agent | Accessory |
|---|---|
| Scout | head antenna with a pulsing tip |
| Gatekeeper | shield |
| R&D | wrench |
| Inspector | magnifying glass |
| Coach | clipboard |
| Executor | briefcase + tie |

The room itself is walkable: solid floor, perimeter walls, a cove light strip, and
each group's zone marked by both a floor label (for orbit) and a hanging overhead
banner (readable at eye level while walking).

**Data flow:** the frontend polls `/api/gym/*`; the adapter reads `gym.db`
read-only for views and read-write for actions, and shells out to Gym's own venv
(`python -m gym.run --agent X`) to run an agent. Adapters never import Gym's Python
package — they talk to its data + CLI, which keeps projects decoupled.

## The four pages

- **Overview** — 3D diorama. Agents are glowing cores grouped by stage (Discovery /
  Build / Direction / Growth), colored by status (ok/running/idle/error) with queue
  badges. Click one → side panel with its witty quote, current task, and metrics.
- **Agents** — index of every agent with its quote + status.
- **Agent detail** — run history, outputs, **assign a task**, **approve/deny** the
  items awaiting you (proposals/ideas/products), and **run the agent**.
- **Pipeline** — the Executor's client board: researched leads with personalized
  outreach drafts, moved through `lead → contacted → replied → demo → negotiation →
  paid`. Tracks "N / 3 secured".
- **Results** — every product with quality score, verdict, and deployment status.

## What was added to Gym (additive, non-breaking)

- `agent_status` table + `gym/quotes.py`: each agent authors a witty status line at
  the end of every run (LLM when a funded key is set, heuristic otherwise).
- `tasks` and `leads` tables for owner tasks and the Executor pipeline.
- `gym/agents/executor.py`: the 6th agent (Growth). Derives an ICP from each shipped
  product's `go-to-market.md`, drafts researched target profiles + outreach, and
  builds the pipeline. **Guardrail:** it never contacts anyone, creates accounts, or
  moves money — it researches and drafts; you send and mark stages. "Secured" = a
  lead you've marked `paid`.

## Run it

```bash
# 1) backend (its own venv)
cd backend
python3 -m venv .venv && ./.venv/bin/pip install fastapi uvicorn
./.venv/bin/python -m uvicorn arena.app:app --port 8000

# 2) frontend (Vite proxies /api -> :8000)
cd ../frontend
npm install
npm run dev            # http://localhost:5173
```

## LLM (real reasoning + witty quotes)

Arena reuses Gym's provider. Gym is set to Anthropic (`config/gym.yaml`,
`ANTHROPIC_API_KEY` in `Gym/.env`); until the account has credits it runs in
heuristic mode (templated quotes/drafts) and **auto-upgrades** the moment it's
funded — verify with `cd ../Gym && ./.venv/bin/python -m gym.cli check --live`.

## Roadmap

1. ~~Free-roam 3D + avatars~~ **Done** — Walk mode and procedural robots (above).
2. **More projects** — a `BrimstoneAdapter`, venture adapters, and a project switcher
   in the top bar; the backend already keys everything by project.
3. **Live updates** — swap polling for websockets/SSE so runs animate in real time.
4. **Richer Executor** — real lead-sourcing from public directories (still HITL send),
   reply tracking, and per-venture Executors once the ventures are productized.
5. **More world** — agents that walk between stations when they hand work off,
   collision on the station pads, and a minimap for the walk view.

---

_Source code is private. This repository is a public write-up of what the project does, how it's built, and the decisions behind it — not the implementation._
