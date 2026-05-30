# TODO — Task Breakdown

## Setup

| # | Task | Priority | Effort |
|---|------|----------|--------|
| S1 | Create repo structure (`src/`, `tests/`, `docs/`) | High | 15 min |
| S2 | Write `pyproject.toml` with dependencies | High | 20 min |
| S3 | Create `.env.example` with `ANTHROPIC_API_KEY=` placeholder | High | 5 min |
| S4 | Set up `python-dotenv` loading in `config.py` | High | 10 min |
| S5 | Add `.gitignore` (exclude `.env`, `__pycache__`, `.venv`) | Medium | 5 min |
| S6 | Create virtual environment and install deps | High | 10 min |

---

## Development

| # | Task | Priority | Effort |
|---|------|----------|--------|
| D1 | `api_client.py` — streaming wrapper with retry (max 2) | High | 1 h |
| D2 | `prompts.py` — system prompt for translator (with cache block) | High | 45 min |
| D3 | `prompts.py` — system prompt for solver with CoT instruction | High | 45 min |
| D4 | `translator.py` — language detection + translation handler | High | 1.5 h |
| D5 | `solver.py` — step-by-step reasoning handler | High | 1.5 h |
| D6 | `chat.py` — general Q&A with context window | Medium | 1 h |
| D7 | `history.py` — circular buffer (10 turns) | Medium | 30 min |
| D8 | `router.py` — intent classifier using keyword + LLM fallback | High | 1 h |
| D9 | `cli.py` — argparse commands (`translate`, `solve`, `chat`, etc.) | High | 1 h |
| D10 | `main.py` — REPL loop with `rich` color rendering | High | 1 h |
| D11 | Add `--explain` flag wiring to solver & chat | Medium | 30 min |
| D12 | Add `--from` / `--to` language flags to translator | Medium | 20 min |
| D13 | Error handling: network timeout, empty input, unknown command | High | 45 min |

---

## Testing

| # | Task | Priority | Effort |
|---|------|----------|--------|
| T1 | Unit test: `prompts.py` — verify prompt templates render correctly | High | 30 min |
| T2 | Unit test: `router.py` — intent classification for 10 sample inputs | High | 30 min |
| T3 | Unit test: `history.py` — buffer size capped at 10, FIFO eviction | Medium | 20 min |
| T4 | Integration test: full translate flow with mocked API | High | 45 min |
| T5 | Integration test: full solve flow with mocked API | High | 45 min |
| T6 | Manual smoke test: 5 real translate requests against live API | High | 30 min |
| T7 | Manual smoke test: 5 real solve requests against live API | High | 30 min |
| T8 | Edge-case test: empty input, unknown language, very long prompt | Medium | 30 min |

---

## Documentation

| # | Task | Priority | Effort |
|---|------|----------|--------|
| Doc1 | Write `README.md` (full academic report) | High | 1.5 h |
| Doc2 | Inline docstrings for all public functions | Medium | 45 min |
| Doc3 | `CHANGELOG.md` with version history | Low | 15 min |
| Doc4 | `docs/PROMPT_DESIGN.md` — rationale for each system prompt | Medium | 45 min |

---

## Deployment (Optional / Bonus)

| # | Task | Priority | Effort |
|---|------|----------|--------|
| Dep1 | Package as `pip install .` via `pyproject.toml` entry point | Medium | 30 min |
| Dep2 | Add GitHub Actions CI: `pytest` on push | Low | 45 min |
| Dep3 | Add `Dockerfile` for reproducible environment | Low | 30 min |
