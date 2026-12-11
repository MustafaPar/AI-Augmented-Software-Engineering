# Week 10 Submission (AI-Native Teams: Gateway, Routing & Cost) — Mustafa Par

**Repository:** https://github.com/MustafaPar/week10-llm-gateway

All model calls go through one LiteLLM choke point. Easy tasks run on a local Ollama model and
hard tasks on a hosted Gemini model, and each route falls back to the other provider. Claude Code
measured the 20 routed runs and two comparison runs with real calls.

| Deliverable | Link |
|---|---|
| Gateway, routing and fallback | [`starter/gateway_app.py`](https://github.com/MustafaPar/week10-llm-gateway/blob/main/starter/gateway_app.py) |
| Writeup: config, results table, policy, savings, what I learned | [`writeup.md`](https://github.com/MustafaPar/week10-llm-gateway/blob/main/writeup.md) |
| Raw request logs, summary, Claude Code's grades, fallback demo | [`starter/results/`](https://github.com/MustafaPar/week10-llm-gateway/tree/main/starter/results) |

- **Routing:**
  - easy (sentiment) → `ollama/llama3.1:8b`, local, $0;
  - hard (bug explanation) → `gemini/gemini-3.5-flash-lite`.
- **Fallback:** one attempt, always to the other provider, with a loop guard. It is covered by
  10 offline tests and by 5 real-call scenarios: unknown model, retired model, timeout, missing
  local model, and primary and fallback both broken.
- **Results (20 routed runs, 0 fallbacks):**

  | Route | Mean latency | Cost per request | Quality |
  |---|---|---|---|
  | easy | 0.32 s | $0 | 8/10 |
  | hard | 1.46 s | $0.000975 | 20/20 (graded by Claude Code) |

- **Policy and savings:**
  - The routed policy saves an **estimated 80%** compared with always using `gemini-3.6-flash`. This extrapolates from the 5 of 10 hard requests that answered; the measured costs alone support at least 60% (see the writeup).
  - It saves only **0.9%** (fully measured) compared with always using Flash-Lite, because the one-word sentiment
    answer is nearly free either way. The writeup explains why.
- **Measurement issues, reported as they happened:**
  - the first configuration's model had been retired;
  - `gemini-3.6-flash` hit free-tier quota limits, 503 errors and timeouts (attempt 1 is kept as
    evidence);
  - one baseline run hit the 15 requests/min limit.
- No API key is committed; keys are read from the environment only.
