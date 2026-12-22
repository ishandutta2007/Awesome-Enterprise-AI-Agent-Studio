# Awesome-Enterprise-AI-Agent-Studio

Top Enterprise AI Agent Studio (Opensource) 🌟 Star if you like it! 🌟

A curated list of top Enterprise AI Agent Studios, orchestration platforms, and their open-source equivalents for building, evaluating, governing, and deploying production AI agents.

---

## SaaS / Hosted Platforms

*Sorted descending by company size (valuation / annual revenue).*

| Platform | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits | Key Features |
| :--- | :--- | :--- | :--- | :--- |
| **[Salesforce Agentforce](https://www.salesforce.com/agentforce/)** | ~$200B+ Market Cap / ~$37B+ Revenue (NYSE: CRM) | **$125 / user / mo** (add-on) or **$500 / 100k Flex Credits** (~$0.10/action) | **Free Forever (Salesforce Foundations):** $0 for existing Enterprise+ CRM customers to build/test in sandboxes; no standalone self-serve trial. | Native CRM data integration (Data Cloud), Agentforce Builder, Prompt Builder, outcome/action-based billing. |
| **[Databricks Mosaic AI Agent Bricks](https://www.databricks.com/product/machine-learning/mosaic-ai)** | **$236B Valuation** / **$8B+ Revenue Run-Rate** | **$0.07 / DBU** (Databricks Unit) + cloud compute | **14-Day Free Trial** (via cloud marketplaces / workspace trial credits); no perpetual free tier. | Unified lakehouse RAG, AgentKit durable execution, MLflow evaluation, Unity Catalog governance. |
| **[Palantir Agent Studio (AIP)](https://www.palantir.com/platforms/aip/)** | ~$150B+ Market Cap / **$4.48B Revenue** (2025, NYSE: PLTR) | **~$100k+ / yr** (custom enterprise compute/vCPU contracts) | **Free Forever Developer Tier** (`build.palantir.com`) for individual Ontology/agent prototyping; **AIP Bootcamps** for enterprise PoCs. | Ontology-grounded agents, Foundry data pipelines, strict enterprise security & action-driven workflows. |
| **[Flowise Cloud](https://flowiseai.com/)** | **~$60B+ Parent Market Cap** (Acquired by Workday, NASDAQ: WDAY) | **$35 / mo** (Starter) | **Free Forever Tier:** $0/mo, max **2 active flows**, **100 predictions/mo**, **5 MB storage**, community support. | Visual drag-and-drop LLM flow builder, LangChain/LlamaIndex nodes, API/embeddable widgets. |
| **[Stack AI](https://www.stack-ai.com/)** | **~$3B+ Parent Market Cap** (Acquired by Asana, NYSE: ASAN) / ~$3M+ ARR | **Custom Enterprise Quote** (no public mid-tier) | **Free Forever Tier:** $0/mo, **500 workflow runs/mo**, **2 projects**, **1 user seat**, Discord community support. | No-code visual workflow builder, SOC 2 / HIPAA / ISO 27001 compliance, VPC/on-prem deployment. |
| **[LangGraph Platform / LangSmith](https://www.langchain.com/langgraph)** | **$3B Valuation** (LangChain) | **$39 / user / mo** (Plus) + ~$1.00/LSU hosting | **Free Forever Developer Tier:** $0/mo, **1 user**, **5,000 base traces/mo**, **14-day data retention** (no managed cloud deployment). | Stateful multi-agent orchestration, durable execution, tracing, online/offline evaluations, Agent Server. |
| **[Dify Cloud](https://dify.ai/)** | **$180M Valuation** / ~$3M+ ARR | **$59 / mo** (Professional, $590/yr) | **Free Forever Sandbox Tier:** $0/mo, **1 member**, **5–10 apps**, **50 knowledge docs (50 MB)**, **500 app runs/mo**, 200 initial message credits. | Visual AI workflow & RAG pipeline builder, 100+ LLM integrations, BaaS APIs, observability. |
| **[Relevance AI](https://relevanceai.com/)** | **~$100M–$250M Est. Valuation** / ~$3M+ ARR | **$29 / mo** (Pro, $19/mo billed annually) | **Restricted / Legacy Free Tier:** ~**200 actions/mo** + minor vendor credits (periodically gated in favor of paid Pro entry). | Multi-agent workforce builder, GTM/ops templates, BYOK (Bring Your Own Key) wholesale LLM pass-through. |
| **[Dust.tt](https://dust.tt/)** | **~$160M Valuation** / **~$7.3M+ ARR** | **€29 / $30 per seat / mo** (Pro, €24/$24 annually) | **Free Forever Tier:** **500 one-time lifetime credits** (no monthly refill); **14–15 day free trial** on Pro. | Multiplayer team AI workspace, deep company data connectors (Slack, Notion, GitHub), multi-model routing. |
| **[CrewAI Enterprise](https://www.crewai.com/)** | **~$50M–$100M Est. Valuation** / ~$2.4M–$3.2M ARR | **Custom Enterprise** (~$60k–$120k+/yr est.) | **Free Forever Basic Tier:** $0/mo, **50 workflow executions/mo**, visual Studio & GitHub integration; sales-assisted pilot for Enterprise. | Role-based multi-agent orchestration, CrewAI Studio, RBAC/SSO/PII redaction, VPC/local deployment. |

---

## Open-Source Platforms & Frameworks

*Self-hostable, open-source alternatives for building and running enterprise AI agents.*

| Project | License | Category | Key Features |
| :--- | :--- | :--- | :--- |
| **[Dify](https://github.com/langgenius/dify)** | Apache-2.0 (with commercial terms) | Visual Agent & LLMOps Studio | Full-featured visual workflow builder, RAG pipeline, agentic tool calling, model management, and observability. |
| **[Flowise](https://github.com/FlowiseAI/Flowise)** | Apache-2.0 | Low-Code Visual Builder | Drag-and-drop UI to build customized LLM orchestration flows, chatbots, and multi-agent systems. |
| **[LangGraph](https://github.com/langchain-ai/langgraph)** | MIT | Agent Orchestration Framework | Low-level, stateful, cyclic graph-based framework for building reliable, controllable multi-agent workflows in Python & JS. |
| **[CrewAI](https://github.com/crewAIInc/crewAI)** | MIT | Multi-Agent Framework | Role-playing autonomous AI agent framework designed for collaborative multi-agent task execution. |
| **[AutoGen / AG2](https://github.com/microsoft/autogen)** | MIT / Apache-2.0 | Multi-Agent Conversation Framework | Microsoft-originated framework for building multi-agent systems that converse with each other and humans to solve tasks. |
| **[LlamaIndex / LlamaAgents](https://github.com/run-llama/llama_index)** | MIT | Data & Agent Framework | Industry-standard framework for connecting LLMs to enterprise data (RAG) with event-driven agent workflows. |
| **[Semantic Kernel](https://github.com/microsoft/semantic-kernel)** | MIT | Enterprise AI SDK | Microsoft's lightweight, enterprise-ready SDK (C#, Python, Java) for integrating LLMs and agentic plugins into existing apps. |
| **[Haystack](https://github.com/deepset-ai/haystack)** | Apache-2.0 | AI Orchestration & RAG | End-to-end NLP/LLM framework for building production-ready RAG pipelines, search systems, and tool-using agents. |
| **[OpenHands (formerly OpenDevin)](https://github.com/All-Hands-AI/OpenHands)** | MIT | Autonomous Coding & Task Agents | Open-source platform for AI software engineers and autonomous agents that can write code, run commands, and browse. |
| **[Langfuse](https://github.com/langfuse/langfuse)** | MIT | LLM Observability & Evals | Open-source LLM engineering platform for tracing, prompt management, metrics, and agent evaluation. |
