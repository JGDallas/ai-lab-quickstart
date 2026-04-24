# Google DeepMind — Gemini

## Provider Overview

Google DeepMind's Gemini is a family of large language models released from November 2024 onward, culminating in Gemini 3 as of November 2025 [blog.google/products/gemini/gemini-3/](https://blog.google/products/gemini/gemini-3/). Gemini is available through multiple access paths: the free Gemini API ([ai.google.dev/gemini-api/docs](https://ai.google.dev/gemini-api/docs)), Google AI Studio, Vertex AI (now branded Gemini Enterprise Agent Platform), and mobile/consumer products (Gemini app, Google Search). Google positions Gemini as its flagship multimodal reasoning model, competing across consumer, developer, and enterprise segments.

## Current Model Family (as of 2026)

**Gemini 3 series (latest)** [ai.google.dev/gemini-api/docs/models](https://ai.google.dev/gemini-api/docs/models):
- **Gemini 3.1 Pro**: "Most advanced model for complex tasks, featuring deep reasoning and coding" with PhD-level performance [blog.google/products/gemini/gemini-3/](https://blog.google/products/gemini/gemini-3/)
- **Gemini 3.1 Flash** / **Gemini 3 Flash**: Frontier-class performance at reduced cost
- **Gemini 3.1 Flash-Lite**: Fast, budget-friendly multimodal option
- **Gemini 3.1 Flash Live**: Real-time audio streaming and dialogue
- **Gemini 3.1 Flash TTS**: Low-latency text-to-speech [ai.google.dev/gemini-api/docs/changelog](https://ai.google.dev/gemini-api/docs/changelog) (released April 2026)
- **Gemini 3 Deep Think**: Enhanced reasoning mode for complex research and problem-solving [blog.google/products/gemini/gemini-3/](https://blog.google/products/gemini/gemini-3/)

**Gemini 2.5 series** (legacy; Gemini 2.5 Flash deprecated June 2026) [cloud.google.com/blog](https://cloud.google.com/products/gemini-enterprise-agent-platform):
- **Gemini 2.5 Pro**, **Gemini 2.5 Flash**, **Gemini 2.5 Flash-Lite**
- **Gemini Deep Research**: Autonomous multi-step research agent [ai.google.dev/gemini-api/docs/models](https://ai.google.dev/gemini-api/docs/models)

**Specialist models** [ai.google.dev/gemini-api/docs/models](https://ai.google.dev/gemini-api/docs/models):
- **Veo 3.1**: Cinematic video generation with synchronized audio
- **Imagen 4**: Text-to-image up to 2K resolution
- **Lyria 3 Pro**: Full-length music generation
- **Computer Use**: Browser automation via UI interaction

## Pricing & Access

**Gemini API (free tier + paid)**:
- Free tier: Limited prompts and tokens; includes 5,000 free Google Search grounding queries per month for Gemini 3 [ai.google.dev/pricing](https://ai.google.dev/pricing)

**Paid tier pricing per 1M tokens** [ai.google.dev/pricing](https://ai.google.dev/pricing):
- **Gemini 3.1 Pro**: $2.00 input (≤200k), $4.00 (>200k); $12.00 output (≤200k), $18.00 (>200k)
- **Gemini 3.1 Flash-Lite**: $0.25 input (text/image/video), $1.50 output (most cost-efficient)
- **Gemini 2.5 Flash**: $0.30 input, $2.50 output
- Batch API: 50% discount on all models
- Context caching: $0.20–$0.40 per 1M tokens
- Google Search grounding: 5,000 queries/month free, then $14 per 1,000 queries for Gemini 3 [ai.google.dev/gemini-api/docs/google-search](https://ai.google.dev/gemini-api/docs/google-search)
- Image generation: $0.02–$0.06 per image

**Access routes**:
- **Gemini API**: Via API key or OAuth (no credit card required for free tier) [ai.google.dev/gemini-api/docs](https://ai.google.dev/gemini-api/docs)
- **Vertex AI / Gemini Enterprise Agent Platform**: GCP-hosted with service accounts and advanced governance [cloud.google.com/vertex-ai](https://cloud.google.com/vertex-ai)
- **Google AI Studio**: Web UI for prompt building and testing
- **Gemini CLI** [geminicli.com/docs](https://geminicli.com/docs/get-started/authentication/): Command-line tool for API interaction

## Context Window & Capabilities

**Context windows** (official sources inconsistent; best-effort synthesis):
- Gemini 1M standard context [ai.google.dev/gemini-api/docs/long-context](https://ai.google.dev/gemini-api/docs/long-context)
- Gemini 2.5 Pro / Gemini 3.1 Pro: Up to 2M token context [blog.google/products/gemini/gemini-3/](https://blog.google/products/gemini/gemini-3/)
- Practical recall on 2M context: ~55–65% [tokenmix.ai](https://tokenmix.ai/blog/1m-token-context-reality-check-2026)

**Native multimodality** [ai.google.dev/gemini-api/docs/models](https://ai.google.dev/gemini-api/docs/models):
- Text, images, video, audio, and code understanding in a single call
- Vision reasoning: 81% on MMMU-Pro, 87.6% on Video-MMMU [blog.google/products/gemini/gemini-3/](https://blog.google/products/gemini/gemini-3/)

**Built-in tools** [ai.google.dev/gemini-api/docs/gemini-3](https://ai.google.dev/gemini-api/docs/gemini-3):
- **Code execution**: Python runtime in sandbox; Gemini 3 Flash can execute code on images for visual reasoning [ai.google.dev/gemini-api/docs/gemini-3](https://ai.google.dev/gemini-api/docs/gemini-3)
- **Grounding with Google Search**: Automatic real-time web search when needed [ai.google.dev/gemini-api/docs/google-search](https://ai.google.dev/gemini-api/docs/google-search)
- **URL context**: Fetch and reason over web pages
- **Function calling** and structured outputs

## Notable Strengths

1. **Coding excellence**: 1487 Elo on WebDev Arena, 76.2% on SWE-bench Verified; "best vibe and agentic coding model" [blog.google/products/gemini/gemini-3/](https://blog.google/products/gemini/gemini-3/)
2. **Multimodal reasoning**: Strong vision, audio, and video understanding; integrated code execution on images
3. **Real-time grounding**: Built-in Google Search integration avoids hallucination on current events
4. **Massive context**: 2M tokens on Pro models enables long document/codebase analysis
5. **Cost efficiency**: Flash and Flash-Lite variants offer strong reasoning-to-cost ratio
6. **Developer-friendly API**: Free tier with generous limits, SDKs in Python, Node.js, Go [ai.google.dev/gemini-api/docs/libraries](https://ai.google.dev/gemini-api/docs/libraries)
7. **Agent capabilities**: Deep Research, Thinking mode, and agentic planning (tops Vending-Bench 2) [blog.google/products/gemini/gemini-3/](https://blog.google/products/gemini/gemini-3/)

## Notable Weaknesses / Tradeoffs

1. **Context window recall degradation**: 2M token context shows ~55–65% recall in practice [tokenmix.ai](https://tokenmix.ai/blog/1m-token-context-reality-check-2026)
2. **Search grounding billing model**: Charges per query executed (not per prompt), not per-prompt like Gemini 2.5 [ai.google.dev/gemini-api/docs/google-search](https://ai.google.dev/gemini-api/docs/google-search); no configurable fallback if search fails
3. **Model deprecations**: Gemini 2.5 Flash deprecated June 2026 [cloud.google.com](https://cloud.google.com/products/gemini-enterprise-agent-platform), forcing migration costs
4. **Latency variance**: Real-time audio (Flash Live) not yet GA on Gemini API; limited production stability data
5. **Reasoning transparency**: Deep Think (enhanced reasoning) mode withholds intermediate steps from API (consumer-only feature in some cases)
6. **Limited local/on-device options**: No open-source Gemini variant; requires API dependency

## Ecosystem & Tooling

- **SDKs & libraries**: Official Python, Node.js, Go, Android, iOS [ai.google.dev/gemini-api/docs/libraries](https://ai.google.dev/gemini-api/docs/libraries)
- **Frameworks**: LangChain, LlamaIndex, Vertex AI Agent Builder
- **Web UI**: Google AI Studio for prompt iteration and dataset upload
- **CLI**: Gemini CLI for shell automation [geminicli.com](https://geminicli.com/docs/get-started/authentication/)
- **Vertex AI Workbench**: Jupyter-based environment for ML workflows
- **AI/ML Studio**: Vertex AI Gemini integration with fine-tuning and distillation (Unverified — no 2026 updates found)
- **Firebase AI Logic**: Gemini integration for mobile and web apps [firebase.google.com/docs/ai-logic](https://firebase.google.com/docs/ai-logic)
- **Google Cloud integrations**: BigQuery, Dataflow, Cloud Functions

## When to Choose This Provider

- **Web search grounding required**: Real-time fact-checking for news, research, or customer-facing Q&A
- **Code generation at scale**: Highest-quality coding benchmarks; ideal for developer tools
- **Massive context workflows**: 2M tokens for document summarization, codebase analysis, RAG with large codebases
- **Multimodal tasks**: Audio + video + text reasoning in single model
- **Cost-sensitive production**: Flash-Lite's price-to-capability ratio and Batch API discounts
- **Agentic reasoning**: Deep Research and Thinking mode for autonomous research or planning tasks
- **GCP ecosystem**: Native integration with Vertex AI, BigQuery, and enterprise governance
- **Free tier experimentation**: Generous free tier suitable for prototyping and low-volume use

Avoid Gemini if: local inference required, reasoning transparency critical, strict per-prompt billing needed, or deprecation risk intolerable.

## Official Documentation & Sources

- **Gemini API**: [ai.google.dev/gemini-api/docs](https://ai.google.dev/gemini-api/docs)
- **Models reference**: [ai.google.dev/gemini-api/docs/models](https://ai.google.dev/gemini-api/docs/models)
- **Gemini 3 announcement**: [blog.google/products/gemini/gemini-3/](https://blog.google/products/gemini/gemini-3/)
- **Deep Research**: [blog.google/innovation-and-ai/models-and-research/gemini-models/next-generation-gemini-deep-research/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/next-generation-gemini-deep-research/)
- **Pricing**: [ai.google.dev/pricing](https://ai.google.dev/pricing)
- **Grounding with Google Search**: [ai.google.dev/gemini-api/docs/google-search](https://ai.google.dev/gemini-api/docs/google-search)
- **Long context**: [ai.google.dev/gemini-api/docs/long-context](https://ai.google.dev/gemini-api/docs/long-context)
- **Vertex AI**: [cloud.google.com/vertex-ai](https://cloud.google.com/vertex-ai)
- **Changelog**: [ai.google.dev/gemini-api/docs/changelog](https://ai.google.dev/gemini-api/docs/changelog)
- **Google DeepMind Gemini**: [deepmind.google/models/gemini/](https://deepmind.google/models/gemini/)
