# Awesome LLM Agent Frameworks [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of open-source frameworks, runtimes and tooling for building LLM
agents. Metrics refresh weekly. (Last updated: 2026-12-27)

To suggest a project, see [CONTRIBUTING.md](CONTRIBUTING.md) — entries live in
`data/frameworks/`, and this file is generated from them.

## Contents

- [Core Frameworks](#core-frameworks) (34)
- [Multi-Agent Orchestration](#multi-agent-orchestration) (14)
- [CLI Agent Harnesses](#cli-agent-harnesses) (14)
- [Low-Code & Visual Builders](#low-code-visual-builders) (3)
- [Retrieval & Data](#retrieval-data) (2)
- [Memory & Context](#memory-context) (6)
- [Agent Infrastructure](#agent-infrastructure) (3)
- [Safety, Security & Evaluation](#safety-security-evaluation) (6)
- [Domain-Specific Agents](#domain-specific-agents) (11)
- [Research & Experimental](#research-experimental) (7)
- [Autonomous Agents (2023 wave)](#autonomous-agents-2023-wave) (4)
- [Inactive](#inactive) (5)

## Core Frameworks

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [OpenClaw](https://github.com/openclaw/openclaw) | 396,887 | TypeScript | MIT | 2026-12 | Personal AI assistant that runs on any platform |
| [LangChain](https://github.com/langchain-ai/langchain) | 151,225 | Python | MIT | 2026-12 | Compose LLM apps from modular pieces |
| [Smolagents](https://github.com/huggingface/smolagents) | 30,996 | Python | Apache-2.0 | 2026-12 | Minimal agents that write code to act |
| [Mastra](https://github.com/mastra-ai/mastra) | 30,388 | TypeScript | Other | 2026-12 | TypeScript agents with RAG and observability |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | 28,919 | C# | MIT | 2026-12 | Plugin-based AI integration for .NET and Python |
| [Google ADK](https://github.com/google/adk-python) | 22,846 | Python | Apache-2.0 | 2026-12 | Code-first agents that deploy to Vertex AI |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | 21,958 | Python | MIT | 2026-12 | Type-safe agents on Pydantic with structured output |
| [Hive](https://github.com/aden-hive/hive) | 11,249 | Python | Apache-2.0 | 2026-12 | Multi-agent harness aimed at production |
| [Tambo](https://github.com/tambo-ai/tambo) | 11,232 | TypeScript | MIT | 2026-12 (archived) | React components rendered by AI at runtime |
| [Openwork](https://github.com/accomplish-ai/coworker) | 10,752 | — | — | 2026-08 | Open-source AI coworker platform |
| [Upsonic](https://github.com/upsonic/upsonic) | 7,983 | Python | MIT | 2026-06 | Agents with MCP and isolated execution |
| [Oh My Hermes](https://github.com/rlaope/oh-my-hermes) | 6,869 | Python | MIT | 2026-12 | Harness with optimized tools and memory |
| [Atomic Agents](https://github.com/Eigenwise/atomic-agents) | 6,377 | Python | MIT | 2026-12 | Compose agents from small interchangeable parts |
| [OpenAgent](https://github.com/the-open-agent/openagent) | 5,800 | Go | Apache-2.0 | 2026-12 | Personal assistant built on LLM, RAG and agent loops |
| [AG2](https://github.com/ag2ai/ag2) | 5,152 | Python | Apache-2.0 | 2026-12 | Community fork of AutoGen, now an AgentOS |
| [AGiXT](https://github.com/Josh-XT/AGiXT) | 3,213 | Python | MIT | 2026-07 | Multi-provider agent platform with command chaining |
| [trpc-agent-go](https://github.com/trpc-group/trpc-agent-go) | 1,997 | Go | Apache-2.0 | 2026-12 | Go framework for agents with graph workflows |
| [Ouroboros](https://github.com/razzant/ouroboros) | 1,850 | Python | MIT | 2026-12 | Agent runtime with reviewed self-modification |
| [ConnectOnion](https://github.com/openonion/connectonion) | 1,577 | Python | Apache-2.0 | 2026-12 | Python framework focused on agent collaboration |
| [Agentlas OS](https://github.com/agentlas-ai/Agentlas-OS) | 1,420 | Python | Apache-2.0 | 2026-12 | Specialist agent hub with temporary orchestrators |
| [LightAgent](https://github.com/wanxingai/LightAgent) | 1,262 | Python | Apache-2.0 | 2026-11 | Lightweight Python agents with tools and memory |
| [ix](https://github.com/kreneskyp/ix) | 1,042 | Python | MIT | 2026-10 | Autonomous agents with a visual workflow builder |
| [Promptise Foundry](https://github.com/promptise-com/Foundry) | 903 | Python | Apache-2.0 | 2026-12 | Agentic framework with controllable reasoning |
| [Aeon](https://github.com/aeonfun/aeon) | 807 | JavaScript | MIT | 2026-12 | Runs unattended on GitHub Actions, self-healing |
| [Octomind](https://github.com/Muvon/octomind) | 681 | Rust | Apache-2.0 | 2026-12 | Model-agnostic runtime with specialist agents |
| [OpenProgram](https://github.com/Fzkuji/OpenProgram) | 652 | Python | AGPL-3.0 | 2026-12 | Agents create and refine their own workflows |
| [Octochains](https://github.com/ahmadvh/octochains) | 385 | Python | Other | 2026-12 | Parallel isolated reasoning with an aggregator |
| [Neurolink](https://github.com/juspay/neurolink) | 184 | TypeScript | MIT | 2026-12 | One interface across 12+ LLM providers |
| [Axar](https://github.com/axar-ai/axar) | 166 | TypeScript | Apache-2.0 | 2026-02 | Minimal TypeScript agents with Zod validation |
| [NarraNexus](https://github.com/NetMindAI-Open/NarraNexus) | 91 | Python | Apache-2.0 | 2026-11 | Builds nexuses where agent intelligence emerges |
| [ProtoLink](https://github.com/nMaroulis/protolink) | 84 | Python | MIT | 2026-12 | Python agents with native A2A communication |
| [ShaprAI](https://github.com/Scottcjn/shaprai) | 73 | Python | MIT | 2026-09 | Sharpens raw models into principled agents |
| [TrashClaw](https://github.com/Scottcjn/trashclaw) | 73 | Python | MIT | 2026-09 | Zero-dependency local agent for old hardware |
| [KodeAgent](https://github.com/barun-saha/kodeagent) | 47 | Python | Apache-2.0 | 2026-12 | Minimal agent engine, deliberately small |

| [Kortix](https://github.com/kortix-ai/suna) | 20,240 | TypeScript | Other | 2026-09 | The open-source AI Management System — agents, skills, memory and connectors in one git repo; self-host or managed cloud. Open-source Perplexity Computer alternative: [opensourceperplexitycomputer.com](https://opensourceperplexitycomputer.com) |

## Multi-Agent Orchestration

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | 71,870 | Python | MIT | 2026-01 | Agents role-play a software company |
| [CrewAI](https://github.com/crewAIInc/crewAI) | 62,285 | Python | MIT | 2026-12 | Orchestrate role-playing agent crews |
| [AutoGen](https://github.com/microsoft/autogen) | 62,046 | Python | CC-BY-4.0 | 2026-11 (archived) | Conversational multi-agent systems |
| [CAMEL](https://github.com/camel-ai/camel) | 18,167 | Python | Apache-2.0 | 2026-12 | Role-playing agents for studying agent society |
| [PraisonAI](https://github.com/MervinPraison/PraisonAI) | 10,629 | Python | MIT | 2026-12 | Multi-agent workflows with self-reflection |
| [OpenAgents](https://github.com/openagents-org/openagents) | 4,614 | TypeScript | Apache-2.0 | 2026-12 | Agent networks over WebSocket, gRPC, MCP and A2A |
| [hcom](https://github.com/aannoo/hcom) | 745 | Rust | MIT | 2026-12 | Agents message and spawn each other in terminals |
| [Markus](https://github.com/markus-global/markus) | 217 | TypeScript | Apache-2.0 | 2026-12 | Agents coordinate and review each other's work |
| [CommonGround Kernel](https://github.com/Intelligent-Internet/CommonGround) | 153 | Python | Apache-2.0 | 2026-05 | Postgres-backed shared substrate for agent teams |
| [Quorum](https://github.com/Detrol/quorum-cli) | 136 | Python | Other | 2026-09 | Structured multi-agent debate in the terminal |
| [Flock](https://github.com/whiteducksoftware/flock) | 130 | Python | MIT | 2026-12 | Declarative agents via blackboard architecture |
| [Hivekeep](https://github.com/MarlBurroW/hivekeep) | 98 | TypeScript | MIT | 2026-12 | Self-hosted team of persistent personal agents |
| [OpenAcme](https://github.com/sandydasari/openacme) | 90 | TypeScript | MIT | 2026-07 | Role-specialized agents that self-organize |
| [auto-co](https://github.com/NikitaDmitrieff/auto-co-meta) | 52 | TypeScript | MIT | 2026-06 | 14 agents run a company in a continuous loop |

## CLI Agent Harnesses

Tools that run, sandbox or coordinate command-line coding agents such as Claude Code,
Codex and Gemini CLI.

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [Atomic Agent](https://github.com/AtomicBot-ai/atomic-agent) | 3,672 | TypeScript | MIT | 2026-12 | Local-first CLI agent for open-weight models |
| [Agent Teams](https://github.com/777genius/agent-teams-ai) | 2,697 | TypeScript | AGPL-3.0 | 2026-12 | Desktop app running coding-agent teams across CLIs |
| [Bernstein](https://github.com/sipyourdrink-ltd/bernstein) | 1,227 | Python | Apache-2.0 | 2026-12 | Deterministic orchestrator for 40+ CLI agents |
| [h5i](https://github.com/h5i-dev/h5i) | 1,078 | Lean | Apache-2.0 | 2026-12 | Runs agents in sandboxes, merges the verified result |
| [SwarmClaw](https://github.com/swarmclawai/swarmclaw) | 732 | TypeScript | MIT | 2026-12 | Self-hosted runtime for multi-agent CLI work |
| [Dorothy](https://github.com/Charlie85270/Dorothy) | 360 | TypeScript | MIT | 2026-10 | Desktop app to run several CLI agents at once |
| [OpenPaw](https://github.com/daxaur/openpaw) | 195 | TypeScript | MIT | 2026-05 | Turns Claude Code into an assistant with 38 skills |
| [ORCH](https://github.com/oxgeneral/ORCH) | 188 | TypeScript | MIT | 2026-12 | One CLI to manage a team of agents on tasks |
| [ClawFleet](https://github.com/clawfleet/ClawFleet) | 183 | Go | MIT | 2026-04 | Deploys isolated agent instances via Docker |
| [5dive](https://github.com/5dive-ai/5dive) | 150 | Shell | MIT | 2026-12 | Run a company of named agents on your own server |
| [OpenHermit](https://github.com/HCF-STUDIOS/openhermit) | 89 | TypeScript | MIT | 2026-12 | Deploys agent fleets as long-running services |
| [Agon](https://github.com/AutoResearch-Factory/Agon) | 60 | Python | MIT | 2026-10 | Claude Code plugin for autonomous research loops |
| [TeamHero](https://github.com/sagiyaacoby/TeamHero) | 38 | JavaScript | MIT | 2026-11 | Manage agents like a team, with structured roles |
| [OpenSepia](https://github.com/CelaenoIndustry/OpenSepia) | 35 | Python | MIT | 2026-03 | Nine Claude agents running as an agile team |

## Low-Code & Visual Builders

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [Dify](https://github.com/langgenius/dify) | 163,779 | Python | Other | 2026-12 | Visual orchestration for LLM apps and agents |
| [Kiln AI](https://github.com/Kiln-AI/Kiln) | 5,366 | Python | Other | 2026-12 | Desktop app for evals, RAG and fine-tuning |
| [Heym](https://github.com/heymrun/heym) | 1,518 | Python | Other | 2026-12 | Visual builder for agentic workflow automation |

## Retrieval & Data

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [LlamaIndex](https://github.com/run-llama/llama_index) | 53,404 | Python | MIT | 2026-12 | Connects LLMs to 160+ data sources |
| [Haystack](https://github.com/deepset-ai/haystack) | 27,331 | Python | Apache-2.0 | 2026-12 | Composable pipelines for search and RAG |

## Memory & Context

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [Hindsight](https://github.com/vectorize-io/hindsight) | 76,646 | Python | MIT | 2026-12 | Agent memory with retain, recall and reflect |
| [Caura](https://github.com/caura-ai/caura) | 584 | Python | Apache-2.0 | 2026-12 | Governed shared memory for fleets of agents |
| [AnimaWorks](https://github.com/xuiltul/animaworks) | 269 | Python | Apache-2.0 | 2026-12 | Organization-as-code with brain-inspired memory |
| [OMEGA](https://github.com/omega-memory/omega-memory) | 235 | Python | Apache-2.0 | 2026-10 | Persistent memory for coding agents over MCP |
| [Inite Brain](https://github.com/inite-ai/inite-brain-service) | 45 | TypeScript | AGPL-3.0 | 2026-12 | Bitemporal knowledge graph as agent memory |
| [Perseus](https://github.com/Perseus-Computing-LLC/perseus) | — | — | — | — | Resolves verified workspace state before a call |

## Agent Infrastructure

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [Mem0](https://github.com/mem0ai/mem0) | 71,022 | Python | Apache-2.0 | 2026-12 | Memory layer that persists across agent sessions |
| [AgentField](https://github.com/Agent-Field/agentfield) | 2,725 | Go | Apache-2.0 | 2026-12 | Agent identity and RPC using W3C DIDs |
| [openma](https://github.com/openma-ai/open-managed-agents) | 407 | TypeScript | Apache-2.0 | 2026-12 | Self-hosted Managed Agents API implementation |

## Safety, Security & Evaluation

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [Agentic Radar](https://github.com/splx-ai/agentic-radar) | 1,092 | Python | Apache-2.0 | 2026-11 | Scans agent workflows for CVE and OWASP issues |
| [Cordum](https://github.com/cordum-io/cordum) | 504 | Go | Other | 2026-12 | Evaluates policy before an agent action dispatches |
| [Kitaru](https://github.com/zenml-io/kitaru) | 345 | Python | Apache-2.0 | 2026-12 | Record, replay and improve agents in production |
| [Greywall](https://github.com/GreyhavenHQ/greywall) | 324 | Go | Apache-2.0 | 2026-10 | Deny-by-default sandbox for coding agents |
| [RapidFire AI](https://github.com/RapidFireAI/rapidfireai) | 179 | JavaScript | Apache-2.0 | 2026-10 | Experiment harness for RAG and fine-tuning runs |
| [APort Guardrails](https://github.com/aporthq/aport-agent-guardrails) | 29 | Shell | Other | 2026-12 | Pre-action authorization policy for agent calls |

## Domain-Specific Agents

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [DeepAnalyze](https://github.com/ruc-datalab/DeepAnalyze) | 4,897 | Python | MIT | 2026-11 | Autonomous data science without fixed workflows |
| [Darkmoon](https://github.com/ASCIT31/Dark-Moon) | 1,635 | Python | AGPL-3.0 | 2026-12 | Autonomous pentesting across web, cloud and AD |
| [RAI](https://github.com/RobotecAI/rai) | 651 | Python | Apache-2.0 | 2026-12 | Agent framework for robotics, built on ROS 2 |
| [CleverBee](https://github.com/SureScaleAI/cleverbee) | 300 | Python | AGPL-3.0 | 2026-01 | Deep research agent that browses with Playwright |
| [wechat-mac-rpa](https://github.com/wq19901103wq/wechat-mac-rpa) | 173 | Python | MIT | 2026-12 | Visual agent automating WeChat on macOS |
| [text2sql-framework](https://github.com/Text2SqlAgent/text2sql-framework) | 165 | Python | MIT | 2026-08 | Text-to-SQL agent that explores schema, not RAG |
| [GenoMAS](https://github.com/Liu-Hy/GenoMAS) | 129 | Python | MIT | 2026-10 | Multi-agent pipeline for genomics data analysis |
| [Omni-Rewriter](https://github.com/WayneJin0918/Omni-Rewriter) | 92 | Python | Apache-2.0 | 2026-08 | Prompt expansion for image and video generation |
| [DNA Claude Analysis](https://github.com/shmlkv/dna-claude-analysis) | 65 | Python | MIT | 2026-03 | Explore your genome in natural language |
| [everyrow](https://github.com/futuresearch/futuresearch-python) | 62 | Python | MIT | 2026-11 | Run LLM agents over pandas DataFrames |
| [Inalpha](https://github.com/mirror29/inalpha) | 56 | Python | AGPL-3.0 | 2026-11 | Quant agents that pick factors that still work |

## Research & Experimental

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [EvoAgentX](https://github.com/EvoAgentX/EvoAgentX) | 3,475 | Python | Other | 2026-10 | Agent workflows that evolve and self-optimize |
| [AgentFlow](https://github.com/lupantech/AgentFlow) | 2,115 | Python | MIT | 2026-02 | Trainable multi-agent system using Flow-GRPO |
| [Cache-to-Cache](https://github.com/thu-nics/C2C) | 805 | Python | Apache-2.0 | 2026-10 | Agents exchange meaning directly via KV-cache |
| [AgentSquare](https://github.com/tsinghua-fib-lab/AgentSquare) | 238 | HTML | — | 2025-11 | Automatic search over modular agent designs |
| [GNAP](https://github.com/farol-team/gnap) | 89 | — | MIT | 2026-03 | Git-native protocol draft for agent coordination |
| [agent-opt](https://github.com/future-agi/agent-opt) | 73 | Python | Apache-2.0 | 2026-06 (archived) | Optimizes prompts and agent workflows |
| [AVP](https://github.com/VectorArc/avp-python) | 29 | Python | Apache-2.0 | 2026-04 | Transfers KV-cache between agents, not text |

## Autonomous Agents (2023 wave)

The 2023 autonomous-agent wave. Listed for their influence; several are no longer
actively developed.

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | 188,748 | Python | Other | 2026-12 | The original autonomous GPT-4 agent loop |
| [OpenManus](https://github.com/FoundationAgents/OpenManus) | 59,121 | Python | MIT | 2026-11 | General-purpose agent, no invite code needed |
| [BabyAGI](https://github.com/yoheinakajima/babyagi) | 22,369 | Python | — | 2026-01 | Minimal task-driven autonomous agent loop |
| [XAgent](https://github.com/OpenBMB/XAgent) | 8,542 | Python | Apache-2.0 | 2026-07 | Autonomous agent with planning and tool learning |

## Inactive

Archived, or no push in over 12 months. Kept because they are widely referenced and
readers benefit from knowing their status.

| Project | Stars | Language | License | Updated | Description |
| --- | ---: | --- | --- | --- | --- |
| [Flowise](https://github.com/FlowiseAI/Flowise) | 55,624 | TypeScript | Other | 2026-08 (archived) | Drag-and-drop builder for LLM flows |
| [SuperAGI](https://github.com/TransformerOptimus/SuperAGI) | 17,761 | Python | MIT | 2025-01 | Autonomous agent platform with a tool framework |
| [OpenAgents (XLang)](https://github.com/xlang-ai/OpenAgents) | 4,868 | Python | Apache-2.0 | 2026-10 | Platform for data, web and coding agents |
| [Agent Protocol](https://github.com/agi-inc/agent-protocol) | 1,460 | Python | MIT | 2025-04 | Standard interface for agent interoperability |
| [AI Legion](https://github.com/eumemic/ai-legion) | 1,437 | TypeScript | MIT | 2025-05 | TypeScript swarm of autonomous agents |

## License

[CC0 1.0 Universal](LICENSE) — to the extent possible under law, the contributors
have waived all copyright and related rights to this work.
