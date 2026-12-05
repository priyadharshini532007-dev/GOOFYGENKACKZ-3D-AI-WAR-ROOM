# ProofStrike — Autonomous Team of AI Problem-Solvers (Clash of Clans AI War Room)

**A multi-agent AI War Room where specialized agents scout bases, debate battle tactics, verify upgrades, and guide live
Clash of Clans play.**

> **This material is unofficial and is not endorsed by Supercell.**

[![CI](https://github.com/priyadharshini532007-dev/ProofStrike-/actions/workflows/ci.yml/badge.svg)](https://github.com/priyadharshini532007-dev/ProofStrike-/actions/workflows/ci.yml)

## The problem

Playing Clash of Clans well means mastering **two different games at once**:

1. **Live tactical execution** in raids and Clan Wars: reading enemy layouts, funneling troops, timing spells and hero
   abilities.
2. **Long-term resource management** between battles: juggling Builders, Laboratory timers, hero upgrades and storage
   caps.

A single AI chatbot cannot safely handle both. It hallucinates bad pathing on a war base, forgets your real troop levels,
or tells you to put your Archer Queen into a 7-day upgrade right before Clan War League.

## Our answer: a coordinated team of specialized agents

ProofStrike is a **War Room of specialized AI agents** that **analyze, debate and verify** the best course of action for
both live battles and everyday village progression. No agent's statement reaches the player until code has re-checked
it against cited evidence.

| Agent in the problem statement | ProofStrike agent | Module | What it does |
|---|---|---|---|
| **Scout Agent** | ARCHER (Scout) | `agents/scout.py`, `vision/` | Maps the enemy war base from a screenshot or video: Scattershots, Infernos, Air Defenses, Clan Castle and every detected building, placed on the 44 x 44 tile grid |
| *(supports the Critic)* | MINER (Trap Prediction) | `agents/trapper.py` | Infers likely trap zones from base geometry; always labelled `inferred`, never stated as fact |
| **Battle Tactician Agent** | GRAND WARDEN (Strategy) | `agents/tactician.py`, `agents/strategy.py` | Proposes the army composition, funneling entry and objectives, checked against army and spell limits and your real troop levels |
| *(spell and hero timing)* | CLOCKTOWER (Timing) | `agents/timing.py` | Turns the plan into a phased timeline: funnel, main push, spell drops, hero abilities; replannable |
| **Critic Agent** | HEADHUNTER (Critic) | `agents/critic.py`, `sim/pathcheck.py` | Double-checks the plan for trap zones and pathing traps by tracing troop paths, raises objections and forces one bounded revision |
| **Upgrade & Economy Agent** | Economy planner | `agents/economy.py`, `agents/build_solver.py` | Reads the village state (Builders, Laboratory, heroes, resources, storage caps), checks the Clan War schedule and builds a prioritized upgrade schedule |
| **Chief Reviewer Agent** | GUARDIAN (Rules) | `agents/reviewer.py`, `core/gate.py`, `agents/verifier.py` | Verifies every claim and every upgrade plan before the player sees it: deterministic rule gate plus an independent second-model vote |
| *(audit trail)* | SCRIBE (Ledger) | `core/ledger.py`, `core/receipt.py` | Records every decision in a tamper-evident SHA-256 hash chain, with receipts the player can re-verify |

The agents **debate**: the Battle Tactician proposes, the Critic objects with evidence, the Tactician revises once, and
the Chief Reviewer decides. Every verdict is one of `VERIFIED`, `REJECTED`, `NEEDS_REVIEW` or `INSUFFICIENT_EVIDENCE`.

```mermaid
flowchart LR
  S[Scout] --> T[Trap Prediction] --> B[Battle Tactician] --> C[Timing] --> K[Critic] --> R[Chief Reviewer] --> L[Ledger]
  K -. "objection: one bounded revision" .-> B
  E[Upgrade & Economy] --> R
```

## Scenario 1: During battle and war prep (Attack Mode)

1. **The player feeds an enemy war base into the War Room**: upload a screenshot or a recorded video of the base and
   pick the enemy Town Hall level (`POST /api/runs`). Names and chat are blurred first (`vision/redact.py`); video is
   read frame by frame with tracking across frames (`vision/video.py`, `vision/track.py`).
2. **The Scout Agent maps out key threats**: a YOLO detector finds Scattershots, Infernos, Air Defenses, the Clan Castle
   and other buildings, and an automatic grid fit places them on tiles (`agents/scout.py`, `vision/grid.py`). Each
   detection becomes a numbered, cited fact with its confidence.
3. **The Battle Tactician Agent proposes the attack**: eight candidate attacks are simulated in the game model
   (`sim/`), ranked by a calibrated estimator, and the best one is presented with army composition, funneling entry,
   objectives and trade-offs (`agents/strategy.py`). The Timing agent then lays out spell timings and hero-ability
   moments (`agents/timing.py`).
4. **The Critic Agent double-checks for trap zones and pathing traps**: it re-traces troop paths against the inferred
   trap zones and the defenses' ranges, recomputes the rules behind each claim, and lists the plan's risks
   (`agents/critic.py`, `sim/pathcheck.py`). A serious objection sends the plan back for one revision.
5. **The Chief Reviewer verifies**: only claims that code can recompute from the cited facts are marked `VERIFIED`
   (`core/gate.py`); model-written claims also need a vote from a second, different AI provider (`agents/verifier.py`).
6. **The player gets an annotated attack blueprint and live raid callouts**: a 3D or 2D base map with threats, trap
   zones, funnel and deployment path; a timeline that can be replanned; and a verified callout script played step by
   step during the raid (`GET /api/runs/{id}/callouts`, `frontend/src/ui/LiveCallouts.tsx`). Every statement links to
   its evidence and a receipt.

**How this answers "hallucinated pathing" and "forgotten troop levels":** troop paths are traced by code, not guessed
by a model; troop, spell, hero and equipment levels come from the official Clash of Clans API or are typed by the player
and stored as cited facts (`sources/account.py`), so the plan can never assume levels the player does not have.

## Scenario 2: During normal village time (Build Mode)

1. **The Upgrade & Economy Agent pulls the village state**: Builders (hours until each is free), the Laboratory, heroes,
   resources and storage caps, typed by the player or read from the official API (`#/village`,
   `POST /api/village/plan`).
2. **It spots idle time**: an idle Laboratory or Builders finishing in 3 hours are scheduled straight away; the plan
   reports idle Builder and Laboratory hours so nothing sits unused (`agents/economy.py: metrics`).
3. **It checks the upcoming Clan War schedule**: war windows come from the current war's battle day in the official API
   or are typed in (`app/village_api.py: war_windows`). A hero upgrade that would overlap a war window is moved to start
   after it, with the reason shown, for example *"moved from 2 h to 50 h so the hero is home for war day"*.
   **This is exactly the "Archer Queen down before Clan War League" mistake, prevented by a hard rule, not by a hint.**
4. **It builds a prioritized upgrade schedule**: OR-Tools CP-SAT solves the schedule with prerequisites, deadlines,
   storage caps and priorities, minimizing missed deadlines first, then weighted finish times
   (`agents/build_solver.py`). It also shows what a naive "ignore the war" plan would have done, for comparison.
5. **The Chief Reviewer verifies and presents it**: GUARDIAN re-checks the hard rules independently (heroes home for every war window, no
   double-booked Builder or Laboratory, prerequisites finished first, every upgrade scheduled once) before the plan is
   shown to the player. Resource shortfalls against what is on hand are reported, not guessed.

## Requirement coverage at a glance

| Problem statement asks for | Status | Where |
|---|---|---|
| Multi-agent War Room with specialized agents | Done: seven pipeline agents plus the Upgrade & Economy agent | `agents/`, `agents/loop.py` |
| Scout enemy base from screenshot or stream | Done for screenshots and recorded video; not a real-time screen capture | `agents/scout.py`, `vision/video.py` |
| Map Scattershots, Infernos, Air Defenses, Clan Castle range | Done | `agents/scout.py`, `rules/rules_pack.yaml` |
| Army composition, funneling entry, spell timings | Done | `agents/strategy.py`, `agents/timing.py` |
| Hero ability timing | Done | `agents/timing.py`, `agents/attack_flow.py` |
| Critic checks trap zones and pathing traps | Done | `agents/critic.py`, `agents/trapper.py`, `sim/pathcheck.py` |
| Agents debate | Done: objection and one bounded revision | `agents/loop.py`, `agents/critic.py` |
| Annotated attack blueprint | Done: 3D War Room and 2D map | `frontend/src/three/`, `frontend/src/fallback/Blueprint2D.tsx` |
| Live raid callouts | Done: verified callout script played during the raid | `app/strategy_api.py`, `frontend/src/ui/LiveCallouts.tsx` |
| Use the player's real troop levels | Done: official API or typed levels as cited facts | `sources/account.py` |
| Idle Laboratory and Builders | Done | `agents/economy.py` |
| Clan War schedule protects heroes | Done: hard rule | `agents/economy.py`, `app/village_api.py` |
| Storage caps | Done | `agents/economy.py` |
| Prioritized upgrade schedule | Done: CP-SAT solver | `agents/build_solver.py` |
| Chief Reviewer verifies before presenting | Done | `agents/reviewer.py`, `core/gate.py` |
| Hero Hall, Blacksmith and magic items | Not modelled yet: hero equipment levels are read, but Blacksmith upgrades and magic items are not scheduled | Roadmap |

**Results:** 20 of 20 planted false claims caught by the Chief Reviewer's gate (`eval/planted_test.py`); detector
mAP50 0.974 (on the training villages, not new bases); automatic grid fit on 36 of 37 held-out screenshots; 221
backend and 148 frontend tests with a 98 % coverage gate. Details: [docs/DATASET_AND_PERFORMANCE.md](docs/DATASET_AND_PERFORMANCE.md).

## Safe by design

Read-only: ProofStrike never taps, automates, overlays or reads game memory, never asks for a game login, and never
promises a win. Unknown rules stay "unknown"; trap zones are always "inferred".

## Technical architecture
```mermaid
flowchart LR
  UI["React + React Three Fiber<br/>3D war room, 2D fallback"] -- "REST /api" --> API["FastAPI (app/)"]
  API -- "SSE /api/stream" --> UI
  API --> LOOP["Fixed-order pipeline (agents/loop.py)"]
  LOOP --> VIS["Redaction, YOLO detector, grid (vision/)"]
  LOOP --> RULES["Sourced Rules Pack (rules/, kb/)"]
  LOOP --> SIM["Game engine in Node (sim/)"]
  LOOP --> LLM["Model router (agents/llm.py)<br/>Groq / Gemini / Ollama"]
  LOOP --> LEDGER[("Proof Ledger<br/>JSONL hash chain + SQLite")]
```

## AI and vision pipeline
Names and chat are blurred, a YOLO11n detector finds buildings, a grid fit places them on 44x44 tiles. The model router
uses Groq, Gemini or a local Ollama, with retries, backoff, reply validation, a cache and usage counts. Without keys the
run still completes from the deterministic parts. The verifier must be a different provider from the proposer.

## Evidence verification
`VERIFIED`, `REJECTED`, `NEEDS_REVIEW`, `INSUFFICIENT_EVIDENCE` (`core/gate.py: status_of`). Evidence that is missing
strikes a claim; stale (account facts older than 7 days, or another screenshot) or contradictory (overlapping buildings
of different classes) evidence downgrades it. `confidence` is the weakest detector confidence the verdict rests on.

## Proof Ledger
Append-only JSONL, each line carrying the SHA-256 of the one before, mirrored in SQLite, re-verifiable in the browser.
That the record was not changed after it was written. Not that the facts were true or the recorder honest.

Earlier design notes: `docs/engineering/`.

## 3D war room
Seven stations that react only to real backend events; a 2D mode (`?mode=2d`) with a map and fact table. The MINER and
CLOCKTOWER stations are simpler procedural shapes.

## Stack
Python 3.13, FastAPI, Pydantic, SQLite, OpenCV, Ultralytics; React 19, TypeScript, Vite, React Three Fiber; Node for the
shared game engine; Blender for the original models.

## Installation
```powershell
pip install -r requirements.txt
```
```powershell
npm --prefix frontend ci
```

## Environment configuration
```powershell
copy .env.example .env
```
All keys are optional: `TACTICIAN_*`, `VERIFIER_*`, `VISION_*`, `COC_API_TOKEN`, `OLLAMA_*`, `LLM_TIMEOUT_S`,
`LLM_MAX_RETRIES`, `PROOFSTRIKE_ALLOWED_HOSTS`. Never commit `.env`. The detector needs `models/detector.pt`
(not committed).

## Running
```powershell
python -m uvicorn app.main:app --port 8000
```
```powershell
npm --prefix frontend run dev
```
Open http://localhost:5173 and create a local profile: a name and a passphrase of at least 8 characters for this app
only. Never use your game password; Proofstrike never asks for a game login.

## API
Interactive reference: http://localhost:8000/docs while the backend runs.

| Route | Purpose |
|---|---|
| `POST /api/session`, `DELETE /api/session` | sign in to (or create) a local profile with its passphrase; sign out everywhere |
| `POST /api/runs` | analyse a screenshot or video (`th_level`, optional `account`, `taps`) |
| `GET /api/stream`, `GET /api/runs`, `GET /api/runs/{id}`, `GET /api/runs/{id}/events` | live events and records |
| `GET /api/runs/{id}/explain`, `/callouts` | reasoning and verified callouts |
| `POST /api/runs/{id}/replan`, `/approval`, `/outcome`, `/baseline` | replan, decide, report, compare |
| `POST /api/facts/{id}/correct` | correct a detection |
| `POST /api/village/plan` | Build Mode |
| `GET/POST /api/worlds...` | simulation worlds |
| `POST /api/ledger/verify`, `GET /api/ledger/lines` | verify the chain |

## Tests and tools
- Tests: `python -m pytest tests_py -q` and `npm --prefix frontend test`
- Lint: `ruff check .` (errors, security rules, complexity at most 15 per function) and `npm --prefix frontend run lint`
  (TypeScript, React hooks, accessibility rules)
- Browser tests: `npm --prefix frontend run e2e` (Playwright, Chromium; first time `npx --prefix frontend playwright
  install chromium`): axe-core with colour contrast on every page and keyboard-only sign-in, against the real backend on
  a throwaway store
- Coverage: `python -m pytest tests_py --cov` and `npm --prefix frontend run coverage`. Both fail below 98 % line
  coverage (`.coveragerc` `fail_under`, `frontend/vite.config.ts` `thresholds`). Left out on purpose, and listed in
  those files: the offline training scripts `vision/train.py` and `vision/prelabel.py`, the two WebGL scenes
  (`src/three/WarRoom.tsx`, `src/game/GameScene.tsx`: a test runner has no GPU, they are checked in the browser), and
  the bootstrap shims `src/main.tsx` and `src/game/planWorker.ts`.
- CI: `.github/workflows/ci.yml` runs lint, type-check, tests with coverage, the browser tests, build, `pip-audit` and `npm audit` on
  every push; Dependabot (`.github/dependabot.yml`) proposes dependency updates weekly
- All checks with timings into `docs/RESULTS.md`: `python tools/run_all_checks.py` (writes only real command output)
- Pre-commit hooks: `pip install pre-commit && pre-commit install` (ruff, YAML, whitespace, private-key check)
- Docker (backend API): see the build and run lines at the top of `Dockerfile`
- Security: see `SECURITY.md`; contributing: `CONTRIBUTING.md`; detector gap: `docs/engineering/DETECTOR_PLAN.md`
- Game engine for the backend: `npm --prefix frontend run build:engine` (bundles `frontend/src/game/sim.ts` to `sim/engine.mjs`; needs Node)
- Rules Pack: `python -m rules.load_rules`
- Planted false claims: `python eval/planted_test.py`
- Ablation: `python eval/ablation.py`
- Results slide: `python eval/make_slide.py`
- Read-only and secrets scan: `python tools/forbidden_scan.py`
- Event coverage: `python tools/event_coverage.py`
- Record a replay: `python tools/record_run.py`
- Tamper demo on a copy of the ledger: `python tools/tamper_demo.py`
- Detector: `python tools/import_coco.py` (public set -> YOLO labels), then
  `python vision/train.py --data data/hf_yolo/data.yaml --base models/yolo11n.pt --epochs 30 --imgsz 640`,
  then `python eval/detector_eval.py --data data/hf_yolo/data.yaml`
- 3D build: `blender -b --factory-startup -P blender/run_all.py -- --stage w9`
- GLB checks: `node tools/glb_check.mjs`

## Security
[SECURITY.md](SECURITY.md) and [docs/SECURITY_AUDIT.md](docs/SECURITY_AUDIT.md). Passphrase sign-in per profile (scrypt,
throttled), sessions that end everywhere on sign-out, owner-only reads with redacted ledger lines for other profiles,
upload and Host checks, an Origin check on every state-changing request, rate limits, security headers (CSP,
COOP/CORP, HSTS over HTTPS), and a strict Content-Security-Policy on the built page: event validation is compiled at
build time, so the page runs without eval. `pip-audit`, `npm audit` and the Bandit rules (ruff `S`) run in CI. Meant
for localhost; not reviewed by a third party.

## Accessibility
[ACCESSIBILITY.md](ACCESSIBILITY.md): 2D mode, keyboard support, live announcements, reduced motion, forced-colours
and more-contrast modes, a title and `main` landmark per page, reflow at 320 px. Checked automatically in a real browser
(axe-core WCAG 2.2 A/AA rules with colour contrast on every page, keyboard-only sign-in, focus visibility). Full WCAG
2.2 AA conformance is not claimed: no screen-reader session has been recorded yet.

## Evaluation results
Detector on 13 test images: precision 0.97, recall 0.934, mAP50 0.974, mAP50-95 0.797 (960 px weights; the test images
show the same villages as the training images, so this is not a measure on new bases). Planted false claims: 20 of 20
caught by the gate. Full tables and timings: [docs/DATASET_AND_PERFORMANCE.md](docs/DATASET_AND_PERFORMANCE.md).
Final scorecard: [docs/FINAL_ENGINEERING_REPORT.md](docs/FINAL_ENGINEERING_REPORT.md).

## Limitations
- Weak detector; no Archer Towers or Walls. The automatic grid fit passes on 36 of 37 held-out screenshots with the
  detector's boxes (`eval/results/grid_fit.json`); the rest need two corner taps. Tile accuracy against hand-placed
  positions is not measured (the dataset has none).
- Trap zones are inferred from geometry, never confirmed.
- Attacks are planned in Proofstrike's own game model. The estimator's held-out error is 5.6 points against that
  model's simulations (`eval/results/estimator_calibration.json`), not against real battles.
- Without a second independent model, model-written claims are never verified.
- Rule values were read from the community wiki on 2026-12-04, not re-checked in game.
- Timers are typed; no sourced upgrade cost or prerequisite data.
- Local passphrases only (no multi-factor sign-in); not production ready.
- Read-only: never taps, automates, overlays or reads game memory.

## Roadmap
Label Archer Towers and Walls and more Town Hall levels; grid positions in the labels to measure tile accuracy;
sourced upgrade data; calibrate trap and strategy estimates on real battle outcomes; a screen-reader audit.

## Screenshots and demo
Renders of the original 3D room are in [art/renders](art/renders/final_overview_01.png). For a demo without a backend
model, choose "watch a recorded run" on the home page (labelled REPLAY; recorded before the seven-agent change).

![War room overview](art/renders/final_overview_01.png)

## Credits

- Public detection datasets (CC BY 4.0): Hugging Face `keremberke/clash-of-clans-object-detection`, and the Roboflow
  Universe "find-this-base" set. Credit to their authors; they are used only for detector training.
- Starting detector weights: Ultralytics YOLO11n (AGPL-3.0), github.com/ultralytics/assets.
- All 3D models are original and built procedurally in Blender for this project. No game assets are used.
- Player data comes from the official Supercell developer API (developer.clashofclans.com), under Supercell's Fan
  Content Policy.

This material is unofficial and is not endorsed by Supercell. For more information see Supercell's Fan Content Policy:
www.supercell.com/fan-content-policy.
