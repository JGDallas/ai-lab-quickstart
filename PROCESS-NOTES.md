# Process Notes — Multi-Agent LLM Landscape Course

## 1. Pipeline overview

Five phases ran in sequence, with Phase 2 parallelized internally:

| Phase | Actor | Model | Output |
|-------|-------|-------|--------|
| 1 — Plan | Orchestrator (main thread) | Opus 4.7 | SYLLABUS.md — scope, dispatch plan, file layout, token strategy |
| 2 — Research (×10) | 10 subagents, concurrent | Haiku 4.5 | `research/closed/*.md` and `research/open/*.md` |
| 3 — Validation (×5) | 5 subagents, concurrent | Sonnet 4.6 | `validation/reviewer-N.md`, one per pair of reports |
| 4 — Documentation | 1 subagent | Sonnet 4.6 | `PROCESS-NOTES.md` (this file) |
| 5 — Compile | Orchestrator (main thread) | Opus 4.7 | `COURSE.md` — final learner-facing artifact |

Subagent outputs were written to disk; later phases read files, not raw tool output. The main Opus thread never executed the search loops — it only planned and compiled.

---

## 2. Planning phase

The planner (Opus 4.7) produced the syllabus with four concrete decisions:

**Closed/open split.** Five providers per track, chosen by combined influence: benchmarks + developer mindshare + production usage. Closed: Anthropic, OpenAI, Google Gemini, xAI, Cohere. Open: Meta Llama, Mistral, DeepSeek, Qwen, Gemma.

**Required sections per report.** Every research file had to include: provider overview, current model family, pricing and access, context window and capabilities, strengths, weaknesses, ecosystem, when-to-choose, and sources. This enforced structural consistency so validators and the compiler could locate claims predictably.

**Citation rules.** Every concrete claim — version number, price, context size, release date — required an inline source URL. Claims the researcher could not verify were to be labeled `Unverified` explicitly. This was the primary anti-hallucination control in the research phase.

**File layout.** `research/closed/`, `research/open/`, `validation/`, plus top-level `SYLLABUS.md`, `PROCESS-NOTES.md`, `COURSE.md`. File-based handoff was deliberate: it caps the data passed into each phase and allows any phase to be re-run without replaying the whole pipeline.

---

## 3. Research phase

Ten Haiku 4.5 subagents ran concurrently in a single dispatch message. Each received a self-contained prompt specifying exactly one provider, the required sections, the citation rule, and the output file path. No conversation history was passed down.

The quality of citation compliance varied by provider. Where primary sources were easy to reach (Anthropic, Meta, Cohere, DeepSeek), reports cited official docs directly. Where official documentation was sparse or pricing was not published (xAI Grok, Mistral Pixtral Large, Command A), researchers fell back to secondary aggregators — mem0.ai, artificialanalysis.ai, felloai.com — and this is where errors concentrated. The xAI report, validated as LOW trust, relied on aggregators for nearly all pricing and release-date claims. The `Unverified` label appeared in most reports for at least one claim, which indicates the instruction was followed.

Token counts per subagent are not visible in this session (subagent internals do not surface to the parent context), consistent with the file-based handoff design.

---

## 4. Token-conservation strategy

The model tier selection was driven by a single principle: use the cheapest model that can execute the task reliably.

| Task | Model | Approx cost ratio |
|------|-------|-------------------|
| Planning, final compilation | Opus 4.7 | 1× (baseline) |
| Adversarial review, documentation | Sonnet 4.6 | 0.6× input, 0.6× output |
| Bulk web research (×10 parallel) | Haiku 4.5 | 0.2× input, 0.2× output |

With 10 Haiku agents each consuming, say, 200K tokens (input + output) for a web research task, the total for Phase 2 is roughly 2M tokens at Haiku rates — approximately $2–4. Running the same 10 agents on Opus would cost $10–25 in output alone per agent, putting Phase 2 at $100–250+. The 10× cost multiplier for Opus is the core argument for model tiering.

**Parallel dispatch multiplier.** Running 10 agents concurrently means wall-clock time for Phase 2 equals the slowest single agent, not 10× that. This matters for latency (and for keeping the main-session context window from accumulating 10 research streams serially).

**Self-contained prompts.** Each subagent prompt included everything needed: provider name, required sections, citation rules, output path. No history, no shared state. This kept input token counts lean and avoided cross-contamination.

