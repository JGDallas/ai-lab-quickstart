# Validation Report — Reviewer 1
**Scope:** Anthropic Claude + OpenAI GPT
**Reviewer model:** Sonnet 4.6

---

## Anthropic Claude

### Verified claims
- Claude Opus 4.7 released April 16, 2026 — confirmed via anthropic.com/news/claude-opus-4-7
- Opus 4.7 pricing: $5 input / $25 output per MTok — confirmed via platform.claude.com/docs/en/about-claude/pricing
- Sonnet 4.6 pricing: $3 input / $15 output per MTok — confirmed via platform.claude.com/docs/en/about-claude/pricing
- Haiku 4.5 pricing: $1 input / $5 output per MTok — confirmed via platform.claude.com/docs/en/about-claude/pricing
- Cache hit rate: 0.1x base input price (90% savings) — confirmed via pricing page
- Batch API discount: 50% on all tokens — confirmed; Opus 4.7 batch: $2.50 input / $12.50 output MTok
- Context windows: Opus 4.7, Opus 4.6, Sonnet 4.6 all at 1M tokens; Haiku 4.5 at 200K — confirmed via models overview page
- Managed Agents session runtime: $0.08 per session-hour — confirmed via pricing page
- Opus 4.7 vision resolution up to 2,576 pixels on long edge — confirmed via anthropic.com/news/claude-opus-4-7
- Haiku 4.5 SWE-bench Verified score: 73.3% — confirmed via anthropic.com/news/claude-haiku-4-5
- Prompt cache TTL: both 5-minute and 1-hour durations available (1.25x and 2x write costs respectively) — confirmed via pricing page
- Cache TTL default dropped from 1 hour to 5 minutes in early March 2026 — corroborated by GitHub issue #46829 and multiple tech outlets
- Batch API output-300k beta header supports up to 300K output tokens for Opus 4.7 / Sonnet 4.6 — confirmed via models overview page
- Deprecated models: Claude Sonnet 4 and Claude Opus 4 (original, 20250514 versions) sunset June 15, 2026 — confirmed via models overview page

### Disputed claims
- **"Sonnet 4.6 scored 49.0% on SWE-bench Verified"** — Critically wrong. The 49% figure belongs to Claude 3.5 Sonnet (announced January 2025). Claude Sonnet 4.6 scores **79.6%** on SWE-bench Verified per anthropic.com/news/claude-sonnet-4-6 and multiple corroborating sources. The report also attributes this score in one location to "Opus 4.6," which is equally incorrect.
- **"Opus 4.7 includes high-resolution image support up to 2576 pixels, up from 1568 px on prior models"** — Partially misleading. The Anthropic announcement states the prior limit was approximately 860px (Opus 4.7 handles over 3x as many pixels as prior models, not ~1.6x). The 1568px figure cannot be verified from official sources.
- **Extended thinking: "Opus 4.7 and Sonnet 4.6 support extended thinking"** — Partially wrong. Per the official models overview, Opus 4.7 supports Adaptive Thinking (not Extended Thinking). Extended Thinking is listed for Sonnet 4.6 and Haiku 4.5. The report conflates these two distinct features.
- **"Claude lacks mainstream awareness vs. OpenAI's ChatGPT (68% market share) and Google Gemini (18.2%)"** — These statistics are sourced solely from axios.com (a secondary aggregator), not an official or primary research source. Market share figures are unverifiable from authoritative sources and should be treated as estimates.

### Unverifiable claims
- "April 2026 security incident exposed internal Claude Code files" — sourced to theregister.com; cannot be verified against an official Anthropic statement
- "Unauthorized access to Mythos preview model under investigation" — sourced to axios.com; unconfirmed by Anthropic
- "Claude Code was tested for removal from Pro tier in April 2026" — sourced to theregister.com; Anthropic has not published an official statement confirming this
- "Compute capacity straining under surge in demand for Opus 4.7" — claim sourced to axios.com; no official Anthropic capacity statement found
- Detailed benchmark breakdowns (MMLU, GSM8K) for Opus 4.7 not published — the report itself flags this as unverified, which is appropriate

### Trust rating: MEDIUM

### Verdict
The report is accurate on pricing, context windows, and model availability — all high-impact API facts check out. However, it contains a serious factual error: it assigns Sonnet 4.6 a SWE-bench score of 49%, a figure that actually belongs to Claude 3.5 Sonnet from over a year earlier. Sonnet 4.6's real score is 79.6%. It also misattributes Extended Thinking availability to Opus 4.7 (which uses Adaptive Thinking). Several "weakness" claims rest entirely on secondary press sources without official corroboration. The pricing and infrastructure facts are solid; the benchmark and feature claims require correction before learner-facing use.

---

## OpenAI GPT + o-series

