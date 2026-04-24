# The LLM Landscape — Spring 2026

**Built by:** a 5-phase multi-agent pipeline (1 Opus planner → 10 Haiku researchers → 5 Sonnet adversarial validators → 1 Sonnet documentation agent → Opus compiler)
**Compiled:** 2026-04-23
**Source material:** `research/` (raw per-provider reports) and `validation/` (adversarial fact-checks). This course applies the validators' corrections inline. Claims the validators could not confirm are marked **[UNVERIFIED]**.

---

## 0. How to read this course

Every provider section has the same shape. Within sections:
- **Bold** = a fact verified against primary sources (vendor docs, model cards, official blog).
- **[UNVERIFIED]** = a claim the adversarial reviewer could not confirm from an authoritative source. Treat as a hypothesis, not a fact.
- **[CORRECTED]** = the research agent had the number wrong and the validator corrected it. The corrected value is the one shown.

This is the point of the pipeline: a single research agent hallucinates; a second-pass adversarial reviewer catches it. The errors the pipeline caught on this run are called out in `PROCESS-NOTES.md §5` and summarized at the end of this course.

---

## 1. The landscape at a glance

| # | Provider | Tier | Flagship (2026) | Context | License / Access | One-line pitch |
|---|----------|------|------------------|---------|------------------|----------------|
| 1 | Anthropic | Closed | Claude Opus 4.7 | 1M | API + Bedrock + Vertex | Frontier agentic coding + Claude Code CLI |
| 2 | OpenAI | Closed | GPT-5.5 / o-series | 1M | API + Azure | Broadest product surface, strong reasoning via o-series |
| 3 | Google DeepMind | Closed | Gemini 3.1 Pro | **1M [CORRECTED]** | Gemini API + Vertex | Native multimodal (text/image/audio/video) |
| 4 | xAI | Closed | Grok 4 / 4.1 Fast | 2M (Fast variants) | API (docs.x.ai) | Real-time X data, rapid iteration — **low source quality** |
| 5 | Cohere | Closed | Command A (03-2025) | 256K | API + Bedrock + Azure + OCI + on-prem | Enterprise RAG + multilingual focus |
| 6 | Meta | Open-weight | Llama 4 Scout / Maverick | 10M (Scout) / 1M (Maverick) | Llama Community License (700M MAU limit) | Largest open ecosystem |
| 7 | Mistral | Mixed | Mistral Large 3 (open-weight), Mixtral 8x22B (Apache-2) | 256K (Large 3, **[CORRECTED]**) | Apache-2 on several; MNPL on Codestral | European flagship; strong MoE lineage |
| 8 | DeepSeek | Open-weight | DeepSeek-V3, R1 (+ V4 on API) | 128K (V3/R1) | MIT on weights | Frontier reasoning at ~1/10 the price |
| 9 | Alibaba (Qwen) | Open-weight | Qwen3-235B-A22B, Qwen3.6 | 32K native / 131K YaRN (Qwen3); 262K (Qwen3.5+) | Apache-2 on Qwen3 series; non-commercial research license on Qwen2.5-72B | Best multilingual + coder variants |
| 10 | Google (Gemma) | Open-weight | Gemma 4 (31B dense, 26B MoE) | 128K / 256K | **Apache-2 on Gemma 4; custom Gemma ToU on 2/3 (not OSI-approved)** | Small-to-mid from a frontier lab |

---

## 2. Closed-source providers

### 2.1 Anthropic — Claude

**Current family:** Opus 4.7 (released 2026-04-16), Sonnet 4.6, Haiku 4.5. Earlier Opus 4.6 / Sonnet 4 / original Opus 4 being sunset 2026-06-15.

**Pricing per MTok** (input / output):
- Opus 4.7: **$5 / $25**
- Sonnet 4.6: **$3 / $15**
- Haiku 4.5: **$1 / $5**
- Cache hit: **0.1× base input** (90% savings). Batch API: 50% off everything.

**Context windows:** Opus 4.7 / 4.6 / Sonnet 4.6 = **1M tokens**. Haiku 4.5 = **200K**.

**Capabilities:**
- Prompt caching (5 min and 1 hr TTLs, 1.25× / 2× write cost).
- **Sonnet 4.6 scores 79.6% on SWE-bench Verified [CORRECTED — research agent had 49%, which is the Jan 2025 Claude 3.5 Sonnet figure].** Haiku 4.5 = 73.3%.
- Vision: Opus 4.7 handles up to **2,576 px long-edge** images (>3× prior models).
- **Extended Thinking on Sonnet 4.6 + Haiku 4.5; Adaptive Thinking on Opus 4.7** (the research agent conflated these).
- Tool use, computer use (research preview, macOS only), Managed Agents ($0.08 / session-hour).
- Batch API output up to 300K tokens via `output-300k` beta header on Opus 4.7 / Sonnet 4.6.

