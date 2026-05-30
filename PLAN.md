# PLAN — Architecture & Project Plan

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   CLI (main.py)                     │
│   argparse / prompt_toolkit REPL                    │
└────────────┬────────────────────────────────────────┘
             │ command + user text
             ▼
┌─────────────────────────────────────────────────────┐
│               Agent Orchestrator                    │
│   router.py — classifies intent, selects handler   │
└──────┬──────────────┬──────────────────┬────────────┘
       │              │                  │
       ▼              ▼                  ▼
 translator.py   solver.py          chat.py
 (FR-1)          (FR-2 / FR-3)      (FR-4)
       │              │                  │
       └──────────────┴──────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│              Prompt Builder (prompts.py)            │
│   Assembles system prompt + conversation history    │
│   Injects chain-of-thought instructions on demand  │
└────────────────────────┬────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│         Anthropic SDK  (claude-sonnet-4-6)          │
│   Streaming  •  Prompt Caching  •  Tool Use (opt.)  │
└─────────────────────────────────────────────────────┘
```

---

## Components

### Frontend — CLI
- `main.py`: Entry point, REPL loop, color output via `rich`.
- `cli.py`: Argument parsing (`argparse`), command routing.

### Backend / Agent Logic
- `router.py`: Classifies incoming text as `translate | solve | chat`.
- `translator.py`: Builds translation prompt, calls API, parses output.
- `solver.py`: Builds step-by-step prompt with chain-of-thought.
- `chat.py`: Manages conversation buffer, general Q&A.
- `prompts.py`: All system and user prompt templates (single source of truth).
- `history.py`: In-memory conversation store (circular buffer, 10 turns).

### API Layer
- `api_client.py`: Thin wrapper around `anthropic.Anthropic`, handles streaming, retries, caching headers.

### Testing
- `tests/` — pytest suite covering prompt builders and mock API responses.

---

## Data Flow (single request)

```
1. User types:  solve "Find roots of x²-5x+6"
2. cli.py       → parses command = "solve", text = "Find roots…"
3. router.py    → confirms intent = SOLVE
4. solver.py    → calls prompts.py → builds [system_prompt + cot_instruction + user_text]
5. api_client.py→ POST to Anthropic with prompt-cache header on system block
6. API streams  → tokens printed in real time via rich.Live
7. solver.py    → parses final answer, formats output
8. history.py   → appends turn to buffer
9. CLI          → renders colored output
```

---

## Tools & Technologies

| Layer | Technology | Reason |
|-------|-----------|--------|
| Language | Python 3.11 | Async support, wide library ecosystem |
| LLM API | Anthropic claude-sonnet-4-6 | Strong reasoning + translation |
| SDK | `anthropic` (official) | Native streaming + caching |
| CLI rendering | `rich` | Color, panels, markdown in terminal |
| Config | `python-dotenv` | Secure API key loading |
| Testing | `pytest` + `pytest-mock` | Standard, CI-friendly |
| Packaging | `pyproject.toml` / `pip` | Simple install |

---

## Development Phases

### Phase 0 — Setup (Day 1)
- Repo structure, virtual env, dependencies, `.env` template.

### Phase 1 — Core API Client (Day 1–2)
- `api_client.py` with streaming + retry logic.
- Smoke test against live API.

### Phase 2 — Prompt Engineering (Day 2–3)
- Write and iterate system prompts for translation and solving.
- Enable prompt caching on system block.

### Phase 3 — Feature Handlers (Day 3–5)
- Implement `translator.py`, `solver.py`, `chat.py`.
- Wire into `router.py`.

### Phase 4 — CLI & UX (Day 5–6)
- `main.py` REPL, color output, `--explain` flag.

### Phase 5 — Testing & Docs (Day 6–7)
- Unit + integration tests.
- README, inline docstrings.

---

## Risks & Limitations

| Risk | Likelihood | Mitigation |
|------|-----------|-----------|
| API rate limits during demo | Medium | Exponential backoff; cache system prompt |
| Translation errors for rare languages | High | Clearly document supported languages |
| Hallucination in math solver | Medium | Add verification step; advise user to check |
| High API cost during testing | Medium | Use `haiku` model for tests; mock in CI |
| No offline mode | High | Document requirement; future: local model |