**File-based handoff.** Validators read `research/*.md` files; the compiler reads all of them. The main Opus thread never ingested raw tool output. This means the Opus context window in Phase 5 contains only the consolidated, structured content — not the full execution trace of 15 subagents.

**What would have gone wrong with all-Opus.** Beyond cost, running 10 frontier agents in one dispatch message would have created substantial concurrency pressure on Opus capacity (already noted as constrained as of April 2026). It would also have been unnecessary: the research task is bounded, factual, web-search-driven — a task Haiku handles competently. Frontier reasoning is wasted on "fetch and format this page."

---

## 5. Validation phase — findings

Five Sonnet 4.6 reviewers each cross-checked two research reports. Summary by pairing:

**Reviewer 1: Anthropic + OpenAI**
- Worst issue: Sonnet 4.6 SWE-bench score stated as 49% (the actual is 79.6%; 49% belongs to Claude 3.5 Sonnet from January 2025). Off by 30+ percentage points on a key differentiator.
- Second: Opus 4.7 uses Adaptive Thinking, not Extended Thinking; the report conflated these distinct features.
- Third: Opus 4.7 image resolution baseline cited as 1568px (unverifiable); the actual prior limit was ~860px.

**Reviewer 2: Google Gemini + xAI Grok**
- Worst issue (Gemini): Context window stated as 2M tokens for Gemini 3.1 Pro. Official docs confirm 1M. The 2M window was Gemini 2.0 Pro (experimental) and was not carried forward.
- Worst issue (Grok): Entire pricing table sourced exclusively to aggregators; xAI does not publish a public pricing page. Grok 5 "6-trillion-parameter" claim sourced only to felloai.com — textbook confabulation risk. Two release dates are wrong (Grok 3: Feb 19 not Feb 17; Grok 4: July 14 not July 9).
- Structural: xAI report rated LOW trust due to aggregator-primary sourcing pattern.

**Reviewer 3: Cohere + Meta Llama**
- Worst issue (Cohere): `c4ai-aya-expanse-32b` stated as covering 101 languages; official docs confirm 23. The 101-language figure belongs to a separate research track.
- Worst issue (Llama): Training token count stated as 40 trillion; official Meta blog states "more than 30 trillion." Off by ~25%.
- Third: Report links to Llama 3.1 license when making claims about Llama 4 — different license agreement.

**Reviewer 4: Mistral + DeepSeek**
- Worst issue (Mistral): Mixtral 8x7B total parameters stated as 56B; correct figure is 46.7B. The error reflects the common MoE mistake of multiplying experts × expert size without accounting for shared attention layers.
- Second (Mistral): Mistral Large 3 context window stated as 128K; official docs confirm 256K (a 2× understatement).
- Worst issue (DeepSeek): Entire pricing table appears to reflect V3-era rates. By review time, the API had moved to V4 models (V4-Flash at $0.14/M input, V4-Pro at $1.74/M) — making all stated prices potentially outdated.

**Reviewer 5: Qwen + Gemma**
- Worst issue (Gemma): Gemma 4 26B and 31B listed with audio input modality; audio is supported only on E2B and E4B edge models. Directly affects deployment decisions.
- Second (Gemma): MedGemma "1.5" + January 2026 date — the version number and date do not appear in any authoritative Google source. Flagged as likely confabulated.
- Worst issue (Qwen): Qwen2.5-72B license described as "custom approval"; the actual restriction is non-commercial research only — a hard commercial barrier understated as a minor friction.

**Trust rating summary:**

| Provider | Trust rating | Top 3 corrections needed |
|----------|-------------|--------------------------|
| Anthropic | MEDIUM | Sonnet 4.6 SWE score (49% → 79.6%); Adaptive vs. Extended Thinking; prior image resolution baseline |
| OpenAI | MEDIUM | GPT-5.4 "Nano" variant unconfirmed; o4-mini pricing unverified; Realtime API deprecation date from blog only |
| Google Gemini | MEDIUM | Context window (2M → 1M for Gemini 3.x); Flash-Lite pricing may be Gemini 2.5 carryover; Gemini 2.5 Flash deprecation date unverified |
| xAI Grok | LOW | All pricing from aggregators only; Grok 5 parameter count unverified; two release dates wrong |
| Cohere | HIGH (7/10) | Aya-expanse-32b language count (101 → 23); MTEB score uncited; monthly instance cost math off |
| Meta Llama | HIGH (8/10) | Training tokens (40T → 30T+); Llama 3.1 license linked for Llama 4 claims; pricing inherently volatile |
| Mistral | MEDIUM (6/10) | Mixtral 8x7B params (56B → 46.7B); Mistral Large 3 context (128K → 256K); Large 3 license classification |
| DeepSeek | MEDIUM (7/10) | All pricing stale (V3 rates cited, V4 is current); V3.2 sourcing thin; R1-0528 AIME score confirmed only via image |
| Qwen | MEDIUM (6/10) | Qwen2.5-72B commercial restriction understated; 256K thinking mode misattributed; Qwen3.6-Plus date wrong |
| Gemma | MEDIUM (6/10) | Audio modality error for 26B/31B; MedGemma 1.5 date and version likely confabulated; EmbeddingGemma unconfirmed |

