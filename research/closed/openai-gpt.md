# OpenAI (GPT + o-series) — Closed-Source

## Provider Overview

[OpenAI](https://openai.com) is a leading AI lab that develops and deploys cutting-edge large language models under the GPT and o-series families. As of April 2026, OpenAI operates a two-track strategy: frontier general-purpose models in the GPT family (GPT-5.5 being the latest) and specialized reasoning models in the o-series (o1, o3, o3-mini, o4-mini). The company maintains a strong enterprise presence via both its own API and [Microsoft Azure's integration](https://azure.microsoft.com/en-us/blog/openais-gpt-5-5-in-microsoft-foundry-frontier-intelligence-on-an-enterprise-ready-platform/).

## Current Model Family (as of 2026)

**GPT-5.5** (April 23, 2026): [OpenAI's latest flagship general-purpose model](https://openai.com/index/introducing-gpt-5-5/), optimized for coding, computer use, research, and knowledge work. Features [1M-token context window](https://www.digitalapplied.com/blog/gpt-5-5-complete-guide-thinking-pro-1m-context), with long-context retrieval performance of 74.0% on MRCR v2 8-needle 512K–1M tasks.

**GPT-5.4 family** (March 5, 2026): Includes GPT-5.4 Pro, GPT-5.4 standard, GPT-5.4 Mini, and GPT-5.4 Nano variants for tiered latency and cost tradeoffs [available via OpenAI API](https://developers.openai.com/api/docs/models/gpt-5.4).

**GPT-5.2-Codex**: Specialized for code generation, review, and repository-scale reasoning; [consolidated from legacy Codex](https://openai.com/index/introducing-gpt-5-2-codex/) as part of GPT-5 family.

**o-series Reasoning Models**: 
- **o3** (April 16, 2025): [Most capable reasoning model](https://openai.com/index/introducing-o3-and-o4-mini/) with SOTA performance on Codeforces, SWE-bench, MMMU benchmarks; [priced at $2.00 input / $8.00 output per million tokens](https://aicostcheck.com/provider/openai).
- **o3-mini** (January 31, 2025): Cost-optimized variant with strong performance on non-STEM and data science tasks.
- **o3-pro**: [Claims "most capable model yet"](https://www.financialcontent.com/article/tokenring-2026-1-1-the-reasoning-revolution-how-openais-o3-series-and-the-rise-of-inference-scaling-redefined-artificial-intelligence) for complex professional workflows.
- **o4-mini** (April 16, 2025): [Fast, cost-efficient reasoning; best-performing on AIME 2024/2025](https://openai.com/index/introducing-o3-and-o4-mini/) among benchmarked models at its scale.
- **o1** (December 5, 2024): First-generation reasoning model; [priced at $15 input / $60 output per million tokens](https://aicostcheck.com/provider/openai).

Note: o2 was skipped due to trademark conflict with the O2 mobile carrier.

## Pricing & Access

**GPT-5.5 API Pricing** [per million tokens](https://www.digitalapplied.com/blog/gpt-5-5-complete-guide-thinking-pro-1m-context):
- Standard: $5 input / $30 output
- GPT-5.5-Pro: $30 input / $180 output

**o-series Reasoning Models**:
- o3: $2.00 input / $8.00 output
- o3-mini: Unverified — pricing available on official API pricing page but not confirmed in search results
- o4-mini: $0.50–1.10 input per million tokens (Unverified — range cited from third-party but not directly verified from OpenAI)
- o1: $15 input / $60 output

**Billing & APIs**: Tokens are billed at model standard rates regardless of API used (Chat Completions, Responses, Batch, Realtime, Assistants) [with no separate pricing per API](https://rahulkolekar.com/openai-api-pricing-in-2026-a-practical-guide-models-tokens-tiers-tools/).

**Access Tiers**:
- [ChatGPT Plus, Pro, Business, and Enterprise plans](https://chatgpt.com/pricing/)
- API access via [developers.openai.com](https://developers.openai.com)
- [Azure OpenAI via Microsoft Foundry](https://azure.microsoft.com/en-us/blog/openais-gpt-5-5-in-microsoft-foundry-frontier-intelligence-on-an-enterprise-ready-platform/)

## Context Window & Capabilities

**Context Window**: GPT-5.5 supports [1M tokens in Responses and Chat Completions APIs](https://www.digitalapplied.com/blog/gpt-5-5-complete-guide-thinking-pro-1m-context); 400K in Codex.

**Core Capabilities**:
- **Vision**: [All latest models support image input](https://developers.openai.com/blog/openai-for-developers-2025)
- **Function Calling / Tool Use**: [GPT-5 family stricter on JSON schema validation than GPT-4o](https://developers.openai.com/cookbook/examples/multimodal/using_gpt4_vision_with_function_calling)
- **Code Interpreter**: [Sandboxed Python execution for data analysis, math, coding](https://developers.openai.com/api/docs/guides/tools-code-interpreter)
- **Responses API**: [New stateless API replacing Assistants for multi-step workflows](https://ragwalla.com/docs/guides/openai-assistants-api-deprecation-2026-migration-guide-wire-compatible-alternatives)
- **Realtime API**: [Beta available; GA version released with deprecation of beta on May 7, 2026](https://rahulkolekar.com/openai-api-pricing-in-2026-a-practical-guide-models-tokens-tiers-tools/)
- **Batch API**: [Supports fine-tuned models; tokens billed at standard rates](https://rahulkolekar.com/openai-api-pricing-in-2026-a-practical-guide-models-tokens-tiers-tools/)
- **Fine-tuning**: [Supervised and DPO fine-tuning available for GPT-4.1 variants](https://developers.openai.com/api/docs/models)

## Notable Strengths

1. **Reasoning Models (o-series)**: Best-in-class performance on mathematical, scientific, and coding benchmarks; inference scaling is the core differentiator versus competitors.
2. **Long Context at Scale**: GPT-5.5's 1M-token window with 74% retrieval accuracy addresses production use cases requiring deep document analysis.
3. **Mature Ecosystem**: Codex CLI (MCP-compatible agent), Azure integration, fine-tuning, batch processing, and Realtime API provide flexibility for diverse deployments.
4. **Developer Tooling**: [Codex CLI is open-source, Rust-based, and runs locally](https://developers.openai.com/codex); integrates Model Context Protocol for third-party tools.
5. **Rapid Innovation**: GPT-5.5 released 6 weeks after GPT-5.4, signaling fast iteration cadence matching enterprise demand.

## Notable Weaknesses / Tradeoffs

1. **Closed-Source & Proprietary**: No local deployment; fully reliant on OpenAI API or Azure for inference.
2. **High Cost of Reasoning Models**: o1 at $15/$60 per million tokens is expensive for high-volume applications; o3-mini pricing Unverified.
3. **Assistants API Deprecation**: [August 26, 2026 sunset](https://community.openai.com/t/assistants-api-beta-deprecation-august-26-2026-sunset/1354666) forces migration to Responses API; additional engineering overhead.
4. **Realtime API Transition**: [Beta deprecation on May 7, 2026](https://rahulkolekar.com/openai-api-pricing-in-2026-a-practical-guide-models-tokens-tiers-tools/) requires users to migrate implementations.
5. **o4 Full Model Absent**: Only o4-mini exists; no full o4 model announced as of April 2026.

## Ecosystem & Tooling

- **Codex CLI & Agents SDK**: [Terminal-based coding agent with MCP support](https://developers.openai.com/codex); GPT-5.5 now the recommended model for Codex tasks.
- **Responses API**: [Replaces Assistants for stateless, multi-turn workflows](https://ragwalla.com/docs/guides/openai-assistants-api-deprecation-2026-migration-guide-wire-compatible-alternatives); developers manage conversation history directly.
- **Azure OpenAI (Microsoft Foundry)**: [GPT-5.5 available in Foundry with enterprise governance](https://azure.microsoft.com/en-us/blog/openais-gpt-5-5-in-microsoft-foundry-frontier-intelligence-on-an-enterprise-ready-platform/); integrated hosted agents and deployment controls.
- **Fine-tuning Infrastructure**: [DPO and supervised fine-tuning for GPT-4.1 and above](https://platform.openai.com/docs/guides/reinforcement-fine-tuning/).
- **Batch Processing**: Cost-effective async inference for non-latency-critical workloads.

## When to Choose This Provider

- **Reasoning-heavy workloads**: Complex math, symbolic reasoning, SWE-bench-style code generation → o3/o3-pro.
- **Long-context document processing**: 1M-token window ideal for legal, research, multi-document summarization → GPT-5.5.
- **Enterprise requirements**: Prefer Azure integration, managed governance, hosted agents → Azure OpenAI.
- **Coding & computer use**: Agentic coding, debugging, repo-scale refactoring → GPT-5.5 + Codex CLI.
- **Maximum frontier performance**: Willing to pay premium for best-in-class benchmarks → GPT-5.5 or o3.

**Avoid if**: Cost-sensitive on token throughput, require on-premise deployment, prefer open-source models, or need transparent model architecture.

## Official Documentation & Sources

- [OpenAI API Docs](https://developers.openai.com)
- [OpenAI Release Announcements](https://openai.com/index/)
- [ChatGPT Release Notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [OpenAI Model Deprecations](https://developers.openai.com/api/docs/deprecations)
- [Codex CLI Documentation](https://developers.openai.com/codex)
- [Azure OpenAI Integration](https://learn.microsoft.com/en-us/azure/ai-services/openai/)
- [Assistants API Migration Guide](https://ragwalla.com/docs/guides/openai-assistants-api-deprecation-2026-migration-guide-wire-compatible-alternatives)
