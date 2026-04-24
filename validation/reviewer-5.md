# Validation Report — Reviewer 5
**Scope:** Qwen + Gemma
**Reviewer model:** Sonnet 4.6

---

## Qwen

### Verified claims

- **Qwen3.6-27B released April 22, 2026, Apache 2.0** — Confirmed via HuggingFace model card and multiple secondary sources.
- **Qwen3.6-35B-A3B (35B total, 3B activated), Apache 2.0** — Confirmed via HuggingFace and QwenLM GitHub.
- **Qwen3-235B-A22B (235B total, 22B activated), Apache 2.0** — Confirmed directly from HuggingFace model card.
- **Qwen3-235B-A22B native context 32K, extensible to 131K via YaRN** — Confirmed from HuggingFace model card config.
- **Qwen3 series (all open-weight variants) licensed under Apache 2.0** — Confirmed via QwenLM GitHub repo statement.
- **Qwen3.5 sizes include 0.8B, 2B, 4B, 9B, 27B, 35B-A3B, 122B-A10B, 397B-A17B** — Confirmed via secondary sources consistent with HuggingFace listings.
- **Qwen3.5 released across February–March 2026 (flagship Feb 16, medium Feb 24, small Mar 2)** — Confirmed. Report states "February 2026," which is partially accurate; small models were March.
- **Qwen2.5-VL multimodal variants exist (3B, 7B, 32B, 72B), 256K context** — Consistent with HuggingFace listings and GitHub.
- **Qwen2.5-Omni end-to-end multimodal (text, audio, image, video)** — Consistent with GitHub repo.

### Disputed claims

- **DISPUTED: "Qwen2.5 — some 3B/72B variants under custom 'Qwen' license"** — The report's license note is directionally correct but understates the severity. The Qwen2.5-72B and 72B-Instruct use a "Qwen Research License" that explicitly restricts commercial use (non-commercial/research only) and requires separate commercial licensing with undisclosed fees. The report characterizes this only as "custom Qwen license requiring commercial approval," which is vague and does not flag the non-commercial restriction. Learners could misread this as a minor friction item rather than a hard commercial barrier.

- **DISPUTED: "Qwen3-235B-A22B context: 32K native, extensible to 131K (YaRN), supports 256K thinking mode"** — The 32K native and 131K YaRN claims are verified. However, the "256K thinking mode" claim is not substantiated by the Qwen3-235B-A22B model card, which only references 32K/131K. The 256K figure appears to apply to Qwen3.5 models (262,144 tokens native), not Qwen3-235B-A22B. This conflates context windows across model generations.

- **DISPUTED: Qwen3.6-Plus-Preview "released March 30-31, 2026"** — Search results indicate Qwen3.6-Plus was released April 2, 2026, and Qwen3.6-Max-Preview on April 20, 2026. No authoritative source confirms a March 30-31 date. This date appears incorrect.

- **DISPUTED: "Qwen3.6 native context 262,144 tokens; extensible to 1,010,000 tokens"** — The 1M context is confirmed for Qwen3.6-Plus (API-only). The Qwen3.6-27B open-weight model's native context is documented as 262K but the 1M extensibility claim specifically for open weights is unverified; it appears to apply only to the closed API variant.

- **DISPUTED: Qwen2.5-VL-72B context listed as "256K" in the context table** — The HuggingFace model card should be the reference; secondary sources suggest 128K for base Qwen2.5-72B. The VL variant may differ, but the report cites this without distinguishing VL from base context lengths.

### Unverifiable claims

- **Qwen3-Omni "1.22 WER on LibriSpeech, 234ms latency"** — The cited arxiv URL (2509.17765v1) is a September 2025 paper. This specific WER/latency figure cannot be independently confirmed against the paper in this session. Marked unverifiable pending direct paper check.

- **"Qwen2.5-Coder: 73.7% on Aider, 92.7% HumanEval"** — Cited arxiv paper 2409.12186 may contain these figures, but exact numbers cannot be confirmed in this session without reading the paper. Secondary sources are consistent but not authoritative.

- **"OpenRouter: 68+ Qwen models"** — Count is inherently time-sensitive; plausible but unverified in this session.

- **"Qwen3.6-Plus-Preview via OpenRouter"** — OpenRouter availability is plausible but not directly confirmed against current OpenRouter listings.

### Trust rating

**6 / 10** — Core model facts (parameter counts, Apache 2.0 for Qwen3 series) are accurate. However, the report contains at least one incorrect date (Qwen3.6-Plus release), conflates context windows across generations (256K thinking mode attributed to Qwen3-235B-A22B), understates the commercial restriction on Qwen2.5-72B (non-commercial only, not just "custom approval"), and conflates open-weight and API-only context limits for Qwen3.6.

### One-paragraph verdict

The Qwen report is broadly reliable on architecture and Apache 2.0 licensing for the Qwen3/3.5/3.6 series but contains several materially misleading details that would harm learners. Most critically: (1) the Qwen2.5-72B license is not a mere "custom approval" gate — it is a non-commercial research license that prohibits production deployment without a separate commercial agreement, a fact the report soft-pedals; (2) the "256K thinking mode" context claim is likely misattributed from Qwen3.5 to Qwen3-235B-A22B; (3) the Qwen3.6-Plus release date is wrong by several weeks; and (4) the 1M context claim blurs the line between the closed API and open-weight variants. The report should not be used without corrections to these four points.

---

## Gemma

### Verified claims