**Ecosystem:** Claude Code CLI (the thing you're using right now), AWS Bedrock, GCP Vertex AI, MCP protocol, plus direct API.

**Choose when:** you are writing an agent that reads code, writes code, and runs tools — Anthropic remains the frontier on agentic coding workloads. Pair Opus for hard reasoning, Sonnet for day-job, Haiku for bulk.

---

### 2.2 OpenAI — GPT + o-series

**Current family:** GPT-5.5 (flagship), GPT-5.4, GPT-5.2-Codex, o3, o3-mini, o4-mini, legacy GPT-4.1 / 4o. No `o2` (trademark conflict).

**Pricing per MTok:**
- GPT-5.5: **$5 / $30**
- GPT-5.5 Pro: **$30 / $180**
- o3: **$2 / $8** (after the June 2025 price drop)
- o1: **$15 / $60**
- o3-mini / o4-mini: **[UNVERIFIED]** — validator could not find these on official sources at review time.

**Context windows:** GPT-5.5 = **1M tokens**. o-series contexts are smaller and vary by model.

**Capabilities:** Responses API (current), Assistants API deprecated with **sunset 2026-08-26**, Realtime API, Code Interpreter, Batch API, function/tool calling, fine-tuning on selected models.

**"Nano" variant:** **[UNVERIFIED]** — research agent listed a GPT-5.4 Nano; validator found no confirmation in official sources.

**Ecosystem:** Azure OpenAI, Codex CLI (agentic coding, open-source).

**Choose when:** you want the broadest ecosystem, easiest enterprise path via Azure, or o-series for math/logic-heavy reasoning that benefits from explicit deliberation.

---

### 2.3 Google DeepMind — Gemini

**Current family:** Gemini 3.1 Pro (flagship, released 2025-11-18), Gemini 3 Flash, 3.1 Flash-Lite, 3.1 Flash Live, 3.1 Flash TTS, Gemini 3 Deep Think. Plus Veo 3.1 (video), Imagen 4, Lyria 3 Pro.

**Context window:** **1M tokens on Gemini 3.1 Pro [CORRECTED — research agent claimed 2M, which only existed on the experimental Gemini 2.0 Pro]**.

**Pricing per MTok:**
- Gemini 3.1 Pro: **$2 / $12** (≤200K prompt), **$4 / $18** (>200K)
- Gemini 2.5 Flash: **$0.30 / $2.50**
- Batch API: **50%** off standard rates.

**Capabilities:** Native multimodality (text/image/audio/video), code execution tool, grounding with Google Search, function calling. Deep Think mode for hard reasoning.

**Access paths:** Gemini API, Vertex AI, AI Studio, Firebase AI Logic, Gemini CLI.

**Choose when:** your workload is genuinely multimodal, or you need the cheapest large-context tier for RAG — Flash pricing is competitive and the 1M context (real, not 2M) still handily beats most competitors' defaults.

---

### 2.4 xAI — Grok

**⚠️ Lowest-trust section in this course.** Validator rated this LOW because xAI does not publish a public pricing table on docs.x.ai; nearly every specific number in the research came from unofficial aggregators (mem0.ai, felloai.com, artificialanalysis.ai). The claims below may be correct, but treat them as rumors pending primary sources.

**Confirmed facts:**
- Grok 3 trained on Colossus (Memphis cluster), **released 2025-02-19 [CORRECTED from 2025-02-17]**.
- **Grok 4 released 2025-07-14 [CORRECTED from 2025-07-09]**.
- Grok 4 Fast + Grok 4.1 Fast: **2M-token context**.
- Grok 3 / 3 Mini knowledge cutoff: November 2024.
- API is OpenAI- and Anthropic-SDK compatible.

**[UNVERIFIED] — do not rely on:**
- Pricing for any Grok model (sourced only to aggregators).
- The "6-trillion-parameter Grok 5" and Q2 2026 timeline (sourced to felloai.com only — textbook confabulation risk).
- Grok 4 base context at 256K (aggregator-only).
- Prompt caching 75–90% discounts (aggregator-only).
- Grok 4.3 Beta with native video (2026-04-17).

**Choose when:** you need real-time X (Twitter) data or are already building inside the X platform. Outside that niche, the sourcing problems should make you wait for clearer primary docs.

---

### 2.5 Cohere — Command

**Current family:** Command A (03-2025, flagship, 256K context / 8K output), Command A Reasoning (256K / 32K), Command A Vision (128K / 8K), Command A Translate (8K / 8K), Command R+ (08-2024, 128K / 4K), Command R (08-2024, 128K / 4K), Command R7B (12-2024, 128K / 4K).

**Pricing per MTok:**
- Command R+: **$2.50 / $10**
- Command R: **$0.50 / $1.50**
- Aya Expanse (8B / 32B): **$0.50 / $1.50**
- Command A: **[UNVERIFIED]** — not yet on the public pricing page.

**Embeddings / rerank:** Embed v4.0 (128K context, 256–1536 dims), Rerank v4.0 Pro / Fast (32K), Rerank v3.5 (4K). **[UNVERIFIED]** MTEB 65.2 claim for Embed v4.0 — no authoritative source found.

**Aya:** Tiny Aya (global, 3.35B, 70 languages) + regional variants (fire / earth / water) released Feb 2026. **[CORRECTED]** `c4ai-aya-expanse-32b` covers **23 languages, not 101** (the 101-language figure belongs to a separate research-track Aya model).

**Ecosystem:** Bedrock, Azure AI Foundry, OCI, private-cloud / on-prem deployments.

**Choose when:** enterprise RAG with strict deployment requirements (VPC, on-prem, data residency), or heavy multilingual workloads — Cohere's rerank + embed pipeline is genuinely distinctive.

---

## 3. Open-weight / open-source providers

### 3.1 Meta — Llama

**Current family (Llama 4, released April 2025):**
- **Scout**: 17B active / 109B total, 16 experts, **10M context**.
- **Maverick**: 17B active / 400B total, 128 experts, **1M context**.
- **Behemoth**: 288B active / ~2T total, 16 experts — still training, unreleased.

**Training:** **>30 trillion tokens [CORRECTED — research agent stated 40T, off by ~25%]**. 12 supported languages. Native early-fusion multimodality. Knowledge cutoff Aug 2024.

**License:** Llama Community License. **700M-MAU threshold is real and precise:** if your product exceeded 700M MAU in the preceding calendar month when you access the model, you must request a separate license from Meta. Everyone else gets royalty-free commercial use with attribution + use-policy compliance. **Note:** Llama 4 may have its own license — do not assume the Llama 3.1 license URL applies verbatim.

**Hosted access:** AWS Bedrock, Azure AI Foundry, GCP Vertex AI, plus inference providers (DeepInfra, Together, Fireworks, Groq, Replicate). Official Llama API in free preview since April 2025.

**Ecosystem:** `llama.cpp`, Ollama, Unsloth, LLaMA-Factory — the densest open-model tooling.

**Choose when:** you want open weights you can fine-tune and run anywhere, at any scale below 700M MAU, with huge context on Scout.

---

### 3.2 Mistral

**Open-weight (Apache-2):** Mistral 7B, **Mixtral 8x7B (46.7B total / 12.9B active [CORRECTED — research agent said 56B, which is the naive 8×7 calc that ignores shared attention layers])**, Mixtral 8x22B (141B / 39B, 64K context), Mistral Nemo (12B, 128K), Mistral Small family.

**Open-weight (other license):** Codestral (MNPL — *Mistral Non-Production License*, research only).

**Premier tier — mostly open-weight with commercial API:** **Mistral Large 3 — 675B total / 41B active, 256K context [CORRECTED from 128K]**, **classified as open-weight per docs.mistral.ai [CORRECTED — research agent classified as closed-weight]**.

**Pixtral (multimodal):** Pixtral 12B (Apache-2), Pixtral Large (commercial). Pixtral Large pricing is **[UNVERIFIED]**.

**Ecosystem:** `la Plateforme` API, Le Chat, Azure AI Foundry, AWS Bedrock, GCP Vertex Model Garden.

**Choose when:** European data-residency matters, or you need a genuinely Apache-2 MoE baseline (Mixtral 8x22B). Codestral is strong for code but the MNPL rules out production unless you pay.

---

### 3.3 DeepSeek

**Weights (all MIT on the repos):**
- **DeepSeek-V3**: 671B total / 37B active per token, 128K context, trained on 14.8T tokens / 2.788M H800 GPU-hours.
- **DeepSeek-R1**: 671B / 37B, 128K. AIME 2024 79.8%, MATH-500 97.3% (HF model card).
- **Distilled R1**: 1.5B / 7B / 8B / 14B / 32B / 70B.

**Pricing on the official DeepSeek API — [IMPORTANT CORRECTION]:** The research agent's price table (`$0.28/M input`, `$0.42/M output`) is **V3-era and now stale**. The platform has moved to V4 aliases:
- **V4-Flash:** **$0.14 / $0.28 per MTok** (cache miss).
- **V4-Pro:** **$1.74 / $3.48 per MTok** (cache miss).
- `deepseek-chat` and `deepseek-reasoner` aliases now route to V4 and the old aliases will be deprecated.

Even at V4-Pro rates, DeepSeek remains dramatically cheaper than Western frontier models — that is the single clearest reason to care.

**Caveats:**
- Data-residency concerns — the hosted API runs in China. Several EU regulators have raised issues (Italian Garante banned the app in 2025; IAPP has tracked the inquiries).
- For sensitive workloads, self-host the MIT weights (Together, Fireworks, or your own GPUs).

**Choose when:** cost-per-token is the dominant constraint, or you specifically want open-weight frontier reasoning. Avoid the hosted API for anything with data-residency exposure — pull the weights and host them yourself.

---

### 3.4 Alibaba — Qwen

**Qwen3 series (all Apache-2):**
- **Qwen3-235B-A22B**: 235B total / 22B active. **32K native, 131K via YaRN**. *Research agent's "256K thinking mode" claim is misattributed — that figure belongs to Qwen3.5, not Qwen3-235B-A22B.*
- Qwen3 smaller dense variants (0.6B through 72B).

**Qwen3.5 (Feb–Mar 2026, Apache-2):** 0.8B / 2B / 4B / 9B / 27B dense; 35B-A3B, 122B-A10B, 397B-A17B MoE. Native **262K** context.

**Qwen3.6 (April 2026):** Qwen3.6-27B open weight (Apache-2, 262K native). Qwen3.6-Plus released **2026-04-02 [CORRECTED from 2026-03-30/31]**, API-only with 1M context. Qwen3.6-Max-Preview released 2026-04-20.

**⚠️ License warning:** Qwen2.5-72B is **not generally commercial.** It uses a *Qwen Research License* that is non-commercial; commercial deployment requires a separate paid agreement with Alibaba. Do not read "custom license" as "minor friction" — it is a hard commercial barrier. **Use Qwen3 weights if you need production commercial use.**

**Multimodal:** Qwen2.5-VL (3B / 7B / 32B / 72B), Qwen2-Audio, Qwen2.5-Omni (text / audio / image / video end-to-end). Coder variants through Qwen3-Coder.

**Access:** Alibaba Cloud Model Studio / DashScope (pricing varies by region), HuggingFace, OpenRouter, Together.

**Choose when:** multilingual is a hard requirement (Qwen leads on Chinese-plus-rest-of-Asia benchmarks), or you want a strong Apache-2 coder baseline. Steer clear of Qwen2.5-72B unless you have Alibaba commercial terms in hand.

---

### 3.5 Google — Gemma

**Gemma 4 (April 2026):** E2B, E4B (edge), 26B MoE (~3.8B active), 31B Dense. **Apache-2 license [NEW — a break from earlier Gemma releases]**.
- Context: **128K on E2B/E4B, 256K on 26B/31B**.
- **Modalities [CORRECTED]:** E2B / E4B support audio input; **26B and 31B do NOT accept audio** (research agent claimed otherwise). All accept text + vision.
- Arena leaderboard: 31B reported #3 (source: third-party; framing "globally" vs "among open models" is ambiguous).

**Gemma 3 (1B, 4B, 12B, 27B)** and **Gemma 2 (9B, 27B):** Custom **Gemma Terms of Use (NOT OSI-approved)** + a prohibited-use policy. This is distinct from Apache-2 — read the terms before shipping Gemma 2/3 in a product.

**Specialized variants (confirmed existence, some details unverified):** MedGemma (released alongside Gemma 4; **the research agent's "MedGemma 1.5, January 2026" is unsupported — likely hallucinated**), CodeGemma, PaliGemma 2, ShieldGemma 2, RecurrentGemma (Griffin architecture).

**Access:** Vertex AI, Kaggle, HuggingFace, Ollama. Heavy on-device / quantization support.

**Choose when:** you need a frontier-backed small open model (27B–31B range), especially for on-device or edge deployment. Gemma 4's switch to Apache-2 finally makes it redistributable without the ToU caveats that dogged Gemma 2/3.

---

## 4. Decision matrix — how to pick

| Constraint | Top pick | Runner-up |
|------------|----------|-----------|
| **Agentic coding / tool use** | Claude Sonnet 4.6 (79.6% SWE-bench) | GPT-5.2-Codex, DeepSeek-R1 |
| **Frontier reasoning, price no object** | Claude Opus 4.7 or GPT-5.5 Pro | OpenAI o3, Gemini 3 Deep Think |
| **Biggest useful context** | Llama 4 Scout (10M) | Claude 1M tier, Gemini 3.1 Pro 1M |
| **Cheapest frontier-ish reasoning** | DeepSeek-V4-Flash | Gemini 2.5 Flash, Haiku 4.5 |
| **Multimodal (vision + audio + video)** | Gemini 3.1 Pro (native) | Llama 4 (early-fusion) |
| **Enterprise RAG + on-prem** | Cohere Command A | Llama 4 self-hosted |
| **Multilingual** | Qwen3 series | Cohere Aya / Command A Translate |
| **On-device / edge** | Gemma 4 E2B/E4B | Llama 3.2 1B/3B, Qwen3 small |
| **True Apache-2 open weights at frontier-ish scale** | Mixtral 8x22B, Qwen3-235B-A22B, Gemma 4 31B | Llama 4 (but note MAU license) |
| **Real-time X data** | Grok (with eyes open re: sourcing) | — |

---

## 5. What the adversarial review pipeline caught

The research agents (Haiku) were useful, fast, and cheap — and they still produced enough errors to seriously mislead a learner. The adversarial reviewers (Sonnet) caught:

| # | Provider | Error | Severity |
|---|----------|-------|----------|
| 1 | Anthropic | Sonnet 4.6 SWE-bench listed as 49% (actual 79.6% — the 49% is a Jan 2025 Claude 3.5 Sonnet number) | **HIGH** |
| 2 | Gemini | Gemini 3.1 Pro context stated as 2M (actual 1M) | **HIGH** |
| 3 | Mistral | Mixtral 8x7B stated as 56B total params (actual 46.7B — naive MoE math) | Medium |
| 4 | Mistral | Mistral Large 3 context stated as 128K (actual 256K), license stated as closed (actual open-weight) | Medium |
| 5 | DeepSeek | Entire pricing table was V3-era; V4 models now on API at different rates | **HIGH** |
| 6 | Qwen | Qwen2.5-72B license soft-pedaled as "custom approval" (actual: non-commercial research only) | **HIGH** |
| 7 | Gemma | Audio modality falsely claimed for 26B / 31B (audio only on E2B/E4B) | Medium |
| 8 | Meta Llama | Training token count stated as 40T (actual ">30T") | Low |
| 9 | Cohere | Aya Expanse 32B stated as 101 languages (actual 23) | Medium |
| 10 | Grok | Entire pricing section + "6T-param Grok 5" claim sourced only to unofficial aggregators | Low trust on section |

Takeaway: **never ship a single-pass research output to a downstream consumer — human or model — without an adversarial pass.** The cost of the second pass (5 Sonnet calls here) was cheap insurance against each of the 10 errors above. See `PROCESS-NOTES.md` for the token-conservation math.

---

## 6. Applying this to your own agent harnesses

The documentation agent is writing a dedicated deep-dive in `PROCESS-NOTES.md §8`. The headlines:

1. **Model-tier by phase.** Planning + final composition = Opus. Adversarial review + synthesis = Sonnet. Bulk web-gathering and extraction = Haiku. Never put Opus in a long-tail loop.
2. **Parallel subagent dispatch.** 10 Haiku agents in a single tool-use block ran concurrently. Wall-clock cost: ~2 minutes total. Sequential would have been ~15. Same billable tokens, 7× shorter feedback loop.
3. **File-based handoff between agents.** Subagents wrote to `research/*.md`. The main thread read the final files, not the raw tool output. This keeps the orchestrator's context clean — critical for long sessions.
4. **Self-contained prompts.** Each subagent prompt was complete — target, output path, required sections, citation rule, budget. No conversation history pushed down. Shorter input, predictable output.
5. **Mandatory inline citations + `[UNVERIFIED]` markers.** The single most effective anti-hallucination rule. Every concrete claim required `[source](url)`. The validators then grade those sources.
6. **Adversarial second pass is the defining architectural choice.** Ten errors caught — every one of them was the kind of confidently-stated falsehood that a naive single-agent pipeline would hand to the user. This pattern generalizes: any agent output destined for a human or a downstream agent should go through an adversarial checker tuned for the specific failure modes (stale pricing, inconsistent MoE math, license misclassification, unreleased-version confabulation).
7. **Memory hygiene.** Save the *patterns* from this run to memory (for example: "Haiku research + Sonnet validation + Opus compose is a cheap, reliable pipeline for fact-dense deliverables"), not the facts themselves — the facts go stale in weeks, the pattern lasts.

See `PROCESS-NOTES.md` for the full breakdown and reusable prompt templates.