---

## 6. What the pipeline caught that a single agent would have missed

**The Sonnet 4.6 SWE-bench benchmark swap.** A Haiku research agent assigned the January 2025 Claude 3.5 Sonnet figure (49%) to Claude Sonnet 4.6, which actually scores 79.6%. This is not a minor rounding error — it is a 30-point misattribution that would cause a learner to rate Claude Sonnet as substantially weaker at coding than it actually is. A single-pass agent building a comparison table would have propagated this error into the final course with high confidence. The adversarial reviewer caught it because it was cross-checking against the official model announcement page.

**The Gemini 3.x context window inflation.** The research agent reported 2M tokens (the Gemini 2.0 Pro experimental figure) for Gemini 3.x Pro. The official Gemini 3 launch blog and model card both state 1M. Without a second-pass validator, a learner comparing Gemini 3.1 Pro against Claude Opus (also 1M) would have concluded Gemini had a 2× context advantage that does not exist.

**The DeepSeek pricing staleness.** By the time the validation ran, the DeepSeek API had transitioned from V3-era pricing ($0.28/M input) to V4 models with different price points (V4-Flash at $0.14/M, V4-Pro at $1.74/M). A learner using the research report to compare DeepSeek against competitors would be working from outdated cost data. This was caught not because the research agent hallucinated, but because the world changed faster than a single-pass pipeline could track.

**The MedGemma 1.5 confabulation.** A specific version number ("1.5") and a specific month (January 2026) that appear in no authoritative Google source. This is the clearest example of a hallucinated detail — plausible-sounding, well-formatted, but not traceable to primary docs. Single-agent pipelines are most vulnerable to this pattern because confident formatting suppresses doubt.

**The Grok aggregator cascade.** The xAI report is the clearest case of a structural sourcing failure: most numerical claims (pricing, release dates, parameter counts for unreleased models) were sourced to aggregator sites rather than docs.x.ai. A single-agent pipeline would not flag this distinction. The adversarial reviewer did, and rated the report LOW — the only correct outcome given that xAI does not publish a public pricing table.

**Adversarial review as a default pattern.** These five catches share a common mechanism: a second agent with explicit authority to disagree, equipped with search tools and a mandate to trace every numerical claim to a primary source. The research agent's job was to gather and synthesize; the validator's job was to distrust and verify. Separating these roles is more effective than asking one agent to do both — the researcher's default mode is forward momentum, not skepticism.

---

## 7. What the pipeline still cannot guarantee

**Coordinated staleness.** If the primary sources themselves are out of date — official pricing pages not yet updated, model cards with stale benchmarks — both the researcher and the validator will retrieve the same incorrect data. The DeepSeek pricing case shows this risk: V4 pricing may have been on the official page but under a different model name than the researcher searched for. Validators using the same web they searched cannot escape this.

**Aggregator laundering.** When official docs are sparse (xAI, some Mistral models), researchers fall back to aggregators. Validators then face the same unavailability of primary sources. The result is that unverifiable claims get labeled `Unverified` rather than corrected — which is honest but still leaves gaps.

**Benchmark comparisons across providers.** When Haiku reports "Maverick outperforms GPT-4o on multimodal benchmarks," it typically sources this to Meta's own blog — a vendor claim, not an independent evaluation. Validators can check whether the claim exists in the source, but cannot independently run the benchmarks. Learners should treat all benchmark comparisons in this course as vendor-sourced unless a third-party leaderboard link is provided.

**Model release velocity.** This course reflects a single point in time (April 23, 2026). DeepSeek V4 pricing emerged between the research and validation phases. Pricing, model names, and capability claims have a short half-life in this market — assume any specific number may be stale within weeks.

---

## 8. Recommendations for your agent harnesses

### Memory file hygiene

