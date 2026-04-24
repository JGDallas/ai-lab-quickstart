# Validation Report — Reviewer 4
**Scope:** Mistral + DeepSeek
**Reviewer model:** Sonnet 4.6

---

## Mistral

### Verified claims
- **Mixtral 8x7B: Apache 2.0 license** — Confirmed via huggingface.co/mistralai/Mixtral-8x7B-v0.1 (apache-2.0 tag).
- **Mixtral 8x22B: Apache 2.0 license, 141B total params, 39B active, 64K context** — Confirmed via mistral.ai/news/mixtral-8x22b and HuggingFace model card.
- **Mistral Nemo: 12B params, 128K context, Apache 2.0** — Confirmed via huggingface.co/mistralai/Mistral-Nemo-Base-2407.
- **Codestral: MNPL license (not Apache 2.0)** — Confirmed via HuggingFace model card for Codestral-22B-v0.1; the report correctly notes MNPL.
- **Mistral Large 3: 675B total params, 41B active params (MoE)** — Confirmed via docs.mistral.ai model card.
- **Mixtral 8x22B context window: 64K** — The official announcement states 64K, not 65K. The 1K discrepancy is trivial and likely a rounding artifact; not a material error.

### Disputed claims
- **Mixtral 8x7B total parameters: "56B"** — DISPUTED. The report states "56B parameters (8 experts of 7B each)." The correct figure from the official Mistral blog and HuggingFace model card is **46.7B total parameters** (12.9B active per token). The "8 × 7B = 56B" calculation assumes no parameter sharing across expert layers; this is mathematically incorrect because the attention layers are shared. This is a factual error that will confuse learners about MoE architecture.
- **Mistral Large 3 context window: "128K"** — DISPUTED. The official Mistral model card at docs.mistral.ai shows **256K tokens**, not 128K. This is a significant understatement of the model's capability.
- **Mistral Large 3 classified as "Closed-Weight / Premier"** — DISPUTED. The official docs.mistral.ai model page describes Mistral Large 3 as **"open-weight"** with weights available. Placing it exclusively in the closed-weight section is a license classification error.
- **Mixtral 8x22B context window: "65K"** — MINOR DISPUTE. The official announcement states **64K**, not 65K. Likely a rounding error but technically inaccurate.
- **Pixtral Large pricing: "estimated $1.50–$3.00/M input"** — UNVERIFIABLE (see below), but the report itself flags this as an estimate. Acceptable if clearly labeled, which it is.

### Unverifiable claims
- **Mistral Small 4 specs (context window, full capability set)** — Report correctly marks these as unspecified or unverified.
- **Mistral Medium 3.1 specs** — Report correctly marks as unverified.
- **Pixtral Large exact pricing** — Report explicitly flags as unverified with an estimate range. Acceptable.
- **Mistral Large 3 output speed: "~38 tokens/sec"** — Plausible but sourced from a third-party review site; not verifiable from official docs in this session.
- **Voxtral TTS license: CC BY-NC 4.0** — Report states this but the mistral.ai/models page lists Voxtral as open-weight without specifying the exact license variant here. Could not confirm CC BY-NC 4.0 specifically from authoritative sources in this session.

### Trust rating
**6 / 10** — Two substantive errors (Mixtral 8x7B parameter count, Mistral Large 3 context window) and one license classification dispute (Mistral Large 3 as closed-weight). The parameter count error reflects a common MoE misconception. The context window error (128K vs. 256K) is a significant capability misinstatement that could directly mislead learners.

### One-paragraph verdict
The Mistral report is well-structured and largely accurate on license classifications, pricing, and ecosystem details, but contains two factual errors significant enough to require correction before publication. First, Mixtral 8x7B's total parameters are stated as 56B — the correct figure is 46.7B, and the distinction matters because it reflects a misunderstanding of MoE parameter sharing. Second, Mistral Large 3's context window is stated as 128K when official documentation confirms 256K — a 2× understatement of a key capability metric. Additionally, Mistral Large 3 is classified as closed-weight, whereas Mistral's own documentation describes it as open-weight. These errors cluster around model architecture and capability specs, suggesting the researcher relied on secondary sources rather than official model cards for those fields.

---

## DeepSeek

