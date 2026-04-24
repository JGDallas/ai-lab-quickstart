## Provider Overview

DeepSeek is a Hangzhou-based AI research company developing advanced open-weight language models. Since January 2025, DeepSeek has released its flagship models under the MIT License, making them freely available for commercial use, fine-tuning, quantization, and local deployment. The company emphasizes training efficiency: DeepSeek-V3 required only 2.788M H800 GPU hours, demonstrating cost-effective frontier-class model development. Models are available via DeepSeek's hosted API platform, Hugging Face downloads, and community runtime integrations (vLLM, SGLang, LMDeploy).

## Current Model Family (as of 2026)

**DeepSeek-V3** [DeepSeek-V3 Technical Report, arxiv.org/abs/2412.19437](https://arxiv.org/abs/2412.19437): Released December 2024. Mixture-of-Experts (MoE) model with 671B total parameters, 37B activated per token. Context window: 128K tokens. Pre-trained on 14.8 trillion diverse tokens.

**DeepSeek-R1-0528** [DataCamp: DeepSeek-R1](https://www.datacamp.com/blog/deepseek-r1): Released May 2025. Reasoning-focused variant based on V3-Base. 671B parameters (37B active). Trained with GRPO reinforcement learning for mathematical and logical reasoning. Achieves 87.5% on AIME 2025 and 97.3% on MATH-500.

**DeepSeek-V3.2** [DeepSeek-V3.2 Release, api-docs.deepseek.com](https://api-docs.deepseek.com/news/news251201): Released January 10, 2026. Maintains 671B total parameters (37B active). Context window: 163K–164K tokens. Integrates reasoning directly into tool-use, supporting both thinking and non-thinking modes. First model combining thinking with agent capabilities. Benchmark performance: gold-level results (IMO, IOI 2025).

**DeepSeek-V3.2-Speciale**: Research-only variant with relaxed length constraints. Achieves Gemini-3.0-Pro–level performance. Does not support tool calling.

**Distilled Variants**: [GitHub: deepseek-ai](https://github.com/deepseek-ai/DeepSeek-R1) DeepSeek-R1-Distill models available in 1.5B, 7B, 8B, 14B, 32B, and 70B sizes, based on Qwen2.5 and Llama3 architectures. Example: 32B distill achieves 72.6% AIME 2024, competitive with full-size closed-source models.

## Pricing & Access

**Hosted API (DeepSeek Platform)** [Models & Pricing, api-docs.deepseek.com](https://api-docs.deepseek.com/quick_start/pricing/):
- **Input tokens (standard)**: $0.28 per 1M tokens
- **Input tokens (cached)**: $0.028 per 1M tokens (90% savings)
- **Output tokens**: $0.42 per 1M tokens
- Context window: 128K–164K tokens
- Pricing identical across V3.2 variants and R1 models

**Third-Party Inference Providers**:
- **Fireworks AI**: [Fireworks: DeepSeek-V3](https://fireworks.ai/models/fireworks/deepseek-v3) Supports V3, R1 with optimized serving. Offers ~40% cost reduction vs closed-source APIs.
- **Together AI**: Supports DeepSeek models with serverless endpoints. Requires $5+ credit minimum.
- **Replicate, DeepInfra, Novita**: Additional serverless providers with signup credits.

**Open-Weight Downloads**:
- Hugging Face: [deepseek-ai/DeepSeek-V3.2](https://huggingface.co/deepseek-ai/DeepSeek-V3.2)
- GitHub: [deepseek-ai/DeepSeek-V3](https://github.com/deepseek-ai/DeepSeek-V3)
- Free for any lawful purpose under MIT License.

**Free Web Chat**:
- [chat.deepseek.com](https://chat.deepseek.com) — No API key required for limited access.

## Context Window & Capabilities

**Context Windows**:
- V3.2: 163K–164K tokens [V3.2 Release](https://api-docs.deepseek.com/news/news251201)
- V3: 128K tokens [DeepSeek-V3 Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-V3)
- R1: 128K tokens

**Core Capabilities**:
- **General language understanding**: MMLU 87.1–88.5% (base/chat)
- **Mathematics**: MATH-500 97.3% (R1), 90.2% (V3-chat)
- **Code generation**: HumanEval 65.2–82.6%
- **Reasoning**: AIME 2024 79.8% (R1), 87.5% (R1-0528 on AIME 2025)
- **Tool use**: V3.2 supports function calling and agent integration [V3.2 Release](https://api-docs.deepseek.com/news/news251201)
- **Multi-token prediction**: Enables speculative decoding and faster inference

**OpenAI-Compatible API**: Both OpenAI and Anthropic SDKs supported by adjusting base URL [API Docs](https://api-docs.deepseek.com).

## Notable Strengths

1. **Extreme efficiency**: V3 trained on only 2.788M H800 hours—significantly lower than competitors for frontier performance. DeepSeek-R1-Distill-Qwen-1.5B outperforms GPT-4o and Claude-3.5-Sonnet on math despite being 300× smaller [DataCamp](https://www.datacamp.com/blog/deepseek-r1).

2. **Reasoning at scale**: DeepSeek-R1 matches OpenAI o1-1217 on AIME (79.8%) and MATH (97.3%), plus distilled reasoning models down to 1.5B parameters [arxiv.org/abs/2501.12948](https://arxiv.org/abs/2501.12948).

3. **True open-weight with MIT License**: Full model weights on Hugging Face and GitHub. Commercial use, fine-tuning, quantization, and derivative models explicitly permitted. [DeepSeek License FAQ](https://deepseeklicense.github.io/)

4. **Cost-effective inference**: Input tokens at $0.28/M (standard) or $0.028/M (cached)—among the lowest rates. Prompt caching provides extreme savings for repeated contexts.

5. **Agent & tool integration**: V3.2 is first to integrate reasoning directly into tool-use, enabling agentic workflows with thinking.

6. **Multiple deployment paths**: Self-host locally (vLLM, SGLang, LMDeploy), use hosted API, or run via third-party providers. No vendor lock-in.

## Notable Weaknesses / Tradeoffs

1. **Data privacy concerns**: DeepSeek collects user prompts, responses, personal account info, and device data, storing on servers in China [IAPP: DeepSeek and the China data question](https://iapp.org/news/a/deepseek-and-the-china-data-question-direct-collection-open-source-and-the-limits-of-extraterritorial-enforcement). Data may be used for training. China's 2017 National Intelligence Law and 2021 Data Security Law allow the CCP to harvest data from Chinese entities [U.S. House Select Committee on the CCP](https://chinaselectcommittee.house.gov/sites/evo-subsites/selectcommitteeontheccp.house.gov/files/evo-media-document/DeepSeek%20Final.pdf).

2. **Regulatory restrictions**: Italy's Garante data protection authority issued a ban (January 2025); investigations ongoing in 13+ EU jurisdictions. U.S. government device bans in place [IAPP](https://iapp.org/news/a/deepseek-and-the-china-data-question-direct-collection-open-source-and-the-limits-of-extraterritorial-enforcement).

3. **Compliance uncertainty**: Chinese AI regulations require compliance with national security rules and alignment with state narratives. Potential backdoors for government access unverified but theoretically possible [House CCP Committee](https://chinaselectcommittee.house.gov/sites/evo-subsites/selectcommitteeontheccp.house.gov/files/evo-media-document/DeepSeek%20Final.pdf).

4. **Geopolitical volatility**: Ongoing U.S.–China tensions may affect API availability, licensing terms, or regulatory access. Export controls on advanced chips may impact DeepSeek's ability to release models.

5. **V3.2-Speciale limitations**: Research-only variant for frontier benchmarks does not support tool calling, limiting production use.

6. **Training data provenance unclear**: Models are "open-weight" but training data not openly licensed. Composition and potential biases not fully disclosed.

## Ecosystem & Tooling

**Local Inference Frameworks** [DeepSeek-V3 GitHub](https://github.com/deepseek-ai/DeepSeek-V3):
- **SGLang**: Recommended for state-of-the-art performance
- **LMDeploy**: Offline and online deployment
- **vLLM**: FP8 and BF16 with distributed parallelism
- **TensorRT-LLM**: BF16 and INT4/8 quantization

**Quantization & Distillation**: Community-driven quantization (GGUF, AWQ, GPTQ). Official distilled variants down to 1.5B.

**Fine-Tuning**: Supported via DeepSeek Platform API and local frameworks. Derivative models allowed under MIT License.

**Integration Platforms**: Hugging Face, Ollama, LM Studio, Jan, and other local LLM interfaces.

**Third-Party Hosting**: Fireworks, Together, DeepInfra, Replicate, Novita, SiliconFlow.

## When to Choose This Provider

**Ideal for**:
- **Cost-sensitive production**: Lowest per-token pricing with caching dramatically reduces ongoing costs.
- **Reasoning-heavy workloads**: Unmatched math and logic performance via R1 or distilled variants.
- **Local/self-hosted deployments**: Full weight availability with no licensing restrictions.
- **Agent systems**: V3.2's integrated thinking + tool-use for agentic workflows.
- **Research and fine-tuning**: MIT License permits derivative models and commercial deployment.
- **Latency-sensitive applications**: Efficient MoE architecture (37B active per token) reduces compute.

**Avoid if**:
- **Data privacy critical**: Cannot guarantee data isolation from Chinese government access.
- **Geopolitical risk intolerable**: Regulatory restrictions in your jurisdiction (EU, U.S. government), or policy volatility unacceptable.
- **Enterprise compliance required**: Data residency or regulatory certification requirements incompatible with China-based infrastructure.
- **Frontier reasoning at scale needed**: V3.2-Speciale (research-only) unavailable for production tool-use.

**Balanced approach**: Use DeepSeek for non-sensitive workloads (internal tooling, optimization, cost reduction) while maintaining alternatives (OpenAI, Anthropic) for sensitive, regulated, or mission-critical applications.

## Official Documentation & Sources

- **DeepSeek API Docs**: [api-docs.deepseek.com](https://api-docs.deepseek.com)
- **Hugging Face Models**: [deepseek-ai organization](https://huggingface.co/deepseek-ai)
- **GitHub repositories**: [deepseek-ai](https://github.com/deepseek-ai)
- **Web Chat**: [chat.deepseek.com](https://chat.deepseek.com)
- **V3 Technical Report**: [arxiv.org/abs/2412.19437](https://arxiv.org/abs/2412.19437)
- **R1 Technical Report**: [arxiv.org/abs/2501.12948](https://arxiv.org/abs/2501.12948)
- **License FAQ**: [DeepSeek License FAQ](https://deepseeklicense.github.io/)
