# Validation Report — Reviewer 3
**Scope:** Cohere + Meta Llama
**Reviewer model:** Sonnet 4.6

---

## Cohere Command

### Verified claims
- **Model names and context windows**: All seven Command models listed match docs.cohere.com exactly — `command-a-03-2025` (256k/8k), `command-r-plus-08-2024` (128k/4k), `command-r7b-12-2024` (128k/4k), `command-r-08-2024` (128k/4k), `command-a-reasoning-08-2025` (256k/32k), `command-a-vision-07-2025` (128k/8k), `command-a-translate-08-2025` (8k/8k). VERIFIED.
- **Embed v4.0**: 128k context, 256–1536 dimensions. VERIFIED against docs.cohere.com.
- **Rerank v4.0-pro / v4.0-fast**: 32k context. Rerank v3.5: 4k context. VERIFIED.
- **Command R+ (08-2024) pricing**: $2.50/1M input, $10.00/1M output. VERIFIED against cohere.com/pricing.
- **Command R (08-2024) pricing**: $0.50/1M input, $1.50/1M output. VERIFIED.
- **Aya Expanse (8B/32B) pricing**: $0.50/1M input, $1.50/1M output. VERIFIED.
- **Command A pricing unverified**: The report correctly flags Command A pricing as unverified. VERIFIED (honest disclosure).
- **Tiny Aya — global model**: 3.35B parameters, 8k context, 70 languages. VERIFIED.
- **Tiny Aya regional variants (fire, earth, water)**: These exist. VERIFIED — fire=South Asia, earth=West Asia/Africa, water=Europe/Asia-Pacific. Report's description of regions differs slightly ("Asia-Pacific" vs. "water") but is directionally correct.
- **Tiny Aya launch date (February 2026)**: VERIFIED against blog post date.
- **AWS Bedrock, Azure AI Foundry, OCI availability**: VERIFIED via deployment docs.
- **embed-multilingual-v3.0**: 512 context, 1024 dimensions. VERIFIED.

### Disputed claims
- **c4ai-aya-expanse-32b supports 101 languages**: The report states "101 languages." Official docs.cohere.com states this model serves **23 languages**, not 101. The 101-language figure belongs to a different Aya research model (Aya Expanse in a research context), not the API-accessible `c4ai-aya-expanse-32b`. DISPUTED — likely conflation of two different Aya offerings.
- **Dedicated instance pricing — Embed 4 Small at $4/hour (~$2,500/month)**: Cohere's pricing page shows Embed 4 Small at $4.00/hour = ~$2,920/month (730 hrs), not $3,250. The $3,250 figure corresponds to the Medium tier at $5/hour. The report's "$4–5/hour" range is correct, but the "$3,250–3,650/month" bracketing is inaccurate for the low end. Minor but misleading for procurement decisions. DISPUTED.
- **embed-v4.0 MTEB score of 65.2 (highest as of November 2025)**: No authoritative source confirmed this score or the date. Not found on docs.cohere.com. DISPUTED — treat as unverified benchmark claim.

### Unverifiable claims
- **Command R+ "competes comparably with Claude 3 Sonnet and GPT-4 Turbo" on ToolTalk/BFCL**: Report cites a third-party article (the-decoder.com), not the actual benchmark leaderboard. The claim may be outdated relative to current model generations. UNVERIFIABLE from official sources in this session.
- **"Rerank improves search precision by 10–30% over vector search alone"**: No source cited; marketing-range figure. UNVERIFIABLE.
- **Cohere $240M ARR, 50% QoQ growth**: Sourced from Futurumgroup analysis, not Cohere's own reporting. UNVERIFIABLE as a precise figure.

### Trust rating
**7 / 10** — Model specs and API pricing are accurate. One significant factual error (101 vs. 23 languages for `c4ai-aya-expanse-32b`) and one benchmark claim (MTEB 65.2) that lacks a verifiable source. Pricing disclosure is notably honest about gaps.

### One-paragraph verdict
The Cohere report is structurally sound and the core model specs, pricing, and deployment options all check out against official documentation. The single most important error is stating that `c4ai-aya-expanse-32b` covers 101 languages when official docs confirm 23 — the 101-language figure belongs to a separate research track. The MTEB score of 65.2 for embed-v4.0 appears without a link or timestamp and should be removed or sourced. The dedicated-instance monthly cost math is slightly off at the low end. Benchmark comparisons to Claude 3 Sonnet and GPT-4 Turbo are plausible but sourced from a third-party article rather than primary leaderboard data. Learners should be warned about the language-count error specifically, as it is directly contrary to official documentation.

---

## Meta Llama

