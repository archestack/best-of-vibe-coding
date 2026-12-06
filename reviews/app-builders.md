# 🏗️ App builder starters reviews · Best of Vibe Coding

Prompt-to-app builders and platforms that run coding agents in sandboxes. Back to the [leaderboard](../README.md#%EF%B8%8F-app-builder-starters).

<sub>🌐 Also on the web: [App builder starters on archestack.com](https://archestack.com/best-of-vibe-coding/app-builders/), each project on its own page.</sub>

<a name="dyad"></a>
### 🥇 [dyad](https://github.com/dyad-sh/dyad) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 23k · custom license · Dec 2026</sub>

**Desktop app that builds apps from prompts on your own machine.**

Dyad is a local, open-source prompt-to-app builder, positioned as an alternative to Lovable, v0 and Bolt that runs on your own computer. It ships as a downloadable app for Mac and Windows and uses your own AI API keys, with no sign-up. Code outside src/pro is Apache 2.0; src/pro is under the Functional Source License 1.1.

- **+** Runs locally as a desktop app, with no sign-up needed to download
- **+** Bring your own API keys, so no hosted-platform lock-in
- **+** Mac and Windows builds available
- **+** Code outside src/pro is Apache 2.0 licensed
- **−** src/pro is fair-source (FSL 1.1), not fully open-source
- **−** No Linux build mentioned in the README
- **−** Desktop only; no Docker or self-hosted web deployment mentioned

<sub>TypeScript · Needs Your own AI provider API keys · env example file · [Repo](https://github.com/dyad-sh/dyad) · [🌐 Site ↗](https://dyad.sh/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/dyad/)</sub>

<a name="ai-website-cloner-template"></a>
### 🥈 [ai-website-cloner-template](https://github.com/jcodesmore/ai-website-cloner-template) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: fair (74) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 41k · MIT · Nov 2026</sub>

**Agent skill that rebuilds a website from a URL as a Next.js app.**

A Next.js 16 template that ships a portable `/clone-website` agent skill. Given a URL, the agent maps routes, inspects desktop and mobile pages, extracts assets and fonts, builds React components with shadcn/ui and Tailwind v4, then compares screenshots against the source. It works with Claude Code, Codex CLI, Cursor and OpenCode.

- **+** One skill in .agents/skills is read directly by Codex, Cursor and OpenCode
- **+** Four-step flow ends with source-vs-local comparison and a list of remaining gaps
- **+** Output is editable Next.js 16, React 19, TypeScript strict, Tailwind v4 code
- **+** Includes docker compose services for production and dev-mode runs
- **−** Needs a separate coding agent with browser access; it does not run standalone
- **−** Recommended Claude Code with Opus 5.5 implies paid model usage; cost is not stated
- **−** Output quality is not quantified; gaps are reported per run by the agent
- **−** Requires Node.js 24+, which is newer than many default installs

<sub>TypeScript, Claude Code (Opus 5.5 recommended), Codex CLI, Cursor, OpenCode · Needs Node.js 24+, AI coding agent with browser access · GitHub template · Docker · [Repo](https://github.com/jcodesmore/ai-website-cloner-template) · [▶️ Demo ↗](https://youtu.be/O669pVZ_qr0) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ai-website-cloner-template/)</sub>

<a name="e2b"></a>
### 🥉 [e2b](https://github.com/e2b-dev/e2b) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · Apache-2.0 · Dec 2026</sub>

**SDKs for running AI-generated code in isolated cloud sandboxes.**

E2B provides JavaScript and Python SDKs that start isolated cloud sandboxes and run shell commands inside them. Companion packages add a Code Interpreter (runCode/run_code) and a Desktop SDK for mouse, keyboard and screenshot control. The runtime can be self-hosted with Terraform on AWS, GCP, Azure or a generic Linux machine; the hosted service needs an API key.

- **+** Official JavaScript/TypeScript and Python SDKs with a matching sandbox API
- **+** Separate Code Interpreter and Desktop SDKs cover code execution and computer use
- **+** Self-hosting supported on AWS, GCP, Azure and generic Linux via Terraform
- **+** Apache-2.0 license; cookbook repo has examples for several LLMs and frameworks
- **−** Hosted use requires an E2B account and API key
- **−** Self-hosted runtime lives in a separate repo, e2b-dev/runtime
- **−** README gives no resource requirements, pricing or sandbox limits
- **−** Provides sandboxes only; agent logic and LLM integration are left to you

<sub>Python · Needs E2B API key (hosted), Terraform (self-hosting) · Docker · [Repo](https://github.com/e2b-dev/e2b) · [📖 Docs ↗](https://e2b.dev/docs) · [🌐 Site ↗](https://e2b.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/e2b/)</sub>

<a name="open-slide"></a>
### #&#8288;4 [open-slide](https://github.com/open-slide/open-slide) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · MIT · Dec 2026</sub>

**React slide deck framework that coding agents write and edit.**

open-slide is a TypeScript framework where each slide is a React component on a fixed 1920×1080 canvas. It provides scaling, navigation, hot reload, a visual editor, comment mode and a presenter view. A browser panel drives the Claude Code or Codex CLI, and bundled skills work with other coding agents.

- **+** Exports to static HTML, PDF and PPTX; static build deploys to any static host
- **+** Agent panel sends current slide, page and selected element with each message
- **+** Bundled skills (/create-slide, /apply-comments, /create-theme) work with Claude Code, Codex, Cursor
- **+** Presenter view with next slide, speaker notes and timer
- **−** Agent panel supports only Claude Code and Codex CLI; other agents use terminal skills
- **−** Slides are React code, so non-developers depend on the agent or visual editor
- **−** Canvas is fixed at 1920×1080; other aspect ratios are not mentioned
- **−** Agent SDK installs into the workspace on first panel open

<sub>TypeScript, Claude Code, Codex · Needs Node.js, Claude Code or Codex CLI (for agent panel) · [Repo](https://github.com/open-slide/open-slide) · [📖 Docs ↗](https://open-slide.dev/docs) · [🌐 Site ↗](https://open-slide.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/open-slide/)</sub>

<a name="wasmer"></a>
### #&#8288;5 [wasmer](https://github.com/wasmerio/wasmer) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 21k · MIT · Nov 2026</sub>

**WebAssembly runtime and CLI for running code in sandboxes.**

Wasmer is a Rust WebAssembly runtime with a CLI that downloads packages from a registry (Python, Bash, PHP, SQLite, FFmpeg, PostgreSQL via pglite) and runs them in sandboxes. File, network and environment access are opt-in, for example via --volume and --net. Alpha SDKs for JavaScript, Python, Rust and Swift, kept in a separate repo, embed sandboxes in apps and agents.

- **+** File, network and environment access is denied unless granted with flags such as --volume and --net
- **+** Runs Python, Bash, PHP, SQLite and FFmpeg from a registry without installing them on the host
- **+** Same sandbox API across JavaScript, Python, Rust and Swift, including iOS and browser
- **+** MIT licensed, with a Rust API and C API for lower-level WebAssembly embedding
- **−** The sandbox SDK is alpha and lives in a separate repository
- **−** Rust SDK is a source dependency; crates.io publishing is currently disabled
- **−** Browser execution needs cross-origin isolation headers on the page
- **−** Not an agent framework or app builder; it provides only the sandbox layer

<sub>Rust · [Repo](https://github.com/wasmerio/wasmer) · [▶️ Demo ↗](https://wasmer.sh) · [📖 Docs ↗](https://docs.wasmer.io) · [🌐 Site ↗](https://wasmer.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/wasmer/)</sub>

<a name="jeecgboot"></a>
### #&#8288;6 [jeecgboot](https://github.com/jeecgboot/jeecgboot) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: fair (80) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 49k · Apache-2.0 · Dec 2026</sub>

**Java and Vue3 low-code platform with built-in AI apps and knowledge base.**

JeecgBoot is a Spring Boot 4 and Vue3 base for enterprise business systems, with RBAC, multi-tenancy, Flowable workflows, report and dashboard designers, and a CRUD code generator. It also includes an AI app platform with model management, a RAG knowledge base, flow orchestration, MCP and chat, built on langchain4j. Claude Code skills can generate modules, forms and BPMN flows from a prompt.

- **+** Code generator emits Java, Vue3, table SQL and menu permissions for single, tree and one-to-many models
- **+** Button, row and field-level permissions plus multi-tenancy are built in
- **+** Supports MySQL, Oracle, PostgreSQL, SQL Server, MariaDB, Dameng and Kingbase; monolith or Spring Cloud
- **+** Official live demo and a separate Claude Code skills repository
- **−** Java-only backend; README says it suits non-Java teams and small tools poorly
- **−** Needs MySQL, Redis, Maven and pnpm; microservice mode adds Nacos and more
- **−** Only MySQL scripts ship by default; other databases need manual conversion
- **−** Docs and community support channels are mostly Chinese, including QQ groups

<sub>Java, ChatGPT, DeepSeek, Qwen, Zhipu · Needs MySQL 5.7+, Redis, JDK 17, Maven, Node 20+, pnpm 10+, Docker Compose, Nacos (microservice mode) · [Repo](https://github.com/jeecgboot/jeecgboot) · [▶️ Demo ↗](https://boot3.jeecg.com) · [📖 Docs ↗](https://help.jeecg.com) · [🌐 Site ↗](http://www.jeecg.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/jeecgboot/)</sub>

<a name="appsmith"></a>
### #&#8288;7 [appsmith](https://github.com/appsmithorg/appsmith) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 41k · Apache-2.0 · Dec 2026</sub>

**Low-code builder for internal dashboards and admin panels on your own data.**

Appsmith is a low-code platform for building internal tools such as dashboards, admin panels and customer 360 views, then deploying and maintaining them. It can be self-hosted or used through Appsmith Cloud. The README also promotes a separate product, Appsmith Agents, which adds AI models over private data; its availability and licensing in this repo are not stated.

- **+** Self-host via Docker, Kubernetes or AWS AMI, with a hosted Cloud option
- **+** Apache-2.0 licensed, TypeScript codebase with frequent releases (latest 2026-10-21)
- **+** Documentation, tutorials and templates are linked from the README
- **+** Targets internal tools like admin panels and dashboards rather than generic apps
- **−** Not a prompt-to-app builder; AI features sit in the separate Agents product
- **−** Appsmith Agents is only described as a product pitch; open-source status unclear
- **−** No docker-compose file detected in the repo

<sub>TypeScript · Docker · env example file · [Repo](https://github.com/appsmithorg/appsmith) · [📖 Docs ↗](https://docs.appsmith.com) · [🌐 Site ↗](https://www.appsmith.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/appsmith/)</sub>

<a name="vizro"></a>
### #&#8288;8 [vizro](https://github.com/mckinsey/vizro) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.8k · Apache-2.0 · Dec 2026</sub>

**Python toolkit for building Plotly Dash dashboards from YAML, JSON or Pydantic config.**

Vizro is a Python package (`pip install vizro`) that assembles multi-page data dashboards from declarative configuration instead of hand-written Dash code. Config can be Pydantic models, YAML, JSON or Python dicts, covering components, controls, actions, layouts and navigation. The monorepo also ships vizro-ai and vizro-mcp, an MCP server that helps an LLM client such as Cursor or Claude Desktop build dashboards.

- **+** Config accepts Pydantic, YAML, JSON or dicts, so dashboards can be generated or hand-written
- **+** Built on Plotly, Dash and Pydantic, with Python, JS, HTML and CSS extension points
- **+** Vizro-MCP lets MCP-enabled LLM clients build dashboards step by step
- **+** Docs include llms.txt, llms-full.txt and per-page Markdown for agent use
- **−** Not a generic AI starter: it targets dashboards, so fit with this list is partial
- **−** Output is limited to what Dash and Plotly can render
- **−** Custom components require writing Python or JavaScript beyond the low-code layer
- **−** Breaking changes from 0.1.x to 1.0.0 require migrating existing dashboards

<sub>Python · Needs Plotly, Dash, Pydantic · [Repo](https://github.com/mckinsey/vizro) · [▶️ Demo ↗](https://huggingface.co/spaces/vizro/demo-first-dashboard) · [📖 Docs ↗](https://vizro.readthedocs.io/en/stable/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vizro/)</sub>

<a name="raea"></a>
### #&#8288;9 [raea](https://github.com/shinyobjectz/raea) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.8k · custom license · Dec 2026</sub>

**Render video, 3D and games from React and TypeScript on a local GPU.**

raea is a Rust engine with a TypeScript SDK that renders videos, motion graphics, 3D scenes (Bevy) and games from React components, using the GPU and hardware encoders where available. A `raea` CLI and desktop app let an agent such as Claude write compositions, render frames, check output and iterate. It installs agent skills into ~/.claude/skills and ships a Claude plugin.

- **+** One React/TS composition renders to mp4, a still frame, or live play as a game
- **+** `raea check` flags clipped text, low contrast, freezes and loudness problems automatically
- **+** No telemetry or update checks; `RAEA_OFFLINE=1` blocks all network access
- **+** Installer adds agent skills; works with Claude, ChatGPT, Kimi or local models
- **−** FSL-1.1-ALv2 license, not OSI open source; no competing products for two years
- **−** Young project with near-daily releases; the README itself warns of rough edges
- **−** Windows build is newest and least tested; needs a DirectX 12 or Vulkan driver
- **−** Cloud storage, cross-computer search and publishing require paid Pro or Team plans

<sub>TypeScript, Claude, ChatGPT, Kimi, local models · Needs Rust, bun, CMake, Vulkan or DirectX 12 GPU driver, ONNX Runtime · [Repo](https://github.com/shinyobjectz/raea) · [📖 Docs ↗](https://raea.io/learn/) · [🌐 Site ↗](https://raea.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/raea/)</sub>

<a name="lowdefy"></a>
### #&#8288;10 [lowdefy](https://github.com/lowdefy/lowdefy) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · Apache-2.0 · Nov 2026</sub>

**YAML-config framework for building internal web apps and admin tools.**

Lowdefy builds web apps from YAML config instead of hand-written React. Pages are composed from 70+ UI blocks and 50+ logic operators, with connectors for MongoDB, PostgreSQL, MySQL, REST, Google Sheets, S3, Elasticsearch and Stripe. The runtime is built on Hono, Vite and Auth.js and extends through npm plugins. The README pitches the config as a reviewable target for AI-generated apps.

- **+** Schema-validated config is interpreted, not executed, so there are no arbitrary code paths
- **+** Ships 70+ UI blocks and 10+ data connectors including MongoDB, PostgreSQL and Stripe
- **+** Auth.js integration with 75+ auth providers, role-based access control and private pages
- **+** Plugin system for blocks, connections, operators, actions and auth providers via npm
- **−** No built-in LLM features; the AI role is only generating config for you
- **−** Logic lives in YAML operators, which gets awkward for complex behavior
- **−** Custom UI beyond the provided blocks requires writing npm plugins
- **−** README promotes the maintainer's paid app-building service alongside the project

<sub>JavaScript · Needs Node.js · [Repo](https://github.com/lowdefy/lowdefy) · [📖 Docs ↗](https://docs.lowdefy.com) · [🌐 Site ↗](https://lowdefy.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lowdefy/)</sub>

<a name="claudable"></a>
### #&#8288;11 [claudable](https://github.com/anymorph-ai/claudable) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Nov 2026</sub>

**Next.js app builder that drives local coding CLI agents with live preview.**

Claudable is a web workspace that wraps locally installed coding CLIs (Claude Code, Codex CLI, Antigravity CLI for Gemini, OpenCode) to generate Next.js 15 projects from prompts. It provides a Turbopack live preview, a visual element picker, a Git checkpoint per AI turn, a code editor with a tsc check, and deploys through GitHub, Vercel and Supabase. State is stored in local SQLite via Prisma.

- **+** Reuses your existing Claude Code, Codex, Gemini or OpenCode login; no separate builder subscription
- **+** Git checkpoint on every AI turn with inline diff and non-destructive restore
- **+** Click elements in the Desktop/Tablet/Mobile preview to attach them to the next prompt
- **+** Runs locally with SQLite; Electron desktop builds for macOS, Windows and Linux
- **−** Scaffolds Next.js projects only; no other frameworks mentioned
- **−** Requires installing and authenticating at least one external CLI agent first
- **−** No Docker or compose setup; run from source with npm
- **−** MCP management UI and multi-agent workflows are still roadmap items

<sub>TypeScript, Claude Code, Codex CLI, Gemini (Antigravity CLI), OpenCode · Needs Node.js 20+, Git, Claude Code, Codex CLI, Antigravity CLI or OpenCode, GitHub, Vercel, Supabase (optional) · [Repo](https://github.com/anymorph-ai/claudable) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/claudable/)</sub>

<a name="loopforge"></a>
### #&#8288;12 [loopforge](https://github.com/tencent/loopforge) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: fair (73) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.4k · custom license · Dec 2026</sub>

**Runs coding-agent CLIs in sandboxes with repeatable SOP workflows and approvals.**

LoopForge is a self-hosted Go service where a chat bot (Main Bot) opens a Docker sandbox with your repositories, delegates to project roles and opens a PR. Repeatable delivery is defined as SOPs on a visual canvas, built from agent, script, human-gate and sub-SOP nodes. It wraps ten coding-agent CLIs, including Codex, Claude Code and OpenCode, rather than calling models itself.

- **+** SOP engine with human gates, send-back to a chosen step, and rerun from any node
- **+** Ten coding-agent CLIs selectable per conversation and per SOP role
- **+** Demo SOP of script plus approval runs without any API key
- **+** Tracks requirements, PR/MR status and token cost across chat and SOP runs
- **−** Sandboxes use the host Docker socket; not suited to untrusted multi-tenant use
- **−** Signed-in users can read project data across the instance; signup is on by default
- **−** Chat workbench UI is Chinese only for now
- **−** Several executors install from npm on first use or are not bundled

<sub>Go, CodeBuddy, Codex, Claude Code, OpenCode · Needs Docker, Docker Compose, MySQL, Git, Python 3, curl · Docker · env example file · [Repo](https://github.com/tencent/loopforge) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/loopforge/)</sub>

<a name="magic"></a>
### #&#8288;13 [magic](https://github.com/polterguy/magic) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (34) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2026</sub>

**Self-hosted backend generator that builds secured APIs and apps from plain English.**

Magic Cloudlet is a .NET 10 backend with a React dashboard. It generates database CRUD endpoints, auth, role-based access and frontend files from natural-language prompts, in a language called Hyperlambda. Every endpoint in the modules folder can be exposed as an MCP tool through the mcp plugin, and it also includes OpenAPI import, a chatbot wizard and a sandbox endpoint for caller-supplied code.

- **+** Generates secured CRUD APIs over MySQL, PostgreSQL, SQL Server or MariaDB schemas
- **+** Built-in MCP server turns each endpoint into a tool for Claude, Cursor or Codex
- **+** Saved code runs immediately, with no build or deploy step
- **+** MIT license; Docker Compose setup with ports 4444 (API) and 5555 (dashboard)
- **−** Apps are written in Hyperlambda, a niche language, so skills and code do not carry over
- **−** Code generator is the author's proprietary LLM, not an open model
- **−** Defaults to OpenAI; semantic retrieval still needs OpenAI embeddings even with Ollama
- **−** Default login is root/root; the benchmark is single-machine and not independently replicated

<sub>C#, OpenAI, Ollama, HuggingFace · Needs OpenAI API key (default), Docker Compose, SQLite · README: alternative to Cursor, Lovable, Replit · [Repo](https://github.com/polterguy/magic) · [📖 Docs ↗](https://docs.ainiro.io/getting-started/) · [🌐 Site ↗](https://hyperlambda.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/magic/)</sub>

<a name="warren"></a>
### #&#8288;14 [warren](https://github.com/jayminwest/warren) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: niche (16) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 522 · MIT · Nov 2026</sub>

**Runs coding agents as sandboxed, monitored jobs that push Git branches.**

Warren dispatches coding-agent harnesses (Pi and Claude Code adapters) against a repository in a fresh worktree, inside a bwrap/sandbox-exec sandbox, a sibling Docker container, or a Kubernetes pod. It handles the run lifecycle, spend caps, live event streams, cancellation, recovery and Git push with optional PR creation, behind one HTTP API, CLI and UI. The repository is marked no longer maintained as of Nov 2026; development continues in a fork.

- **+** Three runtime providers (local sandbox, Docker, Kubernetes pod) share one run lifecycle
- **+** Spend limits, live events, steering and cancellation built into each run
- **+** Watchdogs reconcile lost processes and pods; finalization salvages work before teardown
- **+** Public read-only instance shows real runs; MIT licensed
- **−** Upstream marked no longer maintained in Nov 2026; active work is in a fork
- **−** Single bearer token; no named users, RBAC or per-user attribution
- **−** Only Pi and Claude Code harness adapters ship; GitHub is the default forge
- **−** Pre-1.0 (0.19.3); suited to one operator or small trusted team

<sub>TypeScript, Pi harness, Claude Code harness · Needs Bun, GitHub (App or token), bwrap or sandbox-exec, Docker, or Kubernetes, Model credentials (subscription or API key) · Docker · env example file · [Repo](https://github.com/jayminwest/warren) · [▶️ Demo ↗](https://app.warren.run) · [🌐 Site ↗](https://warren.run) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/warren/)</sub>

<a name="runtime"></a>
### #&#8288;15 [e2b-dev/runtime](https://github.com/e2b-dev/runtime) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: known (42) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · Apache-2.0 · Dec 2026</sub>

**Firecracker microVM sandbox backend for running untrusted AI agent code.**

Go backend behind E2B Cloud: a REST API, a per-node orchestrator that drives Firecracker, an in-VM agent (envd), an edge proxy and a template builder. Each sandbox is a microVM restored from a snapshot with lazy memory paging, and it can be paused, resumed or forked. A single-host Embed package runs the stack on a Linux machine with KVM.

- **+** Hardware isolation per sandbox: own microVM, cgroup, network namespace and nftables egress rules
- **+** Pause, resume and fork of live sandboxes, with up to 100 forks per request
- **+** Templates built from Docker images with hashed, cached layers
- **+** Single-host Embed package, plus Terraform for GCP, AWS and Azure and a Kubernetes manifest
- **−** Requires a Linux host with KVM; no macOS or Windows host support
- **−** Needs PostgreSQL, Redis, ClickHouse and object storage, so it is heavy to operate
- **−** Embed is limited to one machine; multi-node production is a paid enterprise deployment
- **−** Architecture is complex; the README tells readers to study the architecture doc first

<sub>Go · Needs Linux with KVM, Firecracker, PostgreSQL, Redis, ClickHouse, Object storage, Docker Compose (Embed) · [Repo](https://github.com/e2b-dev/runtime) · [📖 Docs ↗](https://docs.e2b.dev/) · [🌐 Site ↗](https://e2b.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/runtime/)</sub>

<a name="opengame"></a>
### #&#8288;16 [opengame](https://github.com/nexu-io/opengame) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.7k · Apache-2.0 · Dec 2026</sub>

**Prompt-driven game studio for building and remixing browser games.**

OpenGame connects to 22 local coding agents, including Claude Code, Codex CLI, and Gemini CLI. Game Studio can start from a prompt or remix one of 25 editable HTML5 and Three.js templates, then run logic checks, balance simulations, and headless Chromium playtests.

- **+** Templates include editable source, deterministic game logic, and automated test hooks.
- **+** Remixing lets you replace art and music while keeping physics and win conditions.
- **+** Exports 9:16 playable ads as single-file HTML for nine ad networks.
- **−** Agent integration requires installing the OpenGame skill and connecting to the local MCP server.
- **−** Playing or remixing most templates downloads assets on first use.

<sub>TypeScript, DeepSeek V4.1 Flash, Claude Fable 5.2, Claude Opus, Gemini · Needs Git, Git LFS, npm, Node.js 22.18+, Compatible local coding agent for AI workflows · Docker · [Repo](https://github.com/nexu-io/opengame) · [📖 Docs ↗](https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/opengame/)</sub>

<a name="sandboxd"></a>
### #&#8288;17 [sandboxd](https://github.com/tastyeffectco/sandboxd) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: niche (30) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Dec 2026</sub>

**Self-hosted engine that runs coding agents in sandboxes with preview URLs.**

sandboxd is a Go control plane that, per HTTP request, starts an isolated Docker container, runs a coding agent (OpenCode, Claude Code, Codex or Pi) against a prompt, and exposes the app at a Traefik preview URL. State is kept in SQLite, and idle sandboxes sleep and wake on demand. It has a /v1 API, an optional web console and an Electron desktop app.

- **+** Small stack: one Go program driving Docker, Traefik and SQLite, no Kubernetes or queue
- **+** Four agents supported; OpenCode free models need no account, compatible endpoints work
- **+** Credentials are injected by a proxy, so keys never enter a sandbox
- **+** Every task is checkpointed and revertible; snapshots, fork and restore included
- **−** Beta 0.x; breaking changes expected before 1.0
- **−** Container isolation only, not VMs; API auth is off by default
- **−** Single-server design; no multi-node scaling described
- **−** Public preview URLs need paid sandboxd Cloud or your own domain and TLS

<sub>Go, OpenCode free models, Claude Code (subscription or API key), Codex (ChatGPT subscription, OpenAI-compatible), Pi · Needs Docker, Docker Compose plugin, git, Traefik, SQLite · env example file · [Repo](https://github.com/tastyeffectco/sandboxd) · [▶️ Demo ↗](https://sandboxd.io/demo/) · [📖 Docs ↗](https://sandboxd.io/quickstart) · [🌐 Site ↗](https://sandboxd.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/sandboxd/)</sub>

<a name="llamacoder"></a>
### #&#8288;18 [llamacoder](https://github.com/nutlope/llamacoder) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: weak (19) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.2k · MIT · Oct 2026</sub>

**Next.js app that turns one prompt into a small React app.**

Llama Coder sends a text prompt to Llama 3.1 405B through Together AI and renders the generated app in a sandboxed iframe using esbuild-wasm and esm.sh. It is a Next.js app router project with Tailwind, Prisma on PostgreSQL, and optional screenshot uploads to S3.

- **+** In-browser preview via esbuild-wasm and esm.sh in a sandboxed iframe
- **+** MIT license, plain Next.js and Tailwind codebase that is easy to fork
- **+** Optional Braintrust observability and screenshot uploads
- **−** Requires a Together AI API key; no other LLM providers documented
- **−** Needs a PostgreSQL database (Neon suggested) even for local runs
- **−** Screenshot uploads need S3 credentials and a bucket lifecycle rule
- **−** No Docker setup or release; run from source with npm

<sub>TypeScript, Llama 3.1 405B · Needs Together AI API, PostgreSQL (Neon), Prisma, S3 bucket (screenshot uploads), Braintrust (optional), esm.sh · [Repo](https://github.com/nutlope/llamacoder) · [▶️ Demo ↗](https://www.llamacoder.io) · [🌐 Site ↗](https://www.llamacoder.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/llamacoder/)</sub>

<a name="vibesdk"></a>
### #&#8288;19 [vibesdk](https://github.com/cloudflare/vibesdk) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (64) · Freshness: active (90) · Maintenance: patchy (39) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.5k · MIT · Oct 2026</sub>

**Self-hosted prompt-to-app platform on Cloudflare Workers and Durable Objects.**

Bun and Vite project that runs a coding agent (Cloudflare Think) in a Durable Object per project, keeps files in a SpaceDO workspace, stores git history in Cloudflare Artifacts, loads previews as Dynamic Workers and gives each generated app SQLite via Durable Object Facets. Models route through AI Gateway; D1 holds platform data. Needs a Workers Paid plan, Workers for Platforms and a custom domain with wildcard DNS.

- **+** Previews load as Dynamic Workers; no long-running dev server
- **+** Restore points and rollback via Cloudflare Artifacts
- **+** bun run setup provisions resources, AI Gateway, auth and migrations
- **+** Bash is disabled in the agent; tool boundaries are explicit
- **−** Requires Workers Paid plan, Workers for Platforms and wildcard DNS for previews
- **−** Entirely Cloudflare-specific; nothing is portable to other hosts
- **−** Feature toggles live in the dashboard, not in wrangler.jsonc
- **−** Long setup guide with several API token permissions to get right

<sub>TypeScript, Cloudflare AI Gateway (configured providers) · Needs Cloudflare account with Workers Paid plan, Cloudflare AI Gateway, D1, model provider API key, custom domain with wildcard DNS · [Repo](https://github.com/cloudflare/vibesdk) · [▶️ Demo ↗](https://build.cloudflare.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vibesdk/)</sub>

<a name="open-agents"></a>
### #&#8288;20 [open-agents](https://github.com/vercel-labs/open-agents) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (68) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.9k · MIT · Dec 2026</sub>

**Migration notice and website source for Vercel's former cloud coding agent.**

Open Agents was a Vercel Labs project for running background coding agents in the cloud. The README now says it has moved to the eve framework, and this repository holds only the site served at open-agents.dev (apps/web). The legacy agent code is reachable only through an older commit, cf865e94.

- **+** README maps each Open Agents feature to its eve Coding Agent equivalent
- **+** Legacy implementation stays available at a pinned commit, cf865e94
- **+** Points to eve templates for Slack and GitHub coding agents
- **+** MIT licensed, TypeScript
- **−** Agent code is no longer in the default branch; only the website remains
- **−** Successor eve templates run on Vercel Sandbox, Workflows and AI Gateway
- **−** No release published
- **−** Legacy version is not maintained here, per the migration notice

<sub>TypeScript · [Repo](https://github.com/vercel-labs/open-agents) · [▶️ Demo ↗](https://open-agents.dev/) · [📖 Docs ↗](https://eve.dev/docs/getting-started) · [🌐 Site ↗](https://open-agents.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/open-agents/)</sub>

<a name="open-lovable"></a>
### #&#8288;21 [open-lovable](https://github.com/firecrawl/open-lovable) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 29k · MIT · Oct 2026</sub>

**Chat-driven React app builder that clones sites via Firecrawl and runs code in sandboxes.**

Next.js app where you describe a React app in chat and an LLM generates and edits the code inside a remote sandbox (Vercel Sandbox by default, or E2B). It uses the Firecrawl API to scrape existing sites as reference material. The LLM can be Gemini, Anthropic, OpenAI or Groq, with optional Morph for faster edit application.

- **+** Supports four LLM providers: Gemini, Anthropic, OpenAI and Groq, chosen via env keys
- **+** Sandbox backend is switchable between Vercel Sandbox and E2B with one variable
- **+** Setup is clone, install, set .env.local, run pnpm dev on port 3000
- **+** MIT licensed
- **−** Requires a Firecrawl API key; it is listed as required
- **−** Needs a Vercel or E2B account for sandboxes; no local sandbox option documented
- **−** Described as an example app; no docs on deployment, auth or persistence
- **−** No Dockerfile or compose file, and no tagged releases

<sub>TypeScript, Gemini, Anthropic, OpenAI, Groq · Needs Firecrawl API, Vercel Sandbox or E2B, Morph (optional) · env example file · [Repo](https://github.com/firecrawl/open-lovable) · [🌐 Site ↗](https://firecrawl.dev/?ref=open-lovable-github) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/open-lovable/)</sub>

<a name="monkeycode"></a>
### #&#8288;22 [monkeycode](https://github.com/chaitin/monkeycode) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: popular (63) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.4k · AGPL-3.0 · Dec 2026</sub>

**Team AI workbench for office, coding and design tasks with admin controls.**

MonkeyAI (百智办公) is a self-hostable workbench where team members describe office, coding or design tasks in natural language and an AI produces the deliverable. An admin panel shares models, knowledge bases, skills, MCP connectors and rules across the team, with permission control, usage audit, statistics and billing. Desktop clients exist for Windows, macOS and Linux, plus a web client.

- **+** Admin panel covers shared resources, permissions, usage audit, statistics and billing
- **+** Connects your own model services and MCP connectors
- **+** Desktop clients for Windows, macOS (arm64, x64) and Linux, plus web
- **+** Public demo server and demo admin console with login provided
- **−** Free edition limited to 10 seats; cloud desktop and support are paid only
- **−** README and docs are in Chinese only
- **−** Android, iOS, Linux ARM64 and HarmonyOS clients not yet available
- **−** Install uses a curl-piped shell script from the vendor's server

<sub>TypeScript, Team-configured model services, MCP connectors · Needs External LLM provider, MCP connectors (optional) · [Repo](https://github.com/chaitin/monkeycode) · [▶️ Demo ↗](https://demo.work.baizhi.cloud/) · [📖 Docs ↗](https://work.docs.baizhi.cloud/) · [🌐 Site ↗](https://work.baizhi.cloud/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/monkeycode/)</sub>

<a name="grasp"></a>
### #&#8288;23 [grasp](https://github.com/cocofhu/grasp) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 355 · MIT · Dec 2026</sub>

**Self-hosted workspace running coding agent CLIs in sandboxes with approval gates.**

Grasp runs coding-agent CLIs (Cursor, Claude Code, Codex, CodeBuddy, Trae, OpenCode, DeepSeek Harness, Kimi Code) in Docker, Kubernetes or E2B sandboxes. Tasks run either as a finite-state-machine workflow on a Vue Flow canvas (clarify, implement, test, human gate, PR) or as a single Solo session. Specs, plans and test results are versioned artifacts, and a Go server with SQLite tracks runs and token cost.

- **+** Workflows are explicit FSM graphs with success, failure and rollback edges and attempt caps
- **+** Human gates pause runs; reviewers without an account can use one-time share links
- **+** Wraps eight agent CLIs and three sandbox backends instead of tying to one vendor
- **+** Tracks token and cost by workflow and model, with versioned artifacts per run
- **−** Quick start needs a Linux host because services use host networking
- **−** Requires your own API key or login for the chosen coding tool
- **−** Release notes require empty databases and volumes, so upgrades may not migrate data
- **−** Full setup spans several services: server, gateway and sandbox runtime

<sub>Go, Cursor, Claude Code, Codex, CodeBuddy · Needs Docker, Docker Compose, Git, Coding agent CLI credential, Kubernetes or E2B (optional) · env example file · [Repo](https://github.com/cocofhu/grasp) · [📖 Docs ↗](https://github.com/cocofhu/grasp/blob/main/docs/content/en/guide/quick-start.md) · [🌐 Site ↗](https://www.approving-ai.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/grasp/)</sub>

<a name="fragments"></a>
### #&#8288;24 [fragments](https://github.com/e2b-dev/fragments) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.4k · Apache-2.0 · Oct 2026</sub>

**Open-source Claude Artifacts alternative that runs AI-generated apps in sandboxes.**

Next.js 14 app that takes a chat prompt, has an LLM generate code, and runs it in an E2B cloud sandbox with a live preview. Built-in stacks are Python interpreter, Next.js, Vue.js, Streamlit and Gradio, and more can be added as E2B sandbox templates. It supports OpenAI, Anthropic, Google AI, Mistral, Groq, Fireworks, Together AI and Ollama.

- **+** Adds stacks via an E2B Dockerfile plus an entry in lib/templates.json
- **+** Eight LLM providers including Ollama; custom models and providers are config edits
- **+** Generated code runs in E2B sandboxes, with npm and pip packages installable
- **+** Optional Morph Apply model for faster code edits
- **−** Requires an E2B API key; sandbox execution is not self-hosted in this setup
- **−** No Dockerfile or compose file; README documents only npm run dev and build
- **−** No tagged releases
- **−** README lists Next.js 14, which may lag current Next.js

<sub>TypeScript, OpenAI, Anthropic, Google AI, Google Vertex · Needs E2B API key, LLM provider API key, Supabase (optional, auth), Vercel/Upstash KV (optional), PostHog (optional), Morph API key (optional) · env example file · [Repo](https://github.com/e2b-dev/fragments) · [▶️ Demo ↗](https://fragments.e2b.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/fragments/)</sub>

<a name="runtm"></a>
### #&#8288;25 [runtm](https://github.com/runtm-ai/runtm) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 306 · custom license · Dec 2026</sub>

**Local sandboxes for coding agents that deploy to HTTPS.**

Runtm runs Claude Code, Cursor, Codex, and Gemini CLI in persistent local workspaces with OS-level isolation. Agents can deploy their work to live HTTPS URLs and inspect build, deploy, and runtime logs. Deployed machines stop when idle and wake on incoming traffic.

- **+** Local sandboxes start in under 100 ms without containers.
- **+** Stopped sessions preserve files and can be reattached.
- **+** One command deploys a sandbox workspace to a live HTTPS URL.
- **−** Local sandboxing targets Linux and macOS.
- **−** Self-hosting requires the separate runtm-dev CLI.

<sub>Python · Needs bubblewrap (Linux), Seatbelt (macOS) · env example file · [Repo](https://github.com/runtm-ai/runtm) · [▶️ Demo ↗](https://github.com/user-attachments/assets/8d6d5ab8-a5c4-4a3d-8ef1-5d20b67ed3ee) · [📖 Docs ↗](https://docs.runtm.com) · [🌐 Site ↗](https://runtm.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/runtm/)</sub>

<a name="tiny-engine"></a>
### #&#8288;26 [tiny-engine](https://github.com/opentiny/tiny-engine) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: known (48) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · MIT · Nov 2026</sub>

**Low-code platform builder with a Vue designer, CLI scaffolding and plugin extensions.**

TinyEngine is a framework for building customized low-code platforms. A CLI (@opentiny/tiny-engine-cli) scaffolds a platform project whose designer you can extend with plugins and third-party components, and it can generate deployable source code that runs without the engine. The README also says the platform connects to LLMs to help build applications, but gives no providers or setup.

- **+** CLI scaffolds a new platform: npx @opentiny/tiny-engine-cli create-platform
- **+** Generates deployable source code that runs without the engine
- **+** Accepts third-party components and custom extension plugins
- **+** Local mock server lets pnpm dev run without a backend
- **−** Full backend features need the separate Java backend repository
- **−** LLM integration is mentioned without providers or configuration details
- **−** Mock server only covers basic backend behavior
- **−** AI is a side feature; the core is a low-code designer, not prompt-to-app

<sub>Vue · Needs Node.js 18+, pnpm 9+, tiny-engine-backend-java (optional, for full backend) · Docker · [Repo](https://github.com/opentiny/tiny-engine) · [▶️ Demo ↗](https://opentiny.design/tiny-engine#/tiny-engine-editor) · [📖 Docs ↗](https://docs.opentiny.design/tiny-engine) · [🌐 Site ↗](https://opentiny.design/tiny-engine) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tiny-engine/)</sub>

<a name="openui"></a>
### #&#8288;27 [wandb/openui](https://github.com/wandb/openui) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: widely used (90) · Freshness: recent (75) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 23k · Apache-2.0 · Jun 2026</sub>

**Describe a UI in text, preview it live, and convert it to React or Svelte.**

OpenUI is a prompt-to-UI generator from Weights & Biases. You describe a component, it renders live in the browser, and you can ask for changes or convert the HTML to React, Svelte or Web Components. A Python backend routes to OpenAI, Groq, Ollama or any LiteLLM-supported model, and the web UI is served on port 7878.

- **+** Works with OpenAI, Groq, Anthropic, Gemini, Mistral, Cohere, Ollama and OpenAI-compatible endpoints
- **+** Converts generated HTML to React, Svelte or Web Components
- **+** Custom LiteLLM proxy config can override the auto-generated one
- **+** Runs from a Docker image, docker-compose, or from source with uv
- **−** Generates single UI components, not full apps with backends or deployment
- **−** Local Ollama via docker-compose is described as likely very slow
- **−** README calls it less polished than v0
- **−** No tagged releases; Docker image is the main install path

<sub>TypeScript, OpenAI, Groq, Anthropic, Gemini · Needs Docker, uv, LiteLLM, Ollama (optional) · ⚠️ .env file committed · [Repo](https://github.com/wandb/openui) · [▶️ Demo ↗](https://openui.fly.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openui/)</sub>

<a name="tkinter-designer"></a>
### #&#8288;28 [tkinter-designer](https://github.com/parthjadhav/tkinter-designer) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (78) · Freshness: recent (70) · Maintenance: weak (29) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · BSD-3-Clause · Nov 2026</sub>

**Generates Tkinter GUI code from Figma designs via the Figma API.**

Tkinter Designer is a Python CLI, installed with `pip install tkdesigner`, that reads a Figma file through the Figma API and writes a Tkinter `gui.py` plus the image assets it needs. It takes a Figma URL and API token, and supports a class-based template, a multi-frame pages template with Back/Next navigation, and ttk themes. It is deterministic design-to-code conversion, not an LLM tool.

- **+** Installs with pip; CLI takes a Figma URL and token
- **+** Multi-frame apps with Back/Next navigation via --template pages
- **+** Generated gui.py imports without starting mainloop, so you can regenerate the UI later
- **+** Offers class-based output and ttk themes
- **−** Requires a Figma account, API token and network access to the Figma API
- **−** Generates UI layout only; event logic must be written separately
- **−** Last release was January 2023, so the PyPI package may lag the repo
- **−** Output depends on how the Figma design is structured

<sub>Python · Needs Python 3.9+, Figma API token, Figma · Docker · [Repo](https://github.com/parthjadhav/tkinter-designer) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tkinter-designer/)</sub>

<a name="heyputer-builder"></a>
### #&#8288;29 [heyputer/builder](https://github.com/heyputer/builder) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 386 · Apache-2.0 · Nov 2026</sub>

**Browser-based prompt-to-website and app builder on Puter.js.**

AI Builder turns plain-language descriptions into websites and apps, with a live preview, chat and click-to-select visual editing, version history and publishing to a public URL. Backend features such as auth, storage, database, AI and serverless functions come from Puter.js, so generated projects need no separate API keys. It can connect remote MCP servers and start from templates.

- **+** Live preview plus chat and element-select editing in one browser UI
- **+** Version history lets you restore earlier states of a project
- **+** Generated apps get auth, storage, database and AI via Puter.js without API keys
- **+** Supports remote MCP server connections and starter templates
- **−** Generated apps depend on the Puter.js platform for backend services
- **−** No Docker or compose files; install is clone and npm run dev only
- **−** No tagged releases
- **−** README gives no model list, configuration options or self-hosting details

<sub>JavaScript · Needs Puter.js · README: alternative to Lovable, v0, Replit · [Repo](https://github.com/heyputer/builder) · [▶️ Demo ↗](https://builder.puter.com/) · [📖 Docs ↗](https://developer.puter.com/) · [🌐 Site ↗](https://builder.puter.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/heyputer-builder/)</sub>

<a name="codesandbox-client"></a>
### #&#8288;30 [codesandbox-client](https://github.com/codesandbox/codesandbox-client) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: widely used (82) · Freshness: recent (70) · Maintenance: weak (18) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · custom license · Sep 2026</sub>

**Browser-based online IDE client for web development and prototyping.**

The web client of CodeSandbox, an online IDE for creating, running and sharing web projects from a browser. The repository holds only the client; the Phoenix API server and Nginx config live elsewhere, and the README describes no AI features. Last release was 2024-08-26 and the license is reported as NOASSERTION.

- **+** Full IDE for web projects that runs in a browser on any device
- **+** Documentation is published on the CodeSandbox website
- **+** Git Extractor and CLI are open source in a separate repository
- **−** Client only; the Phoenix API server is not in this repository
- **−** License is not identified (NOASSERTION)
- **−** README mentions no AI or prompt-to-app features
- **−** Last tagged release dates from 2024-08-26

<sub>JavaScript · Needs Phoenix API server, Nginx · Docker · ⚠️ .env file committed · [Repo](https://github.com/codesandbox/codesandbox-client) · [📖 Docs ↗](https://codesandbox.io/docs/learn/introduction/overview) · [🌐 Site ↗](https://codesandbox.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/codesandbox-client/)</sub>

<a name="lealone"></a>
### #&#8288;31 [lealone](https://github.com/lealone/lealone) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: known (46) · Freshness: recent (70) · Maintenance: patchy (38) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · custom license · Oct 2026</sub>

**Java database and service runtime with a built-in LLM agent for prompt-to-app.**

Lealone is a Java project that runs from a single jar and exposes an agent mode. In that mode, a prompt such as "implement a todo app" returns a URL for the generated app. It also lets you declare services, tables and workflows in SQL-like statements (create service, create workflow) and serves them over HTTP on port 8080. LLM providers are Doubao and DeepSeek.

- **+** Run with one jar via java -jar; no Docker or external database step in the README
- **+** Services, tables and workflows declared in SQL-like syntax and callable as HTTP URLs
- **+** Agent mode generates a runnable app from one prompt in about 20 seconds
- **−** Only Doubao and DeepSeek are supported as LLM providers
- **−** README is Chinese only and gives no architecture or API reference
- **−** Only an 8.0.0-SNAPSHOT jar is offered; last tagged release is from 2024
- **−** License is not a recognized SPDX type (NOASSERTION); terms must be read in LICENSE.md

<sub>Java, doubao, deepseek · Needs JDK 21+, Maven (to build), Doubao or DeepSeek API key · [Repo](https://github.com/lealone/lealone) · [🌐 Site ↗](https://lealone-plugins.github.io/lealone.github.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lealone/)</sub>

<a name="tinykit"></a>
### #&#8288;32 [tinykit](https://github.com/tinykit-studio/tinykit) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (18) · Freshness: active (87) · Maintenance: patchy (31) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 534 · MIT · Nov 2026</sub>

**Self-hosted agentic app builder serving many apps from one PocketBase server.**

Tinykit is a prompt-to-app builder in the vein of Lovable or v0 that runs on your own server, backed by PocketBase. An AI agent writes one Svelte file per app and creates realtime tables and content fields. Each app is served from its own domain, with the editor at /tinykit/studio. It connects to OpenAI, Anthropic, Gemini, DeepSeek or an OpenAI-compatible server, and templates work without an LLM key.

- **+** Domain-based routing serves many apps from one server, editor at /tinykit/studio
- **+** Bring your own LLM: OpenAI, Anthropic, Gemini, DeepSeek or OpenAI-compatible endpoint
- **+** Snapshots on every change allow undo; built-in realtime tables, image uploads, content fields
- **+** Templates and manual editing work without any LLM API key
- **−** README describes it as early alpha
- **−** Custom endpoints use Chat Completions only and need a tool-calling model
- **−** Local coding-agent and subscription-based integrations are not included
- **−** Each app is a single Svelte file, which limits project structure

<sub>Svelte, OpenAI, Anthropic, Gemini, DeepSeek · Needs PocketBase, Node.js 22+ · Docker · env example file · [Repo](https://github.com/tinykit-studio/tinykit) · [📖 Docs ↗](https://docs.tinykit.studio) · [🌐 Site ↗](https://tinykit.studio) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tinykit/)</sub>

<a name="adorable"></a>
### #&#8288;33 [adorable](https://github.com/freestyle-sh/adorable) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: niche (26) · Freshness: active (95) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 842 · MIT · Aug 2026</sub>

**Prompt-to-app builder running agents in persistent Freestyle VMs.**

Adorable is a Next.js app where a chat agent writes and runs code inside a Freestyle VM, with a live preview URL and terminals. Each project gets a dev VM and a production VM; publishing rsyncs source into the production VM without a build step and snapshots the dev VM for rollback. Project state is stored as JSON files on the VM, with no database.

- **+** Publish takes about 4s via rsync into a running server, with snapshot-based rollback
- **+** Base snapshot includes a compiled dev server, so previews start in about 1.7s
- **+** No database: project metadata and chats are JSON files on the project VM
- **+** Supports OpenAI and Anthropic through the Vercel AI SDK, plus GitHub import
- **−** Requires a Freestyle account and API key for compute
- **−** Production VM runs npm run dev, not a built app
- **−** GitHub import is limited to public repositories
- **−** Base snapshot must be rebuilt with npm run bootstrap when the template changes

<sub>TypeScript, OpenAI, Anthropic · Needs Freestyle VMs (API key), OpenAI or Anthropic API key · [Repo](https://github.com/freestyle-sh/adorable) · [🌐 Site ↗](https://freestyle.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/adorable/)</sub>

<a name="writer-framework"></a>
### #&#8288;34 [writer-framework](https://github.com/writer/writer-framework) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: known (37) · Freshness: recent (70) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Sep 2026</sub>

**Python framework with a drag-and-drop visual editor for AI apps.**

Writer Framework lets you build a web UI in a browser-based visual editor and write the backend logic in Python. The CLI covers scaffolding, editing and running (`writer create`, `writer edit`, `writer run`). It keeps UI and business logic separate and supports Python 3.9.2 through 3.12 on Linux, Mac and Windows.

- **+** Visual drag-and-drop editor opens in the browser with `writer edit`
- **+** Backend is plain Python, with UI kept separate from business logic
- **+** Installs with `pip install writer`; `writer hello` creates a demo app
- **+** Apache-2.0 licensed
- **−** Python support stops at 3.12 per the README
- **−** Last release is 2024-12-02, far behind the latest commit
- **−** No Dockerfile or compose file provided

<sub>Python · [Repo](https://github.com/writer/writer-framework) · [📖 Docs ↗](https://dev.writer.com/framework/quickstart) · [🌐 Site ↗](https://www.writer.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/writer-framework/)</sub>

<a name="micracode"></a>
### #&#8288;35 [micracode](https://github.com/jamessdevops/micracode) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 304 · MIT · Nov 2026</sub>

**Web app builder from natural language prompts.**

Micracode streams generated code into a workspace where you can iterate by chat, edit files in Monaco, and preview the app live. The Electron 33 desktop app runs the backend in-process and saves projects as plain folders in ~/opener-apps/ by default. It uses an API key from OpenAI, Google Gemini, or Anthropic.

- **+** The macOS app runs without a separate backend or database.
- **+** Generated projects are saved as plain folders you can edit outside Micracode.
- **+** Public static previews through temp.md can be updated at the same URL or revoked.
- **−** Code generation requires an API key from OpenAI, Google Gemini, or Anthropic.
- **−** Version control, checkpoints, snapshots, and project download endpoints return HTTP 501.
- **−** Shared previews are public and static.

<sub>TypeScript, OpenAI, Google Gemini, Anthropic · Needs API key for OpenAI, Google Gemini, or Anthropic, Node.js 22.18.0 and Bun >= 1.1.0 for source development, temp.md for optional public static previews · env example file · [Repo](https://github.com/jamessdevops/micracode) · [📖 Docs ↗](https://github.com/jamessdevops/micracode/blob/3a163645706a32b6679228cd3ecc7fbd0645006b/docs/README.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/micracode/)</sub>

<a name="chef"></a>
### #&#8288;36 [chef](https://github.com/convex/chef) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: popular (59) · Freshness: slowing (32) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · Apache-2.0 · Mar 2026</sub>

**Prompt-to-app builder that generates full-stack web apps on a Convex backend.**

Chef is a fork of the bolt.diy stable branch that generates web apps backed by Convex, giving them a database, auth, file uploads, real-time queries and background workflows. The agent loop in `chef-agent/` injects a system prompt, defines tools and calls Anthropic, Google, OpenAI or xAI models. It can run locally, but sign-in depends on Convex's hosted control plane and an OAuth app.

- **+** Generated apps get database, auth, file storage and workflows from Convex without extra config
- **+** System prompt is published with each release, so the agent behavior can be inspected
- **+** Supports Anthropic, Google, OpenAI and xAI keys, set in .env.local or the settings page
- **+** Includes a test harness (test-kitchen) for the agent loop and a CLI (chefshot)
- **−** Auth is tied to Convex's internal control plane; forks for production must replace it
- **−** Local setup needs a Convex account, an OAuth app and several environment variables
- **−** Locked to Convex as the backend; no other database or backend option
- **−** Must be opened at 127.0.0.1; localhost does not work; no Docker setup provided

<sub>TypeScript, Anthropic, Google, OpenAI, xAI · Needs Convex (hosted control plane), Convex OAuth application, WorkOS client ID, Node.js via nvm, pnpm · sign-in: WorkOS · [Repo](https://github.com/convex/chef) · [▶️ Demo ↗](https://chef.convex.dev) · [📖 Docs ↗](https://docs.convex.dev/chef) · [🌐 Site ↗](https://chef.convex.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/chef/)</sub>

<a name="coding-agent-template"></a>
### #&#8288;37 [coding-agent-template](https://github.com/vercel-labs/coding-agent-template) <sub>score [23](../README.md#-how-we-rank "Score 23/100. Adoption: known (40) · Freshness: quiet (25) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Feb 2026</sub>

**Run Claude Code, Codex and other coding CLIs in Vercel Sandbox.**

Next.js 15 app with Drizzle on Postgres that lets signed-in users (GitHub or Vercel OAuth) submit a repo URL and a task, runs Claude Code, Codex CLI, Copilot CLI, Cursor CLI, Gemini CLI or opencode in a Vercel Sandbox, and commits to an AI-named branch. Per-user API keys and tokens are encrypted at rest; MCP servers can be attached for Claude Code. Needs Vercel sandbox credentials, JWE_SECRET and ENCRYPTION_KEY.

- **+** Six coding agents selectable per task
- **+** Per-user OAuth, GitHub tokens and API keys encrypted at rest
- **+** Sandbox timeout (5 min to 5 h) and keep-alive for follow-ups
- **+** One-click Vercel deploy provisions Neon Postgres
- **−** Vercel Sandbox only; needs a Vercel token, team and project id
- **−** Default MAX_MESSAGES_PER_DAY is 5 per user
- **−** v2.0.0 broke v1 deployments; migration guide required
- **−** No tests mentioned; last commit 2026-02

<sub>TypeScript, Claude Code, OpenAI Codex CLI, GitHub Copilot CLI, Cursor CLI · Needs PostgreSQL (Neon), Vercel Sandbox credentials, GitHub or Vercel OAuth app, agent API keys (Anthropic, OpenAI, Cursor, Gemini, AI Gateway) · GitHub template · [Repo](https://github.com/vercel-labs/coding-agent-template) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/coding-agent-template/)</sub>

<a name="formcms"></a>
### #&#8288;38 [formcms](https://github.com/formcms/formcms) <sub>score [22](../README.md#-how-we-rank "Score 22/100. Adoption: niche (2) · Freshness: recent (71) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 269 · MIT · May 2026</sub>

**.NET CMS that generates schemas, APIs and pages from prompts, with a built-in MCP server.**

FormCMS is a .NET content platform with a Node.js (Fastify) admin UI called FormMate. You describe entities, data, queries and pages in plain English, and it generates the schemas, REST/GraphQL APIs and UI. A built-in MCP endpoint lets agents such as Cursor, Codex and Antigravity design schemas, seed data and deploy from chat.

- **+** Built-in MCP server over SSE at /mcp/sse for Cursor, Codex and Antigravity
- **+** Supports SQLite, PostgreSQL, SQL Server and MySQL
- **+** Single docker run with SQLite gets admin, REST API and MCP running on port 5000
- **+** Public live demo, plus video tutorials for three AI editors
- **−** Visual page builder and marketplace are roadmap items, not shipped
- **−** Performance figures (P95 under 200ms, 2,400+ QPS) come without hardware or test details
- **−** Mixed stack of .NET and Node.js raises the bar for customizing

<sub>C# · Needs PostgreSQL (optional), SQL Server (optional), MySQL (optional) · GitHub template · [Repo](https://github.com/formcms/formcms) · [▶️ Demo ↗](https://demo.formcms.com/mate) · [📖 Docs ↗](https://github.com/formcms/formcms/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/formcms/)</sub>

<a name="claude-artifact-runner"></a>
### #&#8288;39 [claude-artifact-runner](https://github.com/claudio-silva/claude-artifact-runner) <sub>score [6](../README.md#-how-we-rank "Score 6/100. Adoption: niche (20) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 590 · MIT · Nov 2025</sub>

**CLI that runs, builds or scaffolds React projects from Claude Artifact files.**

An npx tool and Vite project template that takes a Claude Artifact saved as .tsx or .jsx and runs it in a dev server, builds it to a single HTML file or multi-file output, or creates an editable project. The template bundles React 18, Tailwind 3, shadcn/ui, Recharts, Lucide and Three.js to match the Artifacts environment. Several artifacts can be combined into a multi-page app with file-based routing.

- **+** Single command runs a .tsx or .jsx artifact without creating a project first
- **+** Single-file build outputs one HTML file that can be hosted statically or opened via file://
- **+** Bundled libraries mirror the Artifacts environment: Recharts, Three.js, shadcn/ui, Lucide
- **+** Subcommands (run, build, view, create) also work in CI and via a Docker image
- **−** Client-side only: no backend, database or API layer is provided
- **−** Mermaid, SVG and other document-type artifacts are out of scope
- **−** Library versions may drift from what Anthropic currently uses in Artifacts
- **−** Does not generate artifacts itself; you must download them from Claude manually

<sub>TypeScript · Needs Node.js >= 20, npm, git · GitHub template · [Repo](https://github.com/claudio-silva/claude-artifact-runner) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/claude-artifact-runner/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-vibe-coding/issues/new/choose).</sub>