### Verified claims
- **DeepSeek-V3: 671B total parameters, 37B active per token, 128K context, MIT License** — Confirmed via huggingface.co/deepseek-ai/DeepSeek-V3.
- **DeepSeek-R1: 671B total parameters, 37B active, 128K context, MIT License** — Confirmed via huggingface.co/deepseek-ai/DeepSeek-R1.
- **DeepSeek-R1 AIME 2024: 79.8%, MATH-500: 97.3%** — Confirmed via HuggingFace R1 model card.
- **V3 trained on 14.8 trillion tokens, 2.788M H800 GPU hours** — Cited with arxiv paper reference (2412.19437); consistent with the technical report.
- **Distilled variants available: 1.5B, 7B, 8B, 14B, 32B, 70B** — Confirmed via GitHub deepseek-ai/DeepSeek-R1.
- **Data privacy and China regulatory concerns** — Factual claims about IAPP reporting and Italian Garante ban are cited from named sources; consistent with widely reported events.

### Disputed claims
- **DeepSeek API pricing: "$0.28/M input (standard), $0.028/M cached, $0.42/M output" applying to V3/R1** — DISPUTED. As of the date of this review, the DeepSeek API pricing page (api-docs.deepseek.com/quick_start/pricing/) lists **V4-Flash** and **V4-Pro** as current models, with different price points. V4-Flash input (cache miss) is $0.14/M, output $0.28/M; V4-Pro input (cache miss) is $1.74/M, output $3.48/M. The API doc notes that model aliases `deepseek-chat` and `deepseek-reasoner` now route to V4 variants and will be deprecated. The pricing figures in the report appear to reflect an earlier snapshot (likely V3-era pricing), meaning all stated prices are potentially outdated and could be significantly off.
- **"Pricing identical across V3.2 variants and R1 models"** — DISPUTED. The current pricing page does not show V3.2 or R1 as distinct line items; both appear subsumed under V4 aliases. This claim cannot be confirmed and may be stale.
- **DeepSeek-V3.2: 163K–164K context window** — UNVERIFIABLE from current official sources (see below). The cited URL (api-docs.deepseek.com/news/news251201) was not independently confirmed in this session.
- **R1-0528 achieves "87.5% on AIME 2025"** — PARTIALLY VERIFIABLE. The api-docs.deepseek.com/news/news250528 page confirms R1-0528 exists and references benchmark improvements via an image, but the specific 87.5% number could not be confirmed from text content in this session. The claim is plausible and sourced, but learners should be told the primary citation is a benchmark image, not a peer-reviewed table.

### Unverifiable claims
- **DeepSeek-V3.2: "integrates reasoning directly into tool-use"** — Sourced to api-docs.deepseek.com/news/news251201; not independently confirmed in this session. Plausible given V3.2's described capabilities but treat as unverified.
- **DeepSeek-V3.2-Speciale: "Gemini-3.0-Pro–level performance"** — No authoritative source provided. This is a comparative benchmark claim without a citation or paper link. Flag as unverified.
- **32B distill achieves "72.6% AIME 2024"** — Cited to GitHub deepseek-ai/DeepSeek-R1. Plausible given R1 paper benchmarks, but was not confirmed from the GitHub page directly in this session.

### Trust rating
**7 / 10** — Core architectural facts (parameter counts, context windows, MIT license, R1 benchmarks) are accurate and well-cited. The primary weakness is that all API pricing figures appear stale — the DeepSeek platform has moved to V4 models with substantially different pricing. The V3.2 and V3.2-Speciale sections have thin sourcing. The R1-0528 AIME 2025 benchmark score is plausible but confirmed only from an image, not parseable text.

### One-paragraph verdict
The DeepSeek report is accurate on the most important architectural and licensing facts — parameter counts, MIT license, and R1 benchmark scores from the HuggingFace model card are all confirmed. However, the pricing section is the single largest risk: the entire price table appears to reflect V3-era rates that are now superseded by V4 models at the DeepSeek API. Stating "$0.28/M input" as current pricing when the platform has released V4-Flash at $0.14/M and V4-Pro at $1.74/M (cache miss) could lead learners to make incorrect cost comparisons. The V3.2 and V3.2-Speciale sections are also lightly sourced and should be treated with caution.

---

## Cross-report observations

1. **Stale pricing is the highest-risk issue across both reports.** The Mistral report cites third-party aggregator sites for pricing; the DeepSeek report cites pricing that predates V4 model releases. Both need re-verification against live official pricing pages before publication.

2. **MoE parameter math error is systemic.** The Mixtral 8x7B "56B" error (correct: 46.7B) is a known, common mistake — multiplying expert count by expert size without accounting for shared layers. Reviewers should scan all MoE parameter claims across the course for the same error pattern.

3. **License boundary for Mistral Large 3 is genuinely ambiguous.** Official docs call it "open-weight" while the API access model resembles a proprietary tier. Both reports (and external sources) handle this inconsistently. A clear editorial note on the distinction between "open-weight" and "open-source" / "Apache 2.0" would prevent recurring confusion in the course.
