# Alibaba Qwen: Open-Weight LLM Family

## Provider Overview

[Qwen (Tongyi Qianwen)](https://qwenlm.github.io) is Alibaba's family of open-weight large language models, developed by Alibaba Cloud's Qwen team. Qwen prioritizes multilingual support (100+ languages), extreme context lengths, and computational efficiency through mixture-of-experts (MoE) architecture. Unlike fully proprietary models, Qwen weights are available for download and local deployment, making it attractive for organizations prioritizing model ownership and data privacy. The lineup spans from 0.5B parameter models to 235B+ parameter MoE variants, with specialized versions for vision, audio, and code generation.

## Current Model Family (as of 2026)

### Qwen3.6 (Latest, April 2026)
- **Qwen3.6-27B** [open-weight, released April 22, 2026](https://huggingface.co/Qwen/Qwen3.6-27B)
- **Qwen3.6-35B-A3B** (MoE: 35B total, 3B activated) [available on HuggingFace](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)
- **Qwen3.6-Plus-Preview** (API only, 1M context) [released March 30-31, 2026, via OpenRouter](https://openrouter.ai/qwen/qwen3.6-plus-preview)
- **Native context**: 262,144 tokens; **extensible to 1,010,000 tokens**
- **License**: [Apache 2.0](https://github.com/QwenLM/Qwen3.6)

### Qwen3.5 (February 2026)
- **Sizes**: 0.8B, 2B, 4B, 9B, 27B, 35B-A3B (MoE), 122B-A10B (MoE), 397B-A17B (MoE)
- **Native context**: 262,144 tokens
- **License**: [Apache 2.0](https://github.com/QwenLM/Qwen3)

### Qwen3 (May 2025)
- **Flagship**: Qwen3-235B-A22B (235B total, 22B activated per token) [Apache 2.0 license](https://huggingface.co/Qwen/Qwen3-235B-A22B)
- **Other sizes**: 32B, 8B variants
- **Context**: 32K native, extensible to 131K (YaRN), supports 256K thinking mode
- **Training**: ~36 trillion tokens across 119 languages

### Qwen2.5 (September 2024)
- **Sizes**: 0.5B, 1.5B, 3B, 7B, 14B, 32B, 72B
- **License**: Mixed — [Qwen3 series is Apache 2.0](https://github.com/QwenLM/Qwen3); [Qwen2.5 is mixed](https://github.com/QwenLM/Qwen) (most models Apache 2.0, some 3B/72B variants under custom "Qwen" license)
- **Context**: [128K tokens](https://huggingface.co/Qwen/Qwen2.5-72B)

### Specialized Variants
- **Qwen2.5-Coder** (32B): [73.7% on Aider, 92.7% HumanEval](https://arxiv.org/pdf/2409.12186) — SOTA coding benchmark performance
- **Qwen2.5-VL** (3B, 7B, 32B, 72B): [Vision-language, 256K context](https://github.com/QwenLM/Qwen2.5-VL), [79.8% document OCR accuracy](https://huggingface.co/Qwen/Qwen2.5-VL-72B)
- **Qwen3-VL** (235B-A22B): [256K-token multimodal context](https://github.com/QwenLM/Qwen3-VL)
- **Qwen2.5-Omni** (3B, 7B): [End-to-end multimodal: text, audio, image, video, streaming speech](https://github.com/QwenLM/Qwen2.5-Omni)
- **Qwen3-Omni** (TTS + streaming ASR + reasoning): [1.22 WER on LibriSpeech, 234ms latency](https://arxiv.org/html/2509.17765v1)

## Pricing & Access

### Official: DashScope / Alibaba Cloud Model Studio
[DashScope pricing](https://www.alibabacloud.com/help/en/model-studio/model-pricing) uses per-token billing with tiered discounts:
- **Input tokens**: Standard rate; **20% cost if implicit cache hit**, **10% if explicit cache hit**
- **Batch API**: 50% discount on both input and output tokens for asynchronous jobs
- **Free tier**: Limited access in Singapore region
- **Savings plans**: $10–$5,000 prepay options for volume discounts

[Qwen-Max (top tier)](https://www.alibabacloud.com/help/en/model-studio/what-is-qwen-llm), Qwen-Plus (balanced), Qwen-Flash/Turbo (fast/cheap) available via DashScope.

### Third-Party Hosts
- **[OpenRouter](https://openrouter.ai/qwen/)**: 68+ Qwen models (Qwen3.6, Qwen3.5, Qwen2.5 variants) with unified API
- **Fireworks AI**: Available via OpenRouter provider selection
- **Together AI**: Limited Qwen coverage (verify current offerings)
- **SiliconFlow, NVIDIA NIM, Ollama**: Community availability for open-weight models

**Exact per-token rates**: Unverified — consult DashScope pricing page for current rates.

## Context Window & Capabilities

| Model | Native Context | Extended Context | Key Feature |
|-------|---|---|---|
| Qwen3.6-Plus | 262K | **1M tokens** | Latest, most capable |
| Qwen3.5 | 262K | — | Efficient mid-tier |
| Qwen3-235B-A22B | 32K | 131K (YaRN) | Flexible reasoning toggle |
| Qwen2.5-72B | [128K](https://huggingface.co/Qwen/Qwen2.5-72B) | — | Stable, widely deployed |
| Qwen2.5-VL-72B | [256K](https://huggingface.co/Qwen/Qwen2.5-VL-72B) | — | Multimodal; SOTA OCR |

**Reasoning modes** (Qwen3+): Dual-mode architecture with `/think` and `/no_think` toggles — complex problems use step-by-step reasoning; simple queries skip overhead.

**Multilingual**: [100+ languages](https://arxiv.org/html/2505.09388v1) and dialects; particularly strong in Chinese, Asian languages, and European languages.

## Notable Strengths

1. **Extreme context windows**: [Qwen3.6 reaches 1M tokens](https://www.buildfastwithai.com/blogs/qwen-3-6-plus-preview-review), enabling document/codebase-scale reasoning unavailable in most competitors.

2. **MoE efficiency**: Sparse activation reduces inference cost and latency vs. dense models of equivalent capacity. [Qwen3-235B activates only 22B per token](https://huggingface.co/Qwen/Qwen3-235B-A22B).

3. **Coding performance**: Qwen2.5-Coder and Qwen3-Coder [lead open-source benchmarks](https://dev.to/best_codes/qwen-3-benchmarks-comparisons-model-specifications-and-more-4hoa); [Qwen3-Coder achieves 69.6% on SWE-bench](https://www.appypieautomate.ai/blog/comparison/grok-vs-deepseek-vs-openai-vs-claude-vs-qwen-vs-gemini), rivaling commercial models.

4. **Open weights**: Qwen3 series released under [Apache 2.0](https://github.com/QwenLM/Qwen3), enabling commercial use, fine-tuning, and on-premise deployment without licensing friction.

5. **Multimodal ecosystem**: Vision, audio, video, speech in single models (Qwen2.5-Omni, Qwen3-Omni).

6. **Cost**: [Qwen2.5-Max costs $0.38/1M input tokens vs. GPT-4o ~$3.80](https://www.appypieautomate.ai/blog/comparison/grok-vs-deepseek-vs-openai-vs-claude-vs-qwen-vs-gemini) — 10x cheaper for comparable reasoning.

## Notable Weaknesses / Tradeoffs

1. **Western ecosystem bias**: Less integration in mainstream Western AI apps and frameworks compared to ChatGPT/Claude. Community support strongest in Chinese/Asian markets.

2. **Creative/narrative tasks**: [Weaker than Claude for storytelling and cultural content generation](https://www.appypieautomate.ai/blog/comparison/grok-vs-deepseek-vs-openai-vs-claude-vs-qwen-vs-gemini).

3. **Non-coder variants struggle with complex code**: Qwen2.5-7B/14B lag specialized coders on advanced coding tasks; recommend Coder variants for production use.

4. **License fragmentation**: Qwen2.5 has mixed licensing (some models custom "Qwen" license requiring commercial approval); Qwen3 fully Apache 2.0 but ecosystem still evolving.

5. **Thinking mode overhead**: Reasoning mode increases latency; must be explicitly toggled, unlike models with integrated chain-of-thought.

## Ecosystem & Tooling

- **[Qwen Code](https://github.com/QwenLM/qwen-code)**: Terminal AI agent supporting Qwen models + plugin architecture
- **Framework support**: Ollama, vLLM, SGLang, LMStudio, MLX-LM, llama.cpp, KTransformers for local inference
- **[Documentation](https://qwen.readthedocs.io/)**: Official guides for API use, fine-tuning, deployment
- **HuggingFace Hub**: [All open weights on Qwen org](https://huggingface.co/Qwen)
- **NVIDIA NIM**: Qwen3-235B deployable via NVIDIA's managed inference service
- **OpenAI-compatible API**: [DashScope supports OpenAI SDK calls](https://www.alibabacloud.com/help/en/model-studio/compatibility-of-openai-with-dashscope)

## When to Choose This Provider

**Choose Qwen if:**
- You need **extreme context windows** (>256K tokens) for long-document analysis, full-codebase reasoning, or RAG-at-scale
- **Coding quality** is critical — Qwen-Coder variants match or exceed commercial models in SWE-bench and HumanEval
- **Cost per inference** matters — MoE and caching discounts reduce costs 5–10x vs. alternatives
- You operate in **Asian markets** or need multilingual support (100+ languages)
- You require **on-premise/air-gapped deployment** — Apache 2.0 weights allow full control
- You want **reasoning flexibility** — toggleable thinking mode balances accuracy and latency

**Avoid Qwen if:**
- You prioritize **narrative/creative writing** — Claude excels here
- You need **tight Western SaaS integrations** — ChatGPT ecosystem is larger
- **Simplicity matters** — reasoning toggle adds configuration overhead vs. models with built-in reasoning

## Official Documentation & Sources

- [Qwen LLM Hub](https://qwenlm.github.io) — Blog, releases, research
- [GitHub: QwenLM](https://github.com/QwenLM) — Qwen3, Qwen2.5, Qwen-Code, Qwen-VL repos
- [HuggingFace Qwen Org](https://huggingface.co/Qwen) — Open-weight model cards and downloads
- [Alibaba Cloud Model Studio](https://www.alibabacloud.com/help/en/model-studio) — API docs, DashScope pricing
- [Qwen Documentation](https://qwen.readthedocs.io/) — Setup, API reference, fine-tuning guides
- [Technical Reports](https://arxiv.org/abs/2505.09388) — Qwen3 (arxiv 2505.09388), Qwen2.5-Coder (2409.12186)
- [OpenRouter](https://openrouter.ai/qwen/) — Unified API access to 68+ Qwen models
