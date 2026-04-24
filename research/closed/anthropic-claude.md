# Anthropic (Claude) — Closed-Source LLM Provider

## Provider Overview

[Anthropic](https://www.anthropic.com/) is a San Francisco-based AI safety company founded in 2021, focused on building interpretable, steerable, and safe large language models. Anthropic operates a closed-source model family (Claude) available through its own API, AWS Bedrock, Google Vertex AI, and Microsoft Foundry. The company emphasizes constitutional AI, safety-first development, and responsible deployment. Unlike open-source alternatives, Anthropic does not release model weights or training code. [Anthropic asserts that "Claude will remain ad-free."](https://www.anthropic.com/news)

## Current Model Family (as of 2026)

Anthropic maintains three production tiers: [Opus, Sonnet, and Haiku](https://platform.claude.com/docs/en/about-claude/models/overview). The flagship model, [Claude Opus 4.7, was released April 16, 2026](https://www.anthropic.com/news/claude-opus-4-7), with improvements in coding, vision (higher resolution up to 2576 pixels), and multi-step reasoning. Opus 4.7 includes a new ability to verify and double-check its own work. Prior generation Opus 4.6 and Opus 4.5 remain available.

**Recommended tier for most use cases: [Claude Sonnet 4.6](https://platform.claude.com/docs/en/about-claude/models/overview)** — balances capability and cost. Sonnet 4.6 scored [49.0% on SWE-bench Verified](https://www.anthropic.com/news/introducing-the-next-generation-of-claude), higher than all publicly available models as of April 2026.

**Budget tier: [Claude Haiku 4.5](https://www.anthropic.com/news/claude-haiku-4-5)** — designed for high-volume, cost-sensitive tasks; scores [73.3% on SWE-bench Verified](https://www.anthropic.com/news/claude-haiku-4-5), matching or exceeding many flagship models from prior years.

Deprecated models (Claude 3 Opus, Sonnet 3.7, Haiku 3) remain available but are no longer recommended for new projects.

## Pricing & Access

**API Pricing (as of April 2026):**

| Model | Input | Output | Cache Hit | Batch Input | Batch Output |
|-------|-------|--------|-----------|-------------|--------------|
| [Opus 4.7](https://platform.claude.com/docs/en/about-claude/pricing) | $5/MTok | $25/MTok | $0.50/MTok | $2.50/MTok | $12.50/MTok |
| [Sonnet 4.6](https://platform.claude.com/docs/en/about-claude/pricing) | $3/MTok | $15/MTok | $0.30/MTok | $1.50/MTok | $7.50/MTok |
| [Haiku 4.5](https://platform.claude.com/docs/en/about-claude/pricing) | $1/MTok | $5/MTok | $0.10/MTok | $0.50/MTok | $2.50/MTok |

**Cost Optimizations:** [Prompt caching offers 90% savings on cached tokens](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) (cache reads at 0.1x base price). [Batch API provides 50% discount](https://platform.claude.com/docs/en/build-with-claude/batch-processing) on all tokens for asynchronous workloads. Both discounts stack.

**Platform Availability:**
- [Claude API (1P)](https://platform.claude.com/docs/en/about-claude/models/overview) — direct access via Anthropic
- [AWS Bedrock](https://aws.amazon.com/bedrock/anthropic/) — regional and global endpoints with 10% premium for regional routing
- [Google Vertex AI](https://platform.claude.com/docs/en/build-with-claude/claude-on-vertex-ai) — global, multi-region, and regional endpoints; Opus 4.7 GA as of April 2026
- [Microsoft Foundry](https://azure.microsoft.com/en-us/pricing/details/microsoft-foundry/) — available; regional routing premium applies

**Web & App Access:** Claude available via [claude.ai](https://claude.ai) for consumers; Claude Pro ($20/month) and Claude Max (enterprise tier) subscriptions include access to all models. Note: [Claude Code was tested for removal from Pro tier in April 2026](https://www.theregister.com/2026/04/22/anthropic_removes_claude_code_pro/), though Anthropic stated this was a limited test.

## Context Window & Capabilities

**Context Windows:**
- [Opus 4.7, Opus 4.6, Sonnet 4.6: 1M tokens](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Haiku 4.5: 200K tokens](https://platform.claude.com/docs/en/build-with-claude/context-windows)

[1M token context is fully charged at standard rates—no premium for using the full window.](https://platform.claude.com/docs/en/about-claude/pricing)

**Flagship Features:**

**Extended Thinking:** [Opus 4.7 and Sonnet 4.6 support extended thinking via budget_tokens parameter](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), allowing the model to allocate compute for complex reasoning. Thinking tokens appear in log files but are not exposed to users. This feature is particularly useful for math, logic, and multi-step planning. Unverified—exact thinking token budget limits not confirmed from official docs.

**Prompt Caching:** [5-minute (1.25x) and 1-hour (2x) cache durations available](https://platform.claude.com/docs/en/build-with-claude/prompt-caching). Cache reads cost 0.1x base input price. [Prompt cache TTL was reduced from 60 to 5 minutes in early 2026](https://dev.to/whoffagents/claude-prompt-caching-in-2026-the-5-minute-ttl-change-thats-costing-you-money-4363), raising effective costs for some production workloads by 30–60%.

**Vision:** [All current models support vision](https://platform.claude.com/docs/en/build-with-claude/vision). [Opus 4.7 includes high-resolution image support up to 2576 pixels on the long edge](https://platform.claude.com/docs/en/build-with-claude/vision), up from 1568 px on prior models. Capabilities include OCR, chart extraction, technical diagram analysis, and screenshot understanding.

**Tool Use:** [All models support function calling](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview). Tool definitions are counted as input tokens; tool calls and results are standard message content.

**Agentic & Computer Use:** [Computer use (research preview) allows Claude to control macOS desktops—move cursor, click, type—for autonomous task completion](https://www.anthropic.com/news/3-5-models-and-computer-use). [Available for Claude Pro/Max on macOS.](https://www.anthropic.com/product/claude-code) [Opus 4.6 achieved 49.0% on SWE-bench Verified, driving demand for agent-based coding.](https://www.anthropic.com/news/introducing-the-next-generation-of-claude)

**Batch Processing:** [Batch API supports asynchronous requests with 50% discount](https://platform.claude.com/docs/en/build-with-claude/batch-processing). Output-300k-2026-03-24 beta header raises max_tokens to 300k for batch requests on Opus 4.7 / Sonnet 4.6.

**Claude Managed Agents:** [Sessions billed on token usage + $0.08/session-hour runtime](https://platform.claude.com/docs/en/managed-agents/overview), enabling stateful, interactive agent workflows without managing session state.

## Notable Strengths

**1. Safety & Interpretability:** Constitutional AI training and emphasis on benign behavior; documented approach to reducing harmful outputs. [Anthropic conducts thorough safety research](https://www.anthropic.com/research/building-effective-agents) and publishes transparency reports.

**2. Coding Excellence:** [Sonnet 4.6 achieves 49.0% on SWE-bench Verified](https://www.anthropic.com/news/introducing-the-next-generation-of-claude); [Haiku 4.5 scores 73.3%](https://www.anthropic.com/news/claude-haiku-4-5). Industry-leading software engineering benchmarks.

**3. Agentic Capabilities:** [Claude Code is production-ready, autonomous coding in the terminal](https://www.anthropic.com/product/claude-code). Computer use (research preview) enables desktop automation. Supports multi-step reasoning and task planning.

**4. Long Context & Vision:** 1M token context across flagship models; high-resolution image processing (2576 px) in Opus 4.7. Enables document-heavy workflows and complex multimodal reasoning.

**5. Cost Optimization Tools:** Prompt caching (90% savings on cache hits) and batch API (50% discount) stack, allowing 50–95% total cost reduction for many production workloads.

**6. Multi-Platform Availability:** Available via 1P API, AWS Bedrock, Vertex AI, Microsoft Foundry, and web/mobile apps. No vendor lock-in to a single cloud.

## Notable Weaknesses / Tradeoffs

**1. Compute Capacity Constraints:** [Server capacity isn't keeping pace with demand; paying customers face usage limits and periodic outages](https://www.axios.com/2026/04/23/anthropic-openai-showdown). Anthropic's infrastructure is straining under surge in demand for Opus 4.7 and computer use features.

**2. Consumer Market Share:** [Claude lacks mainstream awareness vs. OpenAI's ChatGPT (68% market share) and Google Gemini (18.2%)](https://www.axios.com/2026/04/23/anthropic-openai-showdown). Limited consumer funnel affects brand visibility and user acquisition.

**3. Closed Model, Limited Customization:** No access to model weights or training code. Cannot fine-tune or adapt models to specific domains. Reliant on prompt engineering and tool use for task specialization.

**4. Price Caching Trade-off:** [5-minute cache TTL (down from 60 min in early 2026) increases effective costs for production systems](https://dev.to/whoffagents/claude-prompt-caching-in-2026-the-5-minute-ttl-change-thats-costing-you-money-4363). Longer sessions require cache refreshes, raising TCO for enterprise workflows.

**5. Emerging Concerns:** [Opus 4.6 performance declines reported by some users, though not confirmed by Anthropic](https://www.axios.com/2026/04/23/anthropic-openai-showdown). [April 2026 security incident exposed internal Claude Code files](https://www.theregister.com/2026/04/22/anthropic_removes_claude_code_pro/). [Unauthorized access to Mythos preview model under investigation](https://www.axios.com/2026/04/16/anthropic-claude-opus-model-mythos).

**6. Computer Use Limitations:** Research preview only; not production-ready for most enterprises. Supports macOS only (no Windows or Linux). Requires Pro/Max subscription.

**7. Limited Public Benchmarks on Opus 4.7:** Unverified—detailed benchmark breakdowns for Opus 4.7 on standard evals (MMLU, GSM8K, etc.) not yet published. Only coding (SWE-bench) improvements highlighted in initial release.

## Ecosystem & Tooling

**Claude Code:** [Agentic coding CLI for terminal-based development](https://www.anthropic.com/product/claude-code). Reads codebase, plans changes, executes via real tools (bash, editor, git), evaluates, and adjusts. [Supports GitHub Actions CI/CD monitoring and auto-fix workflows](https://code.claude.com/docs/en/overview). [New in 2026: 1-hour and forced 5-minute prompt caching controls, session recap, slash command access](https://releasebot.io/updates/anthropic/claude-code).

**Claude Design:** [Launched April 17, 2026](https://techcrunch.com/2026/04/17/anthropic-launches-claude-design-a-new-product-for-creating-quick-visuals/). Collaborative design tool for creating prototypes, slides, one-pagers. Anthropic Labs product.

**Claude API Cookbook & Docs:** [Comprehensive official docs at platform.claude.com](https://platform.claude.com/docs/). Examples for prompt caching, vision, tool use, batch processing, managed agents.

**Anthropic SDK (TypeScript / Python):** Official libraries for building Claude-powered applications. Supports all features (caching, tools, vision, extended thinking).

**Third-Party Integration:** Available through LangChain, LlamaIndex, Vercel AI SDK, and other frameworks. Enterprise customers can negotiate custom integrations.

**Managed Agents:** [Stateful, interactive agent sessions managed by Anthropic infrastructure](https://platform.claude.com/docs/en/managed-agents/overview). Charged at $0.08/session-hour + tokens. Simplifies multi-turn agent workflows.

**Claude Mythos Preview:** [Limited-access preview for 11 select organizations (AWS, Apple, Google, Microsoft, NVIDIA, etc.) focused on cybersecurity vulnerability detection](https://www.anthropic.com/news). [Anthropic stated Mythos will not be made generally available](https://www.axios.com/2026/04/16/anthropic-claude-opus-model-mythos).

## When to Choose This Provider

**Choose Claude if:**
- You need industry-leading coding models (SWE-bench top scores across all price points)
- Long context and multimodal tasks are core to your use case
- You want autonomous agent capabilities (Claude Code, computer use research preview)
- Safety and interpretability are explicit requirements
- You need cost optimization via prompt caching and batch processing
- You operate in a multi-cloud environment (Bedrock, Vertex, 1P API available)

**Avoid Claude if:**
- You need fine-tuning or access to model weights (no open-source distribution)
- You require guaranteed compute capacity and sub-millisecond latency (infrastructure constrained as of April 2026)
- You're optimizing purely for cost at massive scale (OpenAI's o1 or GPT-4 Turbo may offer better pricing for certain workloads)
- You require Windows/Linux computer use (macOS only in preview)
- You prioritize consumer adoption visibility (ChatGPT still dominant in consumer market)

## Official Documentation & Sources

- [Claude API Platform Documentation](https://platform.claude.com/docs/)
- [Pricing (Models & Features)](https://platform.claude.com/docs/en/about-claude/pricing)
- [Models Overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Claude Code Docs](https://code.claude.com/docs/en/overview)
- [Claude on Vertex AI](https://platform.claude.com/docs/en/build-with-claude/claude-on-vertex-ai)
- [Claude on AWS Bedrock](https://aws.amazon.com/bedrock/anthropic/)
- [Anthropic Newsroom](https://www.anthropic.com/news)
- [Claude Opus 4.7 Announcement](https://www.anthropic.com/news/claude-opus-4-7)
- [Claude Haiku 4.5 Announcement](https://www.anthropic.com/news/claude-haiku-4-5)
- [Computer Use Announcement](https://www.anthropic.com/news/3-5-models-and-computer-use)
- [2026 Agentic Coding Trends Report](https://resources.anthropic.com/2026-agentic-coding-trends-report)