### Verified claims
- GPT-5.5 exists and was officially released by OpenAI — confirmed via openai.com/index/introducing-gpt-5-5/
- GPT-5.5 pricing: $5 input / $30 output per MTok — confirmed via OpenAI search results citing the official API pricing page
- GPT-5.5 context window: 1M tokens — confirmed via OpenAI announcement and search results
- GPT-5.5 Pro pricing: $30 input / $180 output per MTok — confirmed via search results citing official OpenAI pricing
- o3 pricing: $2.00 input / $8.00 output per MTok — confirmed via OpenAI community thread citing official pricing page (post-June 2025 price reduction)
- o1 pricing: $15 input / $60 output per MTok — confirmed via OpenAI official pricing page search result
- o3 released April 16, 2025; o4-mini released April 16, 2025 — confirmed via openai.com/index/introducing-o3-and-o4-mini/
- o3-mini released January 31, 2025 — confirmed via OpenAI announcements
- Assistants API deprecation sunset: August 26, 2026 — confirmed via community.openai.com official deprecation notice
- o2 skipped due to O2 trademark conflict — confirmed as common knowledge corroborated by multiple sources

### Disputed claims
- **"GPT-5.4 family (March 5, 2026): Includes GPT-5.4 Pro, GPT-5.4 standard, GPT-5.4 Mini, and GPT-5.4 Nano"** — The "Nano" variant is unverified. Search results show GPT-5.3 and GPT-5.4 in ChatGPT help docs but do not mention a "Nano" variant. The report cites developers.openai.com/api/docs/models/gpt-5.4, which could not be directly fetched; the Nano claim should be flagged.
- **"o4-mini: $0.50–1.10 input per million tokens"** — The report itself marks this "Unverified." From available search results, o4-mini pricing was not confirmed from a primary official source. Treat as unverified.
- **"GPT-5.5 long-context retrieval performance of 74.0% on MRCR v2 8-needle 512K–1M tasks"** — Sourced to digitalapplied.com (a secondary blog), not directly confirmed from openai.com. Benchmark specifics with this granularity require official sourcing.
- **"GPT-5.2-Codex: consolidated from legacy Codex as part of GPT-5 family"** — The existence of GPT-5.2-Codex and an official announcement page at openai.com/index/introducing-gpt-5-2-codex/ is corroborated by search results, but the characterization "consolidated from legacy Codex" is editorially framed without official wording to that effect.

### Unverifiable claims
- o3-mini pricing — report explicitly marks as "Unverified"; could not be confirmed from official sources in this review
- o4-mini exact price — report marks range as "Unverified"; corroboration needed from platform.openai.com/docs/models/o4-mini
- "Codex CLI is open-source, Rust-based, and runs locally" — cited to developers.openai.com/codex; Rust language claim could not be independently confirmed in this session
- "Realtime API Beta deprecation on May 7, 2026" — sourced to a third-party blog (rahulkolekar.com), not from an official OpenAI changelog or announcement

### Trust rating: MEDIUM

### Verdict
The OpenAI report is accurate on major model names, the fact of GPT-5.5's release, o-series model lineup, and o1/o3 pricing. However, pricing for o4-mini and o3-mini is unverified or explicitly marked uncertain. The "GPT-5.4 Nano" variant is unconfirmed. Several feature claims (Realtime API deprecation date, MRCR retrieval benchmark) depend on third-party blogs rather than official documentation. The report is generally reliable as an overview but overstates confidence on a handful of data points that require verification from platform.openai.com before publication.

---

## Cross-report observations

1. **Worst single error:** The Anthropic report attributes a 49% SWE-bench Verified score to Sonnet 4.6. This is factually wrong by more than 30 percentage points — Sonnet 4.6 scores 79.6%. The 49% figure is a stale holdover from Claude 3.5 Sonnet (January 2025). This is high-severity: a learner comparing vendors based on this report would radically misvalue Claude's coding capability.

2. **Both reports rely on secondary sources for sensitive claims.** Pricing figures sourced to aggregators (aicostcheck.com, digitalapplied.com, rahulkolekar.com) rather than official pricing pages. Pricing changes frequently; these should always be verified against platform.openai.com/api/pricing and platform.claude.com/docs/en/about-claude/pricing before publication.

3. **Internal inconsistency in Anthropic report:** The 49% SWE-bench score is assigned to Sonnet 4.6 in one place, and in another place the same score is attributed to "Opus 4.6 achieving 49.0% on SWE-bench Verified, driving demand for agent-based coding." Neither assignment is correct — again, this is the 3.5 Sonnet figure.

4. **Both reports are current on model naming conventions** and correctly reflect the generational numbering schemes (Claude 4.x tiers, GPT-5.x variants, o-series). No invented model names were detected.
