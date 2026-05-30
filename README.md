# Academic AI Agent — Translate, Solve & Explain

> **Technology Management — AI Agent Assignment**  
> A command-line AI agent powered by Anthropic Claude that translates languages, solves homework problems step by step, and explains its reasoning on demand.

---

## Table of Contents
1. [Project Description](#1-project-description)
2. [Objectives](#2-objectives)
3. [How It Works](#3-how-it-works)
4. [Architecture](#4-architecture)
5. [Technologies Used](#5-technologies-used)
6. [Instructions to Run](#6-instructions-to-run)
7. [Example Sessions](#7-example-sessions)
8. [Reflection](#8-reflection)

---

## 1. Project Description

This project implements a conversational AI agent for academic use. Students and teaching assistants interact with it through a rich terminal REPL. The agent can:

- **Translate** any sentence between supported languages, auto-detecting the source language and flagging idiomatic differences.
- **Solve** homework problems (mathematics, logic, grammar) step by step, always surfacing the intermediate work.
- **Explain** its reasoning process explicitly when invoked with `--explain`, using chain-of-thought prompting.
- **Remember** recent conversation turns so follow-up questions ("now differentiate that result") work naturally.

The agent is intentionally minimal: no web server, no database, no persistent storage. It runs entirely from the terminal and requires only a valid Anthropic API key.

---

## 2. Objectives

| # | Objective |
|---|-----------|
| O1 | Demonstrate end-to-end LLM agent design: prompt engineering → API call → structured output |
| O2 | Show how system prompts and chain-of-thought prompting shape model behaviour |
| O3 | Implement prompt caching to reduce API cost on repeated calls |
| O4 | Apply software engineering best practices: modular code, tests, clean separation of concerns |
| O5 | Produce a deployable, installable Python package |

---

## 3. How It Works

### User Input → Intent Classification → Handler → Streamed Output

```
User types a command or free-text question
        │
        ▼
  router.py classifies intent
  (TRANSLATE / SOLVE / CHAT)
        │
   ┌────┴────┐
   │         │
translate  solve / chat
   │         │
   └────┬────┘
        ▼
  prompts.py builds
  system + user message
        │
        ▼
  api_client.py streams
  response from Claude
        │
        ▼
  rich renders colored
  output in the terminal
        │
        ▼
  history.py stores the
  turn for follow-ups
```

### Translation
The translator system prompt instructs Claude to detect the source language, preserve register and idiom, and flag any meaning differences. The user may override auto-detection with `--from`.

### Problem Solving
The solver system prompt instructs Claude to produce numbered steps, show all intermediate work, and mark the final answer clearly. Chain-of-thought is always active internally; `--explain` surfaces it visibly.

### Conversation Memory
A circular deque (max 20 messages = 10 turn pairs) is passed as the `messages` list to every API call. This gives the model enough context for follow-up questions without exceeding the token budget.

---

## 4. Architecture

```
academic-ai-agent/
├── src/
│   ├── main.py          # REPL entry point
│   ├── cli.py           # (inline in main.py) argparse command routing
│   ├── config.py        # env vars, constants
│   ├── prompts.py       # ALL prompt templates (single source of truth)
│   ├── api_client.py    # Anthropic SDK wrapper, streaming, retries, caching
│   ├── router.py        # Intent classifier (keyword regex → fallback)
│   ├── translator.py    # Translation handler
│   ├── solver.py        # Homework solver handler
│   ├── chat.py          # General chat handler
│   └── history.py       # Conversation buffer (circular deque)
├── tests/
│   ├── test_prompts.py
│   ├── test_router.py
│   └── test_history.py
├── .env.example
├── pyproject.toml
├── PRD.md
├── PLAN.md
└── TODO.md
```

### Key Design Decisions

**Prompt caching** — The system prompt block is marked `"cache_control": {"type": "ephemeral"}`. On repeated calls with the same system prompt, Claude re-uses the cached KV state, significantly cutting latency and input token cost.

**Single prompts.py** — All prompt strings live in one file. This is the most important file for academic tuning: change the prompts here and every handler picks up the update automatically.

**Streaming** — Responses are streamed token-by-token via `anthropic.messages.stream`. The terminal renders each chunk in real time using `rich.Live`, giving immediate feedback on long responses.

**Router fallback** — Intent classification uses fast regex first. For ambiguous inputs it defaults to CHAT rather than erroring, so the agent is always useful.

---

## 5. Technologies Used

| Technology | Version | Purpose |
|-----------|---------|---------|
| Python | 3.11+ | Core language |
| Anthropic SDK | ≥ 0.40 | Claude API access, streaming, caching |
| Claude claude-sonnet-4-6 | latest | LLM backbone (strong reasoning + multilingual) |
| rich | ≥ 13 | Terminal color, panels, live streaming |
| python-dotenv | ≥ 1.0 | Secure `.env` loading |
| pytest | latest | Unit and integration tests |
| pyproject.toml | PEP 517 | Packaging and dependency management |

**Why claude-sonnet-4-6?**  
It balances cost, speed, and capability. For this use case (translation + reasoning), it outperforms Haiku on multi-step problems while remaining faster and more economical than Opus. It can be overridden to Haiku via `AGENT_MODEL` for testing.

---

## 6. Instructions to Run

### Prerequisites
- Python 3.11 or newer
- An [Anthropic API key](https://console.anthropic.com/)

### Installation

```bash
# 1. Clone / download the project
cd academic-ai-agent

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

# 3. Install dependencies
pip install -e .

# 4. Configure your API key
cp .env.example .env
# Edit .env and set: ANTHROPIC_API_KEY=sk-ant-...
```

### Running the Agent

```bash
cd src
python main.py
```

### Running the Tests

```bash
pytest
```

### Example Commands

```
> translate "Bonjour le monde" --to English
> translate "The early bird catches the worm" --to Spanish --explain
> solve "Find the roots of x² - 5x + 6 = 0"
> solve "Explain Newton's second law" --explain
> chat "What are the main causes of the French Revolution?"
> history
> clear
> exit
```

---

## 7. Example Sessions

### Translation with Idiomatic Note
```
> translate "C'est la vie" --to English

🌐 Detected: French
✅ Translation: That's life.
📝 Note: "C'est la vie" is used in French to express resignation or acceptance of
an unfortunate situation. The English equivalent in tone is closer to "Such is life"
or "That's just how it goes" rather than the literal "That is life."
```

### Step-by-Step Solver
```
> solve "What is the derivative of 3x³ + 2x - 7?"

**Step 1:** Apply the power rule to 3x³
  d/dx[3x³] = 3 · 3x² = 9x²

**Step 2:** Apply the power rule to 2x
  d/dx[2x] = 2

**Step 3:** The derivative of a constant is 0
  d/dx[-7] = 0

**Step 4:** Combine all terms
  9x² + 2 + 0

**Answer:** 9x² + 2
```

---

## 8. Reflection

### LLM Design Decisions

**System prompt as behaviour contract**  
Each handler (translate, solve, chat) has its own system prompt that acts as a contract with the model. Rather than relying on the model's default behaviour, the prompts impose explicit rules: numbered steps, final-answer formatting, idiomatic notes. This makes output reliably structured without post-processing.

**Chain-of-thought prompting**  
The `--explain` flag appends a CoT addendum that instructs the model to output a `### Reasoning` block before its main response. This externalises what the model normally does internally, which is valuable academically — students can see *why* an answer is correct, not just *what* it is.

**Prompt caching**  
Because the system prompt is long and identical across calls, enabling `cache_control: ephemeral` on that block means the API can skip re-processing it after the first call. In practice this reduces latency by ~30–50% on sequential turns.

**Conversation history**  
Passing recent turns in the `messages` list gives the model enough context for follow-ups. The 10-turn window was chosen to balance coherence with token cost: longer windows get expensive quickly at scale.

### Strengths
- Fast, real-time streaming output improves perceived responsiveness significantly.
- Prompt-centric design makes the agent easy to improve without touching logic code.
- Modular architecture allows handlers to be tested and swapped independently.
- The router gracefully handles unrecognised input by defaulting to chat.

### Limitations
- **No offline mode** — requires internet and a paid API key.
- **Math hallucination risk** — for complex multi-step calculations, the model can make arithmetic errors. Always verify critical results independently.
- **Language coverage** — while Claude handles many languages well, low-resource languages may produce lower-quality translations.
- **No persistent history** — conversation resets when the REPL exits. A future version could serialise history to disk.
- **No fine-tuning** — the agent relies entirely on prompt engineering. Domain-specific accuracy could be improved with fine-tuning on academic datasets.

### Future Directions
- Add tool use (calculator, web search) so the solver can verify arithmetic programmatically.
- Persist conversation history across sessions (SQLite or JSON).
- Expose a FastAPI web interface for browser-based access.
- Evaluate BLEU scores systematically across translation language pairs.
- Add a homework-grading mode that compares a student's answer to the model's reference solution.
