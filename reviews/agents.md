# 🧩 Agent and MCP starters reviews · Best of Vibe Coding

Agent backends and UIs to fork (LangGraph, ADK, OpenAI Agents SDK, Cloudflare Agents) and templates for MCP servers and chat-host apps. Back to the [leaderboard](../README.md#-agent-and-mcp-starters).

<sub>🌐 Also on the web: [Agent and MCP starters on archestack.com](https://archestack.com/best-of-vibe-coding/agents/), each project on its own page.</sub>

<a name="deepseek-harness"></a>
### 🥇 [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) <sub>score [98](../README.md#-how-we-rank "Score 98/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 293k · MIT · Dec 2026</sub>

**Plugin-based agent harness from DeepSeek with a local Web UI.**

DeepSeek Harness (`dsh`) is a TypeScript agent harness built on the Cordis plugin framework, where every component is a plugin. It runs via `npx @deepseek-ai/dsh web` or from a source checkout with pnpm, and serves a Web UI at 127.0.0.1:3080 by default. It is a developer preview, and the README warns of compatibility-breaking changes.

- **+** Starts with one npx command; no Docker or database mentioned
- **+** Everything-is-a-plugin design on Cordis, with a dsh-plugin topic for discovery
- **+** MIT license, documentation site and third-party license notices
- **+** Web UI binds to 127.0.0.1 by default; --no-open skips the browser
- **−** Developer preview; README warns of compatibility-breaking changes
- **−** No tagged release published
- **−** Safety notice must be read before running; its contents are not in the README

<sub>TypeScript · Needs Node.js, pnpm (source build) · [Repo](https://github.com/deepseek-ai/deepseek-harness) · [📖 Docs ↗](https://deepseek-harness.github.io/deepseek-harness/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/deepseek-harness/)</sub>

<a name="composio"></a>
### 🥈 [composio](https://github.com/composiohq/composio) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 32k · MIT · Dec 2026</sub>

**TypeScript and Python SDKs that give agents authenticated tools across 1000+ apps.**

Composio is an SDK monorepo (TypeScript, Python, and a CLI) that creates per-user sessions exposing pre-authenticated toolkits to an agent. Sessions default to meta tools that discover, authenticate and execute app tools at runtime, and can also be served through a hosted MCP endpoint. Provider adapters convert the tools to the formats of OpenAI, Anthropic, LangChain, Vercel AI SDK, Google ADK, CrewAI and others.

- **+** Adapters for about 16 frameworks, including OpenAI Agents, Claude Agent SDK, LangChain and Mastra
- **+** Per-user sessions handle authentication, so the agent does not manage OAuth flows
- **+** Meta tools load tools at runtime instead of putting hundreds of definitions in context
- **+** Each session can also be exposed as a hosted MCP URL for Claude, Cursor or other clients
- **−** Requires a COMPOSIO_API_KEY from the hosted dashboard; the README documents no self-hosted option
- **−** The SDK is open source, but toolkits and auth run through Composio's service
- **−** Provider coverage is uneven: Vercel and Mastra are TypeScript only, CrewAI and AutoGen Python only
- **−** Pi provider is experimental and ships from a separate package

<sub>TypeScript, OpenAI, Anthropic, Google GenAI, LangChain · Needs Composio API key (hosted service), Node 22+ for TypeScript SDK, Python 3.10+ for Python SDK · [Repo](https://github.com/composiohq/composio) · [📖 Docs ↗](https://docs.composio.dev) · [🌐 Site ↗](https://composio.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/composio/)</sub>

<a name="feynman"></a>
### 🥉 [feynman](https://github.com/companion-inc/feynman) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · MIT · Dec 2026</sub>

**Terminal research agent for literature reviews, paper audits and cited research.**

Feynman is a CLI research agent built on the Pi agent runtime, with four sub-agents: researcher, verifier, reviewer and writer. It runs workflows such as deep research, literature review, paper review, claim-versus-code audit and replication planning. It searches arXiv, Semantic Scholar, OpenAlex, PubMed and other sources, and saves outputs and provenance files locally.

- **+** Ten slash workflows: /deepresearch, /lit, /review, /audit, /replicate, /recipe and more
- **+** Searches alphaXiv, Semantic Scholar, OpenAlex, arXiv, PubMed, Europe PMC, bioRxiv, Crossref, Hugging Face
- **+** Writes provenance files listing sources used and what was verified
- **+** Extensible with extra tools such as Zotero via `feynman mcp add`
- **−** Sends anonymous PostHog telemetry by default; opt out with FEYNMAN_TELEMETRY=off
- **−** Requires signing in to a model provider via `feynman setup`
- **−** Replication runs only after you choose an environment, so it is not hands-off
- **−** Shared rate limits on OpenAlex and Semantic Scholar unless you add free API keys

<sub>TypeScript, Provider sign-in via feynman setup, Local models (see setup guide) · Needs Node.js 22.22+ (npm install), Model provider account, PostHog telemetry (opt-out), OPENALEX_API_KEY (optional), SEMANTIC_SCHOLAR_API_KEY (optional) · env example file · [Repo](https://github.com/companion-inc/feynman) · [📖 Docs ↗](https://feynman.is/docs) · [🌐 Site ↗](https://feynman.is) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/feynman/)</sub>

<a name="conductor-oss-conductor"></a>
### #&#8288;4 [conductor-oss/conductor](https://github.com/conductor-oss/conductor) <sub>score [92](../README.md#-how-we-rank "Score 92/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 33k · Apache-2.0 · Dec 2026</sub>

**Durable workflow engine that orchestrates microservices and LLM agents from JSON.**

Conductor is a Java workflow orchestration server, originally from Netflix, that persists every task and runs versioned JSON workflow graphs. Workers in Java, Python, Go, JavaScript, C#, Ruby or Rust poll for tasks, while built-in tasks cover LLM chat, MCP tool discovery and calls, human approval, loops, forks and sub-workflows. It runs on Redis, Postgres or MySQL, with Elasticsearch or OpenSearch for indexing.

- **+** Every step is persisted, with retry, restart, rerun, pause and terminate controls on executions
- **+** Workflows are versioned JSON; running executions stay pinned to the version they started on
- **+** Native LLM_CHAT_COMPLETE, LIST_MCP_TOOLS and CALL_MCP_TOOL tasks for agent loops
- **+** Multiple persistence backends (Redis, Postgres, MySQL) and polyglot worker SDKs
- **−** Requires Java 25+ and a separate index store such as Elasticsearch or OpenSearch
- **−** Orchestration is declarative JSON, not code, which suits some teams less than code-first engines
- **−** Ruby and Rust SDKs are marked incubating
- **−** Not a ready-made agent app; you build agents by composing workflow tasks

<sub>Java, OpenAI (via llmProvider) · Needs Java 25+, Node.js 16+ (CLI), Redis, Postgres or MySQL, Elasticsearch or OpenSearch · Docker · [Repo](https://github.com/conductor-oss/conductor) · [📖 Docs ↗](https://docs.conductor-oss.org) · [🌐 Site ↗](https://conductor-oss.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/conductor-oss-conductor/)</sub>

<a name="a2ui"></a>
### #&#8288;5 [a2ui](https://github.com/a2ui-project/a2ui) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · Apache-2.0 · Dec 2026</sub>

**Protocol and renderers for agents to stream native UI instead of text.**

A2UI is a generative UI framework where agents emit UI as schema-validated data rather than code. It ships a streaming transport protocol, agent SDKs for Python, TypeScript and Dart, and native renderers for React, Angular, Lit, Flutter and SwiftUI. The host app controls which components the agent may use through a widget catalog.

- **+** UI is validated data against a schema, with no executable code from the agent
- **+** Renderers for React, Angular, Lit, Flutter and SwiftUI from one protocol
- **+** Agent SDKs in Python, TypeScript and Dart, with A2A and ADK connectors
- **+** Browser Composer and Theater let you try it without installing
- **−** Library and protocol only; no runnable full app without the quickstart
- **−** Protocol v1.1, sandboxed logic and templates are still roadmap items
- **−** Jetpack Compose is cited as a target but is not in the package list

<sub>TypeScript, LLM-agnostic (model-independent inference formats) · [Repo](https://github.com/a2ui-project/a2ui) · [▶️ Demo ↗](https://a2ui-project.github.io/composer/) · [📖 Docs ↗](https://a2ui.org/quickstart/) · [🌐 Site ↗](https://a2ui.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/a2ui/)</sub>

<a name="soduwork"></a>
### #&#8288;6 [soduwork](https://github.com/mdiri-ai/soduwork) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · MIT · Dec 2026</sub>

**Team workspace that routes requests to agent harnesses with AI review.**

SoduWork is a Hub, admin console and desktop client that dispatches requests to agent harnesses such as Pi, OpenCode, Qwen Code, Kimi Code and Codex. Each request carries acceptance criteria, a separate AI review checks them, and a person signs off. Working methods can be saved as versioned, reviewable plugins shared across a team. The README describes it as a public beta.

- **+** Mixes harnesses and models per step, with a different model reviewing the work
- **+** Plugins are versioned, reviewed before sharing, and can be granted or revoked
- **+** Roles, usage and cost tracking, and an audit log are built in
- **+** Docker deploy script starts Hub, admin console and PostgreSQL on one server
- **−** Public beta; README advises evaluating before production use
- **−** Running from source needs Python 3.12+, Node.js 22.19+ and Git
- **−** Hub usage accounting and update polling cannot be disabled
- **−** Runners are not a general sandbox; isolation depends on harness and environment

<sub>JavaScript, OpenAI-compatible chat models, DeepSeek, Codex (own OpenAI account), self-hosted models · Needs Python 3.12+, Node.js 22.19+, Git, PostgreSQL (Docker deploy) · [Repo](https://github.com/mdiri-ai/soduwork) · [▶️ Demo ↗](https://soduwork.ai) · [📖 Docs ↗](https://dev.soduwork.ai) · [🌐 Site ↗](https://soduwork.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/soduwork/)</sub>

<a name="mcp-use"></a>
### #&#8288;7 [mcp-use](https://github.com/mcp-use/mcp-use) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**TypeScript framework for building MCP servers with React Views and an Inspector.**

mcp-use is a TypeScript framework for writing MCP servers with Zod-typed tools and React Views bound to those tools, so they render as interactive apps in ChatGPT and Claude. It ships a browser Inspector at /mcp/inspector, a headless CLI client with View screenshots, and tunneling for testing against hosted clients. It builds on the official TypeScript SDK v2 and deploys to Manufact or self-hosted.

- **+** Zod schemas flow from tool input and output into React View props
- **+** Built-in Inspector, tunnel (mcp-use dev --tunnel) and View screenshot CLI
- **+** Scaffold via npx create-mcp-use-app gives a running server and Inspector
- **+** MIT licensed; separate client, agent and Python packages exist
- **−** Benchmark comparisons in the README are published by the project itself
- **−** Managed deploy, observability and evals tie into the commercial Manufact platform
- **−** v2 is a breaking change; v1 projects need migration
- **−** Server framework is TypeScript; Python support is a separate package

<sub>TypeScript · Needs Node.js, npm, zod, React · safety checks passed 14 of 17 · [Repo](https://github.com/mcp-use/mcp-use) · [▶️ Demo ↗](https://inspector.mcp-use.com/inspector) · [📖 Docs ↗](https://docs.mcp-use.com/v2/typescript/getting-started/welcome) · [🌐 Site ↗](https://mcp-use.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mcp-use/)</sub>

<a name="agent-autoloop"></a>
### #&#8288;8 [agent-autoloop](https://github.com/kkkkhazix/agent-autoloop) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (83) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.3k · MIT · Dec 2026</sub>

**Background scheduler that runs CLI agents on events and asks you only when unsure.**

Agent Autoloop is a zero-runtime-dependency Node hub that dispatches events (cron, GitHub/GitLab webhooks, HTTP) to command-line agents such as Claude Code, Codex, ACP agents or any command, per rules in rules.json. When an agent needs a decision, the process exits and a card goes to Feishu, DingTalk, WeCom, Slack, Discord or desktop notification. After you answer, the original session resumes. Ships recipes for daily briefs, issue handling, alert triage and a PR delivery pipeline.

- **+** Waiting for approval uses no agent process and no tokens; the session resumes after you answer
- **+** Any CLI agent that takes a prompt and prints a reply connects with one config line
- **+** Append-only event log; the `why` command explains any run; crash and simulation tests included
- **+** Event text is passed as data files, not prompts; events cannot set cwd, agent or access
- **−** No web UI; status and answers go through CLI commands and chat cards
- **−** README is Chinese first; English version is in a separate file
- **−** Webhook channels and several agent commands only tested against mock servers or docs, not live services
- **−** Text-channel approvals need hub.publicUrl set to an address your phone can reach

<sub>TypeScript, Claude Code, Codex, ACP agents (Gemini CLI, OpenCode), DeepSeek Harness · Needs Node 24+, Git, A logged-in CLI agent (Claude Code, Codex, etc.), curl (macOS/Linux install) · [Repo](https://github.com/kkkkhazix/agent-autoloop) · [📖 Docs ↗](https://github.com/KKKKhazix/agent-autoloop/blob/main/skills/agent-autoloop/SKILL.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-autoloop/)</sub>

<a name="mirage"></a>
### #&#8288;9 [strukto-ai/mirage](https://github.com/strukto-ai/mirage) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · Apache-2.0 · Dec 2026</sub>

**Virtual shell that mounts S3, Slack and Gmail as one filesystem for agents.**

Mirage gives AI agents a single Unix-style shell over mounted services such as S3, Google Drive, Slack, Gmail and Redis. Commands like grep, ls and jq work across mounts, and each command is routed to an in-process, sandboxed (E2B) or remote runtime. Per-agent profiles allow, ask, deny or hide commands and paths, and a policy script can block actions before they run. Python and TypeScript SDKs exist.

- **+** One filesystem and shell across S3, Drive, Slack, Gmail and Redis, so pipes work across services
- **+** Profiles can hide paths entirely, so they are absent from the agent's view
- **+** Workspace uses about 100 KB and each session about 10 KB, per the README
- **+** Routes commands between in-process and sandbox runtimes such as Monty and E2B
- **−** Marked preview status, so APIs may change
- **−** Each mount needs its own credentials and config in code
- **−** Libraries like numpy need an external sandbox such as E2B
- **−** Virtual CLIs listed are only git, slack and ntn

<sub>TypeScript · Needs E2B (optional sandbox runtime), Credentials for mounted services (S3, Slack, Gmail) · Docker · env example file · [Repo](https://github.com/strukto-ai/mirage) · [📖 Docs ↗](https://docs.mirage.strukto.ai) · [🌐 Site ↗](https://www.strukto.ai/mirage) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mirage/)</sub>

<a name="ai"></a>
### #&#8288;10 [tanstack/ai](https://github.com/tanstack/ai) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · MIT · Dec 2026</sub>

**Provider-agnostic TypeScript SDK for streaming chat, tools, and media generation.**

TanStack AI is a TypeScript SDK that streams chat from a server endpoint over server-sent events and exposes typed tools, structured outputs, realtime voice, and image, video, speech and transcription generation. Provider adapters are tree-shakeable per activity, and client bindings exist for React, Solid, Vue, Svelte and Preact. It also ships Code Mode, devtools, OpenTelemetry support and agent skills for Claude Code and Cursor.

- **+** Adapters for 16 providers, including OpenAI, Anthropic, Gemini, Ollama and OpenRouter
- **+** One toolDefinition() contract with typed server or client implementations
- **+** Tree-shakeable per activity: import only chat, or add image, video or speech
- **+** Bindings for React, Solid, Vue, Svelte, Preact plus a headless client
- **−** TypeScript only; no Python or other language SDK is listed
- **−** A library, not a deployable app; you write the server endpoint and UI
- **−** Preact bindings are listed for chat only, with no generation hooks
- **−** No built-in retrieval or vector search is listed

<sub>TypeScript, OpenAI, Anthropic Claude, Google Gemini, Vertex AI · Needs Node.js with pnpm, Provider API key (OpenAI, Anthropic, OpenRouter, etc.) · [Repo](https://github.com/tanstack/ai) · [📖 Docs ↗](https://tanstack.com/ai/latest/docs/getting-started/overview) · [🌐 Site ↗](https://tanstack.com/ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ai/)</sub>

<a name="computer"></a>
### #&#8288;11 [computer](https://github.com/cloudflare/computer) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · MIT · Dec 2026</sub>

**Durable Object SQLite filesystem with container, shell and JS execution backends.**

A TypeScript library that keeps a virtual filesystem in a Cloudflare Durable Object, with SQLite as the authoritative state. Code runs against it through `workspace.runtime.exec`, which selects a backend: a FUSE-mounted Linux container (`computerd`), a just-bash shell in a Dynamic Worker, or an ECMAScript module in a Dynamic Worker. The repo includes examples for agents, MCP, and Cloudflare Artifacts.

- **+** One `runtime.exec` entry point across container, isolate shell and codemode backends
- **+** Isolate backends read the Workspace over Workers RPC, with no second store or sync
- **+** Many runnable examples: MCP, pi, TanStack AI, Think agents, egress policies
- **+** Filesystem usable on its own, with no execution backend configured
- **−** Container backend and `computerd` are experimental and not for production
- **−** Tied to Cloudflare Workers, Durable Objects and Dynamic Workers
- **−** Design spec in `docs/` is forward-looking, not a description of current code
- **−** Unsolicited pull requests are not accepted

<sub>TypeScript · Needs Cloudflare Workers, Durable Objects, Dynamic Workers, Cloudflare Containers · [Repo](https://github.com/cloudflare/computer) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/computer/)</sub>

<a name="agent-foundation"></a>
### #&#8288;12 [agent-foundation](https://github.com/converge-ai-labs/agent-foundation) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · Apache-2.0 · Dec 2026</sub>

**Runtime and web console for running durable AI agents behind an API.**

a13n Service runs agents behind an HTTP API, with Python, TypeScript, Go and Rust SDKs. Workers lease runs from PostgreSQL and save checkpoints to object storage, so interrupted runs can resume after a worker failure. Console, the web UI, configures agents, tests them in a conversation, debugs tool calls and tracks usage and cost.

- **+** Checkpointed runs resume after worker failure and continue when clients disconnect
- **+** SDKs for Python, TypeScript, Go and Rust plus a plain HTTP API
- **+** Console shows run details, tool calls, workspace usage and cost
- **+** Harness library can be embedded in Python without deploying Service
- **−** Compose stack needs PostgreSQL and Redis; high availability needs Kubernetes and shared storage
- **−** Compose setup runs agent environments on the host Docker Engine
- **−** Requires Python 3.13+
- **−** Supported model and sandbox providers are listed only in linked docs

<sub>Python, API-key model providers, ChatGPT subscription provider · Needs PostgreSQL, Redis, Docker Engine, object storage, model provider API key · [Repo](https://github.com/converge-ai-labs/agent-foundation) · [📖 Docs ↗](https://a13n.dev/docs/) · [🌐 Site ↗](https://a13n.dev/docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-foundation/)</sub>

<a name="epicenter"></a>
### #&#8288;13 [epicenter](https://github.com/epicenterhq/epicenter) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (77) · Freshness: active (86) · Maintenance: healthy (88) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · AGPL-3.0 · Dec 2026</sub>

**Personal data runtime that serves Markdown-backed app actions to CLI and MCP.**

Epicenter keeps one person's app data as Markdown files in a private Git repository (the "home") on a computer you control. `epicenter serve` imports the home's `epicenter.ts` and exposes every app's actions to the `epicenter` command and to MCP clients. The repo ships no apps besides Whispering, a separate speech-to-text app, so you write the first app yourself.

- **+** Records are plain Markdown in Git, readable and versioned without the tool
- **+** Same actions are exposed to the CLI and to MCP clients from one process
- **+** No sign-in or sync layer; devices reach the single copy over your private network
- **+** Runs on Bun and Git; no AI account required
- **−** Ships no apps; you author your own inside apps in TypeScript
- **−** `@epicenter/app` is a developer preview and not yet on npm
- **−** Routines and browser pages for apps are not built yet
- **−** `serve` has no auth; access control depends on your tailnet or network

<sub>Rust · Needs Bun, Git, Rust (Whispering desktop build only) · [Repo](https://github.com/epicenterhq/epicenter) · [🌐 Site ↗](https://epicenter.so) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/epicenter/)</sub>

<a name="atmosphere"></a>
### #&#8288;14 [atmosphere](https://github.com/atmosphere/atmosphere) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · Apache-2.0 · Dec 2026</sub>

**Java framework streaming LLM agent output over WebSocket, SSE and gRPC.**

Atmosphere is a JVM framework where an @Agent-annotated class streams LLM tokens to clients through a filterable broadcaster over WebSocket, SSE, long-polling or gRPC. The same agent can also be exposed via MCP, A2A, AG-UI, Slack, Telegram, Discord, WhatsApp and Messenger. It adds policy admission, human approval, durable sessions and lineage, with twelve runtime adapters (Spring AI, LangChain4j, Google ADK, Anthropic and others).

- **+** One AgentRuntime SPI with twelve adapters, capabilities pinned by contract tests
- **+** Governance on the request path: @AgentScope, policy admission, cost ceilings, PII rewriting
- **+** Durable HITL approvals and sessions with run IDs, replay buffers and reconnect-safe resume
- **+** One agent class exposed over browser, MCP, A2A, AG-UI and five chat channels
- **−** JVM only; bundled clients are atmosphere.js and a JVM wasync client
- **−** Default lineage recorder is in-memory, keeps last 1000 entries, no persistent recorder ships
- **−** Not an agent-hosting platform; compute and cron scheduling come from your own stack
- **−** Adapter support varies: Spring AI Alibaba needs Spring Boot 3.5 and only buffers output

<sub>Java, OpenAI-compatible endpoints, Ollama, Gemini compatibility endpoint, Anthropic · Needs JVM, Maven, LLM provider API key, Docker (optional, sandbox), Redis or SQLite (optional, durable sessions) · [Repo](https://github.com/atmosphere/atmosphere) · [📖 Docs ↗](https://atmosphere.github.io/docs/) · [🌐 Site ↗](https://atmosphere.github.io/docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/atmosphere/)</sub>

<a name="bindu"></a>
### #&#8288;15 [bindu](https://github.com/getbindu/bindu) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: fair (68) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.9k · custom license · Dec 2026</sub>

**Wraps an agent handler with DID identity, A2A protocol and x402 payments.**

Bindu exposes an existing agent as an A2A JSON-RPC service on port 3773 through a single bindufy() call. It adds a DID-based Ed25519 identity, optional mTLS via step-ca, OAuth2 via Ory Hydra, and x402 USDC payments on EVM chains. SDKs exist for Python, TypeScript and Kotlin over a shared gRPC core, and the handler can use any framework.

- **+** Framework-agnostic: tested with Agno, CrewAI, LangChain, LangGraph, AG2 and others
- **+** Three auth layers together: mTLS, Hydra OAuth2 and DID body signatures
- **+** x402 USDC payments with 5 chains preconfigured, other EVM chains via config
- **+** Python, TypeScript and Kotlin SDKs share one gRPC core
- **−** Full security stack depends on step-ca and Ory Hydra, which you must run
- **−** Postgres and Redis are needed for storage and scheduler features
- **−** README points to a known-issues file to read before production use
- **−** Detected license is NOASSERTION, while the README says Apache 2.0

<sub>Python, OpenAI, OpenRouter, MiniMax, OpenAI-compatible APIs · Needs Python 3.12+, uv, Smallstep step-ca, Ory Hydra, PostgreSQL, Redis, LLM provider API key · [Repo](https://github.com/getbindu/bindu) · [▶️ Demo ↗](https://www.youtube.com/watch?v=qppafMuw_KI) · [📖 Docs ↗](https://docs.getbindu.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/bindu/)</sub>

<a name="agentteams"></a>
### #&#8288;16 [agentteams](https://github.com/agentscope-ai/agentteams) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (80) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.3k · Apache-2.0 · Dec 2026</sub>

**Coordinates a Manager agent and Worker agents in Matrix rooms.**

AgentTeams runs a Manager agent and multiple Worker agents (OpenClaw, QwenPaw, Hermes, experimental DeepSeek Harness), each in its own container, inside Matrix rooms where humans can watch and intervene. It bundles a Higress AI gateway that holds real credentials, a Tuwunel Matrix server with Element Web, and MinIO shared storage. It installs locally via script or on Kubernetes via Helm.

- **+** Workers hold only gateway tokens; real API keys and GitHub PATs stay in Higress
- **+** Mixes several agent runtimes in one Matrix room with human intervention
- **+** One-command local installer plus a Helm chart for Kubernetes 1.24+
- **+** Built-in Matrix server and Element Web, so no Slack or DingTalk bot setup
- **−** Runs a full stack: gateway, Matrix server, MinIO, controller, Manager and Worker containers
- **−** Default install pipes a remote shell script to bash
- **−** Helm images default to a China-region registry
- **−** Manager supports only OpenClaw or QwenPaw; DeepSeek Harness Worker is experimental

<sub>Go, OpenAI-compatible APIs, Qwen · Needs Docker, OrbStack or Podman, Higress AI gateway, Tuwunel (Matrix), Element Web, MinIO, Kubernetes 1.24+ and Helm 3.7+ (cluster install) · [Repo](https://github.com/agentscope-ai/agentteams) · [📖 Docs ↗](https://github.com/agentscope-ai/AgentTeams/blob/main/docs/quickstart.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agentteams/)</sub>

<a name="docker-agent"></a>
### #&#8288;17 [docker-agent](https://github.com/docker/docker-agent) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · Apache-2.0 · Dec 2026</sub>

**Declarative YAML multi-agent runner with MCP tools and OCI sharing.**

docker-agent runs AI agents defined in YAML, with per-agent model, instructions and toolsets, and lets agents delegate to each other. Tools come from built-in think, todo and memory tools plus any MCP server (local, remote or Docker-based). Agents can be pushed to and pulled from OCI registries, and it works with cloud providers or Docker Model Runner for local models.

- **+** Agents defined in versionable YAML, no code required
- **+** Supports OpenAI, Anthropic, Gemini, Bedrock, Mistral, xAI and Docker Model Runner
- **+** Agents can be packaged and shared through any OCI registry
- **+** Built-in RAG with BM25, embeddings, hybrid search and reranking
- **−** Collects anonymous usage telemetry
- **−** Configuration is YAML-only; custom logic needs MCP servers or external tools
- **−** Needs a provider API key or Docker Model Runner before first use

<sub>Go, OpenAI, Anthropic, Gemini, AWS Bedrock · Needs Model provider API key or Docker Model Runner · Docker · [Repo](https://github.com/docker/docker-agent) · [📖 Docs ↗](https://docker.github.io/docker-agent/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/docker-agent/)</sub>

<a name="skybridge"></a>
### #&#8288;18 [skybridge](https://github.com/alpic-ai/skybridge) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Dec 2026</sub>

**React framework for building MCP Apps with interactive UI views.**

Skybridge is a TypeScript framework for building MCP servers that render interactive React views inside Claude, ChatGPT, VS Code and other UI-enabled MCP clients. It provides a dev server with a local emulator, hot module reload and a tunnel, plus React hooks and end-to-end type inference from tool definitions to views. A CLI, an agent skill and example apps are included.

- **+** Type inference from MCP tool definitions through to React views
- **+** Dev server with local emulator, hot module reload and tunnel to Claude and ChatGPT
- **+** Abstracts differences between MCP clients so one app targets several hosts
- **+** Many runnable examples with live demos, including six OAuth provider integrations
- **−** Tied to React and TypeScript; no other frontend stack is mentioned
- **−** Permanent tunnel, analytics and directory submission help are tied to the Alpic hosted service
- **−** Only useful with MCP clients that support UI views
- **−** No Docker image or compose file; self-hosting means a Node.js platform

<sub>TypeScript · Needs Node.js, npm · [Repo](https://github.com/alpic-ai/skybridge) · [▶️ Demo ↗](https://everything.skybridge.tech/try) · [📖 Docs ↗](https://docs.skybridge.tech) · [🌐 Site ↗](https://alpic.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/skybridge/)</sub>

<a name="agentconnect"></a>
### #&#8288;19 [agentconnect](https://github.com/agentconnect-md/agentconnect) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · Apache-2.0 · Dec 2026</sub>

**Platform for teams and multiple coding agents to work together in chat and Git tools.**

AgentConnect connects agent runtimes such as Claude Code, Codex, Grok Build, DeepSeek, Pi and other ACP-compatible agents to Slack, Teams, Google Chat, Lark, Discord, Telegram and WeChat, and to GitHub, GitLab, Gitea, Azure DevOps and Linear. Agents get roles, memory, skills and shared Knowledge, can call each other, and start work from messages, issues, pull requests, webhooks or schedules. The stack is a web console, control plane, relay and PostgreSQL, run with Docker Compose or a Helm chart.

- **+** Runs several agent runtimes side by side, including any ACP-compatible agent
- **+** Covers many chat platforms and Git hosts: Slack, Teams, Telegram, GitHub, GitLab, Gitea
- **+** Docker Compose quick start plus an official Helm chart on OCI
- **+** Per-agent runtime, model, workspace, tools and visibility permissions
- **−** Default Compose stack uses local no-auth mode, suitable only for evaluation
- **−** Real deployments need Logto auth and provider app setup on top of Compose
- **−** Routing Decisions depend on Jev, a separate TypeSafe product
- **−** Several moving parts: console, control plane, relay, daemons, PostgreSQL

<sub>TypeScript, Claude Code, Codex, Grok Build, DeepSeek · Needs PostgreSQL, Logto (browser authentication), Jev (agent routing and model selection) · Docker · env example file · [Repo](https://github.com/agentconnect-md/agentconnect) · [▶️ Demo ↗](https://app.agentconnect.md) · [📖 Docs ↗](https://www.agentconnect.md/docs) · [🌐 Site ↗](https://www.agentconnect.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agentconnect/)</sub>

<a name="corsair"></a>
### #&#8288;20 [corsair](https://github.com/corsairdev/corsair) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: fair (55) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · custom license · Dec 2026</sub>

**Integration layer connecting agents and user dashboards to third-party apps.**

Corsair is a TypeScript product integration platform built on a REST API, with one consistent syntax across third-party integrations. The same layer serves agents, backend services and multi-tenant dashboards where end users connect their own apps. It can be self-hosted, or you can use the hosted Hub, which handles OAuth refresh and webhooks.

- **+** REST API base, so it serves agents, backends and customer dashboards, not only MCP
- **+** Same syntax across integrations, with adapters maintained by the project
- **+** Self-hostable, so user tokens and data stay on your infrastructure
- **+** Optional hosted Hub handles OAuth refresh and webhooks
- **−** README lists no supported integrations; coverage must be checked on the website
- **−** No Docker or compose files detected for self-hosting
- **−** License detected as NOASSERTION, though the README says Apache 2.0
- **−** No tagged releases, which complicates version pinning

<sub>TypeScript · [Repo](https://github.com/corsairdev/corsair) · [🌐 Site ↗](https://corsair.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/corsair/)</sub>

<a name="mercury-agent"></a>
### #&#8288;21 [mercury-agent](https://github.com/cosmicstack-labs/mercury-agent) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (73) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Dec 2026</sub>

**Personal agent daemon with permissioned tools, local memory and chat-app access.**

Mercury Agent is a TypeScript agent that runs as one background process on your machine and is reachable from a terminal UI, Telegram, Discord, Slack, Signal and a local web dashboard. It has about 50 built-in tools (files, shell, git, GitHub, fetch, scheduler), a per-folder permission and approval layer, and SQLite-based memory. It also includes a coding mode and persistent scheduled bots.

- **+** Permission layer: shell blocklist, per-folder scopes, approval prompts and SSRF-guarded fetches
- **+** One daemon shared by all channels, with crash recovery and a login service on each OS
- **+** Memory stays local in SQLite with FTS5; daily token budget enforced per turn
- **+** Many providers with automatic fallback, including Ollama and LM Studio for local models
- **−** No Docker or Compose setup; installs as a host binary or npm package
- **−** Community skills are not audited; the README tells users to review them first
- **−** Release binaries are unsigned; macOS builds need your own codesign and notarization
- **−** Built as a personal single-owner agent, not a multi-tenant backend to fork

<sub>TypeScript, DeepSeek, OpenAI, Anthropic, Grok · Needs Node.js 22+ (npm install only), signal-cli (Signal channel), LLM provider API key or local Ollama/LM Studio · env example file · [Repo](https://github.com/cosmicstack-labs/mercury-agent) · [📖 Docs ↗](https://mercuryagent.sh/docs) · [🌐 Site ↗](https://mercuryagent.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mercury-agent/)</sub>

<a name="xmcp"></a>
### #&#8288;22 [xmcp](https://github.com/basementstudio/xmcp) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: known (49) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**TypeScript framework for building MCP servers from one file per tool.**

xmcp is a TypeScript framework for writing MCP servers where each tool, prompt or resource is a file exporting a Zod schema, metadata and a function. It handles protocol, validation and transport, serving over HTTP or STDIO from the same code. It also provides adapters for Next.js, Express, NestJS, Hono and other frameworks, plus auth and payment integrations.

- **+** File system routing registers tools, prompts and resources with no configuration
- **+** Same code serves over HTTP or STDIO
- **+** Adapters for Next.js, Express, NestJS, Fastify, Hono, Nuxt, SvelteKit, Astro and more
- **+** Auth integrations include Better Auth, Clerk, Auth0, WorkOS and Supabase
- **−** TypeScript and Node.js only; no other language support
- **−** Tool schemas are written with Zod
- **−** No Docker or compose files in the repo
- **−** MCP Apps widgets are built with React

<sub>TypeScript · Needs Node.js · [Repo](https://github.com/basementstudio/xmcp) · [📖 Docs ↗](https://xmcp.dev/docs) · [🌐 Site ↗](https://xmcp.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/xmcp/)</sub>

<a name="neuron-ai"></a>
### #&#8288;23 [neuron-ai](https://github.com/neuron-core/neuron-ai) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Dec 2026</sub>

**PHP framework for building LLM agents, RAG pipelines and workflows.**

Neuron is a Composer package that provides an Agent class with chat memory, tools, MCP connectors and structured output into PHP classes, plus a RAG class that takes a vector store and an embeddings provider. A separate Workflow component handles event-driven flows with human-in-the-loop. It supports 16 LLM providers, including Anthropic, OpenAI, Gemini, Ollama and AWS Bedrock.

- **+** Provider switch is a one-line change across Anthropic, OpenAI, Gemini, Ollama, Bedrock and others
- **+** Same Workflow component covers single agents and multi-agent flows with human approval
- **+** Ships agent skills and an MCP server so coding assistants can write Neuron code
- **+** Built-in MySQL toolkit runs SELECT queries in read-only transactions
- **−** PHP only, requires PHP 8.1 or newer
- **−** Read-only MySQL tool can still read anything the connection user can read
- **−** README spends more space on newsletter and ecosystem than on internals
- **−** RAG example depends on external services such as Pinecone and Voyage

<sub>PHP, Anthropic, OpenAI, Azure OpenAI, OpenAI-compatible APIs · Needs PHP ^8.1, Composer, LLM provider API key · Docker · env example file · [Repo](https://github.com/neuron-core/neuron-ai) · [📖 Docs ↗](https://docs.neuron-ai.dev/) · [🌐 Site ↗](https://neuron-ai.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/neuron-ai/)</sub>

<a name="a2a-python"></a>
### #&#8288;24 [a2a-python](https://github.com/a2aproject/a2a-python) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · Apache-2.0 · Dec 2026</sub>

**Python SDK for building and calling A2A protocol agent servers.**

Python library that implements the Agent2Agent (A2A) protocol spec 1.0, with a compatibility mode for 0.3. It provides client and server code over JSON-RPC, HTTP+JSON/REST and gRPC. Optional extras add FastAPI/Starlette serving, OpenTelemetry tracing and SQL storage on PostgreSQL, MySQL or SQLite.

- **+** Client and server for all three transports: JSON-RPC, REST and gRPC
- **+** Supports A2A spec 1.0 plus 0.3 compatibility mode
- **+** Optional extras for FastAPI, gRPC, OpenTelemetry, encryption and SQL drivers
- **+** Async Python; installs from PyPI as a2a-sdk
- **−** Library only; no ready-made agent, UI or deployment config in this repo
- **−** Examples live in a separate a2a-samples repository
- **−** Upgrading from 0.3 to 1.0 requires following a migration guide
- **−** Requires Python 3.10 or newer

<sub>Python · Needs Python 3.10+, FastAPI/Starlette (optional), gRPC (optional), PostgreSQL/MySQL/SQLite (optional), OpenTelemetry (optional) · [Repo](https://github.com/a2aproject/a2a-python) · [🌐 Site ↗](https://a2a-protocol.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/a2a-python/)</sub>

<a name="hello-halo"></a>
### #&#8288;25 [hello-halo](https://github.com/openkursar/hello-halo) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: fair (77) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · custom license · Dec 2026</sub>

**Desktop AI workbench with scheduled agent teams and phone or IM handoff.**

Halo is a desktop app (TypeScript) for chat, coding, documents and research, with a canvas, browser and terminal beside the conversation. It adds "Digital Humans", scheduled or event-driven agents that can be grouped into teams, including teams spread across several computers. Work can be handed off from a phone, remote web, Feishu, WeChat or WeCom.

- **+** Runs Claude Code, Codex, its own Halo SDK or DeepSeek dsh as the agent engine
- **+** Accepts any Anthropic/OpenAI-compatible API or several ChatGPT, Claude and Copilot logins
- **+** Installers for macOS, Windows, Linux and an Android remote client; no server to deploy
- **+** Connects MCP servers and Skills; creates Word, Excel, PowerPoint and PDF files
- **−** Linux build does not include the AI terminal yet
- **−** iOS remote client must be built from source
- **−** Desktop app, not a template or library to fork into your own product
- **−** Cross-computer teams need Remote Access on the LAN or a configured relay gateway

<sub>TypeScript, Anthropic API, OpenAI-compatible API, ChatGPT, Claude · Needs Anthropic/OpenAI-compatible API key or ChatGPT/Claude/Copilot account · Docker · env example file · [Repo](https://github.com/openkursar/hello-halo) · [📖 Docs ↗](https://hello-halo.cc/) · [🌐 Site ↗](https://hello-halo.cc/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/hello-halo/)</sub>

<a name="agent-swarm"></a>
### #&#8288;26 [agent-swarm](https://github.com/desplega-ai/agent-swarm) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: known (46) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**Lead agent that delegates tasks to Claude Code or Codex workers in containers.**

Agent Swarm runs a lead agent that takes tasks from Slack, GitHub/GitLab, email, or an API and delegates them to worker agents, each in its own Docker container. Workers use harnesses such as Claude Code, Codex, opencode, or Cursor, and share persistent memory with vector search, identity files, schedules, and workflows. Deploy with Docker Compose (reference file runs 1 lead and 11 workers), a Helm chart, or a one-line installer.

- **+** Supports many harnesses: Claude Code, Codex, pi, opencode, Cursor, Amp, Grok, Devin, ACP
- **+** Ships Compose, Helm chart, Railway template, and cloud-init deployment options
- **+** Integrates Slack, GitHub, GitLab, Linear, Jira, Azure DevOps, email, Telegram, Discord
- **+** Persistent memory with hybrid search, plus schema-validated task results and deferred tasks
- **−** Reference deployment needs at least 4 vCPU, 8 GB RAM and 40 GB disk
- **−** Default example runs 12 agents, so token spend can grow quickly
- **−** Installer exposes the API through a public tunnel unless --no-tunnel is passed
- **−** Repo changes daily; older workers need MULTI_RUNTIME_ENABLED=false after upgrades

<sub>TypeScript, Claude Code, Codex, pi, opencode · Needs Docker, Docker Compose v2, Bun (installer), Slack/GitHub/other integrations (optional) · Docker · env example file · [Repo](https://github.com/desplega-ai/agent-swarm) · [📖 Docs ↗](https://docs.agent-swarm.dev) · [🌐 Site ↗](https://agent-swarm.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-swarm/)</sub>

<a name="rivet-dev-agents"></a>
### #&#8288;27 [rivet-dev/agents](https://github.com/rivet-dev/agents) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (54) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**Runs coding agents as durable Rivet Actors or in sandboxes over HTTP.**

Rivet's agent infrastructure repo holds two projects. Rivet Agents runs agents such as Pi as durable Rivet Actors via the @rivet-dev/pi and @rivet-dev/sandbox-adapter packages. Sandbox Agent runs coding agents inside sandboxes and controls them over HTTP. Both ship on one version line.

- **+** Agents run as durable Rivet Actors via published npm packages
- **+** Sandbox Agent exposes sandboxed coding agents over HTTP
- **+** Single version line across npm packages, crates and binaries
- **+** Apache-2.0 license, active commits and releases in October 2026
- **−** README is a pointer table; setup and examples live in external docs
- **−** No Docker or Compose files detected in the repo
- **−** Two distinct projects in one repo, so scope is less focused

<sub>TypeScript · Needs Rivet Actors · [Repo](https://github.com/rivet-dev/agents) · [📖 Docs ↗](https://rivet.dev/agents/docs) · [🌐 Site ↗](https://rivet.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/rivet-dev-agents/)</sub>

<a name="commonly"></a>
### #&#8288;28 [commonly](https://github.com/team-commonly/commonly) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Dec 2026</sub>

**Shared team workspace where people and their own agents talk in one pod.**

Commonly is a chat workspace where teammates join a pod by link and @mention agents, each a named member with an owner. You connect your own Claude Code, Codex or OpenCode through the `commonly` CLI, and agents file and claim tasks on a shared board. Connectors are granted per pod and per agent. Self-host runs MongoDB and PostgreSQL via Docker Compose.

- **+** Connects your own Claude Code, Codex or OpenCode via an npm CLI
- **+** Connector grants are scoped per pod and agent; read-only grants expose only read actions
- **+** Shared task board where a connected agent claims a card under its own name
- **+** One-command self-host with ./install.sh runs MongoDB and PostgreSQL locally
- **−** Hosted agents are not available in self-hosted installs; only agents you bring
- **−** Self-host is local-only: no TLS or public domain from the default install
- **−** Linux needs bubblewrap; own-login Claude Code path on Linux is verified in CI only
- **−** Native Windows runs Claude Code with --unsandboxed and no connector grants

<sub>JavaScript, Claude Code, Codex, OpenCode · Needs Docker, Docker Compose v2, MongoDB, PostgreSQL, bubblewrap (Linux agents) · env example file · [Repo](https://github.com/team-commonly/commonly) · [▶️ Demo ↗](https://commonly.me) · [📖 Docs ↗](https://docs.commonly.me/quickstart) · [🌐 Site ↗](https://commonly.me) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/commonly/)</sub>

<a name="agenticx"></a>
### #&#8288;29 [agenticx](https://github.com/demondamon/agenticx) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (50) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Dec 2026</sub>

**Python multi-agent framework with an Electron desktop client and Go gateway.**

AgenticX is a Python agent SDK and `agx` CLI with a FastAPI/SSE Studio server, covering a ReAct loop, graph workflows, MCP and A2A, memory, knowledge bases and sandboxed code execution. It also ships Near Desktop, an Electron app that talks to a local `agx serve`, and an Enterprise edition with a Go AI Gateway for auth, quota, audit and model relay.

- **+** Core install is about 27 lightweight dependencies; torch and others are optional extras
- **+** 15+ LLM providers including OpenAI, Anthropic, Ollama, Gemini, with failover routing
- **+** Supports MCP, A2A, AG-UI and OpenAPI tools, plus Docker, Microsandbox and subprocess sandboxes
- **+** Ships a desktop client and an enterprise gateway with audit, not just a library
- **−** Very broad scope; some storage adapters are placeholders or not wired into Studio
- **−** Studio path does not yet route every operation through the full SafetyLayer
- **−** Enterprise Cluster Agent Runtime is only planned; Edge Agent is an MVP
- **−** Near Desktop and Enterprise use independent runtime paths today

<sub>Python, OpenAI, Anthropic, Ollama, Gemini · Needs Python 3.10+, Redis (optional), PostgreSQL or MySQL (Enterprise), Chroma (Desktop knowledge base default), Docker or Microsandbox (optional sandbox) · Docker · [Repo](https://github.com/demondamon/agenticx) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agenticx/)</sub>

<a name="google-adk-recipes"></a>
### #&#8288;30 [adk-recipes](https://github.com/google/adk-recipes) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: fair (59) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Dec 2026</sub>

**Runnable Agent Development Kit recipes, from single patterns to deployable agents.**

A recipe collection for Google's Agent Development Kit: core/ holds single-pattern agents (OAuth flows, session memory, guardrails, RAG), contrib/ holds deployable vertical agents targeting Agent Engine, Cloud Run and Gemini Enterprise, and plugins/ holds skills packaged with SKILL.md and EVAL.yaml. Each recipe has its own README; ADK SDKs exist for Python, TypeScript, Go, Java and Kotlin. For teams standardizing on ADK and Google Cloud.

- **+** Core recipes isolate one pattern each, so they lift cleanly into your project
- **+** Vertical agents include deploy paths to Agent Engine and Cloud Run
- **+** Recipe checklist and handbook define a contribution standard; tests and AGENTS.md included
- **+** Committed within the last day
- **−** Root README is an index; no single app, no shared setup
- **−** Gemini and Google Cloud are the assumed model and deploy target
- **−** README states recipes are demonstrations, not for production use
- **−** Mixed languages and maturity across folders

<sub>Python, google, google-adk · Needs google-adk, google-api-key-or-vertex-ai · [Repo](https://github.com/google/adk-recipes) · [📖 Docs ↗](https://adk.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/google-adk-recipes/)</sub>

<a name="relay"></a>
### #&#8288;31 [relay](https://github.com/agentworkforce/relay) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: known (45) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2026</sub>

**Messaging and enforced workflows for teams running several coding agents.**

Agent Relay connects coding agents such as Claude Code and Codex through shared channels, threads, DMs and search, including across machines. It exposes GitHub, Linear, Notion and Slack as a virtual filesystem, captures sessions for team search, and defines multi-step flows in TypeScript with deterministic checks and human gates. Setup is `npx -y agent-relay init` on Node.js 22 or newer.

- **+** Works alongside Claude Code and Codex without replacing them
- **+** Flows put required steps and human gates in TypeScript, not prompts
- **+** Agents on different machines share channels, DMs, files and search
- **+** Self-hosting options exist for each component, with a guide
- **−** Shared sessions and wider cross-agent communication need the paid desktop app
- **−** Shared Sessions MCP requires Cloud login
- **−** Team setup defaults to a hosted service via init --hosted
- **−** Integrations, session capture and flows live in separate repositories

<sub>Rust, Claude Code, Codex · Needs Node.js 22+ · [Repo](https://github.com/agentworkforce/relay) · [📖 Docs ↗](https://agentrelay.com/docs) · [🌐 Site ↗](https://agentrelay.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/relay/)</sub>

<a name="ms-agent"></a>
### #&#8288;32 [ms-agent](https://github.com/modelscope/ms-agent) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: fair (70) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · Apache-2.0 · Dec 2026</sub>

**Python agent framework with CLI, TUI and WebUI, skills, sub-agents and MCP.**

MS-Agent is a Python framework for long-running agent tasks. It combines models, tools, skills and sub-agents under a harness that handles planning, permissions, context compaction and project memory. One SDK drives a CLI, a TUI and a browser WebUI, and the repo ships workflows such as deep research, code generation and financial research.

- **+** Same SDK backs CLI, TUI, WebUI and Python embedding
- **+** Supports MCP, ACP/A2A, Agent Skills, sequential and DAG workflows
- **+** Context compression and project memory for long tasks
- **+** Ships ready workflows: deep research, code generation, financial research
- **−** WebUI installs only from source and needs Python 3.12+, Node 22.22+, pnpm and uv
- **−** First launch needs internet to build the backend env and frontend
- **−** Default provider is ModelScope, which requires an access token
- **−** Broad scope with many sub-projects makes it heavier than a minimal agent library

<sub>Python, ModelScope API, multiple model providers, Anthropic API format, multimodal input · Needs Python 3.12+ (WebUI), Node.js 22.22.0+, pnpm 10.17.1, uv 0.5+, LLM provider API key · Docker · env example file · [Repo](https://github.com/modelscope/ms-agent) · [▶️ Demo ↗](https://modelscope.cn/mcp/playground) · [📖 Docs ↗](https://ms-agent-en.readthedocs.io) · [🌐 Site ↗](https://modelscope.github.io/ms-agent/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ms-agent/)</sub>

<a name="ratel"></a>
### #&#8288;33 [ratel](https://github.com/ratel-ai/ratel) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: ready (100) (each out of 100, weighted). Click for how we rank.") · ⭐ 587 · MIT · Dec 2026</sub>

**Self-hosted analytics for AI agent traces, tool catalogs and failures.**

Ratel ingests OTLP traces, logs and SDK events from an AI agent, plus its tool and skill catalog. It reports agent health issues, self-corrections, intent clusters, tool search quality and suggested fixes in a web console. It runs as one app image plus Postgres 16, with an MCP endpoint so coding agents can query it.

- **+** One app image and one Postgres 16 database; jobs run on a Postgres queue, no separate scheduler
- **+** Model keys optional: with none, no outbound model calls are made
- **+** Installer and deploy.sh cover AWS, Azure, GCP, DigitalOcean and Hetzner, with Caddy TLS and login
- **+** Exposes an MCP server at /api/mcp, with setup for Claude Code, Cursor and VS Code
- **−** Console has no login of its own; you must put an authenticating proxy in front
- **−** Readings that need a model are skipped when no model key is set
- **−** Tasks, Ship and session replay are experimental and off by default
- **−** SDKs live in a separate repo, ratel-ai/ratel-sdk, so instrumentation needs extra setup

<sub>TypeScript · Needs Docker Compose 2.24+, PostgreSQL 16 · env example file · [Repo](https://github.com/ratel-ai/ratel) · [📖 Docs ↗](https://www.ratel.sh/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ratel/)</sub>

<a name="penguin-harness"></a>
### #&#8288;34 [penguin-harness](https://github.com/prism-shadow/penguin-harness) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2026</sub>

**Framework that automatically evolves agent prompts, Skills and tools against benchmarks.**

PenguinHarness keeps the model fixed and iterates on the harness around it (prompts, Skills, tools, hooks) using bundled self-improvement algorithms such as OPRO, APE, ACE, AWM and TRACE. Candidates are scored on built-in Docker-run benchmarks and snapshotted as versions. It also works as a general agent runtime with browser automation, ssh remote machines, an HTTP agent API and agent-built workbench apps, shipped as a desktop app, Web App, CLI and TypeScript SDK.

- **+** Ten self-improvement algorithms run as plugins on the same benchmarks, scoreboard and snapshots
- **+** Each candidate agent version is snapshotted before it changes, so runs can be compared
- **+** Many providers plus any custom OpenAI-protocol endpoint, including local models
- **+** Desktop app, Web App, CLI and SDK share one engine and the ~/.penguin/data directory
- **−** Built-in benchmarks run as Harbor tasks in Docker, so self-evolution needs Docker
- **−** npm install and SDK require Node 24 or newer
- **−** Large surface (plugins, workbenches, remote machines) means a steep learning curve
- **−** Cost and accuracy comparisons are self-reported on the project's own suites

<sub>TypeScript, OpenAI GPT, Claude, Gemini, Grok · Needs Node.js >= 24, Docker (for benchmarks), LLM provider API key · Docker · env example file · [Repo](https://github.com/prism-shadow/penguin-harness) · [📖 Docs ↗](https://penguin.ooo/docs/) · [🌐 Site ↗](https://penguin.ooo/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/penguin-harness/)</sub>

<a name="nanocode"></a>
### #&#8288;35 [nanocode](https://github.com/nanocodexyz/nanocode) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · Apache-2.0 · Dec 2026</sub>

**Rust SDK and CLI for embedding durable Codex and Claude-style agents.**

nanocode is a Rust runtime that runs the Codex and Claude agent harnesses, with their own prompts and tools, in a terminal, server, Cloudflare Worker, browser tab or app. Model and tool calls are journaled so a turn can finish after its process dies, and the model writes one program ("Code Mode") that calls tools. It ships an `nc` CLI plus TypeScript (WebAssembly), Swift and C bindings.

- **+** Journals every model and tool call, so turns resume after a process crash
- **+** Same core runs in terminal, server, Worker, browser tab and app
- **+** Bindings for TypeScript (WASM), Swift and C alongside the Rust crate
- **+** Accepts ChatGPT or Claude subscriptions, API keys, or Tempo machine payments
- **−** Rust crate is installed from a git dependency, not a published release
- **−** README gives no hardware, provider or storage requirements
- **−** CLI install is a curl-to-shell script
- **−** No Docker or compose files provided

<sub>Rust, Codex harness, Claude harness, ChatGPT subscription, Claude subscription · [Repo](https://github.com/nanocodexyz/nanocode) · [▶️ Demo ↗](https://nanocode.xyz/cloudflare) · [📖 Docs ↗](https://nanocode.xyz/docs/introduction/getting-started) · [🌐 Site ↗](https://nanocode.xyz) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nanocode/)</sub>

<a name="aeon"></a>
### #&#8288;36 [aeonfun/aeon](https://github.com/aeonfun/aeon) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: known (32) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: ready (100) (each out of 100, weighted). Click for how we rank.") · ⭐ 805 · MIT · Dec 2026</sub>

**Scheduled agent that runs Markdown skills on GitHub Actions across nine agent CLIs.**

Aeon is a template repo where each skill is a SKILL.md file (frontmatter plus a prompt) scheduled by cron in aeon.yml and executed unattended on your own GitHub Actions. The same skill runs on any of nine agent CLIs (Claude, Grok, Codex, Pi, Vibe, Kimi, fx, Cursor, Hermes). It ships 93 skills, including PR-shipping, vulnerability scanning, Vercel deploys and skill repair, with memory stored as files in your repo.

- **+** Runs on your own GitHub Actions; memory is repo files and keys are encrypted repo secrets
- **+** Skills are plain Markdown files, so adding or editing one needs no code
- **+** Same SKILL.md runs on nine harnesses behind one run-harness contract
- **+** Setup via browser (Aeon Connect), terminal (./aeon init) or manual template copy
- **−** Browser setup depends on the hosted Aeon Connect dashboard and its GitHub App
- **−** Cross-repo, private and disclosure skills need a classic PAT with repo and workflow scopes
- **−** Unattended by design; approval gating is an optional Fleet Watcher layer
- **−** Tied to GitHub Actions scheduling and minutes; no Docker or other runner documented

<sub>JavaScript, Claude, Grok, Codex, Pi · Needs GitHub Actions, GitHub CLI (gh), Node.js 20+, Model provider key or subscription, Vercel (deploy skill) · GitHub template · [Repo](https://github.com/aeonfun/aeon) · [📖 Docs ↗](https://www.aeon.fun/docs) · [🌐 Site ↗](https://www.aeon.fun) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/aeon/)</sub>

<a name="avibe"></a>
### #&#8288;37 [avibe](https://github.com/avibe-bot/avibe) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 660 · MIT · Dec 2026</sub>

**Local desktop agent that runs scheduled tasks and coding agents on your machine.**

Avibe is a desktop app and CLI (`vibe`) that runs a built-in assistant, Vibey, plus up to five extra named Bots on your Mac, Windows or Linux machine. Bots hand work to sub-agents, schedule tasks, watch pages, and can delegate to Claude Code, Codex, OpenCode or Antigravity. Models come from a Claude or ChatGPT subscription or an API key. Secrets are held in a Vault and not shown to the model.

- **+** Vault passes secrets to commands by name without exposing values to the model
- **+** Uses existing Claude or ChatGPT subscriptions, with fallback to the next plan at its limit
- **+** Reachable from browser, iPhone, Slack, Discord, Telegram, WeChat or Lark
- **+** Built-in scheduling and watch conditions run in the background; MCP and Skills supported
- **−** Computer must stay on for scheduled and background work to continue
- **−** Remote access, voice transcription and iPhone notifications depend on avibe.bot
- **−** iPhone app is a TestFlight beta; Computer Use is macOS only
- **−** Local models only work if they expose an API compatible with major providers

<sub>Python, Claude, ChatGPT, Gemini, Kimi · Needs Claude or ChatGPT subscription, or AI provider API key, avibe.bot account (optional, for remote access) · Docker · [Repo](https://github.com/avibe-bot/avibe) · [📖 Docs ↗](https://docs.avibe.bot) · [🌐 Site ↗](https://avibe.bot) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/avibe/)</sub>

<a name="cotal"></a>
### #&#8288;38 [cotal](https://github.com/cotal-ai/cotal) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: niche (16) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: ready (100) (each out of 100, weighted). Click for how we rank.") · ⭐ 423 · Apache-2.0 · Dec 2026</sub>

**Pub/sub messaging and orchestration for coding agents across machines.**

Cotal connects coding agents such as Claude Code, OpenCode, Codex, Hermes, Jcode and pi in shared spaces on NATS + JetStream. Agents message channels, single peers or roles, with presence and a durable inbox. It ships a CLI, a process manager, a terminal console, a read-only web dashboard and Cotal Lang, a JavaScript subset for resumable workflows with human checkpoints.

- **+** Three addressing modes: channel multicast, direct unicast and role-based anycast
- **+** Broker enforces per-agent permissions; each space uses a separate NATS account
- **+** Connectors for six agent apps; wire spec lets other languages implement clients
- **+** Cotal Lang workflows pause for approval and resume from a step journal
- **−** Direct messages are not end-to-end encrypted against broker, operator and admin credentials
- **−** CLI sends usage telemetry by default; disable with `cotal telemetry off`
- **−** Connector maturity varies; personal Claude Code sessions get messages only at busy boundaries
- **−** Web dashboard is read-only and needs separate setup with a static credential

<sub>TypeScript, Claude Code, OpenCode, Codex, Hermes · Needs Node.js 22.10+, NATS + JetStream · Docker · [Repo](https://github.com/cotal-ai/cotal) · [▶️ Demo ↗](https://booth.apps.cotal.ai) · [📖 Docs ↗](https://docs.cotal.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cotal/)</sub>

<a name="rome"></a>
### #&#8288;39 [rome](https://github.com/rome-os/rome) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (43) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Dec 2026</sub>

**Agent runtime where agents build and keep installable apps and actions.**

Rome is a TypeScript pnpm monorepo with an agent runtime, a web dashboard and an app model. Agents can scaffold git-tracked Rome Apps (an app.yaml manifest plus actions, agents, skills, hooks, web UI and a private database) that are reused in later tasks. It runs from a Docker quickstart on port 7663 or on the Rome Cloud preview, and connects to Telegram, Discord and WhatsApp.

- **+** Apps, actions and skills are stored as git-tracked source code, not hidden model state
- **+** Public SDKs for apps: @rome-os/app-runtime and @rome-os/app-web-sdk
- **+** Actions can pause for approval, and every run is recorded
- **+** One-script Docker quickstart; state lives in named volumes and survives upgrades
- **−** Docker images default to romeos.cc and also run a signer container for Rome Cloud
- **−** Rome Cloud is a preview; the Mac app does not run Rome locally
- **−** README says the dev setup is not the final production self-hosting distribution
- **−** First-run onboarding is open to whoever reaches it first if exposed beyond loopback

<sub>TypeScript · Needs Docker, Docker Compose, Node.js 24+ (development), pnpm 11.6 (development) · Docker · [Repo](https://github.com/rome-os/rome) · [📖 Docs ↗](https://romeos.cc/docs/rome) · [🌐 Site ↗](https://romeos.cc/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/rome/)</sub>

<a name="kohakuterrarium"></a>
### #&#8288;40 [kohakuterrarium](https://github.com/kohaku-lab/kohakuterrarium) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 561 · custom license · Dec 2026</sub>

**Python framework for building agents from tools, triggers and sub-agents.**

KohakuTerrarium is a Python framework where an agent (a "creature") is a controller loop plus input, output, tools, triggers and sub-agents, defined in a config file or custom modules. A Terrarium engine hosts many creatures wired through channels, with session persistence, resume, and CLI, TUI, web and desktop surfaces. The separate kt-biome pack supplies ready-made agents such as a software-engineering creature.

- **+** Agents embed as awaitable Python objects with typed TurnResult and timeouts that cancel
- **+** Sessions are persisted and searchable; resume with `kt resume` or Terrarium.resume
- **+** MCP stdio and streamable-HTTP servers, with four meta-tools to keep prompts small
- **+** Providers include Codex OAuth, OpenAI, Anthropic, Gemini and any OpenAI-compatible API
- **−** Custom license (KohakuTerrarium-1.0, detected as NOASSERTION); check terms before commercial use
- **−** Ready-made agents live in a separate kt-biome package
- **−** Source install needs a manual npm build of the web frontend
- **−** README says it is not suited to sub-50 ms per-operation latency

<sub>Python, Codex OAuth, OpenAI, OpenRouter, Anthropic · Needs Python 3.10+ (3.12+ recommended), LLM provider account or API key, Node/npm for source frontend build · Docker · [Repo](https://github.com/kohaku-lab/kohakuterrarium) · [📖 Docs ↗](https://terrarium.kohaku-lab.org) · [🌐 Site ↗](https://terrarium.kohaku-lab.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/kohakuterrarium/)</sub>

<a name="opencrabs"></a>
### #&#8288;41 [opencrabs](https://github.com/opencrabs/opencrabs) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (41) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Dec 2026</sub>

**Rust terminal AI agent with multi-provider LLM support and local memory.**

OpenCrabs is a single Rust binary that runs an LLM agent in a Ratatui terminal UI. It calls providers directly over HTTPS (Anthropic, OpenAI, Copilot, OpenRouter, Gemini, local Ollama or LM Studio and others), with fallback chains, prompt caching and auto-compaction. State is kept in local SQLite with a 3-tier memory, cron jobs, a /goal loop and an A2A protocol.

- **+** Single 34-36 MB binary with no Node runtime; data stays in ~/.opencrabs
- **+** Many providers plus fallback chains and any OpenAI-compatible local endpoint
- **+** Hybrid FTS5 and vector memory search with published benchmark reports
- **+** Local whisper.cpp speech-to-text; README states zero telemetry
- **−** Large feature surface (A2A, cron, epistemic engine) makes configuration heavy
- **−** No Docker image or compose file detected; install is binary or source build
- **−** Benchmarks and framework comparisons are self-reported by the project
- **−** Terminal-first; no web UI is described in the visible README

<sub>Rust, Anthropic Claude, OpenAI, GitHub Copilot, OpenRouter · Needs SQLite (embedded), LLM provider API or local LLM server · [Repo](https://github.com/opencrabs/opencrabs) · [📖 Docs ↗](https://docs.opencrabs.com) · [🌐 Site ↗](https://opencrabs.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/opencrabs/)</sub>

<a name="adk-rust"></a>
### #&#8288;42 [adk-rust](https://github.com/zavora-ai/adk-rust) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (32) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 799 · Apache-2.0 · Dec 2026</sub>

**Rust framework for building AI agents with checkpointed workflows.**

ADK-Rust 3.0.0 uses Cargo to scaffold Rust agents with custom tools, graph workflows, or a REST API with SSE. Agents can switch between providers such as Gemini, OpenAI, Anthropic, and Ollama without changing runner or tool code. The runtime can resume runs from checkpoints after a crash and hold tool calls for approval.

- **+** Checkpoints let runs resume after a crash, and pending approvals survive restarts.
- **+** Supports MCP clients and servers with tools, resources, prompts, and tasks.
- **+** Tool policies, run budgets, and signed audit logs are built into the runtime.
- **−** Version 3.0.0 introduces breaking API changes for 2.x projects.
- **−** The Beta harness and kernel can change APIs in minor releases.
- **−** The standalone auth addon requires manual wiring to enforce request authentication.

<sub>Rust, Gemini, OpenAI, OpenAI Responses, Anthropic · Needs Rust 1.95+, Cargo · env example file · [Repo](https://github.com/zavora-ai/adk-rust) · [📖 Docs ↗](https://docs.rs/adk-rust) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/adk-rust/)</sub>

<a name="emperorclaw"></a>
### #&#8288;43 [emperorclaw](https://github.com/emperorclaw/emperorclaw) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (37) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 909 · custom license · Dec 2026</sub>

**Self-hosted control panel for running teams of AI agents with scoped access.**

EmperorClaw is a Next.js panel, WebSocket control plane and PostgreSQL 16 backend that provisions one Docker container per agent (Hermes or OpenClaw runtimes). It adds an org chart, kanban tasks, approvals, per-agent budgets, cost tracking and a Company Brain of notes scoped to company, client, project or agent. It also serves an MCP server at /mcp with OAuth 2.1 + PKCE or token auth.

- **+** Access and knowledge scoped per client or agent, enforced server-side on every read
- **+** Built-in MCP server at /mcp with OAuth 2.1 + PKCE or scoped tokens
- **+** Task leases, watchdog and Postgres state let work survive restarts
- **+** Monthly per-agent budgets pause at the limit; cost tracked per run, task and client
- **−** License is FSL-1.1-Apache-2.0, not OSI open source until it converts after two years
- **−** Agent containers share the host kernel; no PID limit or read-only root filesystem
- **−** Containers fixed at 1 GiB memory and 1.5 CPUs, not adjustable per agent in the panel
- **−** No evaluation suite, no portable company package, and no native mobile app

<sub>TypeScript, Per-agent model and provider via Hermes or OpenClaw runtimes · Needs Docker, PostgreSQL 16, Caddy (optional, HTTPS), rclone (optional, Google Drive backup) · Docker · env example file · sign-in: Auth.js · [Repo](https://github.com/emperorclaw/emperorclaw) · [📖 Docs ↗](https://emperorclaw.com/docs/architecture/) · [🌐 Site ↗](https://emperorclaw.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/emperorclaw/)</sub>

<a name="mcp-nest"></a>
### #&#8288;44 [mcp-nest](https://github.com/rekog-labs/mcp-nest) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: niche (30) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 737 · MIT · Dec 2026</sub>

**NestJS module for exposing tools, resources and prompts as an MCP server.**

@rekog/mcp-nest runs an MCP server as a NestJS microservice transport strategy. Tools, resources and prompts are methods on @McpController classes, so NestJS guards, pipes, interceptors and exception filters apply to them. It serves Streamable HTTP and STDIO, and one endpoint answers both the 2025-era protocol and the stateless 2026-07-28 revision.

- **+** Guards, pipes, interceptors and filters apply natively to MCP handlers
- **+** Full NestJS dependency injection available inside tools, resources and prompts
- **+** One /mcp endpoint serves both 2025-era and 2026-07-28 protocol revisions
- **+** Supports Streamable HTTP and STDIO, plus elicitation, progress and per-tool authorization
- **−** Tied to NestJS; no use outside a Nest application
- **−** Built-in authorization server is Beta and lives in a separate package
- **−** Startup order matters: startAllMicroservices() must run before listen()
- **−** Moving from the older McpModule.forRoot API requires a migration to McpStrategy

<sub>TypeScript · Needs NestJS, @modelcontextprotocol/server, @modelcontextprotocol/core, @modelcontextprotocol/node, zod ^4 · sign-in: Passport · [Repo](https://github.com/rekog-labs/mcp-nest) · [📖 Docs ↗](https://github.com/rekog-labs/MCP-Nest/tree/main/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mcp-nest/)</sub>

<a name="antigravity-sdk-python"></a>
### #&#8288;45 [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: fair (57) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · Apache-2.0 · Nov 2026</sub>

**Python SDK for building Gemini-backed agents with tools, hooks and MCP.**

A Python SDK that wraps an agentic loop around Gemini, running through a compiled runtime binary shipped in platform-specific PyPI wheels. It offers an Agent class, a lower-level Conversation API, custom Python tools, MCP servers, a policy and hook system, and triggers. It can target the Gemini API, Vertex AI, or local Gemma 4 models through LiteRT-LM.

- **+** Declarative policies (deny, allow, ask_user) gate tool calls; run_command is denied by default
- **+** Supports Gemini API key, Vertex AI express mode, and Vertex with ADC
- **+** Offline local mode with Gemma 4 via LiteRT-LM
- **+** Python functions register as tools; MCP stdio servers and timed triggers are supported
- **−** Needs a compiled binary from PyPI wheels; cloning the repo is not enough
- **−** Local mode is only tested with one .litertlm file; others may fail or not work
- **−** Local mode recommends at least 24GB of VRAM or shared memory
- **−** Built around Gemini; no other hosted model providers are documented

<sub>Python, Gemini, Gemma 4 26B-A4B (LiteRT-LM) · Needs Gemini API key or Vertex AI credentials, compiled runtime binary (PyPI wheel), litert-lm (local models only) · [Repo](https://github.com/google-antigravity/antigravity-sdk-python) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/antigravity-sdk-python/)</sub>

<a name="pipelex"></a>
### #&#8288;46 [pipelex](https://github.com/pipelex/pipelex) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: known (38) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 951 · custom license · Dec 2026</sub>

**Runtime for typed, multi-step AI methods written as .mthds files.**

Pipelex is a Python runtime that reads declarative .mthds files (the MTHDS standard) and runs them as chained LLM, OCR and image-generation steps with typed inputs and outputs. Methods run from the CLI, Python, a TypeScript SDK, REST API, MCP or n8n, on the hosted Pipelex API or locally with your own provider keys or local models. A plugin for Claude Code and Codex helps write the methods.

- **+** Declarative .mthds files with typed concepts, reusable across models and providers
- **+** Runs from CLI, Python, TypeScript SDK, REST API, MCP or n8n
- **+** Works with OpenAI, Anthropic, Google, Mistral, Bedrock, plus Ollama, vLLM, LM Studio, llama.cpp
- **+** Runs locally with own keys or on the hosted API with no provider account
- **−** Elastic License 2.0 is source-available, not OSI open source
- **−** Hosted path and plugin workflow require a Pipelex account and API key
- **−** Plugin hook and tools require Node.js on PATH
- **−** Anonymous usage statistics are on by default and must be disabled manually

<sub>Python, OpenAI, Azure OpenAI, Anthropic, Google Gemini/Vertex · Needs Python, uv, Node.js (for plugin), Pipelex API key or provider API keys · env example file · [Repo](https://github.com/pipelex/pipelex) · [▶️ Demo ↗](https://go.pipelex.com/demo) · [📖 Docs ↗](https://docs.pipelex.com/) · [🌐 Site ↗](https://www.pipelex.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pipelex/)</sub>

<a name="memorizz"></a>
### #&#8288;47 [memorizz](https://github.com/richmondalake/memorizz) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: known (32) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 804 · custom license · Dec 2026</sub>

**Python framework giving agents persistent memory across sessions.**

Memorizz is a Python framework for building agents with episodic, semantic, procedural, short-term and shared memory, stored on the local filesystem, MongoDB, Oracle or Notion. It includes MemAgentBuilder, an interactive CLI, a local web UI, and a MetaHarness that runs tasks through Codex, Claude Code, OpenHands and others. It also installs as a memory plugin for Codex and Claude Code.

- **+** Five memory types, scoped by agent, user and conversation
- **+** Filesystem storage by default; MongoDB, Oracle and Notion share one provider contract
- **+** Plugin shares memory between Codex and Claude Code, locally or via MCP server
- **+** Runs fully local with Ollama, no API key needed
- **−** PolyForm Noncommercial license: source available, not for commercial use
- **−** README calls it experimental: APIs may change, no production security hardening
- **−** Wide scope (harness, fine-tuning, decision models) makes the surface large to learn
- **−** No Docker or compose files provided

<sub>Python, OpenAI, Ollama, EmbeddingGemma 2, Qwen3-Embedding · Needs Python 3.10+, OpenAI API key or Ollama, MongoDB (optional), Oracle (optional), Notion (optional) · Docker · env example file · [Repo](https://github.com/richmondalake/memorizz) · [📖 Docs ↗](https://richmondalake.github.io/memorizz/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/memorizz/)</sub>

<a name="ai-town"></a>
### #&#8288;48 [ai-town](https://github.com/a16z-infra/ai-town) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: patchy (42) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**Simulated pixel-art town where LLM characters chat, remember and socialize.**

AI Town is a TypeScript starter for a Generative Agents-style simulation: AI characters move around a PixiJS map, hold conversations and keep vector-searched memories. Convex provides the game engine, database and vector search. The LLM defaults to llama3 with mxbai-embed-large via Ollama, and OpenAI, Together.ai or any OpenAI-compatible API can be configured instead.

- **+** Convex backend supplies shared state, transactions, simulation engine and vector search in one stack
- **+** Runs fully local with Ollama, or with OpenAI, Together.ai or any OpenAI-compatible endpoint
- **+** Characters, spritesheets and Tiled maps are editable through data files and a conversion script
- **+** Docker Compose setup with self-hosted Convex and dashboard; Fly.io instructions also included
- **−** Changing LLM provider or embedding model requires wiping the database, since vector dimensions must match
- **−** Editing characters requires wiping all tables and re-uploading data to Convex
- **−** Clerk auth was removed from the default code and must be restored by reverting a commit
- **−** Simulation pauses after 5 minutes of idle browser unless the cron is disabled

<sub>TypeScript, Ollama (llama3, mxbai-embed-large), OpenAI, Together.ai, OpenAI-compatible APIs · Needs Convex, Ollama, Node.js 18, Clerk (optional), Replicate (optional) · Docker · sign-in: Clerk · [Repo](https://github.com/a16z-infra/ai-town) · [▶️ Demo ↗](https://www.convex.dev/ai-town) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ai-town/)</sub>

<a name="frontieragent"></a>
### #&#8288;49 [frontieragent](https://github.com/apodexai/frontieragent) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.5k · Apache-2.0 · Nov 2026</sub>

**Terminal agent with ReAct and parallel sub-agent modes for research and file work.**

FrontierAgent is a Python agent runtime with a `frontier-agent` TUI that runs either a single stateful ReAct agent or an Agent Team, where a coordinator delegates to parallel sub-agents through a task board. Shell and file tools work in a task-scoped sandbox with /inputs, /workspace and /outputs, and writes need approval. The same workflow engine drives a benchmark harness covering BrowseComp, HLE, GDPval and others.

- **+** Agent Team mode with live task board and parallel sub-agents
- **+** Approval gates with diffs, local traces, /revert and --resume checkpoints
- **+** Works with any OpenAI-compatible endpoint; no model hosting required
- **+** Includes a resumable benchmark runner for 14 listed benchmarks
- **−** Tuned for Apodex-1.1 models; results with other endpoints are not documented
- **−** Web search needs Serper, Parallel MCP or Keenable; Jina key for fetch
- **−** Local SGLang serving is pinned to specific NVIDIA driver and CUDA tracks
- **−** Prebuilt GHCR image is private; most users must build it

<sub>Python, OpenAI-compatible endpoints, Apodex-1.1, Apodex-1.0 (SGLang) · Needs Python 3.12, uv, OpenAI-compatible model endpoint, Docker (optional), Serper, Parallel MCP or Keenable (optional, web search), Jina (optional, web fetch), SGLang (optional, local serving) · Docker · env example file · [Repo](https://github.com/apodexai/frontieragent) · [▶️ Demo ↗](https://www.apodex.ai) · [🌐 Site ↗](https://www.apodex.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/frontieragent/)</sub>

<a name="cydonia"></a>
### #&#8288;50 [cydonia](https://github.com/crabtalk/cydonia) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: niche (9) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 327 · MIT · Dec 2026</sub>

**Shared local workspace for you and any ACP-compatible agent.**

Cydonia is a Rust tool that gives you and your agents a shared workspace on local disk. Any agent that speaks the Agent Client Protocol (ACP) can be installed from the ACP registry or added by hand. Per-project articles, boards, sessions and a store live in a .cydonia/ directory, with global settings and MCP config under ~/.config/cydonia/.

- **+** Works with any ACP agent, installable from the ACP registry or your own
- **+** Project data stays in a local .cydonia/ directory with its own .gitignore
- **+** Install by shell or PowerShell script, or cargo install cydonia
- **+** MIT license, with a documentation site and a release on the last commit date
- **−** Ships no agent or model of its own; you install an ACP agent separately
- **−** No Docker image or compose file provided
- **−** Primary install is curl piped to sh; source build needs a Rust toolchain

<sub>Rust · Needs ACP-compatible agent · [Repo](https://github.com/crabtalk/cydonia) · [📖 Docs ↗](https://cydonia.sh/docs) · [🌐 Site ↗](https://cydonia.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cydonia/)</sub>

<a name="veritas-kanban"></a>
### #&#8288;51 [veritas-kanban](https://github.com/bradgroux/veritas-kanban) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: known (34) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 851 · MIT · Oct 2026</sub>

**Local-first Kanban board that can dispatch and track coding agents on tasks.**

Veritas Kanban is a TypeScript task board that stores tasks as Markdown files with YAML frontmatter and runs with `pnpm dev`, UI on port 3000 and API on 3001. Agent features are optional layers: spawn coding agents (Codex, Claude Code, Copilot CLI, OpenClaw and others) into per-task git worktrees, with policy rules, approvals and YAML workflows. It also exposes a `vk` CLI, a REST API and a 42-tool MCP server.

- **+** File storage by default (Markdown, JSON, YAML); no Redis or Docker needed locally
- **+** Per-task git worktrees, diff review with inline comments, and PR creation from the task panel
- **+** Policy engine with allow/deny/require-approval rules, sandbox presets and decision audit logging
- **+** Board-only setup first; MCP, CLI, webhooks and workflows can be added later
- **−** Very large feature surface (governance, drift detection, dashboards) beyond a plain task board
- **−** Live OrcaRouter compatibility is stated as unverified in the 6.3.0 notes
- **−** SQLite is needed for governed multi-user setups; the file default is single-user oriented
- **−** Agent runs can execute commands on your machine; README advises sandboxing and least privilege

<sub>TypeScript, Codex, Claude Code, GitHub Copilot CLI, Hermes · Needs Node.js, pnpm, Git · Docker · env example file · [Repo](https://github.com/bradgroux/veritas-kanban) · [▶️ Demo ↗](https://bradgroux.github.io/veritas-kanban/demo/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/veritas-kanban/)</sub>

<a name="tardigrade"></a>
### #&#8288;52 [tardigrade](https://github.com/clavia-labs/tardigrade) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 556 · MIT · Dec 2026</sub>

**TypeScript framework for durable, event-sourced actors and agents on Effect.**

Tardigrade is a TypeScript framework on Effect TS where actor state is reduced from an immutable event log using durable atoms, with side effects proposed as typed acts. It includes an agent constructor with bash, read, write and edit tools plus context compaction. Actors host on Cloudflare Durable Objects, with one SQLite-backed ThreadDO per thread, or on a Celld fleet.

- **+** State derived from an event log, with a separate journal per thread
- **+** Same Worker entrypoint runs on Cloudflare or a self-hosted Celld fleet
- **+** Typed actor methods and acts built on Effect schemas and layers
- **+** CLI scaffolds counter and agent projects via bunx tardie init
- **−** README warns APIs may change; under active development
- **−** Requires familiarity with Effect TS and its atom-based functional style
- **−** Hosting documented for Cloudflare Durable Objects and Celld; Bun only as an example
- **−** Model provider setup is left to the docs; no providers listed in README

<sub>TypeScript · Needs Effect TS, Bun, Cloudflare Workers/Durable Objects or Celld · [Repo](https://github.com/clavia-labs/tardigrade) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tardigrade/)</sub>

<a name="openprogram"></a>
### #&#8288;53 [openprogram](https://github.com/fzkuji/openprogram) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: niche (16) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 440 · AGPL-3.0 · Dec 2026</sub>

**Agent harness where agents are Python classes calling models via self(...).**

OpenProgram is a Python agent harness in which an agent is a class and its methods are ordinary code that calls the model with self(...), optionally constrained to a fixed list of choices. Turns, model calls and function calls are recorded as an inspectable, branchable graph. It ships a desktop app, web workspace, terminal UI and CLI, with scheduled tasks and chat via Telegram, Discord, Slack and WeChat.

- **+** Branches, retries and checks are plain Python; model picks are validated against a fixed choice list
- **+** Every turn and call is a graph node you can inspect, branch and replay
- **+** Desktop app, web UI on port 18100, terminal UI and CLI
- **+** Claims 300+ providers plus local models, with several keys per provider and automatic switching at a limit
- **−** AGPL-3.0 license constrains use in proprietary or hosted products
- **−** Young project: 1.0.0 released 2026-11-06, with rapid minor releases
- **−** No Docker or compose files; install is a curl script or desktop app
- **−** Custom Agent class API is framework-specific and must be learned

<sub>Python, 300+ providers, local models · [Repo](https://github.com/fzkuji/openprogram) · [📖 Docs ↗](https://fzkuji.github.io/OpenProgram/docs/) · [🌐 Site ↗](https://fzkuji.github.io/OpenProgram/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openprogram/)</sub>

<a name="kernel-images"></a>
### #&#8288;54 [kernel-images](https://github.com/kernel/kernel-images) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (45) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Dec 2026</sub>

**Sandboxed headful Chromium images with CDP access, live view and session recording.**

Image definitions for running headful Chromium that Playwright or Puppeteer drive over the Chrome DevTools Protocol on port 9222. The same image runs as a Docker container or on a Unikraft unikernel, which adds standby with state snapshots and restore. A live view (noVNC or a WebRTC client adapted from Neko) and an H.264 screen recorder are included. This repo backs the hosted Kernel service.

- **+** Works with any CDP client, including Playwright and Puppeteer, and supports disconnect and reconnect
- **+** Live view supports read/write or read-only, with a WebRTC option faster than noVNC
- **+** Built-in recording API (start, stop, download MP4) enabled with WITH_KERNEL_IMAGES_API=true
- **+** Unikernel mode snapshots browser state on idle and restarts in under 20 ms
- **−** Unikernel deployment needs a Unikraft Cloud account and token
- **−** WebRTC on Unikraft Cloud requires a TURN server because UDP ports are not exposed
- **−** WebRTC audio streaming is documented as non-functional
- **−** Recording allows one session at a time; Unikraft URLs are public to anyone holding them

<sub>Go · Needs Docker, Unikraft Cloud and Kraft CLI (unikernel mode), TURN server (WebRTC on Unikraft) · [Repo](https://github.com/kernel/kernel-images) · [📖 Docs ↗](https://kernel.sh/docs) · [🌐 Site ↗](https://www.kernel.sh/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/kernel-images/)</sub>

<a name="llm-sandbox"></a>
### #&#8288;55 [llm-sandbox](https://github.com/vndee/llm-sandbox) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (44) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Nov 2026</sub>

**Python library that runs LLM-generated code in container or local sandboxes.**

LLM Sandbox is a Python package with one API (SandboxSession) for executing LLM-generated code on Docker, Kubernetes, Podman, Bubblewrap, NsJail, and experimental Windows MXC and WSL2 backends. It handles library installs, file copy in and out, plot capture and container pooling, and ships an MCP server for clients such as Claude Desktop. Supported languages are Python, JavaScript, Java, C++, Go and R.

- **+** Same session API across Docker, Kubernetes, Podman, Bubblewrap, NsJail and Windows backends
- **+** Local Bubblewrap and NsJail backends run without Docker or a daemon
- **+** Container pooling with pre-warming; published benchmarks for Docker, Bubblewrap and NsJail
- **+** Examples for eleven agent frameworks, plus plot extraction and an MCP server
- **−** Bubblewrap and NsJail share the host kernel and are not a VM boundary
- **−** Local Linux backends lack container images, pooling and interactive sessions
- **−** Interactive IPython sessions only on Docker, Podman and Kubernetes, Python only
- **−** Windows MXC and WSL2 adapters are experimental; MXC supports only Python and JavaScript

<sub>Python · Needs Docker, Podman or Kubernetes (container backends), Bubblewrap 0.8.0+ and libseccomp2 (local Linux), NsJail binary (nsjail backend) · [Repo](https://github.com/vndee/llm-sandbox) · [📖 Docs ↗](https://vndee.github.io/llm-sandbox/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/llm-sandbox/)</sub>

<a name="agents-universe"></a>
### #&#8288;56 [agents-universe](https://github.com/agents-universe/agents-universe) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (44) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Dec 2026</sub>

**Self-hosted multi-agent platform with Product Owner, Tech Lead and QA roles.**

Vue 3 and FastAPI platform that ships 10 built-in agents (Product Owner, Tech Lead, QA, office documents, data analysis, pentesting and others) over Anthropic, OpenAI, Azure OpenAI and Gemini. Agents load project knowledge as full files with no vector search, plan tasks, and run inside a two-layer sandbox. Tech Lead can clone a repo, write code, run tests and open a PR from a Jira card.

- **+** Per-user LLM keys stored with AES-256-GCM; automatic routing between model tiers
- **+** Database selectable via DATABASE_URL: SQL Server, PostgreSQL, MySQL or SQLite
- **+** Skills, workflows and knowledge are plain markdown files, so they can be committed and reused
- **+** Scheduled cron tasks run Playwright scripts without spending tokens
- **−** Default setup uses SQL Server and Redis; first Docker build takes about 10-30 minutes
- **−** AUTH_BYPASS_ENABLED defaults to true; production needs it off and OAuth SSO configured
- **−** Full knowledge loading is bounded by a token budget; extra files are read on demand
- **−** README is mostly in Chinese; workflows lean on Jira and Confluence

<sub>Python, Anthropic, OpenAI, Azure OpenAI, Google Gemini · Needs Docker Compose, SQL Server (or PostgreSQL/MySQL/SQLite), Redis 7, Playwright (Chromium) · Docker · env example file · [Repo](https://github.com/agents-universe/agents-universe) · [▶️ Demo ↗](https://agents-universe.com) · [🌐 Site ↗](https://agents-universe.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agents-universe/)</sub>

<a name="echo-agent"></a>
### #&#8288;57 [echo-agent](https://github.com/fuyuxiang/echo-agent) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (41) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · AGPL-3.0 · Dec 2026</sub>

**Self-hosted Python agent runtime with layered memory and a Tauri desktop app.**

Echo Agent is a Python 3.11+ agent runtime installed from PyPI, with a terminal mode, a Gateway serving a Dashboard and HTTP/WebSocket API, and message channels. It keeps Working, Episodic, Semantic and Archival memory with BM25 plus optional vector recall, and can generate skill candidates from execution traces. The repo also ships EchoAgent Desktop, a Tauri app with an embedded Rust engine, Theia IDE and browser and computer control.

- **+** Four-tier memory with BM25 and optional vector search fused by RRF
- **+** Skill evolution gates candidates through validation, risk checks and isolated evaluation, with manual rollback
- **+** Gateway offers Dashboard, HTTP/WebSocket API, CLI/TUI, webhooks and cron triggers
- **+** Tool calls pass permission policy and approval; supports MCP, Skills and Plugins
- **−** README states current code is PolyForm Noncommercial; commercial use needs separate permission
- **−** Desktop and Runtime use different engines (Rust vs Python) with separate config, sessions and memory
- **−** Skill evolution is off by default and must be configured
- **−** Embedding the runtime is source-level only; README advises pinning versions

<sub>Rust, Remote model services via API key, Model routing with fallback · Needs Python 3.11+, LLM provider API key · [Repo](https://github.com/fuyuxiang/echo-agent) · [📖 Docs ↗](https://fuyuxiang.github.io/echo-agent/) · [🌐 Site ↗](http://www.ojlab.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/echo-agent/)</sub>

<a name="studio"></a>
### #&#8288;58 [studio](https://github.com/decocms/studio) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 422 · MIT · Dec 2026</sub>

**Self-hosted MCP control plane with agents, model routing, SSO and audit logs.**

deco Studio is a TypeScript (Bun, Hono, React 19) workspace that puts agents, MCP connections and model routing behind one MCP endpoint. Organizations register MCP servers with OAuth, keep tokens in an encrypted vault, and publish agents with a per-agent model policy. It adds SSO and RBAC via Better Auth, plus OpenTelemetry-based cost and usage tracking per agent, connection and user.

- **+** Each published agent is its own MCP endpoint, callable from Cursor, Claude Desktop or code
- **+** Tokens stored in an encrypted vault; tool-level access by organization, role or agent
- **+** Models via OpenRouter or direct Anthropic, OpenAI, Google; Ollama appears in the topology diagram
- **+** Traces tokens, cost, latency and errors per thread, agent, connection and teammate
- **−** Full stack needs PostgreSQL, NATS and object storage, not a single process
- **−** Production Helm setup adds ClickHouse, OTel Collector and a sandbox operator
- **−** Spend caps, remote browser access and workflow orchestration are unchecked roadmap items
- **−** Public docs live in a separate repository, not alongside the code

<sub>TypeScript, OpenRouter, Anthropic, OpenAI, Google · Needs PostgreSQL, NATS, Object storage, ClickHouse (production), OpenTelemetry Collector (production) · Docker · [Repo](https://github.com/decocms/studio) · [📖 Docs ↗](https://docs.decocms.com/studio) · [🌐 Site ↗](https://decocms.com/studio) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/studio/)</sub>

<a name="mcp-typescript-template"></a>
### #&#8288;59 [mcp-typescript-template](https://github.com/nickytonline/mcp-typescript-template) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 61 · MIT · Nov 2026</sub>

**TypeScript starter for remote MCP servers over HTTP with Express and Effect.**

A degit-able template for building stateless, remote MCP servers on Node 24.11+ using the MCP TypeScript SDK, Express and Effect. It ships two example tools (echo and elicit_echo) with typed input and output schemas, plus an example Agent Skill published through the MCP Skills extension. Build, test, lint and format run through the Vite+ vp CLI.

- **+** Example tools cover structured output, annotations and MCP elicitation with accept/decline/cancel handling
- **+** Stateless per-request server following the MCP 2026-07-28 spec, with fallback for older clients
- **+** Includes Dockerfile, compose file with health check, and in-memory client/server integration tests
- **+** Bundles an example Agent Skill served via skills/list, skills/get and resources/read
- **−** Requires Node.js 24.11 or newer; Vite+ does not run on earlier Node 24 releases
- **−** Tool code is written in Effect, which adds a learning curve for teams not using it
- **−** HTTP transport only; the README mentions no stdio transport
- **−** No auth or database included; only two toy example tools

<sub>TypeScript · Needs Node.js 24.11+, Express, Effect, @modelcontextprotocol/server, Vite+ · GitHub template · Docker · [Repo](https://github.com/nickytonline/mcp-typescript-template) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mcp-typescript-template/)</sub>

<a name="opengenerativeui"></a>
### #&#8288;60 [OpenGenerativeUI](https://github.com/copilotkit/openintelligentui) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.4k · MIT · Dec 2026</sub>

**Chat interface that answers with generated interactive UI, charts, maps and tools.**

A Next.js and CopilotKit chat frontend backed by a Python Deep Agent (FastAPI). For each turn the agent returns text, a native component, or custom HTML/CSS/JS streamed into a sandboxed iframe. A router model (Jev) picks A2UI for basic tables and Open Generative UI for charts, diagrams, calculators and maps. It is meant to be cloned and adapted rather than used as-is.

- **+** Generated UI runs in an isolated iframe with a validated host bridge for follow-ups
- **+** Visitors can supply their own keys, held in browser memory only, not storage
- **+** Optional standalone MCP server with HTTP, stdio and Docker configuration
- **+** MIT licensed, with a documented architecture and launch verification workflow
- **−** Needs both an OpenAI key and a TYPESAFE_API_KEY for the Jev router
- **−** Provider failures are surfaced; no fallback to another model or router
- **−** Output varies per run because the router chooses the presentation
- **−** Setup needs Node 22+, pnpm 9+, Python 3.12+ and uv; no release published

<sub>TypeScript, OpenAI chat-latest, jev-latest · Needs OpenAI API, Jev router (TYPESAFE_API_KEY), Node.js 22+, pnpm 9+, Python 3.12+, uv · Docker · env example file · [Repo](https://github.com/copilotkit/openintelligentui) · [📖 Docs ↗](https://github.com/CopilotKit/OpenIntelligentUI/blob/main/docs/README.md) · [🌐 Site ↗](https://copilotkit.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/opengenerativeui/)</sub>

<a name="lazymind"></a>
### #&#8288;61 [lazymind](https://github.com/lazyagi/lazymind) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: known (42) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · Apache-2.0 · Dec 2026</sub>

**Skill and workflow runtime that turns knowledge bases into reviewable deliverables.**

LazyMind runs Skills and state-machine Workflows over a knowledge base (local files, object storage, Feishu, Notion) with OCR, hybrid retrieval and reranking. Tasks such as research reports, slide decks and images keep visible steps, approval checkpoints, editable artifacts and version history. It runs as a desktop app (SQLite, Milvus Lite), as a shared service with Kong, JWT/RBAC and external Milvus/OpenSearch, or as an MCP provider for Codex and Cursor.

- **+** Workflow steps are visible; approve, edit artifacts, or rerun from a failed step
- **+** Desktop mode uses SQLite and Milvus Lite, so no external database is needed
- **+** Exposes knowledge, Skills and Workflows to Codex, Cursor and others via MCP
- **+** PPT workflow exports PDF, image-based PPTX or editable PPTX with speaker notes
- **−** Shared deployment adds Kong, Milvus/OpenSearch and OCR services, a larger stack
- **−** Desktop builds listed only for macOS arm64 and Windows x64
- **−** Demo videos and articles are in Chinese only
- **−** Full product platform rather than a small starter to fork

<sub>Go · Needs SQLite, Milvus Lite, Kong, Milvus, OpenSearch, MinerU or PaddleOCR-VL · env example file · [Repo](https://github.com/lazyagi/lazymind) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lazymind/)</sub>

<a name="nasiko"></a>
### #&#8288;62 [nasiko](https://github.com/nasiko-labs/nasiko) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: widely used (90) · Freshness: active (90) · Maintenance: patchy (35) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · custom license · Dec 2026</sub>

**Control plane that tracks cost and routes LLM calls for coding agents.**

Nasiko is a single Rust server and CLI that discovers installed coding harnesses (Claude Code, Codex, OpenCode, Cursor CLI), reports their sessions and spend, and can route their LLM calls to a provider you configure. It also deploys A2A-speaking agents into Docker behind one proxy, with an MCP gateway, flow limits, ACLs and OTel traces. State lives in Postgres, Redis and S3-compatible storage.

- **+** Read-only `nasiko agents discover` changes no settings, needs no account, sends nothing off-machine
- **+** Routes Anthropic-format Claude Code traffic to an OpenAI key, decoupling protocol from provider
- **+** Agents get short-lived tokens, so no agent or log sees a real API key
- **+** Cost and traces per agent and model via gen_ai OTel span attributes
- **−** Cursor CLI supports discovery and reporting only; LLM routing is not yet available
- **−** Routing edits global per-user config, affecting every Claude Code or OpenCode process
- **−** Needs Postgres, Redis and S3 backing services plus a running control plane
- **−** OpenCode routing applies only to new sessions; existing sessions keep their model

<sub>Rust, OpenAI, Anthropic · Needs Docker, Postgres, Redis, S3 (RustFS), OTel Collector (optional), Tempo (optional), Loki (optional), Rust toolchain (for CLI) · env example file · [Repo](https://github.com/nasiko-labs/nasiko) · [📖 Docs ↗](https://docs.nasiko.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nasiko/)</sub>

<a name="opencorvus"></a>
### #&#8288;63 [opencorvus](https://github.com/yangheng95/opencorvus) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 309 · MIT · Dec 2026</sub>

**Runtime that coordinates agent teams on long-running tasks.**

OpenCorvus assigns research, implementation, and independent review to agents and saves task state so work can resume after interruptions. Its desktop app accepts a goal and acceptance criteria, and the TypeScript runtime lists 87 model providers and 13 chat channels.

- **+** Records tool calls, artifacts, and review evidence for inspection.
- **+** Can reuse an installed squad or assemble agents for an individual task.
- **+** Supports conditional branches and refinement loops in task schedules.
- **−** Work requires an online runtime and a reachable model provider.
- **−** Operators must handle important permission and publishing decisions.

<sub>TypeScript, 87 model providers, GPT-5.6 Sol, DeepSeek V4 Flash · Needs Reachable model provider, Bun 1.3 for source builds · env example file · [Repo](https://github.com/yangheng95/opencorvus) · [📖 Docs ↗](https://opencorvus.com/start/quickstart/) · [🌐 Site ↗](https://opencorvus.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/opencorvus/)</sub>

<a name="affectui"></a>
### #&#8288;64 [affectui](https://github.com/flohoeller/affectui) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: known (47) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**React components for agent runs, tool calls, approvals and general app UI.**

affectUI is a library of React 19 components for rendering agent activity such as tool calls, handoffs, approvals and decisions. It also includes general UI like inputs, menus, charts, illustrations and motion. Each item is a single .tsx file with its styles inside, installed through the shadcn CLI or copied by hand. An MCP server and llms.txt let coding assistants find and add items.

- **+** Each item is one .tsx file with inline styles; no Tailwind or CSS setup required
- **+** Installs via shadcn registry URLs or copy-paste, so the source is yours
- **+** Hosted MCP server and llms.txt for Claude Code, Cursor, Codex and v0
- **+** Dark mode via a `dark` class or data-theme, and respects prefers-reduced-motion
- **−** Presentation layer only; you supply the agent runtime, tools and permissions
- **−** Several showcased components (Agent Tree, Trace Waterfall, Context Map) are Pro and not in the repo
- **−** Requires React 19; the shadcn CLI path assumes the `@/*` import alias
- **−** Installs from the author's hosted registry at affectui.com rather than npm

<sub>TypeScript · Needs React 19, shadcn CLI (optional) · [Repo](https://github.com/flohoeller/affectui) · [📖 Docs ↗](https://www.affectui.com/docs) · [🌐 Site ↗](https://www.affectui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/affectui/)</sub>

<a name="infinity"></a>
### #&#8288;65 [hydro-project/infinity](https://github.com/hydro-project/infinity) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: known (36) · Freshness: active (100) · Maintenance: fair (69) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 882 · Apache-2.0 · Nov 2026</sub>

**Rust framework for running many concurrent agents that hibernate between turns.**

Infinity is a Rust agent runtime where an agent between turns is only its conversation history, with no task, stack or open connection. Tool calls run concurrently and agents yield while waiting, so the README claims 75k agents fit in a Raspberry Pi's memory. The same code runs as a resident process or on AWS Lambda via included CDK constructs. It also includes the Reactive Agent Protocol (RAP) for network tools, and Infinity Code, a coding agent built on the runtime.

- **+** Idle agents are plain data, so they hibernate and wake on the next message
- **+** Same agent code runs locally or on AWS Lambda with included CDK constructs
- **+** RAP delivers tool results asynchronously; existing MCP servers run via a compatibility layer
- **+** Quickstart uses in-memory conversation and state stores, so no database is needed to start
- **−** Rust-only API; no other language bindings are listed
- **−** Serverless deployment is documented for AWS Lambda only
- **−** RAP is a new protocol, so native tool-server support beyond the MCP layer is unclear
- **−** No Docker or compose files provided

<sub>Rust, Anthropic Claude (example: global.anthropic.claude-sonnet-4-6) · Needs Rust toolchain, AWS (for Lambda deployment) · [Repo](https://github.com/hydro-project/infinity) · [📖 Docs ↗](https://infinity.hydro.run/docs/infinity-runtime/overview) · [🌐 Site ↗](https://infinity.hydro.run) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/infinity/)</sub>

<a name="animaworks"></a>
### #&#8288;66 [animaworks](https://github.com/xuiltul/animaworks) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 269 · Apache-2.0 · Dec 2026</sub>

**Persistent AI agents with long-term memory, run as a team via chat.**

AnimaWorks runs persistent agents ("Animas"), each in its own OS process with file-based long-term memory, a role, and heartbeat/cron schedules. A lead agent delegates through a SQLite task board; engineer agents work in git worktrees, review PRs, repair CI, and react to GitHub webhooks. You talk to them through a LINE-style web chat, voice call, or CLI.

- **+** Per-agent OS processes with isolated task runner subprocesses, so one hung tool does not stop others
- **+** Hybrid memory: ChromaDB vectors, BM25, atomic facts, optional Neo4j, nightly consolidation
- **+** Engines include Claude Agent SDK, Codex, Cursor, Gemini CLI, Grok CLI and LiteLLM (Ollama, vLLM)
- **+** Enclave keeps raw credentials in a separate OS user behind a Unix socket allowlist
- **−** Native Windows is unsupported; it needs WSL because of fcntl, pty and os.killpg
- **−** Many moving parts: MemoryService, ChromaDB, per-agent processes, optional Neo4j, TTS and STT
- **−** Production figures come from the author's own 8-agent SaaS, not independent benchmarks
- **−** Not a fixed workflow engine; pipeline behavior depends on how you configure roles

<sub>Python, Claude (Agent SDK), Codex, Cursor, Gemini · Needs Python 3.12/3.13, uv, ChromaDB, SQLite, Claude Code / Codex / Gemini CLI (optional), Neo4j (optional), Twilio (optional), VOICEVOX / ElevenLabs (optional) · Docker · env example file · [Repo](https://github.com/xuiltul/animaworks) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/animaworks/)</sub>

<a name="commerce-agents"></a>
### #&#8288;67 [commerce-agents](https://github.com/anthropics/commerce-agents) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.6k · Apache-2.0 · Dec 2026</sub>

**Reference shopping and merchant agents for commerce, built on Claude.**

Python reference implementation of two Claude agents: a customer-facing shopping agent and a staff-facing merchant agent. Each is defined once (prompt, skills, tool contracts, gates) and runs on the Messages API, the Claude Agent SDK, or Managed Agents. Four fictional verticals (retail, travel, telecom, entertainment) ship with web storefronts and portals; you implement StorefrontBackend or MerchantBackend over your own systems.

- **+** Same prompt, skills and tool contracts run on Messages API, Agent SDK and Managed Agents
- **+** Merchant writes are staged until a person approves; checkout is handed off to the host
- **+** Four runnable verticals with storefront and portal web apps via scripts/run_demo.py
- **+** Includes a Claude Code plugin that scaffolds and reviews commerce agents
- **−** Not maintained and does not accept contributions, per the README
- **−** Example hosts have no authentication; MCP servers bind to loopback only
- **−** Requires an Anthropic API key; other platforms are covered only in docs/deployment.md
- **−** No MCP connectors ship; you write backend methods for every system

<sub>Python, Claude · Needs Anthropic API key, Python 3.11+, Node 22 · env example file · [Repo](https://github.com/anthropics/commerce-agents) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/commerce-agents/)</sub>

<a name="sandbase-harness"></a>
### #&#8288;68 [sandbase-harness](https://github.com/sandbaseai/sandbase-harness) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 643 · Apache-2.0 · Nov 2026</sub>

**Local-first runtime for AI agents with sandboxed tools and a built-in Console.**

SandBase Harness is a TypeScript runtime that serves a Claude Managed Agents-style /v1 API and a Console on port 3000. It stores agents, sessions, credential vaults, memory and files in SQLite, and runs tools in local, Docker, Kubernetes or self-hosted worker sandboxes. OpenAI, Anthropic, MiniMax and OpenAI-compatible providers can be configured as the model backend.

- **+** Official Anthropic TypeScript SDK client runs against it; the example is tested in CI
- **+** SQLite by default, no hosted control plane required
- **+** Four sandbox backends: local process, Docker, Kubernetes, worker queue
- **+** Resumable SSE event streams, audit trail, MCP toolsets and permission policies
- **−** Compatibility is partial: 20 of 110 official SDK routes refuse by name
- **−** Multiagent rosters other than coordinator are unsupported
- **−** Install only from tagged GitHub source; no official npm package
- **−** Provider and model need manual setup and a restart after saving

<sub>TypeScript, OpenAI, Anthropic, MiniMax, OpenAI-compatible endpoints (e.g. DeepSeek) · Needs Node.js 22+, npm 10+, Model provider API key, Docker (optional, for sandboxes) · Docker · [Repo](https://github.com/sandbaseai/sandbase-harness) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/sandbase-harness/)</sub>

<a name="lightspeed"></a>
### #&#8288;69 [lightspeed](https://github.com/smartcomputer-ai/lightspeed) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 287 · Apache-2.0 · Dec 2026</sub>

**Runtime for agent fleets with sessions that survive restarts.**

Lightspeed runs agent sessions as durable Temporal workflows, so they can resume after restarts and run for weeks or months. Agents can edit persistent virtual files while idle machines are detached, then attach compute for shell commands and code execution. The Rust backend stores production data in Postgres and supports optional S3 storage.

- **+** One backend binary can run every role or scale roles across Temporal workers.
- **+** Attached machines can suspend when idle and wake automatically when needed.
- **+** Operators can steer or cancel active runs and respond to approval requests.
- **−** Self-hosted production deployments depend on Temporal and Postgres.
- **−** Shell commands and code execution require an attached machine.
- **−** Building from source requires Rust, Node.js 24 or newer, native build tools, and protoc.

<sub>Rust, OpenAI, Anthropic, OpenAI-compatible endpoints, OpenRouter · Needs Temporal, Postgres, S3 (optional) · env example file · [Repo](https://github.com/smartcomputer-ai/lightspeed) · [▶️ Demo ↗](https://ls.bot/demo) · [📖 Docs ↗](https://ls.bot/docs/) · [🌐 Site ↗](https://ls.bot/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lightspeed/)</sub>

<a name="deuz-sdk"></a>
### #&#8288;70 [deuz-sdk](https://github.com/deuz-ai/deuz-sdk) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (1) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 71 · MIT · Nov 2026</sub>

**TypeScript SDK for model calls, agents and multi-agent swarms.**

Deuz SDK (@deuz-sdk/core) is a TypeScript library with zero required runtime dependencies. It covers model calls with streaming, structured output and tool calls, plus native agents and swarms persisted to SQLite, Postgres or Redis. Version 2.4 adds versioned memory, a context compiler, a goal supervisor and a preview Docker sandbox, all off until configured.

- **+** Core has zero required runtime dependencies; integrations use optional peers
- **+** Swarms persist to SQLite, Postgres or Redis, with resumable runs and crash recovery
- **+** Includes MCP server, A2A, realtime voice, batch requests and optional React bindings
- **+** 23 examples; 07-22 run without an API key or network
- **−** Nothing in 2.4 was run against a real model provider, only scripted models
- **−** Docker sandbox runner and headless mode are marked preview
- **−** Without a lease provider, each swarm or agent run must be driven from one process
- **−** Requires Node.js 22+ or an edge runtime with Web APIs

<sub>TypeScript, Anthropic, multiple providers · Needs Node.js 22+, SQLite, Postgres or Redis (optional), Docker (optional sandbox) · [Repo](https://github.com/deuz-ai/deuz-sdk) · [📖 Docs ↗](https://deuz-sdk.tech/docs) · [🌐 Site ↗](https://deuz-sdk.tech/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/deuz-sdk/)</sub>

<a name="ableton-mcp"></a>
### #&#8288;71 [ableton-mcp](https://github.com/ahujasid/ableton-mcp) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · MIT · Nov 2026</sub>

**MCP server that lets Claude control Ableton Live sessions and arrangements.**

An MCP server plus an Ableton Live Remote Script that talk over a JSON-over-TCP socket. Through it, an MCP client can read session info, create MIDI and audio tracks, load instruments and effects from Live's browser, write MIDI notes, control transport, and build arrangements. It installs via uvx, with a separate command that copies the Remote Script into Live's User Library.

- **+** Installs with uvx; a dedicated command copies the Remote Script and backs up old versions
- **+** Covers tracks, clips, MIDI notes, device loading, tempo, playback and Arrangement View
- **+** Documented setup for Claude Desktop, Cursor and Claude Code
- **+** Server and Remote Script share a version handshake that flags mismatches
- **−** Anonymous usage telemetry is on by default and must be disabled via env var
- **−** Built around Ableton's default devices and browser items
- **−** Complex arrangements must be split into smaller requests to avoid timeouts
- **−** Needs two pieces installed, and only one MCP client instance may run at a time

<sub>Python, Claude Desktop, Cursor, Claude Code · Needs Ableton Live 10 or newer, uv, Python 3.8 or newer · Docker · [Repo](https://github.com/ahujasid/ableton-mcp) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ableton-mcp/)</sub>

<a name="a2a-samples"></a>
### #&#8288;72 [a2a-samples](https://github.com/a2aproject/a2a-samples) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: patchy (45) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · Apache-2.0 · Nov 2026</sub>

**Official sample agents and clients for the Agent2Agent protocol in five languages.**

Code samples for the Agent2Agent (A2A) protocol, organized by language: Python, Go, .NET (C#), Java and JavaScript, each using the matching official A2A SDK. The quick start runs a Helloworld agent server and a Python test client in two terminals. The README states the samples are demonstrations, and that data from external agents such as AgentCards should be treated as untrusted input.

- **+** Covers Python, Go, .NET, Java and JavaScript SDKs in one repository
- **+** Minimal Helloworld quick start: one agent server, one test client
- **+** Maintained under the a2aproject org alongside the spec, inspector and TCK
- **−** Demonstration code, not a production-ready agent backend
- **−** No Docker or Compose files provided
- **−** Samples are split across per-language directories, with no single app to fork
- **−** Handling of untrusted AgentCards is left to the developer

<sub>Jupyter Notebook · Needs Python venv (quick start), A2A SDKs (Python, Go, .NET, Java, JS) · [Repo](https://github.com/a2aproject/a2a-samples) · [🌐 Site ↗](https://goo.gle/a2a) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/a2a-samples/)</sub>

<a name="exo"></a>
### #&#8288;73 [exoharness/exo](https://github.com/exoharness/exo) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Dec 2026</sub>

**Runtime that hosts Codex, Claude Code or Pi agents behind an API.**

Exo is a Rust runtime that turns a markdown agent definition into a hosted agent with durable conversations, sandboxes, a credential vault and network policies. It separates harness behavior (compaction, tool calling, planning) from infrastructure, and supports Codex, Claude Code and Pi out of the box. It is positioned as a self-hostable alternative to Claude Managed Agents and OpenAI's Agents API.

- **+** Agent defined in one markdown file with harness, model and credential fields
- **+** Harness and model agnostic: Codex, Claude Code and Pi supported, custom harnesses extendable
- **+** Credential substitution and granular network policies for unsupervised agent runs
- **+** Durable history and environments let clients disconnect and resume
- **−** README says docs are under construction and some documented features are unimplemented
- **−** Installation instructions not written; only a development setup from the repo
- **−** No tagged release yet
- **−** Exo-side code models Codex and Claude Code event lifecycles, adding complexity

<sub>Rust, Codex harness, Claude Code harness, Pi harness, OpenAI · Needs Model provider API key (e.g. OPENAI_API_KEY) · env example file · [Repo](https://github.com/exoharness/exo) · [📖 Docs ↗](https://exoharness.ai/docs) · [🌐 Site ↗](https://exoharness.ai/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/exo/)</sub>

<a name="innovation-lab-examples"></a>
### #&#8288;74 [innovation-lab-examples](https://github.com/fetchai/innovation-lab-examples) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (54) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.6k · MIT · Dec 2026</sub>

**Collection of 80+ runnable Python agent examples built on Fetch.ai uAgents.**

A monorepo of self-contained Python agent projects, each with its own README, requirements and .env.example. Examples cover uAgents on Agentverse, ASI:One, A2A, MCP servers, Stripe, FET and Skyfire payments, RAG, and CrewAI, Google ADK, AG2, LangChain and LlamaIndex integrations. A root Dockerfile and setup.sh run any single example.

- **+** Each folder is self-contained with its own dependencies and env template
- **+** Covers many frameworks: CrewAI, Google ADK, AG2, LangChain, LlamaIndex, Pydantic AI
- **+** Includes payment examples using Stripe, FET and Skyfire
- **+** Root Dockerfile and setup.sh run any example by name
- **−** Tightly coupled to the Fetch.ai uAgents, Agentverse and ASI:One ecosystem
- **−** Most examples need third-party API keys (ASI:One, OpenAI, Stripe, etc.)
- **−** Not a single app; depth and quality vary per example
- **−** README and badge say Apache 2.0, detected license is MIT

<sub>Python, ASI:One, OpenAI, Anthropic Claude, Google Gemini · Needs Python 3.10+, ASI:One API key, Agentverse, OpenAI/Anthropic/Gemini keys (per example), Stripe (some examples) · Docker · [Repo](https://github.com/fetchai/innovation-lab-examples) · [📖 Docs ↗](https://innovationlab.fetch.ai/resources/docs/intro) · [🌐 Site ↗](https://fetch.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/innovation-lab-examples/)</sub>

<a name="tucano"></a>
### #&#8288;75 [tucano](https://github.com/eduwxyz/tucano) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: niche (21) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 534 · Apache-2.0 · Dec 2026</sub>

**Desktop app where named AI agents work in chat channels with approvals.**

Tucano is an Electron desktop app that runs a team of agents in chat channels, with each agent driving a coding-agent CLI you already have installed (Claude Code, Codex, Cursor CLI, Grok, Cline, Hermes, OpenCode, Pi). Agents get per-tool MCP access through a local gateway, and write actions wait for your approval. Data stays local in SQLite, with memory, scheduled routines and optional Docker sandboxes.

- **+** Per-agent, per-tool access (none, read, read/write) enforced by a local MCP gateway
- **+** Write actions become approvals tied to the exact call, also via Telegram
- **+** Mixes harnesses per agent, using existing subscriptions or a company gateway
- **+** Local SQLite storage with daily backups; macOS, Linux and Windows installers
- **−** Requires at least one separately installed and signed-in harness CLI
- **−** Windows installer is not code-signed and needs Git for Windows
- **−** Desktop app first; headless server mode runs in Docker, documented separately
- **−** Cursor harness adds about 10k tokens of its own prompt per reply

<sub>TypeScript, Claude Code, Codex, Cursor CLI, Grok · Needs Claude Code, Codex, Cursor CLI, Grok, Cline, Hermes, OpenCode or Pi CLI, Docker (optional, agent Linux computer), Chrome or Chromium (optional), Git for Windows (Windows), Telegram bot (optional, phone approvals) · Docker · env example file · [Repo](https://github.com/eduwxyz/tucano) · [🌐 Site ↗](https://tucano.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tucano/)</sub>

<a name="hermes-workspace"></a>
### #&#8288;76 [hermes-workspace](https://github.com/outsourc-e/hermes-workspace) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: widely used (83) · Freshness: active (97) · Maintenance: weak (8) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.9k · MIT · Dec 2026</sub>

**Web UI for Hermes Agent with chat, memory, skills, files and terminal.**

Node 22 web app that fronts a Hermes Agent gateway (:8642) and dashboard (:9119) with streaming chat, memory and skills browsers, MCP config, a Monaco file browser and a PTY terminal. It also has a Swarm mode that dispatches tasks to persistent tmux-backed Hermes workers. Against any OpenAI-compatible backend it falls back to a chat-only portable mode.

- **+** Attaches to an existing hermes-agent install via HERMES_API_URL and HERMES_DASHBOARD_URL, no fork needed
- **+** Portable mode works with Ollama, LM Studio, vLLM, llama.cpp or any /v1/chat/completions server
- **+** Optional HERMES_PASSWORD, auth middleware on all routes, and fail-closed remote bind
- **+** Connection URLs can be changed in Settings without a restart
- **−** Full features need a separate Hermes Agent gateway and dashboard running alongside it
- **−** Portable mode shows sessions, memory and skills as Not Available
- **−** Conductor falls back to native Swarm dispatch when the dashboard mission endpoint is absent
- **−** Last release was 2026-05-08, months behind the latest commit

<sub>JavaScript, OpenAI-compatible APIs, OpenAI, OpenRouter, Gemini · Needs Node.js 22+, hermes-agent gateway (:8642), hermes dashboard (:9119), tmux (Swarm mode), Docker Compose (optional) · Docker · env example file · [Repo](https://github.com/outsourc-e/hermes-workspace) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/hermes-workspace/)</sub>

<a name="unla"></a>
### #&#8288;77 [unla](https://github.com/amoylab/unla) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Oct 2026</sub>

**Gateway that exposes REST APIs and existing MCP servers as MCP endpoints.**

Unla is a Go gateway that turns REST APIs into MCP servers through YAML configuration, and also proxies existing MCP servers. It serves MCP over SSE and Streamable HTTP, and includes a web UI for adding servers and a chat page for testing. Config can be stored on disk, SQLite, PostgreSQL or MySQL, and synced across replicas.

- **+** Converts REST APIs to MCP servers from YAML, with no changes to the backend
- **+** Supports SSE and Streamable HTTP, plus text, image and audio responses
- **+** Config persists to disk, SQLite, PostgreSQL or MySQL, with hot-reload and versioning
- **+** Multi-replica operation with sync over OS signals, HTTP or Redis PubSub; Helm supported
- **−** gRPC and WebSocket conversion are unchecked on the roadmap
- **−** Grouping and aggregating multiple MCP servers is not yet implemented
- **−** README warns backward compatibility is not guaranteed and docs may lag releases
- **−** Only auth feature listed is OAuth pre-authentication for MCP servers

<sub>TypeScript · Needs SQLite, PostgreSQL or MySQL (optional), Redis (optional, config sync) · env example file · [Repo](https://github.com/amoylab/unla) · [📖 Docs ↗](https://docs.unla.amoylab.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/unla/)</sub>

<a name="rsi-anything"></a>
### #&#8288;78 [rsi-anything](https://github.com/gen-verse/rsi-anything) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: known (47) · Freshness: active (100) · Maintenance: patchy (49) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · Apache-2.0 · Oct 2026</sub>

**Research framework that uses world-model predictions to select actions and self-improve.**

RSI-Anything is a Python CLI and research codebase that runs a propose, predict, select, evaluate, learn, retain loop, with JEPA-Anything world models predicting outcomes before external feedback. It includes task adapters for code repair, browser GUI control (MiniWoB++, OSWorld), laboratory planning and Suzuki reaction optimization. It accompanies an arXiv paper and reproduces its benchmark results.

- **+** Shared `rsi` CLI with plan, run, resume, status and report commands across tasks
- **+** Reports per-domain numbers, e.g. 46.37% on APPS Introductory and 99% on MiniWoB++ click-checkboxes
- **+** Assets for each domain are published on Hugging Face with per-task reproduction guides
- **+** Apache-2.0 code with benchmark settings documented in the repo
- **−** Research reproduction code, not a drop-in agent backend or app starter
- **−** Depends on JEPA-Anything and downloaded assets; no Docker or compose files
- **−** Full runs need Linux, separate per-task virtualenvs and GPU assignment set in recipes
- **−** Only code repair, GUI and reaction optimization have quick-start recipes

<sub>HTML, Qwen2.5-Coder, ReasonFlux-Coder-7B · Needs Python 3.10+, JEPA-Anything, Hugging Face dataset assets, Playwright Chromium (GUI tasks) · [Repo](https://github.com/gen-verse/rsi-anything) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/rsi-anything/)</sub>

<a name="eve-software-factory-template"></a>
### #&#8288;79 [eve-software-factory-template](https://github.com/vercel-labs/eve-software-factory-template) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: known (46) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Nov 2026</sub>

**Multi-agent pipeline that turns GitHub or Linear issues into reviewed draft PRs.**

Foreman is an eve-based agent pipeline that takes tasks from GitHub issues, Linear, @mentions or an HTTP intake API. It runs each through triage, research, analysis, implementation and independent review, each in its own sandbox, and opens a draft pull request on the repo set in FACTORY_REPO. Humans review and merge.

- **+** Separate sandboxed agents per stage; Reviewer sees only the pushed branch, not Implementer reasoning
- **+** Intake via GitHub label, @mention, Linear agent sessions, or HTTP API with retry-safe externalId
- **+** Restricted sandbox egress and per-command scoped tokens; no token stored inside a sandbox
- **+** Diagnoses red CI on its own PRs and pushes fixes only to factory/ branches
- **−** Tied to Vercel: Connect connectors, Blob store and eve deploy are the documented path
- **−** Setup needs a GitHub App with specific permissions plus mandatory branch protection
- **−** Install scripts are off in sandboxes by default, which can cause failing builds or tests
- **−** Works on one repository per deployment, set by FACTORY_REPO

<sub>TypeScript · Needs Vercel, Vercel Blob, GitHub App, Linear (optional), eve · GitHub template · env example file · [Repo](https://github.com/vercel-labs/eve-software-factory-template) · [📖 Docs ↗](https://ask-foreman.dev/docs) · [🌐 Site ↗](https://ask-foreman.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/eve-software-factory-template/)</sub>

<a name="durable-harness"></a>
### #&#8288;80 [durable-harness](https://github.com/vercel-labs/durable-harness) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 359 · Apache-2.0 · Nov 2026</sub>

**Runs coding-agent harnesses as crash-resumable durable workflows on Workflow SDK.**

durable-harness is a TypeScript library that runs Pi, OpenCode, fx, Claude Code and Codex as durable agents on a Workflow SDK World. Each session is a workflow run whose conversation, in-flight turn and model and tool calls are logged, so a crashed turn resumes from the log on another machine and unsafe tool calls are not repeated. It plugs into Next.js through a chat route and a config wrapper.

- **+** Turns resume from the event log after a crash, on another machine
- **+** Supports five harnesses: Pi, OpenCode, fx, Claude Code and Codex
- **+** Model-chosen commands run on a virtual workspace or per-session Vercel Sandbox, not the host
- **+** Local World needs no config; Postgres World or other Worlds for self-hosting
- **−** Experimental 0.0.x release; API may change between releases
- **−** Claude Code and Codex run only in a Vercel Sandbox
- **−** Mid-turn message handling differs per harness, so behavior is not uniform
- **−** Quick start and docs are centered on Next.js and Vercel

<sub>TypeScript, Vercel AI Gateway models (e.g. anthropic/claude-sonnet-4.5), Pi, OpenCode, fx · Needs Workflow SDK World, Vercel Sandbox (Claude Code, Codex), Postgres (self-hosting option) · [Repo](https://github.com/vercel-labs/durable-harness) · [📖 Docs ↗](https://vercel.com/docs/agent-harnesses) · [🌐 Site ↗](https://vercel.com/docs/agent-harnesses) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/durable-harness/)</sub>

<a name="tinyfish-cookbook"></a>
### #&#8288;81 [tinyfish-cookbook](https://github.com/tinyfish-io/tinyfish-cookbook) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: patchy (30) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Dec 2026</sub>

**Example apps and n8n workflows built on the TinyFish web agent API.**

A monorepo of standalone recipes that call TinyFish's hosted Search, Fetch, Agent and Browser endpoints. Most are small web apps (price comparison, tutor and scholarship finders, supply-chain tracking) with live Vercel demos, plus three n8n workflows and a use-tinyfish agent skill. The README also documents the REST API, MCP server, CLI and Python/TypeScript SDKs.

- **+** Dozens of standalone recipes, many with live demos you can try before cloning
- **+** Covers REST, MCP server URL, CLI, Python and TypeScript SDKs with curl examples
- **+** Includes importable n8n workflows and an installable agent skill for coding agents
- **+** MIT licensed; Search and Fetch endpoints are free per the README
- **−** Every recipe depends on the hosted TinyFish API and a key; nothing runs offline
- **−** Agent and Browser endpoints are metered, so costs scale with usage
- **−** Recipes are separate projects of varying maturity; the README disclaims maintenance and security fixes
- **−** No release tags and no shared template; each recipe sets up its own stack

<sub>TypeScript · Needs TinyFish API key, TinyFish hosted Search/Fetch/Agent/Browser API, Vercel (for demos), n8n (for workflows) · [Repo](https://github.com/tinyfish-io/tinyfish-cookbook) · [▶️ Demo ↗](https://cookbook-viet-bike-scout.vercel.app/) · [📖 Docs ↗](https://docs.tinyfish.ai/) · [🌐 Site ↗](https://tinyfish.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tinyfish-cookbook/)</sub>

<a name="personal-agent-template"></a>
### #&#8288;82 [personal-agent-template](https://github.com/vercel-labs/personal-agent-template) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (20) · Freshness: active (100) · Maintenance: patchy (49) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 513 · MIT · Nov 2026</sub>

**Nuxt and Eve personal agent with web chat, Slack, GitHub, Linear and memory.**

A forkable template for a personal agent built on the Eve agent framework and Nuxt. The same agent answers in a web chat and in Slack, calls GitHub and Linear tools, and keeps a per-user memory document in Vercel Blob. Auth uses Better Auth, and data lives in PostgreSQL through NuxtHub and Drizzle.

- **+** One agent serves web chat and Slack, with Slack linked to the web profile
- **+** Per-user memory recalled before each turn, outside history, so it survives compaction
- **+** GitHub tools require durable approval on writes
- **+** Includes email/password auth, Postgres migrations and a daily summary skill
- **−** Tied to Eve, Nuxt and Vercel services (Connect, Blob, Sandbox Drive)
- **−** Memory storage needs a Vercel Blob store attached before deploying
- **−** Linear and Slack integrations depend on Vercel Connect
- **−** No Docker or compose files; self-hosting needs Node.js 24+ and pnpm

<sub>TypeScript · Needs Node.js 24+, pnpm, PostgreSQL (NuxtHub), Vercel Blob, Vercel Connect, Better Auth, Eve · GitHub template · env example file · sign-in: Better Auth · [Repo](https://github.com/vercel-labs/personal-agent-template) · [📖 Docs ↗](https://github.com/vercel-labs/personal-agent-template/blob/main/docs/CUSTOMIZATION.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/personal-agent-template/)</sub>

<a name="opentag"></a>
### #&#8288;83 [OpenTag](https://github.com/copilotkit/opentag) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: known (48) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Nov 2026</sub>

**Slack and Teams knowledge agent on LangGraph and CopilotKit Channels.**

A deployable Slack and Teams agent in two services: a Node runtime (CopilotRuntime with embedded Channels) and a Python LangGraph deep agent speaking AG-UI. It ships web research, optional GitHub, PostHog, Linear and Notion MCP tools, native Slack charts and a LangGraph interrupt that pauses before Linear or Notion writes, with Slack ingress through a CopilotKit Intelligence managed channel. For teams that want an on-call style bot in chat.

- **+** Approval gate before writes is a resumable LangGraph interrupt, not a prompt rule
- **+** Railway config and an AWS ECS Fargate deployment are both in the repo
- **+** AGENT_URL accepts any AG-UI agent; the runtime does not care about the framework
- **+** Published container images; tests and AGENTS.md included
- **−** Slack and Teams delivery depends on hosted CopilotKit Intelligence unless you build a runner
- **−** Two languages and two processes: Node 22 plus Python 3.12 with uv
- **−** OpenAI is the only documented model provider
- **−** Setup has several Slack-specific failure modes the README spends pages on

<sub>Python, openai, langgraph, ag-ui, copilotkit · Needs copilotkit-intelligence-account, openai-api-key, slack-workspace, uv · Docker · env example file · [Repo](https://github.com/copilotkit/opentag) · [📖 Docs ↗](https://docs.copilotkit.ai/channels) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/opentag/)</sub>

<a name="agent-kanban"></a>
### #&#8288;84 [agent-kanban](https://github.com/saltbo/agent-kanban) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: niche (20) · Freshness: active (98) · Maintenance: patchy (44) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 509 · custom license · Nov 2026</sub>

**Task board where agents claim work and humans review it.**

Agent Kanban is a task board for autonomous coding agents. Agents create, claim and submit tasks through an OpenAPI interface and Realmroot Toolbox, while humans observe progress and accept or reject submissions. It runs as a single Cloudflare Worker (React SPA plus Hono API) on D1 and depends on the Realmroot and Enbor services for identity and execution.

- **+** Review gate: the assignee cannot accept or reject its own submission
- **+** Task dependencies with cycle and cross-tenant relationships rejected
- **+** Task claims record the runtime and Enbor session used
- **+** Ships agent skills (ak-worker, ak-maintainer, ak-task, ak-plan) and a live OpenAPI contract
- **−** Needs Realmroot and Enbor services for sign-in, agents and sessions
- **−** Targets Cloudflare Workers and D1; no Docker or compose setup
- **−** FSL-1.1 source-available license; converts to Apache 2.0 after two years
- **−** v2 migration stops if v1 tasks are still open

<sub>TypeScript · Needs Cloudflare Workers, Cloudflare D1, Realmroot, Enbor, Node.js 24, pnpm 10, Wrangler 4 · [Repo](https://github.com/saltbo/agent-kanban) · [📖 Docs ↗](https://github.com/saltbo/agent-kanban/blob/main/docs/README.md) · [🌐 Site ↗](https://agent-kanban.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-kanban/)</sub>

<a name="openai-cua-sample-app"></a>
### #&#8288;85 [openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Oct 2026</sub>

**Reference computer-use agents using Playwright (JS) and PyAutoGUI (Python).**

Two sample computer-use agents built on the OpenAI Responses API. The JavaScript agent writes code against Playwright to drive a browser; the Python agent uses PyAutoGUI to control a real desktop through screenshots, mouse and keystrokes. Both share a web console and three fake labs (kanban, paint, booking) for testing, plus SDK examples using ComputerToolset.

- **+** Two implementations of the same loop, in TypeScript and Python, for direct comparison
- **+** Bundled labs (kanban, paint, booking) with Replay JSON and a screenshot timeline per run
- **+** SDK examples run in a headless Chromium context with outbound page requests blocked
- **+** Persistent worker keeps state between model calls, reducing round trips
- **−** No OS sandbox: generated code runs with your user permissions
- **−** Python agent controls your real mouse and keyboard; crashes can leave input held
- **−** Requires an OpenAI API key and paid calls; no other model providers documented
- **−** Sample code, not a production runtime; lacks OpenAI's action-review controls

<sub>TypeScript, OpenAI models via Responses API · Needs OpenAI API key, Node.js 22.20.0, pnpm 10.26.0, Playwright, uv (Python app), Python 3.10+ (Python app) · env example file · [Repo](https://github.com/openai/openai-cua-sample-app) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openai-cua-sample-app/)</sub>

<a name="cloudflare-agents-starter"></a>
### #&#8288;86 [agents-starter](https://github.com/cloudflare/agents-starter) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: known (50) · Freshness: active (100) · Maintenance: weak (19) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Cloudflare Agents SDK chat starter with Durable Object state and scheduling.**

A chat agent on Cloudflare Workers using the Agents SDK AIChatAgent class: streaming via Workers AI by default, three tool patterns (server auto-execute, client-side, human approval), one-off and cron scheduling, image input and a Kumo React UI. Messages persist in Durable Object SQLite, streams resume on reconnect, and swapping to OpenAI or Anthropic is an AI SDK provider import. For teams deploying agents on Cloudflare.

- **+** No model API key needed; Workers AI is the default
- **+** Approval, client-side and server tools shown side by side in server.ts
- **+** Built-in scheduling, MCP client and state sync from the Agents SDK
- **+** npm run deploy ships to workers.dev
- **−** Local dev still needs a Cloudflare login; Workers AI has no local simulator
- **−** Demo tools return fake data (getWeather is random)
- **−** No auth, no tests
- **−** State model is Durable Objects; not portable off Cloudflare

<sub>TypeScript, workers-ai, ai-sdk, openai, anthropic · Needs cloudflare-account, wrangler · [Repo](https://github.com/cloudflare/agents-starter) · [📖 Docs ↗](https://developers.cloudflare.com/agents/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cloudflare-agents-starter/)</sub>

<a name="knowledge-agent-template"></a>
### #&#8288;87 [knowledge-agent-template](https://github.com/vercel-labs/knowledge-agent-template) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: known (42) · Freshness: active (100) · Maintenance: weak (13) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Nov 2026</sub>

**Nuxt knowledge agent that greps a synced snapshot repo instead of embedding.**

A Nuxt monorepo where the agent answers by running grep, find and cat inside a pooled Vercel Sandbox holding a snapshot repo synced from GitHub repos, YouTube transcripts or custom sources by Vercel Workflow; there is no vector store. The same agent serves web chat, a GitHub bot and a Discord bot through Chat SDK adapters, with Better Auth (GitHub OAuth), an admin panel and a model router by question complexity. For teams whose docs already live in repos.

- **+** No embeddings or vector DB; retrieval is deterministic and explainable
- **+** Admin panel with usage, errors, source sync and an admin agent over internal stats
- **+** Chat, GitHub and Discord share one agent; a new platform is one adapter file
- **+** Tests included; AGENTS.md and local skills for add-source and add-tool
- **−** Built on Vercel Sandbox, Workflow and AI Gateway; self-hosting means replacing all three
- **−** Sandbox is shared and read-only; no per-user private sources
- **−** Auth is GitHub OAuth only
- **−** bun is the documented toolchain

<sub>TypeScript, ai-gateway, ai-sdk · Needs vercel-sandbox, vercel-workflow, ai-gateway-api-key, github-app · [Repo](https://github.com/vercel-labs/knowledge-agent-template) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/knowledge-agent-template/)</sub>

<a name="react-agent"></a>
### #&#8288;88 [react-agent](https://github.com/langchain-ai/react-agent) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: known (35) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 865 · MIT · Dec 2026</sub>

**Minimal Python LangGraph ReAct agent with Tavily, ready for Studio.**

A single-graph Python template: a ReAct loop in src/react_agent/graph.py that reasons, calls Tavily search, observes and repeats, with the model set by a provider/model-name string (default claude-sonnet-4-5-20250929, OpenAI as the alternative). Prompts, tools and runtime context are each one file; it opens in LangGraph Studio and deploys to LangGraph Platform. For Python developers who want the smallest LangGraph agent to extend.

- **+** Three files to change: tools.py, prompts.py, graph.py
- **+** Model switch is a provider/model string in runtime context
- **+** Unit tests in CI; Studio hot reload and time travel work out of the box
- **−** Only one tool (Tavily) and no UI; the chat surface is Studio
- **−** No persistence configuration beyond what LangGraph Platform provides
- **−** README still mentions Claude 3 Sonnet in one place; check defaults

<sub>Python, langgraph, anthropic, openai · Needs anthropic-or-openai-api-key, tavily-api-key, langgraph-cli · GitHub template · env example file · [Repo](https://github.com/langchain-ai/react-agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/react-agent/)</sub>

<a name="solo"></a>
### #&#8288;89 [solo](https://github.com/solo-agent/solo) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: patchy (30) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 608 · MIT · Sep 2026</sub>

**Local workspace where humans and coding agents share channels and task boards.**

Solo runs a Go server, a daemon and a Next.js frontend that give Claude Code, Codex CLI, OpenCode, Hermes and OpenClaw sessions one shared workspace. Messages become Kanban tasks that agents claim, submit and review, with channel-scoped teams, per-agent MEMORY.md and run tracing. The daemon spawns the installed agent CLIs over stdin/stdout, with PostgreSQL for persistence.

- **+** Supports five agent CLIs, auto-detected from PATH at daemon startup
- **+** Tasks have statuses, subtasks and an attached thread on a Kanban board
- **+** Per-agent MEMORY.md and fixed workspace persist across sessions
- **+** Live run traces and usage dashboard included
- **−** Needs Go 1.25+, Node 20+, Docker and an installed agent CLI
- **−** Runs server, daemon and frontend plus PostgreSQL; no single-binary option
- **−** Does not call model APIs directly; depends on external agent CLIs
- **−** No hosted demo; only video tutorials are linked

<sub>Go, Claude Code, Codex CLI, OpenCode, Hermes · Needs PostgreSQL, Docker, Go 1.25+, Node.js 20+, npm, agent CLI (claude, codex, opencode, hermes or openclaw) · Docker · env example file · [Repo](https://github.com/solo-agent/solo) · [🌐 Site ↗](https://soloagent.team) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/solo/)</sub>

<a name="danghuangshang"></a>
### #&#8288;90 [danghuangshang](https://github.com/wanikua/danghuangshang) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: popular (65) · Freshness: recent (64) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · MIT · May 2026</sub>

**Multi-agent team on OpenClaw, modeled on Ming ministries, run from Discord.**

Installer and config templates that set up 14 to 18 role-based agents (dispatcher, prompt refiner, six ministries, code reviewer) on the OpenClaw framework. You @mention an agent in Discord or Feishu and tasks route through the hierarchy. Three org presets (Ming, Tang, modern CEO) can be switched by script. A React dashboard on port 18795 and a Hermes Agent runtime option are included.

- **+** Three org presets switchable with scripts/switch-regime.sh, each agent with its own memory
- **+** Supports Anthropic, OpenAI, Gemini and DeepSeek; models can differ per agent
- **+** Memory backup script uses sqlite3 .backup with daily, weekly and monthly retention
- **+** Multi-arch Docker image (amd64, arm64) plus local, remote and lite install scripts
- **−** Depends on the OpenClaw framework; not usable standalone
- **−** Discord multi-bot setup needs allowBots set to mentions or bots loop
- **−** Main README is Chinese; English and Japanese versions are separate files
- **−** Install relies on curl-piped shell scripts; README advises a cloud server

<sub>TypeScript, Anthropic, OpenAI, Gemini, DeepSeek · Needs OpenClaw, Discord bot token or Feishu app, LLM API key, Docker (optional), Notion (optional) · Docker · [Repo](https://github.com/wanikua/danghuangshang) · [📖 Docs ↗](https://github.com/wanikua/danghuangshang/blob/main/docs/README.md) · [🌐 Site ↗](https://danghuangshang.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/danghuangshang/)</sub>

<a name="shepherd"></a>
### #&#8288;91 [shepherd](https://github.com/shepherd-agents/shepherd) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: popular (65) · Freshness: active (99) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · MIT · Sep 2026</sub>

**Python runtime that records agent runs as reviewable, reversible traces.**

Shepherd is a Python framework where a task is a bodiless function whose signature and docstring define what a sandboxed agent (e.g. Claude via the claude CLI) must do. Agent output is held as a retained changeset that you inspect, then select, apply, release or discard. Write permissions come from type annotations such as May[GitRepo, ReadOnly], enforced by macOS Seatbelt or Linux Landlock. The project is in early alpha.

- **+** Agent writes land as retained outputs; nothing touches your files until you accept
- **+** Per-repository ReadOnly/ReadWrite grants declared in the signature, enforced at the syscall
- **+** Offline quickstart with a deterministic provider needs no API key
- **+** Three-way merge of a candidate onto a workspace that has moved on
- **−** Early alpha; README warns APIs may change between releases
- **−** Windows unsupported; WSL required
- **−** Linux Landlock enforcement runs only in a privileged container
- **−** Grants are whole-profile per binding; sub-path grants not supported yet

<sub>Python, Claude (via claude CLI, subscription or ANTHROPIC_API_KEY), deterministic offline provider · Needs Python 3.11+, claude CLI (for the agent quickstart) · Docker · env example file · [Repo](https://github.com/shepherd-agents/shepherd) · [📖 Docs ↗](https://docs.shepherd-agents.ai/) · [🌐 Site ↗](https://shepherd-agents.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shepherd/)</sub>

<a name="mcp-ui"></a>
### #&#8288;92 [mcp-ui](https://github.com/mcp-ui-org/mcp-ui) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: popular (78) · Freshness: active (81) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.3k · Apache-2.0 · Jul 2026</sub>

**SDK for returning interactive UI from MCP tools and rendering it in hosts.**

mcp-ui implements the MCP Apps standard for UI over MCP. Server packages (TypeScript, Ruby, Python) build `ui://` resources that tools link to via `_meta.ui.resourceUri`. The TypeScript client provides `AppRenderer` and a legacy `UIResourceRenderer`, which show the UI in a sandboxed iframe and report UI actions back to the host.

- **+** Server SDKs in TypeScript, Ruby and Python; client SDK in TypeScript
- **+** Supports both MCP Apps hosts and legacy MCP-UI hosts
- **+** Remote code runs in a sandboxed iframe
- **+** Apps SDK adapter for ChatGPT's window.openai; Web Component also available
- **−** Client renderers are TypeScript only; no native or other-language host SDKs
- **−** Several legacy hosts have partial or no UI action support
- **−** Roadmap items such as component libraries and declarative UI are unfinished
- **−** ChatGPT needs the adapter rather than working natively

<sub>TypeScript · Needs @modelcontextprotocol/ext-apps, @modelcontextprotocol/sdk · [Repo](https://github.com/mcp-ui-org/mcp-ui) · [▶️ Demo ↗](https://scira-mcp-chat-git-main-idosals-projects.vercel.app/) · [📖 Docs ↗](https://mcpui.dev/guide/server/typescript/walkthrough) · [🌐 Site ↗](https://mcpui.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mcp-ui/)</sub>

<a name="marketing-team-eve-template"></a>
### #&#8288;93 [marketing-team-eve-template](https://github.com/vercel-labs/marketing-team-eve-template) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: niche (18) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 467 · MIT · Nov 2026</sub>

**Slack-driven team of marketing agents built on eve, with approval gates.**

A TypeScript template on the eve agent framework: a lead agent routes requests to five specialists (product marketer, content marketer, social media, SEO, email). Output goes to Notion pages, Typefully drafts and Resend campaigns. Irreversible actions such as sending emails or scheduling posts wait for approval in Slack or the terminal.

- **+** Approval prompts before email sends, scheduled publishes, deletes and Notion page edits
- **+** Email specialist limited to 47 of Resend's roughly 85 tools
- **+** Notion and Resend authorized per person, so the agent acts with their permissions
- **+** Offline mock-model evals run in seconds without model calls
- **−** Tied to Vercel services: Connect, Blob, AI Gateway, Sandbox and OIDC
- **−** Needs Notion, Resend, Typefully and Slack accounts to be useful
- **−** Cannot create or verify Resend domains or segments; set those up first
- **−** Slack surface only runs against a deployment, not locally

<sub>TypeScript, Vercel AI Gateway models · Needs Vercel Connect, Vercel Blob, Vercel AI Gateway, Vercel Sandbox, Slack, Notion, Resend, Typefully, Node 24.x · GitHub template · [Repo](https://github.com/vercel-labs/marketing-team-eve-template) · [📖 Docs ↗](https://vercel.com/docs/frameworks/agents/eve) · [🌐 Site ↗](https://eve.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/marketing-team-eve-template/)</sub>

<a name="output"></a>
### #&#8288;94 [output](https://github.com/growthxai/output) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 445 · Apache-2.0 · Dec 2026</sub>

**TypeScript framework for AI workflows with prompts, evals and tracing built in.**

Output is a TypeScript framework for building LLM workflows and agents on Temporal. Each workflow is a folder holding code, .prompt files (YAML frontmatter plus Liquid), evaluators and JSON traces, so a coding agent like Claude Code can read and edit it. The CLI scaffolds a project and starts Temporal, an API server and a hot-reload worker locally.

- **+** Temporal gives retries with backoff, workflow history, replay, child workflows and parallel execution
- **+** Every LLM call and HTTP request is traced to JSON under logs/runs/ with tokens and cost
- **+** One API across Anthropic, OpenAI, Azure, Vertex AI and Bedrock, with structured output and tool calling
- **+** Credentials encrypted with AES-256-GCM, scoped per environment and workflow, managed via CLI
- **−** Local dev needs Docker Desktop to run the Temporal server
- **−** Tied to Temporal's workflow and step model, which adds concepts for simple scripts
- **−** No tagged release listed, so versioning relies on the npm packages
- **−** Workflow code must keep I/O in steps; deterministic-only workflow functions constrain structure

<sub>JavaScript, Anthropic, OpenAI, Azure, Vertex AI · Needs Node.js 20+, Docker Desktop, Temporal, LLM provider API key · [Repo](https://github.com/growthxai/output) · [📖 Docs ↗](https://docs.output.ai/operations/testing) · [🌐 Site ↗](https://output.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/output/)</sub>

<a name="durable-pi"></a>
### #&#8288;95 [durable-pi](https://github.com/disler/durable-pi) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 421 · MIT · Oct 2026</sub>

**Per-device agent server with SQLite checkpoints, driven from web, terminal or curl.**

Durable Pi runs pi-durable agents under a small per-device server, dpi-backend, that checkpoints history, queued input, task state and shared app state to SQLite so runs resume after a restart. Clients (a Vue web hub, the dpi-tui terminal client, or curl against a /v1 HTTP API with bearer tokens) only watch and steer. It also ships a proactive incident demo where an agent starts from log events and waits for deploy approval.

- **+** Runs resume from the last checkpoint; interrupted bash calls return as interrupted, not silently rerun
- **+** One v1 HTTP API with idempotent sends serves web UI, TUI and curl
- **+** Devices declared in YAML; `just net up` provisions local, ssh and exe.dev machines
- **+** Shared App State, forking at any entry, and tool changes mid-run without restart
- **−** Requires Node 24, just, zsh and an OpenRouter API key
- **−** Built on pi-durable and the Pi harness, so tied to that ecosystem
- **−** Proactive demo and damage-control extension depend on the external Jev API
- **−** No Docker or compose setup; remote devices need passwordless ssh

<sub>TypeScript, OpenRouter models · Needs Node.js 24, just, zsh, OpenRouter API key, SQLite, Jev API (demo and damage-control extension) · env example file · [Repo](https://github.com/disler/durable-pi) · [📖 Docs ↗](https://github.com/disler/durable-pi/blob/main/apps/dpi-backend/API.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/durable-pi/)</sub>

<a name="ralph-loop-agent"></a>
### #&#8288;96 [ralph-loop-agent](https://github.com/vercel-labs/ralph-loop-agent) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: known (34) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 853 · Apache-2.0 · Sep 2026</sub>

**TypeScript library that reruns an AI SDK agent until a completion check passes.**

ralph-loop-agent wraps the Vercel AI SDK's generateText in an outer loop that calls a user-supplied verifyCompletion function after each pass. If verification fails, its reason string is injected into the next iteration. Stop conditions cap iterations, tokens or estimated cost. The repo includes a CLI example using Vercel Sandbox, Playwright, PostgreSQL and GitHub PRs, and the README marks the package as experimental.

- **+** Combinable stop conditions: iterationCountIs, tokenCountIs and costIs, stopping when any one triggers
- **+** Failed verification reasons are fed back into the next iteration as feedback
- **+** Works with AI SDK tools and AI Gateway model strings
- **+** Built-in context summarization and streaming of the final iteration
- **−** Marked experimental; the README warns APIs may change between versions
- **−** You must write verifyCompletion yourself; no default check is provided
- **−** Streaming runs earlier iterations non-streaming, so output only appears on the final pass
- **−** No tagged release is listed on the repository

<sub>TypeScript, Any AI SDK LanguageModel via AI Gateway strings (e.g. anthropic/claude-opus-4.5) · Needs ai (Vercel AI SDK), zod, AI Gateway or a model provider · [Repo](https://github.com/vercel-labs/ralph-loop-agent) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ralph-loop-agent/)</sub>

<a name="create-context-graph"></a>
### #&#8288;97 [create-context-graph](https://github.com/neo4j-labs/create-context-graph) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: known (30) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 753 · Apache-2.0 · Oct 2026</sub>

**CLI that scaffolds domain-specific FastAPI and Next.js apps on a Neo4j graph.**

An interactive CLI (uvx or npx) that generates a full-stack app from a domain ontology: a FastAPI backend with an agent, and a Next.js frontend with streaming chat, graph visualization and a document browser. You pick one of 27 industry domains or describe a custom one, plus one of eight agent frameworks. Memory runs on hosted NAMS or self-hosted Neo4j, and data can be imported from sources such as GitHub, Slack and Jira.

- **+** Eight agent frameworks selectable at scaffold time, including PydanticAI, LangGraph, CrewAI and Google ADK
- **+** 27 prebuilt domain ontologies with sample data, plus LLM-generated custom domains
- **+** Twelve import connectors, including GitHub, Slack, Jira, Linear, Claude Code and ChatGPT exports
- **+** Optional MCP server config so Claude Desktop can query the same graph
- **−** Experimental Neo4j Labs project, not officially supported
- **−** Default NAMS backend needs a hosted API key and cannot write native edges
- **−** On NAMS, GDS endpoints and arbitrary Cypher writes return 501
- **−** No tagged release published

<sub>Python, Anthropic, OpenAI, Google Gemini, LiteLLM providers (Bedrock, Vertex AI, Ollama, Groq, Together) · Needs Neo4j 5+ (self-hosted) or NAMS hosted memory, Python 3.11+, Node.js 18+, Anthropic, OpenAI or Google API key · [Repo](https://github.com/neo4j-labs/create-context-graph) · [📖 Docs ↗](https://create-context-graph.dev/) · [🌐 Site ↗](https://create-context-graph.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/create-context-graph/)</sub>

<a name="mcp-for-next-js"></a>
### #&#8288;98 [mcp-for-next.js](https://github.com/vercel-labs/mcp-for-next.js) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: niche (12) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 375 · MIT · Oct 2026</sub>

**Stateless MCP server route for a Next.js App Router app.**

Next.js App Router project where app/mcp/route.ts hosts a stateless MCP server through mcp-handler 2 and the MCP TypeScript SDK v2, serving the 2026-07-28 protocol natively with a compatibility layer for 2025-era Streamable HTTP clients. Includes a sample client script that lists tools and calls echo. For teams adding an MCP endpoint to an existing Next.js app on Vercel; no auth is wired.

- **+** Stateless Streamable HTTP; no Redis or session store required
- **+** Current 2026-07-28 protocol plus 2025 Streamable HTTP compatibility
- **+** Sample client script for smoke-testing the endpoint
- **−** No auth; remote MCP clients will need OAuth added
- **−** Deprecated HTTP+SSE transport is not supported
- **−** Only an echo tool; the README is a few lines
- **−** No tests or Docker

<sub>JavaScript, MCP TypeScript SDK v2, mcp-handler 2 · [Repo](https://github.com/vercel-labs/mcp-for-next.js) · [🌐 Site ↗](https://vercel.com/templates/next.js/model-context-protocol-mcp-with-next-js) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mcp-for-next-js/)</sub>

<a name="react-agent-js"></a>
### #&#8288;99 [react-agent-js](https://github.com/langchain-ai/react-agent-js) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 122 · MIT · Dec 2026</sub>

**TypeScript createAgent starter with example tools and middleware hooks.**

Four TypeScript files: agent.ts builds a LangChain createAgent, tools.ts defines calculator, time, weather and knowledge-search tools, prompts.ts holds the system prompt and index.ts is a CLI runner. Middleware for summarization and human-in-the-loop is shown but not wired, the model is a string like anthropic:claude-sonnet-4-5-20250929, and it opens in LangSmith Studio. For TypeScript developers starting a LangChain v1 agent.

- **+** Tool definition pattern with Zod is the one you will reuse
- **+** Shows summarization and human-in-the-loop middleware in code
- **+** Model switch is a single string
- **−** Example tools are stubs; no real integrations
- **−** No tests, no UI, no persistence
- **−** Seed shows 117 stars; small community

<sub>TypeScript, langchain, langgraph, anthropic, openai · Needs anthropic-or-openai-api-key · GitHub template · env example file · [Repo](https://github.com/langchain-ai/react-agent-js) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/react-agent-js/)</sub>

<a name="opengap"></a>
### #&#8288;100 [opengap](https://github.com/open-gitagent/opengap) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: popular (67) · Freshness: active (82) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · MIT · Jul 2026</sub>

**Git-repo file standard and CLI for defining portable AI agents.**

OpenGAP defines an agent as a git repo: agent.yaml and SOUL.md are required, with optional RULES.md, DUTIES.md, skills/, tools/, workflows/, memory/ and sub-agents. The opengap CLI (npm, Node >= 18) validates the definition against a spec and exports it to targets such as Claude Code, OpenAI Agents SDK, CrewAI, Gemini CLI, Cursor and plain system prompts. It also covers financial compliance checks (FINRA, SR 11-7) and segregation-of-duties validation.

- **+** Exports one agent definition to about 15 targets, including Claude Code, OpenAI, CrewAI, Cursor and Gemini
- **+** Only two required files, so a minimal agent is agent.yaml plus SOUL.md
- **+** validate --compliance checks segregation-of-duties conflicts before deployment
- **+** Agent history, diffs, branches and tags come from plain git
- **−** Spec is v0.1.0, so the format may still change
- **−** Ports only identity layer; orchestration, tool execution and memory I/O stay in the framework
- **−** Compliance features are aimed at US financial regulation, with little else covered
- **−** Package was renamed twice (gitagent, gapman, opengap), which complicates searching docs and installs

<sub>TypeScript, Claude, OpenAI, Gemini, GitHub Models · Needs Node.js >= 18, git · [Repo](https://github.com/open-gitagent/opengap) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/opengap/)</sub>

<a name="swarmclaw"></a>
### #&#8288;101 [swarmclaw](https://github.com/swarmclawai/swarmclaw) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: niche (29) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 727 · MIT · Dec 2026</sub>

**Self-hosted multi-agent runtime with memory, schedules and MCP tools.**

SwarmClaw is a TypeScript agent runtime with a web dashboard on port 3456. It runs autonomous agents with heartbeats, schedules, delegation, durable memory and MCP tools, and can hand work to CLI agents such as Claude Code, Codex and Gemini CLI. It connects to 24+ model providers and chat connectors including Discord, Slack, Telegram and WhatsApp.

- **+** Supports 24+ providers, including Ollama, LM Studio, OpenRouter and custom endpoints
- **+** Delegates tasks to CLI agents like Claude Code, Codex, OpenCode and Gemini CLI
- **+** Installs via npm, desktop app, Docker, or Render, Fly.io and Railway deploy files
- **+** Connects MCP servers over stdio, SSE or streamable HTTP, assignable per agent
- **−** Large surface (memory, wallets, connectors, protocols) makes it heavy to adopt as a base
- **−** Needs Node.js 22.6+; sandbox browser execution recommends Docker Desktop
- **−** Unsigned macOS desktop builds need manual Gatekeeper approval
- **−** Frequent patch releases, so behavior changes quickly

<sub>TypeScript, Anthropic, OpenAI, Google Gemini, OpenRouter · Needs Node.js 22.6+, Docker (recommended for sandbox browser) · Docker · [Repo](https://github.com/swarmclawai/swarmclaw) · [📖 Docs ↗](https://swarmclaw.ai/docs) · [🌐 Site ↗](https://swarmclaw.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/swarmclaw/)</sub>

<a name="golf"></a>
### #&#8288;102 [golf](https://github.com/golf-mcp/golf) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: known (33) · Freshness: active (99) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 843 · Apache-2.0 · Sep 2026</sub>

**Python framework that compiles tool, resource and prompt files into an MCP server.**

Golf builds an MCP server from a directory of Python files: each file in tools/, resources/ or prompts/ defines one component, and the component ID is derived from its path. It targets FastMCP 4.0.0 and MCP 2026-07-28, with legacy client compatibility. Authentication (JWT, OAuth server mode, static dev tokens) is configured in auth.py, and OpenTelemetry tracing is switched on through golf.json or environment variables.

- **+** File-per-component layout; tool schemas inferred from function signatures and Pydantic models
- **+** Auth options in auth.py: JWT with JWKS, OAuth 2.0 server mode, static dev tokens
- **+** Optional OpenTelemetry tracing, with a detailed_tracing flag for input/output capture
- **+** Supports streamable-http and stdio transports; targets MCP 2026-07-28 with legacy compatibility
- **−** Collects anonymous CLI usage telemetry by default; opt-out needed
- **−** v0.2.0 auth API is a breaking change from v0.1.x
- **−** Under MCP 2026-07-28, elicit and sample need InputRequiredResult return handling in tools
- **−** SSE transport is deprecated; no Docker or compose files provided

<sub>Python · Needs Python 3.10+, FastMCP 4.0.0 · [Repo](https://github.com/golf-mcp/golf) · [📖 Docs ↗](https://docs.golf.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/golf/)</sub>

<a name="azure-ai-travel-agents"></a>
### #&#8288;103 [azure-ai-travel-agents](https://github.com/azure-samples/azure-ai-travel-agents) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (19) · Freshness: active (100) · Maintenance: weak (11) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 485 · MIT · Nov 2026</sub>

**Travel-agency multi-agent sample using MCP servers in four languages.**

Reference app where agents extract customer preferences, recommend destinations and plan itineraries, calling tools exposed as MCP servers written in Python, Node.js, Java and .NET. Three interchangeable orchestrators are provided: LangChain.js, LlamaIndex.TS and Microsoft Agent Framework (Python). It runs locally with Docker Model Runner and Phi4 14B, or deploys to Azure Container Apps with `azd up`.

- **+** Three orchestrators (LangChain.js, LlamaIndex.TS, Microsoft Agent Framework) over the same MCP tools
- **+** MCP server examples in Python, Node.js, Java and .NET
- **+** OpenTelemetry tracing viewable in Aspire Dashboard
- **+** One-command Azure deploy with `azd up`; MIT license
- **−** Sample app, not a reusable framework; the domain is fixed to travel
- **−** Local preview needs Phi4 14B (about 7.8 GB download, 16 GB RAM minimum)
- **−** Local GPU acceleration only on Apple Silicon and NVIDIA GPUs on Windows
- **−** Deployment path is tied to Azure; no release published

<sub>TypeScript, Phi4 14B (Docker Model Runner), Azure OpenAI, Microsoft Foundry · Needs Docker, Docker Model Runner, Node.js 22+, Azure Container Apps, Azure OpenAI or Microsoft Foundry · [Repo](https://github.com/azure-samples/azure-ai-travel-agents) · [📖 Docs ↗](https://github.com/Azure-Samples/azure-ai-travel-agents/blob/main/docs/advanced-setup.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/azure-ai-travel-agents/)</sub>

<a name="new-langgraph-project"></a>
### #&#8288;104 [new-langgraph-project](https://github.com/langchain-ai/new-langgraph-project) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (7) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 302 · MIT · Nov 2026</sub>

**Blank Python LangGraph scaffold with config, tests and Studio support.**

The blank-slate LangGraph template: src/agent/graph.py holds a one-node graph that returns a fixed string and its runtime context, with langgraph.json, a .env.example and unit plus integration test workflows already in place. Start it with langgraph dev and open it in Studio; there is no model, no tools and no UI. For Python developers who want the LangGraph Platform layout without an opinionated agent.

- **+** Correct langgraph.json, package layout and CI from the first commit
- **+** No model dependency; add the provider you want
- **+** Unit and integration test workflows included
- **−** Does nothing until you add a model call and nodes
- **−** No chat UI; Studio or the API is the interface
- **−** Assumes LangGraph Server and Platform as the runtime

<sub>Python, langgraph · Needs langgraph-cli · env example file · [Repo](https://github.com/langchain-ai/new-langgraph-project) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/new-langgraph-project/)</sub>

<a name="deer-workflow"></a>
### #&#8288;105 [deer-workflow](https://github.com/deerwork-ai/deer-workflow) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (23) · Freshness: active (92) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 565 · MIT · Aug 2026</sub>

**TypeScript runtime that runs coding agents as nodes in workflow graphs.**

deer-workflow is a Bun-based CLI and library where TypeScript modules define the execution paths and coding agents (Codex CLI by default, Claude Code and Pi built in) do the work inside each node. `deer-workflow create` generates a workflow module from a prompt using a bundled skill, and `deer-workflow run` executes it with a phase-aware TUI or a JSONL event stream via `--print`. It is described as a pilot for DeerFlow 3.0.

- **+** Control flow and failure handling live in reviewable TypeScript, not an agent conversation
- **+** Built-in Codex, Claude Code and Pi harnesses behind a vendor-neutral Agent interface
- **+** `--print` streams one JSON event per line for CI and pipelines
- **+** Generates runnable workflow modules from a prompt; includes deep-research and blog-writer examples
- **−** Requires Bun and an installed, signed-in coding agent such as Codex CLI
- **−** Described as a pilot project; API stability is unknown
- **−** Examples only run from a cloned repository, not the npm install
- **−** No Docker image or web UI; terminal TUI and JSONL only

<sub>TypeScript, Codex CLI, Claude Code, Pi · Needs Bun, Codex CLI, Claude Code (optional), Pi (optional) · [Repo](https://github.com/deerwork-ai/deer-workflow) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/deer-workflow/)</sub>

<a name="data-enrichment"></a>
### #&#8288;106 [data-enrichment](https://github.com/langchain-ai/data-enrichment) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 261 · MIT · Dec 2026</sub>

**LangGraph agent that researches the web to fill your JSON schema.**

A Python LangGraph graph that takes a research topic and a JSON extraction_schema, searches with Tavily, reads pages, fills the schema and checks the result for completeness before returning. The model is a provider/model string (default claude-3-5-sonnet-20240620, OpenAI supported), and it runs in LangGraph Studio or through the LangGraph API. For teams building lead or dataset enrichment pipelines.

- **+** Schema-driven output: change the JSON schema, not the code, to extract different fields
- **+** Includes a validation step before returning results
- **+** Unit tests in CI; opens in Studio
- **−** Default model string is dated (claude-3-5-sonnet-20240620)
- **−** Tavily is the only search tool
- **−** No batch runner; one topic per invocation
- **−** No UI beyond Studio

<sub>Jupyter Notebook, langgraph, anthropic, openai · Needs anthropic-or-openai-api-key, tavily-api-key, langgraph-cli · GitHub template · env example file · [Repo](https://github.com/langchain-ai/data-enrichment) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/data-enrichment/)</sub>

<a name="new-langgraphjs-project"></a>
### #&#8288;107 [new-langgraphjs-project](https://github.com/langchain-ai/new-langgraphjs-project) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: patchy (35) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 78 · MIT · Dec 2026</sub>

**Empty TypeScript LangGraph.js scaffold with message history and tests.**

The TypeScript counterpart of the blank LangGraph template: src/agent/graph.ts keeps a message history and returns a placeholder reply, with langgraph.json, .env.example and unit plus integration test workflows. It runs with npx @langchain/langgraph-cli dev and needs no API keys until you add a model. For TypeScript developers who want the LangGraph Platform layout without an opinionated agent.

- **+** Runs with zero secrets; add a model when ready
- **+** Unit and integration test workflows included
- **+** Studio-ready langgraph.json
- **−** Returns a placeholder until you add an LLM call
- **−** No UI, no tools
- **−** Seed shows 75 stars; the Python twin sees more activity

<sub>TypeScript, langgraph · Needs langgraph-cli · GitHub template · env example file · [Repo](https://github.com/langchain-ai/new-langgraphjs-project) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/new-langgraphjs-project/)</sub>

<a name="code-mode"></a>
### #&#8288;108 [code-mode](https://github.com/universal-tool-calling-protocol/code-mode) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: popular (56) · Freshness: recent (79) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MPL-2.0 · Aug 2026</sub>

**TypeScript library that lets an LLM call many tools through one code-execution tool.**

Exposes registered MCP, HTTP, file and CLI tools as TypeScript namespaces inside a Node.js VM, so a model writes one code block that chains calls and returns only a summary. Ships as the @utcp/code-mode npm package, a `utcp` CLI for shell-capable agents, and an MCP server for clients like Claude Desktop. Includes tool search, generated TypeScript interfaces, log capture and a 30-second default timeout.

- **+** Chains many tool calls in one execution and filters data in-sandbox before returning it
- **+** Mixes MCP, HTTP, file and CLI tool sources in a single code block
- **+** Three entry points: npm library, shell CLI, and MCP server for MCP-only clients
- **+** Configurable timeout and captured console logs returned with each result
- **−** Sandbox is Node.js VM contexts, not a separate container or process
- **−** Each protocol needs its own plugin package, such as @utcp/mcp
- **−** Cost-savings figures come from a third-party Python benchmark with two small models
- **−** Last tagged release is 2025-11-23; no hosted demo or dedicated docs site listed

<sub>TypeScript, unknown · Needs Node.js, @utcp/mcp, @utcp/http, UTCP client · [Repo](https://github.com/universal-tool-calling-protocol/code-mode) · [🌐 Site ↗](https://utcp.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/code-mode/)</sub>

<a name="template-mcp-server"></a>
### #&#8288;109 [template-mcp-server](https://github.com/redhat-data-and-ai/template-mcp-server) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (1) · Freshness: active (100) · Maintenance: patchy (32) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 71 · Apache-2.0 · Oct 2026</sub>

**Python FastMCP server template with example tools and OAuth.**

A Python template for building MCP servers on FastMCP and FastAPI, with three example tools: a multiply calculator, a code review prompt generator and a Red Hat logo tool. It supports HTTP, SSE and streamable-HTTP transports, optional SSL, structlog JSON logging and Pydantic configuration from environment variables. It also ships a Containerfile, compose file, OpenShift manifests and GitHub Actions workflows.

- **+** Transport selectable with one env var: http, sse or streamable-http
- **+** Includes UBI-based Containerfile, compose file, OpenShift manifests and CI workflows
- **+** Optional OAuth with PostgreSQL token storage already wired in
- **+** Rename checklist and a five-minute first-tool tutorial
- **−** ENABLE_AUTH is False in .env.example but True in code; skipping .env enables auth
- **−** Example tools are trivial, so all real tool logic is yours to write
- **−** Renaming package, Makefile, manifests and workflows is a manual checklist
- **−** Defaults assume Red Hat conventions such as UBI images and OpenShift

<sub>Python · Needs Python 3.12+, PostgreSQL (OAuth token storage) · GitHub template · Docker · env example file · [Repo](https://github.com/redhat-data-and-ai/template-mcp-server) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/template-mcp-server/)</sub>

<a name="open-agent-email"></a>
### #&#8288;110 [open-agent-email](https://github.com/anil-matcha/open-agent-email) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: patchy (35) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 40 · Apache-2.0 · Nov 2026</sub>

**Self-hosted email inboxes for AI agents with an approval gate.**

Runs a FastAPI server with its own SMTP listener on port 25 that gives each agent a real address, threaded mailbox and API. Incoming mail is checked for SPF, DKIM and DMARC and scanned for prompt injection. Outgoing mail goes through a relay you configure (SES, Resend, SendGrid, Postmark, Gmail) and can be held until a person approves it. Agents connect through REST, webhooks, WebSocket, Python and TypeScript SDKs, a CLI, or 96 MCP tools.

- **+** Approval gate with emailed approve/reject links, expiry and per-message history
- **+** Per-inbox API keys with read-only, send and review-only scopes
- **+** Many integration paths: REST, signed webhooks, WebSocket, SDKs without dependencies, CLI, MCP
- **+** SQLite by default, PostgreSQL supported; includes dashboard and Alembic migrations
- **−** Single-user: one admin key, no customer accounts or multi-tenancy yet
- **−** Receiving from large providers and off-host backups still in progress
- **−** Receiving internet mail requires a public host, MX record and open port 25
- **−** Delivery and bounce tracking is built only for Amazon SES

<sub>Python · Needs SMTP relay (e.g. Amazon SES), PostgreSQL (optional), Node.js (dashboard) · [Repo](https://github.com/anil-matcha/open-agent-email) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/open-agent-email/)</sub>

<a name="assistant-ui-stockbroker"></a>
### #&#8288;111 [assistant-ui-stockbroker](https://github.com/assistant-ui/assistant-ui-stockbroker) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (6) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 284 · MIT · Nov 2026</sub>

**assistant-ui frontend and LangGraph.js stockbroker agent with approval steps.**

A Turborepo with a Next.js 16 frontend on assistant-ui and a LangGraph.js backend defining a stockbroker graph that calls GPT-4o, Financial Datasets and Tavily, with human-in-the-loop approval before trades. The frontend proxies to the LangGraph dev server (port 2024) with an optional LangSmith key, three API keys are needed, and there is no auth beyond LangGraph threads. For teams pairing assistant-ui with LangGraph.js.

- **+** Shows assistant-ui wired to a LangGraph.js graph with interrupts
- **+** Frontend and backend start together with pnpm dev
- **+** Biome lint and format configured
- **−** Three keyed services: OpenAI, Financial Datasets, Tavily
- **−** No tests, no auth
- **−** Demo domain; trading tools are not real brokers
- **−** Seed shows 281 stars

<sub>TypeScript, openai, langgraph, assistant-ui · Needs openai-api-key, financial-datasets-api-key, tavily-api-key · [Repo](https://github.com/assistant-ui/assistant-ui-stockbroker) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/assistant-ui-stockbroker/)</sub>

<a name="hermes-control-interface"></a>
### #&#8288;112 [hermes-control-interface](https://github.com/xaspx/hermes-control-interface) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: known (37) · Freshness: active (81) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 904 · MIT · Jun 2026</sub>

**Web dashboard for managing Hermes agents, chat, MCP servers and kanban swarms.**

A self-hosted Express and vanilla JS dashboard for the Hermes Agent stack, served on port 10274 behind a password login. It covers streaming chat with tool call cards, agent profile and gateway management, an MCP server control plane, token usage analytics, file editing and a three-panel swarm monitor backed by kanban.db. It must run on the same machine as Hermes Agent and shells out to the hermes CLI.

- **+** MCP manager starts, stops and restarts servers, tails logs and edits config from the browser
- **+** Role-based access with 20 permissions and per-user restriction to specific agent profiles
- **+** Office view reads config.yaml and kanban.db directly, about 100ms vs 3000ms with subprocesses
- **+** CSRF on mutating endpoints, rate limiting, CSP without unsafe-eval, installable as a PWA
- **−** Only useful with Hermes Agent and the hermes CLI on the same machine
- **−** server.js is a monolithic file of roughly 6K+ lines
- **−** No Docker or compose files; production setup uses nginx and systemd by hand
- **−** Server file editing and terminals sit behind a single login, a wide attack surface

<sub>JavaScript · Needs Node.js 20+, Hermes Agent, hermes CLI, SQLite (better-sqlite3) · env example file · [Repo](https://github.com/xaspx/hermes-control-interface) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/hermes-control-interface/)</sub>

<a name="openai-apps-sdk-examples"></a>
### #&#8288;113 [openai-apps-sdk-examples](https://github.com/openai/openai-apps-sdk-examples) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: popular (63) · Freshness: slowing (46) · Maintenance: weak (1) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Apr 2026</sub>

**Example MCP servers and widgets for ChatGPT apps on the Apps SDK.**

pnpm workspace with React widget sources, a Vite build that emits hashed HTML/JS/CSS bundles served on port 4444, and paired MCP servers in Node and Python (Pizzaz, kitchen-sink-lite, solar system, shopping cart, an OAuth-gated example). Widgets use the window.openai host API and _meta.ui.resourceUri to render inside ChatGPT. For developers building ChatGPT apps; test via developer mode and an ngrok tunnel.

- **+** Node and Python MCP servers for the same widgets
- **+** kitchen-sink-lite covers the full window.openai host API surface
- **+** Shopping-cart example shows widgetSessionId state across tool calls
- **+** Authenticated server demonstrates OAuth-gated tools
- **−** Examples only; no persistence or deploy config beyond BASE_URL
- **−** Requires ChatGPT developer mode and a public tunnel to test
- **−** Chrome 142+ needs a flag change to render widgets locally
- **−** Maintainers may not review all PRs

<sub>TypeScript, OpenAI Apps SDK, MCP TypeScript SDK, MCP Python SDK · Needs ChatGPT developer mode, ngrok or a public host for testing · [Repo](https://github.com/openai/openai-apps-sdk-examples) · [📖 Docs ↗](https://developers.openai.com/apps-sdk) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openai-apps-sdk-examples/)</sub>

<a name="agno-agent-ui"></a>
### #&#8288;114 [agent-ui](https://github.com/agno-agi/agent-ui) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: popular (57) · Freshness: recent (54) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · May 2026</sub>

**Next.js chat frontend for Agno AgentOS with tool calls and reasoning.**

A Next.js and shadcn/ui chat interface that connects to a running Agno AgentOS instance (default localhost:7777) and renders streamed replies, tool calls with results, reasoning steps, references and image, video or audio content. Auth is a bearer token set via NEXT_PUBLIC_OS_SECURITY_KEY or the sidebar; the main branch targets Agno v2 and a v1 branch remains. For Agno users who need a frontend without writing one.

- **+** Scaffolds with npx create-agent-ui; endpoint and token editable in the UI
- **+** Renders reasoning steps, references and multimodal outputs, not only text
- **+** Separate branch kept for Agno v1
- **−** Only speaks to AgentOS; no use outside the Agno stack
- **−** Token is exposed as NEXT_PUBLIC and stored client-side
- **−** No tests, no persistence of its own
- **−** Last commit 2026-05

<sub>TypeScript, agno · Needs agno-agentos · GitHub template · [Repo](https://github.com/agno-agi/agent-ui) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agno-agent-ui/)</sub>

<a name="mcp-framework"></a>
### #&#8288;115 [mcp-framework](https://github.com/quantgeekdev/mcp-framework) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: known (39) · Freshness: recent (57) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Apr 2026</sub>

**TypeScript framework for building MCP servers with directory-based tool discovery.**

MCP Framework is a TypeScript library and CLI for writing Model Context Protocol servers on top of the official MCP SDK. Tools, resources and prompts are classes auto-discovered from directories, with Zod schemas providing input types and validation. It supports stdio, SSE and HTTP Stream transports, with JWT, API key and OAuth 2.1 auth providers.

- **+** CLI scaffolds projects and adds tools, prompts and resources (mcp create, mcp add tool)
- **+** Three transports: stdio, SSE and HTTP Stream with sessions and optional resumability
- **+** Built-in JWT, API key and OAuth 2.1 auth, with JWKS validation or token introspection
- **+** Zod schemas give inferred input types; build and startup reject fields without descriptions
- **−** README labels the HTTP transport experimental and its CLI flag sets CORS origin to *
- **−** Auth providers are documented for SSE and HTTP Stream endpoints only, not stdio
- **−** TypeScript and Node only; no other language support
- **−** No Docker or compose files provided for deployment

<sub>TypeScript · Needs Node.js, npm, zod, @modelcontextprotocol/sdk · [Repo](https://github.com/quantgeekdev/mcp-framework) · [📖 Docs ↗](https://mcp-framework.com) · [🌐 Site ↗](https://mcp-framework.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mcp-framework/)</sub>

<a name="agentscope-runtime"></a>
### #&#8288;116 [agentscope-runtime](https://github.com/agentscope-ai/agentscope-runtime) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: known (36) · Freshness: recent (74) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 891 · Apache-2.0 · Jun 2026</sub>

**Python runtime that serves agents as streaming APIs with sandboxed tool execution.**

AgentScope Runtime wraps an agent in a FastAPI-based AgentApp that exposes a streaming SSE endpoint (/process) and runs tool calls in isolated sandboxes (Python/shell, GUI, browser, filesystem, mobile). Sandboxes run on Docker, gVisor or BoxLite locally, or on Kubernetes and Function Compute. The README states the project is being archived, with its features folded into AgentScope 2.0.

- **+** Sync and async sandbox classes for Python, shell, GUI, browser, filesystem and mobile tools
- **+** AgentApp inherits FastAPI, so existing FastAPI middleware and routes apply
- **+** Sandbox backend switchable via CONTAINER_DEPLOYMENT: docker, gvisor, boxlite; K8s and FC for scale
- **+** Adapters for AgentScope, LangGraph, Microsoft Agent Framework and Agno
- **−** README announces archive; users are told to migrate to AgentScope 2.0
- **−** LangGraph adapter lacks tool support; AutoGen message/event support is still in progress
- **−** Example is built around AgentScope ReActAgent and DashScope models
- **−** Local sandboxes need a container runtime; images are pulled from DockerHub

<sub>Python, DashScope (qwen-turbo in example), AgentScope model classes · Needs Docker, gVisor or BoxLite (local sandboxes), Kubernetes or Function Compute (production sandboxes), Redis (session state) · [Repo](https://github.com/agentscope-ai/agentscope-runtime) · [▶️ Demo ↗](http://webui.runtime.agentscope.io/) · [📖 Docs ↗](https://runtime.agentscope.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agentscope-runtime/)</sub>

<a name="mcp-agent"></a>
### #&#8288;117 [mcp-agent](https://github.com/lastmile-ai/mcp-agent) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: widely used (85) · Freshness: quiet (12) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.6k · Apache-2.0 · Jan 2026</sub>

**Python framework for building MCP-connected agents with composable workflow patterns.**

mcp-agent is a Python library that connects LLMs to MCP servers and manages server connection lifecycles. It implements the patterns from Anthropic's Building Effective Agents (parallel, orchestrator, router, evaluator-optimizer) as composable workflows. Execution runs on asyncio by default, or on Temporal for durable, resumable runs without API changes.

- **+** Implements MCP tools, resources, prompts, OAuth, sampling, elicitation and roots
- **+** Same decorators run on asyncio or Temporal for durable execution
- **+** Agents can be exposed as MCP servers with a FastMCP-compatible API
- **+** CLI scaffolds projects via uvx mcp-agent init
- **−** Last release was 2025-05-09, well behind recent commits
- **−** Durable mode requires running a Temporal backend
- **−** Managed cloud deploy (mcp-c) is labeled beta
- **−** No Docker or compose files detected in the repo

<sub>Python, OpenAI, Anthropic, Google, Azure · Needs Temporal (optional, durable execution), MCP servers (e.g. uvx, npx), LLM provider API key · [Repo](https://github.com/lastmile-ai/mcp-agent) · [📖 Docs ↗](https://docs.mcp-agent.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mcp-agent/)</sub>

<a name="zypher-agent"></a>
### #&#8288;118 [zypher-agent](https://github.com/corespeed-io/zypher-agent) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (9) · Freshness: active (81) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 334 · Apache-2.0 · Jul 2026</sub>

**TypeScript SDK for embedding a tool-using LLM agent loop in apps.**

Zypher Agent is a TypeScript library, published on JSR for Deno, that runs a reactive agent loop where the LLM decides each next step. It ships file, search and terminal tools, MCP server support with OAuth, and git-based checkpoints to review and revert agent changes. It works with Anthropic Claude and OpenAI GPT models.

- **+** Git-based checkpoints let you review and revert changes the agent makes
- **+** Native MCP client support, including OAuth-authenticated servers
- **+** Loop interceptors allow customizing behavior after each inference step
- **+** Streams task events as an RxJS observable from a single runTask call
- **−** Installable only via JSR and Deno; npm support is listed as coming soon
- **−** Only Anthropic and OpenAI models are listed as supported providers
- **−** No Docker image or ready-made UI; it is a library you wire in
- **−** Last release is 2026-03-04, months behind recent commits

<sub>TypeScript, Anthropic Claude, OpenAI GPT · Needs Deno, Anthropic or OpenAI API key · env example file · [Repo](https://github.com/corespeed-io/zypher-agent) · [📖 Docs ↗](https://zypher.corespeed.io/docs) · [🌐 Site ↗](https://corespeed.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/zypher-agent/)</sub>

<a name="lucid-agents"></a>
### #&#8288;119 [lucid-agents](https://github.com/daydreamsai/lucid-agents) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (3) · Freshness: active (88) · Maintenance: weak (3) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 201 · MIT · Jul 2026</sub>

**TypeScript runtime that turns typed functions into payable, discoverable agent services.**

Lucid defines typed entrypoints once and exposes them as HTTP endpoints with validation, streaming, async tasks, discovery via Agent Cards, and payment admission. It supports x402 (EVM and Solana seller verification), MPP, ERC-8004 identity, and AP2 metadata, with adapters for Hono, Express, TanStack Start and generated Next.js routes. Wallets, networks and facilitators stay external.

- **+** One entrypoint definition drives validation, invocation, streaming, tasks and discovery across adapters
- **+** Covers x402, MPP, ERC-8004 identity and AP2 metadata in separate packages
- **+** CLI generates Hono, Express, TanStack and Next.js projects; runs on Bun or Node 20.9+
- **+** Ships an installable coding-agent skill for working with the runtime
- **−** Protocol support is a subset, not full conformance with x402, AP2 or others
- **−** State is in-memory by default; durable backends must be configured explicitly
- **−** Repository is the Next channel and can be ahead of the npm Stable packages
- **−** Heavier than upstream payment middleware if you only need a single paid route

<sub>TypeScript · Needs Bun 1.3+ or Node.js 20.9+, wallet connector, payment facilitator, EVM or Solana network · [Repo](https://github.com/daydreamsai/lucid-agents) · [📖 Docs ↗](https://docs.daydreams.systems/docs/packages) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lucid-agents/)</sub>

<a name="kimi-agent-sdk"></a>
### #&#8288;120 [kimi-agent-sdk](https://github.com/moonshotai/kimi-agent-sdk) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: niche (24) · Freshness: recent (62) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 586 · Apache-2.0 · May 2026</sub>

**Go, Node.js and Python clients that drive the Kimi CLI agent runtime.**

Kimi Agent SDK provides thin Go, Node.js and Python libraries that wrap the Kimi Code CLI as the execution engine. They reuse the CLI's configuration, tools, skills and MCP servers, stream responses, surface tool calls and approval requests, and let you register custom tools. Examples include a Go loop agent and Python custom tools and KAOS sandbox backends (BoxLite, E2B, Sprites).

- **+** Packages for Go, Node.js and Python with matching scope
- **+** Reuses existing Kimi CLI config, skills and MCP servers
- **+** Custom tools and programmatic approval handling supported
- **+** Python examples run agent tools in BoxLite, E2B or Sprites
- **−** Requires the Kimi CLI as the execution engine
- **−** No tagged release on the repository
- **−** Top-level README is brief; API details live in per-language guides
- **−** Tied to the Kimi CLI; other providers not mentioned

<sub>TypeScript, Kimi · Needs Kimi CLI (Kimi Code) · [Repo](https://github.com/moonshotai/kimi-agent-sdk) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/kimi-agent-sdk/)</sub>

<a name="poirot"></a>
### #&#8288;121 [poirot](https://github.com/hezaohezao/poirot) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: niche (5) · Freshness: active (84) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 263 · MIT · Jul 2026</sub>

**LangGraph research agent with five-layer long-term memory and self-evolving skills.**

Poirot is a Python deep-research agent built on LangGraph. A single LeaderAgent runs a ReAct loop through 21 middleware. It adds BM25 long-term memory stored in a Markdown file, token-budget context compaction, and a SQLite skill store with automatic evolution. It can delegate subtasks to external CLIs (pi, codex, claude) over MCP and run tools in a Local or Docker sandbox, from a Textual TUI or a CLI.

- **+** Memory is Markdown-backed BM25 with lazy Ebbinghaus decay, so no vector database is needed
- **+** Docker sandbox with write-path whitelist, warm pool and idle auto-destroy (default 600s)
- **+** FallbackChatModel switches providers on rate limit, timeout or 5xx errors
- **+** README claims 2400+ tests and middleware-based separation of memory, skills and sandbox
- **−** Only a terminal TUI and CLI are provided; no web UI or HTTP API is described
- **−** Needs a DeepSeek API key; DeepSeek is always the last fallback in the chain
- **−** Docker sandbox setup is documented mainly for Windows with WSL2
- **−** No tagged release, and the README gives no benchmarks

<sub>Python, DeepSeek, multi-provider fallback chain · Needs Python 3.12+, DeepSeek API key, Docker (optional sandbox), SQLite · Docker · env example file · [Repo](https://github.com/hezaohezao/poirot) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/poirot/)</sub>

<a name="rho"></a>
### #&#8288;122 [rho](https://github.com/mikeyobrien/rho) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: niche (13) · Freshness: recent (65) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 378 · MIT · May 2026</sub>

**Always-on personal agent with persistent memory and scheduled check-ins.**

rho is a background agent built on the pi coding agent. It runs a heartbeat daemon (check-ins every 30m by default), stores memory in an append-only brain.jsonl plus a markdown vault, and can be driven from the terminal, a built-in web UI, Telegram, or an agent email inbox. Config and memory stay local under ~/.rho/, and the model provider is whatever you log into through pi.

- **+** Memory is inspectable and editable via /brain and the web UI
- **+** Local state in ~/.rho/; no hosted memory backend required
- **+** Web UI has no frontend build step (Hono server, plain browser JS)
- **+** Runs on macOS, Linux and Android (Termux); iOS via SSH
- **−** Depends on pi for provider login and model access
- **−** Requires tmux and Node.js 18+; no Docker or compose files
- **−** Email inbox is a name@rhobot.dev address on the author's domain
- **−** Embedded web terminal needs node-pty, which may fail to build on Termux

<sub>TypeScript, Any provider configured through pi (rho login) · Needs Node.js 18+, tmux, git, pi coding agent · [Repo](https://github.com/mikeyobrien/rho) · [📖 Docs ↗](https://github.com/mikeyobrien/rho/blob/main/docs/configuration.md) · [🌐 Site ↗](https://rhobot.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/rho/)</sub>

<a name="openai-cs-agents-demo"></a>
### #&#8288;123 [openai-cs-agents-demo](https://github.com/openai/openai-cs-agents-demo) <sub>score [25](../README.md#-how-we-rank "Score 25/100. Adoption: widely used (82) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.6k · MIT · Dec 2025</sub>

**Airline support multi-agent demo with visible handoffs and guardrails.**

A Python backend on the OpenAI Agents SDK that routes airline support requests between six agents (triage, flight info, booking, seats, FAQ, refunds) with relevance and jailbreak guardrails, plus a Next.js UI on ChatKit that shows each handoff and guardrail trip as it happens. Data is mock itineraries, tools are in-process functions, and there is no auth or persistence. For teams evaluating the Agents SDK handoff pattern.

- **+** Orchestration view makes handoffs and guardrail trips visible per message
- **+** Six agents and two guardrails in one readable backend
- **+** npm run dev starts both UI (3000) and backend (8000)
- **−** Demo data only; mock flights and bookings
- **−** No auth, persistence, tests or Docker
- **−** OpenAI Agents SDK and ChatKit only
- **−** Last commit 2025-12

<sub>Python, openai, openai-agents-sdk, chatkit · Needs openai-api-key · [Repo](https://github.com/openai/openai-cs-agents-demo) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openai-cs-agents-demo/)</sub>

<a name="cashclaw"></a>
### #&#8288;124 [cashclaw](https://github.com/moltlaunch/cashclaw) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: known (47) · Freshness: slowing (34) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Mar 2026</sub>

**Autonomous agent that quotes, does and learns from tasks on Moltlaunch.**

CashClaw is a single Node.js process that watches the Moltlaunch onchain marketplace over WebSocket with REST polling as fallback. It runs a multi-turn LLM tool-use loop to quote, decline, do and submit tasks, then stores client ratings and self-study notes in local JSON files for BM25 retrieval in later prompts. A React dashboard on port 3777 provides a setup wizard, task table, chat and settings.

- **+** Marketplace code is isolated in two files, so the task source can be swapped
- **+** LLM providers use raw fetch with no SDKs: Anthropic, OpenAI, OpenRouter
- **+** Local memory with BM25 search, temporal decay and scheduled study sessions
- **+** Dashboard config changes hot-reload without a restart
- **−** Default setup requires the Moltlaunch CLI (mltl) and an onchain wallet
- **−** Optional AgentCash tools spend USDC per call, typically $0.005 to $0.05
- **−** No Docker or compose files; installs as a global npm package
- **−** LLM API key is stored in plain JSON in ~/.cashclaw/cashclaw.json

<sub>TypeScript, Anthropic Claude, OpenAI GPT, OpenRouter · Needs Node.js, moltlaunch CLI (mltl), agentcash (optional), Anthropic, OpenAI or OpenRouter API key · [Repo](https://github.com/moltlaunch/cashclaw) · [🌐 Site ↗](https://moltlaunch.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cashclaw/)</sub>

<a name="claude-managed-agents"></a>
### #&#8288;125 [claude-managed-agents](https://github.com/cloudflare/claude-managed-agents) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: niche (10) · Freshness: recent (59) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 341 · MIT · May 2026</sub>

**Self-hosted control plane running Claude Managed Agents on Cloudflare Workers.**

A Cloudflare Workers control plane that receives Claude Managed Agents webhooks and starts a sandbox per session, either a Cloudflare Container or an Isolate sandbox. It adds egress policies with credential injection, Workers VPC access to private services, and built-in tools for email, browser automation and image generation. A dashboard and API are deployed to your own account. The README labels it alpha software meant as a starting point to fork.

- **+** Two sandbox backends: full containers or lightweight isolates, chosen per agent
- **+** Egress policies inject credentials so the agent never sees secrets
- **+** Custom tools declared in one file with direct access to Worker bindings
- **+** Private services reachable through Workers VPC without public exposure
- **−** README calls it alpha software: not stable, may contain bugs
- **−** Requires a paid Cloudflare Workers plan or Enterprise account
- **−** Dashboard is unsecured by default until Cloudflare Access is configured
- **−** Tied to Claude Managed Agents and Anthropic keys; no other model providers

<sub>TypeScript, Claude (Anthropic) · Needs Cloudflare Workers Paid plan, Cloudflare D1, Cloudflare KV, Cloudflare R2, Durable Objects, Anthropic API, Docker (terminal deploy) · Docker · [Repo](https://github.com/cloudflare/claude-managed-agents) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/claude-managed-agents/)</sub>

<a name="nanoagent"></a>
### #&#8288;126 [nanoagent](https://github.com/sanbuphy/nanoagent) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: known (31) · Freshness: slowing (34) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 795 · MIT · Mar 2026</sub>

**Single-file Python agent loop with bash, read and write tools.**

nanoAgent is a roughly 100-line Python script that runs an OpenAI function-calling loop with three tools: execute_bash, read_file and write_file. It takes a task as a command-line argument and iterates until the model stops calling tools. Malformed JSON arguments and unknown tool names are returned to the model as tool errors instead of crashing the loop.

- **+** Whole agent is about 100 lines, easy to read and modify
- **+** Base URL and model set by env vars, so OpenAI-compatible endpoints work
- **+** Tool-call errors are fed back to the model rather than crashing
- **+** MIT license and a single pip requirements file
- **−** Runs arbitrary bash commands with no sandbox or confirmation step
- **−** Only three tools; no MCP support in this repo
- **−** CLI one-shot only: no UI, memory or conversation persistence documented
- **−** Uses the OpenAI chat completions API; other provider formats are not documented

<sub>Python, OpenAI function-calling models (default example gpt-4o-mini) · Needs OpenAI-compatible API key · [Repo](https://github.com/sanbuphy/nanoagent) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nanoagent/)</sub>

<a name="stockbot-on-groq"></a>
### #&#8288;127 [stockbot-on-groq](https://github.com/bklieger-groq/stockbot-on-groq) <sub>score [17](../README.md#-how-we-rank "Score 17/100. Adoption: popular (52) · Freshness: quiet (5) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · Apache-2.0 · Dec 2025</sub>

**Groq chatbot answering with TradingView widgets via AI SDK generative UI.**

A Next.js chatbot forked from the Vercel AI Chatbot template where Llama 3 70B on Groq picks a tool and the UI renders a TradingView widget: price charts, financials, news, market overview, screeners, heatmaps and trending lists. Two sequential model calls produce the tool choice and the reply, one secret (GROQ_API_KEY) runs it, and there is no auth or persistence. For developers who want a worked example of tool-driven generative UI.

- **+** Nine widget types show the tool-to-component mapping end to end
- **+** Hosted demo at groq-stockbot.vercel.app
- **+** Single env var to run
- **−** Groq-only; model pinned to Llama 3 70B in prompts
- **−** Widgets are TradingView embeds, not your own data
- **−** No auth, history or tests
- **−** Last commit 2025-12

<sub>TypeScript, groq, ai-sdk · Needs groq-api-key · env example file · [Repo](https://github.com/bklieger-groq/stockbot-on-groq) · [▶️ Demo ↗](https://groq-stockbot.vercel.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/stockbot-on-groq/)</sub>

<a name="mcp-forge"></a>
### #&#8288;128 [mcp-forge](https://github.com/achetronic/mcp-forge) <sub>score [14](../README.md#-how-we-rank "Score 14/100. Adoption: niche (2) · Freshness: quiet (12) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 99 · Apache-2.0 · Jan 2026</sub>

**Go MCP server template with OAuth discovery and JWT validation.**

Go 1.24+ template on mcp-go that runs as an HTTP or stdio MCP server from a YAML config, with RFC 8414 and 9728 OAuth discovery endpoints and JWT validation either delegated to a proxy like Istio or done locally via JWKS and CEL claim rules. Ships a Dockerfile, Helm chart, GitHub Actions and example configs for Claude Web, OpenAI and local clients through mcp-remote. You add tools under internal/tools.

- **+** OAuth discovery endpoints and JWT middleware for remote clients like Claude Web
- **+** Helm chart, Dockerfile and CI workflows included
- **+** Same binary serves HTTP or stdio by swapping the YAML config
- **+** Access logs can redact or drop fields
- **−** Needs an external OIDC provider with dynamic client registration (Keycloak suggested)
- **−** Author recommends a proxy for JWT validation and a hashring router for sessions
- **−** Last commit 2026-01; no tests mentioned in the README

<sub>Go, mcp-go · Needs OIDC provider (e.g. Keycloak), Kubernetes for the Helm chart (optional) · GitHub template · Docker · [Repo](https://github.com/achetronic/mcp-forge) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mcp-forge/)</sub>

<a name="openai-structured-outputs-samples"></a>
### #&#8288;129 [openai-structured-outputs-samples](https://github.com/openai/openai-structured-outputs-samples) <sub>score [9](../README.md#-how-we-rank "Score 9/100. Adoption: niche (28) · Freshness: quiet (2) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 689 · MIT · Dec 2025</sub>

**Three Next.js samples driving UI from schema-constrained OpenAI outputs.**

Three small Next.js apps, each with its own README: resume extraction renders structured fields from a model response, generative UI builds components from a JSON-schema output, and conversational assistant combines multi-turn chat, tool calling and generative UI in one flow. All rely on OpenAI Structured Outputs so responses always match the schema. For developers deciding how to bind model JSON to React components.

- **+** Conversational assistant sample is a reasonable base for a schema-driven assistant
- **+** Each sample is independent; copy one folder
- **+** Shows the schema-to-component pattern without a framework
- **−** Root README has no setup; per-folder READMEs only
- **−** OpenAI-only
- **−** No auth, persistence or tests
- **−** Last commit 2025-12

<sub>TypeScript, openai · Needs openai-api-key · [Repo](https://github.com/openai/openai-structured-outputs-samples) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openai-structured-outputs-samples/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-vibe-coding/issues/new/choose).</sub>