Use the four memory types that Claude Code supports, and be deliberate about which tier each piece of information belongs in:

- **Global CLAUDE.md** (`~/.claude/CLAUDE.md`): Permanent cross-project preferences — tech stack, AWS profile, CLI conventions, anti-hallucination rules. Anything you'd want every agent, every project, to know. Keep it short; long global context degrades focus.
- **Project CLAUDE.md** (`.claude/CLAUDE.md` at repo root): Project-specific conventions — infra topology, dbt model naming, deployment targets, required file paths. Regenerate this whenever project structure changes.
- **User memories** (feedback/preference): Things Claude should remember about how you work — "always vi, never nano," "CLI commands on separate lines." Trigger on `/memory` or explicit feedback.
- **Reference memories**: Living documents like model pricing tables or API endpoint lists. Because these go stale, date-stamp them and treat them as "valid as of X, verify before use."

Write memories when a pattern recurs 3+ times, not after a single use. Delete stale ones aggressively — outdated memory is worse than no memory.

### Model selection: Opus vs. Sonnet vs. Haiku

| Task type | Model | Reasoning |
|-----------|-------|-----------|
| Planning, architecture decisions, final compilation | Opus 4.7 | Needs to hold large context and reason across many inputs; pays for itself in quality |
| Code review, adversarial validation, synthesis across 2-5 documents | Sonnet 4.6 | Strong reasoning at 60% the cost; ideal for judgment tasks |
| Bulk extraction, file reading, parallel search, boilerplate generation | Haiku 4.5 | 20% the cost of Opus; sufficient for bounded, well-defined tasks |

The multiplier effect is real: 10 Haiku agents cost roughly what 2 Sonnet agents cost, and far less than 1 Opus agent for equivalent output volume.

### Claude Code vs. Codex vs. Gemini CLI

| Tool | Best fit | When to avoid |
|------|----------|---------------|
| **Claude Code** | Agentic coding with full repo context, multi-file refactors, CI/CD hooks, scheduled tasks, long-running sessions | When you need OpenAI-native workflows or want 1M+ context on a budget |
| **Codex CLI** | OpenAI-flavored terminal agent; MCP-compatible; good if your stack already uses Azure OpenAI or GPT-5.5 for other workloads | If you want deep Claude-ecosystem hooks (skills, CLAUDE.md, session memory) |
| **Gemini CLI** | 1M–2M context window for large codebase analysis; free tier for experimentation; Google-ecosystem integration (BigQuery, Vertex) | When you need reliable production SLA or deep agentic coding (Claude Code is stronger here) |

Rule of thumb: default to Claude Code for all active development; reach for Gemini CLI as a secondary tool when you need to ingest a very large context (a whole lineage graph, an entire IaC state file) without paying Opus rates; drop in Codex CLI only when the surrounding stack is already OpenAI-native.

### Subagent dispatch patterns

**Parallel fan-out.** Dispatch all independent subagents in a single message. Wall-clock time equals the slowest agent, not the sum. Use this for research, file generation, and any task that can be decomposed into N independent units.

**File-based handoff.** Subagents write outputs to predictable paths; the orchestrator reads files, not raw tool output. This keeps the main-session context window lean, lets you re-run any phase independently, and makes outputs inspectable without running the whole pipeline.

**Self-contained prompts.** Each subagent prompt should include everything it needs: task, constraints, output format, output path. No conversation history. This keeps input tokens small and prevents cross-contamination between agents.

**Model override on the Agent tool.** Pass the model parameter explicitly when dispatching subagents — do not inherit the orchestrator's model. Use `model: "claude-haiku-4-5"` for bulk work, `model: "claude-sonnet-4-6"` for review tasks. This is the primary cost lever in a multi-agent pipeline.

### Anti-confabulation controls

**Inline citation rule.** Require every concrete claim (number, version, date, price) to carry a source URL inline. This forces the agent to surface the evidence chain rather than synthesizing from memory. Claims without citations get the `Unverified` label; they appear in output but are flagged for downstream correction.

**Explicit Unverified markers.** Do not silently drop uncertain claims — mark them. This was the research pipeline's most effective anti-hallucination behavior. Downstream agents can then decide whether to verify, caveat, or omit.

**Adversarial second pass before anything learner-facing.** The validation phase caught five material errors that would have reached learners otherwise. Make adversarial review a default step in any pipeline that produces external-facing content. The reviewer's prompt should explicitly say: "Your job is to distrust, not synthesize. Trace every number to a primary source."

