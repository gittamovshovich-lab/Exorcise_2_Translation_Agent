# PRD — Academic AI Agent (Translate & Reason)

## Product Overview
A conversational AI agent that accepts natural-language requests from students and teaching assistants. It translates text between languages, solves homework-style problems step-by-step, and explains its reasoning in plain language. The agent is delivered as a terminal CLI tool backed by the Anthropic Claude API.

---

## Target Users
| User | Context |
|------|---------|
| Undergraduate / graduate students | Complete homework, check translations, verify reasoning |
| Teaching assistants | Quickly validate student answers, generate worked examples |
| Self-learners | Practice a foreign language, explore problem-solving approaches |

---

## Problem Statement
Students frequently need:
1. Accurate, context-aware translation that preserves meaning (not just word-for-word).
2. Step-by-step walkthroughs for homework problems (math, logic, writing prompts).
3. A single tool that handles both tasks without switching between apps.

General-purpose chatbots exist, but they lack structured output, reliable chain-of-thought exposition, and a lightweight academic workflow.

---

## Goals & Success Metrics
| Goal | Metric | Target |
|------|--------|--------|
| Translation accuracy | BLEU score vs. reference | ≥ 0.70 |
| Step-by-step clarity | User rating (1–5) | ≥ 4.0 |
| Response latency | Time to first token | ≤ 3 s |
| Task completion rate | % requests with valid output | ≥ 95 % |
| Zero hallucination on factual problems | Manual audit of 50 runs | 0 factual errors |

---

## Functional Requirements
### FR-1 Language Translation
- Detect source language automatically or accept explicit `--from` / `--to` flags.
- Support at minimum: English, Spanish, French, German, Hebrew, Russian, Arabic, Chinese (Simplified).
- Provide a brief note when idiomatic meaning differs from literal translation.

### FR-2 Homework Solver
- Accept free-text homework prompts (math, logic, essay outlines, grammar questions).
- Return a numbered, step-by-step solution.
- Final answer clearly marked with `**Answer:**`.

### FR-3 Structured Reasoning Mode
- On flag `--explain`, attach a "Reasoning" block showing how the agent reached its answer.
- Use chain-of-thought prompting internally.

### FR-4 Conversation Context
- Maintain a short conversation buffer (last 10 turns) so follow-up questions are coherent.

### FR-5 Command-Line Interface
- Commands: `translate`, `solve`, `chat`, `history`, `clear`, `exit`.
- Color-coded output: agent responses in cyan, reasoning in yellow, errors in red.

---

## Non-Functional Requirements
| Attribute | Requirement |
|-----------|-------------|
| Language | Python 3.11+ |
| API | Anthropic Claude (claude-sonnet-4-6 default) |
| Latency | Streaming response — first token ≤ 3 s |
| Cost | Prompt caching enabled to minimise token spend |
| Security | API key via env var only; never logged |
| Portability | Runs on Windows, macOS, Linux with `pip install` |
| Testability | Unit tests for prompt builders; integration tests for full flows |

---

## User Flows

### Flow A — Translation
```
User → `translate "Bonjour le monde" --to en`
Agent → detects French, returns "Hello, world."
        + idiomatic note if relevant
```

### Flow B — Homework
```
User → `solve "What is the derivative of x^3 + 2x?"`
Agent → Step 1: Apply power rule to x^3 → 3x²
        Step 2: Apply power rule to 2x → 2
        Step 3: Combine → 3x² + 2
        **Answer:** 3x² + 2
```

### Flow C — Chat with Explain
```
User → `chat "Why did WWI start?" --explain`
Agent → [Reasoning block]: Identify key triggers…
        [Response]: WWI began due to…
```

---

## Edge Cases
| Scenario | Handling |
|----------|----------|
| Unknown language | Agent states uncertainty, asks user to specify |
| Ambiguous homework prompt | Agent asks one clarifying question |
| Network timeout | Retry once; display friendly error on second failure |
| Empty input | Prompt user to enter a request |
| Mixed-language input | Translate each segment; flag ambiguity |
| Very long prompt (>4 k tokens) | Warn user; truncate context intelligently |

---

## Assumptions
- Users have a valid Anthropic API key set as `ANTHROPIC_API_KEY`.
- Academic use only; no PII is stored or transmitted beyond the API call.
- The agent is single-user (no multi-tenancy required for the MVP).
- Internet connectivity is available during use.
