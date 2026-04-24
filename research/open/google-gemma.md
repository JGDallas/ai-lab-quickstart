# Google Gemma — Open-Weight Models

## Provider Overview

[Google DeepMind](https://deepmind.google/models/gemma/) develops Gemma, a family of lightweight, state-of-the-art open models built from the same research and technology used to create [Gemini](https://deepmind.google/models/gemini/). Gemma powers development across consumer devices, edge servers, and cloud infrastructure. The family has evolved from Gemma 2 (2024) → Gemma 3 (March 2025) → [Gemma 4 (April 2026)](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/), each iteration improving reasoning, multimodal capability, and efficiency.

## Current Model Family (as of 2026)

### Core Models

**Gemma 4** (April 2026): Google's flagship open-weight line, available in [four parameter sizes](https://deepmind.google/models/gemma/gemma-4/):
- **E2B (Effective 2B)**: Mobile/IoT optimization
- **E4B (Effective 4B)**: Mobile/edge devices  
- **26B MoE (Mixture of Experts)**: Consumer GPU deployment
- **31B Dense**: Laptop and server-class hardware ([ranks #3 on Arena AI leaderboard](https://tech-insider.org/google-gemma-4-open-model-benchmarks-2026/))

**Gemma 3** (March 2025): [Available in 1B, 4B, 12B, 27B sizes](https://developers.googleblog.com/en/introducing-gemma3/), both pre-trained and instruction-tuned variants. Includes 270M micro-model for constrained environments.

### Specialized Variants

- **[MedGemma 1.5](https://deepmind.google/models/gemma/medgemma/)** (4B, January 2026): Healthcare domain — medical text, imaging, and reasoning
- **[TranslateGemma](https://www.therift.ai/news-feed/google-releases-medgemma-1-5-4b-and-translategemma-models-for-healthcare-and-translation)** (4B, 12B, 27B): 55-language translation
- **[CodeGemma](https://developers.googleblog.com/en/gemma-family-expands-with-models-tailored-for-developers-and-researchers/)**: Python, Java, C++ code completion
- **[RecurrentGemma](https://github.com/google-gemma/cookbook)**: Griffin architecture for efficient long-sequence inference (constant memory after 2,048 tokens)
- **[PaliGemma 2](https://developers.googleblog.com/en/gemma-family-expands-with-models-tailored-for-developers-and-researchers/)**: Vision-language fine-tunable model
- **[ShieldGemma 2](https://ai.google.dev/gemma/docs)**: Safety classifier for text and image content moderation
- **[EmbeddingGemma](https://deepmind.google/models/gemma/)**: On-device text embeddings for retrieval and semantic search

## Pricing & Access

**No direct cost for model weights.** [All Gemma models are available open-weight](https://ai.google.dev/gemma):

- **HuggingFace**: Free download, any use within Gemma ToU
- **Kaggle**: Free download and notebooks
- **Ollama**: Free local inference tooling
- **Google AI Studio**: Free single-request API testing (rate-limited)
- **Vertex AI**: Paid inference on Google Cloud (compute-dependent; first-time customers get [$300 credit](https://cloud.google.dev/blog/products/ai-machine-learning/gemma-4-available-on-google-cloud))
- **Android**: Native on-device deployment (no licensing cost)

**License**: Gemma 4 uses [Apache 2.0](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/); earlier versions (Gemma 2, 3) use [Google's custom Gemma Terms of Use](https://ai.google.dev/gemma/terms) — **not OSI-approved**, but permits commercial use with redistribution of use restrictions.

## Context Window & Capabilities

| Model | Context Window | Input Modalities | Key Features |
|-------|---|---|---|
| **Gemma 4 (E2B, E4B)** | [128K tokens](https://ai.google.dev/gemma/docs/core/model_card_4) | Text | Mobile efficiency |
| **Gemma 4 (26B, 31B)** | [256K tokens](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) | Text, Vision, Audio | Long docs, multimodal |
| **Gemma 3** | [128K tokens](https://ai.google.dev/gemma/docs/core/model_card_3) | Text | 140+ languages |

**Gemma 4 capabilities**: [Function calling, structured outputs, vision understanding (objects, PDFs, charts, UI/screens), video understanding, 140+ language support](https://ai.google.dev/gemma/docs/core).

**Quantization support**: Native int8/int4 quantization; GPTQ and GGUF community formats on HuggingFace. Enables sub-GB on-device inference.

## Notable Strengths

1. **Efficiency-per-capability ratio**: E4B and 26B MoE outperform much larger closed models on reasoning and code tasks; 31B beats commercial APIs on benchmarks.
2. **True open-weight**: No API key required; run entirely on-device or self-hosted. Gemma 4's Apache 2.0 license eliminates commercial friction vs. earlier custom ToU.
3. **Multimodal from day one**: Gemma 4 natively handles vision and audio; no separate vision encoder needed for many tasks.
4. **Multilingual by design**: Pre-trained on 140+ languages with strong translation (TranslateGemma) and medical (MedGemma) specializations.
5. **Ecosystem maturity**: Available in Ollama, LM Studio, Android, Vertex AI, and major ML frameworks (PyTorch, JAX, TensorFlow); extensive [cookbook examples](https://github.com/google-gemma/cookbook).
6. **Research backing**: Built on same foundational research as Gemini; technical reports (e.g., [Gemma 3](https://arxiv.org/abs/2503.19786)) publicly available.

## Notable Weaknesses / Tradeoffs

1. **Custom ToU complexity** (Gemma 2, 3): Earlier versions use non-OSI-approved Google ToU with mandatory downstream restrictions — creates friction in open-source ecosystems that prefer Apache/MIT.
2. **Context window limits**: Gemma 4's 31B maxes at 256K (vs. Llama 3.1's 128K *and* theoretical 1M+); smaller models top out at 128K.
3. **Long-sequence inference cost**: RecurrentGemma's Griffin architecture mitigates, but dense models (26B/31B) require standard KV-cache scaling.
4. **Smaller max parameter size**: 31B is the ceiling; no 70B/405B equivalents. Suitable for on-device and consumer GPU, not high-throughput datacenter inference at scale.
5. **Vision/audio integration still emerging**: Multimodal support added in Gemma 4; limited fine-tuning examples compared to text-only models.
6. **Limited low-rank adaptation tooling**: PEFT/LoRA support exists but fewer pre-built LoRA adapters than Llama ecosystem.

## Ecosystem & Tooling

**Deployment platforms**: [Vertex AI](https://cloud.google.com/blog/products/ai-machine-learning/gemma-4-available-on-google-cloud), [Ollama](https://ai.google.dev/gemma/docs/integrations/ollama), [LM Studio](https://lmstudio.ai/), [HuggingFace Inference API](https://huggingface.co/google), [Android](https://ai.google.dev/gemma/docs/android) (MediaPipe).

**Fine-tuning**: [HuggingFace Transformers](https://ai.google.dev/gemma/docs/core/huggingface_vision_finetune_qlora), [KerasNLP](https://ai.google.dev/gemma), [Vertex AI Workbench](https://cloud.google.com/vertex-ai).

**Quantization & compression**: Native int4/int8; GPTQ/GGUF via community; [ShieldGemma](https://ai.google.dev/responsible/safety_tuning) for safety-tuning workflows.

**Community resources**: [Google cookbook](https://github.com/google-gemma/cookbook), [HuggingFace model cards](https://huggingface.co/google), technical reports, safety audits.

## When to Choose This Provider

- **On-device and edge**: E2B/E4B unmatched for mobile quality-to-size; native Android support.
- **Resource-constrained inference**: Gemma 4's 26B MoE and 31B offer frontier performance per compute dollar vs. API-only closed models.
- **Open-weight requirement**: Full model weights, no API keys, full training/fine-tuning freedom.
- **Multilingual/domain-specific**: TranslateGemma, MedGemma, and CodeGemma mature specializations.
- **Multimodal without added complexity**: Gemma 4's unified text+vision+audio reduces pipeline steps.
- **Academic/research**: Published research parity with Gemini; freely reproducible.

**Avoid if**: You need >256K context, >31B parameters, or proprietary safety guarantees tied to Google's brand.

## Official Documentation & Sources

- [ai.google.dev/gemma](https://ai.google.dev/gemma) — Docs, model cards, tutorials
- [deepmind.google/models/gemma](https://deepmind.google/models/gemma/) — Model overview and research
- [Gemma Releases](https://ai.google.dev/gemma/docs/releases) — Version timeline
- [Gemma Terms of Use](https://ai.google.dev/gemma/terms) — License and restrictions
- [Gemma Prohibited Use Policy](https://ai.google.dev/gemma/prohibited_use_policy) — Content restrictions
- [Google Cookbook](https://github.com/google-gemma/cookbook) — Code examples
- [HuggingFace Gemma Collection](https://huggingface.co/google) — Model weights and community adapters
- [Gemma 4 Blog Post](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) — Latest release announcement
- [Gemma 3 Technical Report](https://arxiv.org/abs/2503.19786) — Research details
- [MedGemma Research](https://research.google/blog/medgemma-our-most-capable-open-models-for-health-ai-development/) — Healthcare variant