**Distinguish vendor claims from independent benchmarks.** If a benchmark comparison is sourced to the provider's own blog, mark it `[vendor claim]`. Only treat it as verified if it appears on an independent leaderboard (LMSys Arena, SWE-bench official, MMLU papers).

### Hooks and skills to automate this pipeline

The following Claude Code hooks and skills would make this pipeline repeatable with minimal manual intervention:

- **`greenfield-execution` hook (PostToolUse):** After each research subagent writes its file, trigger a lightweight citation-completeness check — count `Unverified` labels and flag reports where >20% of numerical claims are unverified.
- **`verification-before-completion` skill (already available):** Before the compiler assembles the final course, run a pre-completion check that surfaces all `Unverified` and `DISPUTED` markers from validation reports, forcing the orchestrator to decide on each one rather than silently passing them through.
- **`pipeline-code-review` skill (already available):** Use this as the template for the adversarial validation phase — it is structurally identical to what Reviewer 1–5 did.
- **Scheduled task for pricing refresh:** DeepSeek pricing went stale between research and validation. A scheduled Claude Code task running weekly against the 10 providers' pricing pages (using Gemini CLI for bulk reading, Haiku for extraction) could maintain a `pricing-snapshot.md` with date stamps, feeding future course runs.

---

## 9. Reusable prompt patterns

### Research agent template

```
You are a research agent. Your task: produce a structured report on [PROVIDER NAME] as an LLM provider.

Output file: [PATH]

Required sections (in order):
1. Provider Overview
2. Current Model Family (as of [DATE])
3. Pricing & Access
4. Context Window & Capabilities
5. Notable Strengths (numbered list)
6. Notable Weaknesses / Tradeoffs (numbered list)
7. Ecosystem & Tooling
8. When to Choose This Provider
9. Official Documentation & Sources

Citation rule: Every concrete claim — version number, price per token, context window size, release date, benchmark score — must include a source URL inline as a Markdown link. If you cannot find a primary source for a claim, label it "Unverified" explicitly. Do not invent numbers. Do not assert facts from training data without a live source.

Use web search tools to retrieve current information from official documentation, not secondhand aggregators. If official docs are unavailable, cite the best available source and mark the claim Unverified.
```

### Adversarial reviewer template

```
You are an adversarial fact-checker. Your task: cross-check every specific claim in the two research reports below against authoritative primary sources.

Reports to review:
1. [PATH TO REPORT A]
2. [PATH TO REPORT B]

Output file: [PATH TO VALIDATION FILE]

For each report, produce:
- **Verified claims**: Claims you confirmed against a primary source (include the source).
- **Disputed claims**: Claims that contradict what you found at the primary source. State the correct value and where you found it.
- **Unverifiable claims**: Claims you could not confirm from any authoritative source. Note why.
- **Trust rating**: HIGH / MEDIUM / LOW with a one-paragraph verdict.

Rules:
- Your job is to distrust, not to synthesize. Assume errors exist; find them.
- Aggregator sites (third-party pricing tables, unofficial blogs) are not primary sources. Only accept official documentation, official announcements, or peer-reviewed papers as verification.
- Benchmark comparisons sourced to a vendor's own blog must be labeled [vendor claim], not verified.
- Do not accept a claim as verified just because it is stated confidently or is plausible. Trace it.
```

### Documentation agent template

```
You are the documentation agent for a multi-agent research pipeline. Your task: produce a meta-report (PROCESS-NOTES.md) explaining how the course was built, what went right and wrong, and how the findings apply to the learner's own agent harnesses.

Read these files in order:
1. [SYLLABUS PATH]
2. [ALL RESEARCH FILE PATHS]
3. [ALL VALIDATION FILE PATHS]

Output file: PROCESS-NOTES.md

Required sections:
1. Pipeline overview (table of phases, models, outputs)
2. Planning phase (what the planner decided)
3. Research phase (how subagents ran, citation compliance)
4. Token-conservation strategy (concrete numbers, cost rationale)
5. Validation findings (per-pairing summary, trust rating table)
6. What the pipeline caught that a single agent would have missed
7. What the pipeline cannot guarantee (honest limitations)
8. Recommendations for the learner's own agent harnesses (specific, actionable)
9. Reusable prompt patterns (copy-pasteable templates)

Tone: information-dense, no fluff. Use tables where they compress information. Budget: 1500–2500 words. Do not speculate about pipeline mechanics you cannot observe directly from the files — mark anything uncertain as a hypothesis.
```
