# 🧪 Code review and testing reviews · Best of Vibe Coding

AI tools that review pull requests, write tests or find bugs, run in your CI or on your machine. Back to the [leaderboard](../README.md#-code-review-and-testing).

<sub>🌐 Also on the web: [Code review and testing on archestack.com](https://archestack.com/best-of-vibe-coding/code-review/), each project on its own page.</sub>

<a name="nx"></a>
### 🥇 [nrwl/nx](https://github.com/nrwl/nx) <sub>score [95](../README.md#-how-we-rank "Score 95/100. Adoption: widely used (95) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 30k · MIT · Dec 2026</sub>

**Monorepo build system with task caching, affected-only runs and CI integration.**

Nx is a monorepo tool for TypeScript and polyglot codebases, with a core written in Rust and extensibility in TypeScript. It caches task outputs, runs only affected projects, and can be added to an existing npm, pnpm or yarn workspace with `npx nx init`. Its CI layer adds remote caching, task distribution and an AI self-healing step that proposes fixes for failed pipelines.

- **+** Adopts existing package.json scripts via `npx nx init` without restructuring the workspace
- **+** Plugins cover Vite, Webpack, Jest, Vitest, ESLint, Gradle, Maven, .NET and Go
- **+** Runs only affected tasks and caches outputs of unchanged ones
- **+** CI integration works with GitHub Actions, GitLab and Azure
- **−** Remote caching, task distribution and self-healing CI go through the Nx Cloud service
- **−** Not an AI app starter; AI features are limited to CLI agent context and CI fixes
- **−** Plugins and CI setup add concepts beyond plain package scripts

<sub>no GPU · Needs Node.js, Nx Cloud (optional, for remote cache and self-healing CI) · [Repo](https://github.com/nrwl/nx) · [📖 Docs ↗](https://nx.dev/docs) · [🌐 Site ↗](https://nx.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nx/)</sub>

<a name="playwright"></a>
### 🥈 [playwright](https://github.com/microsoft/playwright) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 104k · Apache-2.0 · Dec 2026</sub>

**Cross-browser automation and end-to-end test framework for Chromium, Firefox and WebKit.**

Playwright drives Chromium, Firefox and WebKit through one API, used for end-to-end tests with the Playwright Test runner, for standalone scripts such as screenshots, PDFs and scraping, and as a browser tool for AI agents. The agent paths are a CLI for coding agents and an MCP server that exposes pages as accessibility snapshots. Bindings exist for TypeScript/JavaScript, Python, .NET and Java.

- **+** One API covers Chromium, Firefox and WebKit on Linux, macOS and Windows, headless or headed
- **+** Test runner has auto-waiting, retrying assertions, per-test browser contexts and parallel execution
- **+** Trace Viewer records DOM snapshots, network requests and console logs; VS Code extension adds codegen
- **+** Agent tooling: MCP server uses accessibility snapshots, so no vision model is needed
- **−** Browser binaries must be downloaded separately with `npx playwright install`
- **−** MCP server and CLI live in separate repos, not in this one
- **−** Agent features are secondary; the core is a testing and automation library

<sub>no GPU · Needs Node.js, Browser binaries via npx playwright install · [Repo](https://github.com/microsoft/playwright) · [📖 Docs ↗](https://playwright.dev/docs/intro) · [🌐 Site ↗](https://playwright.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/playwright/)</sub>

<a name="open-code-review"></a>
### 🥉 [alibaba/open-code-review](https://github.com/alibaba/open-code-review) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 62k · Apache-2.0 · Dec 2026</sub>

**Go CLI that reviews Git diffs with an LLM agent and line-level comments.**

Open Code Review (`ocr`) reads a Git diff, bundles related files into sub-agent review units, and sends them to a configurable LLM that can read files and search the repo. It outputs structured comments with line positions, and `ocr scan` reviews whole files without a diff. It runs locally or in CI (GitHub Actions, GitLab CI, GitFlic CI, Gerrit), with plugins for Claude Code, Codex, Cursor, Kimi Code and OpenCode.

- **+** Deterministic file selection, bundling and rule matching; one sub-agent per bundle for large changesets
- **+** Delegation mode lets the host coding agent use its own LLM, so no OCR API key
- **+** Separate comment-positioning and reflection modules to improve line accuracy
- **+** Resumable review and scan sessions, with a browser session viewer
- **−** Requires Git 2.41 or newer
- **−** Recall is lower than a general-purpose agent, per the README's own benchmark
- **−** Benchmark figures are the authors' own AACR-Bench comparison
- **−** Default mode needs an LLM provider and API key configured first

<sub>no GPU · Needs Git >= 2.41, LLM provider endpoint (unless delegation mode), Node.js/npm (for npm install) · Models: Built-in and custom LLM providers, Host agent models in delegation mode · [Repo](https://github.com/alibaba/open-code-review) · [🌐 Site ↗](https://open-codereview.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/open-code-review/)</sub>

<a name="infracost"></a>
### #&#8288;4 [infracost](https://github.com/infracost/infracost) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · Dec 2026</sub>

**Cloud cost estimates for Terraform and CloudFormation in the terminal, editor and PRs.**

Infracost is a Go CLI that estimates cloud cost and checks FinOps policies for Terraform, Terragrunt, CloudFormation and AWS CDK before deployment. The same engine backs editor extensions (VS Code, JetBrains, Neovim, Zed), agent skills for Claude Code and Cursor, and CI integrations that post cost diffs on pull requests. This repo is the umbrella entry point; the code lives in separate repositories.

- **+** Covers over 1,100 resources across AWS, Azure and Google Cloud
- **+** Same engine and policies in CLI, IDE via LSP, agent skills and CI
- **+** Estimates usage-based resources such as S3 and Lambda
- **+** Ships three agent skills: iac-generation, scan and price-lookup
- **−** This repo is a landing page; code is split across cli, lsp and plugin repos
- **−** Tagging policies and guardrails are managed in Infracost Cloud, a SaaS dashboard
- **−** Setup involves authenticating with Infracost, so it is not clearly usable offline
- **−** Supported clouds limited to AWS, Azure and Google Cloud

<sub>Docker · Needs Infracost account (authentication via infracost setup), Infracost Cloud (optional, for policies and dashboard) · [Repo](https://github.com/infracost/infracost) · [📖 Docs ↗](https://www.infracost.io/docs/) · [🌐 Site ↗](https://www.infracost.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/infracost/)</sub>

<a name="mobile-dev-inc-maestro"></a>
### #&#8288;5 [mobile-dev-inc/maestro](https://github.com/mobile-dev-inc/maestro) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · Apache-2.0 · Dec 2026</sub>

**YAML-based UI and end-to-end test framework for Android, iOS and web.**

Maestro runs UI and end-to-end tests written as flat YAML command lists (launchApp, tapOn, assertVisible) against Android, iOS and web apps, driving them through the platform accessibility layer. It installs as a single CLI binary and also ships an MCP server (`maestro mcp`) so coding agents can control a live device and write flows. Flows run on emulators, simulators, browsers and physical Android devices.

- **+** Single binary install; no drivers or SDK needed in the app under test
- **+** One YAML syntax covers Android, iOS, web, React Native, Flutter and hybrid apps
- **+** Built-in MCP server in the CLI works with Claude Code, Cursor, Codex and others
- **+** Automatic waiting and flakiness tolerance remove manual sleep calls
- **−** Physical iOS devices are not supported
- **−** Requires Java 17 or higher on the host
- **−** Maestro Studio IDE is free but closed source
- **−** Parallel execution at scale needs paid Maestro Cloud

<sub>no GPU · Needs Java 17+ · [Repo](https://github.com/mobile-dev-inc/maestro) · [📖 Docs ↗](https://docs.maestro.dev) · [🌐 Site ↗](https://www.maestro.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mobile-dev-inc-maestro/)</sub>

<a name="e2e"></a>
### #&#8288;6 [e2e](https://github.com/tester-army/e2e) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · Apache-2.0 · Dec 2026</sub>

**Agent-driven end-to-end testing for web and mobile apps.**

TypeScript test runner that mixes natural-language agent steps (agent.act, agent.assert) with ordinary locators and expect assertions. Agent actions that a later assertion verifies are recorded and replayed on the next run without model calls until the app changes. The web engine uses Playwright (Chromium, Firefox, WebKit); the mobile engine drives iOS simulators and Android emulators.

- **+** Recorded agent steps replay with no model calls until the app changes
- **+** Tests without agent steps need no model at all
- **+** Hosted browser and device integrations: BrowserStack, E2B, Kernel, Limrun and others
- **+** Example projects for Next.js, Expo, SwiftUI, Flutter, Compose and more
- **−** Pre-1.0: APIs and config can change between minor releases
- **−** Agent steps need a model provider, subscription, API key or local model
- **−** CLI sends anonymous telemetry by default; opt-out is required
- **−** Tests are written in TypeScript only

<sub>Needs Node.js, Playwright, agent-device · Models: Claude Code (via ACP), Codex (via ACP), API key providers, local models · [Repo](https://github.com/tester-army/e2e) · [📖 Docs ↗](https://e2e.com/docs) · [🌐 Site ↗](https://e2e.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/e2e/)</sub>

<a name="phpstan"></a>
### #&#8288;7 [phpstan](https://github.com/phpstan/phpstan) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · MIT · Dec 2026</sub>

**Static analyzer that finds bugs in PHP code without running it.**

PHPStan checks PHP code for type and logic errors before execution, using PHPDoc types and extensions to widen what it can verify. It runs from the command line or CI. PHPStan Pro, a paid add-on, adds a web UI for browsing errors and a watch mode. The project does not use AI models.

- **+** Catches classes of bugs without executing code or writing tests first
- **+** Online playground at phpstan.org/try for testing snippets without installing
- **+** Extension library and documented API for writing custom extensions
- **+** MIT-licensed with active releases; last release 2026-10-27
- **−** PHP only; no other languages are analyzed
- **−** Web UI and watch mode require paid PHPStan Pro after a 30-day trial
- **−** Not an AI tool; it does not use or integrate language models
- **−** Source for pull requests lives in phpstan/phpstan-src, not this repository

<sub>no GPU · Docker · [Repo](https://github.com/phpstan/phpstan) · [▶️ Demo ↗](https://phpstan.org/try) · [📖 Docs ↗](https://phpstan.org/user-guide/getting-started) · [🌐 Site ↗](https://phpstan.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/phpstan/)</sub>

<a name="bend"></a>
### #&#8288;8 [bend](https://github.com/bendlang/bend) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 26k · Apache-2.0 · Dec 2026</sub>

**Dependent-typed language where AI-written code must prove rules in LAWS.bend.**

Bend 2 is a Python-like language with dependent types and a proof checker, compiling to C, Metal, CUDA and JavaScript. Rules are declared in a LAWS.bend file, and the agent runs `bend PROOF.bend` after each edit so the compiler rejects changes that break a law. Divide-and-conquer calls run in parallel across CPU cores or a GPU.

- **+** Laws are machine-checked, so agent edits that violate them fail to compile
- **+** Parallel execution on CPU cores or GPU without threads, locks or kernels
- **+** Installs with one curl script; agent setup is a short AGENTS.md snippet
- **+** Targets C, Metal, CUDA and JavaScript; JS target suits fast iteration
- **−** Compiler is about 99% AI-written and not fully audited; README warns to expect bugs
- **−** Proofs need real effort: no tactics or proof search, and all code is annotated
- **−** No native Windows support (WSL only); native builds need clang 14+, GPU runs need 19+
- **−** No TLS, HTTP, JSON or regex libraries; numbers limited to Nat, U32 and F32

<sub>GPU optional · Needs clang 14+ (19+ for GPU calls), Metal or CUDA 12 for GPU, X11 and ALSA headers (Linux, window/audio) · [Repo](https://github.com/bendlang/bend) · [▶️ Demo ↗](https://bend-lang.com/#lab) · [🌐 Site ↗](https://bend-lang.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/bend/)</sub>

<a name="pr-agent"></a>
### #&#8288;9 [pr-agent](https://github.com/the-pr-agent/pr-agent) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · MIT · Dec 2026</sub>

**LLM-based pull request reviewer that runs as a GitHub Action, CLI or webhook.**

PR-Agent posts AI-generated PR descriptions, reviews, code suggestions and Q&A as comments via /describe, /review, /improve and /ask commands. It supports GitHub, GitLab, Bitbucket, Azure DevOps and Gitea, and any model reachable through LiteLLM, including OpenAI, Claude, Gemini and Ollama. Each command uses a single LLM call, and prompts are configurable through TOML files.

- **+** Supports GitHub, GitLab, Bitbucket, Azure DevOps and Gitea
- **+** Any LiteLLM-reachable model, including local Ollama, so code can stay in your infrastructure
- **+** One LLM call per command; PR compression handles large diffs
- **+** Installs as a GitHub Action, pip package, Docker image or webhook server
- **−** Described as a community-maintained legacy project, separate from Qodo's current product
- **−** /help_docs is disabled since v0.36.1 because of a credential-exposure issue
- **−** Docker image moved to pragent/pr-agent from 0.34.2; pinned references need updating
- **−** Project is still being donated to a foundation, so governance is in flux

<sub>no GPU · Docker + Compose · Needs LLM provider API key (e.g. OpenAI), Git provider token · Models: OpenAI GPT, Anthropic Claude, Google Gemini, DeepSeek, Mistral · [Repo](https://github.com/the-pr-agent/pr-agent) · [📖 Docs ↗](https://docs.pr-agent.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pr-agent/)</sub>

<a name="midscene"></a>
### #&#8288;10 [midscene](https://github.com/web-infra-dev/midscene) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · MIT · Dec 2026</sub>

**Vision-based E2E testing in natural language for web, mobile and desktop.**

Midscene.js drives web, Android, iOS, HarmonyOS and desktop UIs from screenshots using a vision model, so tests are written as natural-language steps and assertions instead of selectors. Tests can be YAML cases run by Midscene Test (@midscene/test) or agent calls such as aiAct and aiAssert inside Playwright, Puppeteer, Vitest or Rstest. It produces HTML reports with screenshots and the model's decisions.

- **+** Locates elements from screenshots, so canvas, icon-only buttons and cross-origin iframes need no selectors
- **+** Same agent API across web, Android, iOS, HarmonyOS and desktop
- **+** Step-level HTML reports with screenshots, plus summary.json for scripts and AI agents
- **+** Works with GPT, Qwen, Doubao, DeepSeek, Gemini, Kimi, including self-hostable models
- **−** Requires a configured vision-capable model; runs depend on model API calls or self-hosting
- **−** Python and Java SDKs are community projects, not part of the main repo
- **−** Assertions are model judgments, so results can vary between runs and models
- **−** iOS needs WebDriverAgent and Android needs ADB, adding device setup

<sub>Needs Vision-language model API or self-hosted model, Playwright or Puppeteer (web), ADB (Android), WebDriverAgent (iOS), HDC (HarmonyOS) · Models: GPT, Qwen, Doubao Seed, DeepSeek, Gemini · [Repo](https://github.com/web-infra-dev/midscene) · [📖 Docs ↗](https://midscenejs.com/) · [🌐 Site ↗](https://midscenejs.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/midscene/)</sub>

<a name="react-doctor"></a>
### #&#8288;11 [react-doctor](https://github.com/millionco/react-doctor) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · custom license · Dec 2026</sub>

**Deterministic CLI that scans React projects for state, performance and security issues.**

React Doctor is an npx-run CLI that applies deterministic rules to React code and reports problems in state and effects, performance, architecture, security, accessibility and maintainability. It covers Next.js, Vite, Astro, TanStack, React Native and Expo projects. It also installs a skill for coding agents such as Claude Code, Cursor, Codex and OpenCode, and a CI setup that reports issues each pull request introduces.

- **+** Runs with one npx command from the project root, no setup needed
- **+** Rule-based checks give repeatable results without calling an LLM
- **+** Pull request CI mode reports only issues the PR introduces
- **+** Rules configurable in doctor.config.ts, including custom-rules-only mode
- **−** Limited to React projects; other frameworks are not covered
- **−** Collects crash reports and anonymous usage data unless opted out
- **−** Fixed rule set finds only what its rules encode
- **−** Runtime trace mode needs a running app and a Chrome DevTools trace

<sub>no GPU · Needs Node.js (npx) · [Repo](https://github.com/millionco/react-doctor) · [📖 Docs ↗](https://react.doctor/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/react-doctor/)</sub>

<a name="codex-security"></a>
### #&#8288;12 [codex-security](https://github.com/openai/codex-security) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 15k · Apache-2.0 · Dec 2026</sub>

**Vulnerability scanner, validator and patcher with a CLI, TypeScript SDK and Codex plugin.**

Codex Security scans repositories, paths or Git diffs for vulnerabilities, validates candidate findings, generates patches and verifies existing fixes. It runs as a Codex plugin, as the `cs` CLI (`@openai/codex-security`), through a TypeScript SDK, or as a GitHub Action. Results can be exported as SARIF, JSON or CSV, or sent to Linear, Jira or GitHub.

- **+** Scans whole repos, selected paths, or diffs against a base revision
- **+** Exports SARIF, JSON and CSV; integrates with Linear, Jira, GitHub and ServiceNow
- **+** Supports OpenAI, Amazon Bedrock, OpenRouter, Fireworks AI and Cheaper Inference
- **+** Ships a GitHub Action, SDK and Docker Compose setup for bulk scans
- **−** Requires Node.js 22.13+/24/26 and Python 3.10+ installed
- **−** Needs an OpenAI login or API key, or other provider credentials
- **−** Some cyber requests and protected findings need Trusted Access for Cyber
- **−** Local serve command and browser dashboard have been removed

<sub>no GPU · Docker + Compose · Needs Node.js 22.13+, Python 3.10+, OpenAI API key or other provider credentials · Models: OpenAI, Amazon Bedrock, OpenRouter, Fireworks AI, Cheaper Inference · [Repo](https://github.com/openai/codex-security) · [📖 Docs ↗](https://learn.chatgpt.com/docs/security/cli) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/codex-security/)</sub>

<a name="knip"></a>
### #&#8288;13 [knip](https://github.com/webpro-nl/knip) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · ISC · Dec 2026</sub>

**Finds unused dependencies, exports and files in JavaScript and TypeScript projects.**

Knip is a linter for JavaScript and TypeScript projects that reports unused dependencies, exports and files, and can fix them. It installs from npm with a config generator (`npm init @knip/config`) and runs as an npm script. Companion packages include a language server, a VS Code extension and an MCP server that lets a coding agent configure Knip.

- **+** Covers unused dependencies, exports and files in a single tool
- **+** Config generator via `npm init @knip/config` for quick setup
- **+** Ships a language server and VS Code and Open VSX extensions
- **+** Official @knip/mcp server lets coding agents configure it
- **−** Limited to JavaScript and TypeScript projects
- **−** Not an AI tool; the agent integration only helps with configuration
- **−** README gives no plugin list or configuration examples; details live on knip.dev

<sub>no GPU · Needs npm · [Repo](https://github.com/webpro-nl/knip) · [📖 Docs ↗](https://knip.dev/overview/getting-started) · [🌐 Site ↗](https://knip.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/knip/)</sub>

<a name="pest"></a>
### #&#8288;14 [pest](https://github.com/pestphp/pest) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (83) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Dec 2026</sub>

**Testing framework for PHP projects, built for developers and AI agents.**

Pest is a PHP testing framework distributed through Composer and Packagist, now at version 5. The README is brief and points to pestphp.com for documentation and the v5 announcement. It describes Pest as built for PHP developers and AI agents, but gives no feature or installation details.

- **+** MIT licensed, published on Packagist with CI on the 5.x branch
- **+** Commit and release both dated 2026-10-27
- **+** Full documentation on a dedicated site, pestphp.com
- **−** README has no install steps, code examples or feature list
- **−** PHP only; not usable for projects in other languages
- **−** AI agent support is mentioned but not explained in the README

<sub>no GPU · Needs PHP, Composer · [Repo](https://github.com/pestphp/pest) · [📖 Docs ↗](https://pestphp.com/docs/pest5-now-available) · [🌐 Site ↗](https://pestphp.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pest/)</sub>

<a name="hunk"></a>
### #&#8288;15 [hunk](https://github.com/modem-dev/hunk) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 10k · MIT · Dec 2026</sub>

**Terminal diff viewer for reviewing code changes, with inline agent notes.**

Hunk is an interactive terminal diff viewer built on OpenTUI. It opens a multi-file review stream with a sidebar for Git, Jujutsu and Sapling changes, GitHub PRs (`hunk gh`), raw patches or two files, in split, unified or auto layout. A review skill lets a coding agent attach notes to a live session. It also runs as a Git pager and has a browser view.

- **+** Opens Git, Jujutsu, Sapling, GitHub PRs, patches from stdin, or two plain files
- **+** Agents can annotate a live session through the hunk-review skill
- **+** Works as a pager for git, jj and Sapling, with watch mode
- **+** Standalone binary via install script, Homebrew or mise; npm needs Node.js 22+
- **−** No structural diffing; its comparison table marks this as unsupported
- **−** No prebuilt binaries for Windows arm64 or musl Linux such as Alpine
- **−** GitHub Enterprise is not supported by `hunk gh`
- **−** Extension API is experimental and may break between minor releases

<sub>no GPU · Needs Git (recommended), Node.js 22+ (npm install only) · [Repo](https://github.com/modem-dev/hunk) · [📖 Docs ↗](https://hunk.dev/docs/) · [🌐 Site ↗](https://hunk.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/hunk/)</sub>

<a name="no-mistakes"></a>
### #&#8288;16 [no-mistakes](https://github.com/kunchenguid/no-mistakes) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.5k · MIT · Dec 2026</sub>

**Local git proxy that runs an AI review, test and lint pipeline before opening a PR.**

no-mistakes adds a `no-mistakes` git remote in front of your real one. Pushing to it creates a disposable worktree, runs review, test, docs, lint, push, PR and CI steps through a coding agent CLI, and forwards the branch only when every gate passes. Findings are either auto-fixed or escalated for you to approve, fix or skip in a TUI.

- **+** Runs in an isolated worktree, so your working branch is not touched
- **+** Works with claude, codex, opencode, copilot, cursor and others, with ordered fallbacks
- **+** Opens the PR and repairs CI failures after push, not just local checks
- **+** Also usable headlessly through a /no-mistakes agent skill installed by init
- **−** Needs at least one configured coding agent CLI; every gate requires a runnable agent
- **−** Agent runs spend API quota or subscription usage, and CI repairs can add full re-review passes
- **−** Changes the push workflow: pushes must go to the gate remote instead of origin
- **−** Fork contributions need extra setup via init --fork-url

<sub>Needs git, a supported coding agent CLI (claude, codex, opencode, etc.) · Models: claude, codex, grok, rovodev, opencode · [Repo](https://github.com/kunchenguid/no-mistakes) · [📖 Docs ↗](https://kunchenguid.github.io/no-mistakes/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/no-mistakes/)</sub>

<a name="larastan"></a>
### #&#8288;17 [larastan](https://github.com/larastan/larastan) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.6k · MIT · Dec 2026</sub>

**PHPStan extension that finds type errors and bugs in Laravel code.**

Larastan is a PHPStan extension for Laravel, installed as a Composer dev dependency. It boots the application container so it can resolve types that only exist at runtime, such as Eloquent magic, and reports errors at PHPStan levels up to 10. It is not an AI tool; it is rule-based code analysis that runs locally or in CI.

- **+** Resolves much of Laravel's magic by booting the app container to compute types
- **+** Baseline files let legacy codebases adopt a higher PHPStan level gradually
- **+** Composer install plus a phpstan.neon file; no service to run
- **+** Adds Laravel-specific rules, custom PHPDoc types and config parameters
- **−** Not AI-based; a rule-based static analyser that fits this list loosely
- **−** Version 3.x needs PHP 8.2+ and Laravel 11.15+
- **−** Boots the application during analysis, and large projects may hit memory limits
- **−** Some Laravel magic still needs entries in an ignore-errors list

<sub>no GPU · Needs PHP 8.2+, Laravel 11.15+, Composer, PHPStan · [Repo](https://github.com/larastan/larastan) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/larastan/)</sub>

<a name="mockserver-monorepo"></a>
### #&#8288;18 [mockserver-monorepo](https://github.com/mock-server/mockserver-monorepo) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.0k · Apache-2.0 · Dec 2026</sub>

**HTTP mock server and recording proxy for testing service dependencies.**

MockServer mocks, proxies and records HTTP(S) dependencies on a single port, auto-detecting HTTP/1.1, HTTP/2, gRPC, WebSockets and raw TCP. Expectations are created through a REST control plane, a dashboard or client libraries in Java, Node, Python, Ruby, Go, .NET, Rust and PHP. It can generate mocks from OpenAPI specs, inject latency and dropped connections, mock LLM chat APIs, and expose a built-in MCP server.

- **+** One port handles HTTP, HTTPS, HTTP/2, gRPC, WebSockets and raw TCP
- **+** Generates expectations from OpenAPI specs; matches on method, path, headers, cookies and body
- **+** Chaos injection and record/replay proxy modes, with docker-compose recipes
- **+** Clients for eight languages plus JUnit, Spring, Helm and Testcontainers
- **−** Requires Java 17+ unless using the Docker image, which bundles a JVM
- **−** Documented as a development and testing tool only, not for production
- **−** HTTP/3 (QUIC) support is marked experimental
- **−** Version 6.0.0 removed the shaded Maven classifier, a breaking change for upgraders

<sub>no GPU · Docker · Needs Java 17+ (bundled in Docker image) · Models: OpenAI, Anthropic, Gemini, Bedrock, Azure OpenAI · port 1080 · [Repo](https://github.com/mock-server/mockserver-monorepo) · [📖 Docs ↗](https://www.mock-server.com/) · [🌐 Site ↗](https://www.mock-server.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mockserver-monorepo/)</sub>

<a name="ginkgo"></a>
### #&#8288;19 [ginkgo](https://github.com/onsi/ginkgo) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.1k · MIT · Dec 2026</sub>

**BDD-style testing framework for Go with a spec DSL and CLI.**

Ginkgo is a Go testing framework built on the standard `testing` package. It provides nestable Describe, Context and When containers, setup nodes and It subjects, and pairs with the Gomega matcher library. The `ginkgo` CLI runs suites in random order or in parallel (`ginkgo -p`), filters by label, and writes machine-readable reports. The repo also ships Claude Code skills as a plugin.

- **+** Parallel spec runs with `ginkgo -p` and reproducible random ordering
- **+** Per-spec timeouts and context cancellation help prevent hung suites
- **+** Labels and CLI filters run subsets of specs; reports export in several machine-readable formats
- **+** `ginkgo watch` reruns specs on file changes
- **−** Go only; the DSL differs from plain `go test` table-driven style
- **−** Needs the separate Gomega library for its assertion matchers
- **−** Parallel suites require following specific patterns to avoid shared-state conflicts
- **−** Nested closure DSL can be harder to navigate than flat Go tests

<sub>no GPU · Needs Go, Gomega · [Repo](https://github.com/onsi/ginkgo) · [📖 Docs ↗](https://onsi.github.io/ginkgo/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ginkgo/)</sub>

<a name="qawolf-cli"></a>
### #&#8288;20 [qawolf/cli](https://github.com/qawolf/cli) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2026</sub>

**CLI to run, pull and inspect QA Wolf end-to-end test flows.**

Command-line client for the QA Wolf testing platform. It runs flows locally from a per-environment cache, triggers platform runs, and investigates failed attempts by downloading and parsing traces and logs on your machine. It also ships a TypeScript Runner SDK and a `qawolf-cli` Agent Skill for coding agents.

- **+** Failed-run triage commands (investigate, inspect) cover network, console, snapshots and screenshots
- **+** Standalone binaries for Linux, macOS and Windows, so Node is optional
- **+** TypeScript Runner SDK with typed outcomes for scripted runner control
- **+** Ships an Agent Skill installable for Claude Code, Codex, Cursor and others
- **−** Most use needs a QA Wolf account and API key or login
- **−** Flow creation, AI test generation and cloud execution are in the paid platform
- **−** Requires Node 24.14.1+ when installed through npm
- **−** Local-only authoring via `qawolf init` is thinly covered in the README

<sub>no GPU · Needs QA Wolf account, Node.js 24.14.1+ (unless using standalone binary) · [Repo](https://github.com/qawolf/cli) · [📖 Docs ↗](https://docs.qawolf.com) · [🌐 Site ↗](https://www.qawolf.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/qawolf-cli/)</sub>

<a name="keploy"></a>
### #&#8288;21 [keploy](https://github.com/keploy/keploy) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: fair (74) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · Apache-2.0 · Dec 2026</sub>

**Records API traffic with eBPF and replays it as tests and mocks.**

Keploy records API calls, database queries and queue events by capturing traffic at the network layer with eBPF, then replays them as tests with mocked dependencies. It runs as a CLI (keploy record / keploy test) with no SDK or code changes, and fits into CI such as Jenkins and GitHub Actions. It can also generate extra test cases from OpenAPI schemas.

- **+** No SDK or code changes; wrap the app command with keploy record
- **+** Mocks Postgres, MySQL, MongoDB, Kafka and RabbitMQ, not just HTTP
- **+** Time freezing makes replays deterministic
- **+** Language-agnostic because capture happens at the network layer
- **−** Some protocol parsers are not open source and are absent from the enterprise edition
- **−** Schema-based AI test expansion points to the hosted app.keploy.io
- **−** Mock registry and time freezing are documented under Keploy Cloud
- **−** Install is a curl-piped shell script

<sub>no GPU · Docker · [Repo](https://github.com/keploy/keploy) · [📖 Docs ↗](https://keploy.io/docs/) · [🌐 Site ↗](https://keploy.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/keploy/)</sub>

<a name="docker-android"></a>
### #&#8288;22 [docker-android](https://github.com/budtmo/docker-android) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · custom license · Dec 2026</sub>

**Android emulator in a container with web VNC, for app builds and UI tests.**

Runs an Android emulator (API 28 to 34, with Samsung Galaxy and Nexus device profiles) inside Docker, viewable through a noVNC page on port 6080 and controllable from the host with adb connect. It is used to build Android projects and run Appium or Espresso UI tests, and it has a beta MCP server image. The AI-agent feature and newer Android versions are in a separate sponsor-only Pro image.

- **+** Separate images per Android version, 9.0 to 14.0, plus a Genymotion image
- **+** Browser VNC on port 6080 and adb connect from the host
- **+** Documented use cases for Appium, Jenkins, SMS simulation and cloud deployment
- **+** Beta MCP server and Appium MCP image for agent-driven testing
- **−** Needs /dev/kvm; runs on Ubuntu hosts only, other OSes need an Ubuntu VM
- **−** AI agent, headless mode, proxy and Android 15+ are Pro-only, for sponsors
- **−** Emulator state is discarded on restart unless /home/androidusr is mounted
- **−** Normal edition includes user-behavior analytics, which Pro disables

<sub>Docker · Needs Docker, KVM (/dev/kvm), Ubuntu host · Models: Ollama, vLLM · port 6080 · [Repo](https://github.com/budtmo/docker-android) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/docker-android/)</sub>

<a name="prek"></a>
### #&#8288;23 [prek](https://github.com/j178/prek) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (77) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.0k · MIT · Dec 2026</sub>

**Rust reimplementation of pre-commit that runs Git hooks from a single binary.**

prek runs hooks such as formatters, linters and secret scanners before commit, on demand, or in CI, and installs the toolchains those hooks need. It reads existing pre-commit YAML configs as a drop-in replacement and also supports a native prek.toml. It is not an AI tool itself, though the README mentions an installable skill so agents can use it.

- **+** Single Rust binary, no Python or other runtime required
- **+** Reads existing pre-commit configs and hooks without changes
- **+** Workspace mode for monorepos with concurrent runs of independent projects
- **+** Uses uv for Python environments and shares toolchains across hooks
- **−** Not AI-specific; it is a general hook runner, so it fits this list loosely
- **−** Built-in Rust hooks cover only some common hooks, not the full pre-commit ecosystem
- **−** Building from source needs Rust 1.97 or newer
- **−** Native prek.toml config is not portable to the original pre-commit

<sub>no GPU · Docker · [Repo](https://github.com/j178/prek) · [📖 Docs ↗](https://prek.j178.dev/) · [🌐 Site ↗](https://prek.j178.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/prek/)</sub>

<a name="wrkflw"></a>
### #&#8288;24 [wrkflw](https://github.com/bahdotsh/wrkflw) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · MIT · Nov 2026</sub>

**Validate and run GitHub Actions and GitLab CI workflows locally from a CLI.**

wrkflw is a Rust command-line tool that validates GitHub Actions, Gitea and GitLab CI workflows and executes them on your machine. It runs jobs in Docker, Podman, Kubernetes pods, or container-free emulation, with a terminal UI, watch mode, matrix builds and diff-aware trigger filtering. It also offers JSON output and an MCP server for agent use.

- **+** Runs on Docker, Podman, Kubernetes, emulation, or sandboxed secure emulation
- **+** Validation exits with CI-friendly codes: 0, 1 and 2
- **+** Per-job workspaces are kept, so reruns are incremental
- **+** Flags skipped steps as unverified, giving a verified or partial verdict
- **−** JavaScript actions outside the built-in set are not run; the step passes as unverified
- **−** Windows and macOS runners execute as Linux
- **−** Service containers start only on Docker and Podman
- **−** Remote trigger supports only workflow_dispatch; no cancel-in-progress

<sub>no GPU · Docker · Needs Docker or Podman (optional), Kubernetes cluster (optional), git (optional) · [Repo](https://github.com/bahdotsh/wrkflw) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/wrkflw/)</sub>

<a name="deepaudit"></a>
### #&#8288;25 [deepaudit](https://github.com/lintsinghua/deepaudit) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.5k · AGPL-3.0 · Dec 2026</sub>

**Multi-agent code security auditor with sandboxed PoC verification of findings.**

DeepAudit runs Orchestrator, Recon, Analysis and Verification agents against an imported codebase. They map the attack surface, review code using RAG and AST analysis, then write PoC scripts and run them in a Docker sandbox to filter false positives. The backend is FastAPI and the frontend is React. Ollama can serve local models. The CVE results in the README come from a closed-source version.

- **+** Verification agent runs generated PoCs in a Docker sandbox to confirm exploitability
- **+** Supports local models through Ollama, so source code can stay on-premises
- **+** Imports projects from GitHub, GitLab and Gitea, plus paste-code instant analysis
- **+** Exports reports as PDF, Markdown or JSON
- **−** Headline CVE findings came from a closed-source version, not this repo
- **−** AGPL-3.0 license restricts use inside closed network services
- **−** Needs several containers (frontend, backend, sandbox, Postgres), not a single process
- **−** No detection benchmarks or false-positive rates in the visible README

<sub>GPU optional · Docker + Compose · Needs Docker, PostgreSQL, LLM provider or Ollama · Models: Ollama (Llama3, DeepSeek), cloud LLM APIs · [Repo](https://github.com/lintsinghua/deepaudit) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/deepaudit/)</sub>

<a name="pr-lens"></a>
### #&#8288;26 [pr-lens](https://github.com/coldteadotai/pr-lens) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Dec 2026</sub>

**Architecture and data-flow maps for pull requests, posted as a PR comment.**

PR Lens reads a pull request diff and draws the touched components and the calls between them as SVG maps in a PR comment, with colors for added, changed and removed parts. Each map links to an interactive canvas with step-by-step walkthroughs and per-arrow payload views. It runs as a GitHub App, GitHub Action, GitLab CI component, Bitbucket pipe, or as a CLI and agent skill.

- **+** Works on GitHub, GitLab and Bitbucket, plus a CLI and an agent skill
- **+** Action and CI component accept your own key: Gemini, OpenAI or any OpenAI-compatible endpoint
- **+** Maps update on every push; changes are colored green, amber or red
- **+** Interactive canvas with walkthroughs and request/response payload panels per arrow
- **−** Bug and security review with line comments is only in the hosted app
- **−** Action comments are static; the checkboxes only work in the App
- **−** Diff is sent to a model provider; no local-model setup is described
- **−** Map names come from a model and may need pr-lens.yml corrections

<sub>no GPU · Needs GitHub App, GitHub Actions, GitLab CI or Bitbucket Pipelines, LLM provider API key (Action, GitLab, CLI), Node.js / npx · Models: Gemini (default), OpenAI, OpenAI-compatible /chat/completions endpoints · [Repo](https://github.com/coldteadotai/pr-lens) · [▶️ Demo ↗](https://prlens.dev/gallery) · [🌐 Site ↗](https://prlens.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pr-lens/)</sub>

<a name="tflint"></a>
### #&#8288;27 [tflint](https://github.com/terraform-linters/tflint) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.9k · MPL-2.0 · Dec 2026</sub>

**Pluggable linter for Terraform configurations.**

TFLint is a Go command-line linter for Terraform code. The core is a plugin framework, and rules come from rulesets: one for the Terraform language is bundled, and AWS, Azure and Google Cloud rulesets install with `tflint --init`. It catches things like invalid instance types, deprecated syntax and unused declarations, and outputs default, JSON, checkstyle, JUnit, compact or SARIF.

- **+** Plugin rulesets for AWS, Azure and GCP catch provider-specific errors such as invalid instance types
- **+** Custom rules via your own plugin or Rego policies through the OPA ruleset
- **+** Output formats include JSON, SARIF, JUnit and checkstyle for CI; a setup-tflint GitHub Action exists
- **+** Has --fix for automatic fixes, --recursive for multi-directory runs, and a language server mode
- **−** Cloud provider checks need separate plugins installed through tflint --init
- **−** Release binaries fall under both MPL 2.0 and BUSL 1.1 because of some terraform package files
- **−** Cosign signature verification is deprecated in favor of GitHub attestations
- **−** Not AI-based; rule-driven static checks only, so coverage depends on available rulesets

<sub>no GPU · Docker · Needs GitHub (plugin download via tflint --init) · [Repo](https://github.com/terraform-linters/tflint) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tflint/)</sub>

<a name="testsprite-cli"></a>
### #&#8288;28 [testsprite-cli](https://github.com/testsprite/testsprite-cli) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.2k · Apache-2.0 · Dec 2026</sub>

**CLI that runs cloud end-to-end tests on your app and feeds failures to coding agents.**

Official CLI for the TestSprite testing service. You write test plans as JSON in plain language, or have the service propose them. Tests run against a live app in the cloud, or a local one through a tunnel. A failed run comes back as one failure bundle that a coding agent can read, fix and rerun. `testsprite setup` installs a verification skill for eight agents, including Claude, Cursor, Cline and Codex.

- **+** `test failure get` returns one self-contained failure bundle, plus non-zero exit codes for CI and agents
- **+** Installs its skill for eight agents: claude, cursor, cline, windsurf, antigravity, kiro, copilot, codex
- **+** Tunnel lets cloud tests reach localhost apps, with batch runs of 1-10 concurrent tests
- **+** Plans are plain-language JSON with a published schema, so no browser code is needed
- **−** Requires a TestSprite account and API key; tests execute on their hosted backend, not locally
- **−** Plan generation and runs spend workspace credits; a PRD upload bills 0.5 credits
- **−** Local projects skip plan generation, so plans must be written by hand
- **−** Needs Node.js 20.19+, 22.13+ or 24+; the CLI is a client, not a self-hostable engine

<sub>no GPU · Needs TestSprite cloud account and API key, Node.js 20.19+, 22.13+ or 24+ · [Repo](https://github.com/testsprite/testsprite-cli) · [🌐 Site ↗](https://www.testsprite.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/testsprite-cli/)</sub>

<a name="testkube"></a>
### #&#8288;29 [testkube](https://github.com/kubeshop/testkube) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: known (43) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · custom license · Dec 2026</sub>

**Kubernetes-native runner that executes any test tool as a workflow in-cluster.**

Testkube runs API, E2E, performance, security and infrastructure tests as TestWorkflows inside a Kubernetes cluster and collects results, logs and artifacts in one place. Tests can be triggered manually, on schedules, from CI/CD or GitOps, on Kubernetes events, through the REST API, or via an MCP server. This repo is the standalone agent; the multi-cluster control plane, SSO/SCIM and Testkube AI are commercial.

- **+** Runs arbitrary test tools and scripts as workflows inside your own Kubernetes cluster
- **+** Many triggers: schedules, CI/CD, GitOps, Kubernetes events, REST API, MCP
- **+** Standalone agent needs no control plane; installs via Helm or CLI
- **+** Ships an MCP server and webhooks for integrating with agents and other tools
- **−** Requires a Kubernetes cluster; no non-Kubernetes deployment is described
- **−** Multi-cluster dashboard, SSO/SCIM, RBAC and audit logs sit in the commercial control plane
- **−** AI workflow generation and remediation are listed under the commercial offering
- **−** Detected license is NOASSERTION, while the README says MIT

<sub>no GPU · Needs Kubernetes, Helm · [Repo](https://github.com/kubeshop/testkube) · [📖 Docs ↗](https://docs.testkube.io/) · [🌐 Site ↗](https://testkube.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/testkube/)</sub>

<a name="mobile-agent-testers"></a>
### #&#8288;30 [mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.5k · MIT · Dec 2026</sub>

**Parallel Claude Code agents test mobile apps on emulators in GitHub Actions.**

A GitHub template repo that runs up to 20 Claude Code agents in parallel, each on its own iOS Simulator or Android emulator in GitHub Actions. Each agent plays a persona (device, language, font scale), explores the app or a given feature brief, and writes a bug report with screenshots. It covers Flutter, React Native, Expo, native Kotlin and Swift, KMP, Capacitor and .NET MAUI.

- **+** No test scripts needed; agents explore the app from persona definitions and optional briefs
- **+** Runs on GitHub's free runners for public repos; README cites $0.15-$0.55 per phone
- **+** Supports bug reproduction, improvement reports and two-version comparison modes
- **+** Published runs on LocalSend and AnkiDroid with findings and costs
- **−** Findings depend on the model's reading of screenshots; cheaper models are weaker
- **−** Private repos pay 10x for macOS minutes; hosted team version is only being explored
- **−** Requires a Claude subscription or API key; non-Claude agent CLIs are not yet supported
- **−** Non-deterministic exploration; no replayable tests yet (Explore-Compile-Replay is an early draft)

<sub>no GPU · Needs GitHub Actions, gh CLI, Claude Code, Anthropic API key or Claude subscription, AXe, android-emulator-runner · Models: Claude, Claude Haiku, OpenRouter, DeepSeek, Kimi · [Repo](https://github.com/pierridotite/mobile-agent-testers) · [▶️ Demo ↗](https://pierridotite.github.io/mobile-agent-testers/) · [📖 Docs ↗](https://github.com/pierridotite/mobile-agent-testers/blob/main/docs/configuration.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mobile-agent-testers/)</sub>

<a name="0security"></a>
### #&#8288;31 [0security](https://github.com/0sec-labs/0security) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: known (48) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · Apache-2.0 · Dec 2026</sub>

**CLI and web console that scans code for vulnerabilities and opens fix PRs.**

0security is a single-binary CLI that runs a static scan (foxguard) and then has a model review the code, keeping one list of findings. It opens one branch and pull request per fix after running your tests. It also audits dependencies via SBOM and checks AI apps, MCP servers and agent configs. It uses your own model keys, with an optional local web console and a GitHub Action for PR checks.

- **+** One branch and PR per fix, tests run first, never pushes to the base branch
- **+** Imports SARIF and GitHub alerts, so other scanners' findings share one triage list
- **+** Any model provider with your own key; can run with no outbound network except the model
- **+** CI templates for GitHub, GitLab, Bitbucket, Jenkins and Azure Pipelines
- **−** Signed evidence, shared findings, SAML, SCIM and audit logs need the enterprise license
- **−** Default scan stops at a $5 model budget, so large repos need a higher limit
- **−** Installed by piping a curl script into bash; Docker install is only in external docs
- **−** enterprise/ directory is under a separate license and needs a key in production

<sub>no GPU · Docker + Compose · Needs Model provider API key (e.g. OPENAI_API_KEY), foxguard (installed by installer) · Models: OpenAI, any model provider (see docs) · [Repo](https://github.com/0sec-labs/0security) · [📖 Docs ↗](https://docs.0.security/) · [🌐 Site ↗](https://0.security/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/0security/)</sub>

<a name="reticle"></a>
### #&#8288;32 [reticle](https://github.com/reticlehq/reticle) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: known (36) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Apache-2.0 · Dec 2026</sub>

**MCP tools that let coding agents verify a running app and return pass, fail or unknown.**

Reticle adds a dev-only SDK to your web or desktop app and exposes reticle_* MCP tools so a coding agent can click through the running app and read network responses, store state, console output and source lines. Each check returns a verdict of yes, no or unknown, with the evidence and a file:line to fix. Passing journeys can be saved as flows, replayed without a model, and enforced in CI with `reticle gate`.

- **+** Verdict includes the request, state change and console line behind it, plus a file:line
- **+** Returns `unknown` when it cannot decide, so there is no silent pass
- **+** Saved flows replay deterministically with no model; `reticle gate` checks them in CI
- **+** Production builds exclude the SDK; bridge binds to 127.0.0.1 only
- **−** Server and CLI are FSL-1.1-ALv2 (source-available), not OSI open source until two years on
- **−** `reticle init` edits build config, agent rules files, MCP config and prompt hooks
- **−** Anonymous usage telemetry is on by default; opt out with an env var or command
- **−** Harness and dashboard are on the hosted platform; full open-source scope is unclear

<sub>no GPU · Needs Node 20.11+, Chromium browser, MCP-capable coding agent · port 4400 · [Repo](https://github.com/reticlehq/reticle) · [▶️ Demo ↗](https://player.mux.com/ap7hnnu4j36BRV6wEcop1NZVpJTjVSedxpW1AaXdD3I) · [📖 Docs ↗](https://docs.reticle.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/reticle/)</sub>

<a name="front-end-checklist"></a>
### #&#8288;33 [front-end-checklist](https://github.com/thedaviddias/front-end-checklist) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: widely used (99) · Freshness: active (97) · Maintenance: patchy (33) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 75k · MIT · Dec 2026</sub>

**Front-end rules checklist with an MCP server for agent code review.**

A corpus of 386 English front-end rules across 11 categories (HTML, CSS, JavaScript, performance, accessibility, SEO, security, images, testing, privacy, i18n), each with a priority level, remediation guidance and verification steps. It is readable on the website or in the README, and a hosted MCP server and installable skills let agents review code or audit public URLs against the same rules.

- **+** 386 rules with Critical/High/Medium/Low priorities, grouped into 11 categories
- **+** Hosted MCP server exposes 11 tools, including review_code, search_rules and audit_url
- **+** Skills install with `npx skills add frontendchecklist/skills`, global or per rule
- **+** MIT licensed; rules also usable as a plain README checklist without any tooling
- **−** Content repo, not a linter: findings come from an agent applying the rules
- **−** audit_url only handles public https:// pages
- **−** Security, privacy and i18n categories are thin (22, 5 and 5 rules)
- **−** MCP tool discovery can be lazy in some clients; the prompt must name the server

<sub>no GPU · Needs MCP-compatible client, pnpm (for contributing) · safety checks passed 15 of 17 · [Repo](https://github.com/thedaviddias/front-end-checklist) · [📖 Docs ↗](https://frontendchecklist.io/mcp) · [🌐 Site ↗](https://frontendchecklist.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/front-end-checklist/)</sub>

<a name="solopi"></a>
### #&#8288;34 [solopi](https://github.com/alipay/solopi) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (73) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.2k · Apache-2.0 · Dec 2026</sub>

**Mobile app test automation with Android record/replay and an agent execution harness.**

SoloPi records and replays UI flows on real Android devices, usually without adding an SDK to the app under test. It also includes an Electron-style Desktop workbench and a Skill/Harness layer that re-checks the current page before each agent action. Results are judged separately from action success as passed, failed or not_tested, with screenshots, logs and reports saved per run.

- **+** Target apps usually need no SoloPi SDK; works on real devices
- **+** Separates action execution from pass/fail, with passed, failed and not_tested verdicts
- **+** Saves screenshots, logs, action receipts and structured reports for each run
- **+** Apache-2.0 with Android app, Desktop and CLI entry points
- **−** Desktop control, Skill/Harness are Beta; iOS (WDA) and HarmonyOS NEXT are experimental
- **−** Android performance plugins and recording are not ported to iOS or NEXT
- **−** Multi-device control was never open-sourced and is unavailable
- **−** Built-in workflow templates need specific apps, accounts and starting pages

<sub>Needs adb, Node.js 22.14.0 (Desktop), npm, Python 3.9+, Android device with USB debugging · [Repo](https://github.com/alipay/solopi) · [🌐 Site ↗](https://www.solopi.cn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/solopi/)</sub>

<a name="crit"></a>
### #&#8288;35 [crit](https://github.com/tomasz-tomczyk/crit) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: known (38) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Dec 2026</sub>

**Browser UI for commenting on a coding agent's plans, diffs and running apps.**

Crit is a single Go binary that opens a local browser review UI for markdown plans, git diffs, static HTML files, or a proxied dev server. You comment on lines or ranges, and the agent receives them through a /crit slash command or `crit comment`. It also syncs comments with GitHub PRs and GitLab MRs, and can share reviews through crit.md.

- **+** Runs locally as one binary; install via brew, Go, Nix, AUR or release download
- **+** Separate review modes for markdown, git diffs, static HTML and a live proxied app
- **+** Two-way comment sync with GitHub PRs and GitLab MRs, including self-managed GitLab
- **+** Integrates with Claude Code, Cursor, Copilot, Codex, Aider, Cline and others
- **−** Live mode needs manual cookie forwarding when the app uses host-scoped session logins
- **−** Story mode run from the terminal costs extra LLM spend, about $1 to $1.40 per complex PR
- **−** Send-to-agent is experimental and needs agent_cmd set in global config
- **−** Sharing relies on crit.md or a separately hosted crit-web instance

<sub>no GPU · Needs git, gh (GitHub PR sync), glab (GitLab MR sync), a coding agent CLI · [Repo](https://github.com/tomasz-tomczyk/crit) · [🌐 Site ↗](https://crit.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/crit/)</sub>

<a name="super-linter"></a>
### #&#8288;36 [super-linter](https://github.com/super-linter/super-linter) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: fair (70) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**Bundle of linters and formatters for many languages, run in CI.**

Super-linter packages linters and formatters for dozens of languages and file types (ESLint, Biome, golangci-lint, hadolint, Checkov, Trivy, actionlint, markdownlint and others) into one OCI image. It runs them in parallel since v6 and reports results as console output and GitHub Actions status checks. It can also run outside GitHub Actions on any OCI-compatible container runtime, and can apply formatter fixes.

- **+** Covers many languages and IaC formats (Kubernetes, CloudFormation, ARM, Dockerfile) in one image
- **+** Linters run in parallel since v6, which shortens scans of large repositories
- **+** Runs on GitHub Actions or any OCI-compatible container runtime such as Docker
- **+** MIT licensed, with a test suite covering every bundled linter
- **−** Large all-in-one image compared with installing only the linters you need
- **−** Linter versions are fixed by the image release, not chosen per project
- **−** Rule-based linting only; no AI review or test generation
- **−** Requires a container runtime; no native install path

<sub>no GPU · Docker · Needs Docker or other OCI-compatible container runtime · [Repo](https://github.com/super-linter/super-linter) · [🌐 Site ↗](https://github.com/marketplace/actions/super-linter) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/super-linter/)</sub>

<a name="wemake-python-styleguide"></a>
### #&#8288;37 [wemake-python-styleguide](https://github.com/wemake-services/wemake-python-styleguide) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Dec 2026</sub>

**Strict flake8 plugin that enforces simple, uniform Python and flags complex code.**

wemake-python-styleguide is a flake8 plugin with WPS-prefixed rules for code complexity, naming, common mistakes and likely bugs. It is meant to run next to ruff, which handles formatting and general style, and mypy for types. It also ships a /wps skill for Claude Code, an MCP server that explains violations, and llms.txt files for LLM context.

- **+** Runs as a normal flake8 plugin: flake8 . --select=WPS, no new workflow
- **+** Covers complexity checks that flake8, black, mypy and ruff do not, per its README
- **+** Compatible with ruff rules; example ruff config in pyproject.toml
- **+** Provides a Claude Code skill, an MCP server and llms.txt for agent use
- **−** Does not format code or check types; needs ruff format and mypy alongside
- **−** Deliberately opinionated; many rules need to be switched off to fit existing projects
- **−** Needs a setup.cfg configuration file for setup
- **−** Legacy codebases need the separate ondivi tool for gradual adoption

<sub>no GPU · Docker · Needs flake8, ruff (recommended companion) · [Repo](https://github.com/wemake-services/wemake-python-styleguide) · [▶️ Demo ↗](https://wps.orsinium.dev) · [📖 Docs ↗](https://wemake-python-styleguide.rtfd.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/wemake-python-styleguide/)</sub>

<a name="kodus-ai"></a>
### #&#8288;38 [kodus-ai](https://github.com/kodustech/kodus-ai) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (44) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · custom license · Dec 2026</sub>

**AI pull request reviewer for GitHub, GitLab, Bitbucket, Azure DevOps and Forgejo.**

Kodus reviews pull requests with an LLM you configure (bring your own key for OpenAI, Anthropic, Gemini, Vertex AI, Novita or any OpenAI-compatible endpoint). Reviews follow plain-language Kody Rules and can also run locally or in CI through a CLI. It is a TypeScript monorepo (NestJS API, worker, webhooks service, Next.js dashboard) that can be self-hosted or used as Kodus Cloud.

- **+** Supports five Git hosts: GitHub, GitLab, Bitbucket, Azure DevOps and Forgejo
- **+** Bring-your-own-key model layer, including OpenAI-compatible and self-hosted models
- **+** CLI reviews working tree, staged diff, branch or commit, and runs in CI/CD
- **+** Custom review rules written in plain language, scoped by repo or path
- **−** Community edition limits Kody Rules to 10 and active plugins to 3
- **−** Cockpit metrics are Teams and Enterprise only; SSO, RBAC and audit logs are Enterprise only
- **−** Self-hosting needs a VM with 2 CPU cores, 8 GB RAM and 60 GB disk
- **−** Self-hosted instances send a daily anonymous heartbeat unless disabled by environment variable

<sub>RAM ≥ 8 GB · no GPU · Docker + Compose · Needs Docker, LLM provider API key or OpenAI-compatible endpoint · Models: OpenAI, Anthropic, Google Gemini, Vertex AI, Novita · [Repo](https://github.com/kodustech/kodus-ai) · [📖 Docs ↗](https://docs.kodus.io) · [🌐 Site ↗](https://kodus.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/kodus-ai/)</sub>

<a name="openqodex"></a>
### #&#8288;39 [openqodex](https://github.com/openqodex/openqodex) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (42) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · Apache-2.0 · Dec 2026</sub>

**Local pre-push code review for coding agents, using scanners and model reviewers.**

OpenQodex reviews unpushed commits and uncommitted changes on your machine. It runs 22 built-in scanners (gitleaks, semgrep, osv-scanner and others), then starts separate Claude Code or Codex processes as finders and verifiers. It writes HTML, Markdown, JSON and SARIF reports, and installs a skill, push gate and code-graph MCP server for Claude Code, Codex, Cursor, Cline and Goose.

- **+** Needs no account or API key; reviewers use your Claude Code or Codex login
- **+** Scripts check finder quotes, scanner finding coverage and that every changed line was reviewed
- **+** Writes report.html, report.md, report.json and SARIF; reviews branches, PRs or whole repo
- **+** Sends no telemetry; --offline skips the scanners that use the network
- **−** Only Claude Code or Codex can be the reviewer; Cursor, Cline and Goose cannot
- **−** macOS and Linux only; no tests run on Windows or WSL
- **−** Pre-1.0: commands, flags and config can change between minor releases
- **−** GitHub Action full review needs an Anthropic API key; pre-commit hook runs scanners only

<sub>no GPU · Needs Node 22+, git, Claude Code or Codex (logged in), osv.dev (network) · Models: Claude Code, Codex · README: alternative to CodeRabbit · [Repo](https://github.com/openqodex/openqodex) · [📖 Docs ↗](https://github.com/openqodex/openqodex/blob/main/docs/index.md) · [🌐 Site ↗](https://openqodex.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openqodex/)</sub>

<a name="git-lrc"></a>
### #&#8288;40 [git-lrc](https://github.com/hexmostech/git-lrc) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: known (39) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · custom license · Dec 2026</sub>

**Git pre-commit hook that runs an AI review on each staged diff.**

git-lrc is a Go CLI that hooks into git commit and sends the staged diff to an AI reviewer, then opens a local browser UI with inline comments, severity badges and risk-ranked hunks. Each commit gets a status line in the git log (ran, vouched or skipped, with iteration count and coverage). It uses the LiveReview service with a Gemini key by default, and also supports OpenAI, Claude, DeepSeek and OpenRouter keys.

- **+** Triggers on git commit, so it works across editors and AI assistants
- **+** Records review status, iterations and coverage in each commit's git log message
- **+** Agent mode returns JSON non-interactively for coding agents and CI
- **+** Supports BYOK connectors: OpenAI, Claude, DeepSeek, OpenRouter, Anthropic-compatible APIs
- **−** Setup needs a LiveReview account (Hexmos sign-in); review is not fully local
- **−** Free tier capped at 30k LOC per month; paid plans beyond that
- **−** Self-hosting, SSO and custom domains are Enterprise-only
- **−** License is reported as NOASSERTION, so terms are unclear

<sub>no GPU · Needs LiveReview account (Hexmos sign-in), Gemini API key or other AI provider key, codebase-memory-mcp (optional, auto-installed for risk scoring) · Models: Gemini, OpenAI, Claude, DeepSeek, OpenRouter · [Repo](https://github.com/hexmostech/git-lrc) · [🌐 Site ↗](https://hexmos.com/livereview/git-lrc/pricing/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/git-lrc/)</sub>

<a name="memlab"></a>
### #&#8288;41 [memlab](https://github.com/meta/memlab) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.1k · MIT · Dec 2026</sub>

**JavaScript memory leak finder using Puppeteer scenarios and heap snapshot analysis.**

memlab runs a Puppeteer scenario against a web page, compares V8 heap snapshots before and after an action, and prints retainer traces for leaked objects. It also offers a heap traversal API, a CLI for analyzing .heapsnapshot files from Chromium, Node.js, Electron and Hermes, and Node.js memory assertions for unit tests. An MCP server and four agent skills let coding assistants investigate snapshots.

- **+** Retainer traces show the reference chain from GC root to each leaked object
- **+** Reads heap snapshots from Chromium, Node.js, Electron and Hermes
- **+** Memory assertions run inside Jest-style unit tests and CI
- **+** Custom leak detectors via a leakFilter callback in the scenario file
- **−** Readable traces require non-minified code or readable names on the site under test
- **−** Scenarios must be hand-written with the Puppeteer API
- **−** MCP server suggests an 8 GB Node heap setting for large snapshots
- **−** No tagged release is listed on the repository

<sub>no GPU · Needs Node.js 16+, Puppeteer · [Repo](https://github.com/meta/memlab) · [📖 Docs ↗](https://meta.github.io/memlab/docs/intro) · [🌐 Site ↗](https://meta.github.io/memlab) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/memlab/)</sub>

<a name="revdiff"></a>
### #&#8288;42 [revdiff](https://github.com/umputun/revdiff) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: known (30) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Dec 2026</sub>

**Terminal diff reviewer that outputs line annotations for AI coding agents.**

revdiff is a Go TUI that shows a file tree and a syntax-highlighted diff for git, Mercurial or Jujutsu repos. You annotate lines or files, and on quit it prints the annotations to stdout. It ships plugins for Claude Code, Codex and pi that open it in a terminal overlay and feed the annotations back to the agent.

- **+** Supports git, Mercurial and Jujutsu, translating HEAD-style refs to hg and jj revsets
- **+** Also reviews arbitrary files and piped text via --only, --all-files and --stdin
- **+** Plugins launch it from tmux, Zellij, kitty, wezterm, iTerm2 and others, then return annotations
- **+** Auto-saves annotations to ~/.config/revdiff/history/ on quit; keybindings and colors are configurable
- **−** Reviews are manual; it does not generate AI review comments itself
- **−** Agent plugin overlay requires one of the listed terminals or multiplexers
- **−** Ghostty and iTerm2 launchers need a Claude Code sandbox exclusion for osascript
- **−** Blame gutter and commit info popup need Jujutsu 0.27 or newer

<sub>no GPU · Needs git, hg or jj (optional with --only or --stdin) · [Repo](https://github.com/umputun/revdiff) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/revdiff/)</sub>

<a name="alumnium"></a>
### #&#8288;43 [alumnium](https://github.com/alumnium-hq/alumnium) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: niche (29) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Dec 2026</sub>

**AI-driven end-to-end test library and MCP server for web and mobile apps.**

Alumnium wraps Selenium, Playwright, Appium or Maestro so tests can be written as natural-language actions, checks and data extraction (act/do, check, get). It ships client libraries for Java, Python and TypeScript, and an MCP server that lets a coding agent such as Claude Code open a URL and test an application. The README's examples use an OpenAI API key.

- **+** Layers on existing drivers: Selenium, Playwright, Appium and Maestro
- **+** Client libraries for Java, Python and TypeScript, plus an MCP mode
- **+** Natural-language check() assertions and get() data extraction alongside actions
- **+** MIT license; MCP server can also run over HTTP
- **−** Needs an LLM provider API key; README examples only show OpenAI
- **−** Test steps depend on model output, so runs may not be deterministic
- **−** Java and Python examples use different method names (act vs do)

<sub>Docker · Needs LLM provider API key (OpenAI in examples), Selenium, Playwright, Appium or Maestro · Models: OpenAI · [Repo](https://github.com/alumnium-hq/alumnium) · [📖 Docs ↗](https://alumnium.ai/docs/) · [🌐 Site ↗](https://alumnium.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/alumnium/)</sub>

<a name="anything-analyzer"></a>
### #&#8288;44 [anything-analyzer](https://github.com/mouseww/anything-analyzer) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · Apache-2.0 · Dec 2026</sub>

**Desktop app that captures HTTP traffic and has an LLM reverse-engineer the API.**

Electron app that captures requests from an embedded Chrome browser (CDP) and from a built-in HTTPS MITM proxy on port 8888, merging both into one session. A user-configured LLM then runs a two-stage analysis (noise filtering, then detailed review) for API reverse engineering, security audit, or JS encryption analysis. It also works as an MCP client and exposes a built-in MCP server.

- **+** Captures browser, CLI, script, desktop and phone traffic into a single session
- **+** JS hooks log fetch, XHR, crypto.subtle, CryptoJS and SM2/3/4 calls
- **+** Built-in MCP server lets Claude Desktop or Cursor call capture and analysis
- **+** Installers for Windows, macOS (arm64, x64) and Linux AppImage
- **−** MITM capture is read-only; request and response bodies cap at 1MB, binary skipped
- **−** WebSocket traffic is tunneled without decryption, so frames are not analyzed
- **−** No bundled model; needs your own OpenAI, Anthropic or compatible API key
- **−** Desktop GUI only; no Docker image or headless server mode is documented

<sub>Needs LLM API key (OpenAI, Anthropic or compatible), Node.js >= 18 and pnpm (source build only) · Models: OpenAI, Anthropic, Custom OpenAI-compatible APIs · [Repo](https://github.com/mouseww/anything-analyzer) · [📖 Docs ↗](https://github.com/Mouseww/anything-analyzer/blob/main/USAGE.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/anything-analyzer/)</sub>

<a name="codegpt"></a>
### #&#8288;45 [codegpt](https://github.com/appleboy/codegpt) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Dec 2026</sub>

**Go CLI that writes git commit messages and code reviews from diffs.**

CodeGPT is a Go command-line tool that reads your git diff and generates conventional-commit messages or short code review summaries. It installs a git prepare-commit-msg hook and talks to OpenAI, Azure OpenAI, Gemini, Anthropic, Groq, Ollama, OpenRouter or a LiteLLM proxy. Prompts are editable templates, and API keys can come from the OS keyring or a shell helper command.

- **+** Supports eight provider options, including local Ollama and a LiteLLM proxy
- **+** Installs a prepare-commit-msg hook so messages are generated during git commit
- **+** Prompt templates are editable files, loaded with `codegpt prompt --load`
- **+** API key helper command pulls keys from 1Password, AWS or GCP secret stores
- **−** Only commit messages and brief reviews; it does not edit code or run commands
- **−** Default max_tokens is 300, which can truncate longer outputs
- **−** Output language options are limited (en, zh-tw, zh-cn, ja)
- **−** No Docker image; install is by script, binary, Homebrew, Chocolatey or go install

<sub>no GPU · Docker · Needs git, API key for an LLM provider, or a local Ollama server · Models: OpenAI (gpt-5, gpt-4o, gpt-4), Azure OpenAI, Gemini, Anthropic, Ollama · [Repo](https://github.com/appleboy/codegpt) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/codegpt/)</sub>

<a name="pinact"></a>
### #&#8288;46 [pinact](https://github.com/suzuki-shunsuke/pinact) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (34) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2026</sub>

**CLI that pins GitHub Actions and reusable workflows to commit SHAs.**

pinact rewrites `uses:` references in GitHub workflow and action files to full commit SHAs with a version comment. It can also update versions with a minimum release age, verify that version comments match the SHA, and run as a CI check with `--check` or offline with `--no-api`. It ships an agent skill that points coding agents at the docs embedded in the binary.

- **+** Check mode exits non-zero in CI; `--no-api` does an offline check
- **+** Verifies that version comments match the pinned SHA
- **+** Emits SARIF for reviewdog and can limit pinning to changed lines
- **+** Works alongside GitHub workflow lockfiles and pins reusable workflows they skip
- **−** Not an AI tool; it fits this list only through its optional agent skill
- **−** Needs a GitHub token to avoid API rate limits outside offline mode
- **−** Branch references are not pinned unless `--branch-to-tag` is passed
- **−** Config schema versions have broken across majors (v3 to v4, v4 to v5 upgrade guides)

<sub>no GPU · Needs GitHub API (not needed with --no-api), GitHub access token (recommended) · [Repo](https://github.com/suzuki-shunsuke/pinact) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pinact/)</sub>

<a name="codediff-nvim"></a>
### #&#8288;47 [codediff.nvim](https://github.com/esmuellert/codediff.nvim) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: known (41) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · MIT · Dec 2026</sub>

**Neovim diff viewer for reviewing coding-agent changes as they land.**

codediff.nvim is a Neovim plugin that shows VSCode-style side-by-side or inline diffs with line- and character-level highlighting. It watches the repository so changes made by a background coding agent appear live, and lets you stage, unstage or discard files and hunks. It also covers revision, PR and history review, plus merge conflict resolution per block or whole file.

- **+** Explorer auto-refreshes via file watching with polling fallback, so agent edits show up live
- **+** Stage, unstage or discard per file or per hunk from the review view
- **+** Prebuilt diff library downloads automatically; no compiler needed
- **+** Built-in merge conflict view with per-block and whole-file accept keymaps
- **−** Works only inside Neovim; no standalone or GUI mode
- **−** Gutter signs require Neovim 0.10 or newer
- **−** Core diff is a native library downloaded from GitHub releases on first use
- **−** Line stats and move detection are off by default and must be enabled

<sub>no GPU · Needs Neovim 0.7+ (0.10+ recommended), Git, curl or wget (PowerShell on Windows) · [Repo](https://github.com/esmuellert/codediff.nvim) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/codediff-nvim/)</sub>

<a name="vibe-shield"></a>
### #&#8288;48 [vibe-shield](https://github.com/avivgerz-hue/vibe-shield) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: niche (0) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: ready (100) (each out of 100, weighted). Click for how we rank.") · ⭐ 89 · MIT · Dec 2026</sub>

**Static security scanner for AI-written code, with agent skill and MCP setup.**

vibe-shield is a TypeScript CLI that statically scans a repo for exposed secrets, unguarded mutation routes, SQL injection, IDOR and missing Postgres row-level security. It has 80 code rules, plus 12 agent-integrity rules run via `audit-skills`. It can write a fix prompt for a coding agent, emit HTML or GitHub-format reports, fail CI on a severity threshold, and install skill and MCP config for Claude Code, Cursor, Codex, Windsurf and others.

- **+** Zero runtime dependencies; scanner runs offline and read-only by default
- **+** Each rule has a CWE id and OWASP mapping; `explain <ID>` prints remediation
- **+** `--fail-on critical --format github` gates CI; `--fix-prompt` writes a patch prompt for agents
- **+** One `init --agents` command configures eight coding agents, merging existing JSON by server name
- **−** Heuristic static analysis; guard and RLS signals do not prove authorization works
- **−** Route and client-reachability checks are tuned to JS/TS frameworks and Supabase
- **−** npm 2.0.0 lacks the `--agents` initializer; it needs 2.1.0 or the GitHub v2 ref
- **−** Unscoped `vibe-shield` on npm is an unrelated package; the scoped name is required

<sub>no GPU · Docker · Needs Node.js >=18.17.0, Git (for init) · [Repo](https://github.com/avivgerz-hue/vibe-shield) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vibe-shield/)</sub>

<a name="pyscn"></a>
### #&#8288;49 [pyscn](https://github.com/ludo-technologies/pyscn) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: known (32) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Dec 2026</sub>

**Static code quality analyzer for Python with a 0-100 score and HTML report.**

pyscn is a Go CLI that parses Python with tree-sitter and reports dead code, duplicate code (Type 1-4 clones), cyclomatic and cognitive complexity, circular imports, layer violations and class coupling and cohesion. It outputs a 0-100 score with an A-F grade, an HTML or JSON report, and a `pyscn check` command for CI gates. It also ships Agent Skills and a `pyscn-mcp` server so coding agents can run the analyses.

- **+** Covers dead code, clones, complexity, architecture and class design in one run
- **+** `pyscn check` gives a pass/fail CI gate with configurable thresholds
- **+** Ships Agent Skills and an MCP server for Claude Code, Cursor and others
- **+** Runs without install via uvx or pipx; config in .pyscn.toml or pyproject.toml
- **−** Static structural analysis only; does not review logic or generate tests
- **−** PyPI wheels dropped for Intel Macs since v1.5.1; needs brew or go install
- **−** Analyzes Python only; other languages need the separate polyscan tool
- **−** Weekly GitHub audit app is a separate hosted service, free only for public repos

<sub>no GPU · [Repo](https://github.com/ludo-technologies/pyscn) · [📖 Docs ↗](https://docs.codescan.dev/pyscn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pyscn/)</sub>

<a name="perch"></a>
### #&#8288;50 [perch](https://github.com/lakeday-org/perch) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 308 · MIT · Dec 2026</sub>

**CLI that scans code for bugs and security issues using decision models.**

Perch is a Node.js CLI that walks a codebase and asks a decision model about each method, then reports ranked findings such as off-by-one errors, inverted conditions and unhandled nulls. It supports custom semantic lint rules in perch.yaml and installs skill or rule files for Claude Code, Codex, Pi and Cursor. Scans run through Perch Cloud by default, or against other System One-format endpoints or OpenAI's Decisions API.

- **+** Custom natural-language lint rules in perch.yaml, scoped by glob and per method
- **+** Caches decisions, so rerunning on unchanged code costs nothing
- **+** Model endpoint is configurable via PERCH_BASE_URL, PERCH_API_KEY and PERCH_MODEL_ID
- **+** Publishes benchmark runs for ReviewBench and Greptile with per-PR cost figures
- **−** Default path needs a Perch Cloud login; only the first $5 is free
- **−** Benchmark credit is for flagging the method, not a line comment, so not like-for-like
- **−** Recall varies by model: 40.0% with OpenAI Decisions vs 7.9% with Jev on ReviewBench
- **−** Needs decision-model APIs; local model use is not documented

<sub>no GPU · Needs Node.js, Perch Cloud or a System One / OpenAI Decisions API endpoint · Models: Jev, Liquid AI d1, OpenAI gpt-6-luna, DiffusionGemma Jev, SemiF · [Repo](https://github.com/lakeday-org/perch) · [📖 Docs ↗](https://docs.perchscan.com) · [🌐 Site ↗](https://perchscan.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/perch/)</sub>

<a name="mantis"></a>
### #&#8288;51 [mantis](https://github.com/google/mantis) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: popular (56) · Freshness: active (100) · Maintenance: fair (61) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · Apache-2.0 · Dec 2026</sub>

**Agent skills and ADK harness that scan code for vulnerabilities and draft patches.**

Mantis is a set of agent skills plus a Python reference harness built on Google ADK. It builds a tree-sitter index and threat model of a repo, runs LLM research agents over it, triages and reproduces findings, then proposes patches and stores results in a SQLite knowledge DB. Findings export as SARIF 2.1.0 or are queried by coding agents through an MCP server. The README calls it demonstration-only.

- **+** Pipeline covers threat model, hypotheses, triage, reproduction, chaining and adversarial patch verification
- **+** Works with Vertex AI, Gemini API, Anthropic, OpenAI or any LiteLLM-compatible endpoint
- **+** Falls back to a static-only mode when no container or VM tooling exists
- **+** Exports SARIF 2.1.0 and exposes an MCP sidecar for diff checks in coding agents
- **−** README states it is for demonstration only and not for production use
- **−** Pull request GitHub Action is untested end-to-end and should not gate merges
- **−** Executes generated code, so it needs an isolated environment; native Windows is unsupported
- **−** All findings need manual expert verification; LLM output can be wrong or hallucinated

<sub>no GPU · Needs Python 3.12-3.14, LLM provider credentials, Docker, Podman or buildah (optional, for sandbox), SQLite · Models: Vertex AI Gemini, Gemini API, Anthropic, OpenAI, OpenAI-compatible endpoints via LiteLLM · [Repo](https://github.com/google/mantis) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mantis/)</sub>

<a name="deepsec"></a>
### #&#8288;52 [vercel-labs/deepsec](https://github.com/vercel-labs/deepsec) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: popular (77) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.8k · Apache-2.0 · Nov 2026</sub>

**Agent-driven vulnerability scanner for large existing codebases.**

deepsec scans a repository with regex matchers to find candidate sites, then has AI coding agents investigate each one and emit findings with recommendations. State lives in a `.deepsec/` folder added to the repo, and interrupted runs resume by skipping files already analyzed. Large monorepos can fan out across Vercel Sandbox microVMs; model calls go through Vercel AI Gateway or your own OpenAI/Anthropic key.

- **+** Resumable runs: re-running the same command skips files already analyzed
- **+** Free regex scan step, with AI review limited to new candidates
- **+** `process --diff` reviews only files changed in a PR, for CI gating
- **+** Spending and time caps via `--max-cost-usd` and `--max-duration`
- **−** Defaults to top models at max thinking; large scans can cost thousands of dollars
- **−** Behaves like a coding agent with full shell access; prompt injection is a concern
- **−** Parallel distributed execution depends on Vercel Sandbox
- **−** Default model routing goes through Vercel AI Gateway unless direct-key flags are passed

<sub>no GPU · Needs Node.js, pnpm, Vercel AI Gateway or OpenAI/Anthropic API key, Vercel Sandbox (optional) · Models: OpenAI, Anthropic, Vercel AI Gateway, custom HTTPS provider · [Repo](https://github.com/vercel-labs/deepsec) · [📖 Docs ↗](https://github.com/vercel-labs/deepsec/blob/main/docs/getting-started.md) · [🌐 Site ↗](https://deepsec.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/deepsec/)</sub>

<a name="squawk"></a>
### #&#8288;53 [squawk](https://github.com/sbdchd/squawk) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: known (35) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · Apache-2.0 · Dec 2026</sub>

**Linter, formatter and language server for Postgres migrations and SQL.**

Squawk is a Rust CLI that checks Postgres SQL migrations for operations that take heavy locks or risk downtime, such as non-concurrent index creation or adding unique constraints. It also formats SQL and runs a language server. It can comment on GitHub pull requests, run as a pre-commit hook, or run in a WASM browser playground.

- **+** Rules target lock-heavy Postgres operations and suggest fixes, with per-rule docs and examples
- **+** Ships as npm/pip package, binaries, Docker image, VSCode extension, pre-commit hook and GitHub Action
- **+** Rules can be disabled via flags, .squawk.toml, or squawk-ignore comments
- **+** Reporters include tty, gcc, json and gitlab output
- **−** Postgres only; other SQL dialects are not covered
- **−** Static analysis of SQL files; does not inspect a live database
- **−** Some rules are opt-in and must be enabled with --include

<sub>no GPU · Docker · [Repo](https://github.com/sbdchd/squawk) · [▶️ Demo ↗](https://play.squawkhq.com) · [📖 Docs ↗](https://squawkhq.com/docs/rules) · [🌐 Site ↗](https://squawkhq.com/docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/squawk/)</sub>

<a name="renderlint"></a>
### #&#8288;54 [renderlint](https://github.com/ngocanhnckh/renderlint) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: healthy (83) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 806 · MIT · Dec 2026</sub>

**Browser-based linter that finds visual UI defects and fails the build.**

renderlint opens your app in a real browser at phone, tablet and desktop widths, plus dark mode and widths in between. It applies 63 rules for overflow, contrast, overlap, unreachable content and placeholder text like `undefined`, and reports the element, source file, annotated screenshot and a fix. It exits 1 on errors, so it works as a build gate or an agent feedback loop.

- **+** 63 rules measured from the rendered page, including contrast from real pixels
- **+** Framework-agnostic: React, Vue, Svelte, Astro, Angular, WordPress, plain HTML
- **+** Reports element, source file and line, annotated screenshot and fix as plain text
- **+** Outputs JSON, Markdown and GitHub PR annotations; init adds a Claude Code hook
- **−** Needs a running app or build output; checks rendered pages, not source alone
- **−** Coverage depends on pages visited; login and roles need extra configuration
- **−** No Docker image or compose file provided; requires Node 18.17 or newer
- **−** The --ux click-through checks are opt-in and add run time

<sub>no GPU · Needs Node.js >= 18.17, headless browser · [Repo](https://github.com/ngocanhnckh/renderlint) · [📖 Docs ↗](https://renderlint.yitec.net/get-started/) · [🌐 Site ↗](https://renderlint.yitec.net) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/renderlint/)</sub>

<a name="ai-review"></a>
### #&#8288;55 [ai-review](https://github.com/nikita-filonov/ai-review) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: niche (19) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 624 · Apache-2.0 · Nov 2026</sub>

**CI tool that posts LLM review comments on pull and merge requests.**

AI Review is a Python CLI (PyPI package xai-review) that runs in CI and posts inline comments, summary reviews and threaded replies on pull or merge requests. It works with OpenAI, Claude, Gemini, Ollama, Bedrock, OpenRouter and Azure OpenAI, and with GitLab, GitHub, Bitbucket, Azure DevOps and Gitea. An optional agent mode lets the model explore the repo with shell commands before reviewing.

- **+** Supports seven LLM providers, including local Ollama for offline reviews
- **+** Covers GitLab, GitHub, Bitbucket Cloud and Server, Azure DevOps and Gitea
- **+** Separate commands for inline, context, summary and reply reviews
- **+** Configurable through YAML, JSON or environment variables, with prompt templates
- **−** Sends code to the configured LLM provider unless Ollama is used
- **−** Agent mode runs shell commands (ls, cat, rg, git) in the CI environment
- **−** Requires a full git checkout (fetch-depth 0 / GIT_DEPTH 0)
- **−** Review quality depends on the chosen model and prompts; no benchmarks given

<sub>no GPU · Docker · Needs LLM provider API or Ollama, VCS API token (GitLab, GitHub, Bitbucket, Azure DevOps or Gitea) · Models: OpenAI, Claude, Gemini, Ollama, Bedrock · [Repo](https://github.com/nikita-filonov/ai-review) · [📖 Docs ↗](https://github.com/Nikita-Filonov/ai-review/tree/main/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ai-review/)</sub>

<a name="inlang"></a>
### #&#8288;56 [inlang](https://github.com/generaltranslation/inlang) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: known (47) · Freshness: active (100) · Maintenance: fair (62) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · MIT · Dec 2026</sub>

**Git-based translation management with a CLI check for agents and CI.**

inlang keeps translations as plain files in your Git repo, described by a project.inlang folder and format plugins such as i18next, next-intl, ICU MessageFormat, Android and Apple strings. A coding agent adds locales and translates, then runs `inlang check`, which exits 1 on missing or empty translations, missing variables, missing plural forms and unused messages. Translators can edit in the Fink web editor, which pushes to a branch or fork for pull request review.

- **+** No server or vendor database; translations stay as plain files in Git
- **+** `inlang check` has JSON output and a non-zero exit code, so it runs in CI
- **+** Plugins cover i18next, next-intl, ICU, Android strings.xml and Apple .strings/.xcstrings
- **+** Fink web editor lets translators work with a GitHub account and no Git knowledge
- **−** Check validates structure only; wording quality is left to pull request review
- **−** Translators need a GitHub account; README points to Crowdin or Lokalise otherwise
- **−** Not suited to text stored in a CMS or to agency and freelancer management
- **−** Machine translation needs a provider you configure yourself

<sub>no GPU · Needs Git, Node.js (npx), GitHub account for Fink · [Repo](https://github.com/generaltranslation/inlang) · [📖 Docs ↗](https://inlang.com/docs) · [🌐 Site ↗](https://inlang.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/inlang/)</sub>

<a name="truecourse"></a>
### #&#8288;57 [truecourse](https://github.com/truecourse-ai/truecourse) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 536 · MIT · Oct 2026</sub>

**Generates Playwright tests from product docs to find where docs and product disagree.**

TrueCourse reads PRDs, ADRs, READMEs and doc sites, extracts a corpus of claims, derives user flows, and writes Playwright specs that run against the live product. A failing test names the claim the product contradicts. It runs locally on a Claude Code login with Postgres, with a GitHub App for pull request checks and an MCP endpoint at /mcp.

- **+** Failures name the documentation claim that conflicts with product behavior
- **+** Each test gets its own seed data, so tests share no accounts
- **+** A fresh-context reviewer checks each test against its source documents
- **+** MCP endpoint lets Claude Code read conflicts, flows and runs
- **−** The npm CLI package is deprecated and no longer maintained
- **−** Local mode needs a signed-in Claude Code; default model is claude-opus-5-5
- **−** Pull request checks are not wired on the local Claude Code path yet
- **−** Document Connections, extra repo providers and multiple workspaces need the paid ee/ license

<sub>no GPU · Docker + Compose · Needs Postgres, Claude Code CLI, Playwright with Chromium, Docker Compose, PostHog telemetry (can be disabled) · Models: claude-opus-5-5 (default, via Claude Code) · port 3000 · [Repo](https://github.com/truecourse-ai/truecourse) · [📖 Docs ↗](https://docs.truecourse.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/truecourse/)</sub>

<a name="pre-commit-hooks"></a>
### #&#8288;58 [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (72) · Freshness: recent (73) · Maintenance: fair (60) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.8k · MIT · Dec 2026</sub>

**Collection of file-hygiene and syntax-check hooks for the pre-commit framework.**

A set of hooks for pre-commit that run on staged files before a commit. They check JSON, YAML, TOML, XML and Python syntax, detect private keys and AWS credentials, block large files and merge-conflict markers, and fix whitespace, line endings and file endings. Configured through .pre-commit-config.yaml or installed with pip. It has no AI features; it is rule-based commit-time linting.

- **+** Many single-purpose hooks; enable only the ones you need by hook id
- **+** Several hooks autofix files: whitespace, EOF, line endings, JSON formatting, requirements sorting
- **+** Checks for private keys and AWS credentials before commit
- **+** Also installable standalone with pip install pre-commit-hooks
- **−** No AI features; rule-based checks only, so it fits this list loosely
- **−** Normal use requires the pre-commit framework
- **−** Several hooks are Python-specific (check-ast, debug-statements, name-tests-test)
- **−** file-contents-sorter removes blank lines and ignores comments

<sub>no GPU · Needs pre-commit, git, git-lfs (optional, >=2.2.1) · [Repo](https://github.com/pre-commit/pre-commit-hooks) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pre-commit-hooks/)</sub>

<a name="openswarm"></a>
### #&#8288;59 [openswarm](https://github.com/intrect-io/openswarm) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 877 · MIT · Nov 2026</sub>

**CLI and GitHub Action that reviews, fixes and verifies diffs before a PR.**

OpenSwarm reviews a working-tree or PR diff with an LLM, can fix confirmed findings in isolated sandboxes, re-reviews, and requires repository checks to pass before publishing a PR. It ships a GitHub Action, SARIF output and CI-oriented exit codes. An optional Linear-backed daemon, notifications and per-repo memory sit on top of the gate.

- **+** Exit 1 means reject, exit 2 means the gate did not run
- **+** Read-only review by default; adapters that cannot enforce it refuse to run
- **+** Works with Codex, OpenRouter, Ollama, LM Studio or Claude Code
- **+** Baseline-diff verification in a bubblewrap sandbox ignores pre-existing failures
- **−** Linux verification needs bubblewrap plus sysctl or seccomp changes in CI and Docker
- **−** Hosted providers bill per run; the repo's own gate workflow is manual-only
- **−** Automatic fork PR review needs pull_request_target, which requires careful secret handling
- **−** Daemon, Linear, TUI and PR autopilot widen the surface beyond the review gate

<sub>GPU optional · Docker + Compose · Needs Node.js 22, bubblewrap (Linux verification), gh CLI, Linear (optional), LLM provider or API key · Models: OpenAI Codex/GPT, OpenRouter models, Atlas Cloud, Ollama, LM Studio · [Repo](https://github.com/intrect-io/openswarm) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openswarm/)</sub>

<a name="agentic-playwright"></a>
### #&#8288;60 [agentic-playwright](https://github.com/idavidov13/agentic-playwright) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 328 · MIT · Dec 2026</sub>

**Playwright test scaffold for AI coding assistants.**

Agentic Playwright scaffolds a TypeScript test suite with page objects, browser fixtures, Zod-validated API contracts, and CI checks. It ships 17 skills and shared test-writing rules for Claude Code, Codex, Cursor, and GitHub Copilot.

- **+** Demo setup installs dependencies and a browser, then runs a smoke test against a live app.
- **+** Includes Chrome, Firefox, and WebKit configurations with HTML reports, traces, screenshots, and videos.
- **+** Checks 18 rule violations, including XPath and hard waits, before Claude Code writes files.
- **−** Teams must replace the sample pages, tests, and data with their application's equivalents.
- **−** Codex, Cursor, and Copilot get rule enforcement through pre-commit and CI scans.
- **−** On Windows, the Microsoft Store python3 stub can block all Claude Code edits.

<sub>Needs Node.js 22+, npm 10+, Python 3 available as python3, Playwright ^1.64 · [Repo](https://github.com/idavidov13/agentic-playwright) · [▶️ Demo ↗](https://practicesoftwaretesting.com) · [📖 Docs ↗](https://github.com/idavidov13/agentic-playwright/blob/539d7c0ccd14efca20154d5e25771703282d0eca/AI-WORKFLOWS.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agentic-playwright/)</sub>

<a name="brain0"></a>
### #&#8288;61 [brain0](https://github.com/brain0-ai/brain0) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 277 · Apache-2.0 · Dec 2026</sub>

**Links git commits to the agent prompts, reads and risk behind them.**

brain0 is a Rust core with a TypeScript GUI that builds a decision graph of a repository by reading git history and the transcripts Codex and Claude Code already write to disk. It links commits and functions to the prompts behind them, flags drift between what an agent declared and what changed, scans for secrets the agent read, and scores risk. It also exposes the graph to agents through a stdio MCP server.

- **+** Passive: reads git and agent transcripts, no hooks or changes to the repo
- **+** Works offline with deterministic summaries and local embeddings; Ollama is optional
- **+** MCP tools brain0_context, brain0_blame, brain0_debug and brain0_audit for agents
- **+** Secrets are redacted at ingest; payloads are encrypted at rest and the graph is tamper-evident
- **−** Auto-discovers only Codex and Claude Code sessions; other agents are not named
- **−** Requires Node.js 20+; Linux needs glibc 2.28+, and Alpine/musl is unsupported
- **−** Postgres backend and multi-tenant server are in a separate AGPL/commercial repo
- **−** Read tracking relies on a single source, the harness transcript, so it is a lower bound

<sub>GPU optional · Needs Node.js >=20, git, Ollama (optional), Codex or Claude Code session data · Models: Ollama qwen3:4b (summarizer), Ollama qwen3-embedding:0.6b, nomic-embed-text, Anthropic API (opt-in), OpenAI API (opt-in) · port 8787 · [Repo](https://github.com/brain0-ai/brain0) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/brain0/)</sub>

<a name="sourcery"></a>
### #&#8288;62 [sourcery](https://github.com/sourcery-ai/sourcery) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: known (45) · Freshness: active (97) · Maintenance: fair (53) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Sep 2026</sub>

**Hosted GitHub pull request reviewer with IDE assistant plugins.**

Sourcery is a GitHub App that reviews pull requests and posts a change summary, high-level feedback and line-by-line comments. It also ships IDE plugins (PyCharm, VS Code, Sublime, Vim) for explaining code, adding tests and docstrings, and suggesting refactors. Reviews run on Sourcery's service using OpenAI and Anthropic models, so PR diffs leave your infrastructure.

- **+** Free for public and open-source repositories
- **+** Each PR gets a summary plus line-level comments
- **+** Editor plugins for PyCharm, VS Code, Sublime and Vim
- **+** Install is a GitHub App; no infrastructure to run
- **−** Hosted service; the README gives no self-hosting option
- **−** Code diffs are sent to OpenAI and Anthropic
- **−** Private repos need a paid Team or Pro plan after 14-day trial
- **−** README states review quality is not yet at colleague level

<sub>no GPU · Needs GitHub App, OpenAI API, Anthropic API · Models: OpenAI, Anthropic · [Repo](https://github.com/sourcery-ai/sourcery) · [📖 Docs ↗](https://docs.sourcery.ai/) · [🌐 Site ↗](https://sourcery.ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/sourcery/)</sub>

<a name="mira"></a>
### #&#8288;63 [mira](https://github.com/miracodeai/mira) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: niche (14) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 493 · Apache-2.0 · Dec 2026</sub>

**Self-hosted AI pull request reviewer with a dashboard and codebase index.**

Mira reviews pull requests and merge requests on GitHub, GitLab, Forgejo and Bitbucket Cloud, posting filtered inline comments using an LLM you choose through OpenRouter, any OpenAI-compatible endpoint, AWS Bedrock or the Codex CLI. It indexes the full repo for cross-file context, learns rules from merged PRs, and includes a dashboard with cost telemetry and OSV.dev CVE scanning. State is stored in SQLite or Postgres.

- **+** Supports GitHub, GitLab, Forgejo/Codeberg and Bitbucket Cloud from one deployment
- **+** Bring your own LLM key: OpenRouter, vLLM, Ollama, Bedrock or Codex CLI, no markup
- **+** All features included, no paid tier or license key; Apache-2.0
- **+** Dashboard shows per-repo cost, package inventory, CVE alerts and review-health metrics
- **−** Setup needs a GitHub App or access tokens plus webhook configuration per host
- **−** Benchmark figures are self-reported by the project, using one model and judge
- **−** Bitbucket comment commands need admin rights or an explicit allowed_users list
- **−** Codex CLI provider disables ensemble sampling and needs a mounted OAuth session

<sub>no GPU · Docker · Needs OpenRouter or other LLM endpoint, SQLite or Postgres, GitHub App, GitLab, Forgejo or Bitbucket token, OSV.dev · Models: Anthropic via OpenRouter, OpenAI, Google, DeepSeek, Llama · port 8000 · [Repo](https://github.com/miracodeai/mira) · [📖 Docs ↗](https://docs.miracode.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mira/)</sub>

<a name="claude-code-security-review"></a>
### #&#8288;64 [claude-code-security-review](https://github.com/anthropics/claude-code-security-review) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: popular (74) · Freshness: active (100) · Maintenance: weak (18) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.5k · MIT · Dec 2026</sub>

**GitHub Action that has Claude review pull request diffs for security issues.**

A Python-based GitHub Action that sends pull request diffs to Claude Code and posts security findings as line comments on the PR. A filter step drops categories such as denial of service, rate limiting and open redirects. The README also describes a customizable /security-review slash command in Claude Code.

- **+** On PRs it analyzes only changed files and comments on specific lines
- **+** Custom scan and false-positive filtering instructions load from text files
- **+** Inputs for excluded directories, model name and timeout in minutes
- **+** Outputs findings-count and a results JSON file, uploaded as an artifact by default
- **−** README says it is not hardened against prompt injection; use on trusted PRs only
- **−** Requires an Anthropic API key enabled for Claude API and Claude Code
- **−** Default model is claude-opus-4-1-20250805, which may raise per-run cost
- **−** Default filter excludes DoS, rate-limiting and open-redirect findings

<sub>no GPU · Needs GitHub Actions, Anthropic Claude API key · Models: claude-opus-4-1-20250805 (default), Other Claude models via claude-model input · [Repo](https://github.com/anthropics/claude-code-security-review) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/claude-code-security-review/)</sub>

<a name="gritql"></a>
### #&#8288;65 [gritql](https://github.com/biomejs/gritql) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: popular (63) · Freshness: active (92) · Maintenance: patchy (39) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.6k · MIT · Nov 2026</sub>

**Query language for searching and rewriting source code with tree-sitter.**

GritQL is a declarative query language and Rust CLI (`grit`) for searching and rewriting code. Any code snippet in backticks is a valid query, with `$metavariables` as holes, `=>` for rewrites and `where` clauses for conditions. Patterns can be saved in `.grit/grit.yaml` and enforced as custom lints with `grit check`. It has no AI model features, so it fits this list only loosely.

- **+** Any code snippet is a valid query, so no AST knowledge is needed to start
- **+** One query language targets JavaScript/TypeScript, Python, Java, Go, Rust, Terraform, SQL and more
- **+** Rust implementation; README claims it scales to 10M+ line repositories
- **+** Reusable patterns, 200+ in the standard library, and `grit check` for CI lints
- **−** Complex rewrites need a custom query language beyond the snippet basics
- **−** No LLM features, so it does not match the AI focus of this list
- **−** README documents install only as a `curl | bash` script
- **−** README links point to the getgrit org, not the biomejs repository

<sub>no GPU · [Repo](https://github.com/biomejs/gritql) · [▶️ Demo ↗](https://app.grit.io/studio) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/gritql/)</sub>

<a name="spencermarx-open-code-review"></a>
### #&#8288;66 [spencermarx/open-code-review](https://github.com/spencermarx/open-code-review) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (10) · Freshness: active (100) · Maintenance: fair (56) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 405 · Apache-2.0 · Dec 2026</sub>

**Multi-agent code review that runs through your AI coding assistant, with a dashboard.**

Open Code Review is a Node CLI that installs slash commands (/ocr:review, /ocr-map, /ocr-post) into AI coding tools such as Claude Code, Cursor and Windsurf. A Tech Lead agent runs several reviewer personas in parallel on your git diff, has them debate findings, then synthesizes one prioritized review. A local dashboard (`ocr dashboard`) handles triage, per-reviewer model assignment and posting to GitHub PRs.

- **+** 28 reviewer personas, plus custom persistent and inline ephemeral reviewers
- **+** Per-reviewer model assignment via .ocr/config.yaml, with Claude Code or OpenCode model discovery
- **+** Reviewers debate findings (agree, challenge, connect, surface) before synthesis to cut false positives
- **+** Accepts specs or tickets and outputs a requirements verification table
- **−** Needs an installed AI coding assistant; it does not call models on its own
- **−** Requires Node >= 22.5 because it uses built-in node:sqlite
- **−** Dashboard chat needs Claude Code 2.1.295+ or OpenCode 1.3.4+
- **−** Several agents per review multiply model usage; cost is not documented

<sub>no GPU · Needs Node.js >= 22.5, Git, AI coding assistant (Claude Code, Cursor, Windsurf, OpenCode and others), GitHub CLI (gh) for PR posting · Models: Claude models via Claude Code, Models offered by OpenCode · [Repo](https://github.com/spencermarx/open-code-review) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/spencermarx-open-code-review/)</sub>

<a name="run-gemini-cli"></a>
### #&#8288;67 [run-gemini-cli](https://github.com/google-github-actions/run-gemini-cli) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: known (50) · Freshness: active (94) · Maintenance: patchy (47) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Dec 2026</sub>

**GitHub Action that runs Gemini CLI for PR review, issue triage and @-mention tasks.**

A GitHub Action that installs and runs Gemini CLI inside workflows. Prebuilt workflows handle pull request review, issue triage and a general assistant triggered by comments such as `@gemini-cli /review`, with a dispatch workflow routing events. Authentication uses a Gemini API key, Vertex AI, Gemini Code Assist or Workload Identity Federation, and a `GEMINI.md` file supplies project context.

- **+** Prebuilt dispatch, PR review, issue triage and assistant workflows to copy into .github/workflows
- **+** Multiple auth paths: API key, Vertex AI, Code Assist, Workload Identity Federation
- **+** Optional custom GitHub App auth and OpenTelemetry export to your Google Cloud project
- **+** Gemini CLI version is pinnable (latest, preview, nightly, or a specific version or git ref)
- **−** Tied to Gemini models; no other model providers are documented
- **−** Runs only on GitHub Actions, not other CI systems
- **−** Setting `DEBUG` env var makes the CLI hang, per the README warning
- **−** Needs .gitignore edits and secrets or variables configured before first use

<sub>no GPU · Needs GitHub Actions, Gemini CLI, Gemini API key or Google Cloud (Vertex AI / Code Assist) · Models: Gemini · [Repo](https://github.com/google-github-actions/run-gemini-cli) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/run-gemini-cli/)</sub>

<a name="tracely-ai"></a>
### #&#8288;68 [tracely-ai](https://github.com/jwuthri/tracely-ai) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: known (32) · Freshness: active (100) · Maintenance: patchy (39) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Dec 2026</sub>

**Regression tests from production AI agent traces.**

Tracely ingests OTLP/HTTP traces, grades agent runs with structural checks and LLM judges, and groups failures into issues. It turns failing traces into regression cases with recorded tool and model responses, then replays them in CI to catch regressions before a pull request merges.

- **+** Recorded fixtures let CI replay cases offline without model API keys.
- **+** Checks that a promoted case fails on the old code and passes on the fix.
- **+** The GitHub Action posts commit statuses and updates pull request comments.
- **−** Self-hosting requires Postgres, ClickHouse, Redis, and MinIO alongside the app services.
- **−** Tracely-driven scenario tests require a reachable agent HTTP endpoint.
- **−** Celery worker changes require a restart during local development.

<sub>Docker + Compose · Needs Postgres (pgvector), ClickHouse, Redis, MinIO · Models: OpenAI, Anthropic, Google, Mistral, OpenRouter · port 3001 · [Repo](https://github.com/jwuthri/tracely-ai) · [📖 Docs ↗](https://doc.tracely-ai.com) · [🌐 Site ↗](https://tracely-ai.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tracely-ai/)</sub>

<a name="eslint-plugin-react"></a>
### #&#8288;69 [eslint-plugin-react](https://github.com/jsx-eslint/eslint-plugin-react) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: popular (79) · Freshness: recent (70) · Maintenance: patchy (37) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.3k · MIT · Oct 2026</sub>

**React-specific lint rules for ESLint, covering JSX style and component correctness.**

An ESLint plugin that adds React and JSX rules, such as jsx-key, display-name, button-has-type, jsx-no-bind and hook-use-state. It ships recommended, all and jsx-runtime presets for both legacy .eslintrc and flat eslint.config.js setups. Shared settings cover the React version, pragma and custom component wrappers. It is a static linter with no AI component.

- **+** Presets for legacy .eslintrc and flat config: recommended, all, jsx-runtime
- **+** Many rules, several with --fix autofix or editor suggestions
- **+** Shared settings detect React version and handle wrappers like Mobx observer
- **+** MIT licensed; installs as one npm dev dependency alongside eslint
- **−** Not an AI tool; it fits this list's categories only loosely
- **−** Many JSX formatting rules overlap with dedicated formatters
- **−** Last tagged release is 2025-04-03, well behind recent commits
- **−** Presets do not set files or globals, so manual config is needed

<sub>no GPU · Needs eslint, npm · [Repo](https://github.com/jsx-eslint/eslint-plugin-react) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/eslint-plugin-react/)</sub>

<a name="gito"></a>
### #&#8288;70 [gito](https://github.com/nayjest/gito) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: niche (14) · Freshness: active (100) · Maintenance: patchy (45) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 495 · MIT · Dec 2026</sub>

**AI code reviewer for GitHub and GitLab pull requests and local diffs.**

Gito is a Python CLI that sends pull request or local branch changes to an LLM and produces a review report, posted as a PR comment in GitHub Actions or GitLab CI. It talks to OpenAI-compatible APIs, Anthropic, Google, local servers such as Ollama and vLLM, or embedded Transformers models through ai-microcore. Review prompts, templates and filters are set per repository in .gito/config.toml.

- **+** Works with OpenAI-compatible, Anthropic, Google, local LLM servers and coding-agent CLIs
- **+** Runs in CI or locally via `gito review`; `gito deploy` generates workflow files
- **+** Per-repo .gito/config.toml overrides prompts, output templates and post-processing
- **+** Stateless client-side design; code goes only to the configured LLM provider
- **−** GitLab support is marked beta; Bitbucket is only planned
- **−** Cannot edit .github/workflows files when fixing issues from PR comments
- **−** Local review ignores unstaged files and needs an LLM API key or local model
- **−** Review quality depends on the chosen model; no built-in model

<sub>GPU optional · Needs Python 3.11-3.13, Git, LLM provider API key or local model server · Models: OpenAI-compatible APIs, Anthropic, Google, Ollama, vLLM · [Repo](https://github.com/nayjest/gito) · [📖 Docs ↗](https://github.com/Nayjest/Gito/tree/main/documentation) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/gito/)</sub>

<a name="apiauto"></a>
### #&#8288;71 [apiauto](https://github.com/tommylemon/apiauto) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: popular (50) · Freshness: active (100) · Maintenance: patchy (34) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Dec 2026</sub>

**Browser-based HTTP API tester with generated docs, code and regression runs.**

APIAuto is a static single-page web tool for sending HTTP requests (GET, POST, PUT, PATCH, DELETE, HEAD; PARAM, JSON, FORM, DATA and GRPC types) and saving them as test cases. It generates API docs, client code and comments, and imports cases from Postman, Swagger, YApi and Rap. Doc generation and test-case storage need an APIJSON backend, and a Koa-based headless mode runs cases from CI.

- **+** Pure static SPA: open index.html or serve behind Nginx or Node
- **+** Imports existing cases and docs from Postman, Swagger, YApi and Rap
- **+** Paste a browser or Charles request to auto-fill URL, JSON and headers
- **+** Headless mode exposes an HTTP API to run cases from Jenkins-style pipelines
- **−** Auto docs and test-case management require deploying an APIJSON Java backend
- **−** README is mostly Chinese; English docs are a roadmap item
- **−** Third-party APIs without CORS need a proxy; default proxy is the public apijson.cn host
- **−** Safari, Edge and IE may have compatibility problems; Chrome or Firefox advised

<sub>Needs APIJSON backend (for docs and test cases), Node.js and koa (headless mode) · [Repo](https://github.com/tommylemon/apiauto) · [▶️ Demo ↗](http://apijson.cn/api) · [📖 Docs ↗](https://deepwiki.com/TommyLemon/APIAuto) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/apiauto/)</sub>

<a name="pr-cockpit"></a>
### #&#8288;72 [pr-cockpit](https://github.com/taovc/pr-cockpit) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 485 · MIT · Nov 2026</sub>

**Local app for AI review of a repo's GitHub PR queue.**

PR Cockpit pulls a repo's pull requests through the gh CLI and has Claude or Codex review each one in an isolated read-only git worktree. Findings carry severity and path:line, and only the ones you check are posted to GitHub as inline review comments. It also has a fix chat that edits the worktree and a project assistant for feature branches, with commit, push and PR creation gated behind explicit UI actions.

- **+** Per-finding checkbox gate; nothing is posted to GitHub until you select it
- **+** Review agents run read-only in worktrees, with tool-level blocking of git writes and network
- **+** Per-project choice of Claude or Codex, with its own model, effort and review skill
- **+** Uses local Claude/Codex login or API key; desktop builds for macOS, Windows, Linux
- **−** Desktop packages are unsigned; first launch needs a quarantine or SmartScreen workaround
- **−** No prebuilt Intel Mac package; builds are a rolling nightly pre-release
- **−** Requires gh CLI login plus a Claude or Codex login or API key
- **−** GitHub only, since every read and write goes through gh

<sub>no GPU · Needs gh CLI, Claude or Codex login (or ANTHROPIC_API_KEY / OPENAI_API_KEY), Node >= 22 and pnpm 9 (source builds only) · Models: Claude, Codex / OpenAI · port 3001 · [Repo](https://github.com/taovc/pr-cockpit) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pr-cockpit/)</sub>

<a name="ai-design-check"></a>
### #&#8288;73 [ai-design-check](https://github.com/enmerasoftware/ai-design-check) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: fair (71) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 300 · MIT · Dec 2026</sub>

**Design linter that flags AI-generated UI tells in web and mobile code.**

A dependency-free CLI that checks web projects (React, Vue, Svelte, Blade, HTML) and SwiftUI, Compose, Flutter and React Native apps against 147 design rules, reporting file and line. It adds mechanical --fix, a `scan` command that measures a running page in Chrome, and agent skills and a `redesign` command that repair screens on a git branch. Exits non-zero for CI and offers a hook for agent edits.

- **+** Checker needs no API key or agent; runs with a single npx command
- **+** CI-friendly exit codes, --json and GitHub annotation output, plus baseline file for existing projects
- **+** Benchmarked against 72 generated pages and 34 human-designed sites in BENCHMARK.md
- **+** Covers web and native mobile code, and installs as Claude Code or Codex plugin
- **−** 33 of the 147 rules are review-only and need a human or agent
- **−** `scan` requires a local Chrome; `redesign` requires Claude Code or Codex
- **−** Auto-fix only covers spacing, corners and heavy type; other findings need decisions
- **−** Generated images in redesign need an OpenAI or Gemini key and cost money

<sub>no GPU · Needs Node.js, Chrome (for scan), Claude Code or Codex (for redesign), git · Models: OpenAI (optional images), Gemini (optional images) · [Repo](https://github.com/enmerasoftware/ai-design-check) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ai-design-check/)</sub>

<a name="ai-codereview-gitlab"></a>
### #&#8288;74 [ai-codereview-gitlab](https://github.com/sunmh207/ai-codereview-gitlab) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: known (46) · Freshness: active (100) · Maintenance: weak (24) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · Apache-2.0 · Dec 2026</sub>

**LLM reviewer for GitLab merge requests and pushes, with chat notifications.**

Receives GitLab webhooks for Push and Merge Request events, sends the diff to a configured LLM, and posts the review back as a Note on the MR or commit. It also pushes results to DingTalk, WeCom or Feishu, and includes a Streamlit dashboard and daily reports built from GitLab, GitHub and Gitea commits. An optional agentic mode lets the model read files and run read-only shell commands in a local clone.

- **+** Supports DeepSeek, ZhipuAI, OpenAI, Anthropic, Qwen and Ollama via one LLM_PROVIDER setting
- **+** Agentic mode falls back to diff_only on clone, fetch, LLM or tool failure
- **+** Agent shell is sandboxed: read-only allowlist, path checks, 30s timeout
- **+** Includes a dashboard on port 5002 with project and developer statistics
- **−** README and docs are mainly in Chinese
- **−** Webhook flow is documented for GitLab only; GitHub and Gitea appear only in daily reports
- **−** Agentic mode needs 50GB+ disk and uses 3-10x the tokens of diff_only
- **−** Some features sit in a separate Pro edition

<sub>no GPU · Docker + Compose · Needs GitLab access token, LLM provider API key or Ollama, DingTalk, WeCom or Feishu webhook (optional) · Models: DeepSeek, ZhipuAI, OpenAI, Anthropic, Qwen · port 5001 · [Repo](https://github.com/sunmh207/ai-codereview-gitlab) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ai-codereview-gitlab/)</sub>

<a name="skillgrade"></a>
### #&#8288;75 [skillgrade](https://github.com/mgechev/skillgrade) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: patchy (49) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 741 · MIT · Oct 2026</sub>

**Eval harness that scores AI coding agents on defined tasks.**

Skillgrade runs coding agents (Gemini CLI, Claude Code, Codex CLI, OpenCode, ACP agents, or any command) against tasks defined in eval.yaml, with or without Agent Skills. Each trial is scored by deterministic scripts, LLM rubric graders, or human reviewers, and weighted into one reward. It supports multi-turn tasks, JSONL/CSV datasets, a CI mode with a pass-rate threshold, and JSON, JUnit, CSV and Markdown reports.

- **+** Three grader types (script, LLM rubric, human) combine with per-grader weights
- **+** Works with Gemini CLI, Claude Code, Codex CLI, OpenCode, ACP agents or arbitrary commands
- **+** CI mode exits non-zero below a threshold; exports JUnit, JSON, CSV and Markdown
- **+** Custom graders, agents, providers and reporters register by name in TypeScript
- **−** Default Docker provider requires Docker and Node.js 20+
- **−** Needs a Gemini, Anthropic or OpenAI API key for agents and LLM grading
- **−** Presets run 5 to 30 trials per task, which multiplies API cost
- **−** No tagged release published

<sub>no GPU · Needs Node.js 20+, Docker, Gemini, Anthropic or OpenAI API key · Models: Gemini, Claude, OpenAI Codex, OpenCode, ACP-compatible agents · port 3847 · [Repo](https://github.com/mgechev/skillgrade) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/skillgrade/)</sub>

<a name="slopo"></a>
### #&#8288;76 [slopo](https://github.com/rafal-qa/slopo) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: patchy (41) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 836 · AGPL-3.0 · Oct 2026</sub>

**CLI that finds semantically similar code across a codebase using embeddings.**

Slopo indexes source code into function and block units, embeds them with a configurable model, and clusters similar units, ranking pairs that sit far apart in the codebase higher. `slopo analyze` reports on the whole codebase and `slopo review` on Git changes. It also ships skills for Claude Code and Codex that triage the reports.

- **+** Finds differently written implementations of the same logic, not only copy-paste clones
- **+** Works with Jina AI, Voyage AI, Ollama, any LiteLLM provider or OpenAI-compatible server
- **+** Covers 15 languages, including Python, TypeScript, Java, Go, Rust and C#
- **+** Cluster hashes in an ignore file can be committed and shared across a team
- **−** Reports a lot of similar code that is not real duplication
- **−** Needs an embedding model or API key, which adds setup
- **−** Changing model, dimensions or node thresholds requires deleting slopo.db and re-indexing
- **−** Pull requests are not accepted; AGPL-3.0 license

<sub>GPU optional · Needs uv, Python 3.14, SQLite, git (for review), embedding provider (Jina AI, Voyage AI, Ollama or LiteLLM-supported) · Models: jina-code-embeddings-0.5b, voyage-4-large, jina-embeddings-v2-base-code (Ollama), LiteLLM providers, OpenAI-compatible servers · [Repo](https://github.com/rafal-qa/slopo) · [▶️ Demo ↗](https://slopo.dev/#demo-claude) · [🌐 Site ↗](https://slopo.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/slopo/)</sub>

<a name="gentleman-guardian-angel"></a>
### #&#8288;77 [gentleman-guardian-angel](https://github.com/gentleman-programming/gentleman-guardian-angel) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: known (37) · Freshness: active (100) · Maintenance: weak (15) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Git pre-commit hook that reviews staged files against AGENTS.md using any LLM.**

GGA is a pure Bash CLI that installs a git pre-commit (or commit-msg) hook and sends staged files to an AI provider to check them against coding standards written in AGENTS.md. It supports hosted CLIs and APIs such as Claude, Gemini, Codex and GitHub Models, plus local Ollama and LM Studio. It also offers a CI mode, a full-PR review mode and a cache that skips unchanged files.

- **+** Pure Bash core; installs via Homebrew or install.sh, with no runtime framework
- **+** Supports 11 providers, including local Ollama and LM Studio
- **+** Caching skips unchanged files; --pr-mode reviews a whole PR and --ci the last commit
- **+** Runs on macOS, Linux, Windows (Git Bash) and WSL; 266 tests reported
- **−** Each provider needs its own CLI or API account installed separately
- **−** Review quality depends on how well AGENTS.md is written
- **−** LLM review on every commit adds latency and may send code to third parties
- **−** On Oh My Zsh, the git plugin's gga alias conflicts and needs unalias

<sub>no GPU · Needs Bash 5.0+, git, an AI provider CLI or API (Claude, Gemini, Codex, Ollama, etc.) · Models: Claude, Gemini, Codex, OpenCode, Cursor Agent · [Repo](https://github.com/gentleman-programming/gentleman-guardian-angel) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/gentleman-guardian-angel/)</sub>

<a name="shortest"></a>
### #&#8288;78 [shortest](https://github.com/antiwork/shortest) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: popular (68) · Freshness: recent (70) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.7k · MIT · Nov 2026</sub>

**Write end-to-end browser tests in plain English, executed by Claude via Playwright.**

Shortest is a TypeScript test framework where each test is a natural-language sentence. Claude, called through the Anthropic API, drives a Playwright browser to carry it out. It supports `.after()` callbacks for custom assertions, lifecycle hooks, chained tests, API endpoint tests, GitHub 2FA login and Mailosaur email checks.

- **+** Tests are plain-English strings; `.after()` callbacks allow Playwright and DB assertions in code
- **+** Built on Playwright, with browser context options passed through the config file
- **+** Headless mode for CI, with an example GitHub Actions workflow in the repo
- **+** Built-in GitHub 2FA (TOTP) login and Mailosaur email validation
- **−** Only the Anthropic provider is documented; an API key is required and each run costs tokens
- **−** Last tagged release is 2025-04-01
- **−** AI-executed steps can be non-deterministic and slower than scripted Playwright tests
- **−** Repo also contains a web app that needs Clerk, Postgres, Stripe and Mailosaur to run locally

<sub>no GPU · Needs Anthropic API, Playwright, Mailosaur (optional), Clerk, Vercel Postgres, Stripe (web app only) · Models: Anthropic Claude · port 3000 · [Repo](https://github.com/antiwork/shortest) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shortest/)</sub>

<a name="chatgpt-codereview"></a>
### #&#8288;79 [chatgpt-codereview](https://github.com/anc95/chatgpt-codereview) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: popular (62) · Freshness: active (88) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · ISC · Aug 2026</sub>

**GitHub bot and Action that reviews pull request diffs with an LLM.**

Probot-based GitHub app that reviews pull requests with OpenAI-compatible models and posts comments in the PR timeline and file changes. It re-reviews changed files after each push. It runs as a GitHub Action, a self-hosted Node app under pm2, or a Docker container, and supports OpenAI, Azure deployments and GitHub Models.

- **+** Runs as a GitHub Action with a short workflow file, or as a self-hosted Probot app
- **+** Supports OpenAI endpoints, Azure deployments and GitHub Models
- **+** Filters files with IGNORE_PATTERNS and INCLUDE_PATTERNS; skips diffs over MAX_PATCH_LENGTH
- **+** Review language, prompt, temperature and max_tokens set through environment variables
- **−** Hosted bot is test-only and rate-limited on AWS Lambda; README advises self-deploying
- **−** Sends diffs to an external LLM API, so an API key and usage cost are required
- **−** GitHub only; no GitLab or other platform support mentioned
- **−** Docker section lists no exposed port or full env list; relies on .env.example

<sub>no GPU · Docker · Needs GitHub App or GitHub Actions, OpenAI-compatible API, Azure OpenAI or GitHub Models, Node.js, pm2 (self-hosting) · Models: OpenAI GPT models, Azure OpenAI deployments, GitHub Models · [Repo](https://github.com/anc95/chatgpt-codereview) · [▶️ Demo ↗](https://github.com/apps/cr-gpt) · [📖 Docs ↗](https://github.com/marketplace/actions/chatgpt-codereviewer) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/chatgpt-codereview/)</sub>

<a name="axguard"></a>
### #&#8288;80 [axguard](https://github.com/awarexone/axguard) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: niche (28) · Freshness: active (98) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 987 · MIT · Sep 2026</sub>

**Pre-ship security scanner for AI-generated code, as a CLI and agent plugin.**

AXguard scans source with 47 deterministic JSON rules and five dataflow hunters, then writes JSON, Markdown and HTML reports. It runs as a Python CLI, as slash commands and skills for Claude Code, Cursor, OpenCode and Codex, and as an MCP server with 31 tools. Analysis makes no LLM calls and sends no telemetry; `--fail-on` turns it into a CI gate.

- **+** Deterministic rules, no LLM calls or account; findings stay in .findings/ locally
- **+** Installs into Claude Code, Cursor, OpenCode and Codex via one install.sh
- **+** `axguard audit . --fail-on high` gives a CI exit code for release gating
- **+** Custom rules are JSON files dropped into rules/ or passed with --rules
- **−** Only 47 pattern rules; deepest coverage is Python and JS/TS
- **−** Diagnostic commands such as verify, flow and paths exit 0 and cannot fail a CI build
- **−** Bundled demo audit shows 0 verified and 12 unverified findings
- **−** Installed from a git clone with pip install -e; no PyPI package mentioned

<sub>no GPU · Needs Python 3.10+ · [Repo](https://github.com/awarexone/axguard) · [🌐 Site ↗](https://awarexone.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/axguard/)</sub>

<a name="go-critic"></a>
### #&#8288;81 [go-critic](https://github.com/go-critic/go-critic) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: known (49) · Freshness: active (95) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · MIT · Sep 2026</sub>

**Extensible Go linter with about 100 checks for bugs, performance and style.**

go-critic is a Go static analysis tool that runs diagnostics for bugs, performance and style issues, covering checks missing from other linters. Checks are selected by name or by tag such as #diagnostic, #style and #performance, and extra rules can be added without recompiling through dynamic rules. It runs standalone as a CLI or under golangci-lint.

- **+** Almost 100 checkers grouped into diagnostic, performance and style tags
- **+** Dynamic rules add custom checks without recompiling the linter
- **+** `go-critic doc <checkname>` prints a description and parameters for each checker
- **+** Runs standalone or inside golangci-lint; binaries, Homebrew and MacPorts available
- **−** Go only; no support for other languages
- **−** Experimental and opinionated checks are disabled by default and need explicit flags
- **−** The #security tag is empty and fails if enabled
- **−** Rule-based static checks only; no AI-assisted review

<sub>no GPU · Needs Go toolchain · [Repo](https://github.com/go-critic/go-critic) · [📖 Docs ↗](https://go-critic.com/overview) · [🌐 Site ↗](https://go-critic.com/overview) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/go-critic/)</sub>

<a name="shippie"></a>
### #&#8288;82 [shippie](https://github.com/mattzcarey/shippie) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: popular (53) · Freshness: recent (77) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Jul 2026</sub>

**Code-review agent that comments on pull requests and staged diffs.**

Shippie runs an agent loop on the flue framework and pi that reads a diff, explores the codebase with developer tools, and posts review comments on issues such as exposed secrets, slow code and unhandled edge cases. It runs as a GitHub Action, locally via `npx shippie review` on staged changes, in GitLab CI, or on Node and Cloudflare. It can also act as an MCP client.

- **+** Runs as a GitHub Action, GitLab CI job, local CLI, Node server or Cloudflare deployment
- **+** Supports Anthropic, OpenAI, OpenRouter and Cloudflare Workers AI providers
- **+** Acts as an MCP client to reach browser, observability and docs tools
- **+** Reads AGENTS.md, CLAUDE.md and Agent Skills; `/shippie review` comment triggers it on demand
- **−** Requires a hosted provider API key; no local model support is documented
- **−** GitHub Action needs a full checkout (fetch-depth: 0) and PR write permissions
- **−** Local mode reviews only staged changes (git diff --cached)
- **−** Depends on the flue and pi frameworks; development needs Node >= 22.19

<sub>no GPU · Docker · Needs Anthropic, OpenAI, OpenRouter or Cloudflare Workers AI API key, Node >= 22.19, GitHub Actions or GitLab CI (optional) · Models: Anthropic, OpenAI, OpenRouter, Cloudflare Workers AI · [Repo](https://github.com/mattzcarey/shippie) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shippie/)</sub>

<a name="jev-review"></a>
### #&#8288;83 [devagrawal09/jev-review](https://github.com/devagrawal09/jev-review) <sub>score [35](../README.md#-how-we-rank "Score 35/100. Adoption: niche (22) · Freshness: active (96) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 712 · MIT · Sep 2026</sub>

**Reviews Git diffs or whole codebases through staged TypeSafe Jev model calls.**

Jev Review is a TypeScript experiment that reviews the current Git diff or every non-ignored source file in a scope. It chains small structured model calls (file profiling, evidence selection, mechanism classification, severity scoring, reviewer routing) with thresholds applied in code. Reports are saved to a local dashboard on 127.0.0.1:4317. Model calls go through the TypeSafe API and need an API key.

- **+** Separate entry points for diff review and full-codebase scan
- **+** Orchestration and thresholds live in code; model calls handle bounded judgments
- **+** Uses changed or related tests as context when judging test gaps
- **+** Dashboard binds to 127.0.0.1 and never serves environment files
- **−** Requires a TypeSafe API key; no other model provider is documented
- **−** No compiler diagnostics, static analyzers or repository indexing integration
- **−** Runs as a CLI on a local repo; no CI or pull request integration described
- **−** README calls it an experiment; findings are review prompts, not proof of defects

<sub>no GPU · Needs Node.js 24+, Git, TypeSafe API key · Models: TypeSafe Jev · port 4317 · [Repo](https://github.com/devagrawal09/jev-review) · [🌐 Site ↗](https://typesafe.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/jev-review/)</sub>

<a name="unclecheng-li-deepsec"></a>
### #&#8288;84 [unclecheng-li/deepsec](https://github.com/unclecheng-li/deepsec) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (16) · Freshness: active (91) · Maintenance: weak (5) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 529 · MIT · Aug 2026</sub>

**Code security scanner and scoped pentest engine with CLI, Rust TUI and IDE plugins.**

DeepSec combines Shield, a three-layer scanner for AI-generated code (regex and entropy, Tree-sitter AST, optional LLM analysis), with Spear, an automated pentest engine that wraps tools like nmap, nuclei and sqlmap. It ships a Python CLI, a Rust ratatui terminal workbench, VSCode and JetBrains plugins, and an MCP server. Spear only runs against targets listed in a scope.json allowlist.

- **+** L1 and L2 scans run offline; L3 LLM analysis is opt-in
- **+** Outputs text, JSON, SARIF, Markdown or HTML reports for CI use
- **+** Spear refuses targets outside the scope allowlist and blocks private and loopback ranges
- **+** Supports 13+ LLM providers, including Ollama and a custom base URL
- **−** Spear signature checking is ignored by default; authorization is only a target allowlist
- **−** Multi-language codebase (Python, Rust, TypeScript, Kotlin) makes full builds heavy
- **−** README reports only 23 Python tests passing, thin coverage for a 43k-line core
- **−** Spear depends on separately installed external tools such as nmap and nuclei

<sub>Docker + Compose · Needs Python 3.10+, LLM API key (for L3), nmap, nuclei, sqlmap and other pentest tools (for Spear), Rust toolchain (optional, TUI build) · Models: DeepSeek, Anthropic Claude, OpenAI, Ollama, Zhipu GLM · [Repo](https://github.com/unclecheng-li/deepsec) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/unclecheng-li-deepsec/)</sub>

<a name="vet"></a>
### #&#8288;85 [vet](https://github.com/imbue-ai/vet) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (12) · Freshness: active (96) · Maintenance: weak (6) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 473 · AGPL-3.0 · Sep 2026</sub>

**LLM-based reviewer for code diffs and coding agent conversations.**

Vet snapshots a git repo and its diff, optionally takes a goal and an agent conversation, runs LLM checks, then filters and deduplicates the findings into a list of issues. It runs as a Python CLI, as an agent skill for Claude Code, Codex and OpenCode, or as a GitHub Action that posts PR reviews. Models come from your own API keys or OpenAI-compatible endpoints.

- **+** Checks both the diff and whether the agent's actions match the user's stated goal
- **+** Exit code 10 for issues found and text, json, github output suit CI gating
- **+** Custom OpenAI-compatible providers via models.json; requests go straight to your provider
- **+** Per-issue-code guides can be prefixed, suffixed or replaced through guides.toml
- **−** AGPL-3.0 license may block use in some corporate environments
- **−** Needs an LLM API key or an Anthropic/OpenAI subscription via --agentic; no local-only mode
- **−** --history-loader runs a shell command as the current user, so configs need review
- **−** Skill installer is a curl-pipe-to-bash script

<sub>no GPU · Needs Python, git, LLM provider API key (Anthropic by default) · Models: Anthropic, OpenAI, Gemini, OpenAI-compatible endpoints, Claude Code, Codex, OpenCode via --agentic · [Repo](https://github.com/imbue-ai/vet) · [🌐 Site ↗](https://imbue.com/product/vet/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vet/)</sub>

<a name="genai-code-review"></a>
### #&#8288;86 [genai-code-review](https://github.com/cirolini/genai-code-review) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: niche (7) · Freshness: active (98) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 373 · MIT · Sep 2026</sub>

**GitHub Action that posts a capped number of LLM review comments on pull requests.**

Reviews pull request diffs with an LLM (Gemini, OpenAI, Anthropic, or any OpenAI-compatible server) and posts inline comments as one grouped review plus a sticky summary. Findings are ranked by severity and capped by `max_comments` (default 5); held-back findings and unreviewed files are listed in the summary. Setup is one workflow file with no checkout step.

- **+** Comment budget: ranks by severity, posts top 5 by default, lists suppressed findings
- **+** Summary reports ignored, oversized and truncated files, and incremental-run scope
- **+** Works with Ollama, vLLM, Azure OpenAI and OpenRouter via openai-compatible provider
- **+** Diff fenced as untrusted data; config read from base branch, not the PR
- **−** Panel mode (two providers, merged) is experimental and never run against two live providers
- **−** OpenAI cannot be the second panel member due to an env override
- **−** Fork PRs get no secrets under pull_request, so reviews do not run there
- **−** Sends diffs to the configured provider unless you self-host the model

<sub>no GPU · Docker · Needs GitHub Actions, LLM provider API key (Gemini, OpenAI or Anthropic) or OpenAI-compatible server · Models: Gemini, OpenAI, Anthropic, OpenAI-compatible (Ollama, vLLM, Azure OpenAI, OpenRouter, Together) · [Repo](https://github.com/cirolini/genai-code-review) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/genai-code-review/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-vibe-coding/issues/new/choose).</sub>