- **Gemma 4 released April 2026 in four sizes: E2B, E4B, 26B MoE, 31B Dense** — Confirmed via official Google blog and DeepMind page.
- **Gemma 4 licensed under Apache 2.0** — Confirmed via official Google blog post and ai.google.dev/gemma/terms, which explicitly redirects Gemma 4 to a separate Apache 2.0 license page.
- **Gemma 2 and Gemma 3 use Google's custom Gemma Terms of Use (NOT OSI-approved)** — Confirmed. The ai.google.dev/gemma/terms page lists Gemma 2/3 under the custom ToU with prohibited-use policy. The report correctly flags this.
- **Gemma 3 available in 1B, 4B, 12B, 27B sizes** — Confirmed via Google Developer Blog.
- **Gemma 4 E2B/E4B: 128K context window; 26B/31B: 256K context window** — Confirmed via official model card and blog post.
- **26B is MoE with ~3.8B activation parameters** — Confirmed via official blog ("only 3.8 billion of its total parameters during inference") and ai.google.dev docs ("activates 4 billion parameters per token" — consistent rounding).
- **Gemma 4 31B ranked #3 on Arena AI leaderboard** — Multiple secondary sources confirm this. Described as #3 globally (not just open models), which the report correctly cites from a third-party source with appropriate hedging.
- **Gemma 3 includes 270M micro-model** — Plausible based on the blog reference but not directly confirmed from official source in this session.
- **MedGemma, CodeGemma, PaliGemma 2, ShieldGemma 2, RecurrentGemma** — Existence confirmed via official Google documentation links.

### Disputed claims

- **DISPUTED: "Gemma 4 (26B, 31B): Input Modalities — Text, Vision, Audio"** — This is materially incorrect. Authoritative sources (official model card, LiteLLM GitHub issues) confirm audio input is supported only on E2B and E4B edge models, not on 26B or 31B. The 26B and 31B support text and vision (images/video frames) but reject audio input. The report's context table incorrectly lists Audio as a modality for the larger models.

- **DISPUTED (minor): "Gemma 4 capabilities: video understanding"** — The 26B/31B appear to support video frames as image sequences, but the distinction between true video understanding and frame sampling is not clarified. The audio confusion above likely stems from this same area of imprecision.

- **DISPUTED: "MedGemma 1.5 (4B, January 2026)"** — Search results and official MedGemma documentation date the model as released alongside or after Gemma 4 (April 2026). A January 2026 release date for MedGemma 1.5 is not confirmed by authoritative sources and is likely fabricated or confused with a different release. The "1.5" version designation also does not appear in official Google documentation, which simply calls it "MedGemma."

- **DISPUTED: "TranslateGemma (4B, 12B, 27B): 55-language translation"** — The cited source is therift.ai (a third-party news site), not an official Google source. The size variants and exact language count for TranslateGemma could not be confirmed against authoritative documentation in this session.

### Unverifiable claims

- **"Gemma 3 includes 270M micro-model for constrained environments"** — Not confirmed from the Google Developer Blog link provided; the blog mentions 1B as the smallest. Requires direct verification against the releases page.

- **"RecurrentGemma: Griffin architecture, constant memory after 2,048 tokens"** — Plausible based on known Griffin architecture properties, but the specific 2,048-token threshold for constant memory is not confirmed in this session.

- **"EmbeddingGemma: on-device text embeddings"** — Listed as a specialized variant but not findable in official Gemma documentation reviewed. May be a community fork or confusion with another model.

- **"Arena AI leaderboard #3 globally vs. #3 among open models"** — Multiple secondary sources conflict on whether it is #3 globally or #3 among open models. The exact framing matters and cannot be definitively resolved without directly reading the Arena leaderboard at the time of release.

### Trust rating

**6 / 10** — The Gemma report is accurate on license distinctions (Gemma 4 = Apache 2.0; Gemma 2/3 = custom ToU) and core model sizes/context windows. However, it contains a significant factual error (audio modality for 26B/31B) and a likely hallucinated release date and version number for MedGemma (January 2026 / "1.5"). TranslateGemma details rely on non-authoritative sources.

### One-paragraph verdict

The Gemma report correctly handles the most common failure mode for this family — license classification — by distinguishing Gemma 4's Apache 2.0 from the earlier custom ToU and explicitly noting the non-OSI status. However, the report contains a clear factual error in the modality table: audio input is NOT available on Gemma 4's 26B or 31B models, only on E2B/E4B edge variants. The MedGemma 1.5 entry is suspicious — the version number "1.5" and the January 2026 date do not appear in any authoritative Google source and should be flagged as likely confabulated. EmbeddingGemma also cannot be confirmed as an official Gemma release. The audio modality error is the most harmful because it directly affects deployment decisions.

---

## Cross-report observations

1. **Shared failure mode — modality overclaiming**: Both reports overstate multimodal capabilities. The Gemma report incorrectly grants audio to 26B/31B; the Qwen report attributes 256K context to a thinking mode that may not apply to the model cited (Qwen3-235B-A22B).

2. **License treatment quality diverges**: The Gemma report handles license nuance well (custom ToU for Gemma 2/3, Apache 2.0 for Gemma 4). The Qwen report does the opposite — correctly identifies Apache 2.0 for Qwen3 but significantly undersells the commercial restriction on Qwen2.5-72B (non-commercial research only, not just "custom approval").

3. **Third-party source reliance**: Both reports cite third-party aggregator sites (appypieautomate.ai, therift.ai, tech-insider.org) for claims that should be verified against primary sources. Arena leaderboard rankings from these sources are volatile and should not be stated as settled facts.

4. **Hallucination risk concentration**: The MedGemma "1.5" + January 2026 date (Gemma report) and the Qwen3.6-Plus March 30-31 date (Qwen report) are the highest-risk confabulation candidates — specific version numbers and dates that do not match authoritative evidence. These should be stripped or corrected before learner delivery.
