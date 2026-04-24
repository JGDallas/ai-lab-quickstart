# Meta (Llama Family) — Open-Weight LLM Provider

## Provider Overview

[Meta's Llama](https://www.llama.com/) is the world's most widely adopted open-weight LLM family, offering free, commercially usable models with unrestricted weights under the [Llama Community License](https://www.llama.com/llama3_1/license/). Launched in 2023 as a research model, Llama has evolved into a production-grade foundation for enterprise AI, with ecosystem support across every major cloud platform (AWS, Azure, Google Cloud), third-party inference providers (Together, Fireworks, Groq, Replicate), and local inference engines (llama.cpp, Ollama).

Meta announced [Llama API](https://www.llama.com/products/llama-api/), a free-preview developer platform, in April 2025 [alongside Llama 4](https://ai.meta.com/blog/llamacon-llama-news/). The licensing model permits unrestricted commercial use below 700 million monthly active users; above that threshold, [explicit permission from Meta is required](https://wcr.legal/llama-3-license-700m-mau-limit/).

---

## Current Model Family (as of 2026)

### Llama 4 Series (April 2025 release)
[Llama 4 consists of three multimodal, mixture-of-experts models](https://ai.meta.com/blog/llama-4-multimodal-intelligence/):

- **Scout**: [17 billion active parameters (109B total) with 16 experts, 10M context window](https://www.llama.com/models/llama-4/). Fits on a single NVIDIA H100 GPU via quantization. Optimized for accessibility and document analysis. [Knowledge cutoff: August 2024](https://www.llama.com/docs/model-cards-and-prompt-formats/llama4/).

- **Maverick**: [17 billion active parameters (400B total) with 128 experts, 512K-1M context window](https://www.llama.com/models/llama-4/). Production flagship; outperforms GPT-4o and Gemini 2.0 Flash on multimodal benchmarks. [Knowledge cutoff: August 2024](https://www.llama.com/docs/model-cards-and-prompt-formats/llama4/).

- **Behemoth** (unreleased, training): [288 billion active parameters (2T total) with 16 experts](https://ai.meta.com/blog/llama-4-multimodal-intelligence/). Serves as teacher model; [not publicly available as of April 2026](https://www.aicerts.ai/news/meta-behemoth-cancel-claim-inside-llama-4s-uncertain-future/).

All Llama 4 models support [native multimodality (text + image input), multilingual (12 languages), and 40 trillion tokens training](https://ai.meta.com/blog/llama-4-multimodal-intelligence/).

### Llama 3 Series (2024)

- **Llama 3.3** (70B, text-only): [Matches Llama 3.1 405B performance at 70B scale, 128K context](https://www.datacamp.com/blog/what-is-meta-s-llama-3-3-70b). Optimized for cost-efficient synthetic data generation.

- **Llama 3.2** (1B, 3B, 11B Vision, 90B Vision): [128K context, multimodal vision variants (11B/90B)](https://www.llama.com/docs/model-cards-and-prompt-formats/llama3_2/). Edge-optimized small models and mobile-capable vision reasoning.

- **Llama 3.1** (8B, 70B, 405B): [128K context, foundational model with tool-use, math, and multilingual support](https://ai.meta.com/blog/meta-llama-3-1/). Largest open-weight model at release (405B).

---

## Pricing & Access

### Official Llama API
[Free preview tier (limited capacity)](https://www.llama.com/products/llama-api/); pricing not yet announced for production tier. Provides access to Scout and Maverick models via OpenAI-compatible SDK (Python/TypeScript). [Inputs and outputs are not used for training](https://llamaimodel.com/api/).

### Third-Party Inference Providers

| Provider | Scout | Maverick | Context Pricing Notes |
|----------|-------|----------|--------|
| [DeepInfra](https://deepinfra.com/) | $0.08/$0.30 (input/output per 1M) | $0.15/$0.60 | Cheapest option for Maverick |
| [Groq](https://groq.com/) | $0.11/$0.34 | Unverified — available | Ultra-low latency |
| [Fireworks](https://fireworks.ai/) | Unverified | $0.15/$0.60 | Estimated parity with DeepInfra |
| [Together AI](https://www.together.ai/) | Unverified | $0.55/$2.19 | Premium pricing |
| [Replicate](https://replicate.com/) | Supported | Supported | Time-based pricing (no token rates) |
| [OpenRouter.ai](https://openrouter.ai/) | Free preview | Free preview | Unverified — free tier stated |

### Cloud Platform Availability
- **[AWS Bedrock](https://virtualizationreview.com/articles/2025/04/10/cloud-giants-race-to-provide-same-day-llama-4-ai-model-support.aspx)**: Llama 4 Scout & Maverick available via SageMaker JumpStart and Bedrock (serverless, fully managed).
- **[Azure AI Foundry / Azure Databricks](https://virtualizationreview.com/articles/2025/04/10/cloud-giants-race-to-provide-same-day-llama-4-ai-model-support.aspx)**: Llama 4 Scout & Maverick available.
- **[Google Vertex AI / Model Garden](https://virtualizationreview.com/articles/2025/04/10/cloud-giants-race-to-provide-same-day-llama-4-ai-model-support.aspx)**: Llama 4 Scout & Maverick available for deployment and fine-tuning.

### Self-Hosted / Local Inference
- Free weight downloads (after request form approval) from [llama.com](https://www.llama.com/download/).
- Quantized models available on [Hugging Face](https://huggingface.co/meta-llama).

---

## Context Window & Capabilities

| Model | Context | Modality | Multilingual | Reasoning | Tools |
|-------|---------|----------|--------------|-----------|-------|
| **Scout (L4)** | 10M tokens | Text + Image | 12 languages | Strong | Supported |
| **Maverick (L4)** | 512K–1M tokens | Text + Image | 12 languages | Excellent | Supported |
| **3.3 (70B)** | 128K tokens | Text only | 8 languages | Good | Supported |
| **3.2 (11B/90B Vision)** | 128K tokens | Text + Image | Multilingual | Moderate | Supported |
| **3.1 (405B)** | 128K tokens | Text only | Multilingual | Excellent | Supported |

All models support function calling and agentic workflows.

---

## Notable Strengths

1. **Genuinely Open & Free**: Weights are downloadable and usable without licensing fees (below 700M MAU threshold). No API lock-in; can run locally or on any cloud.

2. **Frontier Performance at Cost**: Llama 4 Maverick [competes with GPT-4o and Gemini 2.0 Flash](https://ai.meta.com/blog/llama-4-multimodal-intelligence/) at fraction of proprietary model cost via third-party APIs.

3. **Native Multimodality**: Llama 4 models use [early-fusion architecture for true text-image understanding](https://ai.meta.com/blog/llama-4-multimodal-intelligence/), not bolted-on vision.

4. **Massive Context**: Scout's 10M context and Maverick's 512K–1M enable long-document analysis, RAG at scale, and few-shot learning.

5. **Ecosystem Maturity**: [llama.cpp](https://github.com/ggerganov/llama.cpp), [Ollama](https://ollama.ai/), [Unsloth](https://unsloth.ai/), [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory), and Hugging Face integration enable local fine-tuning, quantization, and deployment without proprietary tools.

6. **Multi-Cloud Deployment**: Available on AWS, Azure, Google Cloud on day of release.

---

## Notable Weaknesses / Tradeoffs

1. **Restrictive License Above 700M MAU**: [The Llama Community License is not OSI-approved open source](https://wcr.legal/llama-3-license-700m-mau-limit/). Commercial use requires Meta approval if your product/service exceeds [700 million monthly active users](https://www.llama.com/llama3_1/license/), and approval is at "Meta's sole discretion."

2. **Closed Training Data**: Weights are open but training data is proprietary and largely undisclosed. Reproducibility and lineage audit are limited.

3. **Knowledge Cutoff**: [Llama 4 cutoff is August 2024](https://www.llama.com/docs/model-cards-and-prompt-formats/llama4/); no real-time awareness without external retrieval.

4. **Behemoth Not Production-Ready**: [The largest model (2T parameters) remains unreleased as of April 2026](https://www.aicerts.ai/news/meta-behemoth-cancel-claim-inside-llama-4s-uncertain-future/), limiting ultra-high-performance use cases to Maverick.

5. **Variable Inference Costs**: Third-party pricing varies widely ($0.15–$0.55/M input for Maverick); no standardized official pricing tier yet.

6. **Limited Vision Depth**: Llama 4 vision is strong but [Maverick lags Gemini 2.0 Pro on certain visual reasoning benchmarks](https://ai.meta.com/blog/llama-4-multimodal-intelligence/).

---

## Ecosystem & Tooling

### Inference & Deployment
- **[llama.cpp](https://github.com/ggerganov/llama.cpp)**: C/C++ inference engine for GGUF quantized models; runs on CPU/GPU.
- **[Ollama](https://ollama.ai/)**: One-command local deployment; auto-downloads and quantizes.
- **[Hugging Face Inference Endpoints](https://huggingface.co/docs/inference-endpoints/en/engines/llama_cpp)**: Managed hosting with llama.cpp backend.
- **[LM Studio](https://lmstudio.ai/)**, **[text-generation-webui](https://github.com/oobabooga/text-generation-webui)**: GUI tools for local experimentation.

### Fine-Tuning & Training
- **[PyTorch torchtune](https://pytorch.org/torchtune/stable/)**: First-party fine-tuning framework by Meta; supports LoRA, QLoRA, full fine-tuning, RLHF.
- **[Hugging Face PEFT](https://huggingface.co/docs/peft/en/index)**: LoRA, QLoRA, prefix tuning for efficient adaptation.
- **[LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)**: Web UI and CLI for rapid fine-tuning with adapters.
- **[Unsloth](https://unsloth.ai/)**: 2–5x faster fine-tuning with automatic GGUF export.

### Hosting Platforms (Ranked by Adoption)
1. [Together AI](https://together.ai/) — Enterprise support, batch API
2. [Fireworks AI](https://fireworks.ai/) — OpenAI-compatible, serverless
3. [Groq](https://groq.com/) — Lowest latency (specialized hardware)
4. [Replicate](https://replicate.com/) — Simple Python API, async jobs

### Model Hubs
- **[Hugging Face meta-llama organization](https://huggingface.co/meta-llama)**: Official model cards, quantized variants, safetensors.
- **[Ollama Library](https://ollama.ai/library)**: Pre-packaged quantized models (1.5B, 3B, 7B, 13B, etc.).

---

## When to Choose This Provider

**Choose Llama if:**
- You need production-grade open-weight models with full weight access (no vendor lock-in).
- Your product is below 700M MAU and you want zero licensing costs.
- You require long-context capabilities (10M for Scout, 512K–1M for Maverick).
- You plan to fine-tune, quantize, or run locally; ecosystem support is unmatched.
- You want multimodal reasoning (text + image) without proprietary API fees.
- You need multi-cloud deployment flexibility (AWS, Azure, GCP, or self-hosted).

**Avoid Llama if:**
- Your product will exceed 700 million users and you cannot negotiate with Meta.
- You need the absolute best-in-class reasoning (GPT-4.5, Claude 3.7 Sonnet still lead on some STEM benchmarks).
- You require real-time knowledge (August 2024 cutoff is stale for news, finance, current events).
- You want fully managed, turn-key API with guaranteed uptime and SLA (prefer Anthropic Claude API or OpenAI).

---

## Official Documentation & Sources

- **Model Hub & Downloads**: [llama.com](https://www.llama.com/)
- **Llama 4 Release Blog**: [ai.meta.com/blog/llama-4-multimodal-intelligence/](https://ai.meta.com/blog/llama-4-multimodal-intelligence/)
- **Model Cards & Specs**: [llama.com/docs/model-cards-and-prompt-formats/](https://www.llama.com/docs/model-cards-and-prompt-formats/)
- **Llama Community License**: [llama.com/llama3_1/license/](https://www.llama.com/llama3_1/license/)
- **Llama API (Preview)**: [llama.com/products/llama-api/](https://www.llama.com/products/llama-api/)
- **Cloud Partners**: [llama.com/docs/llama-everywhere/](https://www.llama.com/docs/llama-everywhere/running-meta-llama-in-the-cloud/)
- **Fine-Tuning Guide**: [llama.com/docs/how-to-guides/fine-tuning/](https://www.llama.com/docs/how-to-guides/fine-tuning/)
- **Hugging Face Meta-Llama**: [huggingface.co/meta-llama](https://huggingface.co/meta-llama)
- **Research**: [ai.meta.com/research](https://ai.meta.com/research/publications/llama-open-and-efficient-foundation-language-models/)
