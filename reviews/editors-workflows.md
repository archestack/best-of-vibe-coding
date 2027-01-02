# ✏️ AI editors and workflow canvases reviews · Best of Vibe Coding

Rich-text editors with AI commands and node-based canvases for chaining model calls. Back to the [leaderboard](../README.md#%EF%B8%8F-ai-editors-and-workflow-canvases).

<sub>🌐 Also on the web: [AI editors and workflow canvases on archestack.com](https://archestack.com/best-of-vibe-coding/editors-workflows/), each project on its own page.</sub>

<a name="windmill"></a>
### 🥇 [windmill](https://github.com/windmill-labs/windmill) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 19k · custom license · Jan 2027</sub>

**Workflow engine and app builder where scripts become UIs, APIs and cron jobs.**

Windmill turns plain scripts in Python, TypeScript, Go, Bash, SQL and other languages into generated forms, HTTP endpoints and scheduled jobs. Scripts compose into flows, data pipelines, AI agents and React or Svelte apps. The Rust backend runs stateless API servers and workers that pull jobs from a Postgres queue, with nsjail sandboxing and Git sync.

- **+** Stateless Rust API servers and workers; Postgres is the only required datastore
- **+** Typed script arguments generate forms, endpoints and CLI commands automatically
- **+** Triggers include schedules, webhooks, HTTP routes, Kafka, WebSockets and email
- **+** Git sync, CLI and VS Code extension, plus review gates and dev-to-prod promotion
- **−** Community Edition license restricts reselling, wrapping or re-exposing it in your product
- **−** Some features (agent workers, indexer, license key) are Enterprise Edition only
- **−** Deno and PHP runtimes ship only in the windmill-full images
- **−** Maintainers are not seeking outside contributions; only small, trivial PRs accepted

<sub>Rust · Needs PostgreSQL, Caddy (in the compose setup) · Docker · ⚠️ .env file committed · README: alternative to Lovable · [Repo](https://github.com/windmill-labs/windmill) · [▶️ Demo ↗](https://app.windmill.dev) · [📖 Docs ↗](https://www.windmill.dev/docs/intro/) · [🌐 Site ↗](https://www.windmill.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/windmill/)</sub>

<a name="penpot"></a>
### 🥈 [penpot](https://github.com/penpot/penpot) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: healthy (88) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 64k · MPL-2.0 · Jan 2027</sub>

**Open-source design and prototyping tool with real-time collaboration and design tokens.**

Penpot is a browser-based design and prototyping platform that stores designs in open formats (SVG, CSS, HTML, JSON). It offers native design tokens, components and variants, CSS Grid and Flex layout, an inspect tab that shows code, and a plugin system with an API and webhooks. An MCP server lets AI tools read and act on designs. It can be self-hosted or used on the hosted SaaS.

- **+** Designs use open standards (SVG, CSS, HTML, JSON), with an inspect tab for code
- **+** Native design tokens, components and variants for design systems
- **+** MCP server, plugin system and access-token API allow automation and AI workflows
- **+** Self-hostable (Docker, Kubernetes, Elestio) or usable on the hosted SaaS
- **−** Admin Console and SSO are only in the paid Enterprise plan
- **−** Not an AI app starter; the AI features are limited to the MCP server
- **−** README gives no hardware requirements for self-hosting
- **−** Clojure codebase may be unfamiliar to many contributors

<sub>Clojure · Docker · env example file · [Repo](https://github.com/penpot/penpot) · [▶️ Demo ↗](https://design.penpot.app) · [📖 Docs ↗](https://help.penpot.app/technical-guide/) · [🌐 Site ↗](https://penpot.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/penpot/)</sub>

<a name="next-ai-draw-io"></a>
### 🥉 [next-ai-draw-io](https://github.com/dayuanjiang/next-ai-draw-io) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 38k · Apache-2.0 · Jan 2027</sub>

**Chat with an AI to create and edit draw.io diagrams.**

Next.js app that has an LLM generate draw.io XML on a real draw.io canvas, so diagrams stay editable by hand and export as .drawio, .png, .svg or .drawio.svg. Each AI change is saved as a version you can compare, restore or undo. It also ships as a desktop app and as an MCP server (@next-ai-drawio/mcp-server) for agents such as Claude Code, Cursor and VS Code.

- **+** Output is a normal draw.io file, editable by hand and exportable to four formats
- **+** Per-change version history with compare, restore and Ctrl+Z undo
- **+** 25 providers including Ollama and an OpenAI-compatible preset; browser-entered keys stay local
- **+** Also runs as an MCP server and desktop app; admin panel for models and quotas
- **−** Small models tend to produce broken diagrams; README recommends a capable model
- **−** Default provider is AWS Bedrock, so provider setup is needed before first run
- **−** Hosted demo has a usage limit unless you supply your own API key

<sub>TypeScript, AWS Bedrock, OpenAI, Anthropic, Google AI · Needs LLM provider API key (or Ollama for local models), Node.js and npm · Docker · env example file · [Repo](https://github.com/dayuanjiang/next-ai-draw-io) · [▶️ Demo ↗](https://next-ai-drawio.jiang.jp/) · [📖 Docs ↗](https://next-ai-drawio.jiang.jp/en/docs) · [🌐 Site ↗](https://next-ai-drawio.jiang.jp/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-ai-draw-io/)</sub>

<a name="plate"></a>
### #&#8288;4 [plate](https://github.com/udecode/plate) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · custom license · Jan 2027</sub>

**Rich-text editor framework for React built on Slate, with plugins and AI.**

Plate is a plugin-based rich-text editor framework for React, built on slate-react and published on npm as platejs. The README points to three starting templates: a Notion-like one with plugins, AI and a backend, a playground with plugins and AI, and a minimal one with Plate only. Documentation is at platejs.org.

- **+** Three templates, from minimal editor to Notion-like app with AI and backend
- **+** Plugin system layered on slate-react, installable from npm as platejs
- **+** Chinese-language docs and contributing guide are included
- **−** Notion-like template is documented on pro.platejs.org, suggesting a separate paid tier
- **−** Detected license is NOASSERTION while the README badge says MIT
- **−** Tied to React and Slate; no other framework is mentioned
- **−** README has no feature list, so AI command coverage must be checked in the docs

<sub>TypeScript · Needs React, slate-react · [Repo](https://github.com/udecode/plate) · [📖 Docs ↗](https://platejs.org/docs) · [🌐 Site ↗](https://platejs.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/plate/)</sub>

<a name="fresh"></a>
### #&#8288;5 [fresh](https://github.com/sinelaw/fresh) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.9k · GPL-3.0 · Jan 2027</sub>

**Terminal text editor with VS Code-style keybindings, mouse support and LSP.**

Fresh is a Rust terminal text editor that uses standard keybindings, menus and a command palette instead of modal editing. It includes LSP support, multi-cursor editing, split panes, an integrated terminal and TypeScript plugins in a sandboxed QuickJS runtime. An Orchestrator feature runs one workspace per git worktree and can launch coding agents such as claude, codex, opencode and aider.

- **+** Opens multi-gigabyte files with low memory use, per the README
- **+** Single static musl binary for x86_64 and aarch64 with self-update
- **+** Orchestrator gives each git worktree its own workspace, terminals and agent sessions
- **+** Packaged for brew, winget, AUR, deb, rpm, Nix, npm, cargo and Flatpak
- **−** Agent support is a side feature; the core is a general text editor
- **−** Sends anonymous telemetry and daily update checks unless disabled
- **−** GPL-3.0-or-later license may block embedding in proprietary software
- **−** Fresh Desktop builds are unsigned, so macOS and Windows warn on first launch

<sub>Rust, claude, codex, opencode, aider · [Repo](https://github.com/sinelaw/fresh) · [📖 Docs ↗](https://getfresh.dev/docs) · [🌐 Site ↗](https://sinelaw.github.io/fresh/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/fresh/)</sub>

<a name="shaders"></a>
### #&#8288;6 [shaders](https://github.com/shader-effects-inc/shaders) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.3k · MIT · Dec 2026</sub>

**WebGPU shader effects as components for React, Vue, Svelte, Solid and JS.**

An npm package of 200+ WebGPU effects (gradients, noise, glass, distortions, blurs, cursor effects) exposed as nested layer components. The same props work across React, Vue, Svelte, Solid and a plain JavaScript entry. A hosted design editor exports component code, and a CLI, agent skill and MCP server connect it to coding agents. It is not an AI model project.

- **+** Same component props across React, Vue, Svelte, Solid and vanilla JS entries
- **+** Layers blend on the GPU; custom effects can be written in WGSL via defineShader
- **+** Ships an agent skill, MCP server and llms.txt for coding agents
- **+** Engine and components are MIT licensed; TypeScript with SSR-safe usage
- **−** Not an AI model or LLM tool; fits the list's categories only loosely
- **−** Visual editor, presets and sections are separate from the MIT package, under their own terms
- **−** 1,000+ presets, sections and watermark-free rendering require the paid Pro plan
- **−** Requires WebGPU support in the browser; the std primitives API is marked experimental

<sub>TypeScript · Needs WebGPU-capable browser, shaders.com account for design editor and CLI sync · [Repo](https://github.com/shader-effects-inc/shaders) · [📖 Docs ↗](https://shaders.com/docs/components) · [🌐 Site ↗](https://shaders.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shaders/)</sub>

<a name="builder"></a>
### #&#8288;7 [builderio/builder](https://github.com/builderio/builder) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: fair (80) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.9k · MIT · Dec 2026</sub>

**Visual editor and SDKs for drag-and-drop editing with your own components.**

Builder.io is a visual development platform that connects to an existing site or app, so pages can be edited by drag and drop or generated from Figma designs using your own components. Changes are exported as code or published through SDKs. This repository holds the SDKs, usage examples, starter projects and plugins; the editor itself is used through a Builder account.

- **+** Renders pages from your existing components via SDKs
- **+** Imports Figma designs and exports them as code
- **+** Repo bundles SDKs, examples, starters and plugins in one place
- **+** MIT licensed, TypeScript codebase
- **−** Editor is used through a Builder.io account sign-up
- **−** README gives no self-hosting instructions
- **−** Monorepo of SDKs and examples, not a standalone app

<sub>TypeScript · Needs Builder.io account · [Repo](https://github.com/builderio/builder) · [📖 Docs ↗](https://www.builder.io/c/docs/developers) · [🌐 Site ↗](https://builder.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/builder/)</sub>

<a name="erd-editor"></a>
### #&#8288;8 [erd-editor](https://github.com/dineug/erd-editor) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: known (46) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Dec 2026</sub>

**Visual database schema designer for browser, IDEs and coding agents.**

ERD Editor draws database schemas on a canvas and stores them in a single `.erd.json` file. It runs as a web PWA, a VS Code, JetBrains, Obsidian or Google Drive plugin, and an embeddable `<erd-editor>` custom element. A separate MCP server, `@dineug/erd-editor-mcp`, lets Claude Code, Codex or other MCP clients edit the diagram, live in an editor or directly on the file.

- **+** Imports SQL DDL, GraphQL SDL, DBML and AML; exports DDL for eight databases
- **+** Generates code for 22 languages and ORMs, plus PNG and SVG
- **+** Same `.erd.json` across web, VS Code, JetBrains, Obsidian and Google Drive
- **+** MCP agent edits appear live and its undo reverts only its own changes
- **−** Obsidian plugin is desktop only
- **−** Web collaboration session ends when the host closes their last tab
- **−** Agent edits are refused when the editor connection is off or workspace untrusted
- **−** No direct connection to a live database mentioned; schemas come from imports

<sub>TypeScript · Needs Node.js 22.12+ (MCP server) · [Repo](https://github.com/dineug/erd-editor) · [▶️ Demo ↗](https://erd-editor.io) · [📖 Docs ↗](https://docs.erd-editor.io) · [🌐 Site ↗](https://erd-editor.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/erd-editor/)</sub>

<a name="mroffice"></a>
### #&#8288;9 [mroffice](https://github.com/xinatian/mroffice) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · AGPL-3.0 · Dec 2026</sub>

**Browser editors for documents, sheets, slides, PDF and code, with an AI copilot.**

Source for the five editors behind MR Office, published as React packages on npm (mroffice-docs, -sheets, -slides, -pdf, -code, plus mroffice-core). A playground app and an Electron desktop shell are included, along with an MCP server (mroffice-mcp) that lets agents create, edit and export documents. Word, Excel and PowerPoint files, the full formula engine and the AI copilot depend on the hosted embed or the desktop component, not the AGPL code.

- **+** Five editors ship as separate React npm packages sharing one core package
- **+** MCP server exposes create, update, get, render and export tools for docx, xlsx, pptx, pdf
- **+** Hosted embed edits real .docx/.xlsx/.pptx; Free plan allows 1,000 localhost sessions a month
- **+** Local run is plain npm: install, build, preview on port 5178
- **−** Open-source editors cannot open Word, Excel or PowerPoint files; that needs the hosted embed
- **−** Full formula engine, charts and SmartArt editing are outside the AGPL code
- **−** AGPL-3.0 with extra attribution terms; commercial license needed to avoid them
- **−** Copilot AI is a hosted service with a daily free allowance, then paid

<sub>TypeScript · Needs Node.js and npm, MR Office hosted embed (for docx/xlsx/pptx), MR Office account (for AI and MCP) · [Repo](https://github.com/xinatian/mroffice) · [▶️ Demo ↗](https://mroffice.ai/en/developers/embed/demo) · [📖 Docs ↗](https://mroffice.ai/en/developers) · [🌐 Site ↗](https://mroffice.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mroffice/)</sub>

<a name="yn"></a>
### #&#8288;10 [yn](https://github.com/purocean/yn) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: fair (63) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.8k · AGPL-3.0 · Dec 2026</sub>

**Electron Markdown editor with AI completion and a plugin API.**

Yank Note is a desktop Markdown editor built on the Monaco kernel, with local Markdown files as storage. It adds an AI Copilot for text completion, generation and image generation through OpenAI, Ollama, Gemini, Kimi, Tongyi Qianwen or Flux.1, plus OpenCode agent support. Documents can embed runnable code, PlantUML, Drawio, ECharts, Mermaid and applets.

- **+** Notes stay as plain local Markdown files, with optional per-file encryption
- **+** AI backends include OpenAI, Ollama, Gemini, Kimi and Tongyi Qianwen
- **+** Runs JavaScript, PHP, Node.js, Python and bash code blocks inside documents
- **+** JavaScript plugins load from the home directory's plugins folder
- **−** README warns it allows command execution and arbitrary file access; untrusted files are risky
- **−** Encrypted files are decrypted in the front end; a lost password cannot be recovered
- **−** AGPL-3.0 license limits use in closed-source products
- **−** Mac App Store build is marked not recommended by the author

<sub>TypeScript, OpenAI, Ollama, Gemini, Kimi · Needs pandoc (export) · [Repo](https://github.com/purocean/yn) · [▶️ Demo ↗](https://demo.yank-note.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/yn/)</sub>

<a name="andesine"></a>
### #&#8288;11 [andesine](https://github.com/vriteio/andesine) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · custom license · Jan 2027</sub>

**Collaborative content workspace with structured collections, publishing and an MCP server.**

Andesine is a team content workspace with a real-time Markdown editor, structured collections with schemas and versions, and publishing to hosted documentation sites, an API and SDK, or two-way GitHub sync. It also provides AI search and answers with sources, and an MCP server for Claude, ChatGPT and Cursor. Self-hosting runs through Docker Compose; a managed cloud is also offered.

- **+** Two-way GitHub sync and a TypeScript SDK alongside the hosted docs sites
- **+** Ships an MCP server and CLI for connecting content to AI apps
- **+** Schemas, collections and versions give content a defined structure
- **+** Roles, groups and restricted collections cover team access control
- **−** Mixed licensing: AGPL-3.0 core, MIT packages, Elastic License 2.0 billing code
- **−** Self-hosting details live only on the external docs site

<sub>TypeScript · env example file · [Repo](https://github.com/vriteio/andesine) · [📖 Docs ↗](https://andesine.app/docs) · [🌐 Site ↗](https://andesine.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/andesine/)</sub>

<a name="ui-components"></a>
### #&#8288;12 [ui-components](https://github.com/starc007/ui-components) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (51) · Freshness: active (99) · Maintenance: fair (64) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Jan 2027</sub>

**Animated React and Next.js components installed via the shadcn registry.**

beUI is a library of Framer Motion components for React and Next.js, built with TypeScript and Tailwind CSS. It covers primitives, blocks, AI agent chat UIs, charts and casino games, and installs one component at a time with `npx shadcn@latest add @beui/<name>`. A public MCP server at https://mcp.beui.dev/mcp and a beui skill let coding agents find and retrieve component source.

- **+** Per-component install through the shadcn registry; source is copied into your app
- **+** Public MCP server and llms.txt let coding agents fetch component source without a key
- **+** Includes agent UI pieces: chat layouts, prompt inputs, approvals, tool results
- **+** Accessibility test suite; reduced-motion support where applicable
- **−** Requires a project already set up for shadcn/ui, Tailwind and Framer Motion
- **−** Complete pages and full Next.js templates are in the paid beUI Pro
- **−** Only an accessibility test suite is maintained; no other tests are stated
- **−** Not a starter app: it supplies UI pieces, with no backend, auth or model wiring

<sub>TypeScript · Needs React, Next.js, Tailwind CSS, Framer Motion, shadcn/ui CLI, Bun (to run the repo locally) · env example file · [Repo](https://github.com/starc007/ui-components) · [📖 Docs ↗](https://beui.dev/docs/ai-agents) · [🌐 Site ↗](https://beui.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ui-components/)</sub>

<a name="openflowkit"></a>
### #&#8288;13 [openflowkit](https://github.com/openflowkit/openflowkit) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: known (33) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Nov 2026</sub>

**Architecture diagram editor driven by text, canvas, or an MCP agent.**

Local-first browser diagram editor where a short text DSL and the canvas describe the same diagram, across ten types including architecture, sequence, ERD and wireframe. It ships an MCP server and CLI so agents can draw on the open canvas or edit .openflow.json files, and can map a GitHub repo with file:line citations per arrow. Imports Mermaid, Structurizr and D2; exports PNG, SVG, PDF, JSON, GIF, MP4 and WebM.

- **+** Text DSL and canvas stay in sync; regeneration is one undo step
- **+** 29 MCP tools, including screenshot, repo discovery and drift detection
- **+** Imports Mermaid, Structurizr and D2; exports animated SVG, GIF, MP4, WebM in-browser
- **+** CLI renders, validates and checks drift in CI; a PR diagrams GitHub Action is included
- **−** Writing diagrams requires learning a project-specific DSL
- **−** Browser WebMCP support is marked experimental
- **−** Chat-app connector draws a card, not on your open canvas
- **−** Copy as Mermaid covers only flowchart and sequence diagrams

<sub>TypeScript, Claude, OpenAI, Gemini, Groq · Needs Node 22.22+ (local dev), Node 20.11+ (CLI and MCP server) · Docker · env example file · [Repo](https://github.com/openflowkit/openflowkit) · [▶️ Demo ↗](https://app.openflowkit.com) · [📖 Docs ↗](https://docs.openflowkit.com/) · [🌐 Site ↗](https://app.openflowkit.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openflowkit/)</sub>

<a name="giselle"></a>
### #&#8288;14 [giselle](https://github.com/giselles-ai/giselle) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (17) · Freshness: active (94) · Maintenance: fair (67) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 564 · Apache-2.0 · Dec 2026</sub>

**Drag-and-drop canvas for chaining OpenAI, Anthropic and Google models into workflows.**

Giselle is a TypeScript app with a visual node editor for building AI agents that chain calls across OpenAI, Anthropic and Google models. It includes a GitHub vector store for searching code and data, and GitHub automation for issues and PRs. The hosted cloud service has been discontinued, so it runs locally via pnpm and turbo or self-hosted.

- **+** Visual builder mixes GPT, Claude and Gemini models in one workflow
- **+** GitHub vector store integration for searching code and data
- **+** Apache-2.0 license; local start is pnpm install plus pnpm turbo dev
- **+** Includes a guide for building with it using AI coding assistants
- **−** Hosted cloud service discontinued; self-hosting is the only option
- **−** No Docker or compose setup shipped
- **−** Team collaboration and Template Hub are marked In Development
- **−** Requires at least one paid provider API key; no local model support listed

<sub>TypeScript, OpenAI, Anthropic, Google AI · Needs Node.js, pnpm, OpenAI, Anthropic or Google AI API key · [Repo](https://github.com/giselles-ai/giselle) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/giselle/)</sub>

<a name="livecodes"></a>
### #&#8288;15 [livecodes](https://github.com/live-codes/livecodes) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: known (42) · Freshness: active (95) · Maintenance: fair (58) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Nov 2026</sub>

**Browser-based code playground supporting 90+ languages, embeddable via an SDK.**

LiveCodes is a client-side code playground that compiles and runs React, Vue, Svelte, Solid, TypeScript, Python, Go, Ruby, PHP and other languages in the browser. It can be used at livecodes.io, embedded in a page with the npm/CDN SDK (wrappers for React, Vue, Svelte, Solid, Preact, web components), or self-hosted as static files. It has no AI features in the README, so it fits this list only loosely.

- **+** Runs entirely client-side; self-hosting is just static files, no server or database
- **+** SDK with wrappers for React, Vue, Svelte, Solid, Preact and web components
- **+** Imports modules from npm, deno.land/x, jsr and GitHub without a build step
- **+** MIT license, with docs and llms.txt files published
- **−** No AI or LLM features described; weak match for an AI-focused list
- **−** GitHub account needed for GitHub integration features
- **−** Relies on third-party CDNs and services such as jsDelivr, esm.sh and unpkg
- **−** Not a template; it is a full app to embed or host, not fork

<sub>TypeScript · Needs static file server · Docker · [Repo](https://github.com/live-codes/livecodes) · [▶️ Demo ↗](https://livecodes.io) · [📖 Docs ↗](https://livecodes.io/docs) · [🌐 Site ↗](https://livecodes.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/livecodes/)</sub>

<a name="plate-playground-template"></a>
### #&#8288;16 [plate-playground-template](https://github.com/udecode/plate-playground-template) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: patchy (48) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 245 · MIT · Jan 2027</sub>

**Next.js rich-text editor template on Plate with AI commands.**

Next.js 16 template with the Plate editor, shadcn/ui and the Plate AI kit (installable via npx shadcn add @plate/editor-ai), plus an MCP component config. Uploads go through UploadThing with a development-only check in src/lib/uploadthing.ts; AI calls use an AI Gateway key the user enters in editor settings, routed through example API routes. For teams wanting a Notion-style editor with AI inside a React app.

- **+** Plate AI editor installable with one shadcn command
- **+** UploadThing file uploads already wired
- **+** AI routes use the caller's key, so no shared server credential by default
- **−** Upload auth is a development stub; replace before production
- **−** Per-user AI usage limits are left to you
- **−** README is short; features are documented on platejs.org
- **−** No tests; requires bun

<sub>TypeScript, Vercel AI Gateway via AI SDK · Needs UploadThing token, Vercel AI Gateway key (user-supplied) · GitHub template · env example file · [Repo](https://github.com/udecode/plate-playground-template) · [📖 Docs ↗](https://platejs.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/plate-playground-template/)</sub>

<a name="form-builder"></a>
### #&#8288;17 [form-builder](https://github.com/shadcn-labs/form-builder) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.7k · MIT · Dec 2026</sub>

**Visual playground that generates shadcn form code with Zod validation.**

Next.js app where you assemble a form from field types and get generated React Hook Form or TanStack Form code with Zod validation. It also publishes extra form components (phone input, multi select, credit card, signature pad) and templates as a shadcn registry, installable with `npx shadcn@latest add`. The README does not describe any AI features.

- **+** Generates code for either React Hook Form or TanStack Form
- **+** Components install through the shadcn CLI into Radix and Base UI projects
- **+** Field types are one module each, so adding a new one is contained
- **+** Registry dependencies are checked against imports by a test
- **−** No AI functionality described, so it is a loose fit for this list
- **−** Tied to React, Next.js, Tailwind and shadcn/ui
- **−** No tagged releases
- **−** Submission example posts to /api/form-submit, with no backend described

<sub>TypeScript · Needs Node.js, pnpm, Next.js, Zod, Tailwind CSS, shadcn/ui · [Repo](https://github.com/shadcn-labs/form-builder) · [▶️ Demo ↗](https://www.shadcn-form.com/) · [📖 Docs ↗](https://www.shadcn-form.com/components) · [🌐 Site ↗](https://www.shadcn-form.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/form-builder/)</sub>

<a name="workflow-builder-template"></a>
### #&#8288;18 [workflow-builder-template](https://github.com/vercel-labs/workflow-builder-template) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: known (37) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Nov 2026</sub>

**Visual AI workflow builder on Workflow DevKit with real integrations.**

Next.js 16 app with a React Flow canvas, Monaco editor, Better Auth, Drizzle on Postgres and Workflow DevKit execution. Trigger nodes (webhook, schedule, manual, database event) feed plugins for AI Gateway, Resend, Linear, Slack, GitHub, Stripe, Firecrawl, Perplexity, fal.ai, Clerk, Blob, v0, Webflow and Superagent; workflows can be generated from a prompt and exported as TypeScript with the use workflow directive.

- **+** Fourteen integration plugins with executable step code, not mocks
- **+** Workflows export to TypeScript with the use workflow directive
- **+** Execution history and per-node logs stored in Postgres
- **+** Better Auth and Drizzle already wired
- **−** Each integration needs its own API key
- **−** AI generation goes through Vercel AI Gateway only
- **−** Last commit 2026-01
- **−** Built on Workflow DevKit; swapping the engine is a rewrite

<sub>TypeScript, Vercel AI Gateway (OpenAI GPT-5) · Needs PostgreSQL, Vercel AI Gateway API key, integration API keys (Resend, Linear, Slack, Stripe and others) · GitHub template · sign-in: Better Auth · [Repo](https://github.com/vercel-labs/workflow-builder-template) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/workflow-builder-template/)</sub>

<a name="nuxt-ui-editor"></a>
### #&#8288;19 [editor](https://github.com/nuxt-ui-templates/editor) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 174 · MIT · Dec 2026</sub>

**Nuxt template for a Notion-like TipTap editor with AI completions.**

A Nuxt and Nuxt UI starter that wraps TipTap in a Notion-style WYSIWYG editor with slash commands, tables, mentions, drag handles and markdown content. AI completions and text transformations (fix, extend, summarize, translate) stream through the Vercel AI SDK and AI Gateway. Image uploads use NuxtHub Blob, and Y.js collaboration via PartyKit is optional.

- **+** Inline completions with Tab accept, plus selection actions like summarize and translate
- **+** Image upload supports local disk, Vercel Blob, Cloudflare R2 or S3 through NuxtHub
- **+** Collaboration is optional and the Y.js provider can be swapped for Liveblocks or Tiptap
- **+** Content type is markdown, which keeps serialization simple
- **−** AI features need a Vercel AI Gateway key for local development
- **−** Collaboration requires deploying a separate PartyKit server
- **−** Tied to Vue, Nuxt and Nuxt UI; not usable from React
- **−** No Docker setup and no tagged releases

<sub>TypeScript, Any model via Vercel AI Gateway · Needs Vercel AI Gateway (optional), NuxtHub Blob (optional), PartyKit (optional) · GitHub template · env example file · [Repo](https://github.com/nuxt-ui-templates/editor) · [▶️ Demo ↗](https://editor-template.nuxt.dev/) · [📖 Docs ↗](https://ui.nuxt.com/docs/getting-started/installation/nuxt) · [🌐 Site ↗](https://ui.nuxt.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nuxt-ui-editor/)</sub>

<a name="slickflow"></a>
### #&#8288;20 [slickflow](https://github.com/besley/slickflow) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: niche (26) · Freshness: active (90) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 930 · custom license · Dec 2026</sub>

**BPMN workflow engine for .NET with LLM, RAG and agent nodes.**

Slickflow is a .NET 8 workflow engine with an HTML5 BPMN designer, human approval tasks (withdraw, send back, jump, multi-instance) and a business rules engine for gateway routing. It adds LLM, RAG and ReAct-style Agent nodes that call OpenAI or QianWen, and a code-first C# API for in-memory workflows. An MCP server (sfmcp) exposes 14 tools for managing processes, tasks and variables.

- **+** LLM, RAG and Agent nodes sit in BPMN diagrams next to ordinary service tasks
- **+** Workflows can be defined in C# and run in memory without a database
- **+** Stores data in SQL Server, Oracle, MySQL or PostgreSQL via Dapper
- **+** Ships an MCP server with 14 tools for processes, tasks, variables and documents
- **−** Built-in LLM providers are only OpenAI and QianWen; others need custom extension
- **−** C# and .NET only; no SDKs for other languages are mentioned
- **−** Technical support and upgrade services are offered only with paid editions
- **−** Requires an external relational database for designer-based processes and the API

<sub>C#, OpenAI API, QianWen · Needs PostgreSQL, MySQL, SQL Server or Oracle, OpenAI API or QianWen (for AI nodes) · [Repo](https://github.com/besley/slickflow) · [▶️ Demo ↗](http://www.slickflow.com/demo/index) · [📖 Docs ↗](http://doc.slickflow.net) · [🌐 Site ↗](http://www.slickflow.net) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/slickflow/)</sub>

<a name="tersa"></a>
### #&#8288;21 [tersa](https://github.com/vercel-labs/tersa) <sub>score [18](../README.md#-how-we-rank "Score 18/100. Adoption: niche (30) · Freshness: slowing (31) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Feb 2026</sub>

**Node canvas for chaining text, image and video models via AI Gateway.**

Next.js 15 app with a ReactFlow canvas where you connect text, image and video nodes and run them through the Vercel AI SDK Gateway (25+ providers), with streaming output, reasoning display, cost indicators and TipTap for rich text. Canvas state persists in browser local storage; media goes to Vercel Blob. For developers who want a visual model playground to fork; no auth, database or server-side workflow storage.

- **+** One AI Gateway key reaches text, image and video models from 25+ providers
- **+** Relative cost indicators and reasoning output per model
- **+** ReactFlow, TipTap, shadcn/ui and Kibo UI already composed
- **−** Workflows live only in browser local storage
- **−** No auth or multi-user support
- **−** Vercel Blob required for media; Vercel-centric
- **−** Last commit 2026-02; no tests

<sub>TypeScript, Vercel AI SDK Gateway · Needs Vercel AI Gateway credentials, Vercel Blob · [Repo](https://github.com/vercel-labs/tersa) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tersa/)</sub>

<a name="monacopilot"></a>
### #&#8288;22 [monacopilot](https://github.com/arshad-yaseen/monacopilot) <sub>score [7](../README.md#-how-we-rank "Score 7/100. Adoption: niche (7) · Freshness: quiet (17) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 298 · MIT · Jan 2026</sub>

**AI inline code completions for the Monaco editor.**

Monacopilot adds Copilot-style inline completions to Monaco editor instances in the browser. The README lists context-aware suggestions, a completion cache, manual triggering, customizable completion behavior and support for custom models. It is framework agnostic and written in TypeScript. Setup details are in the external docs.

- **+** Targets Monaco directly, so it fits any web app that embeds that editor
- **+** Supports custom models rather than one fixed provider
- **+** Includes a completion cache and manual trigger option
- **+** MIT license, with a release and commit in January 2026
- **−** Only covers inline completions, not chat or multi-file edits
- **−** Useful only if your app already uses Monaco
- **−** README gives no provider list or setup steps, so you must read the docs
- **−** Small project at 298 stars, so the community is limited

<sub>TypeScript, custom models · Needs Monaco editor · [Repo](https://github.com/arshad-yaseen/monacopilot) · [▶️ Demo ↗](https://github.com/user-attachments/assets/f2ec4ae1-f658-4002-af9c-c6b1bbad70d9) · [📖 Docs ↗](https://monacopilot.dev) · [🌐 Site ↗](https://monacopilot.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/monacopilot/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-vibe-coding/issues/new/choose).</sub>
