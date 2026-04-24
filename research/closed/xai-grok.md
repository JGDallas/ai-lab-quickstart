# xAI Grok: Closed-Source LLM Provider

## Provider Overview

[xAI](https://x.ai/) is an AI research company founded by Elon Musk that builds Grok, a closed-source large language model family with native integration to real-time X (Twitter) data. Unlike other frontier models, Grok's unique differentiator is its ability to search and analyze live public posts on X, enabling responses grounded in current events and trending topics. Grok powers both consumer applications (grok.com, X Premium+) and an enterprise API platform. The company operates [Colossus](https://x.ai/colossus), a massive training infrastructure cluster with [555,000+ NVIDIA GPUs](https://introl.com/blog/xai-colossus-2-gigawatt-expansion-555k-gpus-january-2026) as of January 2026, positioned to become a 1-million-GPU facility.

## Current Model Family (as of 2026)

xAI released [Grok 3 on February 17, 2025](https://felloai.com/all-we-know-so-far-about-grok-5/), trained with "10x" more computing power than Grok-2 using Colossus. [Grok 4 launched July 9, 2025](https://felloai.com/all-we-know-so-far-about-grok-5/), with native tool use and real-time search. [Grok 4.1](https://mem0.ai/blog/xai-grok-api-pricing) and [Grok 4.20 (released March 2026)](https://artificialanalysis.ai/models/grok-4-20) represent the current flagship models. [Grok 4.3 Beta launched April 17, 2026](https://chatlyai.app/news/xai-grok-4-3-beta-video) with native video input and presentation slide generation. [Grok 5 is in training targeting Q2 2026 release](https://felloai.com/all-we-know-so-far-about-grok-5/), reportedly a 6-trillion-parameter Mixture-of-Experts model.

Primary models available via API:
- **Grok 4.20**: [2M context window, $2.00/M input, $6.00/M output tokens](https://artificialanalysis.ai/models/grok-4-20)
- **Grok 4.1 Fast**: [2M context window, $0.20/M input, $0.50/M output tokens](https://mem0.ai/blog/xai-grok-api-pricing)
- **Grok 4 Fast (Reasoning)**: [2M context window, variable pricing](https://artificialanalysis.ai/models/grok-4-fast-reasoning)
- **Grok Code Fast 1**: [$0.20/M input, $1.50/M output tokens](https://mem0.ai/blog/xai-grok-api-pricing)
- **Grok 3 Mini**: [131K context window, $0.30/M input, $0.50/M output tokens](https://mem0.ai/blog/xai-grok-api-pricing) (legacy)

Vision/Image models: [Grok 2 Vision 1212, Grok 2 Image 1212](https://intuitionlabs.ai/articles/ai-api-pricing-comparison-grok-gemini-openai-claude)

## Pricing & Access

**API Access**: [Sign up at accounts.x.ai](https://docs.x.ai/overview) to create API keys via the xAI Console. Pricing structure:

| Model | Input Cost | Output Cost | Context |
|-------|-----------|-----------|---------|
| [Grok 4.20](https://mem0.ai/blog/xai-grok-api-pricing) | $2.00/M | $6.00/M | 2M tokens |
| [Grok 4.1 Fast](https://mem0.ai/blog/xai-grok-api-pricing) | $0.20/M | $0.50/M | 2M tokens |
| [Grok Code Fast 1](https://mem0.ai/blog/xai-grok-api-pricing) | $0.20/M | $1.50/M | Unknown |
| [Grok 3 Mini](https://mem0.ai/blog/xai-grok-api-pricing) | $0.30/M | $0.50/M | 131K tokens |

[Prompt caching](https://mem0.ai/blog/xai-grok-api-pricing): Cache hits receive 75-90% discounts (e.g., Grok 4.1 Fast drops to $0.05/M on cached input).

**Built-in Tools**: [$2.50–$5.00 per 1,000 requests for web search, X search, and code execution](https://mem0.ai/blog/xai-grok-api-pricing).

**Consumer Access**: [Grok 4.1 is available to all X users](https://chatlyai.app/news/xai-grok-4-3-beta-video); Grok 4 available to SuperGrok and Premium+ subscribers.

**Free Credits**: [New API users receive $25 promotional credits; $150/month via data sharing program (as of January 2026)](https://mem0.ai/blog/xai-grok-api-pricing).

## Context Window & Capabilities

**Context Windows** (largest in the market):
- [Grok 4.1 Fast and Grok 4 Fast: 2 million tokens](https://mem0.ai/blog/xai-grok-api-pricing)
- [Grok 4.20: 2 million tokens](https://artificialanalysis.ai/models/grok-4-20) (response capped at 131K tokens per query)
- [Grok 4: 256,000 tokens](https://mem0.ai/blog/xai-grok-api-pricing)
- [Grok 3/Grok 3 Mini: 131,072 tokens](https://mem0.ai/blog/xai-grok-api-pricing)

**Capabilities**:
- [Multi-modal: text, image, video input (Grok 4.3 Beta adds native video processing)](https://chatlyai.app/news/xai-grok-4-3-beta-video)
- [Native tool use: web search, X search, code execution](https://docs.x.ai/overview)
- [Real-time X integration via streaming API endpoints](https://latenode.com/blog/ai-technology-language-models/xai-grok-grok-2-grok-3/what-is-grok-on-x-twitters-artificial-intelligence)
- [Agentic tool-calling (server-side and client-side)](https://docs.x.ai/overview)
- [Voice Agent API with WebSocket real-time conversations](https://docs.x.ai/docs/guides/voice)
- [Reasoning modes available in Grok 4.20/4.1 variants](https://artificialanalysis.ai/models/grok-4-20)
- [SDK compatibility: OpenAI and Anthropic SDK compatible](https://docs.x.ai/overview)

**Knowledge Cutoff**: [November 2024 (before real-time X search)](https://docs.x.ai/developers/models)

## Notable Strengths

1. **Real-Time X Integration**: [Only major LLM with native access to live X/Twitter data](https://latenode.com/blog/ai-technology-language-models/xai-grok-grok-2-grok-3/what-is-grok-on-x-twitters-artificial-intelligence), enabling current-event awareness and sentiment analysis without external tooling.

2. **Largest Context Window**: [2 million tokens in Grok 4.1 Fast and 4.20](https://mem0.ai/blog/xai-grok-api-pricing) exceeds most competitors for long-document processing, full codebase analysis, and extended conversations.

3. **Aggressive Pricing**: [Grok 4.1 Fast at $0.20/$0.50 undercuts GPT-4o mini ($0.25/$2.00) while maintaining 2M context](https://mem0.ai/blog/xai-grok-api-pricing), offering compelling cost-to-capability ratio.

4. **Massive Compute Scale**: [Colossus cluster with 555,000+ GPUs](https://introl.com/blog/xai-colossus-2-gigawatt-expansion-555k-gpus-january-2026) enables rapid model iteration and training of frontier-class models.

5. **Video & Multimodal**: [Grok Imagine generates 10–15 second videos at $0.05/second (as of January 2026)](https://www.genaintel.com/guides/grok-xai-video-generation-capabilities-2026) with image and video editing.

## Notable Weaknesses / Tradeoffs

1. **Closed Source & Limited Customization**: No fine-tuning or model weights available; limited ability to adapt to specialized domains.

2. **Younger Ecosystem**: Smaller third-party tooling, fewer integrations, and less battle-tested in enterprise deployments compared to OpenAI or Anthropic.

3. **X Integration Limitations**: Real-time search quality depends on X API availability and post visibility; cannot access private or deleted content.

4. **Knowledge Cutoff Pre-Real-Time Data**: Base model trained through November 2024; real-time capability plugged in via tool use, not native training.

5. **Video Generation Limitations**: [Grok Imagine 1.0 capped at 10–15 seconds per clip](https://www.genaintel.com/guides/grok-xai-video-generation-capabilities-2026), shorter than competing tools.

6. **Limited Transparency**: [No publicly released benchmarks or reasoning-step breakdown](https://felloai.com/all-we-know-so-far-about-grok-5/); marketing-driven messaging about "most intelligent model" lacks independent verification.

## Ecosystem & Tooling

- **Official SDK**: Compatible with [OpenAI and Anthropic SDKs](https://docs.x.ai/overview) for drop-in migration.
- **API Documentation**: [docs.x.ai](https://docs.x.ai/overview) provides tutorials, model reference, voice agent, and vision guides.
- **Imagine API**: [Grok Imagine API for image and video generation](https://x.ai/api/imagine) launched January 28, 2026.
- **Voice Agent API**: [Real-time voice conversations over WebSocket](https://docs.x.ai/docs/guides/voice).
- **Consumer Integration**: Native on grok.com and X app with Premium+ access.
- **Third-Party**: Limited; pydantic-ai and LangChain beginning to support Grok models.

## When to Choose This Provider

**Choose Grok if**:
- You need **real-time X data integration** for finance, marketing, or news applications.
- You process **long documents or codebases** (2M context window advantage).
- You prioritize **cost efficiency** with Grok 4.1 Fast for standard tasks.
- You want to **leverage latest frontier reasoning** (Grok 4.20/4 reasoning modes).
- You're **generating video or images** with tight integration into a Grok reasoning workflow.

**Avoid Grok if**:
- You require **fine-tuning** or model customization.
- You need **production-proven enterprise support** (OpenAI/Anthropic are more mature).
- You're building for **non-English or highly specialized domains** (smaller fine-tuning community).
- You depend on **open-source flexibility** (xAI models are closed).

## Official Documentation & Sources

- **API & Models**: [docs.x.ai/developers/models](https://docs.x.ai/developers/models)
- **Getting Started**: [docs.x.ai/tutorial](https://docs.x.ai/docs/tutorial)
- **Colossus Infrastructure**: [x.ai/colossus](https://x.ai/colossus)
- **Imagine (Video/Image)**: [x.ai/api/imagine](https://x.ai/api/imagine)
- **Voice Agent**: [docs.x.ai/docs/guides/voice](https://docs.x.ai/docs/guides/voice)
- **Blog & News**: [x.ai/news](https://x.ai/news)