### Verified claims
- **MAU threshold of 700 million**: VERIFIED precisely against the Llama Community License (Section 2). The exact clause reads: "if...the monthly active users...is greater than 700 million monthly active users in the preceding calendar month, you must request a license from Meta." The 700M figure and the "Meta's sole discretion" characterization are both accurate.
- **Llama 4 Scout**: 17B active parameters, 109B total, 16 experts, 10M context window. VERIFIED against ai.meta.com/blog.
- **Llama 4 Maverick**: 17B active parameters, 400B total, 128 experts. VERIFIED.
- **Llama 4 Behemoth**: 288B active, ~2T total, 16 experts, unreleased. VERIFIED.
- **Maverick context window — 1M tokens**: The model card at llama.com confirms Maverick's max context is 1M tokens. The report's "512K–1M" framing is acceptable (512K may reflect a practical deployment context); 1M is the official figure.
- **Scout context window — 10M tokens**: VERIFIED.
- **12 supported languages for Llama 4**: VERIFIED (Arabic, English, French, German, Hindi, Indonesian, Italian, Portuguese, Spanish, Tagalog, Thai, Vietnamese).
- **Native multimodality / early fusion architecture**: VERIFIED against Meta's blog.
- **Llama 4 knowledge cutoff August 2024**: VERIFIED against model card.
- **AWS Bedrock, Azure AI Foundry, Google Vertex AI**: All three confirmed available for Llama 4 Scout and Maverick.
- **Llama API free preview launched April 2025 alongside Llama 4**: VERIFIED against ai.meta.com/blog.

### Disputed claims
- **"40 trillion tokens" training**: The report states Llama 4 was trained on "40 trillion tokens." The official Meta blog states "more than 30 trillion tokens" — explicitly described as "more than double the Llama 3 pre-training mixture." The 40T figure does not appear in any authoritative source found. DISPUTED — off by ~25%, and the direction of error overstates the training scale.
- **Llama Community License described as covering "Llama 3.1"**: The license URL in the report (`/llama3_1/license/`) is accurate and the 700M MAU clause is there. However, the report refers to the license generically as covering Llama 4 usage under the same terms. The actual Llama 4 license may differ — the linked license is explicitly version 3.1. This warrants a note that learners should check the Llama 4-specific license separately. DISPUTED as potentially misleading.

### Unverifiable claims
- **DeepInfra pricing ($0.08/$0.30 Scout, $0.15/$0.60 Maverick)**: Third-party pricing, subject to change; not verifiable against an official stable source. Listed with provider attribution, which is appropriate. UNVERIFIABLE (but properly attributed).
- **Together AI Maverick pricing ($0.55/$2.19)**: Same — third-party, volatile. UNVERIFIABLE.
- **"Maverick outperforms GPT-4o and Gemini 2.0 Flash on multimodal benchmarks"**: Meta's own blog makes this claim, but benchmark conditions (prompt format, evaluator, dataset) are not independently verified. Treat as vendor claim. UNVERIFIABLE via independent source.
- **Behemoth "may be cancelled" or status as of April 2026**: Report cites aicerts.ai speculation; no official Meta statement found. UNVERIFIABLE.

### Trust rating
**8 / 10** — License terms (the highest-stakes claim for a learner audience) are precisely correct. Model specs largely match official sources. The 40T training token figure is a clear factual error. The Maverick context window range "512K–1M" is defensible but slightly confusing when the official number is 1M. Third-party pricing is appropriately flagged.

### One-paragraph verdict
The Meta Llama report handles the most legally important claim — the 700M MAU threshold — with precision, quoting the correct license and characterization. Model architecture specs for Scout, Maverick, and Behemoth match official sources. The primary factual error is the training token count: 40 trillion is stated confidently but the official figure is "more than 30 trillion." Learners who later check Meta's blog will encounter a direct contradiction. The report also applies the Llama 3.1 license URL to Llama 4 without noting that Llama 4 carries its own license agreement, which could mislead learners about what terms actually govern a Llama 4 deployment. Third-party inference pricing is appropriately hedged. Overall a strong report that needs the training-token correction before publication.

---

## Cross-report observations

1. **Benchmark claims without primary sources**: Both reports cite benchmark comparisons (Cohere tool use vs. Claude/GPT-4, Maverick vs. GPT-4o) sourced from third-party articles or vendor blogs rather than the actual leaderboards. This is a recurring pattern across the pipeline and should be flagged as a structural issue — require primary leaderboard links or remove the comparisons.

2. **Third-party pricing tables**: Both reports include third-party API pricing (Cohere dedicated instances, Llama inference providers) that is inherently volatile. Both handle this reasonably, but the pipeline should adopt a consistent disclaimer that per-token prices change frequently and readers should verify at point of use.

3. **Version-locked license links**: The Meta report links to the Llama 3.1 license to make claims about Llama 4 usage. Readers need a direct pointer to the Llama 4 license. Cohere's report avoids this issue by citing current docs correctly.
