# Model router — task → best model for the cost

> _Last updated: 2026-12-13_ · Canonical prices: [`cost-catalog.json`](cost-catalog.json) · Source lineage: [research MODEL-INTEL](https://github.com/michael-baylard/agent-harness/blob/main/docs/models/README.md)

**Principle:** Context + harness beat model chasing. Use this table when the harness cannot solve it alone.

## Worker job → model

Defaults live in `cost-catalog.json` → `harness_task_defaults`. Cursor is no longer in the stack: daily agent work runs in Claude Code on the Claude Pro plan.

| Worker job | Model | Platform | $/1M in–out | Value tier |
|------------|-------|----------|-------------|:----------:|
| Daily agent / ship | **Claude Code** (Sonnet 5.5) | Claude Pro | plan | **S** |
| Vague → sharp plan | **Claude Opus 5** (thinking) | Claude Pro | 5 / 25 | A |
| Multi-file implement | **MiniMax-M3** | MiniMax | 0.30 / 1.20 | **S** |
| PR review | **gpt-oss-120b** via pr-agent | Groq | 0.33 / 0.71 | **S** |
| Typed gate (keep/drop, pick source) | **jev-1.13.0**, refuse under 0.60 confidence | TypeSafe | early access | **S** |
| Volume classify | **gpt-oss-20b** | Groq | 0.17 / 0.36 | **S** |
| JSON extraction (validate the schema, retry once) | **gpt-oss-20b** | Groq | 0.33 / 0.71 | **S** |
| Research fan-out / SERP synth | **gpt-oss-20b** | Groq | 0.17 / 0.36 | **S** |
| Wide locate / explore subagent | **fast** (Haiku class) | Claude | 1 / 5 | **S** |
| Adversarial ship gate | **fast** + deterministic scripts | Claude | low | **S** |
| Human prose / docs | **md-plain-language** (Sonnet class) | Claude | 2 / 10 | A |
| Long PDF / doc synthesis | **gemini-3.8-flash** (fallback Sonnet 5) | Google | 0.75 / 3.75* | **S** |
| HTML / dashboard visual | **gemini-3.8-flash** + visual critic | Google | 0.75 / 3.75* | **S** |
| Hard stuck loop (3+ fails) | **Claude Opus 5** | Claude | 5 / 25 | A |
| Schema / migrations | **Opus 5** or `db-architect` | Claude | 5 / 25 | A |
| Finance / capital $ facts | **Claude Sonnet 5** | Claude | 2 / 10 | A |
| Private or offline | **gpt-oss-20b** | Local (RTX 3080) | 0 | A |
| Overnight batch, large model | **Qwen3.8-Flash-Next** (177B A3B) | Local, streams from SSD | 0 | B |

\* gemini-3.8-flash intro 0.75 / 3.75 through 2026-12-31. The Gemini prepay balance hit zero in December, so these jobs fall back to Sonnet 5 until it is topped up.

## Embeddings

| Job | Model | $/1M tokens | Notes |
|-----|-------|-------------|-------|
| High-value corpora (papers, science, client evidence) | **voyage-4-large** | 0.12 | Best retrieval quality |
| Default (current `harness_embeddings`, portal tables) | **voyage-4** | 0.06 | 1024-dim today |
| Bulk (prospects, inbox, logs) | **voyage-4-lite** | 0.02 | Lowest latency and cost |

The first 200M tokens per model are free ([Voyage pricing](https://docs.voyageai.com/docs/pricing)). Query with the same model that built the index; moving a table to another model means re-embedding it.

## Measured on this PC (2026-12-13)

Same 20-question set, 4096-token answer budget (`personal/life-ops/local-ai/bench`).

| Model | Where | Score | Sec/answer |
|-------|-------|:-----:|:----------:|
| Claude Sonnet 5 / 5.5, Opus 5.5 | Cloud | 100% | 1.1–1.7 |
| gpt-oss-120b | Groq | 95% | 1.0 |
| gpt-oss-20b | Groq | 95% | 0.8 |
| gpt-oss-20b | Local | 95% | 5 |
| Qwen3.6-35B-A3B | Local | 95% | 33 |
| MiniMax-M3 | Cloud | 90% | 0.9 |
| Claude Haiku 4.5 | Cloud | 70% | — |
| Qwen3.5-9B | Local | 60% | 13 |

## Value tier legend

| Tier | Meaning |
|------|---------|
| **S** | Best quality-per-dollar for this task class |
| **A** | Strong; use when S tier fails or task demands it |
| **B** | Situational; higher cost or narrower win |

## Intelligence vs cost (frontier agents, Aug 2026)

Google model-card benchmarks — use for **API** routing, not Cursor picker names:

| Model | AA Index | Best at | in / out | $ efficiency |
|-------|:--------:|---------|----------|--------------|
| GPT-5.6 Terra | 57 | DeepSWE | 2.50 / 15 | Medium |
| **Gemini 3.7 Flash** | 56 | Agents, PDFs, automation | **0.75 / 3.75** | **Highest** |
| Claude Sonnet 5 | 55 | Knowledge work, $ facts | 2 / 10 | High |
| Gemini 3.6 Flash | 52 | Fallback flash | 1.50 / 7.50 | Medium |
| Claude Opus 5 | — | Hard agentic loops | 5 / 25 | Low (quality buy) |

## Subagent → model map

| Subagent | Default model class | Escalate to |
|----------|---------------------|-------------|
| `caveman-explore` | fast | — |
| `caveman-review` | fast | Opus if security |
| `adversarial-verifier` | fast | inherit if schema |
| `db-architect` | thinking (Opus) | — |
| `md-plain-language` | Sonnet class | — |
| `highspeed` | fast | — |

Rule: `cursor-rules/subagent-arsenal.mdc` · skill `ship-check`.

## Broader eval (2026-12-13)

105 items from GSM8K, MMLU-Pro, HumanEval, IFEval-style rules, JSON extraction and AG News (seed 20260101).

| Model | Passed /105 | $/1K tasks | Median s |
|-------|:-----------:|:----------:|:--------:|
| Qwen3.6-35B-A3B, local, thinking off | 87 | 0 | 6.4 |
| gpt-oss-20b, Groq | 86 | 0.28 | 0.8 |
| Qwen3.8-27B, Groq | 86 | 1.86 | 1.7 |
| gpt-oss-20b, local | 85 | 0 | 7.8 |
| gpt-oss-120b, Groq | 85 | 0.40 | 1.0 |
| MiniMax-M4 | 84 | 2.58 | 4.6 |
| MiniMax-M3.1-Flash | 83 | 0.47 | 2.7 |
| MiniMax-M3 | 80 | 0.27 | 1.2 |

All models sit within about 4 points, which is noise at this size, and math and code are saturated. So the cheapest fast model, Groq gpt-oss-20b, is the default workhorse. Strict JSON pass was 6-8 of 15 for every model while field recall was 0.82-0.89, so always validate extracted JSON. Groq raised gpt-oss prices on 2026-12-01; the table above uses the new rates.
## Local models (Ollama / vLLM)

| Task | Model class | Notes |
|------|-------------|-------|
| Draft JSON, explore summaries, batch classify | **gpt-oss-20b** (llama.cpp, `--n-cpu-moe 8`) | 95% on the bench; 9B-class models scored 60% |
| Harder private work | **Qwen3.6-35B-A3B** (`--n-cpu-moe 30` on 10 GB VRAM) | 95%, ~38 tok/s |
| Multi-tenant GPU serve | **vLLM** OpenAI server | `platform-skills/vllm` |
| Ship gate, schema, customer copy | **Cloud S-tier** | Never local-only |
| Headless fan-out | **CLI + local** | `agent-cli` + Ollama base URL |

Full guide: [`local-and-cli-harness.md`](local-and-cli-harness.md) · Hub: https://klarix.ai/harness/local-models

## Do not

| Avoid | Use instead |
|-------|-------------|
| GPT-5.x for factual / financial synthesis | Sonnet 5 or verified sources |
| Opus for wide grep | `fast-ops` + caveman-explore |
| Frontier model for typos | Main thread |
| 10+ MCP + Opus on everything | ≤6 MCP profile; tier models |
| Local 7B for production schema migrations | Opus / db-architect |

## Refresh

Monthly or on vendor launch:

```powershell
# From research repo (canonical catalog)
doppler run --project personal --config prd -- python scripts/model_intel/refresh_serper.py
# Copy catalog.json → agent-harness/docs/models/cost-catalog.json
```

**Pro tier:** automated refresh script + quarterly intel stamp in `agent-harness-pro`.
