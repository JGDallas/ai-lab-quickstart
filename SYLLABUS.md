# LLM Landscape 2026 — Course Syllabus

**Author:** Planning Agent (Claude Opus 4.7, 1M context)
**Date:** 2026-04-23
**Audience:** a hands-on technical builder coming up to speed on the rapidly evolving LLM landscape who also wants to learn from the pipeline itself — model tiering, subagent dispatch, adversarial review, and memory design for Claude Code / Codex / Gemini CLI harnesses.

---

## 1. Learning Objectives

By the end of this course, the learner will be able to:

1. Name the top 10 LLM providers of early 2026, split into 5 closed-source (proprietary, API-only) and 5 open-source / open-weight families.
2. Compare each provider across: current model family, context window, pricing, licensing, strengths, weaknesses, ecosystem.
3. Choose the right provider for a given workload (agent orchestration, local inference, long-context RAG, cheap batch jobs, frontier reasoning).
4. Apply lessons from the research process itself — how this course was built with a multi-agent pipeline — to improve their own Claude Code / Codex / Gemini agent artifacts.

## 2. Scope — The Top 10

Selection criteria: **active development in 2025-2026, nontrivial user base, and either a production API or distributed open weights.** Ranked by combined influence (benchmarks + developer mindshare + production usage).

### Closed-source (5)

| # | Provider | Flagship as of 2026 | Why included |
|---|----------|---------------------|--------------|
| 1 | **Anthropic** (Claude) | Claude Opus 4.7 / Sonnet 4.6 / Haiku 4.5 | Frontier reasoning + agentic coding leader |
| 2 | **OpenAI** (GPT / o-series) | GPT-5 family, o-series reasoning | Broadest product surface; benchmark leader on many tasks |
| 3 | **Google DeepMind** (Gemini) | Gemini 2.5 Pro / Flash | Native multimodal + 1M-2M context |
| 4 | **xAI** (Grok) | Grok 3 / Grok 4 | Real-time X integration, rapid iteration |
| 5 | **Cohere** (Command) | Command R+ / Command A | Enterprise RAG + multilingual focus |

### Open-source / Open-weight (5)

| # | Provider | Flagship as of 2026 | Why included |
|---|----------|---------------------|--------------|
| 1 | **Meta** (Llama) | Llama 4 family | Largest open ecosystem, permissive-ish license |
| 2 | **Mistral AI** | Mistral Large 2, Mixtral, Codestral | MoE pioneer, Apache-2 weights on several models |
| 3 | **DeepSeek** | DeepSeek-V3, DeepSeek-R1 | Frontier-class open reasoning at a fraction of cost |
| 4 | **Alibaba** (Qwen) | Qwen 2.5 / Qwen 3 | Strong multilingual + code; Apache-2 on most sizes |
| 5 | **Google** (Gemma) | Gemma 3 | Small-to-mid open weights from a frontier lab |

## 3. Research Plan

### Phase 1 — Planning (this document)
Planner is **Claude Opus 4.7** in the main conversation. Produces syllabus + dispatch plan + file layout.

### Phase 2 — Parallel research (10 agents)
One agent per LLM provider. **Model: Haiku 4.5** for cost conservation — research is high-volume, bounded, and requires web search, not frontier reasoning. Dispatched in a single message so they run concurrently.

Each agent writes a report to `research/closed/<slug>.md` or `research/open/<slug>.md` with required sections: overview, current model family, pricing & access, context window & capabilities, strengths, weaknesses, ecosystem, when-to-choose, sources. Every concrete claim (version, price, context size, release date) must cite a source URL inline.

### Phase 3 — Adversarial validation (5 agents)
**Model: Sonnet 4.6.** Each reviewer takes 2 research reports and cross-checks every specific claim against authoritative sources. Flags hallucinations, outdated facts, missing citations. Writes `validation/reviewer-N.md` with per-report trust rating (HIGH/MED/LOW).

Reviewer → report pairings:
- Reviewer 1: Anthropic + OpenAI
- Reviewer 2: Google Gemini + xAI
- Reviewer 3: Cohere + Meta Llama
- Reviewer 4: Mistral + DeepSeek
- Reviewer 5: Qwen + Gemma

### Phase 4 — Documentation (1 agent)
**Model: Sonnet 4.6.** Reads the syllabus, all 10 research files, and all 5 validation files. Produces `PROCESS-NOTES.md` covering planning, token conservation, validation outcomes, and specific recommendations for the user's own agent harnesses.

### Phase 5 — Course compilation (planner, main session)
Planner assembles `COURSE.md` — the final learner-facing artifact — using the validated research plus the process notes.

## 4. Token-conservation strategy

- **Haiku for research (Phase 2).** Bulk web-gathering; Haiku 4.5 is roughly 1/10 the cost of Opus and ~1/3 of Sonnet, with strong enough reasoning for factual extraction.
- **Sonnet for validation (Phase 3) and documentation (Phase 4).** Adversarial review benefits from stronger reasoning but does not need Opus.
- **Opus only in the main planning/orchestration thread.** Opus sees the big picture and composes the final deliverable, but never runs the long-tail search loops.
- **Parallel dispatch.** 10 research agents in one message → concurrent execution, shorter wall-clock, and (more importantly) no compounding of the main-session token count since subagent internals don't pollute the parent context.
- **Self-contained subagent prompts.** Each subagent receives only what it needs — no conversation history handed down — which keeps their input tokens small.
- **File-based handoff.** Subagents write to disk; the main thread reads only the consolidated files, never the raw tool output.

## 5. Deliverables

| File | Who writes it | Contents |
|------|---------------|----------|
| `SYLLABUS.md` | Planner (Opus) | This file |
| `research/closed/*.md` ×5 | Research agents (Haiku) | Per-provider research |
| `research/open/*.md` ×5 | Research agents (Haiku) | Per-provider research |
| `validation/reviewer-*.md` ×5 | Review agents (Sonnet) | Adversarial fact-checks |
| `PROCESS-NOTES.md` | Doc agent (Sonnet) | Meta-report on the pipeline |
| `COURSE.md` | Planner (Opus) | Final learner-facing course |
