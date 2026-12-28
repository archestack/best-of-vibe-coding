# 💳 SaaS and app starters reviews · Best of Vibe Coding

Product boilerplates with auth, billing and a database wired in and AI built in, plus mobile and browser-extension starters. Back to the [leaderboard](../README.md#-saas-and-app-starters).

<sub>🌐 Also on the web: [SaaS and app starters on archestack.com](https://archestack.com/best-of-vibe-coding/saas-with-ai/), each project on its own page.</sub>

<a name="tabler"></a>
### 🥇 [tabler](https://github.com/tabler/tabler) <sub>score [97](../README.md#-how-we-rank "Score 97/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 42k · MIT · Dec 2026</sub>

**Bootstrap 5 admin dashboard UI kit with layouts, components and demo pages.**

Tabler is an HTML/CSS/JS UI kit on Bootstrap 5 for admin panels and dashboards, shipped as the @tabler/core npm package or via CDN. It includes over 120 demo pages, dark mode, RTL stylesheets, Sass and TypeScript sources, and more than 20 bundled plugins. It has no AI features, though the README mentions an installable skill for coding agents.

- **+** Plain HTML and CSS, with setup guides for React, Vue, Angular, Laravel, Django and others
- **+** Over 120 demo pages: dashboards, forms, tables, auth screens, error pages
- **+** Dark mode on every component and RTL version of every stylesheet
- **+** Sass sources and TypeScript types included for theme customization
- **−** UI only: no backend, auth logic, billing or database, and no built-in AI features
- **−** Needs recent browsers: Chrome 123, Firefox 128, Safari 17.5 minimum
- **−** Bundled ApexCharts is dual-licensed; revenue above $2M needs a paid license
- **−** Not a fit for the AI-starter list's usual scope; the agent skill is a side feature

<sub>TypeScript · Needs Bootstrap 5 (bundled), Node.js and pnpm (for local development) · Docker · [Repo](https://github.com/tabler/tabler) · [▶️ Demo ↗](https://preview.tabler.io) · [📖 Docs ↗](https://docs.tabler.io) · [🌐 Site ↗](https://tabler.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tabler/)</sub>

<a name="twenty"></a>
### 🥈 [twenty](https://github.com/twentyhq/twenty) <sub>score [96](../README.md#-how-we-rank "Score 96/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 63k · custom license · Dec 2026</sub>

**Open-source CRM where objects, fields and views are defined as code.**

Twenty is a CRM built on NestJS, React, PostgreSQL and Redis (BullMQ for jobs). Teams extend it by scaffolding an app with the `twenty` CLI, declaring objects, fields and views in TypeScript, and publishing it to a workspace. It also includes workflows, AI agents and chat, and can be used on the hosted cloud or self-hosted.

- **+** Data model defined in TypeScript with defineObject, versioned like the rest of your code
- **+** CLI flow: `twenty app init`, then `twenty app publish --private` to a workspace
- **+** Ships official agent skills for Claude Code, Codex and Cursor to help build apps
- **+** Documented Docker Compose self-hosting alongside a hosted cloud option
- **−** Full CRM product, not a minimal starter; the codebase is a large Nx monorepo
- **−** Requires running PostgreSQL and Redis when self-hosting
- **−** License is not identified by the detector (NOASSERTION); check the repo's LICENSE before commercial use
- **−** Agent skills are published from a branch that may not exist until the first publish

<sub>TypeScript · Needs PostgreSQL, Redis · [Repo](https://github.com/twentyhq/twenty) · [📖 Docs ↗](https://docs.twenty.com) · [🌐 Site ↗](https://twenty.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/twenty/)</sub>

<a name="astryx"></a>
### 🥉 [astryx](https://github.com/meta/astryx) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 38k · MIT · Dec 2026</sub>

**React 19 design system with 150+ components, themes and a CLI for agents.**

Astryx is a React component library from Meta with 150+ typed, accessible components, seven ready-made themes, dark mode and page templates. Styles are authored in StyleX but shipped as pre-built CSS, so consumers need no build plugin and can override with className (Tailwind, CSS modules, plain CSS). A CLI exposes component docs, scaffolding, themes and codemods so coding assistants and people use the same reference. Currently in beta.

- **+** Ships pre-built CSS; no build plugin, PostCSS or Babel config required
- **+** Themes are CSS custom property overrides, so no forking or wrapping components
- **+** Swizzle ejects a component's full source into your project
- **+** CLI provides component docs and scaffolding for both developers and AI assistants
- **−** Beta status; APIs may change before a stable release
- **−** Requires React 19 or later
- **−** Chart packages are published only under the @canary npm tag
- **−** Not an app starter: no auth, billing or database included

<sub>TypeScript · Needs React 19+, @stylexjs/stylex, Node 22+ and pnpm 11 (contributors) · [Repo](https://github.com/meta/astryx) · [▶️ Demo ↗](https://astryx.atmeta.com/sandbox/) · [📖 Docs ↗](https://astryx.atmeta.com) · [🌐 Site ↗](https://astryx.atmeta.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/astryx/)</sub>

<a name="bagisto"></a>
### #&#8288;4 [bagisto](https://github.com/bagisto/bagisto) <sub>score [94](../README.md#-how-we-rank "Score 94/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 29k · MIT · Dec 2026</sub>

**Laravel and Vue.js eCommerce and multi-vendor marketplace platform.**

Bagisto is a PHP eCommerce platform built on Laravel and Vue.js for single-vendor stores, B2B commerce and multi-vendor marketplaces. It installs with or without Composer, and the Docker images ship with migrations and seed data preloaded for MySQL, MariaDB or PostgreSQL behind Nginx, Apache or OpenLiteSpeed. Headless (Next.js) and Flutter mobile apps are separate repositories.

- **+** Docker images for Nginx, Apache or OpenLiteSpeed with MySQL 8.0, MariaDB 10.11 or PostgreSQL 16
- **+** Set DB_HOST to an external server to skip the bundled database
- **+** MIT license, with a free live demo and 200+ extensions in a marketplace
- **+** Separate Next.js headless storefront and Flutter mobile app repositories
- **−** AI is only a suggested LLM integration, with no built-in AI features in the core
- **−** Marketplace, B2B, multi-tenant and POS are separate add-ons, not clearly part of the core
- **−** Requires PHP, Composer and a database stack, heavier than a single-binary tool
- **−** Not an AI project, so it fits this list only loosely

<sub>PHP · Needs PHP, Composer, MySQL, MariaDB or PostgreSQL · env example file · [Repo](https://github.com/bagisto/bagisto) · [▶️ Demo ↗](https://demo.bagisto.com/) · [📖 Docs ↗](https://devdocs.bagisto.com/) · [🌐 Site ↗](https://bagisto.com/en/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/bagisto/)</sub>

<a name="heroui"></a>
### #&#8288;5 [heroui](https://github.com/heroui-inc/heroui) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (94) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 31k · Apache-2.0 · Dec 2026</sub>

**React component library on React Aria and Tailwind CSS v4.**

HeroUI (formerly NextUI) is a React component library that pairs React Aria accessibility primitives with Tailwind CSS v4 styling. It uses a compound component API such as Card.Header and Card.Content, needs no Provider wrapper, and targets React 19 and Next.js. It also publishes an MCP server (@heroui/react-mcp), llms.txt and agent skills for AI coding tools.

- **+** Built on React Aria for keyboard, focus and screen-reader behavior
- **+** Tailwind CSS v4 styling with no CSS-in-JS runtime
- **+** No Provider wrapper; per-component subpath imports available
- **+** Ships MCP server, llms.txt, AGENTS.md download and agent skills
- **−** UI library only; no auth, billing, database or AI features included
- **−** React and Tailwind v4 only; no support for other frameworks
- **−** v3 API differs from v2, so older NextUI code needs migration
- **−** Not copy-paste source like shadcn/ui; customization goes through the library

<sub>TypeScript · Needs React 19, Tailwind CSS v4 · [Repo](https://github.com/heroui-inc/heroui) · [📖 Docs ↗](https://heroui.com/docs/react/getting-started/quick-start) · [🌐 Site ↗](https://heroui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/heroui/)</sub>

<a name="polar"></a>
### #&#8288;6 [polar](https://github.com/polarsource/polar) <sub>score [93](../README.md#-how-we-rank "Score 93/100. Adoption: widely used (82) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · Apache-2.0 · Dec 2026</sub>

**Billing and merchant-of-record platform with usage metering and subscriptions.**

Polar is a billing backend for software products, supporting usage-based billing, subscriptions, seats, credits, trials and discounts. It acts as merchant of record, handling receipts, customer accounts, dunning, sales tax and VAT. The stack is a Python FastAPI API with a Next.js dashboard, exposed through a public API, webhooks and JS and Python SDKs.

- **+** Meters events such as tokens, API calls, agent runs and GPU seconds
- **+** Merchant of record handles sales tax, VAT, receipts and dunning
- **+** Public API, webhooks and official JavaScript and Python SDKs
- **+** Apache-2.0 licensed; built on FastAPI, SQLAlchemy, Dramatiq and Next.js
- **−** Hosted service charges 3.4% to 5% plus a fixed fee per transaction
- **−** README has no self-hosting steps; DEVELOPMENT.md covers dev setup only
- **−** No Docker or compose files detected in the repository
- **−** Full platform codebase, not a small starter to fork and customize

<sub>Python · Needs IPinfo, Sentry · Docker · env example file · [Repo](https://github.com/polarsource/polar) · [📖 Docs ↗](https://polar.sh/docs) · [🌐 Site ↗](https://polar.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/polar/)</sub>

<a name="adminlte"></a>
### #&#8288;7 [adminlte](https://github.com/colorlibhq/adminlte) <sub>score [92](../README.md#-how-we-rank "Score 92/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 46k · MIT · Dec 2026</sub>

**Bootstrap 5.3 admin dashboard template in vanilla JavaScript, no jQuery.**

AdminLTE 4 is an HTML/CSS/TypeScript admin dashboard template built on Bootstrap 5.3.8 with no jQuery. It ships dark mode, RTL support and demo pages such as Calendar, Kanban, Chat, Mailbox and Tabulator data tables. Separate repositories provide React/Next.js, Vue/Nuxt, Angular, Laravel, Django, Symfony, ASP.NET and Drupal editions. It has no AI features, so it fits this list only as a UI starter.

- **+** Installs via CDN, npm or Composer; the CDN path needs no build step
- **+** Dark mode uses Bootstrap's native data-bs-theme attribute; RTL is included
- **+** Official editions for React, Vue, Angular, Laravel, Django, Symfony, ASP.NET and Drupal
- **+** Demo pages cover Calendar, Kanban, Chat, File Manager, Mailbox, Wizard and invoices
- **−** UI template only: no auth, billing, database or backend, and no AI features
- **−** v4 breaks v3: renamed classes and data attributes, bundled plugins/ folder removed
- **−** Demo pages must be excluded from production deploys to avoid exposing examples
- **−** Premium templates are promoted in the README; some pages and editions are paid elsewhere

<sub>Astro · Needs Bootstrap 5.3, Node.js 22.22.3+ / 24.16.0+ / 26.3.0+ and npm 10+ (to develop AdminLTE itself) · [Repo](https://github.com/colorlibhq/adminlte) · [▶️ Demo ↗](https://adminlte.io/themes/v4/) · [📖 Docs ↗](https://adminlte.io/themes/v4/docs/introduction.html) · [🌐 Site ↗](https://adminlte.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/adminlte/)</sub>

<a name="reflex"></a>
### #&#8288;8 [reflex](https://github.com/reflex-dev/reflex) <sub>score [92](../README.md#-how-we-rank "Score 92/100. Adoption: widely used (93) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 29k · Apache-2.0 · Dec 2026</sub>

**Python framework for building full-stack web apps without writing JavaScript.**

Reflex lets you write both the frontend UI and backend logic of a web app in Python. State lives in classes with event handlers, and the dev server runs at localhost:3000 with fast refresh. The README's example calls an OpenAI image model from an async event handler.

- **+** UI, state and event handlers all written in Python, no JavaScript required
- **+** Fast refresh in the dev server shows code changes on save
- **+** Installs from PyPI and starts with uv: init, then run
- **+** Optional Agent Toolkit connects MCP and Skills to coding assistants
- **−** General web framework, not an AI starter; no built-in auth, billing or database described
- **−** Ships no Docker or compose files in the detected repo facts
- **−** AI Builder and app hosting are separate hosted offerings
- **−** Architecture details are on an external page, not in the README

<sub>Python, OpenAI image generation (example only) · Needs uv · [Repo](https://github.com/reflex-dev/reflex) · [📖 Docs ↗](https://reflex.dev/docs/getting-started/introduction) · [🌐 Site ↗](https://reflex.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/reflex/)</sub>

<a name="quasar"></a>
### #&#8288;9 [quasar](https://github.com/quasarframework/quasar) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 27k · MIT · Dec 2026</sub>

**Vue.js framework for web, mobile, desktop and extension apps from one codebase.**

Quasar is a Vue.js framework with a component library and a Vite-based CLI. One codebase can target SPAs, SSR, SSG, PWAs, browser extensions, hybrid mobile apps and Electron apps. The README says its docs and API can be read offline by AI coding agents and lists an @quasar/mcp package. It is a general UI framework, not an AI starter with auth or billing.

- **+** One codebase targets SPA, SSR, SSG, PWA, browser extension, mobile and Electron
- **+** Official create-quasar scaffolder and Vite integration via @quasar/app-vite
- **+** Docs and API readable offline by coding agents, plus an @quasar/mcp package
- **+** MIT license, with separate CI test workflows per package
- **−** No built-in auth, billing, database or model integration
- **−** Tied to Vue.js; not usable with React or other frameworks
- **−** AI support is limited to docs and an MCP package, with no LLM features
- **−** Fits the SaaS and app starters category only loosely; it is a UI framework

<sub>JavaScript · Needs Node.js, Vue.js, Vite · [Repo](https://github.com/quasarframework/quasar) · [📖 Docs ↗](https://quasar.dev) · [🌐 Site ↗](https://quasar.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/quasar/)</sub>

<a name="next-js-boilerplate"></a>
### #&#8288;10 [next-js-boilerplate](https://github.com/ixartz/next-js-boilerplate) <sub>score [91](../README.md#-how-we-rank "Score 91/100. Adoption: widely used (85) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · MIT · Dec 2026</sub>

**Next.js 16 starter with Clerk auth, Drizzle ORM, Tailwind 4 and tooling.**

A clone-and-edit Next.js App Router starter in TypeScript with Tailwind CSS 4, Clerk authentication, and Drizzle ORM on PostgreSQL (PGlite locally, Neon suggested for production). It also wires in next-intl i18n, Vitest, Playwright, Storybook, Sentry, LogTape and Arcjet. It includes no AI features beyond agent instruction files and CodeRabbit review.

- **+** Runs locally with embedded PGlite database, no Docker or extra setup
- **+** Broad dev tooling preconfigured: Vitest, Playwright, Storybook, Commitlint, Knip, i18n-check
- **+** Drizzle ORM supports PostgreSQL, SQLite and MySQL, with migration scripts
- **+** Includes instruction files for Claude Code, Codex, Cursor, OpenCode and Copilot
- **−** Auth depends on a hosted Clerk account and API keys
- **−** No billing; Stripe, teams, RBAC and shadcn UI are in the paid Pro kit
- **−** No built-in AI features such as chat or model calls
- **−** Many sponsor-linked services (Sentry, Arcjet, Crowdin, Better Stack) to configure or strip out

<sub>TypeScript · Needs Node.js 24+, npm, Clerk, PostgreSQL (PGlite locally, Neon optional), Sentry, Crowdin, Arcjet · GitHub template · ⚠️ .env file committed · sign-in: Clerk · [Repo](https://github.com/ixartz/next-js-boilerplate) · [▶️ Demo ↗](https://demo.nextjs-boilerplate.com) · [🌐 Site ↗](https://nextjs-boilerplate.com/pro-saas-starter-kit) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-js-boilerplate/)</sub>

<a name="next-js"></a>
### #&#8288;11 [next.js](https://github.com/vercel/next.js) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (100) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 144k · MIT · Dec 2026</sub>

**React framework for full-stack web apps with Rust-based build tooling.**

Next.js is a React framework for building full-stack web applications, extending current React features and using Rust-based JavaScript tooling for builds. This repository is the framework itself, not an AI starter. It is the base that many AI web app templates build on.

- **+** Full documentation, a Learn course and a showcase of production sites
- **+** Rust-based tooling is used for builds
- **+** MIT license, with a recent release and recent commits
- **+** GitHub Discussions, Discord and a bug bounty program
- **−** Framework only: no built-in AI features, auth, billing or database
- **−** README gives no install steps, version requirements or feature list
- **−** Not an AI project; relevant here only as a dependency of starters
- **−** README does not describe hosting or deployment options

<sub>JavaScript · Needs React · [Repo](https://github.com/vercel/next.js) · [📖 Docs ↗](https://nextjs.org/docs) · [🌐 Site ↗](https://nextjs.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-js/)</sub>

<a name="wails"></a>
### #&#8288;12 [wails](https://github.com/wailsapp/wails) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 37k · MIT · Dec 2026</sub>

**Framework for building desktop apps with a Go backend and web frontend.**

Wails packages Go code and an HTML/JS/CSS frontend into a single desktop binary, using the operating system's native webview instead of an embedded browser. A CLI handles project creation, compilation and bundling, and Go methods can be called from JavaScript with generated TypeScript definitions. It has no AI features; it is a general desktop app framework and fits this list only loosely.

- **+** Uses native rendering engines, so no bundled browser as in Electron
- **+** Auto-generated TypeScript definitions for Go structs and methods
- **+** Works with any frontend stack, with pre-built project templates
- **+** Native dialogs, menus, dark/light mode and window translucency effects
- **−** No AI, model or agent functionality; off-topic for this list
- **−** Backend must be written in Go
- **−** Two active versions (v2 and v3) with separate install paths and docs

<sub>Go · Needs Go toolchain · [Repo](https://github.com/wailsapp/wails) · [📖 Docs ↗](https://v2.wails.io/) · [🌐 Site ↗](https://wails.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/wails/)</sub>

<a name="sink"></a>
### #&#8288;13 [sink](https://github.com/miantiao-me/sink) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.4k · AGPL-3.0 · Dec 2026</sub>

**Link shortener with analytics that runs on Cloudflare Workers.**

Sink is a Nuxt 4 link shortener deployed to Cloudflare Workers. Links live in D1 with a Workers KV read cache, and click analytics go to Workers Analytics Engine. It supports custom slugs, expiry, passwords, device and country routing, QR codes, JSON import/export, and a built-in MCP endpoint at /api/mcp. Workers AI can optionally generate slugs and OpenGraph metadata.

- **+** No server to run: D1, KV and Analytics Engine on Cloudflare handle storage and stats
- **+** Per-link expiry, passwords, device/country routing and social preview overrides
- **+** Built-in MCP endpoint exposes link management and analytics tools over HTTP
- **+** Public demo, API reference and docs site are available
- **−** Tied to Cloudflare; no Docker image or non-Cloudflare deployment in this repo
- **−** Aimed at individuals and small teams; multi-user is pointed to the paid S.EE service
- **−** AGPL-3.0 license imposes source-sharing obligations on modified network deployments
- **−** Cloudflare Pages deployment is deprecated in favor of Workers

<sub>TypeScript, Cloudflare Workers AI (optional) · Needs Cloudflare Workers, Cloudflare D1, Cloudflare Workers KV, Cloudflare Workers Analytics Engine, Cloudflare R2 (optional), Cloudflare Workers AI (optional) · env example file · [Repo](https://github.com/miantiao-me/sink) · [▶️ Demo ↗](https://sink.cool/dashboard) · [📖 Docs ↗](https://docs.sink.cool) · [🌐 Site ↗](https://sink.cool) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/sink/)</sub>

<a name="dotnet-starter-kit"></a>
### #&#8288;14 [dotnet-starter-kit](https://github.com/fullstackhero/dotnet-starter-kit) <sub>score [90](../README.md#-how-we-rank "Score 90/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.9k · MIT · Dec 2026</sub>

**.NET 10 multi-tenant SaaS starter with two React 19 front-ends.**

A modular .NET 10 monolith using vertical slices, Minimal APIs, Mediator CQRS and EF Core on PostgreSQL, scaffolded as full source through the `fsh` CLI or `dotnet new`. It includes Identity, multitenancy (Finbuckle), billing, files, webhooks, auditing and chat modules, plus admin and tenant React apps. Local runs are orchestrated with .NET Aspire; deployment uses Docker Compose or Terraform for AWS.

- **+** Scaffolds detached source with project references, no hidden NuGet runtime to eject from
- **+** Multitenancy, JWT/Identity, billing, auditing, webhooks and Hangfire jobs already wired
- **+** 1,600+ backend tests plus NetArchTest rules enforcing module boundaries
- **+** One command starts API, both React apps, Postgres, Valkey and RustFS via Aspire
- **−** No AI or model integration is described; the kit is a general SaaS base
- **−** Requires .NET 10 SDK, Docker and Node 20.19+ or 22.13+ locally
- **−** PostgreSQL only; no other database is listed
- **−** Stack is heavy for small projects: Valkey, S3 storage, Hangfire and Aspire

<sub>C# · Needs PostgreSQL, Valkey, RustFS (S3-compatible), Docker, .NET 10 SDK, Node.js · GitHub template · [Repo](https://github.com/fullstackhero/dotnet-starter-kit) · [📖 Docs ↗](https://fullstackhero.net/docs/getting-started/introduction/) · [🌐 Site ↗](https://fullstackhero.net) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/dotnet-starter-kit/)</sub>

<a name="react-admin"></a>
### #&#8288;15 [react-admin](https://github.com/marmelab/react-admin) <sub>score [89](../README.md#-how-we-rank "Score 89/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 27k · MIT · Dec 2026</sub>

**React framework for CRUD admin apps on top of REST or GraphQL APIs.**

react-admin is a TypeScript library of React components and hooks for building browser-based admin and back-office apps. It uses Material UI, react-hook-form, react-router and react-query, and talks to any API through swappable Data Providers (more than 45 adapters listed). It has no AI features, so it fits this list only as a general app starter.

- **+** Data Provider adapters: 45+ listed, and a custom one is described as a matter of hours
- **+** Ships list, edit and create views, forms, auth hooks, i18n, roles and rich text editor
- **+** Any component can be replaced, including swapping Material UI for Bootstrap
- **+** Demo apps with source: e-commerce, CRM, helpdesk, blog, plus a tutorial
- **−** No AI features, so it does not match the theme of this list
- **−** Default UI is tied to Material UI
- **−** Library only: no backend, auth server or database is included
- **−** Commercial support is sold through a paid Enterprise Edition

<sub>TypeScript · Needs React, Material UI, react-hook-form, react-router, react-query, a REST or GraphQL API · env example file · [Repo](https://github.com/marmelab/react-admin) · [▶️ Demo ↗](https://marmelab.com/react-admin-demo/) · [📖 Docs ↗](https://marmelab.com/react-admin/documentation.html) · [🌐 Site ↗](https://marmelab.com/react-admin/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/react-admin/)</sub>

<a name="gentelella"></a>
### #&#8288;16 [gentelella](https://github.com/colorlibhq/gentelella) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · MIT · Nov 2026</sub>

**Vanilla JS and SCSS admin dashboard template with 58 static pages.**

Gentelella v4 is an admin dashboard template built with vanilla ES2022, SCSS and Vite 8, with no Bootstrap, jQuery or SPA framework. It ships 58 HTML pages covering dashboards, auth screens, forms, DataTables, 20 ECharts variants, inbox, kanban, calendar and e-commerce views, plus dark mode, RTL and PWA support. It has no AI features of its own beyond helper files for Claude Code, Cursor and Copilot.

- **+** No Bootstrap, jQuery or framework runtime; 3 production dependencies
- **+** 58 prebuilt pages including inbox, kanban, file manager and 4 dashboard variants
- **+** Builds to static files deployable to any static host, with subpath support
- **+** Ships CLAUDE.md, Cursor rules, Copilot instructions and AGENTS.md for AI tools
- **−** Front-end only: no real auth, billing or database; data is seeded or via ?api=1 adapter
- **−** No AI functionality in the template; category fit is loose
- **−** Not tied to React, Vue or Svelte; other stacks need separate paid templates
- **−** Only a Laravel edition is listed as a framework port

<sub>HTML · Needs Node.js, npm, Google Fonts (Inter) · [Repo](https://github.com/colorlibhq/gentelella) · [▶️ Demo ↗](https://preview.colorlib.com/theme/gentelella/) · [📖 Docs ↗](https://gentelella.colorlib.com/docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/gentelella/)</sub>

<a name="wasp"></a>
### #&#8288;17 [wasp](https://github.com/wasp-lang/wasp) <sub>score [88](../README.md#-how-we-rank "Score 88/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 19k · MIT · Dec 2026</sub>

**Full-stack framework that generates React, Node.js and Prisma apps from a spec.**

Wasp is a Rails-like framework for React, Node.js (Express) and Prisma. You describe routes, pages, auth, queries and actions in a main.wasp.ts spec, and the compiler generates the front end, back end and deployment code. It includes auth, client-server RPC, jobs and email sending, and offers official plugins for AI coding agents.

- **+** Declarative spec covers routes, auth, queries and actions in one file
- **+** Built-in auth, RPC, jobs and email sending
- **+** Generated code is viewable in .wasp/ and deployable to any provider
- **+** Official agent plugins for Cursor, Claude Code and similar tools
- **−** Supports only React, Express and Prisma; other stacks are future plans
- **−** Declared beta; changes between versions are expected
- **−** Adds a spec layer on top of the stack that you must learn
- **−** Not an AI starter itself; no LLM integration described in the README

<sub>TypeScript · Needs Node.js, Prisma · [Repo](https://github.com/wasp-lang/wasp) · [📖 Docs ↗](https://wasp.sh/docs) · [🌐 Site ↗](https://wasp.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/wasp/)</sub>

<a name="eladmin"></a>
### #&#8288;18 [eladmin](https://github.com/elunez/eladmin) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (90) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 22k · Apache-2.0 · Dec 2026</sub>

**Spring Boot and Vue admin panel with RBAC and code generator.**

ELADMIN is a front/back-separated admin system built on Spring Boot 2.7.18, Spring Data JPA, Spring Security, JWT, Redis and a Vue frontend (separate eladmin-web repo). It covers user, role, menu, department, dictionary and log management, Quartz jobs, and a generator that emits CRUD code for backend and frontend. It has no AI features; it is a conventional admin boilerplate.

- **+** Code generator produces front and back CRUD code
- **+** Interface-level and data-level permissions via annotations, plus Redis rate limiting
- **+** Bundled Quartz jobs, Druid SQL monitor, S3-compatible storage, Alipay and email
- **+** Live demo and docs site available
- **−** No AI functionality; fits this list only as a generic app boilerplate
- **−** README and docs are in Chinese only
- **−** Last release is 2023-07-05; Spring Boot 2.7 is end-of-life
- **−** Frontend is in a separate repo; no Docker or compose files

<sub>Java · Needs Redis, Java, Vue frontend (eladmin-web), JWT_BASE64_SECRET env var for prod · [Repo](https://github.com/elunez/eladmin) · [▶️ Demo ↗](https://eladmin.vip/demo) · [📖 Docs ↗](https://eladmin.vip) · [🌐 Site ↗](https://eladmin.vip) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/eladmin/)</sub>

<a name="nuxt-ui"></a>
### #&#8288;19 [nuxt/ui](https://github.com/nuxt/ui) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (77) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.2k · MIT · Dec 2026</sub>

**Accessible Vue component library for Nuxt and Vite, built on Reka UI and Tailwind.**

Nuxt UI is a library of typed Vue components built on Reka UI, Tailwind CSS and Tailwind Variants. It installs as a Nuxt module or as a Vite plugin in plain Vue apps. The README links ten starter templates (landing, docs, SaaS, dashboard, chat, editor, calendar and others), and the chat template uses the Vercel AI SDK with GitHub auth and persistent history.

- **+** Works as a Nuxt module or as a Vite plugin in plain Vue apps
- **+** Ten official starter templates, including dashboard, SaaS, chat and editor
- **+** Built on Reka UI primitives and Tailwind Variants for accessibility and theming
- **+** Ships an AGENTS.md describing component structure and conventions for AI coding agents
- **−** Requires Tailwind CSS; no option to use it without Tailwind
- **−** Vue and Nuxt only; no React or other framework support
- **−** AI features are limited to the chat template; the core library is general UI
- **−** Major versions live on separate branches (v2, v3, v4), so upgrades need migration

<sub>TypeScript · Needs Vue, Tailwind CSS, Reka UI, Nuxt or Vite · [Repo](https://github.com/nuxt/ui) · [📖 Docs ↗](https://ui.nuxt.com/docs/getting-started/installation/nuxt) · [🌐 Site ↗](https://ui.nuxt.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nuxt-ui/)</sub>

<a name="wave"></a>
### #&#8288;20 [wave](https://github.com/thedevdojo/wave) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (76) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.5k · MIT · Dec 2026</sub>

**Laravel SaaS framework with auth, billing, roles, blog and themes.**

Wave is a Laravel-based SaaS framework that ships the common product pieces: authentication, user profiles, impersonation, billing with subscription plans, roles and permissions, notifications, an API and an admin panel. It also includes a blog, changelog, pages, themes and plugins. The README does not mention built-in AI features, so any AI functionality would be added by the developer.

- **+** Auth, billing, subscription plans and roles/permissions are included out of the box
- **+** Ships admin panel, API, blog, changelog and user impersonation
- **+** Theme and plugin system, with a live demo that previews themes
- **+** MIT licensed, with documentation and an automated installer
- **−** No AI features described in the README; they must be added yourself
- **−** Requires a PHP and Laravel stack
- **−** Video course and premium content sit behind a paid DevDojo Pro subscription

<sub>PHP · Needs PHP, Laravel · env example file · [Repo](https://github.com/thedevdojo/wave) · [▶️ Demo ↗](https://devdojo.com/wave/demo) · [📖 Docs ↗](https://devdojo.com/wave/docs) · [🌐 Site ↗](https://devdojo.com/wave) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/wave/)</sub>

<a name="adminator-admin-dashboard"></a>
### #&#8288;21 [adminator-admin-dashboard](https://github.com/puikinsh/adminator-admin-dashboard) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: popular (68) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.7k · MIT · Dec 2026</sub>

**Vanilla-JS admin dashboard template with CSS-variable theming and dark mode.**

Adminator 4 is a static admin dashboard template with 18 pages (dashboard, email, calendar, chat, data table, auth, error pages). It uses no jQuery or Bootstrap: one SCSS token system drives light and dark themes, and a single Shell.js renders the sidebar, topbar and footer. It contains no AI features and no backend, auth logic or billing.

- **+** No jQuery or Bootstrap; v4.2.0 ships 130 KB JS+CSS on every page
- **+** Dark mode via one data-theme attribute; Chart.js, FullCalendar, jsvectormap re-render
- **+** Nav items live in one NAV array in Shell.js, so adding a page is four steps
- **+** MIT license; also published on npm with prebuilt dist/ and served via jsDelivr
- **−** Front-end only: no backend, database, real auth or billing, only demo pages
- **−** No AI functionality, so it fits this list only loosely
- **−** v4 is a rewrite; v3 users must migrate or stay on the legacy-v3 branch
- **−** README promotes paid DashboardPack templates for advanced features and support

<sub>JavaScript · Needs Node.js 22.22.2+, npm 10+ · [Repo](https://github.com/puikinsh/adminator-admin-dashboard) · [▶️ Demo ↗](https://preview.colorlib.com/theme/adminator/index.html) · [📖 Docs ↗](https://adminator.colorlib.com/docs/) · [🌐 Site ↗](https://adminator.colorlib.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/adminator-admin-dashboard/)</sub>

<a name="yudao-cloud"></a>
### #&#8288;22 [yudao-cloud](https://github.com/yunaiv/yudao-cloud) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: healthy (98) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 20k · MIT · Dec 2026</sub>

**Spring Cloud Alibaba admin platform with multi-tenancy, workflow and code generator.**

Yudao-cloud is a Java microservice backend for admin and business systems on Spring Cloud Alibaba (Nacos, Gateway, Sentinel, Seata, XXL-Job). It ships RBAC, SaaS multi-tenancy, Flowable workflows, payments, a code generator for Java/Vue/SQL, and optional ERP, CRM, mall and AI modules. Vue3 admin frontends are separate repositories.

- **+** MIT license; README states no commercial edition and all code is open
- **+** Code generator emits Java, Vue, SQL and tests for single, tree and master-detail tables
- **+** Supports MySQL, PostgreSQL, Oracle, SQL Server and several Chinese domestic databases
- **+** Built-in multi-tenancy, SSO/OAuth2, and Flowable workflow with BPMN and DingTalk-style designers
- **−** AI is one optional module in the full edition; the core is a generic admin platform
- **−** Needs Nacos, Redis and a database; full microservice stack is heavy to run
- **−** Default master branch is JDK 8 + Spring Boot 2.7; newer JDKs sit on other branches
- **−** README and docs are mainly in Chinese; frontends and the mini edition live in separate repos

<sub>Java · Needs Nacos, Redis, MySQL, XXL-Job, Sentinel, Seata · [Repo](https://github.com/yunaiv/yudao-cloud) · [▶️ Demo ↗](http://dashboard-vue3.yudao.iocoder.cn) · [📖 Docs ↗](https://cloud.iocoder.cn/quick-start/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/yudao-cloud/)</sub>

<a name="abp"></a>
### #&#8288;23 [abp](https://github.com/abpframework/abp) <sub>score [86](../README.md#-how-we-rank "Score 86/100. Adoption: widely used (86) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 14k · LGPL-3.0 · Dec 2026</sub>

**Opinionated .NET framework for enterprise apps with DDD, modules and multi-tenancy.**

ABP is an application framework on top of ASP.NET Core that supplies infrastructure for domain-driven design, modular monoliths, microservices and multi-tenancy. It ships startup templates, pre-built modules (Identity, OpenIddict, CMS Kit, SaaS, Account), and tooling: ABP CLI, ABP Studio and ABP Suite for page generation. It is not an AI project; it is a general .NET business-application framework.

- **+** Built-in event bus, background jobs, audit logging, BLOB storing and data seeding
- **+** First-class multi-tenancy, modularity and DDD support
- **+** Pre-built modules for identity, OpenIddict, CMS and tenant management
- **+** Active: release on 2026-11-03, commit on 2026-11-09
- **−** No AI features described; poor fit for an AI-focused starter list
- **−** Several modules and tools (Suite, Account, SaaS) link to Pro editions
- **−** Opinionated architecture locks you into ABP conventions and .NET
- **−** LGPL-3.0 license has linking and distribution obligations

<sub>C# · Needs .NET, ASP.NET Core · [Repo](https://github.com/abpframework/abp) · [📖 Docs ↗](https://abp.io/docs/latest) · [🌐 Site ↗](https://abp.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/abp/)</sub>

<a name="shadcn-ui-ui"></a>
### #&#8288;24 [shadcn-ui/ui](https://github.com/shadcn-ui/ui) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: widely used (99) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 132k · MIT · Dec 2026</sub>

**Customizable React UI components you copy into your project and own.**

shadcn/ui is a set of designed UI components written in TypeScript that you customize and extend, intended as a starting point for your own component library. The README is minimal and points to ui.shadcn.com/docs for usage. It is a UI layer, not an app starter, and the README describes no AI features.

- **+** MIT licensed, with open code you can modify freely
- **+** Active repository: last commit 2026-11-19, last release 2026-10-27
- **+** Positioned as a base for your own component library, not a fixed dependency
- **−** No AI, model or chat functionality described; it is a UI component set
- **−** Not a full starter: README mentions no auth, billing or database
- **−** README is brief; install steps and supported frameworks live only in external docs

<sub>TypeScript · [Repo](https://github.com/shadcn-ui/ui) · [📖 Docs ↗](https://ui.shadcn.com/docs) · [🌐 Site ↗](https://ui.shadcn.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shadcn-ui-ui/)</sub>

<a name="analog"></a>
### #&#8288;25 [analog](https://github.com/analogjs/analog) <sub>score [85](../README.md#-how-we-rank "Score 85/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.2k · MIT · Dec 2026</sub>

**Angular meta-framework with file-based routing, SSR/SSG and API routes on Vite.**

Analog is a full-stack meta-framework for Angular, comparable to Next.js or Nuxt. It builds on Vite and uses Nitro for server and deployment integrations, adding file-based routing, server-side data fetching, markdown content routes and API routes. It works with Angular CLI and Nx workspaces, and scaffolds via `npm create analog@latest`.

- **+** Hybrid SSR and SSG support with Nitro-based deployment integrations
- **+** File-based routing, markdown content routes and integrated API/server routes
- **+** Supports Vitest and Storybook, and works in Angular CLI or Nx workspaces
- **+** Scaffolds with one command via npm, pnpm, Bun or Yarn
- **−** Not an AI project; no model, agent or LLM features in the README
- **−** Tied to Angular, so it is no use for teams on other frameworks
- **−** No bundled auth, billing or database layer, unlike product boilerplates

<sub>TypeScript · Needs Angular, Vite, Nitro · [Repo](https://github.com/analogjs/analog) · [▶️ Demo ↗](https://analogjs.org/new) · [📖 Docs ↗](https://analogjs.org) · [🌐 Site ↗](https://analogjs.org) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/analog/)</sub>

<a name="create-better-t-stack"></a>
### #&#8288;26 [create-better-t-stack](https://github.com/amanvarshney01/create-better-t-stack) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (73) · Freshness: active (100) · Maintenance: healthy (96) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.9k · MIT · Dec 2026</sub>

**CLI that scaffolds type-safe TypeScript monorepos from a chosen stack.**

create-better-t-stack is an interactive CLI that generates a TypeScript project from selected parts: frontend (React, Next.js, Nuxt, Svelte, Solid, Astro, React Native), backend (Hono, Express, Fastify, Elysia, Convex), tRPC or oRPC, a database with Drizzle, Prisma or Mongoose, and Better Auth or Clerk. It also ships a Claude Code plugin with an MCP server so an assistant can plan and generate a stack.

- **+** Wide choice of frontends, backends, ORMs and databases; only selected parts are generated
- **+** Addons include Turborepo, Nx, Biome, Tauri, PWA and WXT
- **+** Bundled Claude Code plugin and MCP server can scaffold stacks from a description
- **+** Web Stack Builder generates the CLI command for a chosen stack
- **−** Scaffolds a project once; README describes no update or migration path
- **−** AI is only an optional example template, not a core feature
- **−** Web deploy targets only Cloudflare Workers
- **−** Billing is not among the listed generated options

<sub>TypeScript · Needs Bun, pnpm or npm, Turso, Neon, Supabase, MongoDB Atlas or Cloudflare D1 (optional DB setup) · [Repo](https://github.com/amanvarshney01/create-better-t-stack) · [📖 Docs ↗](https://better-t-stack.dev/docs/cli/agent-workflows) · [🌐 Site ↗](https://better-t-stack.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/create-better-t-stack/)</sub>

<a name="formkit"></a>
### #&#8288;27 [formkit](https://github.com/formkit/formkit) <sub>score [84](../README.md#-how-we-rank "Score 84/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: healthy (97) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.8k · MIT · Nov 2026</sub>

**Form framework for React and Vue with inline validation and schema-generated forms.**

FormKit provides a single `<FormKit>` component for every input type, with 30+ built-in validation rules declared inline and data structured by nested group and list types. Forms can also be generated from serializable JSON schemas. It has a framework-agnostic core with Vue 3 and React 18/19 bindings, and `npx formkit skill` configures coding agents with its docs.

- **+** One component for all inputs, with automatic ARIA labels and descriptions
- **+** JSON schema can generate whole forms, including conditionals and loops
- **+** Shared core across Vue 3 and React 18/19 bindings
- **+** Ships 30+ languages for i18n, switchable at runtime
- **−** Only Vue and React bindings; no other frameworks listed
- **−** Advanced inputs (datepicker, autocomplete, repeater) are in the paid Pro tier
- **−** Not an AI project itself; the agent angle is a skill installer and docs
- **−** Tailwind-oriented Regenesis theme; other styling needs custom work

<sub>TypeScript · [Repo](https://github.com/formkit/formkit) · [📖 Docs ↗](https://formkit.com/getting-started/installation) · [🌐 Site ↗](https://formkit.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/formkit/)</sub>

<a name="cleanarchitecture"></a>
### #&#8288;28 [cleanarchitecture](https://github.com/jasontaylordev/cleanarchitecture) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (89) · Freshness: active (100) · Maintenance: fair (78) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 21k · MIT · Dec 2026</sub>

**ASP.NET Core solution template using Clean Architecture with Angular or React.**

A .NET template, installed with `dotnet new install`, that scaffolds a Clean Architecture solution on ASP.NET Core 10, EF Core 10 and Aspire. You pick an Angular 21 or React 19 client, or a Web API only, and SQLite, PostgreSQL or SQL Server. It has no AI features; it is a general enterprise app starter.

- **+** Angular, React or API-only, and three database providers, chosen by CLI flags
- **+** SQLite default needs no container runtime to run locally
- **+** Includes MediatR, FluentValidation, NUnit and Respawn test setup, plus ADRs
- **+** Older .NET versions kept on branches back to .NET Core 3.1
- **−** No AI functionality; it is a generic .NET starter
- **−** Relies on MediatR and AutoMapper, which add dependencies and indirection
- **−** Requires .NET 10 SDK; Node.js needed for the frontends
- **−** Auth and billing support are not described in the README

<sub>C# · Needs .NET 10 SDK, Node.js (Angular/React only), Docker or Podman (PostgreSQL/SQL Server only), Aspire · [Repo](https://github.com/jasontaylordev/cleanarchitecture) · [📖 Docs ↗](https://cleanarchitecture.jasontaylor.dev/docs/getting-started/) · [🌐 Site ↗](https://cleanarchitecture.jasontaylor.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cleanarchitecture/)</sub>

<a name="open-saas"></a>
### #&#8288;29 [open-saas](https://github.com/wasp-lang/open-saas) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (87) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · MIT · Dec 2026</sub>

**Wasp-based SaaS starter with auth, payments, jobs, and an OpenAI example.**

Open SaaS is a full-stack SaaS template built on the Wasp framework (React, Node.js, Prisma). It ships with email and social auth, Stripe, Polar.sh or Lemon Squeezy payments, S3 file uploads, background jobs, an admin dashboard, an OpenAI function-calling example, and an Astro Starlight docs and blog site. It also includes plugins, skills and rules for AI coding tools such as Claude Code and Cursor.

- **+** Auth, payments, email, S3 uploads, and admin dashboard are wired in
- **+** Offers three payment providers: Stripe, Polar.sh, Lemon Squeezy
- **+** Includes Playwright end-to-end tests and ESLint/Prettier CI checks
- **+** MIT license; scaffolded with one command: wasp new -t saas
- **−** Tied to the Wasp framework, so apps inherit its conventions and config
- **−** AI features are limited to one OpenAI function-calling example
- **−** Needs several third-party accounts (payments, email, S3, analytics) for full use
- **−** README states some SaaS features are still missing

<sub>TypeScript, OpenAI API · Needs Wasp CLI, Node.js, Prisma database, Stripe, Polar.sh or Lemon Squeezy, OpenAI API, AWS S3, SendGrid, Mailgun or SMTP · [Repo](https://github.com/wasp-lang/open-saas) · [▶️ Demo ↗](https://opensaas.sh) · [📖 Docs ↗](https://docs.opensaas.sh) · [🌐 Site ↗](https://opensaas.sh) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/open-saas/)</sub>

<a name="shadcn-svelte"></a>
### #&#8288;30 [shadcn-svelte](https://github.com/huntabyte/shadcn-svelte) <sub>score [83](../README.md#-how-we-rank "Score 83/100. Adoption: widely used (80) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.3k · MIT · Dec 2026</sub>

**Copy-paste accessible UI components for Svelte, ported from shadcn/ui.**

shadcn-svelte is a community port of shadcn/ui for Svelte. It provides accessible, customizable components that you copy into your own project and edit, rather than installing as a locked dependency. It is meant as a base for building your own component library, and it contains no AI functionality itself.

- **+** Components are copied into your codebase, so you own and can edit the source
- **+** MIT licensed, with documentation hosted at shadcn-svelte.com
- **+** Follows the shadcn/ui design approach, familiar to React users moving to Svelte
- **+** Active: commit and release both dated 2026-11-03
- **−** Unofficial port, not affiliated with the shadcn/ui authors
- **−** Svelte only; no React, Vue or other framework output
- **−** No AI features, auth, billing or database; UI components only
- **−** Copied components must be updated by hand when upstream changes

<sub>TypeScript · Needs Svelte · [Repo](https://github.com/huntabyte/shadcn-svelte) · [📖 Docs ↗](https://shadcn-svelte.com/docs) · [🌐 Site ↗](https://www.shadcn-svelte.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shadcn-svelte/)</sub>

<a name="aspnetboilerplate"></a>
### #&#8288;31 [aspnetboilerplate](https://github.com/aspnetboilerplate/aspnetboilerplate) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (91) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Dec 2026</sub>

**Modular multi-tenant .NET framework with user, role and tenant management.**

ASP.NET Boilerplate is a C# application framework on ASP.NET Core and EF Core, with support for ASP.NET MVC 5 and EF 6. It ships as NuGet packages for DDD-style layering, modules and multi-tenancy. Module Zero adds Identity-based user, role, permission, tenant and edition management, with Angular and MVC/jQuery startup templates. Support ends May 2026, and the README recommends ABP Framework.

- **+** Integrated multi-tenancy and edition management through Module Zero
- **+** NuGet packages for EF Core, NHibernate, Dapper, Hangfire, Quartz, Redis and SignalR
- **+** Startup templates for ASP.NET Core with Angular or MVC/jQuery
- **+** LDAP and Identity Server 4 integration in Module Zero
- **−** Official support ends May 2026, continuing only for ASP.NET Zero customers
- **−** No AI features; it is a general .NET framework
- **−** Maintainers point open-source users to ABP Framework instead
- **−** Some templates target legacy stacks such as MVC 5 and AngularJS

<sub>C# · Needs ASP.NET Core, EF Core · [Repo](https://github.com/aspnetboilerplate/aspnetboilerplate) · [📖 Docs ↗](https://aspnetboilerplate.com/Pages/Documents) · [🌐 Site ↗](https://aspnetboilerplate.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/aspnetboilerplate/)</sub>

<a name="next-shadcn-dashboard-starter"></a>
### #&#8288;32 [next-shadcn-dashboard-starter](https://github.com/kiranism/next-shadcn-dashboard-starter) <sub>score [82](../README.md#-how-we-rank "Score 82/100. Adoption: popular (78) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.4k · MIT · Dec 2026</sub>

**Next.js 16 admin dashboard starter with shadcn/ui, Clerk auth and working CRUD.**

Admin dashboard template on Next.js 16 (App Router), React 19, Tailwind CSS v4 and shadcn/ui on Base UI. It ships data tables with URL-synced state via nuqs and TanStack Query, TanStack Form with Zod, a Kanban board, and Clerk-based auth, organizations and billing. A cleanup script removes optional features, and the repo includes AGENTS.md, CLAUDE.md and a Claude Code skill.

- **+** Tables and forms run end-to-end with server prefetch, React Query cache and nuqs URL state
- **+** Cleanup script removes unneeded features, files, dependencies and env entries
- **+** Clerk organizations, RBAC navigation and plan-gated pages are wired in
- **+** Ships AGENTS.md, CLAUDE.md and a bundled Claude Code skill for its conventions
- **−** Auth, organizations and billing depend on Clerk; removing it means wiring your own auth
- **−** No database layer; product and user data come from mock data in constants/
- **−** AI chat page is a scripted demo with no model, API route or key
- **−** Pulling upstream changes after cloning or forking can cause merge conflicts

<sub>TypeScript · Needs Clerk, Sentry · GitHub template · Docker · sign-in: Clerk · [Repo](https://github.com/kiranism/next-shadcn-dashboard-starter) · [▶️ Demo ↗](https://dub.sh/shadcn-dashboard) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-shadcn-dashboard-starter/)</sub>

<a name="laravel-starter"></a>
### #&#8288;33 [laravel-starter](https://github.com/nasirkhan/laravel-starter) <sub>score [81](../README.md#-how-we-rank "Score 81/100. Adoption: known (42) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · GPL-3.0 · Dec 2026</sub>

**Modular Laravel 13 starter with auth, roles, admin backend and posts module.**

Laravel Starter is a Laravel 13.x project template with authentication, social login (Google, Facebook, GitHub), user and role-permission management, and a separate admin backend and public frontend. Features are split into modules, with an Article module (posts, categories, tags, comments) included and a `module:build` command to scaffold new ones. It also includes backup, a log viewer and Tailwind CSS v4 themes. It has no built-in AI features.

- **+** Ships auth, social login, roles/permissions, settings, backup and log viewer out of the box
- **+** Modules are reusable across starter-based projects; `module:build` scaffolds new ones
- **+** Interactive `starter:install` wizard handles .env, database, migrations, seeding and npm build
- **+** Live demo available, plus Laravel Sail setup for Docker
- **−** No AI or model integration, despite this list's focus
- **−** No billing or payments wired in
- **−** GPL-3.0 license constrains closed-source derivatives

<sub>PHP · Needs PHP, Composer, Node.js/npm, SQL database · GitHub template · env example file · [Repo](https://github.com/nasirkhan/laravel-starter) · [▶️ Demo ↗](https://laravel.nasirkhn.com) · [📖 Docs ↗](https://github.com/nasirkhan/laravel-starter/wiki/Installation) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/laravel-starter/)</sub>

<a name="hackathon-starter"></a>
### #&#8288;34 [hackathon-starter](https://github.com/sahat/hackathon-starter) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: widely used (95) · Freshness: active (88) · Maintenance: fair (62) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 35k · MIT · Dec 2026</sub>

**Node.js and Express boilerplate with auth, API examples and AI samples.**

Hackathon Starter is an Express and MongoDB web app template with local, passkey and OAuth 2.0 sign-in, account management, 2FA, a contact form and file upload. It ships examples for third-party APIs such as Stripe, Twilio and Google Maps, plus AI samples: a ReAct agent with tool calling and MongoDB session persistence, and RAG with embedding caching. Views are server-rendered Pug with Bootstrap 5.3 and Sass.

- **+** Local, passkey and eight OAuth 2.0 providers already wired up
- **+** Account flows included: email verification, password reset, 2FA, account deletion
- **+** Many API integration examples: Stripe, Twilio, Google Drive, Maps, Steam
- **+** Live demo and a production checklist (PROD_CHECKLIST.md)
- **−** Requires MongoDB; no other database option is documented
- **−** No Dockerfile or compose file detected
- **−** AI examples are a small part of a general web boilerplate
- **−** Most integrations need separate API keys and OAuth app setup

<sub>JavaScript, LangChain, Groq, Hugging Face, GPT-OSS · Needs MongoDB, Node.js LTS 24, SMTP provider · env example file · sign-in: Passport · [Repo](https://github.com/sahat/hackathon-starter) · [▶️ Demo ↗](https://hackathon-starter-1.ydftech.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/hackathon-starter/)</sub>

<a name="exact"></a>
### #&#8288;35 [exact](https://github.com/expo/exact) <sub>score [80](../README.md#-how-we-rank "Score 80/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.5k · MIT · Dec 2026</sub>

**Cross-platform app runtime with a declarative UI language and agent test driver.**

Exact compiles UI written in Contract, a small declarative language, into a plan that runs as DOM on the web and as AppKit, UIKit or GPU-painted views on macOS, iOS and Linux, with no webview. Data logic is TypeScript on Hermes or Rust. A ten-operation driver, scripts/agent.mjs, lets a coding agent build, screenshot, tap and test an app on every host. Pre-1.0 with no API stability.

- **+** One app.contract renders natively on web, macOS, iOS and Linux without a webview
- **+** Same ten driver operations and app.test.contract files run unchanged on every host
- **+** Agent-controlled clock and machine-readable diagnostics make tests deterministic
- **+** Reports 99 ms dev rebuilds and a ~20 KB web runtime, measured by the authors
- **−** Pre-1.0 and changes daily; no API stability or migration guide by design
- **−** Native hosts need macOS with Xcode 27.1+; first native build takes 10-15 minutes
- **−** UI must be written in Contract, a new language with little outside tooling
- **−** TypeScript on native hosts requires installing a pinned Hermes bundle separately

<sub>Rust · Needs Rust (rustup), Bun 1.4.2, Google Chrome, Xcode 27.1+, Hermes bundle · [Repo](https://github.com/expo/exact) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/exact/)</sub>

<a name="ant-design-pro"></a>
### #&#8288;36 [ant-design-pro](https://github.com/ant-design/ant-design-pro) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: widely used (96) · Freshness: active (100) · Maintenance: patchy (39) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 39k · MIT · Dec 2026</sub>

**React admin dashboard template built on Ant Design 6 and Umi Max.**

Ant Design Pro is a React 19 and TypeScript boilerplate for enterprise back-office apps, built on Umi Max 4 and antd 6. It ships ready-made pages for dashboards, forms, lists, profiles, account settings, login and error screens, plus i18n, mock data and unit and e2e tests. A built-in AI chatbot page uses Ant Design X, and an `npm run simple` script strips the template down to a minimal version.

- **+** Includes dashboard, form, list, profile, account and result page templates
- **+** Built-in i18n, mock development setup, and unit and e2e tests
- **+** Ships Claude Code skills for upgrading the template and querying antd APIs
- **+** TypeScript with Tailwind CSS v4 and antd-style theming
- **−** AI support is a single chatbot page; no model backend is described
- **−** `npm run simple` permanently deletes files and cannot be undone
- **−** Tied to the Umi Max and antd stack; no other frameworks
- **−** No Docker or compose setup mentioned in the README

<sub>TypeScript · GitHub template · [Repo](https://github.com/ant-design/ant-design-pro) · [▶️ Demo ↗](https://preview.pro.ant.design) · [📖 Docs ↗](https://github.com/ant-design/ant-design-pro/blob/master/docs/cheatsheet.en-US.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ant-design-pro/)</sub>

<a name="coreui-free-bootstrap-admin-template"></a>
### #&#8288;37 [coreui-free-bootstrap-admin-template](https://github.com/coreui/coreui-free-bootstrap-admin-template) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: widely used (84) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Dec 2026</sub>

**Bootstrap 5 admin dashboard template built with Pug, Sass and plain JavaScript.**

Static admin dashboard template on CoreUI's Bootstrap 5 component library, with Pug sources compiled to HTML, plus SCSS and JS modules. It includes authentication, forms, icon and error page views. For AI-assisted work it ships a .cursorrules file, ARCHITECTURE.md, DEVELOPMENT.md and JSDoc comments. It is a UI shell and has no AI features itself.

- **+** MIT licensed, with Pug, SCSS and JS sources and a minified build via npm run build
- **+** Includes .cursorrules, ARCHITECTURE.md and DEVELOPMENT.md so coding assistants get project conventions
- **+** Prebuilt views for authentication pages, forms, icons, components and error pages
- **+** Hot-reload dev server via npm start; no backend or database required
- **−** No backend, auth logic, billing or database; the login pages are only markup
- **−** Several components (date pickers, multi select, stepper, rating) are PRO-only
- **−** Data Grid and Scheduler are separate paid add-ons, not part of this template
- **−** Contains no AI functionality; the AI-friendly part is only context files

<sub>HTML · Needs Node.js, npm · [Repo](https://github.com/coreui/coreui-free-bootstrap-admin-template) · [📖 Docs ↗](https://coreui.io/bootstrap/docs/templates/installation/) · [🌐 Site ↗](https://coreui.io/product/free-bootstrap-admin-template/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/coreui-free-bootstrap-admin-template/)</sub>

<a name="open-mercato"></a>
### #&#8288;38 [open-mercato](https://github.com/open-mercato/open-mercato) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: known (49) · Freshness: active (100) · Maintenance: healthy (92) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · MIT · Dec 2026</sub>

**Next.js and PostgreSQL framework with prebuilt CRM, sales and warehouse modules.**

Open Mercato is a TypeScript framework on Next.js and PostgreSQL that scaffolds a business back office with modules for customers, catalog, sales, warehouse, portal and workflows. Each generated app ships an AGENTS.md, skills and specs in .ai/specs/ so Claude Code, Codex or Cursor know where new modules belong. Cezar, a separate MIT orchestrator, can run those agent tasks unattended.

- **+** Scaffolds via npx create-mercato-app with classic, crm, wms and empty presets
- **+** Ships AGENTS.md and om-* skills that route agents to the right code location
- **+** Specs in .ai/specs/ drive a plan, approve, implement flow with tests
- **+** Core is MIT with no per-seat licence; REST API docs served under /backend/docs
- **−** Enterprise modules are licensed separately from the MIT core
- **−** Setup needs Node.js 24, Yarn 4 and Docker; Windows requires WSL2
- **−** Dev server serves scripts to localhost only, not 127.0.0.1 or other hosts
- **−** Fresh 0.8.0 apps report typecheck errors in agent_examples until next release

<sub>TypeScript, Claude Code, Codex, Cursor, GitHub Copilot (experimental) · Needs Node.js 24, Yarn 4, Docker, PostgreSQL 17 with pgvector, Redis 7, Meilisearch · Docker · [Repo](https://github.com/open-mercato/open-mercato) · [📖 Docs ↗](https://docs.openmercato.com/) · [🌐 Site ↗](https://openmercatocloud.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/open-mercato/)</sub>

<a name="cabloy"></a>
### #&#8288;39 [cabloy](https://github.com/cabloy/cabloy) <sub>score [79](../README.md#-how-we-rank "Score 79/100. Adoption: known (34) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 987 · MIT · Dec 2026</sub>

**Node.js fullstack TypeScript framework pairing Koa backend with Vue frontend.**

Cabloy combines Vona (Koa, Knex, Zod, OpenAPI) and Zova (Vue 3, Vite, TanStack) into one fullstack framework with integrated SSR. Vona's OpenAPI contracts generate Zova SDKs, and Zova's route and component types feed back into Vona. It adds CLI scaffolding and a spec-driven workflow for AI coding agents, plus demo suites as code examples.

- **+** Backend OpenAPI contracts generate typed frontend SDKs, and frontend metadata feeds back
- **+** Integrated SSR: Vona renders pages from Zova build artifacts, then Zova hydrates
- **+** Bundled demo suites cover master-detail forms, uploads, PayPal and Stripe
- **+** Two MIT editions: DaisyUI/Tailwind (Basic) or Vuetify (Start)
- **−** Built on the project's own Vona and Zova frameworks, a smaller ecosystem than Next.js
- **−** E-commerce demo suite is only in Basic, not in Start
- **−** No Docker or compose files detected in the repo
- **−** AI support is workflow guidance for coding agents, not built-in model integration

<sub>TypeScript · Needs Node.js, Redis, SQLite · [Repo](https://github.com/cabloy/cabloy) · [▶️ Demo ↗](https://cabloy.com/demo) · [📖 Docs ↗](https://cabloy.com) · [🌐 Site ↗](https://cabloy.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cabloy/)</sub>

<a name="react-bits"></a>
### #&#8288;40 [react-bits](https://github.com/davidhdev/react-bits) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: widely used (98) · Freshness: active (100) · Maintenance: fair (63) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 55k · custom license · Dec 2026</sub>

**Animated React component library installed through the shadcn CLI.**

React Bits is a collection of 215+ animated React components: text effects, cursor and hover animations, cards and galleries, micro-interactions, and 63 shader and particle backgrounds. Each comes in JS or TS, with CSS or Tailwind, and installs through the shadcn CLI or jsrepo, or by copying files. A shadcn registry entry lets coding agents such as Claude Code or Cursor add components through MCP.

- **+** Four variants per component: JS or TS, CSS or Tailwind
- **+** Installs per component with one shadcn or jsrepo command, no package dependency
- **+** Live demos with controls, plus browser tools for exporting backgrounds as code, image or video
- **+** Works with the shadcn MCP server so agents can find and add components
- **−** License is MIT + Commons Clause, which restricts selling the software; not OSI open source
- **−** Not an AI project: a UI library with only an agent-install path
- **−** Pages, templates and agent skills are in the paid Pro tier
- **−** Heavy shader and particle backgrounds can cost performance; README gives no benchmarks

<sub>JavaScript · Needs React, shadcn CLI or jsrepo · [Repo](https://github.com/davidhdev/react-bits) · [▶️ Demo ↗](https://reactbits.dev) · [📖 Docs ↗](https://reactbits.dev/get-started/introduction) · [🌐 Site ↗](https://reactbits.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/react-bits/)</sub>

<a name="spartan"></a>
### #&#8288;41 [spartan](https://github.com/spartan-ng/spartan) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: popular (59) · Freshness: active (100) · Maintenance: healthy (87) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Dec 2026</sub>

**Accessible Angular UI primitives with copy-paste shadcn-style components.**

Nx monorepo with spartan/ui: headless Angular primitives (brain, on npm) plus shadcn-style helm components that the CLI copies into your project, 55+ in total on the 1.x line. It also contains spartan/stack, an example app on AnalogJs, tRPC, Drizzle and Supabase, along with an MCP server for spartan docs and an agent skill for coding assistants.

- **+** Styled helm components are copied into your repo, so you own and edit every line
- **+** Behavior and styling are split: brain on npm, helm copied by the CLI
- **+** Ships an MCP server and an agent skill so assistants can use current spartan docs
- **+** Semantically versioned 1.x line with 55+ components, MIT licensed
- **−** Angular only; no React or other framework support
- **−** Example stack needs a Supabase account and a Postgres DATABASE_URL
- **−** Not an AI product starter: no model, chat or agent code in the stack
- **−** Example app lacks auth and billing; its database schema is a single notes table

<sub>TypeScript · Needs Node.js, pnpm, Supabase (Postgres), Nx, AnalogJs, Drizzle, tRPC · [Repo](https://github.com/spartan-ng/spartan) · [📖 Docs ↗](https://www.spartan.ng/documentation/introduction) · [🌐 Site ↗](https://www.spartan.ng) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/spartan/)</sub>

<a name="laravel-boilerplate"></a>
### #&#8288;42 [laravel-boilerplate](https://github.com/labs64/laravel-boilerplate) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: known (33) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 925 · MIT · Dec 2026</sub>

**Laravel 8 starter with admin dashboard, auth, roles and social login.**

A Laravel application skeleton with a Gentelella (Bootstrap 3) admin dashboard, user and role models, registration with email activation, and Socialite login for Google+, Facebook and Twitter. It supports MySQL, SQLite and PostgreSQL, and adds NetLicensing membership plans, i18n and a GuideChimp product tour. It has no AI features, so it fits the list only as a generic app starter.

- **+** Auth, roles, policies and seeders already wired, including email-confirmed registration
- **+** Supports MySQL, SQLite and PostgreSQL, with optional AWS S3 storage
- **+** docker-compose setup with nginx, MySQL and a CentOS 7 PHP container
- **+** MIT licensed, with a wiki for module configuration
- **−** No AI functionality; nothing here is specific to LLMs or models
- **−** Pinned to Laravel 8 and Bootstrap 3, both long out of date
- **−** Last tagged release is from 2020-04-01
- **−** Membership plans depend on NetLicensing, an external service; no built-in billing

<sub>PHP · Needs PHP >= 7.4, Composer, Node.js >= 8, MySQL, SQLite or PostgreSQL, NetLicensing (optional), docker-compose (optional) · Docker · env example file · [Repo](https://github.com/labs64/laravel-boilerplate) · [📖 Docs ↗](https://github.com/Labs64/laravel-boilerplate/wiki) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/laravel-boilerplate/)</sub>

<a name="tolgee-platform"></a>
### #&#8288;43 [tolgee-platform](https://github.com/tolgee/tolgee-platform) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: fair (79) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.2k · custom license · Dec 2026</sub>

**Localization platform with in-context editing, translation memory and AI translation.**

Tolgee is a translation management platform positioned as an alternative to Crowdin, Phrase and Lokalise. Its SDKs let you Alt-click strings in a running app to edit them and capture screenshots. Translations can come from translation memory, DeepL, Google, AWS or Azure, or from an AI translator that uses screenshots and project notes as context. It also exposes an MCP server for coding assistants.

- **+** In-context editing via Alt/Option-click, including on production with a Chrome plugin
- **+** Machine translation through DeepL, Google Translate, AWS Translate and Azure Translator
- **+** AI translator uses screenshots, key descriptions and translation memory matches as context
- **+** MCP server lets coding assistants search keys and edit translations
- **−** Dual license (Apache 2 and Tolgee EL), so some features may be restricted
- **−** README gives no self-hosting steps, ports or resource requirements
- **−** In-context editing depends on integrating Tolgee's own SDKs into the app
- **−** Not a starter template; it is a full product to run or use hosted

<sub>TypeScript, DeepL, Google Translate, AWS Translate, Azure Translator · Docker · [Repo](https://github.com/tolgee/tolgee-platform) · [▶️ Demo ↗](https://app.tolgee.io) · [📖 Docs ↗](https://docs.tolgee.io/) · [🌐 Site ↗](https://tolgee.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tolgee-platform/)</sub>

<a name="bootstrap-admin-template"></a>
### #&#8288;44 [bootstrap-admin-template](https://github.com/puikinsh/bootstrap-admin-template) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: popular (57) · Freshness: active (100) · Maintenance: healthy (85) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · MIT · Dec 2026</sub>

**Bootstrap 5 admin dashboard template built with Alpine.js and Vite.**

Metis is a static front-end admin template with 30 HTML pages: analytics, users, orders, products, file manager, calendar, messages, and auth and error screens. It uses Bootstrap 5.3, Alpine.js, SCSS and Chart.js, built with Vite. It has no backend and no AI features, so it fits the list only as a generic app starter.

- **+** Fonts, charts and images are self-hosted, so it works offline and under strict CSP
- **+** Charts re-theme live on light/dark switch; chart bundle is 73 KB gzip
- **+** npm run test:build loads all 30 pages headless and fails on console errors or external requests
- **+** MIT license, with no commercial-licensed chart library in the template
- **−** No backend, database or real auth; sign-in and CRUD pages are UI only
- **−** No AI functionality, so it is unrelated to the rest of this list
- **−** Smoke test needs Playwright installed separately
- **−** README promotes paid DashboardPack templates

<sub>HTML · Needs Node.js 20.19+, npm or yarn · env example file · [Repo](https://github.com/puikinsh/bootstrap-admin-template) · [▶️ Demo ↗](https://preview.colorlib.com/theme/metis/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/bootstrap-admin-template/)</sub>

<a name="jeesite5"></a>
### #&#8288;45 [jeesite5](https://github.com/thinkgem/jeesite5) <sub>score [77](../README.md#-how-we-rank "Score 77/100. Adoption: known (47) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · Apache-2.0 · Dec 2026</sub>

**Spring Boot and Vue3 admin platform with code generation and AI chat modules.**

JeeSite is a Java low-code platform built on Spring Boot 4, Shiro and MyBatis, with a Vue3/Vben Admin front end or a classic Beetl/jQuery one. It generates CRUD code from database tables and bundles RBAC, data permissions, Flowable workflow, CMS and job scheduling. AI modules add RAG chat over Ollama, DeepSeek and OpenAI-style APIs, plus tool calling and MCP server and client support.

- **+** Generates front-end and back-end CRUD code from online table modeling
- **+** Ships with RBAC, data permissions, Flowable workflow, CMS and scheduler modules
- **+** web-fast module runs on embedded H2 with no database setup
- **+** Branches for Spring Boot 4, 3.5 and 2.7 under Apache-2.0
- **−** README and most docs are in Chinese only
- **−** AI features live in a side module, not the core of the project
- **−** Large multi-module codebase with many components to learn
- **−** Commercial edition and paid support exist alongside the community edition

<sub>JavaScript, Ollama, DeepSeek, OpenAI-compatible APIs · Needs JDK 17 or 21+, Maven 3.8+, MySQL 8.0+ or other supported database (embedded H2 for quick start), Node.js (Vue front end) · [Repo](https://github.com/thinkgem/jeesite5) · [▶️ Demo ↗](https://vue.jeesite.com) · [📖 Docs ↗](https://jeesite.com/docs) · [🌐 Site ↗](https://jeesite.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/jeesite5/)</sub>

<a name="vue-vben-admin"></a>
### #&#8288;46 [vue-vben-admin](https://github.com/vbenjs/vue-vben-admin) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: widely used (95) · Freshness: active (97) · Maintenance: fair (63) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 34k · MIT · Dec 2026</sub>

**Vue 3 and Vite admin dashboard template with permissions and i18n.**

Vue Vben Admin is a front-end template for middle and back-office admin apps, built on Vue 3, Vite and TypeScript. It ships theme options, built-in internationalization and dynamic route-based permission generation. Version 5.0 is not compatible with earlier versions, which remain on the v2 branch.

- **+** MIT license, with a live preview and a test account
- **+** Built-in i18n, multiple theme colors and dynamic route-based permissions
- **+** Documentation site, plus README in English, Chinese and Japanese
- **+** Plain pnpm workflow: install, dev, build
- **−** Front end only: no AI features, backend, database or billing in the README
- **−** Version 5.0 is incompatible with v2 projects, so upgrading means a rewrite
- **−** Full-version preview site is in Chinese
- **−** Modern browsers only: Safari 16.4+, Chrome 111+, Firefox 128+

<sub>TypeScript · Needs Node.js, pnpm, corepack · [Repo](https://github.com/vbenjs/vue-vben-admin) · [▶️ Demo ↗](https://vben.pro/) · [📖 Docs ↗](https://doc.vben.pro/) · [🌐 Site ↗](https://vben.pro/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vue-vben-admin/)</sub>

<a name="farm-js"></a>
### #&#8288;47 [farm.js](https://github.com/farming-labs/farm.js) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: known (36) · Freshness: active (100) · Maintenance: healthy (94) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · MIT · Dec 2026</sub>

**Vite and Nitro full-stack framework that serves pages to people and AI agents.**

Farm.js is a TypeScript web framework with Next.js-style app-directory routing, React Server Components, Server Actions and streaming SSR, built on Vite and Nitro. Each app also serves a Markdown copy of every page and llms.txt, and can expose server functions as MCP tools. Agent runtimes such as Eve and Cloudflare Agents plug in through a runtime contract, and the AI SDK, Mastra, LangGraph and OpenAI Agents SDK run in API routes.

- **+** Markdown page copies and llms.txt are on by default; MCP exposes server functions as tools
- **+** create-app templates for Auth0, Clerk, Stripe, Supabase, Polar, Resend, Inngest and AI
- **+** Per-route choice of streaming SSR, static generation, ISR, PPR or deferred islands
- **+** Preact, Solid, Vue and Svelte renderers share the same routing and server contracts
- **−** Version 0.1 with a documented stability policy; APIs may still change
- **−** Non-React renderers are beta; AOT compiler and Strata native rendering are experimental
- **−** Framework, not a ready AI app; you build the chat or agent logic yourself
- **−** Server components and route boundaries require an experimental config flag

<sub>TypeScript · Needs Node.js 22.13+, pnpm · [Repo](https://github.com/farming-labs/farm.js) · [▶️ Demo ↗](https://stackblitz.com/github/farming-labs/farm.js/tree/main/examples/stackblitz?file=src%2Fapp%2Fpage.tsx&title=Farm.js%20Playground) · [📖 Docs ↗](https://farmjs.dev/docs/configuration) · [🌐 Site ↗](https://farmjs.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/farm-js/)</sub>

<a name="cosscom-ui"></a>
### #&#8288;48 [cosscom/ui](https://github.com/cosscom/ui) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: widely used (83) · Freshness: active (100) · Maintenance: fair (58) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · MIT · Dec 2026</sub>

**React component library on Base UI and Tailwind, copied into your project.**

coss ui is the Cal.com design system: accessible React components built on Base UI primitives and styled with Tailwind CSS, distributed in the copy-and-own style of shadcn/ui. The repo is a Turborepo monorepo with the marketing site, the component docs (Fumadocs), and a legacy Radix-based Origin UI snapshot. It contains no AI features, so it fits this list only as a UI base for app starters.

- **+** Built on Base UI primitives, with Tailwind styling and TypeScript throughout
- **+** Copy-and-own model: components live in your codebase, not behind a package API
- **+** Used as the design system for cal.com, so it has a production consumer
- **+** MIT license covers the whole repository, including the legacy Origin UI components
- **−** No AI, model or chat functionality; it is a UI kit only
- **−** Origin UI components are a legacy snapshot with limited maintenance
- **−** No tagged release; the repo has no versioned package releases
- **−** Monorepo setup needs three .env.local files to make cross-app links work

<sub>TypeScript · Needs Base UI, Tailwind CSS, Next.js, Bun, Turborepo · [Repo](https://github.com/cosscom/ui) · [🌐 Site ↗](https://coss.com/ui) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cosscom-ui/)</sub>

<a name="tablecn"></a>
### #&#8288;49 [tablecn](https://github.com/sadmann7/tablecn) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (75) · Freshness: active (100) · Maintenance: fair (62) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.4k · MIT · Dec 2026</sub>

**shadcn/ui data table and grid built on TanStack Table with Postgres.**

Next.js app with data table and data grid components built on shadcn/ui and TanStack Table. It does server-side pagination, sorting and filtering against PostgreSQL through Drizzle, and also offers virtualized infinite scrolling. A separate multiplayer demo syncs edits between users with PartyServer on Cloudflare Durable Objects. It contains no AI features.

- **+** Filters are generated from column definitions, with Notion/Airtable-style and Linear-style filter menus
- **+** Server-side pagination, sorting and filtering backed by Drizzle ORM and PostgreSQL
- **+** Multiplayer demo needs no database; each room stores rows in its Durable Object
- **+** One-command local setup (pnpm ollie) installs, starts Postgres, pushes schema and seeds data
- **−** No AI functionality, so it is a weak fit for an AI project list
- **−** Multiplayer conflicts resolve as last write wins
- **−** Multiplayer rooms reset to seed rows 10 minutes after the last user leaves
- **−** Multiplayer needs a Cloudflare account and a separate worker deploy

<sub>TypeScript · Needs PostgreSQL, Docker (local database), Cloudflare Workers and Durable Objects (multiplayer) · env example file · [Repo](https://github.com/sadmann7/tablecn) · [📖 Docs ↗](https://diceui.com/docs/components/base/data-table) · [🌐 Site ↗](https://tablecn.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tablecn/)</sub>

<a name="vue3-antdv-admin"></a>
### #&#8288;50 [vue3-antdv-admin](https://github.com/buqiyuan/vue3-antdv-admin) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: popular (66) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Dec 2026</sub>

**Vue 3 and Ant Design Vue admin dashboard template in TypeScript.**

Front-end admin console built on Vite, Vue 3, Ant Design Vue 4 and TypeScript. In development it proxies to a public demo API at nest-admin-api.pages.dev, and the author's nest-admin repository serves as the matching backend. The README describes no AI features, so it fits this list only as a general app starter.

- **+** Live preview with demo login and Swagger docs for the backend API
- **+** Separate documentation site and a matching NestJS backend repository
- **+** Dynamic table and dynamic form components included
- **+** Typed stack: Vue 3 Composition API, Ant Design Vue 4, TypeScript 5
- **−** No AI functionality described; it is a generic admin template
- **−** Last tagged release is 2024-01-30
- **−** README and docs are in Chinese
- **−** Needs a separate backend; several todo items remain unchecked

<sub>TypeScript · Needs nest-admin backend API · Docker · ⚠️ .env file committed · [Repo](https://github.com/buqiyuan/vue3-antdv-admin) · [▶️ Demo ↗](https://vue3-antdv-admin.pages.dev/) · [📖 Docs ↗](https://buqiyuan.github.io/vue3-antdv-admin-docs/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vue3-antdv-admin/)</sub>

<a name="fastapiadmin"></a>
### #&#8288;51 [fastapiadmin](https://github.com/fastapiadmin/fastapiadmin) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: known (41) · Freshness: active (100) · Maintenance: healthy (80) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Admin backend and web/mobile frontend on FastAPI and Vue 3 with RBAC and code generator.**

Monorepo admin platform: a FastAPI backend (Pydantic 2, SQLAlchemy 2, Alembic, Redis), a Vue 3 + Element Plus web frontend and a UniApp client for H5, mini-program and App. It ships RBAC at menu, button and data level, a table-to-code generator, scheduled tasks with workflow canvas, multi-protocol file storage, and an Agno-based AI chat module. Modules can be switched off through ENABLED_MODULES.

- **+** Code generator turns a database table into backend and frontend CRUD code
- **+** Menu, button and data-level RBAC, audit logs and 200+ REST endpoints included
- **+** One ENABLED_MODULES list disables task, generator, storage, AI and chat modules
- **+** Runs on MySQL, PostgreSQL or SQLite; storage via SFTP, S3, OSS, COS or OBS
- **−** Designed for single-instance deployment; chat WebSocket and scheduler need extra work to scale out
- **−** Internal chat is text-only: no files, recall, read receipts or multi-device sync
- **−** README lists stale sessions after disable or password change (up to 7 days)
- **−** Backend test coverage about 63%; only MinIO/S3 storage verified, AI main flow untested

<sub>Python, Agno agents with switchable model providers · Needs MySQL 8+ or PostgreSQL 14+, Redis 7, Python 3.12+, Node.js 20+ and pnpm, uv · Docker · [Repo](https://github.com/fastapiadmin/fastapiadmin) · [▶️ Demo ↗](https://service.fastapiadmin.com/web) · [📖 Docs ↗](https://service.fastapiadmin.com) · [🌐 Site ↗](https://service.fastapiadmin.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/fastapiadmin/)</sub>

<a name="better-fullstack"></a>
### #&#8288;52 [better-fullstack](https://github.com/marve10s/better-fullstack) <sub>score [75](../README.md#-how-we-rank "Score 75/100. Adoption: known (32) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 850 · MIT · Dec 2026</sub>

**CLI that scaffolds full-stack apps mixing TypeScript, Rust, Go, Python and more.**

Better Fullstack is an npm CLI (npm create better-fullstack@latest) that generates full-stack projects, with stack parts that can be mixed across languages such as TypeScript, Rust, Go, Python, Java, Kotlin, .NET, Elixir, PHP, Ruby and Crystal. A web Stack Builder and an MCP integration let you or an AI agent choose the stack. Generated projects are maintained with the add, update, check and gen commands.

- **+** Mixes stack parts from many languages in one generated project
- **+** Lifecycle commands (add, update, check, gen) maintain generated projects
- **+** Web Stack Builder and MCP setup let AI agents configure the stack
- **+** Runs through npm, pnpm, yarn or bun
- **−** A generator, not a fixed boilerplate with auth and billing preconfigured
- **−** Forked from Better T Stack, so it shares that project's lineage
- **−** No Docker image or compose file provided

<sub>TypeScript · Needs Node.js, npm, pnpm, yarn or bun · [Repo](https://github.com/marve10s/better-fullstack) · [▶️ Demo ↗](https://better-fullstack.dev/new) · [📖 Docs ↗](https://better-fullstack.dev/docs) · [🌐 Site ↗](https://better-fullstack.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/better-fullstack/)</sub>

<a name="gin-vue-admin"></a>
### #&#8288;53 [gin-vue-admin](https://github.com/flipped-aurora/gin-vue-admin) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: widely used (91) · Freshness: active (100) · Maintenance: fair (56) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 25k · Apache-2.0 · Dec 2026</sub>

**Go and Vue 3 admin panel with Casbin permissions and a CRUD code generator.**

Gin-vue-admin is a separated frontend/backend admin platform built on Gin, GORM and Vue 3 with Element Plus. It ships JWT login, Casbin role, API and menu permissions, dynamic menus, a form builder and a code generator that produces CRUD code for both sides. The README also mentions an MCP integration that lets AI editors drive the generator.

- **+** Code generator produces backend and frontend CRUD code, with MCP support for AI editors
- **+** Casbin-based role, API and menu permissions with dynamic routes included
- **+** Swagger API docs generated with swag, served at /swagger/index.html
- **+** Public demo site, online docs and a plugin marketplace
- **−** AI is a side feature; the core is a conventional admin framework
- **−** Requires working knowledge of Go and Vue, per the README
- **−** Some features and official support need a paid commercial license
- **−** README says no free technical support; docs are mainly Chinese

<sub>Go · Needs MySQL or MariaDB 5.7+, Redis, Go >= 1.26.10, Node > 18.16.0 · Docker · [Repo](https://github.com/flipped-aurora/gin-vue-admin) · [▶️ Demo ↗](http://demo.gin-vue-admin.com) · [📖 Docs ↗](https://www.gin-vue-admin.com/guide/start-quickly/initialization.html) · [🌐 Site ↗](https://www.gin-vue-admin.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/gin-vue-admin/)</sub>

<a name="go-wind-admin"></a>
### #&#8288;54 [go-wind-admin](https://github.com/tx7do/go-wind-admin) <sub>score [74](../README.md#-how-we-rank "Score 74/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 616 · MIT · Dec 2026</sub>

**Go and Vue/React admin panel scaffold with RBAC, multi-tenancy and AI chat.**

Full-stack admin scaffold with a go-kratos backend (Ent or GORM, MySQL or PostgreSQL) and three parallel frontends: Vue3 Vben, Vue3 Element Plus and React 19 with Ant Design. It ships multi-tenant RBAC (Casbin or OPA), audit logs, TOTP MFA, a scripting engine and an AI module with OpenAI-compatible models, SSE chat and pgvector RAG.

- **+** Multi-tenant RBAC with menu, button and data-level permissions; Casbin or OPA engine
- **+** Audit logging with 180-day retention, password policy, TOTP MFA and scheduled pg_dump backups
- **+** Protobuf and Ent schema code generation, plus a CLI and desktop CRUD generator
- **+** Live demos for all three frontends and a Swagger UI for the backend
- **−** Large surface area; adopters must delete the two unused frontends manually
- **−** Default authorization engine is noop, which allows all requests until configured
- **−** Needs Redis, SeaweedFS and a SQL database; RAG requires PostgreSQL with pgvector
- **−** Documentation and README are primarily in Chinese, with English and Japanese translations

<sub>Go, OpenAI-compatible APIs, Ollama · Needs PostgreSQL or MySQL, Redis, SeaweedFS, pgvector, Go 1.26+, Node.js 20.19+, pnpm · [Repo](https://github.com/tx7do/go-wind-admin) · [▶️ Demo ↗](https://vben.admin.gowind.cloud) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/go-wind-admin/)</sub>

<a name="lemma-platform"></a>
### #&#8288;55 [lemma-platform](https://github.com/lemma-work/lemma-platform) <sub>score [73](../README.md#-how-we-rank "Score 73/100. Adoption: niche (26) · Freshness: active (100) · Maintenance: healthy (93) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 676 · AGPL-3.0 · Dec 2026</sub>

**Shared team agent platform with tables, workflows, apps and chat surfaces.**

Lemma organizes work into pods, each holding agents, tables, files, workflows and generated web apps, with one permission model for people and agents. Agents run on schedules, table changes or webhooks, pause for human approval before consequential actions, and are reachable from Slack, Teams, WhatsApp, Telegram and email. It runs on Lemma Cloud, a Mac app, or a self-hosted Docker Compose stack.

- **+** Durable workflows wait days for human approval and resume where they stopped
- **+** One permission model with row-level security covers both people and agents
- **+** Each run is recorded step by step; pods export as a folder of files
- **+** Works with Claude Code or Codex subscriptions, or any OpenAI- or Anthropic-compatible key
- **−** Core is AGPL-3.0, which constrains closed-source network use
- **−** Contributions require signing a Contributor License Agreement
- **−** Self-hosting needs a VM with HTTPS and a model provider key
- **−** CLI install needs Python 3.14, provided through uv

<sub>Python, Claude Code subscription, Codex subscription, Lemma hosted models, OpenAI-compatible API · Needs Docker Compose, model provider key, uv, Python 3.14 (CLI) · [Repo](https://github.com/lemma-work/lemma-platform) · [📖 Docs ↗](https://lemma.work/docs) · [🌐 Site ↗](https://lemma.work) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lemma-platform/)</sub>

<a name="react-starter-kit"></a>
### #&#8288;56 [react-starter-kit](https://github.com/kriasoft/react-starter-kit) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: widely used (91) · Freshness: recent (70) · Maintenance: fair (52) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 24k · MIT · Dec 2026</sub>

**Full-stack SaaS monorepo template on React 19, tRPC and Cloudflare Workers.**

A GitHub template for SaaS apps split into three Cloudflare Workers (Astro marketing site, React 19 SPA, Hono and tRPC API) joined by service bindings. Better Auth handles email OTP, passkeys, Google OAuth and organizations, with optional Stripe subscriptions. Drizzle ORM talks to Neon PostgreSQL through Hyperdrive, provisioned with Terraform.

- **+** Auth, organizations and Stripe billing are already wired in
- **+** One TypeScript type contract from Drizzle schema through tRPC to the React UI
- **+** Separate migrate and deploy scripts for staging and production, same script in CI
- **+** A merge-seed skill pulls upstream template changes into your project
- **−** Tied to Cloudflare Workers, Neon PostgreSQL and Hyperdrive; no alternative runtime documented
- **−** Requires Bun 1.4+ instead of Node.js and npm
- **−** README describes no built-in AI features; they must be added yourself
- **−** Email OTP sign-in needs a verified Resend domain for users other than you

<sub>TypeScript · Needs Cloudflare Workers, Neon PostgreSQL, Bun, Resend, Stripe (optional), Terraform · GitHub template · ⚠️ .env file committed · [Repo](https://github.com/kriasoft/react-starter-kit) · [📖 Docs ↗](https://reactstarter.com/getting-started/) · [🌐 Site ↗](https://reactstarter.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/react-starter-kit/)</sub>

<a name="circle"></a>
### #&#8288;57 [circle](https://github.com/ln-dev7/circle) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (69) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.8k · MIT · Dec 2026</sub>

**Linear-style issue tracker UI built with Next.js and shadcn/ui.**

Circle is a front-end project management interface modeled on Linear, covering issues, projects and teams. It is a Next.js and TypeScript app styled with Tailwind CSS and shadcn/ui components, run locally with pnpm. The README describes no AI features, backend or database.

- **+** MIT licensed, on a standard Next.js, Tailwind and shadcn/ui stack that is easy to fork
- **+** Covers issues, projects and teams views in a responsive layout
- **+** Setup is three commands: clone, pnpm install, pnpm dev
- **−** No AI features described, so it fits this list only loosely
- **−** No auth, billing or database mentioned, so it appears to be UI only
- **−** BaseUI version is sold separately through Square UI Pro
- **−** No release published and no demo link in the README

<sub>TypeScript · [Repo](https://github.com/ln-dev7/circle) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/circle/)</sub>

<a name="laravel-adminlte"></a>
### #&#8288;58 [laravel-adminlte](https://github.com/jeroennoten/laravel-adminlte) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (64) · Freshness: active (100) · Maintenance: fair (76) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · MIT · Dec 2026</sub>

**AdminLTE v4 integration for Laravel with Blade layout and menu config.**

Composer package that wires the AdminLTE v4 template (Bootstrap 5.3, Bootstrap Icons, no jQuery) into Laravel. It provides an extendable Blade layout and a configurable menu system, plus optional AdminLTE-styled login and registration views that replace the legacy laravel/ui scaffolding. Requires Laravel 12 or 13 and PHP 8.2 or newer.

- **+** Only dependencies are Laravel and the AdminLTE template, installed via composer
- **+** Menu configuration system and Blade layout to extend for admin pages
- **+** Optional AdminLTE-styled authentication views replace laravel/ui ones
- **+** Current release line is jQuery-free, built on Bootstrap 5.3
- **−** No AI features, billing or database layer included
- **−** Older 1.x to 3.x lines are unmaintained; 3.x users must follow an upgrade guide
- **−** Requires Laravel 12 or 13 and PHP 8.2 or newer
- **−** Auth views are styling only; no roles or multi-tenancy described

<sub>PHP · Needs Laravel 12.x or 13.x, PHP >= 8.2, almasaeed2010/adminlte ^4.9 · [Repo](https://github.com/jeroennoten/laravel-adminlte) · [📖 Docs ↗](https://jeroennoten.github.io/Laravel-AdminLTE) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/laravel-adminlte/)</sub>

<a name="tauri-ui"></a>
### #&#8288;59 [tauri-ui](https://github.com/agmmnn/tauri-ui) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: popular (52) · Freshness: active (100) · Maintenance: healthy (89) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Dec 2026</sub>

**CLI that scaffolds Tauri v2 desktop apps with shadcn/ui and desktop defaults.**

create-tauri-ui runs the official shadcn/ui and create-tauri-app setups, then combines the frontend with the native shell. It applies desktop defaults such as no startup flash, external links opening in the system browser, and no overscroll. Frontend choices are Vite, Next.js, React Router, Astro, or TanStack Start. It has no AI features of its own.

- **+** Wraps upstream shadcn and create-tauri-app CLIs instead of forking templates
- **+** Five frontend adapters: Vite, Next.js, React Router, Astro, TanStack Start
- **+** Add, update or remove batteries later with list/add/update/remove commands
- **+** Dev-only debug panel (Cmd/Ctrl+D) shows routes, invokes, window state and logs
- **−** No AI features, auth, billing or database; only a desktop shell starter
- **−** README examples assume Bun (bunx, bun run)
- **−** Patches upstream CLI output, so it depends on upstream changes
- **−** Showcase list names only one example app

<sub>TypeScript · Needs Bun, Tauri v2 · [Repo](https://github.com/agmmnn/tauri-ui) · [🌐 Site ↗](https://tauriui.vercel.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tauri-ui/)</sub>

<a name="scaffold-eth-2"></a>
### #&#8288;60 [scaffold-eth-2](https://github.com/scaffold-eth/scaffold-eth-2) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (50) · Freshness: active (100) · Maintenance: healthy (90) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · MIT · Dec 2026</sub>

**Ethereum dapp starter with Next.js frontend and Foundry or Hardhat contracts.**

Scaffold-ETH 2 is a CLI (npx create-eth@latest) that generates a dapp project with a Next.js frontend, RainbowKit, Wagmi and Viem, and either Foundry or Hardhat for smart contracts. The frontend reloads when contracts change, and a Debug Contracts page lets you call deployed contracts locally. The repository holds the CLI and templates, not a runnable app.

- **+** Contract hot reload keeps the frontend in sync with edited smart contracts
- **+** Typed React hooks wrapping Wagmi give autocompletion for contract calls
- **+** Burner wallet and local faucet allow testing without a real wallet
- **+** Ships .agents, .claude, .opencode and .cursor folders for coding agents
- **−** Ethereum only; no other chains are mentioned
- **−** Requires Node 22.13.0 or newer and Yarn
- **−** Last tagged release is from April 2024
- **−** Needs three terminals for chain, deploy and frontend during development

<sub>TypeScript · Needs Node >= 22.13.0, Yarn, Git, Foundry or Hardhat · GitHub template · [Repo](https://github.com/scaffold-eth/scaffold-eth-2) · [📖 Docs ↗](https://docs.scaffoldeth.io) · [🌐 Site ↗](https://scaffoldeth.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/scaffold-eth-2/)</sub>

<a name="shadcn-dashboard-landing-template"></a>
### #&#8288;61 [shadcn-dashboard-landing-template](https://github.com/shadcnstore/shadcn-dashboard-landing-template) <sub>score [72](../README.md#-how-we-rank "Score 72/100. Adoption: known (39) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2026</sub>

**Admin dashboard and landing page template in Vite and Next.js with shadcn/ui.**

Two parallel codebases, one on Vite and one on Next.js 16 App Router, each with two dashboard variants, 30+ pages and a marketing landing page. It uses shadcn/ui on Base UI (base-nova style) with Tailwind CSS v4, and includes mail, tasks, chat, calendar and user-management demo apps plus a live tweakcn-based theme customizer. The apps are UI demos only, with no AI features or backend described.

- **+** Same UI shipped for both Vite and Next.js 16, so you pick your framework
- **+** Includes auth page variants, settings, billing, error pages and a full landing page
- **+** Built-in theme customizer with presets and CSS variable export; removal steps documented
- **+** MIT licensed, with TanStack Table, Recharts, Zustand, React Hook Form and Zod already wired in
- **−** No backend, database or real auth; pages are front-end demos
- **−** No AI features described, so it fits this list only as a UI shell
- **−** 2.0 moved from Radix UI to Base UI; customized 1.x copies need migration
- **−** Two duplicated codebases to keep in sync if you adopt both

<sub>TypeScript · Needs Node.js 20.19+, pnpm or npm · [Repo](https://github.com/shadcnstore/shadcn-dashboard-landing-template) · [▶️ Demo ↗](https://shadcnstore.com/templates/dashboard/shadcn-dashboard-landing-template/dashboard) · [🌐 Site ↗](https://shadcnstore.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shadcn-dashboard-landing-template/)</sub>

<a name="uni-app"></a>
### #&#8288;62 [uni-app](https://github.com/dcloudio/uni-app) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: widely used (97) · Freshness: active (100) · Maintenance: patchy (39) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 42k · Apache-2.0 · Dec 2026</sub>

**Vue framework that builds app, web and mini-program clients from one codebase.**

uni-app is a Vue.js framework that compiles one codebase to iOS, Android, HarmonyOS, responsive web, mini-programs (WeChat, Alipay, Baidu, Douyin and others) and quick apps. This branch is uni-app x, which renders natively on app platforms and supports js, ts and uts. uts is a TypeScript-like language compiled to Kotlin, Swift, ArkTS or js, used mainly for native plugins.

- **+** One Vue codebase targets app, web and over ten mini-program platforms
- **+** uni-app x renders natively on Android, iOS and HarmonyOS
- **+** uts compiles to Kotlin, Swift, ArkTS or js for native plugin work
- **+** Repo includes examples, tests and per-platform benchmark reports
- **−** Not an AI product; AI support is a separate uni-agent tool and training CLI
- **−** README and docs are primarily in Chinese
- **−** Performance claims (2-4x native) come from the vendor's own benchmarks
- **−** Main branch is uni-app x; Vue 2 and Vue 3 versions are on other branches

<sub>JavaScript · [Repo](https://github.com/dcloudio/uni-app) · [📖 Docs ↗](https://doc.dcloud.net.cn/uni-app-x/ai/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/uni-app/)</sub>

<a name="angular-realworld-example-app"></a>
### #&#8288;63 [angular-realworld-example-app](https://github.com/realworld-apps/angular-realworld-example-app) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · custom license · Nov 2026</sub>

**Angular front end for the RealWorld "Conduit" blogging app.**

A Medium-style blogging front end ("Conduit") written in Angular and TypeScript that follows the RealWorld spec. It covers JWT login and signup, article CRUD, comments, favorites, follows, tags and paginated feeds against a separate backend API. It has no AI features; it is a reference app for structuring an Angular client.

- **+** Covers auth, CRUD, routing and pagination in one small Angular codebase
- **+** Follows the Angular style guide and the shared RealWorld API spec
- **+** Live demo available at demo.realworld.show
- **+** Works with RealWorld-compatible backends, so the API server can be swapped
- **−** No AI or model integration despite the list's theme
- **−** Front end only; needs a separate RealWorld backend to run
- **−** README says it may be too simple for complex Angular patterns
- **−** Setup needs Bun and a git submodule for the spec

<sub>TypeScript · Needs Bun, RealWorld-compatible backend API · [Repo](https://github.com/realworld-apps/angular-realworld-example-app) · [▶️ Demo ↗](https://demo.realworld.show) · [📖 Docs ↗](https://docs.realworld.show/introduction/) · [🌐 Site ↗](https://realworld.show) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/angular-realworld-example-app/)</sub>

<a name="coreui-free-react-admin-template"></a>
### #&#8288;64 [coreui-free-react-admin-template](https://github.com/coreui/coreui-free-react-admin-template) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (70) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.0k · MIT · Dec 2026</sub>

**React 19 admin dashboard template built on CoreUI components and Vite.**

A free React admin dashboard starter using @coreui/react components, Vite, SCSS and a sidebar/header/footer layout with route and nav config files. It ships context files for AI assistants (.cursorrules, ARCHITECTURE.md, DEVELOPMENT.md) and JSDoc and PropTypes on components. The dev server runs on port 3000; several components and the data grid and scheduler add-ons are paid.

- **+** MIT licensed, with Vite dev server and hot reload on localhost:3000
- **+** Includes .cursorrules, ARCHITECTURE.md and DEVELOPMENT.md to give AI assistants project context
- **+** Layout, routing (routes.js) and sidebar nav (_nav.jsx) are already configured
- **+** Components documented with JSDoc and PropTypes
- **−** No AI features, auth, billing or database; it is a front-end UI shell only
- **−** Many components (Smart Table, date pickers, stepper) require paid CoreUI PRO
- **−** Data Grid and Scheduler are separate paid add-ons
- **−** JavaScript with PropTypes rather than TypeScript

<sub>JavaScript · Needs Node.js, npm or yarn, @coreui/react · [Repo](https://github.com/coreui/coreui-free-react-admin-template) · [📖 Docs ↗](https://coreui.io/react/docs/templates/installation/) · [🌐 Site ↗](https://coreui.io/product/free-react-admin-template/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/coreui-free-react-admin-template/)</sub>

<a name="suspenders"></a>
### #&#8288;65 [suspenders](https://github.com/thoughtbot/suspenders) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: fair (59) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · MIT · Dec 2026</sub>

**Rails app generator from thoughtbot with RSpec, Sidekiq and Postgres preconfigured.**

Suspenders is a Ruby gem that runs `suspenders new <app_name>`, which wraps `rails new` with an application template. The generated app uses PostgreSQL, RSpec instead of Minitest, and Sidekiq instead of the Solid stack, and is optimized for Heroku deployment. The README describes no AI features; it is a general Rails starter.

- **+** Wraps `rails new` with a template, so output stays a standard Rails app
- **+** Preconfigures RSpec, Sidekiq and PostgreSQL for the generated app
- **+** README gives Heroku commands for Postgres, Redis and the worker dyno
- **+** MIT licensed, maintained by thoughtbot, with a commit in October 2026
- **−** Requires the latest Rails version, so older Rails versions are not supported
- **−** Needs PostgreSQL and Redis installed locally
- **−** Opinionated: skips Solid Queue and the default Rails test framework
- **−** Defaults target Heroku; other hosts need manual adjustment

<sub>Ruby · Needs Ruby on Rails, PostgreSQL, Redis, Heroku CLI, GitHub CLI · [Repo](https://github.com/thoughtbot/suspenders) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/suspenders/)</sub>

<a name="continew-admin"></a>
### #&#8288;66 [continew-admin](https://github.com/continew-org/continew-admin) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: fair (75) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · Apache-2.0 · Dec 2026</sub>

**Multi-tenant admin system with a Spring Boot 4 backend and React 19 frontend.**

ContiNew Admin is a front-and-back-end admin framework: Spring Boot 4 with Sa-Token auth and MyBatis-Plus, plus a React 19, shadcn/ui and TanStack frontend in `continew-ui/`. It ships tenants and tenant packages, RBAC with data permissions, file storage, dictionaries, logs and Snail Job scheduling. AI support is limited to an in-repo agent skills directory (`.agents/skills/`) that includes CRUD scaffolding.

- **+** Annotation-based CRUD controllers generate tree, export and dictionary endpoints from one declaration
- **+** Tenant management, tenant packages, RBAC and data permissions are included
- **+** Build gates: Enforcer, Spotless, Checkstyle, SpotBugs; CI runs SonarCloud
- **+** Supports MySQL and PostgreSQL with Liquibase migrations and Caffeine plus Redis caching
- **−** Needs a database and Redis configured before the backend starts
- **−** No billing or subscription payment module in the listed features
- **−** README and documentation are written in Chinese
- **−** AI features are agent skills for development; the app has no model integration

<sub>Java · Needs MySQL 8.4 or PostgreSQL, Redis 7.2, JDK 17+ (build baseline JDK 25), Node 22 and pnpm (frontend), Snail Job · Docker · [Repo](https://github.com/continew-org/continew-admin) · [▶️ Demo ↗](https://continew.top/demo) · [📖 Docs ↗](https://continew.top/docs/admin) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/continew-admin/)</sub>

<a name="enferno"></a>
### #&#8288;67 [enferno](https://github.com/level09/enferno) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 571 · MIT · Dec 2026</sub>

**Flask starter with auth, admin and Vue 3 UI, written for coding agents.**

Enferno is a Flask app skeleton with login, registration, TOTP 2FA, passkeys, OAuth, an admin panel and an audit log, plus a Vue 3 and Vuetify frontend that needs no build step. It ships an AGENTS.md, a skill file and a read-only MCP server so coding agents can extend it. A pytest suite checks route protection, model and migration drift, and CSRF.

- **+** Tests catch unprotected routes and models missing migrations; run on in-memory SQLite in about two seconds
- **+** Auth covers TOTP 2FA, passkeys (WebAuthn), recovery codes, and Google and GitHub OAuth
- **+** No build step: Vue 3, Vuetify 4 and axios are vendored and pinned
- **+** SQLite by default; PostgreSQL, Redis and Celery are optional, with a Compose stack
- **−** No billing or teams; Stripe and workspaces require the separate ReadyKit product
- **−** No LLM or model integration included; AI is only the agent workflow around the code
- **−** Vendored Vue and Vuetify without a bundler limits use of npm frontend tooling
- **−** Python-only backend; Flask and Vue conventions are fixed by AGENTS.md rules

<sub>HTML · Needs Python 3.11+, uv, SQLite or PostgreSQL, Redis and Celery (optional) · Docker · [Repo](https://github.com/level09/enferno) · [📖 Docs ↗](https://docs.enferno.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/enferno/)</sub>

<a name="intelligo"></a>
### #&#8288;68 [intelligo](https://github.com/intelligo-dev/intelligo) <sub>score [71](../README.md#-how-we-rank "Score 71/100. Adoption: niche (14) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 437 · Apache-2.0 · Dec 2026</sub>

**Next.js SaaS framework adding auth, billing, credits and audit around your own agent.**

Intelligo provides the non-agent half of an AI SaaS as typed npm packages: auth with multi-tenant workspaces, plans and Stripe billing, credit metering, audit, and a Postgres job queue. Pages install as source through the shadcn registry. Your agent code stays in its own framework (Vercel AI SDK, Mastra) and is bracketed by executions.begin() and complete(), not wrapped.

- **+** Services ship as upgradable npm packages, not a fork you maintain alone
- **+** Credit hold and settle per run, with compare-and-swap to prevent double billing
- **+** Single PostgreSQL with pgvector and a SKIP LOCKED job queue; no Redis needed
- **+** No agent abstraction, so any AI framework works unmodified
- **−** Tied to Next.js, TypeScript, PostgreSQL and the shadcn registry workflow
- **−** Requires Node 22.14+, pnpm 9 and a Postgres with pgvector
- **−** No runtime plugin system; composition happens only at build time
- **−** Chat uses a built-in stub model until you wire in your own agent

<sub>TypeScript, Vercel AI SDK, Mastra, any AI framework (model ids need registered per-token prices) · Needs PostgreSQL with pgvector, Node 22.14+, pnpm 9, Stripe (billing) · env example file · [Repo](https://github.com/intelligo-dev/intelligo) · [📖 Docs ↗](https://intelligo.dev/docs) · [🌐 Site ↗](https://intelligo.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/intelligo/)</sub>

<a name="frappe-ui"></a>
### #&#8288;69 [frappe-ui](https://github.com/frappe/frappe-ui) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: known (37) · Freshness: active (100) · Maintenance: healthy (81) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.2k · MIT · Dec 2026</sub>

**Vue 3 and Tailwind component library for Frappe apps, with agent skill.**

Frappe UI is an npm package of 50+ Vue 3 components built on Tailwind CSS and Reka UI, with semantic design tokens and dark mode. It adds data composables (useList, useDoc, useCall) for Frappe backends, plus separate entries for a TipTap editor, CodeMirror editor, lists and ECharts charts. It also ships an agent skill and llms.txt so coding agents can use the library.

- **+** Typed props, slots and emits on every core component
- **+** Dark mode through token flip under data-theme, no dark: variants needed
- **+** Separate entries for editor, code editor, list and charts keep the core import smaller
- **+** Eight full recipe screens, such as mail and tickets, with desktop and mobile layouts
- **−** Data composables are written for a Frappe backend, limiting use elsewhere
- **−** Requires Tailwind CSS 3.4 or later but below 4
- **−** Vue only; no React or other framework bindings
- **−** No auth, billing or database included, so not a full app starter

<sub>TypeScript · Needs Node >=20.19.0, Vite, Vue >=3.5, Tailwind CSS >=3.4 <4, Frappe backend (for data composables) · [Repo](https://github.com/frappe/frappe-ui) · [📖 Docs ↗](https://ui.frappe.io) · [🌐 Site ↗](https://frappe.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/frappe-ui/)</sub>

<a name="shipwords"></a>
### #&#8288;70 [shipwords](https://github.com/shipwords-dev/shipwords) <sub>score [70](../README.md#-how-we-rank "Score 70/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 392 · MIT · Dec 2026</sub>

**Framework for running one AI image or video site per keyword.**

Monorepo on Node, Postgres and TanStack Start that scaffolds a separate AI image or video site per keyword with `pnpm new-site`. Shared packages handle Better Auth sign-in, a credit ledger, Stripe and PayPal billing, guest quotas and generation jobs through the Yir API. It includes the full source of tinydeskai.io as a video face-swap example.

- **+** Shared core covers auth, Stripe/PayPal, credits, refunds and idempotent payment events
- **+** Each site gets its own Docker image, Postgres database, bucket and payment account
- **+** Mock upstream (UPSTREAM_MOCK=1) runs locally without a model key
- **+** Ships full tinydeskai.io source as a working video-effect example
- **−** Real generations depend on one provider, the Yir API, billed per request
- **−** Going live needs Cloudflare (DNS, R2, email), a Docker host and Stripe or PayPal
- **−** No in-place upgrade from v0.2.0 (Workers) or earlier; migration is manual
- **−** Needs Node 24, pnpm 10 and Postgres 17; Windows needs Git Bash or WSL

<sub>TypeScript, GPT Image, Nano Banana, Seedream, FLUX · Needs Node 24, pnpm 10, PostgreSQL 17, Docker, Cloudflare (DNS, R2, email), Stripe or PayPal, Yir API, reCAPTCHA v3 · [Repo](https://github.com/shipwords-dev/shipwords) · [▶️ Demo ↗](https://tinydeskai.io/) · [📖 Docs ↗](https://github.com/shipwords-dev/shipwords/blob/main/docs/site-launch.md) · [🌐 Site ↗](https://shipwords.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shipwords/)</sub>

<a name="dub-link"></a>
### #&#8288;71 [dub.link](https://github.com/dubinc/dub.link) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: widely used (92) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 25k · custom license · Dec 2026</sub>

**Link shortener with click analytics and conversion tracking, built on Next.js.**

Dub Links is a link attribution platform for short links and conversion tracking. It is a Turborepo monorepo in TypeScript using Next.js, Prisma, NextAuth.js, Stripe and Tinybird analytics. Most of the code is AGPLv3, and a small /ee directory needs a commercial license. A self-hosting guide is on the docs site.

- **+** Full product stack with auth, SAML/SSO via BoxyHQ, Stripe payments and email wired in
- **+** README reports 250M+ clicks and 12M+ links per month on the hosted service
- **+** Core is AGPLv3, with a self-hosting guide and a local development guide
- **+** Dev seed script with an optional confirmed truncate for local testing
- **−** Needs several external services: Upstash, Tinybird, PlanetScale, Stripe and Resend
- **−** The /ee directory is under a commercial license, so enterprise features are not open source
- **−** No AI features described, so it fits this list only as an app starter
- **−** No Docker or compose files detected, and the stack targets Vercel deployment

<sub>TypeScript · Needs Upstash Redis, Tinybird, PlanetScale, Stripe, Resend, BoxyHQ SAML/SSO, Node v23.11.0, pnpm 9.15.9 · [Repo](https://github.com/dubinc/dub.link) · [📖 Docs ↗](https://dub.co/docs/self-hosting/guide) · [🌐 Site ↗](https://dub.co) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/dub-link/)</sub>

<a name="semi-design"></a>
### #&#8288;72 [semi-design](https://github.com/douyinfe/semi-design) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: widely used (83) · Freshness: active (81) · Maintenance: fair (65) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 11k · custom license · Dec 2026</sub>

**React UI component library with Figma design-to-code and theming tokens.**

Semi UI (@douyinfe/semi-ui) is a React component library from ByteDance's Douyin front-end team with 80+ components, written in TypeScript. It ships a Figma plugin that exports JSX with SCSS, Emotion or Tailwind, and a design system manager (DSM) exposing 3000+ design tokens for theming. It is not an AI project; it fits this list only loosely as a UI starter dependency.

- **+** 80+ components with TypeScript types, SSR compatibility and dark mode
- **+** Figma plugin converts designs to JSX with SCSS, Emotion or Tailwind
- **+** 3000+ design tokens and DSM for theming and keeping Figma and code in sync
- **+** Tested with unit, Cypress E2E and Chromatic visual tests; a11y and RTL support
- **−** React only; no AI, chat or model features included
- **−** Not a starter app: no auth, billing or database wiring
- **−** Last release 2025-11-18, nearly a year before the latest commit
- **−** Some blog and community links are Chinese-language or Feishu-only

<sub>TypeScript · Needs React · [Repo](https://github.com/douyinfe/semi-design) · [📖 Docs ↗](https://semi.design/en-US/start/getting-started) · [🌐 Site ↗](https://semi.design/en-US/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/semi-design/)</sub>

<a name="cult-ui"></a>
### #&#8288;73 [cult-ui](https://github.com/nolly-studio/cult-ui) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: popular (79) · Freshness: active (100) · Maintenance: patchy (47) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 8.3k · MIT · Oct 2026</sub>

**Animated React components distributed as shadcn/ui registry items.**

Cult UI is a library of 150+ animated React components, such as a dynamic island, kanban board, globe and device mockups. Each is a shadcn/ui registry item, so the CLI copies the source into your project. Components use Tailwind CSS v4 and shadcn theme tokens, and most animate with Motion. The docs also ship llms.txt and a shadcn MCP server for coding agents.

- **+** Installs with `npx shadcn@latest add`, copying source so you own the code
- **+** MIT licensed; the README says all components are free
- **+** Docs offer llms.txt, per-page markdown and a shadcn MCP server for agents
- **+** Registry namespace @cult-ui can be set once in components.json
- **−** Mostly general UI components; few are AI-specific
- **−** Requires a shadcn/ui setup with Tailwind CSS v4
- **−** Each component has its own dependencies, listed per docs page
- **−** No tagged releases; updates come from the main branch

<sub>TypeScript · Needs shadcn/ui, Tailwind CSS v4, Motion · [Repo](https://github.com/nolly-studio/cult-ui) · [📖 Docs ↗](https://www.cult-ui.com/docs) · [🌐 Site ↗](https://www.cult-ui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cult-ui/)</sub>

<a name="vue-admin-better"></a>
### #&#8288;74 [vue-admin-better](https://github.com/zxwk1998/vue-admin-better) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: widely used (88) · Freshness: active (100) · Maintenance: patchy (39) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 19k · MIT · Dec 2026</sub>

**Vue 2 and Element UI admin dashboard template with RBAC and JWT.**

Front-end admin template built on Vue 2 and Element UI, with 40+ example pages, RBAC with JWT permission control, and routes that can be rendered from a backend. Builds run on Rspack (`npm run serve:rspack`). It has no AI features; the Vue 3 Element Plus and Arco Design variants live in separate repos.

- **+** Route permissions can be controlled from the front end or from the backend
- **+** Includes mock auto-generation, RSA-encrypted login, error log capture and theme/layout switching
- **+** MIT license, and the README states free commercial use
- **+** Responsive across PC, tablet and phone, with live demos
- **−** No AI or LLM functionality; it is a generic admin UI template
- **−** Targets Vue 2 and Element UI; Vue 3 versions are in separate repos
- **−** Front end only: no backend, database or billing included
- **−** README is in Chinese, and some variants are paid commercial editions

<sub>Vue · Needs Node.js, pnpm · [Repo](https://github.com/zxwk1998/vue-admin-better) · [▶️ Demo ↗](https://zxwk1998.github.io/vue-admin-better/) · [🌐 Site ↗](https://vuejs-core.cn/vue-admin-better) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vue-admin-better/)</sub>

<a name="data-table-filters"></a>
### #&#8288;75 [data-table-filters](https://github.com/openstatushq/data-table-filters) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: popular (51) · Freshness: active (100) · Maintenance: patchy (47) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Dec 2026</sub>

**Filterable infinite-scroll data tables for React, installed as shadcn source blocks.**

A set of shadcn registry blocks for building data tables on TanStack Table and React Query, with faceted filters, sorting, infinite scroll and virtualization. One createTableSchema definition generates the columns, filter controls, row detail sheet, Drizzle route handler and MCP tool schema. Filter state can live in the URL (nuqs), zustand or memory, and the code is copied into your project rather than imported as a package.

- **+** One schema generates columns, filters, row sheet, Drizzle handler and MCP tool schema
- **+** With Postgres via Drizzle, filtering, facet counts and cursor pagination run in SQL
- **+** Pluggable filter state: nuqs URL, zustand, memory, or a custom StoreAdapter
- **+** CI installs blocks into fresh Next.js apps on Base UI and Radix, nightly
- **−** Requires React and the shadcn CLI; examples assume Next.js
- **−** Installed as copied source, so upstream fixes must be merged by hand
- **−** No tagged releases published
- **−** Drizzle example needs a PostgreSQL DATABASE_URL

<sub>TypeScript · Needs Next.js, shadcn/ui, TanStack Table, TanStack Query, PostgreSQL (Drizzle example only) · [Repo](https://github.com/openstatushq/data-table-filters) · [▶️ Demo ↗](https://data-table.openstatus.dev/infinite) · [📖 Docs ↗](https://data-table.openstatus.dev/docs) · [🌐 Site ↗](https://data-table.openstatus.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/data-table-filters/)</sub>

<a name="laradashboard"></a>
### #&#8288;76 [laradashboard](https://github.com/laradashboard/laradashboard) <sub>score [68](../README.md#-how-we-rank "Score 68/100. Adoption: niche (13) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 421 · MIT · Dec 2026</sub>

**Laravel admin panel and CMS starter with RBAC, modules and an MCP server.**

Laravel 13 / Livewire 3 admin panel and headless CMS with users, roles and permissions (Spatie), posts and pages, a media library, a Sanctum-authenticated REST API and a module system based on nwidart/laravel-modules. It includes a built-in MCP server, enabled under Settings → MCP, so Cursor, Claude Desktop or Claude Code can manage content, email and cache with scoped tokens. A `module:make-crud` command scaffolds model, migration, controller, views and tests.

- **+** RBAC, CMS, media library, REST API and 21 preloaded languages come in the base install
- **+** `module:make-crud` generates model, migration, controller, datatable, views, routes and tests
- **+** Built-in MCP server with permission-scoped agent tokens and OAuth 2.1 support
- **+** Pest, PHPStan (Larastan), Rector and Pint are preconfigured
- **−** No Dockerfile or compose file; setup is manual composer, npm and artisan steps
- **−** CRM, Forms and DocForge MCP tools come from separate modules, some listed as premium
- **−** Frequent security fixes in recent releases, including an RCE via upload in v1.5.4
- **−** Requires PHP 8.3 or 8.4 and Node 20.19 or newer

<sub>PHP, OpenAI, Anthropic, Gemini, Ollama · Needs PHP 8.3 or 8.4, Node.js >= 20.19, MySQL, Composer · env example file · [Repo](https://github.com/laradashboard/laradashboard) · [▶️ Demo ↗](https://laradashboard.com/try-demo/) · [📖 Docs ↗](https://laradashboard.com/docs/) · [🌐 Site ↗](https://laradashboard.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/laradashboard/)</sub>

<a name="jetstream"></a>
### #&#8288;77 [jetstream](https://github.com/laravel/jetstream) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: popular (65) · Freshness: active (100) · Maintenance: fair (59) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.1k · MIT · Dec 2026</sub>

**Laravel starter kit for Laravel 11.x and earlier.**

Jetstream is a PHP application starter kit for Laravel 11.x and prior versions. The README is a single notice and lists no features, so its scope is not described there. It directs new projects to the newer Laravel starter kits at laravel.com/starter-kits.

- **+** MIT licensed PHP codebase from the Laravel project
- **+** Recent commit activity, last commit 2026-10-17
- **+** Targets Laravel 11.x and earlier, matching existing apps on those versions
- **−** Not for the latest Laravel; README points to newer starter kits
- **−** README lists no features, setup steps or AI integration
- **−** Last release 2026-05-19 is older than the latest commits

<sub>PHP · [Repo](https://github.com/laravel/jetstream) · [🌐 Site ↗](https://laravel.com/starter-kits) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/jetstream/)</sub>

<a name="next-shadcn-admin-dashboard"></a>
### #&#8288;78 [next-shadcn-admin-dashboard](https://github.com/arhamkhnz/next-shadcn-admin-dashboard) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · MIT · Dec 2026</sub>

**Next.js 16 admin dashboard template with shadcn/ui and theme presets.**

Admin dashboard template built on Next.js 16 (App Router), TypeScript, Tailwind CSS v4 and shadcn/ui. It includes prebuilt dashboards (CRM, Finance, Analytics, E-commerce, Logistics and others), four authentication screens, and pages such as Kanban, Calendar, Chat and Users. Theme presets and layout options like a collapsible sidebar are included.

- **+** Many prebuilt dashboards and pages: CRM, Finance, Kanban, Calendar, Invoice, Users, Roles
- **+** Light/dark modes with color presets such as Tangerine, Neo Brutalism and Soft Pop
- **+** Colocated per-route file structure; Biome and Husky preconfigured
- **+** Live demo available; archive branches for Next.js 15 and Next.js 14
- **−** RBAC with multi-tenant support is marked as planned, not implemented
- **−** Only authentication screens; no database or billing wiring mentioned
- **−** Frequent updates may include breaking changes for forks
- **−** No AI features; it is a UI template only

<sub>TypeScript · Needs Node.js, npm · [Repo](https://github.com/arhamkhnz/next-shadcn-admin-dashboard) · [▶️ Demo ↗](https://studio-admin.arhamkhnz.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-shadcn-admin-dashboard/)</sub>

<a name="shipswift"></a>
### #&#8288;79 [shipswift](https://github.com/signerlabs/shipswift) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: popular (60) · Freshness: active (100) · Maintenance: fair (54) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · MIT · Dec 2026</sub>

**SwiftUI component library with skills and an MCP server for AI coding tools.**

ShipSwift is a MIT-licensed set of SwiftUI source files for iOS 18+: 44 animation components (some Metal shaders), charts, UI components, and modules for auth, camera, chat, paywall and settings. Components are copied into an Xcode project, or fetched by an AI assistant through installable skills or a hosted MCP server. Backend guides and compliance templates are in a paid Pro tier.

- **+** Components are self-contained files you can copy directly into Xcode
- **+** Local skills mode reads source from the repo, works offline without MCP
- **+** Covers Metal-shader animations, nine chart types, and auth, camera and chat modules
- **+** Showcase app and website provide live previews of components
- **−** Backend routes, compliance templates and pitfall guides are Pro-only
- **−** Requires iOS 18.0+ and Swift; no Android or cross-platform support
- **−** Auth depends on Amplify/Cognito; voice input uses VolcEngine ASR
- **−** No tagged releases; consumed by copying files, not as a package

<sub>Swift · Needs Xcode, iOS 18+, Amplify SDK (Cognito), StoreKit 2, VolcEngine ASR · [Repo](https://github.com/signerlabs/shipswift) · [▶️ Demo ↗](https://apps.apple.com/us/app/shipswift-mcp-codebase/id6759209764) · [🌐 Site ↗](https://www.shipswift.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shipswift/)</sub>

<a name="quickapp"></a>
### #&#8288;80 [quickapp](https://github.com/emonney/quickapp) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: known (40) · Freshness: active (100) · Maintenance: healthy (84) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Angular 21 and ASP.NET Core 10 starter with auth and user management.**

QuickApp is a full-stack starter pairing an Angular 21 frontend with an ASP.NET Core 10 backend. It ships OpenIddict/OAuth2 JWT auth, user and role management with permission-based policies, EF Core migrations and an admin UI. An ai-rules/AI_RULES.md file and shared base classes let AI tools add features by following existing patterns.

- **+** OpenIddict/OAuth2 auth, roles, permission policies and user admin UI already built
- **+** Includes ai-rules/AI_RULES.md and base classes (BaseEntity, BaseApiController, EndpointBase)
- **+** EF Core Code First migrations, Swagger/OpenAPI, i18n and Bootstrap 5 theming included
- **+** MIT license, with a live demo of the Standard edition
- **−** No billing or payments wired in
- **−** README lists SQL Server only; other databases are in the successor NetForge
- **−** Author says new work happens in NetForge, not QuickApp
- **−** No Docker or compose files

<sub>TypeScript · Needs SQL Server, .NET 10 SDK, Node.js and npm · [Repo](https://github.com/emonney/quickapp) · [▶️ Demo ↗](https://quickapp-standard.ebenmonney.com) · [🌐 Site ↗](https://netforge.ebenmonney.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/quickapp/)</sub>

<a name="railsui"></a>
### #&#8288;81 [railsui](https://github.com/getrailsui/railsui) <sub>score [67](../README.md#-how-we-rank "Score 67/100. Adoption: niche (25) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 620 · MIT · Dec 2026</sub>

**Rails engine with SaaS app kits and Stimulus components in ERB and Tailwind.**

Rails UI is a Rails gem that installs app kits (prebuilt SaaS screens, components, assets and color palettes) into new or existing Rails 7+ apps. Views are plain ERB styled with Tailwind CSS v4 via tailwindcss-rails, and components use Stimulus. It works with importmap or a JS bundler, and a config screen at /railsui sets app name, kit and theme. It contains no AI features.

- **+** Installs into existing Rails apps as well as new ones
- **+** Supports importmap (no Node.js) and JS bundler modes, switchable in config/railsui.yml
- **+** Plain ERB and Tailwind views you can copy out and edit
- **+** Config UI at /railsui for app name, kit selection and theme preview
- **−** No built-in AI features despite the list's category
- **−** Pages in app/views/rui are overwritten on config changes unless copied
- **−** Version 2 has no upgrade path to v3
- **−** License is not identified by detection (NOASSERTION); no auth or billing mentioned

<sub>HTML · Needs Rails 7.0+, tailwindcss-rails, Node.js and jsbundling-rails (build mode only) · [Repo](https://github.com/getrailsui/railsui) · [📖 Docs ↗](https://railsui.com/docs) · [🌐 Site ↗](https://railsui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/railsui/)</sub>

<a name="vue-pure-admin"></a>
### #&#8288;82 [vue-pure-admin](https://github.com/pure-admin/vue-pure-admin) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: widely used (90) · Freshness: active (93) · Maintenance: patchy (37) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 21k · MIT · Dec 2026</sub>

**Vue 3 admin dashboard template with Element Plus, Pinia and Tailwind.**

Front-end template for back-office admin systems, written as ESM with Vue 3, Vite, Element Plus, TypeScript, Pinia and Tailwind CSS. It comes as a full version and slimmer versions with and without i18n, plus Tauri and Electron variants. A Dockerfile serves the build on port 80 in the container. The README describes no AI features, backend, auth service or billing.

- **+** Slim version bundles under 2.3MB, or under 350kb with brotli and CDN libraries
- **+** Separate i18n and non-i18n thin versions, plus Tauri and Electron variants
- **+** Scaffolding via @pureadmin/cli; pnpm dev and pnpm build for local work
- **+** Hosted preview and documentation site available
- **−** No AI functionality described; fits this list only loosely
- **−** Front-end only; no backend, database or billing included
- **−** README and main docs are in Chinese; English README is a separate file
- **−** Internet Explorer unsupported; other browsers only the last two versions

<sub>Vue · Needs Node.js, pnpm · GitHub template · Docker · ⚠️ .env file committed · [Repo](https://github.com/pure-admin/vue-pure-admin) · [▶️ Demo ↗](https://pure-admin.github.io/vue-pure-admin) · [📖 Docs ↗](https://pure-admin.cn/) · [🌐 Site ↗](https://pure-admin.cn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vue-pure-admin/)</sub>

<a name="yournextstore"></a>
### #&#8288;83 [yournextstore](https://github.com/yournextstore/yournextstore) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: popular (72) · Freshness: active (87) · Maintenance: patchy (33) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.6k · MIT · Dec 2026</sub>

**Next.js 16 storefront template backed by the Your Next Store API and Stripe.**

A Next.js 16 e-commerce storefront using App Router, Tailwind v4 and Shadcn UI, with products, carts and checkout served through the Commerce Kit SDK against a YNS API key. It ships an AGENTS.md with SDK examples and Biome rules so coding agents like Claude Code, Cursor and Codex can edit it. 149 visual themes live on separate git branches.

- **+** AGENTS.md documents SDK methods, patterns and a validation checklist for coding agents
- **+** 149 theme branches change visuals only; products, cart and checkout stay the same
- **+** Typed Commerce Kit SDK (productBrowse, cartUpsert) covers products, carts and checkout
- **+** Live demo and one-click Vercel deploy are provided
- **−** Requires a YNS_API_KEY from the yns.store platform; not standalone
- **−** Template updates need the platform's Upgrade button or script, not git merge
- **−** Needs Node.js 24+ and Bun; no Docker or compose files
- **−** AI is only a development aid; no AI features in the storefront itself

<sub>TypeScript · Needs YNS API (yns.store), Stripe, Node.js 24+, Bun 1.0+ · GitHub template · env example file · [Repo](https://github.com/yournextstore/yournextstore) · [▶️ Demo ↗](https://demo.yournextstore.com) · [🌐 Site ↗](https://yournextstore.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/yournextstore/)</sub>

<a name="lightswind-ui-library"></a>
### #&#8288;84 [lightswind-ui-library](https://github.com/codewithmuhilan/lightswind-ui-library) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: known (39) · Freshness: active (100) · Maintenance: healthy (82) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2026</sub>

**React component library installed as source via CLI, with an MCP server.**

Lightswind UI is a shadcn-style library of 160+ React components (Tailwind, Framer Motion, GSAP) copied into your project as .tsx files with `npx lightswind add`. It covers UI primitives, animated backgrounds, text and cursor effects, and 3D/WebGL pieces. A bundled MCP server lets Cursor, Claude Desktop or Cline search, read and install components.

- **+** Components are copied as local source, so no runtime dependency on the package
- **+** CLI resolves component prerequisites and detects Next.js, Vite or CRA setups
- **+** MCP server exposes search, source fetch and install tools to coding agents
- **+** Includes 3D, shader and animated background components beyond standard UI primitives
- **−** Some components and page blocks require a paid Pro license key
- **−** Needs Tailwind CSS v3 or v4 and React 18/19; no other frameworks listed
- **−** Not an AI app starter: no auth, billing, database or model integration
- **−** Animation and WebGL components pull in extra dependencies per component

<sub>TypeScript · Needs Node.js 18+, React 18 or 19, Tailwind CSS v3 or v4 · [Repo](https://github.com/codewithmuhilan/lightswind-ui-library) · [📖 Docs ↗](https://lightswind.com/components/introduction) · [🌐 Site ↗](https://lightswind.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lightswind-ui-library/)</sub>

<a name="cloudflare-workers-nextjs-saas-template"></a>
### #&#8288;85 [cloudflare-workers-nextjs-saas-template](https://github.com/lubomirgeorgiev/cloudflare-workers-nextjs-saas-template) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (29) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 801 · MIT · Dec 2026</sub>

**Next.js SaaS starter for Cloudflare Workers with auth, Stripe billing, and MCP.**

A SaaS boilerplate that runs a Next.js App Router app on Cloudflare Workers through Vinext, Cloudflare's experimental Vite-based Next.js implementation. It wires in Lucia auth with passkeys and Google OAuth, Drizzle on D1, per-team Stripe subscriptions, an admin dashboard and a CMS. It also exposes a Hono REST API with generated OpenAPI, an OAuth 2.1 provider and a remote MCP server.

- **+** Auth covers email/password, passkeys, Google OAuth, Turnstile and KV-backed sessions
- **+** Per-team Stripe billing is webhook-driven, with a one-command pnpm stripe:setup
- **+** MCP tools derive from the OpenAPI document generated from Valibot schemas
- **+** Includes TipTap CMS, R2 media, i18n (English, Spanish) and GitHub Actions deploy
- **−** Depends on Vinext, which the README calls experimental; framework changes need extra checks
- **−** Tied to Cloudflare: D1, KV, R2, Images and Email Service bindings
- **−** Notifications, webhooks, dynamic OpenGraph images and SEO tag updates are still TODO
- **−** README carries a promotional block for the sponsor's product

<sub>TypeScript · Needs Cloudflare Workers, Cloudflare D1, Cloudflare KV, Cloudflare R2, Stripe, pnpm · env example file · [Repo](https://github.com/lubomirgeorgiev/cloudflare-workers-nextjs-saas-template) · [▶️ Demo ↗](https://nextjs-saas-template.lubomirgeorgiev.com/sign-up) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cloudflare-workers-nextjs-saas-template/)</sub>

<a name="react-native-boilerplate"></a>
### #&#8288;86 [react-native-boilerplate](https://github.com/wataru-maeda/react-native-boilerplate) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (20) · Freshness: active (100) · Maintenance: fair (70) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 530 · MIT · Oct 2026</sub>

**Expo SDK 58 React Native starter with routing, Redux, themes and EAS CI.**

Template for new React Native apps on Expo SDK 58, React 19.3 and React Native 0.88, targeting iOS, Android and web. It preconfigures Expo Router (drawer, tabs, stacks), Redux Toolkit, light/dark theming, dotenvx environments for dev, stg and prod, and EAS Build and preview workflows. It also ships AGENTS.md rules and agent skills, plus Jest and Maestro tests.

- **+** Separate dev, stg and prod env files, each mapped to its own EAS project
- **+** PR and branch pushes publish EAS preview updates through a GitHub Actions workflow
- **+** Jest, Maestro E2E flows and Husky pre-commit checks are already set up
- **+** Includes AGENTS.md and .agents/skills shared by Claude Code, Codex and Cursor
- **−** No auth, billing or backend; only local Redux state
- **−** No AI features in the app, only coding-agent config files
- **−** Requires Node 24+, npm 11+, and an Expo account with EAS for builds
- **−** Preview channel automation covers mobile only

<sub>TypeScript · Needs Node 24+, npm 11+, Expo CLI, EAS CLI, Expo account, Maestro CLI (E2E), Xcode or Android Studio (E2E) · GitHub template · [Repo](https://github.com/wataru-maeda/react-native-boilerplate) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/react-native-boilerplate/)</sub>

<a name="fastapi-react-admin"></a>
### #&#8288;87 [fastapi-react-admin](https://github.com/yile2020/fastapi-react-admin) <sub>score [66](../README.md#-how-we-rank "Score 66/100. Adoption: niche (1) · Freshness: active (100) · Maintenance: healthy (99) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 246 · MIT · Dec 2026</sub>

**Admin console starter with row-level permissions, approvals and an AI assistant.**

A pnpm + turbo monorepo with a FastAPI and Celery backend, a React 19 and shadcn/ui admin console, plus Electron desktop and Expo mobile templates. It ships RBAC with row-level data scopes, an approval workflow designer, file storage with resumable uploads, and a permission-bound AI assistant on pydantic-ai with an MCP gateway. Runs on PostgreSQL, SQL Server or MySQL.

- **+** Data scopes restrict which rows a role sees, enforced in the backend
- **+** Backend suite runs on PostgreSQL and SQL Server in CI; 1,400+ backend and 150+ browser tests
- **+** AI assistant acts only with the user's permissions; writes need confirmation and are audited
- **+** Includes approval workflow, open API with SDKs, webhooks, S3-compatible storage and scheduled jobs
- **−** Mobile app has no automated tests and no release pipeline
- **−** MySQL support is not in CI; it is run locally on demand
- **−** Needs Node 22.13+, Python 3.11+, uv, Docker, Redis and a database
- **−** Web client still declares some response types by hand, not from the generated contract

<sub>Python, pydantic-ai · Needs PostgreSQL, SQL Server or MySQL, Redis, Node >=22.13, Python >=3.11, uv, Docker · [Repo](https://github.com/yile2020/fastapi-react-admin) · [▶️ Demo ↗](https://fra.wubunan.com/sign-in) · [📖 Docs ↗](https://yile2020.github.io/fastapi-react-admin/en/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/fastapi-react-admin/)</sub>

<a name="shadcn-admin"></a>
### #&#8288;88 [shadcn-admin](https://github.com/satnaing/shadcn-admin) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: widely used (87) · Freshness: active (80) · Maintenance: patchy (49) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 17k · MIT · Dec 2026</sub>

**Vite and shadcn/ui admin dashboard with 10+ pages and RTL support.**

A React admin dashboard UI built on shadcn/ui (Tailwind and Radix), Vite and TanStack Router, written in TypeScript. It ships a sidebar, global search command, light/dark mode and more than 10 pages, with some shadcn components modified for right-to-left layouts. Clerk handles auth only partially, and the README says this is a UI collection rather than a starter template. It has no AI features.

- **+** Built-in sidebar, global search command and light/dark mode
- **+** RTL support, with modified components listed in the README
- **+** Standard stack: Vite, TanStack Router, TypeScript, ESLint, Prettier
- **+** MIT license; runs locally with pnpm install and pnpm run dev
- **−** No AI features; fits this list only loosely
- **−** Auth via Clerk is partial; no billing or database included
- **−** Author states it is not a starter template
- **−** Customized components need manual merging when updating via the shadcn CLI

<sub>TypeScript · Needs Clerk (partial auth) · GitHub template · [Repo](https://github.com/satnaing/shadcn-admin) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shadcn-admin/)</sub>

<a name="angular-electron"></a>
### #&#8288;89 [angular-electron](https://github.com/belnadris/angular-electron) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (73) · Freshness: active (100) · Maintenance: patchy (45) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.7k · MIT · Nov 2026</sub>

**Angular and Electron starter for packaging cross-platform desktop apps.**

TypeScript and SASS starter that wires an Angular 22 renderer to an Electron 45 main process, with hot reload for the renderer. It builds a web bundle or packaged desktop executables for Linux, Windows and macOS, and includes Vitest unit tests and Playwright E2E tests. It has no AI features, auth, billing or database.

- **+** Runs as an Electron app or in the browser via npm run ng:serve:web
- **+** Packages for Linux, Windows and macOS; Linux build also produces AppImage and Flatpak
- **+** Ships Vitest and Playwright E2E setup plus a VS Code debug configuration
- **+** Two package.json layout keeps the final bundle limited to /dist and Node dependencies
- **−** No AI, auth, billing or database wiring, so it fits the list only loosely
- **−** Main-process changes need a restart; hot reload covers only the renderer
- **−** Yarn breaks the packaged build; npm is required
- **−** Node libraries must be added to both package.json files and imported conditionally

<sub>TypeScript · Needs Node.js, npm, @angular/cli (global, optional), flatpak and flatpak-builder (Linux Flatpak build) · GitHub template · [Repo](https://github.com/belnadris/angular-electron) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/angular-electron/)</sub>

<a name="aimeos"></a>
### #&#8288;90 [aimeos](https://github.com/aimeos/aimeos) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (71) · Freshness: active (100) · Maintenance: patchy (46) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.5k · MIT · Dec 2026</sub>

**Laravel e-commerce shop with admin backend, JSON API and MCP server.**

Aimeos is a PHP e-commerce application built on Laravel, installed with `composer create-project`. It provides a storefront, an admin backend at `/admin`, a JSON:API REST interface, a GraphQL admin API, and multi-vendor, multi-language and subscription support. AI features are limited to text translation and an MCP server that lets agents like Claude manage products, orders and customers.

- **+** Ships storefront, admin backend, JSON:API and GraphQL admin API in one install
- **+** Built-in MCP endpoint with Sanctum tokens or Passport OAuth for remote clients
- **+** Multi-vendor, multi-language and subscriptions are toggled through `.env` settings
- **+** Runs on MySQL, MariaDB, PostgreSQL or SQL Server; MIT and LGPLv3 licensed
- **−** AI is secondary: MCP server and translation only, not the core of the product
- **−** Multi-routing adds database queries per request and affects performance
- **−** SPA or PWA builds need the separate aimeos-headless distribution
- **−** Install is via composer on a PHP 8.2+ host; no Docker image is mentioned

<sub>JavaScript · Needs PHP >= 8.2, Composer 2.2+, MySQL >= 5.7.8 / MariaDB >= 10.2.2 / PostgreSQL 9.6+ / SQL Server 2019+, Apache or Nginx, Laravel Sanctum (MCP auth), Laravel Passport (optional, OAuth) · env example file · [Repo](https://github.com/aimeos/aimeos) · [▶️ Demo ↗](https://laravel.demo.aimeos.org) · [📖 Docs ↗](https://aimeos.org/docs/latest/laravel) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/aimeos/)</sub>

<a name="ng-alain"></a>
### #&#8288;91 [ng-alain](https://github.com/ng-alain/ng-alain) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (67) · Freshness: active (100) · Maintenance: patchy (36) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · MIT · Oct 2026</sub>

**Angular admin UI scaffold built on ng-zorro-antd and the @delon component packages.**

NG-ALAIN is an Angular starter for enterprise admin applications, built on ng-zorro-antd (Ant Design) and the companion @delon business component packages. It provides a responsive layout, i18n, RTL, theming with Less and lazy-loaded assets. It has no AI features; it fits this list only as a generic app starter.

- **+** Built on ng-zorro-antd with @delon admin business components included
- **+** Ships i18n, RTL, responsive layout and customizable Less themes
- **+** MIT licensed with a release and commit on 2026-10-29
- **−** No AI functionality, so it is not an AI starter
- **−** Frontend only; no backend, auth service, billing or database included
- **−** Angular and Less stack only; no other framework support
- **−** Business theme is sold separately

<sub>TypeScript · Needs ng-zorro-antd, @delon · [Repo](https://github.com/ng-alain/ng-alain) · [▶️ Demo ↗](https://ng-alain.surge.sh) · [📖 Docs ↗](https://ng-alain.com/docs/getting-started) · [🌐 Site ↗](https://ng-alain.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ng-alain/)</sub>

<a name="basic"></a>
### #&#8288;92 [fantastic-admin/basic](https://github.com/fantastic-admin/basic) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · MIT · Nov 2026</sub>

**Vue 3 admin panel framework with themes, menu modes and permission checks.**

Fantastic-admin is a Vue 3 / Vite / Pinia / UnoCSS / TypeScript base for building admin panels. It offers 18 themes, 7 navigation menu modes, page keep-alive control, permission checks, i18n and RTL, and ships Skills for AI coding agents. This repository is the basic edition; some listed features are professional-edition only.

- **+** 18 default themes and 7 navigation menu modes
- **+** Lets you choose your own third-party UI library
- **+** Permission validation, i18n and RTL support included
- **+** Bundles Skills so coding agents can work in the codebase
- **−** Some listed features require the paid professional edition
- **−** Front-end only: no backend, database or billing included
- **−** README and site are primarily in Chinese
- **−** No model or LLM integration described

<sub>Vue · GitHub template · [Repo](https://github.com/fantastic-admin/basic) · [🌐 Site ↗](https://fantastic-admin.hurui.me) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/basic/)</sub>

<a name="pagoda"></a>
### #&#8288;93 [pagoda](https://github.com/mikestefanello/pagoda) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: fair (61) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Oct 2026</sub>

**Go full-stack web starter with Echo, Ent, HTMX and SQLite.**

Pagoda is a Go starter kit, not a framework, for server-rendered web apps. It combines Echo, the Ent ORM, Gomponents HTML components, HTMX, Alpine.js and DaisyUI, with SQLite for storage and background task queues. It includes auth, sessions, an Ent-generated admin panel, forms with inline validation, caching, cron, file uploads and email. It has no AI features.

- **+** Auth, admin panel, tasks, cron, email and file handling are included in one codebase
- **+** SQLite for data and task queues plus in-memory cache, so no Postgres or Redis to run
- **+** You own all the code and can swap Echo, Ent or the UI libraries
- **+** Service container makes dependencies easy to initialize in tests
- **−** No AI or LLM functionality; it is a general web starter
- **−** Admin panel is generated from Ent, so removing Ent loses it
- **−** Postgres and Redis variant lives on an unmaintained branch
- **−** No Docker or compose files detected

<sub>Go · Needs Go, SQLite, Tailwind CSS CLI (optional), Air (optional) · GitHub template · [Repo](https://github.com/mikestefanello/pagoda) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pagoda/)</sub>

<a name="cove"></a>
### #&#8288;94 [cove](https://github.com/mugnavo/cove) <sub>score [65](../README.md#-how-we-rank "Score 65/100. Adoption: known (42) · Freshness: active (100) · Maintenance: fair (58) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · Unlicense · Dec 2026</sub>

**TanStack Start starter with Drizzle, Postgres and Better Auth.**

Cove Stack is a TypeScript starter for TanStack Start (React, Router, Query) with Tailwind, shadcn/ui on Base UI, Drizzle ORM on PostgreSQL, and Better Auth. It is scaffolded with `pnpm create cove` or the GitHub template button and builds with Vite Plus and Nitro. The README describes no built-in AI features, so it is a general web app base.

- **+** Auth, Drizzle/Postgres and shadcn/ui pre-wired, with sample auth middleware for server functions
- **+** Nitro presets allow deploying to Netlify, Vercel, Node.js and others
- **+** Typed env validation via Varlock and structured per-request logs via evlog
- **+** Vitest and Playwright test setup included; public domain Unlicense
- **−** No AI or model integration in the README
- **−** No billing or payments setup mentioned
- **−** Relies on pre-release parts: Nitro v3 beta, Drizzle v1 RC, TanStack Devtools alpha
- **−** Needs Node 24+, pnpm 12+, Vite Plus and your own PostgreSQL

<sub>TypeScript · Needs PostgreSQL, Node.js >= 24, pnpm >= 12, Vite Plus · GitHub template · sign-in: Better Auth · [Repo](https://github.com/mugnavo/cove) · [▶️ Demo ↗](https://cove.mugnavo.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cove/)</sub>

<a name="coreui-free-vue-admin-template"></a>
### #&#8288;95 [coreui-free-vue-admin-template](https://github.com/coreui/coreui-free-vue-admin-template) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (61) · Freshness: active (100) · Maintenance: fair (51) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · MIT · Dec 2026</sub>

**Vue 3 admin dashboard template with CoreUI components and AI assistant rules.**

A Vue 3 single-page admin dashboard template built on Vite, Vue Router, Pinia and the CoreUI Vue component library. It ships layouts, sidebar and header components, and example views. It also includes .cursorrules, ARCHITECTURE.md and DEVELOPMENT.md so Cursor, Copilot or Claude Code follow its conventions.

- **+** MIT licensed; npm or yarn install, dev server on port 3000
- **+** Includes .cursorrules, ARCHITECTURE.md and DEVELOPMENT.md for AI coding assistants
- **+** Vue 3 Composition API with script setup, Pinia, Vue Router and Vite
- **+** Semantic versioning with changelogs on GitHub releases
- **−** Smart Table, date pickers, multi-select and others require paid CoreUI PRO
- **−** No backend, auth, billing or database; frontend UI only
- **−** Data Grid and Scheduler are separate paid add-ons
- **−** AI support is config and docs only; no model integration

<sub>Vue · Needs Node.js, npm or yarn · [Repo](https://github.com/coreui/coreui-free-vue-admin-template) · [📖 Docs ↗](https://coreui.io/vue/docs/templates/installation.html) · [🌐 Site ↗](https://coreui.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/coreui-free-vue-admin-template/)</sub>

<a name="breeze"></a>
### #&#8288;96 [breeze](https://github.com/laravel/breeze) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (59) · Freshness: active (100) · Maintenance: fair (55) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.1k · MIT · Dec 2026</sub>

**Laravel starter kit for Laravel 11.x and earlier.**

Laravel Breeze is a starter kit for Laravel 11.x and prior versions. The README is a single notice pointing to laravel.com/starter-kits for the current kits, so it does not describe what Breeze scaffolds or how to install it. It lists no AI features.

- **+** MIT licensed and maintained under the official laravel organization
- **+** Recent commit (2026-11-11) and a tagged release on 2026-05-19
- **−** Targets Laravel 11.x and prior; newer Laravel versions use different starter kits
- **−** README redirects to newer kits and documents no features or setup
- **−** No AI functionality described; it is a generic app starter

<sub>PHP · [Repo](https://github.com/laravel/breeze) · [🌐 Site ↗](https://laravel.com/starter-kits) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/breeze/)</sub>

<a name="lin-cms-vue"></a>
### #&#8288;97 [lin-cms-vue](https://github.com/logamee/lin-cms-vue) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: popular (56) · Freshness: active (100) · Maintenance: fair (57) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.8k · MIT · Dec 2026</sub>

**Vue 3 and Element Plus admin frontend for the Lin CMS backends.**

Lin CMS Vue is the single-page frontend of the Lin CMS framework, built on Vue 3, Vue CLI and Element Plus. It ships user management, permission management, a log view, and a plugin mechanism with configurable three-level route navigation. It needs a separate Lin CMS backend: lin-cms-koa, lin-cms-flask or lin-cms-spring-boot. It has no AI features.

- **+** Built-in user, permission and log management screens
- **+** Works with three backends: Koa, Flask and Spring Boot
- **+** Public live demo and documentation site
- **+** MIT licensed, with a changelog back to the first alpha
- **−** No AI functionality; it is a general CMS admin template
- **−** Last release is from 2021-12-16, and the README badge (0.4.2) disagrees with its changelog (0.4.3)
- **−** Unusable without one of the separate Lin CMS backend repos
- **−** Docs and README are in Chinese; the README warns that upgrades may break existing projects

<sub>JavaScript · Needs Node.js 8.11.0+, Lin CMS backend (lin-cms-koa, lin-cms-flask or lin-cms-spring-boot) · [Repo](https://github.com/logamee/lin-cms-vue) · [▶️ Demo ↗](http://face.cms.talelin.com/) · [📖 Docs ↗](http://doc.cms.talelin.com/) · [🌐 Site ↗](https://talelin.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lin-cms-vue/)</sub>

<a name="vibestart"></a>
### #&#8288;98 [vibestart](https://github.com/vinkydev/vibestart) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: niche (5) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 315 · MIT · Dec 2026</sub>

**Composable TypeScript app scaffolder for AI coding agents.**

VibeStart generates TypeScript projects from choices made in a web studio, terminal prompts, or a skill for Claude Code, Codex, and Cursor. It supports Next.js, TanStack Start, React and Solid SPAs, Electron, and Expo, with Better Auth and database options including PostgreSQL, MySQL, SQLite, and MongoDB. Generated projects include an AGENTS.md file and a Vite+ command for type checks, lint, tests, and builds.

- **+** Rejects incompatible stack choices and suggests the smallest change that resolves them.
- **+** Tests every supported trio of stack choices in CI.
- **+** Previews template upgrades using a three-way merge.
- **+** Generated apps run without a VibeStart runtime dependency.
- **−** Application hosting is your responsibility.
- **−** Production data migrations are your responsibility.
- **−** Prisma is available only with PostgreSQL and MySQL.

<sub>TypeScript · Needs Vite+ · [Repo](https://github.com/vinkydev/vibestart) · [▶️ Demo ↗](https://vibestart.net/studio) · [📖 Docs ↗](https://vibestart.net/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vibestart/)</sub>

<a name="create-uni"></a>
### #&#8288;99 [create-uni](https://github.com/uni-helper/create-uni) <sub>score [64](../README.md#-how-we-rank "Score 64/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: healthy (100) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 309 · custom license · Dec 2026</sub>

**CLI that scaffolds Vite + Vue 3 uni-app projects with selectable templates and plugins.**

create-uni is an npm create-style CLI that generates a uni-app project on Vite and Vue 3. At creation time you pick a template, TypeScript, plugins, modules, a UI library, UnoCSS or Tailwind, and ESLint, either through prompts, flags, or a desktop GUI (`--gui`). The repo also ships an environment-info checker and an MCP server that exposes two project-creation tools.

- **+** Fully non-interactive mode: template, plugins, modules, UI and CSS engine passed as flags
- **+** Nine templates, including vitesse-uni-app and several wot-ui and uView Pro starters
- **+** Includes @create-uni/info to report dependencies and environment of an existing uni-app project
- **+** Ships an MCP package so AI assistants can create projects
- **−** Targets uni-app on Vue 3 only; no other framework supported
- **−** Docs and prompts are in Chinese only
- **−** GUI package is Rust + WebView, and building it needs a Rust toolchain
- **−** License is reported as NOASSERTION by detection, though the README says MIT

<sub>TypeScript · Needs Node.js, pnpm · [Repo](https://github.com/uni-helper/create-uni) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/create-uni/)</sub>

<a name="apptension-saas-boilerplate"></a>
### #&#8288;100 [apptension/saas-boilerplate](https://github.com/apptension/saas-boilerplate) <sub>score [63](../README.md#-how-we-rank "Score 63/100. Adoption: popular (58) · Freshness: active (90) · Maintenance: patchy (42) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Dec 2026</sub>

**React, Django and GraphQL SaaS starter with Stripe billing and multi-tenancy.**

Monorepo SaaS starter with a React 19 and Vite frontend, a Django 5.2 GraphQL API, Celery workers and AWS CDK infrastructure. It ships auth (OAuth, passkeys, 2FA, SAML/OIDC SSO), Stripe subscriptions, tenants with RBAC, activity logs, Contentful CMS and an OpenAI example. An MCP-based AI agent module and Plop CRUD generators are included.

- **+** Auth covers OAuth, passkeys, 2FA, SAML/OIDC SSO and SCIM directory sync
- **+** Stripe subscriptions, free trials and per-tenant roles (Owner, Admin, Member) are prebuilt
- **+** Plop generators scaffold tenant-scoped CRUD with forms, tables and GraphQL operations
- **+** Local stack runs with `pnpm saas up`, including mailcatcher and docs server
- **−** Deployment targets AWS via CDK; other hosts need rework
- **−** Large stack: Django, GraphQL, Celery, Postgres, Redis, Nx and pnpm to learn
- **−** AI is limited to an OpenAI example and an MCP agent module
- **−** Depends on Stripe, Contentful and Sentry accounts for full feature set

<sub>TypeScript, OpenAI · Needs Docker, Node.js 22.19+, pnpm 9+, Postgres 14+, Redis 7+, Stripe, Contentful, Sentry, OpenAI, AWS · [Repo](https://github.com/apptension/saas-boilerplate) · [▶️ Demo ↗](https://app.demo.saas.apptoku.com/) · [📖 Docs ↗](https://docs.demo.saas.apptoku.com/) · [🌐 Site ↗](https://www.apptension.com/saas-boilerplate?utm_source=readme-file&utm_medium=referral&utm_campaign=SaaS%20Boilerplate&utm_term=SaaS%20Boilerplate) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/apptension-saas-boilerplate/)</sub>

<a name="html5-boilerplate"></a>
### #&#8288;101 [html5-boilerplate](https://github.com/h5bp/html5-boilerplate) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: widely used (98) · Freshness: recent (70) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 58k · MIT · Dec 2026</sub>

**Plain HTML, CSS and JS starter template for websites and web apps.**

Front-end starter template with Open Graph placeholders, CSS helper classes, media query placeholders and print styles. It also includes an example package.json with WebPack commands. It imposes no framework, and the published artifact is the dist/ folder, available via npx, npm, a template repo or a zip. It has no AI functionality.

- **+** No framework imposed; delete-key friendly, so unused parts are easy to strip out
- **+** Several install paths: npx create script, GitHub template repo, npm package, zip
- **+** Documentation is bundled with the project for offline reading
- **+** MIT license, with more than 10 years of iterative development
- **−** No AI features, auth, billing or database; static front-end files only
- **−** Last tagged release is v9.0.0 from April 2024
- **−** Cloning this repo is not the intended use; only dist/ is the product
- **−** Build setup relies on WebPack commands and has no component model

<sub>JavaScript · Needs Node.js, npm · [Repo](https://github.com/h5bp/html5-boilerplate) · [🌐 Site ↗](https://html5boilerplate.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/html5-boilerplate/)</sub>

<a name="astrowind"></a>
### #&#8288;102 [astrowind](https://github.com/arthelokyo/astrowind) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: popular (74) · Freshness: active (94) · Maintenance: weak (17) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.2k · MIT · Sep 2026</sub>

**Astro and Tailwind CSS template for marketing sites and blogs.**

Static website template built on Astro and Tailwind CSS v4, with 30+ typed page-section widgets, a Markdown/MDX blog with RSS, categories and tags, sitemap, Open Graph tags and optional Google Analytics. It is not an AI app: the AI angle is an AGENTS.md and task skills in .agents/skills/ for coding assistants such as Claude Code, Codex and Cursor. Site settings live in src/config.yaml.

- **+** 30+ typed section widgets plus six ready-made landing pages in src/pages/landing
- **+** Static output with image optimization, sitemap, RSS and Open Graph tags configured
- **+** Ships AGENTS.md and step-by-step skills so coding assistants can apply common changes
- **+** Dark mode, RTL and shadcn/ui-compatible design tokens included
- **−** No auth, billing or database; it is a content site, not a SaaS boilerplate
- **−** No AI features at runtime; AI support is limited to agent instruction files
- **−** Blog only works with prerender = true, which constrains server-rendered setups
- **−** README says v1 is in maintenance mode, with new work going to v2

<sub>Astro · Needs Node.js >= 22.22.3 · GitHub template · Docker · [Repo](https://github.com/arthelokyo/astrowind) · [▶️ Demo ↗](https://astrowind.vercel.app/) · [🌐 Site ↗](https://arthelokyo.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/astrowind/)</sub>

<a name="libraries-dev"></a>
### #&#8288;103 [libraries.dev](https://github.com/jakubantalik/libraries.dev) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: popular (72) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.7k · MIT · Dec 2026</sub>

**React UI effect libraries: border glow, thinking orbs, bot avatars, liquid metal.**

Monorepo of separate npm packages (border-beam, thinking-orbs, bot-avatars, liquid-gooey, voice-glow, metal-fx, img-fx) that each wrap an existing React element with a visual effect, configured through props. Each library page on libraries.dev has a live playground and a copy-prompt button meant for pasting into Claude Code, Cursor or Codex. Voice glow and distortion waves also have SwiftUI ports.

- **+** Each effect is one component wrapping your existing markup, tuned by props
- **+** Zero runtime dependencies, except img-fx which needs three as a peer
- **+** Auto light/dark theme via data-theme, dark class or prefers-color-scheme
- **+** Per-library copy-prompt output built for pasting into coding agents
- **−** Studio, Pro presets and deep customization require a paid Pro plan
- **−** Requires React 18 or newer; no other web framework support stated
- **−** Native ports are partial: thinking-orbs ports unpublished, only voice and waves in SwiftUI
- **−** Model files in the repo ecosystem use a separate non-MIT license for commercial apps

<sub>TypeScript · Needs React 18+, three (img-fx only) · [Repo](https://github.com/jakubantalik/libraries.dev) · [▶️ Demo ↗](https://libraries.dev) · [🌐 Site ↗](https://libraries.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/libraries-dev/)</sub>

<a name="free-nextjs-admin-dashboard"></a>
### #&#8288;104 [free-nextjs-admin-dashboard](https://github.com/tailadmin/free-nextjs-admin-dashboard) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: popular (55) · Freshness: active (100) · Maintenance: patchy (41) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · MIT · Dec 2026</sub>

**Next.js and Tailwind admin dashboard template with charts, tables and dark mode.**

Frontend admin dashboard template built on Next.js 16, React 19, TypeScript and Tailwind CSS v4. It ships one dashboard, 30+ dashboard components and 50+ UI elements, including sidebar, tables, line and bar charts, auth forms, calendar, maps and dark mode. Extra dashboards and a full Figma file are in the paid Pro version.

- **+** Current stack: Next.js 16, React 19, Tailwind v4, TypeScript, MIT licensed
- **+** Includes i18n, RTL support and dark mode
- **+** Includes AGENTS.md for working with AI coding agents
- **+** Active changelog; latest 2.5.2 entry dated 2026-11-17
- **−** Free edition has only one dashboard; the other dashboards are Pro-only
- **−** UI template only: no backend, database or billing included
- **−** AI Dashboard and AI Settings pages are UI pages with no stated model wiring
- **−** No Docker or compose files provided

<sub>TypeScript · Needs Node.js 20+ · [Repo](https://github.com/tailadmin/free-nextjs-admin-dashboard) · [▶️ Demo ↗](https://nextjs-free-demo.tailadmin.com) · [📖 Docs ↗](https://tailadmin.com/docs) · [🌐 Site ↗](https://tailadmin.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/free-nextjs-admin-dashboard/)</sub>

<a name="lithium"></a>
### #&#8288;105 [wsvincent/lithium](https://github.com/wsvincent/lithium) <sub>score [62](../README.md#-how-we-rank "Score 62/100. Adoption: popular (54) · Freshness: active (100) · Maintenance: fair (52) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · custom license · Nov 2026</sub>

**Django starter project with allauth login, Bootstrap 5 styling and SQLite.**

Lithium is a Django 6.1 starter for Python 3.12+ that ships sign up, login and password reset through django-allauth. It also wires in Whitenoise for static files, Bootstrap 5, django-debug-toolbar, django-crispy-forms and custom 403, 404 and 500 pages. It uses SQLite locally and installs with uv or pip. It has no AI features.

- **+** Login, signup and password reset preconfigured via django-allauth
- **+** SQLite for local development, so no database server is needed
- **+** Installs with either uv or pip from requirements.txt
- **+** Includes debug toolbar, crispy forms and custom error pages
- **−** No billing or payments included
- **−** No AI or LLM integration
- **−** Environment variables, gunicorn and mail provider are left for you to add
- **−** No Docker or compose files provided

<sub>Python · Needs Python 3.12+, uv or pip, SQLite · GitHub template · [Repo](https://github.com/wsvincent/lithium) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lithium/)</sub>

<a name="antd-admin"></a>
### #&#8288;106 [antd-admin](https://github.com/zuiidea/antd-admin) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: widely used (81) · Freshness: active (91) · Maintenance: weak (20) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.8k · MIT · Oct 2026</sub>

**React admin dashboard templates with JWT login, mock API and Ant Design.**

Antd Admin is a set of admin-panel templates built on React 19, Ant Design 6, TanStack Router/Query, Zustand and Zod, scaffolded with the init-antd-admin CLI. It ships a basic variant and one with Lingui i18n (en and zh). It runs against a mock API with no backend, and includes JWT access/refresh login, backend-driven menus and Playwright E2E tests.

- **+** Runs locally against mocks, so no backend is needed to start
- **+** URL-synced table state for pagination, sorting and search
- **+** Each template has an AGENTS.md for Cursor, Claude Code and Codex
- **+** Playwright E2E tests included
- **−** No AI features; it is a general-purpose admin UI
- **−** No billing or real database layer; backend must be supplied
- **−** Only two templates; i18n covers just English and Chinese
- **−** No live demo link in the README

<sub>TypeScript · [Repo](https://github.com/zuiidea/antd-admin) · [📖 Docs ↗](https://antd-admin-doc.zuiidea.top) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/antd-admin/)</sub>

<a name="feige996-unibest"></a>
### #&#8288;107 [feige996/unibest](https://github.com/feige996/unibest) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: popular (52) · Freshness: active (85) · Maintenance: fair (56) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · Nov 2026</sub>

**uniapp starter template on Vue 3, TypeScript, Vite and UnoCSS.**

unibest is a uniapp project template built on Vue 3, TypeScript, Vite 5, UnoCSS, wot-ui and z-paging. It runs and builds H5, mini-program and App targets from the command line without HBuilderX, except for App packaging and some device runs. It ships file-based routing, layouts, request wrapper and interceptors, login interception and i18n. It has no AI features.

- **+** Targets H5, iOS, Android and WeChat, ByteDance, Kuaishou, Alipay, DingTalk and Baidu mini-programs
- **+** CLI dev workflow with hot reload; pnpm create unibest scaffolds a project
- **+** Includes conventional routing, layouts, request interceptors, login guard and i18n
- **+** Separate branches for base, login and i18n variants
- **−** No AI, model or chat functionality despite the list context
- **−** App builds and cloud packaging still require HBuilderX
- **−** Docs and README are mainly in Chinese
- **−** Supported platforms vary by chosen UI framework

<sub>Vue · Needs Node >=18, pnpm >=7.30, HBuilderX (App builds), WeChat DevTools (mini-program) · Docker · [Repo](https://github.com/feige996/unibest) · [▶️ Demo ↗](https://unibest-tech.github.io/hello-unibest) · [📖 Docs ↗](https://unibest.tech/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/feige996-unibest/)</sub>

<a name="hotgo"></a>
### #&#8288;108 [hotgo](https://github.com/bufanyun/hotgo) <sub>score [61](../README.md#-how-we-rank "Score 61/100. Adoption: known (50) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.1k · MIT · Dec 2026</sub>

**GoFrame and Vue 3 admin framework with code generation and plugins.**

HotGo V2 is a full-stack admin framework built on GoFrame 2, Vue 3, Naive UI and uniapp. It provides RBAC with JWT and casbin, a CRUD and tree-table code generator, a plugin system, payment gateways, scheduled jobs, and switchable storage and message-queue drivers. The README mentions AI development conventions for AI coding tools, but describes no AI runtime features.

- **+** Generates front-end and back-end CRUD and tree-table code from database tables
- **+** Plugin system with one-step create, install, update and uninstall
- **+** Message queue switchable between Kafka, Redis, RocketMQ, PostgreSQL and disk
- **+** Storage drivers include local, Aliyun OSS, Tencent COS, Qiniu and MinIO
- **−** README and docs are in Chinese only
- **−** AI is limited to development conventions; no LLM integration is described
- **−** No tagged releases
- **−** Payments cover Alipay, WeChat Pay and QQ Pay; no Stripe or other global gateway listed

<sub>Go · Needs GoFrame 2.10.3, Vue 3.5, Naive UI, uniapp, casbin · [Repo](https://github.com/bufanyun/hotgo) · [▶️ Demo ↗](https://hotgo.facms.cn/admin) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/hotgo/)</sub>

<a name="saas-boilerplate"></a>
### #&#8288;109 [ixartz/saas-boilerplate](https://github.com/ixartz/saas-boilerplate) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: popular (78) · Freshness: active (90) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.5k · MIT · Aug 2026</sub>

**Next.js SaaS starter with Clerk auth, teams, roles and Drizzle ORM.**

Next.js 16 and React 19 template with Tailwind CSS 4 and Shadcn UI. It includes a landing page, user dashboard, Clerk authentication with multi-tenancy, team invites and role-based access, and Drizzle ORM on PostgreSQL (PGlite locally, Neon suggested for production). Also ships next-intl i18n, Sentry, Vitest and Playwright tests. The README lists no built-in AI features.

- **+** Multi-tenancy, team invites and RBAC included in the free MIT version
- **+** Local dev runs on PGlite, so no external database is needed to start
- **+** Testing setup covers Vitest, Playwright, Storybook and visual regression, with GitHub Actions CI
- **+** Includes a saas-builder skill for Codex and Claude Code to scaffold from the repo
- **−** Authentication depends on Clerk, a hosted third-party service with its own keys
- **−** Stripe billing, dark mode and oRPC are only in paid Plus/Pro/Max versions
- **−** No AI features built in; the README documents none
- **−** Requires Node.js 24+, which may be newer than some environments

<sub>TypeScript · Needs Clerk, PostgreSQL (Neon suggested; PGlite for local dev), Sentry, Crowdin · GitHub template · ⚠️ .env file committed · sign-in: Clerk · [Repo](https://github.com/ixartz/saas-boilerplate) · [▶️ Demo ↗](https://react-saas.com) · [🌐 Site ↗](https://react-saas.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/saas-boilerplate/)</sub>

<a name="free-react-tailwind-admin-dashboard"></a>
### #&#8288;110 [free-react-tailwind-admin-dashboard](https://github.com/tailadmin/free-react-tailwind-admin-dashboard) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: known (40) · Freshness: active (100) · Maintenance: patchy (49) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2026</sub>

**React 19 and Tailwind v4 admin dashboard template in TypeScript.**

TailAdmin is a front-end admin dashboard template built on React 19, TypeScript and Tailwind CSS v4. The free edition ships one dashboard, 35+ dashboard components and 50+ UI elements, including tables, charts, calendar, auth forms and dark mode. It has no backend, and the AI Dashboard and AI Settings pages are UI pages.

- **+** Current stack: React 19, TypeScript, Tailwind CSS v4, Node.js 20 or later
- **+** Includes charts, tables, calendar, auth forms, dark mode, and RTL and multi-language support
- **+** MIT licensed, with versions for Next.js, Vue, Angular, Laravel and plain HTML
- **+** Includes an AGENTS.md for working with AI coding agents
- **−** Free edition has 1 dashboard; the other 6 dashboards are in the paid Pro version
- **−** No backend, database or billing; auth is forms only
- **−** AI pages cover token usage and model settings UI only, with no model integration documented
- **−** Free edition has community support only, and the Figma files are basic

<sub>JavaScript · Needs Node.js 20+ · [Repo](https://github.com/tailadmin/free-react-tailwind-admin-dashboard) · [▶️ Demo ↗](https://free-react-demo.tailadmin.com/) · [📖 Docs ↗](https://tailadmin.com/docs) · [🌐 Site ↗](https://tailadmin.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/free-react-tailwind-admin-dashboard/)</sub>

<a name="satus"></a>
### #&#8288;111 [satus](https://github.com/darkroomengineering/satus) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: known (36) · Freshness: active (100) · Maintenance: fair (56) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Dec 2026</sub>

**Next.js 16 starter for creative marketing sites with optional WebGL and Sanity.**

Satus is a Next.js 16 / React 19 template with Tailwind v4 plus CSS Modules, strict TypeScript, and a Bun and oxc toolchain. Sanity, Shopify, HubSpot, Mailchimp and a React Three Fiber WebGL module are opt-in, and `bun run setup:project` strips the ones you don't use. It targets content-driven sites with motion, not AI apps; it has no auth, payments or database.

- **+** Integrations (Sanity, Shopify, HubSpot, Mailchimp) isolated and removable with an interactive setup script
- **+** Env vars committed encrypted with dotenvx; CI builds without any key
- **+** Ships AGENTS.md, llms.txt and a manifest so coding agents can work in the repo
- **+** CI gates include Playwright e2e with a11y asserts, bun test and asset-weight budgets
- **−** No auth, payments or database/ORM included
- **−** Not an AI starter; no model or LLM integration in the README
- **−** Requires Node.js >= 24.20 and Bun >= 1.4.0
- **−** Without the dotenvx private key, the app throws on startup

<sub>TypeScript · Needs Node.js >= 24.20, Bun >= 1.4.0, dotenvx, Vercel (optional), Sanity (optional), Shopify (optional), HubSpot (optional), Mailchimp (optional) · GitHub template · env example file · [Repo](https://github.com/darkroomengineering/satus) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/satus/)</sub>

<a name="electron-react-app"></a>
### #&#8288;112 [electron-react-app](https://github.com/guasam/electron-react-app) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (30) · Freshness: active (100) · Maintenance: fair (72) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 807 · MIT · Oct 2026</sub>

**Electron desktop starter with React, Vite, TypeScript and type-safe IPC.**

Desktop app starter that wires Electron, React 19, Vite, Tailwind and shadcn/ui together, with IPC handled by electron-conveyor: modules defined in main give a typed renderer client with query, command, stream and event hooks. It also includes a custom themed window frame, titlebar menus, and cross-window state stores. The README describes no AI features, no auth, no billing and no database.

- **+** Renderer IPC client is inferred from main-process module definitions, with zod input validation
- **+** Custom window shell with titlebar, menus, shortcuts and dark/light theme on Windows, macOS, Linux
- **+** Welcome screen is isolated in one folder and removable with a single rm
- **+** A demo branch shows streaming, folder scan, system monitor and cross-window state
- **−** No AI, auth, billing or database integration; it is a bare desktop shell
- **−** IPC depends on electron-conveyor v0.4.1, a pre-1.0 library from the same author
- **−** Streams, events and middleware docs live in a separate repo
- **−** Examples are only on the demo branch, so main has few reference modules

<sub>TypeScript · Needs electron-conveyor, Node.js · [Repo](https://github.com/guasam/electron-react-app) · [📖 Docs ↗](https://github.com/guasam/electron-conveyor) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/electron-react-app/)</sub>

<a name="shadcndashboard"></a>
### #&#8288;113 [shadcndashboard](https://github.com/shadcndashboard/shadcndashboard) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: patchy (49) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 571 · MIT · Dec 2026</sub>

**React and Vite admin dashboard template using Shadcn UI and Tailwind v4.**

A front-end admin dashboard template built with React 19, Vite, TypeScript, Shadcn UI, Base UI and Tailwind CSS v4. It includes a dashboard with charts, Blog, Notes and Tickets apps, authentication pages, form layouts, a data table and a user profile page. It has no AI features and no backend; the README does not describe a database or auth provider.

- **+** Ships Blog, Notes and Tickets apps plus eight auth and error pages as ready views
- **+** Light/dark theming through a custom ThemeProvider and Tailwind CSS v4
- **+** Includes Recharts, TanStack Table and a TipTap editor already integrated
- **+** MIT licensed; plain npm install, dev server on port 5173
- **−** No AI functionality; it is a generic UI template, not an AI starter
- **−** Auth pages are UI only; no billing or database wiring is described
- **−** MIT license requires attribution link in the footer of your app
- **−** Single modern dashboard layout; no tagged releases published

<sub>TypeScript · Needs Node.js 18, 20 or 22+, npm · Docker · [Repo](https://github.com/shadcndashboard/shadcndashboard) · [▶️ Demo ↗](https://shadcndashboard-demo.vercel.app) · [📖 Docs ↗](https://shadcndashboard.dev/docs) · [🌐 Site ↗](https://shadcndashboard.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shadcndashboard/)</sub>

<a name="reui"></a>
### #&#8288;114 [reui](https://github.com/keenthemes/reui) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: popular (68) · Freshness: active (100) · Maintenance: weak (27) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.8k · MIT · Dec 2026</sub>

**Copy-paste shadcn/ui components and dashboard examples for React.**

ReUI is a component registry for shadcn/ui, installed through the shadcn CLI (for example `npx shadcn@latest add @reui/data-grid`). It has 27 in-house components that base shadcn/ui lacks, including Data Grid, Gantt, Kanban, Event Calendar and Filters, plus 1,264 composed examples shown in dashboard layouts. Each in-house component ships in Radix UI and Base UI versions, and the source is copied into your repo.

- **+** 27 components missing from base shadcn/ui, such as Data Grid, Gantt, Kanban and Cascader
- **+** Radix UI and Base UI versions for every in-house component
- **+** Copy-and-own model: no npm package dependency, source lives in your repo
- **+** Data Grid builds on TanStack Table v9 and Virtual, with pinning, virtualization and cell selection
- **−** Not an app starter: no auth, billing or database, only UI components
- **−** Requires React, Tailwind CSS 4 and the shadcn setup
- **−** Some blocks, such as 44 Data Grid blocks, are in the paid ReUI Pro
- **−** The README gives no detail on the MCP integration named in its title

<sub>TypeScript · Needs React 18+, Tailwind CSS 4+, shadcn/ui CLI · env example file · [Repo](https://github.com/keenthemes/reui) · [📖 Docs ↗](https://reui.io/docs) · [🌐 Site ↗](https://reui.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/reui/)</sub>

<a name="peopleinspace"></a>
### #&#8288;115 [peopleinspace](https://github.com/joreilly/peopleinspace) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · Apache-2.0 · Dec 2026</sub>

**Kotlin Multiplatform sample app showing ISS position and people in space.**

A Kotlin Multiplatform reference project where Android, Wear OS, iOS, desktop, Wasm web and WinUI 3 clients share one `common` module with Ktor, SQLDelight, Koin and view models. A small Ktor backend serves the people list from The Space Devs API, and an `mcp-server` module exposes the same shared code as an MCP tool for Claude Desktop. The README describes it as deliberately minimal, aimed at people learning KMP.

- **+** Covers Android, Wear OS, iOS, desktop, Wasm web and Windows from one shared module
- **+** Offline-first repository with SQLDelight as source of truth, ISS position polled every 10s
- **+** Includes a working Kotlin MCP SDK server over stdio, with a Claude Desktop config example
- **+** Listed as an official Kotlin Multiplatform docs sample; Maestro UI flow shared by Android and iOS
- **−** Not an AI project; the MCP server only returns the list of people in space
- **−** No auth, billing or app-level features, so it is a learning sample rather than a product base
- **−** Backend deployment is only tested on Google App Engine; no Docker or compose files
- **−** Depends on third-party APIs (Space Devs, wheretheiss.at, astroviewer.net) for all data

<sub>Kotlin · Needs JDK 17, Android Studio, Xcode, The Space Devs API, wheretheiss.at API, astroviewer.net · GitHub template · [Repo](https://github.com/joreilly/peopleinspace) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/peopleinspace/)</sub>

<a name="mvp-boilerplate"></a>
### #&#8288;116 [mvp-boilerplate](https://github.com/devtodollars/mvp-boilerplate) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: known (35) · Freshness: active (100) · Maintenance: patchy (47) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 996 · MIT · Nov 2026</sub>

**Flutter and Next.js startup template with Supabase auth and Stripe payments.**

A monorepo with a Flutter client (mobile, desktop, web) and a Next.js app, both using Supabase for email and SSO authentication. Stripe handles one-time payments and subscriptions through a webhook that syncs state to a Supabase table, plus Deno edge functions. PostHog, Loops.so, Sentry and GitHub Actions release pipelines are wired in. The README describes no built-in AI features.

- **+** Stripe subscriptions and one-time payments synced to Supabase via webhook and edge functions
- **+** Same auth and payments in both a Flutter app and a Next.js app
- **+** PostHog events link frontend and backend by user_id; Sentry stays off until a DSN is set
- **+** GitHub Actions deploy Netlify PR previews and publish Supabase functions
- **−** README lists no AI or model integration despite the list's AI focus
- **−** Frontend and backend tests are listed as unfinished
- **−** Automated mobile publishing and landing page template are still open issues
- **−** Needs several third-party accounts: Supabase, Stripe, PostHog, Loops, Netlify

<sub>TypeScript · Needs Supabase, Stripe, PostHog, Loops.so, Sentry, Netlify, GitHub Actions · GitHub template · env example file · [Repo](https://github.com/devtodollars/mvp-boilerplate) · [▶️ Demo ↗](https://nextjs.devtodollars.com) · [📖 Docs ↗](https://resources.devtodollars.com/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mvp-boilerplate/)</sub>

<a name="shrimpreel"></a>
### #&#8288;117 [shrimpreel](https://github.com/qianshuixia/shrimpreel) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: niche (18) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 509 · MIT · Dec 2026</sub>

**Cloudflare Workers template for photo-to-AI-dance-video SaaS sites.**

ShrimpReel is a TanStack Start (React 19) and Hono template for sites where a user uploads one photo and gets an AI video that follows a viral dance template. It includes Google sign-in, credit packs and subscriptions, a generation queue, admin pages and bilingual SEO content, all running on Cloudflare Workers, D1, R2, KV and Queues. Payments go through Waffo Pancake, Dodo or Stripe; video comes from fal.ai, yir.ai or NanoAPI.

- **+** Billing, credit ledger, refunds, disputes and admin dashboard are already wired in
- **+** Mock payment, video and moderation providers allow a full local run without charges
- **+** Scaffolder script and upstream-merge workflow keep many keyword sites in sync with one template
- **+** Includes takedown queue, photo retention limits, AI labels and upload moderation
- **−** Template itself is not deployed; ROADMAP lists parts not verified against real services
- **−** Code comments, ROADMAP and docs/ are in Chinese
- **−** Tied to Cloudflare services (D1, R2, KV, Queues); no portable deployment
- **−** Two-photo styles work only with the NanoAPI provider

<sub>TypeScript, fal.ai, yir.ai, NanoAPI · Needs Cloudflare Workers, D1, R2, KV, Queues, fal.ai, Waffo Pancake / Dodo Payments / Stripe, Google sign-in · Docker · [Repo](https://github.com/qianshuixia/shrimpreel) · [▶️ Demo ↗](https://christmasdanceai.com/?utm_source=github&utm_medium=referral&utm_campaign=shrimpreel) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shrimpreel/)</sub>

<a name="laravel-spa"></a>
### #&#8288;118 [laravel-spa](https://github.com/jeremykenedy/laravel-spa) <sub>score [59](../README.md#-how-we-rank "Score 59/100. Adoption: niche (2) · Freshness: active (100) · Maintenance: healthy (95) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 296 · MIT · Nov 2026</sub>

**Laravel 13 and Vue 3 SPA with auth, user management and roles.**

A Laravel 13 API with a separate Vue 3 front end built by Vite and styled with Tailwind CSS 4. It covers registration with email verification, password reset, Socialite login, an admin area, and roles and permissions management. It also includes user impersonation, a blog with posts, activity logs and browser session logout. It has no AI features; it is a general auth and admin boilerplate.

- **+** Admin GUI for users, roles, permissions, app settings and social login providers
- **+** Socialite login with 10+ providers, extendable through SocialiteProviders
- **+** Includes user impersonation, data download, self-deletion and activity logs
- **+** CI runs Composer validation, lint and build; feature and unit tests included
- **−** No AI functionality despite the list's focus
- **−** No Docker or compose files; setup is manual (MySQL, Composer, npm)
- **−** No billing mentioned in the README
- **−** Seeded users all use the password 'password' and must be changed before deploying

<sub>Vue · Needs PHP >= 8.4, Composer, Node.js >= 22.13, MySQL · env example file · [Repo](https://github.com/jeremykenedy/laravel-spa) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/laravel-spa/)</sub>

<a name="refine"></a>
### #&#8288;119 [refine](https://github.com/refinedev/refine) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: widely used (95) · Freshness: active (88) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 36k · MIT · Sep 2026</sub>

**Headless React framework for admin panels, dashboards and internal tools.**

Refine Core is a React meta-framework that supplies hooks and components for the CRUD parts of an app: authentication, access control, routing, data fetching, state via React Query, and i18n. It is headless, so UI is your own or one of the built-in integrations (Ant Design, Material UI, Mantine, Chakra UI). Data providers cover 15+ backends, including REST, GraphQL, Supabase, Strapi and Firebase.

- **+** Headless design works with Tailwind or any custom UI, plus Ant Design, MUI, Mantine, Chakra
- **+** Data provider connectors for 15+ backends including REST, GraphQL, Supabase, Hasura, Firebase
- **+** Works with Next.js, Remix, React Native and Electron through a router interface
- **+** Built-in auth, access control, live updates, audit logs and i18n hooks
- **−** Not an AI project: AI features are only in a separate hosted Refine agent
- **−** React and TypeScript only; no support for other frontend frameworks
- **−** Not a backend or boilerplate; you supply the API and database
- **−** Last tagged release is 2026-04-02, months behind recent commits

<sub>TypeScript · Needs Node.js, React, a backend API (REST, GraphQL, Supabase, etc.) · [Repo](https://github.com/refinedev/refine) · [▶️ Demo ↗](https://refine.dev/core/?playground=true) · [📖 Docs ↗](https://refine.dev/core/docs/) · [🌐 Site ↗](https://refine.dev/core/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/refine/)</sub>

<a name="bullet-train"></a>
### #&#8288;120 [bullet_train](https://github.com/bullet-train-co/bullet_train) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: known (47) · Freshness: active (100) · Maintenance: patchy (47) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Nov 2026</sub>

**Ruby on Rails template for building multi-tenant SaaS apps.**

Bullet Train is a Ruby on Rails application template for SaaS products. You clone it (not fork), run bin/configure and bin/setup, and it serves locally on port 3000 using PostgreSQL and Redis for Action Cable and job queues. The README describes no AI features, so it fits this list only as a general SaaS starter.

- **+** MIT-licensed Rails template with bin/configure, bin/setup and bin/dev scripts
- **+** Deploy buttons for Render (about $30/month) and Heroku (about $140/month)
- **+** Standard Rails stack: PostgreSQL, Redis, Action Cable, background jobs
- **+** Developer docs and a community Discord server
- **−** README mentions no built-in AI or LLM integration
- **−** Ruby on Rails only; Node and Yarn also required
- **−** Homebrew setup steps cover macOS only
- **−** Setup needs manual rbenv, nvm and shell configuration

<sub>Ruby · Needs PostgreSQL, Redis, Ruby (rbenv), Node.js (nvm), Yarn · Docker · [Repo](https://github.com/bullet-train-co/bullet_train) · [📖 Docs ↗](https://bullettrain.co/docs) · [🌐 Site ↗](https://bullettrain.co) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/bullet-train/)</sub>

<a name="velobase-harness"></a>
### #&#8288;121 [velobase-harness](https://github.com/velobase/velobase-harness) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: patchy (46) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 616 · MIT · Dec 2026</sub>

**Next.js AI SaaS boilerplate with credits, payments, workers and anti-abuse.**

Next.js 15 and TypeScript starter that adds the monetization layer an AI app needs: credit ledger, subscriptions, Stripe and NowPayments, BullMQ workers, and an admin area. It also includes multi-LLM chat, affiliate and referral tracking, server-side ad attribution, and free-credit abuse controls such as Turnstile and rate limits. Runs on PostgreSQL and Redis, with an optional Hono API service.

- **+** Credit ledger, orders, subscriptions and promo codes included, not just auth and a checkout page
- **+** Anti-abuse controls: Turnstile, disposable-email checks, guest quotas, credit clawbacks
- **+** Web, BullMQ worker and optional Hono API run as one process or split services
- **+** Local start needs no external accounts; seeded admin sign-in via pnpm dev:local
- **−** Requires PostgreSQL and Redis even for local development
- **−** Payment docs cover only Stripe and NowPayments
- **−** No general unit-test script; only service-mode smoke tests
- **−** Real model calls, payments and email need your own provider connections

<sub>TypeScript, multi-LLM chat (providers unknown) · Needs PostgreSQL 16, Redis 7, Docker, Node.js, pnpm, Stripe, NowPayments · GitHub template · Docker · env example file · sign-in: Auth.js · [Repo](https://github.com/velobase/velobase-harness) · [📖 Docs ↗](https://github.com/velobase/velobase-harness/blob/main/docs/en/README.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/velobase-harness/)</sub>

<a name="south-admin-react"></a>
### #&#8288;122 [south-admin-react](https://github.com/southliu/south-admin-react) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (23) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 583 · MIT · Dec 2026</sub>

**React and Vite admin dashboard frontend with file-based routing and permissions.**

Frontend template for admin back offices, built with React, TypeScript, Vite, Ant Design, zustand and UnoCSS. Routes are generated from the pages folder, with KeepAlive tabs, a virtual-scroll table, and menus and permissions taken from backend endpoints. It has no AI features of its own; the only AI tie-in is Claude Code skills that scaffold pages and clear the demo content.

- **+** Routes are generated from the folder layout, with configurable exclusion rules
- **+** Menus and page permissions can come from backend endpoints or a static menu file
- **+** Claude Code skills and VS Code snippets scaffold new pages, models and API files
- **+** Init script removes demo pages and their imports, with a dry-run preview
- **−** No AI functionality; it is a generic admin UI, so it fits this list loosely
- **−** Frontend only; login, menu and permission APIs need one of the separate backend repos
- **−** README is in Chinese only, and the install notes assume the npmmirror registry
- **−** pnpm monorepo needs the -w flag for every new dependency

<sub>TypeScript · Needs pnpm, Node.js, backend API (south-admin-gin, fastApi, django or nest) · GitHub template · ⚠️ .env file committed · [Repo](https://github.com/southliu/south-admin-react) · [▶️ Demo ↗](https://southliu.top/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/south-admin-react/)</sub>

<a name="django-base-site"></a>
### #&#8288;123 [django-base-site](https://github.com/epicserve/django-base-site) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: niche (15) · Freshness: active (100) · Maintenance: fair (63) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 449 · MIT · Dec 2026</sub>

**Django 6 and Vue 3 SaaS starter with orgs, teams, and Stripe billing.**

Opinionated Django project template for B2B SaaS. It ships a Vue 3 SPA on Vite and Tailwind 4, a Django Ninja API, and allauth headless auth with TOTP and passkeys. First-party apps cover organizations, teams, notifications, and opt-in Stripe subscriptions. Local development runs through Docker Compose with Postgres, Mailpit, and S3-compatible storage.

- **+** Multi-tenant organizations, invites, teams, and notifications are already built
- **+** Stripe billing is opt-in with per-seat sync, webhook dedupe, and feature gating
- **+** Auth includes TOTP, recovery codes, and WebAuthn passkeys through allauth headless
- **+** Includes pytest, Playwright e2e, CI workflow, and debugger setup for several editors
- **−** No AI features in the README; the 'AI built in' fit for this list is weak
- **−** Requires Docker, Just, uv, and bun installed locally
- **−** Frontend is fixed to Vue 3; swapping in React means rewriting the SPA
- **−** No tagged releases; the template is installed from the main branch archive

<sub>Python · Needs Docker, Docker Compose, Just, uv, bun, PostgreSQL, Celery, Silo (S3-compatible storage), Mailpit, Stripe (optional) · [Repo](https://github.com/epicserve/django-base-site) · [📖 Docs ↗](http://django-base-site.readthedocs.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/django-base-site/)</sub>

<a name="vitesse"></a>
### #&#8288;124 [vitesse](https://github.com/antfu-collective/vitesse) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: widely used (81) · Freshness: active (100) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.4k · MIT · Oct 2026</sub>

**Opinionated Vue 3 and Vite starter with file routing, Pinia and UnoCSS.**

Vitesse is a TypeScript starter template for Vue 3 single-page apps built on Vite, pnpm and Rolldown. It preconfigures file-based routing, layouts, component and API auto-imports, Pinia, i18n, PWA support, Markdown pages and static-site generation with vite-ssg. It contains no AI, auth, billing or database code, and the README recommends Nuxt for new Vue projects.

- **+** File routing, layouts, auto-imports, Pinia, i18n and PWA preconfigured in one template
- **+** SSG via vite-ssg with critical CSS and sitemap generation
- **+** Vitest unit tests and Cypress E2E on GitHub Actions already wired
- **+** Includes a Docker production build and Netlify zero-config deploy
- **−** README recommends Nuxt instead and warns of slower updates
- **−** No AI, auth, billing or database integration
- **−** Strongly opinionated stack; README points to forks for other choices
- **−** Needs recent Node.js (22.22.2+, 24.15.0+ or 26+) and pnpm

<sub>TypeScript · Needs Node.js 22.22.2+, pnpm · GitHub template · Docker · [Repo](https://github.com/antfu-collective/vitesse) · [▶️ Demo ↗](https://vitesse.netlify.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vitesse/)</sub>

<a name="buildadmin"></a>
### #&#8288;125 [buildadmin](https://github.com/build-admin/buildadmin) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: popular (53) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · Apache-2.0 · Dec 2026</sub>

**Vue 3 and ThinkPHP 8 admin panel with visual CRUD code generation.**

BuildAdmin is a back-office admin system built on Vue 3, TypeScript, Vite, Pinia, Element Plus and ThinkPHP 8. It generates CRUD code from a drag-and-drop designer, includes a built-in web terminal for dependency installs, and ships role-based permissions, a global data recycle bin and field-level change history. AI appears only as an option for designing tables during CRUD generation.

- **+** Visual CRUD generator creates tables and code, with 25 form component types
- **+** Data recycle bin and field-level change history with rollback built in
- **+** Permissions with unlimited nesting, dynamic routes, menus and button-level nodes
- **+** Apache-2.0 with free commercial use; web/ frontend can be deployed separately
- **−** Documentation and community are mainly in Chinese
- **−** AI is limited to optional AI table design; not an AI-native starter
- **−** No Docker or compose files in the repository
- **−** Persistent-memory HTTP and WebSocket need the separate Workerman module

<sub>Vue · Needs PHP 8, ThinkPHP 8.1, Node.js · [Repo](https://github.com/build-admin/buildadmin) · [▶️ Demo ↗](https://demo.buildadmin.com) · [📖 Docs ↗](https://doc.buildadmin.com/) · [🌐 Site ↗](https://uni.buildadmin.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/buildadmin/)</sub>

<a name="start-ui-web"></a>
### #&#8288;126 [start-ui-web](https://github.com/bearstudio/start-ui-web) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: known (46) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Dec 2026</sub>

**TanStack Start web app starter with oRPC, Prisma, Better Auth and shadcn/ui.**

Full-stack web starter from BearStudio, scaffolded with `pnpm create start-ui -t web`. It combines TanStack Start, React, Tailwind, shadcn/ui, oRPC, Prisma on PostgreSQL and Better Auth, with Storybook, Vitest and Playwright set up. It has no AI features of its own; it is a general web app boilerplate.

- **+** Auth, Prisma/PostgreSQL, S3-compatible storage and email run locally through a Docker Compose stack
- **+** Includes Storybook, Vitest and Playwright E2E, plus react-email templates with a preview server
- **+** Generates OpenAPI docs for the backend at /api/openapi/app
- **+** Production Dockerfile runs as non-root user on port 3000 with a HEALTHCHECK
- **−** No AI or model integration in the README; it is a generic web starter
- **−** Needs Node.js 22 or newer, pnpm, and Docker or a PostgreSQL database
- **−** Uses the TypeScript 7 native compiler, so editors need a separate extension to match CI

<sub>TypeScript · Needs Node.js >= 22, pnpm, PostgreSQL, Docker, S3-compatible storage, SMTP server · GitHub template · Docker · env example file · sign-in: Better Auth · [Repo](https://github.com/bearstudio/start-ui-web) · [📖 Docs ↗](https://docs.web.start-ui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/start-ui-web/)</sub>

<a name="django-tailwind"></a>
### #&#8288;127 [django-tailwind](https://github.com/timonweb/django-tailwind) <sub>score [56](../README.md#-how-we-rank "Score 56/100. Adoption: known (46) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.8k · MIT · Nov 2026</sub>

**Django app generator that wires Tailwind CSS v4 into a project with hot reload.**

django-tailwind generates a Django app (named theme by default) containing a Tailwind CSS v4 setup, plus management commands to install, build and run it. It supports a standalone binary mode that needs no Node.js, or an npm-based mode. It is a front-end styling integration, not an AI project; the only AI link is an llms.txt file for agent-driven setup.

- **+** Standalone binary mode works without installing Node.js
- **+** `tailwind dev` starts the Django and Tailwind dev servers with one command
- **+** Hot reloads CSS, config files and Django templates during development
- **+** Optional DaisyUI integration and a command for installing Tailwind plugins
- **−** Not an AI tool; it fits this list only through its llms.txt agent-install file
- **−** Requires Python 3.11+ and Django 5.2+, which excludes older projects
- **−** `tailwind init` needs the cookiecutter extra installed
- **−** Npm mode requires Node.js 22 or newer

<sub>Python · Needs Python 3.11+, Django 5.2+, Node.js 22+ (npm mode only) · [Repo](https://github.com/timonweb/django-tailwind) · [📖 Docs ↗](https://django-tailwind.readthedocs.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/django-tailwind/)</sub>

<a name="storefront"></a>
### #&#8288;128 [storefront](https://github.com/saleor/storefront) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: known (45) · Freshness: active (100) · Maintenance: weak (30) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · custom license · Dec 2026</sub>

**Next.js 16 storefront template for the Saleor commerce API.**

Paper is a Next.js 16 / React 19 storefront for a Saleor backend, with product pages, a cart drawer, an account area and a server-rendered checkout (v2) with Stripe and a dummy gateway. It routes by /{locale}/{channel}, uses Cache Components with Partial Prerendering and tag-based webhook revalidation, and ships AGENTS.md plus 21 rule files for AI assistants. It needs a running Saleor instance.

- **+** Checkout v2 uses server components and actions, with a gateway registry (Stripe, Dummy)
- **+** Locale and channel URL routing with seven built-in locales and translated slugs
- **+** Tag-based cache invalidation via /api/revalidate webhooks, with TTL fallback
- **+** Includes AGENTS.md and 21 task rules for AI coding assistants
- **−** Requires a separate Saleor backend; it does not run standalone
- **−** README says it is a new release and to expect rough edges
- **−** Saleor Cloud Paper app for webhooks and preview is Saleor Cloud only
- **−** License is reported as NOASSERTION, so terms need manual checking

<sub>TypeScript · Needs Saleor API (GraphQL), Stripe (optional payments), Node.js and pnpm · Docker · env example file · [Repo](https://github.com/saleor/storefront) · [▶️ Demo ↗](https://storefront.saleor.io/) · [📖 Docs ↗](https://docs.saleor.io/docs/3.x) · [🌐 Site ↗](https://saleor.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/storefront/)</sub>

<a name="hikari"></a>
### #&#8288;129 [hikari](https://github.com/coremvp/hikari) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 387 · custom license · Oct 2026</sub>

**Next.js SaaS starter with Supabase auth, Stripe subscriptions, Docs and Blog.**

Hikari is a Next.js starter for an individual-account app with email/password auth through Supabase, a protected Dashboard, and recurring Stripe subscriptions. Checkout, signed webhooks, persisted subscription state and server-side access checks are wired together, with Hono API routes and Drizzle repositories. Docs and Blog are local MDX. It is the free edition of the commercial CoreMVP; organizations, projects and one-time payments are not included.

- **+** Webhook verifies signatures, re-fetches the subscription, and serializes updates with a Postgres lock
- **+** Local setup uses Supabase CLI via bun install; no hosted accounts needed to sign up
- **+** Ships unit, DB integration and Playwright E2E tests, including a Stripe test-mode journey
- **+** Clear layering: Hono API, services, Drizzle repositories, providers
- **−** No AI features are described in the README despite the list's theme
- **−** Organizations, persisted Projects, lifetime payments and guest checkout are only in paid CoreMVP
- **−** Dashboard charts and Organization/Project selectors are placeholder examples
- **−** Requires Bun 1.3.14, Node 20.19+ and a running Docker daemon for local dev

<sub>TypeScript · Needs Supabase, Stripe, Vercel, Docker, Bun, Node.js · env example file · sign-in: Supabase Auth · [Repo](https://github.com/coremvp/hikari) · [▶️ Demo ↗](https://nextjs.coremvp.com) · [🌐 Site ↗](https://coremvp.com/en/products/nextjs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/hikari/)</sub>

<a name="xxl-boot"></a>
### #&#8288;130 [xxl-boot](https://github.com/xuxueli/xxl-boot) <sub>score [55](../README.md#-how-we-rank "Score 55/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 359 · GPL-3.0 · Dec 2026</sub>

**Java admin platform with RBAC, code generator, and Vue, React or monolith UI.**

XXL-BOOT is a Java back-office starter kept as a monorepo with three modes: a monolith, a Vue front end with a separate back end, and a React front end with a separate back end. It includes RBAC user, role, menu and organization management, audit logs, a code generator driven by table-creation SQL, and a drag-and-drop form builder. It also ships AI coding skills for each mode.

- **+** Three UI modes (monolith, Vue, React) in one repository
- **+** Code generator produces controller, service, mapper, entity and pages from table SQL
- **+** Built-in RBAC with button-level permissions, audit log, online user kick and system monitoring
- **+** Bundled AI skills per mode guide coding assistants to follow platform conventions
- **−** GPL-3.0 license imposes copyleft obligations on derived products
- **−** Documentation is in Chinese; UI offers only Chinese and English
- **−** AI is limited to coding skills; no LLM features in the app itself
- **−** No Docker or compose files in the repository

<sub>Java · [Repo](https://github.com/xuxueli/xxl-boot) · [📖 Docs ↗](https://www.xuxueli.com/xxl-boot/) · [🌐 Site ↗](https://www.xuxueli.com/xxl-boot/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/xxl-boot/)</sub>

<a name="kotlin-android-template"></a>
### #&#8288;131 [kotlin-android-template](https://github.com/cortinico/kotlin-android-template) <sub>score [54](../README.md#-how-we-rank "Score 54/100. Adoption: known (48) · Freshness: active (100) · Maintenance: weak (21) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Dec 2026</sub>

**Kotlin Android project template with detekt, ktlint and GitHub Actions CI.**

GitHub template for a Kotlin-only Android project with four sample modules: app, Android library, Kotlin library and a Jetpack Compose library. It ships with detekt and ktlint static analysis, a Gradle Kotlin DSL build with a version catalog, and GitHub Actions workflows for pre-merge checks and publishing to Maven Central. It contains no AI features.

- **+** CI works on first push: wrapper validation, build/check, snapshot and release publishing workflows
- **+** detekt with formatting (ktlint) rules preconfigured via config/detekt/detekt.yml
- **+** Shared build logic in buildSrc plus a libs.versions.toml version catalog
- **+** Includes sample Espresso, instrumentation and JUnit tests
- **−** No AI, model or LLM functionality; a generic Android scaffold
- **−** No auth, billing or backend wired in
- **−** App ID, manifests and source packages must be renamed by hand
- **−** Maven Central publishing requires configuring four Sonatype and GPG secrets

<sub>Kotlin · Needs Gradle, Android Studio or IntelliJ IDEA, GitHub Actions, Sonatype / Maven Central (for publishing) · GitHub template · [Repo](https://github.com/cortinico/kotlin-android-template) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/kotlin-android-template/)</sub>

<a name="autoform"></a>
### #&#8288;132 [autoform](https://github.com/vantezzen/autoform) <sub>score [53](../README.md#-how-we-rank "Score 53/100. Adoption: popular (62) · Freshness: active (100) · Maintenance: weak (13) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.5k · MIT · Nov 2026</sub>

**Renders React forms automatically from Zod, Yup or Joi schemas.**

AutoForm is a TypeScript library that takes an existing validation schema and renders a working form, mapping fields to input components and wiring validation. It has official packages for Material UI, shadcn/ui, Mantine, Ant Design and Chakra UI, and works with React Hook Form or TanStack Form. It also ships an agent skill file, though it is not an AI tool itself.

- **+** Reuses existing Zod, Yup or Joi schemas, so no field wiring code
- **+** Official renderers for MUI, shadcn/ui, Mantine, Ant Design and Chakra UI
- **+** Supports both React Hook Form and TanStack Form
- **+** fieldConfig option and replaceable renderer for customizing output
- **−** Not an AI project; fits this list only through its bundled agent skill
- **−** Aimed at simple forms and internal tools, not full form-builder needs
- **−** Does not cover every schema edge case; complex forms need custom renderer work
- **−** No tagged releases listed in the repository metadata

<sub>TypeScript · Needs React, react-hook-form or @tanstack/react-form, zod, yup or joi · [Repo](https://github.com/vantezzen/autoform) · [📖 Docs ↗](https://autoform.vantezzen.io/docs) · [🌐 Site ↗](https://autoform.vantezzen.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/autoform/)</sub>

<a name="square-ui"></a>
### #&#8288;133 [square-ui](https://github.com/zerostaticthemes/square-ui) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (74) · Freshness: active (95) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.2k · custom license · Sep 2026</sub>

**Next.js and shadcn/ui admin dashboard templates in Radix and Base UI variants.**

Square UI is a collection of free admin templates built with Next.js, TypeScript, Tailwind CSS and shadcn/ui. It includes dashboards, email, calendar, file manager, kanban, CRM and HR layouts, each with a live demo, in separate Radix UI (templates/) and Base UI (templates-baseui/) directories. Only one free template is an AI chat interface, and the README points to a paid Pro collection.

- **+** 19 free templates, each with a hosted live demo
- **+** Every free template ships in both Radix UI and Base UI variants
- **+** Plain Next.js, TypeScript and Tailwind stack, easy to copy into an existing app
- **+** Covers dashboards, email, calendar, files, maps, kanban and chat layouts
- **−** UI layouts only; README mentions no auth, billing or database wiring
- **−** Only one free template is an AI chat UI, with no model integration described
- **−** Larger Pro templates require a commercial license and purchase
- **−** License is reported as NOASSERTION; README states no license terms

<sub>TypeScript · Needs Next.js, Tailwind CSS, shadcn/ui · [Repo](https://github.com/zerostaticthemes/square-ui) · [▶️ Demo ↗](https://square-ui-chat.vercel.app) · [🌐 Site ↗](https://square.lndevui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/square-ui/)</sub>

<a name="authkit"></a>
### #&#8288;134 [authkit](https://github.com/workos/authkit) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: popular (61) · Freshness: active (93) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.4k · MIT · Sep 2026</sub>

**Example Next.js app for WorkOS AuthKit, with hosted and custom sign-in UI.**

Example Next.js app showing two ways to add WorkOS User Management authentication: redirecting to AuthKit's hosted, themeable UI, or building your own sign-in screens against the headless APIs. The custom UI examples cover Google, Microsoft and GitHub OAuth plus SSO callbacks. It requires a WorkOS account and API credentials to run.

- **+** Covers both hosted UI and headless custom UI approaches in one repo
- **+** Includes OAuth callbacks for Google, Microsoft and GitHub, plus SSO
- **+** Hosted UI can move to a custom domain such as auth.yourapp.com
- **+** MIT licensed, runs locally with npm install and npm run dev
- **−** Requires a WorkOS account; auth is handled by a proprietary hosted service
- **−** Example code only, with no billing, database or AI features
- **−** Redirect URLs must be added manually in the WorkOS dashboard
- **−** No tagged releases

<sub>TypeScript · Needs WorkOS account, WorkOS Client ID and API key, Node.js and npm · env example file · sign-in: WorkOS · [Repo](https://github.com/workos/authkit) · [📖 Docs ↗](https://workos.com/docs/user-management) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/authkit/)</sub>

<a name="nextgen"></a>
### #&#8288;135 [nextgen](https://github.com/mattbrictson/nextgen) <sub>score [51](../README.md#-how-we-rank "Score 51/100. Adoption: niche (10) · Freshness: active (100) · Maintenance: fair (60) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 386 · MIT · Dec 2026</sub>

**Interactive Rails 8.1 app generator with optional Vite, RSpec and extra gems.**

Nextgen is a Ruby gem that replaces `rails new` with interactive prompts for choosing the stack of a new Rails 8.1 app. It layers opt-in enhancements on the default Rails setup, such as Vite via vite_rails, RSpec, Yarn or npm, a custom RuboCop config, and gems like sidekiq and factory_bot_rails. Each enhancement is applied as its own git commit so it can be reviewed or reverted.

- **+** Each enhancement is a separate git commit, so changes are easy to audit and revert
- **+** Opt-in Vite setup with vite_rails, bin/dev script and Vite-friendly test config
- **+** Choice of Minitest or RSpec, Yarn or npm, with CI jobs and Dockerfile adjusted
- **+** Adds CI jobs based on the gems and packages you installed
- **−** Rails only; targets Rails 8.1 and the next pre-release version
- **−** Not AI-related; no auth, billing or AI features are generated
- **−** Needs Ruby 3.2+ and Rubygems 3.4.8+; Yarn still needed in some cases
- **−** Ignores your ~/.railsrc file

<sub>Ruby · Needs Ruby 3.2+, Rubygems 3.4.8+, Node 20.9+ and Yarn (for Vite or Node options), PostgreSQL (optional) · [Repo](https://github.com/mattbrictson/nextgen) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nextgen/)</sub>

<a name="next-saas-stripe-starter"></a>
### #&#8288;136 [next-saas-stripe-starter](https://github.com/mickasmt/next-saas-stripe-starter) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: popular (58) · Freshness: active (100) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Sep 2026</sub>

**Next.js SaaS starter with Better Auth, Drizzle, Neon and Stripe billing.**

Next.js 16 SaaS boilerplate with Google sign-in via Better Auth, Neon Postgres through Drizzle, and Stripe Checkout, customer portal and webhooks. Auth, billing, admin, docs, blog and changelog are modules toggled in config/features.ts, and `pnpm modules:prune` deletes the ones you don't want. Teams, seat billing, onboarding and emails are only in a paid Pro version.

- **+** Each module is a feature flag; disabled routes 404 and endpoints are refused
- **+** `pnpm modules:prune` lists and deletes a module's routes, components and packages
- **+** Stripe Checkout, customer portal and webhooks included, with plan prices read from Stripe
- **+** MDX docs, blog and changelog via Fumadocs, plus admin panel in the free version
- **−** Teams, seat billing, onboarding and Resend emails are Pro only ($99-$149)
- **−** Google is the only sign-in provider listed
- **−** Requires Neon Postgres and Stripe accounts for auth and billing modules
- **−** No AI features described in the README despite the list context

<sub>TypeScript · Needs Neon Postgres, Stripe, Google OAuth · env example file · sign-in: Better Auth · [Repo](https://github.com/mickasmt/next-saas-stripe-starter) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-saas-stripe-starter/)</sub>

<a name="startup-nextjs"></a>
### #&#8288;137 [startup-nextjs](https://github.com/nextjstemplates/startup-nextjs) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: known (45) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · MIT · Dec 2026</sub>

**Next.js and Tailwind landing page template for startup and SaaS sites.**

A free Next.js 16 and Tailwind CSS v4 website template in TypeScript, with standard landing page sections, dark and light themes, and a blog layout. It is a marketing site starter with no AI features. Auth, database, payments and the Sanity-backed blog are only in the paid Pro version.

- **+** MIT licensed and allowed in commercial projects
- **+** Current stack: Next.js 16, Tailwind v4, TypeScript
- **+** Dark and light themes included
- **+** Live demos for both Free and Pro versions
- **−** No AI features in the free template
- **−** Auth, database, payments and functional blog are Pro only
- **−** One homepage variation in the free version
- **−** No email support in the free version

<sub>TypeScript · GitHub template · [Repo](https://github.com/nextjstemplates/startup-nextjs) · [▶️ Demo ↗](https://startup.nextjstemplates.com/) · [📖 Docs ↗](https://nextjstemplates.com/docs) · [🌐 Site ↗](https://nextjstemplates.com/templates/startup) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/startup-nextjs/)</sub>

<a name="claude-directory"></a>
### #&#8288;138 [claude-directory](https://github.com/pulkitxm/claude-directory) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: patchy (40) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 705 · custom license · Nov 2026</sub>

**145 front-end UI experiments: landing pages, heroes, shaders, design systems.**

A repository of 145 standalone UI experiments grouped into nine folders: landing pages (77), UI design systems (32), portfolios (12), hero sections, shaders, templates, components, animations and one 3D walkthrough. Each project has its own directory, and there is a preview gallery plus a live site. The README does not describe any AI features or the stack beyond `make test` and `make build`.

- **+** 145 projects, each in its own directory, easy to copy out
- **+** Covers varied styles: shaders, design systems, portfolios, hero sections
- **+** Preview gallery and live site allow browsing before cloning
- **+** Makefile provides `make test` and `make build` entry points
- **−** No per-project description, framework or setup instructions in the README
- **−** No AI functionality is documented, so fit for an AI list is unclear
- **−** License is detected as NOASSERTION, with third-party notices kept separately
- **−** Not a single starter: no auth, billing or backend included

<sub>CSS · [Repo](https://github.com/pulkitxm/claude-directory) · [▶️ Demo ↗](https://claude-directory.pulkitxm.com/) · [🌐 Site ↗](https://pulkit.page/claude-directory/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/claude-directory/)</sub>

<a name="b2b-saaskit"></a>
### #&#8288;139 [b2b-saaskit](https://github.com/fogbender/b2b-saaskit) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: niche (27) · Freshness: active (100) · Maintenance: patchy (39) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 684 · MIT · Dec 2026</sub>

**Astro and React starter for B2B SaaS with organizations, auth and Postgres.**

A TypeScript starter for SaaS products where the customer is a team. It ships a working example app, Prompts with Friends, built on Astro, React, Tailwind, tRPC and Drizzle ORM. Auth, database and secrets rely on PropelAuth, Supabase Postgres and Doppler, with Stripe, PostHog, Fogbender and Vercel optional.

- **+** Full example app with organizations and team invites, not an empty scaffold
- **+** Typed stack: tRPC, Zod, TanStack Query and Drizzle migrations
- **+** Per-route choice of SSG or SSR through Astro prerender setting
- **+** Third-party services all have free starter plans, per the README
- **−** Requires PropelAuth, Supabase and Doppler accounts; no self-hosted path described
- **−** Deployment guide targets Vercel only
- **−** No Docker or compose files
- **−** AI is only the example app's GPT prompt sharing, no model integration provided

<sub>TypeScript · Needs Doppler, Supabase (Postgres), PropelAuth, Stripe (optional), Vercel (optional), Fogbender (optional), PostHog (optional) · ⚠️ .env file committed · [Repo](https://github.com/fogbender/b2b-saaskit) · [▶️ Demo ↗](https://PromptsWithFriends.com) · [📖 Docs ↗](http://promptswithfriends.com/setup) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/b2b-saaskit/)</sub>

<a name="skyve"></a>
### #&#8288;140 [skyve](https://github.com/skyvers/skyve) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 501 · LGPL-2.1 · Dec 2026</sub>

**Java low-code framework that builds enterprise apps from XML metadata.**

Skyve is a Java framework where applications are declared as XML metadata (modules, documents, views) and interpreted at runtime for persistence, UI, security and search. One view definition renders to JSF/PrimeFaces, SmartClient, Vue and Flutter, on MySQL, MariaDB, PostgreSQL, SQL Server or H2. The README argues the constrained, statically validated metadata suits AI-assisted development.

- **+** Declarative role-based CRUD with row-level scoping and multi-tenant isolation built in
- **+** Whole metadata model is statically validated on build via generateDomain
- **+** One view definition renders to JSF/PrimeFaces, SmartClient, Vue and Flutter
- **+** Supports MySQL, MariaDB, PostgreSQL, SQL Server and H2; Oracle in beta
- **−** Setup needs a JDK, Maven, WildFly, datasource XML and a JSON settings file
- **−** Learning curve for Skyve-specific concepts such as documents, modules and customers
- **−** AI angle is a development workflow, not a built-in LLM integration
- **−** No Docker or compose setup in the repository; instructions assume Eclipse and WildFly

<sub>Java · Needs Java 11+ JDK, Maven, WildFly 20+, MySQL, MariaDB, PostgreSQL, SQL Server or H2 · [Repo](https://github.com/skyvers/skyve) · [📖 Docs ↗](https://github.com/skyvers/skyve-dev-guide) · [🌐 Site ↗](https://skyve.org/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/skyve/)</sub>

<a name="orange"></a>
### #&#8288;141 [orange](https://github.com/yluiop123/orange) <sub>score [50](../README.md#-how-we-rank "Score 50/100. Adoption: niche (17) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 495 · MIT · Nov 2026</sub>

**Admin console reference with React, Vue, Angular frontends and six backends.**

Orange is a permission-first admin console implemented three times on the frontend (React, Vue, Angular) and six times on the backend (Spring Boot, Go, NestJS, ASP.NET Core, Rust, FastAPI). All share one HTTP contract and data model. It covers JWT login with refresh cookies, users, roles, organizations and permissions, plus demo dashboard pages.

- **+** Same API contract and schema across 3 frontends and 6 backends, so stacks are comparable
- **+** Auth includes rotating HttpOnly refresh cookie, login lockout and forced first-login password change
- **+** SQL for seven dialects; PostgreSQL, MySQL, MariaDB and SQLite run at runtime
- **+** Frontends run alone with an in-browser mock, no backend needed to browse
- **−** No AI features in the README; it is a generic admin console, not an AI starter
- **−** No Docker or compose files; each stack needs its own toolchain (Java 25, .NET 10, etc.)
- **−** openGauss, OceanBase and GoldenDB have static SQL only, no runtime support
- **−** Stacks share nothing at runtime, so fixes must be repeated across implementations

<sub>TypeScript · Needs PostgreSQL, MySQL, MariaDB, SQLite, Node.js, pnpm · [Repo](https://github.com/yluiop123/orange) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/orange/)</sub>

<a name="papermark"></a>
### #&#8288;142 [papermark](https://github.com/papermark/papermark) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: widely used (81) · Freshness: recent (75) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 9.6k · custom license · Aug 2026</sub>

**Document sharing with tracked links, custom domains and analytics, like DocSend.**

Papermark is a Next.js and TypeScript app for sharing documents through custom links, with a custom domain, branding and view analytics. It stores data in PostgreSQL through Prisma, uses NextAuth for login, and sends analytics events to Tinybird. The README describes no AI features, so it fits this list only as a SaaS-style app base.

- **+** Custom domains and branding on shared document links
- **+** Standard stack: Next.js, Prisma, PostgreSQL, NextAuth, shadcn/ui
- **+** Self-hostable with a short setup: npm install, .env, Prisma init, npm run dev
- **+** Includes Stripe billing and Resend email integrations in the stack
- **−** No AI features described in the README
- **−** Requires external services: Tinybird, Resend and S3 or Vercel Blob
- **−** No Dockerfile or compose file detected; setup is a manual Node install
- **−** Page-by-page analytics is listed as upcoming, not shipped

<sub>TypeScript · Needs Node.js >= 18.17.0, PostgreSQL, AWS S3 or Vercel Blob, Resend, Tinybird, Stripe · env example file · sign-in: Auth.js · [Repo](https://github.com/papermark/papermark) · [🌐 Site ↗](https://www.papermark.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/papermark/)</sub>

<a name="ai-fullstack-saas-boilerplate"></a>
### #&#8288;143 [AI-Fullstack-SaaS-Boilerplate](https://github.com/alan345/ai-fullstack-saas-boilerplate) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: known (43) · Freshness: recent (70) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Fastify, tRPC and React SaaS base with Better Auth and SSE chat.**

A pnpm monorepo: a Fastify server with tRPC routers on port 2022, Drizzle over Postgres, Better Auth with user impersonation, and a Vite React 19 client with React Router that ships as static files. The AI feature is an OpenAI chat streamed over server-sent events, an external-API example and a debounced search hook round it out, and Playwright tests run against the live app. For teams who want type-safe APIs without Next.js.

- **+** End-to-end types through tRPC; the client is static files you can host on S3
- **+** Better Auth with admin impersonation already wired
- **+** Playwright e2e tests and a seed script included
- **+** Hosted demo on Render
- **−** No billing, no usage metering; AI is a single SSE chat
- **−** OpenAI only
- **−** Static SPA; README notes it is not SEO-friendly
- **−** Demo on a free Render tier spins down; expect 50 second cold starts

<sub>TypeScript, openai · Needs postgres, openai-api-key · env example file · [Repo](https://github.com/alan345/ai-fullstack-saas-boilerplate) · [▶️ Demo ↗](https://fsb-client.onrender.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ai-fullstack-saas-boilerplate/)</sub>

<a name="typescript-nextjs-starter"></a>
### #&#8288;144 [typescript-nextjs-starter](https://github.com/jpedroschmitz/typescript-nextjs-starter) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: known (42) · Freshness: active (87) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · Dec 2026</sub>

**Next.js 16 and TypeScript starter with linting, commit hooks and typed env vars.**

A project template for Next.js 16 (App Router) with React 19 and TypeScript, installed through create-next-app. It preconfigures Oxlint, Oxfmt, Husky, Commitlint, lint-staged, Renovate, a PR type-check workflow, T3 Env, a minimal CSP and typed redirects. It contains no AI features, auth, billing or database.

- **+** Tooling is preconfigured: Oxlint, Oxfmt, Commitlint, Renovate and a CI workflow for type check and lint
- **+** Type-safe environment variables via T3 Env, with client and server schemas
- **+** Minimal default CSP and typed redirects array are set up in config
- **+** Does not impose a UI library, auth or database choice
- **−** No AI, model or LLM integration, so it does not fit an AI-focused list on its own
- **−** No auth, billing or database included; all of that must be added
- **−** Requires Node.js 24 or newer and pnpm 10 by default
- **−** Husky pre-commit hook is disabled by default and needs a manual opt-in

<sub>TypeScript · Needs Node.js >= 24, pnpm 10 · GitHub template · [Repo](https://github.com/jpedroschmitz/typescript-nextjs-starter) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/typescript-nextjs-starter/)</sub>

<a name="nextarter-chakra"></a>
### #&#8288;145 [nextarter-chakra](https://github.com/agustinusnathaniel/nextarter-chakra) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: known (31) · Freshness: active (100) · Maintenance: weak (19) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 836 · MIT · Dec 2026</sub>

**Next.js 16 starter with Chakra UI v3, TypeScript, Biome and Playwright.**

A Next.js App Router template with Chakra UI v3, Emotion, next-themes and TypeScript 5 preconfigured. It separates routing (src/app) from page and layout logic (src/lib) and UI components (src/components), and adds Biome for lint and format, Playwright for E2E tests and Turborepo for builds. It has no AI features, auth or database; it is a plain frontend scaffold.

- **+** Current stack: Next.js 16 App Router, Chakra UI v3, TypeScript 5
- **+** Biome and Playwright E2E preconfigured, with pnpm scripts for both
- **+** Routing is split from page logic in src/lib, keeping src/app thin
- **+** Deploy buttons for Vercel, Netlify, Railway and StackBlitz
- **−** No auth, billing or database wired in
- **−** No AI or LLM integration; only loosely fits this list
- **−** No tagged releases; you fork the main branch
- **−** Uses pnpm; no Docker setup provided

<sub>TypeScript · GitHub template · [Repo](https://github.com/agustinusnathaniel/nextarter-chakra) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nextarter-chakra/)</sub>

<a name="elements"></a>
### #&#8288;146 [elements](https://github.com/crafter-station/elements) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: niche (21) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 569 · MIT · Dec 2026</sub>

**shadcn/ui registry of Next.js blocks for auth, payments, AI chat and uploads.**

Elements is a shadcn registry that installs component blocks into a Next.js and TypeScript project with `npx shadcn@latest add @elements/<name>`. It covers Clerk auth flows, Polar pricing cards, UploadThing file upload, Upstash rate limiting, 37 chat UI components for the Vercel AI SDK, 154 brand logos, and 12 Claude Code hooks.

- **+** Installs per component through the shadcn CLI, so code is copied into your repo
- **+** Covers several vendors: Clerk, Polar, UploadThing, Upstash, GitHub stats
- **+** 37 AI chat elements for Vercel AI SDK: reasoning, tool calls, streaming
- **+** Listed as a trusted shadcn registry, so no manual registry config
- **−** Targets Next.js and TypeScript only; no other frameworks mentioned
- **−** Many blocks depend on third-party services such as Clerk, Polar and Upstash
- **−** Blocks, not a full boilerplate: you wire auth, billing and database yourself
- **−** No tagged releases, so versioning of installed blocks is unclear

<sub>TypeScript · Needs Next.js, shadcn/ui, Vercel AI SDK, Clerk, Polar, UploadThing, Upstash · env example file · sign-in: Clerk · [Repo](https://github.com/crafter-station/elements) · [🌐 Site ↗](https://tryelements.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/elements/)</sub>

<a name="remix-saas"></a>
### #&#8288;147 [remix-saas](https://github.com/dev-xo/remix-saas) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: known (43) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.5k · MIT · Nov 2026</sub>

**Remix SaaS starter with auth, billing and SQLite.**

Remix SaaS is a TypeScript Remix template for subscription apps, installed with `npx create-remix-saas@latest`. Setup generates a .env with random secrets, a local SQLite database, roles and demo plans, and login works via email code or magic link. A MOCK_SERVICES mode keeps email and billing local in development. The README describes no built-in AI features.

- **+** Local setup needs no external credentials; npm run setup creates SQLite, roles and demo plans
- **+** Mock mode keeps email and billing local and is rejected in production
- **+** Live demo and a docs folder are available
- **+** Ships npm run check and smoke tests to verify the app
- **−** README describes no AI features; any model integration must be added by you
- **−** No Google login; GitHub login only appears when credentials are configured
- **−** No tagged releases; README notes known upstream security findings
- **−** Demo runs on a free tier and can be slow to load

<sub>TypeScript · Needs Node 24 LTS, npm, SQLite · Docker · env example file · [Repo](https://github.com/dev-xo/remix-saas) · [📖 Docs ↗](https://github.com/dev-xo/remix-saas/tree/main/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/remix-saas/)</sub>

<a name="vitesse-nuxt"></a>
### #&#8288;148 [vitesse-nuxt](https://github.com/antfu/vitesse-nuxt) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: known (48) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.9k · MIT · Nov 2026</sub>

**Nuxt 4 starter template with UnoCSS, Pinia, and PWA support.**

Vitesse for Nuxt 4 is an opinionated TypeScript starter for Vue apps with file-based routing, a layout system, and auto-imported components and composables. It wires in UnoCSS, Pinia, VueUse, ColorMode, and a PWA module with offline support. It contains no AI features; it is a general web app base.

- **+** Preconfigured Nuxt modules: VueUse, ColorMode, UnoCSS, Pinia, VitePWA, DevTools
- **+** PWA with offline support and auto-update behavior
- **+** Quick start via StackBlitz, GitHub template, or npx degit
- **+** Maintained: last commit 2026-09-08, MIT licensed
- **−** No AI, auth, billing, or database included; frontend scaffold only
- **−** Opinionated stack (UnoCSS, Pinia, pnpm) that must be removed to change
- **−** No tagged releases; users take the template at the current commit
- **−** Does not fit the AI-focused categories; closest fit is a general app starter

<sub>Vue · Needs Node.js, pnpm · GitHub template · Docker · [Repo](https://github.com/antfu/vitesse-nuxt) · [▶️ Demo ↗](https://vitesse-nuxt3.netlify.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vitesse-nuxt/)</sub>

<a name="next-starter"></a>
### #&#8288;149 [next-starter](https://github.com/skolaczk/next-starter) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: known (35) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.0k · MIT · Nov 2026</sub>

**Next.js 16 starter with auth, Stripe, Drizzle and Neon Postgres.**

A TypeScript template for Next.js 16 (App Router, React 19, Tailwind 4, shadcn/ui) with next-auth GitHub login, Stripe payments, and Drizzle ORM on a Neon database. It also configures Jest, Playwright, Biome, Husky, commitlint, next-intl and T3-env. The README lists no AI features, so any model integration has to be added by the user.

- **+** Auth, Stripe, Drizzle and Neon are wired in alongside shadcn/ui components
- **+** Jest unit tests, Playwright e2e and a GitHub Actions lint workflow come preconfigured
- **+** next-intl i18n, sitemap, robots.txt and dark mode are included
- **+** Env variables are validated with T3-env and Zod
- **−** No AI or LLM integration is included in the README's feature list
- **−** next-auth is set up with the GitHub provider only
- **−** Requires external accounts for Neon, Stripe and GitHub OAuth
- **−** No Docker or compose setup; deployment targets are Vercel and Deplo

<sub>TypeScript · Needs Node.js 22+, Neon Postgres, Stripe, GitHub OAuth (next-auth) · GitHub template · env example file · sign-in: Auth.js · [Repo](https://github.com/skolaczk/next-starter) · [▶️ Demo ↗](https://next-starter-skolaczk.vercel.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-starter/)</sub>

<a name="saas"></a>
### #&#8288;150 [saas](https://github.com/nuxt-ui-templates/saas) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: niche (22) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 572 · MIT · Dec 2026</sub>

**Nuxt UI template with landing, pricing, docs and blog pages.**

A Nuxt template built on Nuxt UI components that provides a marketing site: landing page, pricing page, documentation and blog. Content is powered by Nuxt Content per the Vercel deploy link. Scaffold it with `npm create nuxt@latest -- -t ui/saas` and run it with pnpm. The README does not mention auth, billing, a database or AI features.

- **+** Landing, pricing, docs and blog pages included out of the box
- **+** Built on Nuxt UI components, with a live demo to inspect
- **+** Scaffolds with a single npm create command
- **+** Vercel deploy button and Renovate setup notes included
- **−** No auth, billing or database wired in; these must be added
- **−** No AI features included
- **−** No tagged releases; updates are tracked by commit only
- **−** Covers the marketing site only, not application logic

<sub>Vue · Needs Node.js, pnpm, Nuxt UI, Nuxt Content · GitHub template · env example file · [Repo](https://github.com/nuxt-ui-templates/saas) · [▶️ Demo ↗](https://saas-template.nuxt.dev/) · [📖 Docs ↗](https://ui.nuxt.com/docs/getting-started/installation/nuxt) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/saas/)</sub>

<a name="zango"></a>
### #&#8288;151 [zango](https://github.com/healthlane-technologies/zango) <sub>score [47](../README.md#-how-we-rank "Score 47/100. Adoption: niche (7) · Freshness: active (100) · Maintenance: patchy (48) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 351 · custom license · Dec 2026</sub>

**Multi-tenant Django framework with built-in agents for business applications.**

Zango is a Django-based platform that bundles a backend, a React frontend shell and operations tooling for multi-tenant business apps. Its AI module (Agent Studio) runs agents and tools inside the tenant's data and permission model, and logs token counts and USD cost per run. Core packages (AppBuilder, CRUD, Workflow, Communication) are installed from an App Panel.

- **+** Tenant data isolation and role-based permissions apply to agents automatically
- **+** Auth is configured, not coded: OTP, MFA, SAML 2.0, lockout, password policy
- **+** Every agent run logs prompt, tool calls, tokens and USD cost per tenant
- **+** Multiple apps or microservices can share one deployment with data isolation
- **−** AI providers limited to OpenAI and Anthropic for now
- **−** Core packages must be installed in fixed order: AppBuilder, CRUD, Workflow
- **−** Quick start centers on a Claude Code plugin, adding a tooling dependency
- **−** Detected license is NOASSERTION while the README badge says Apache 2.0

<sub>Python, OpenAI, Anthropic · Needs Django, Celery, OpenAI or Anthropic API key · Docker · [Repo](https://github.com/healthlane-technologies/zango) · [📖 Docs ↗](https://zango.dev/docs) · [🌐 Site ↗](https://www.zango.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/zango/)</sub>

<a name="flutter-responsive-admin-panel-or-dashboard"></a>
### #&#8288;152 [flutter-responsive-admin-panel-or-dashboard](https://github.com/abuanwar072/flutter-responsive-admin-panel-or-dashboard) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: popular (77) · Freshness: recent (77) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.1k · MIT · Jul 2026</sub>

**Flutter admin dashboard UI with charts, tables and info cards.**

A responsive admin panel template written in Dart with Flutter. It lays out charts, tables and info cards, and targets web, macOS, tablets, Android and iOS from one codebase. It depends on flutter_svg, google_fonts and provider, uses the Poppins font, and has a YouTube build tutorial.

- **+** One Flutter codebase for web, macOS, tablet, Android and iOS
- **+** Small dependency set: flutter_svg, google_fonts, provider
- **+** Live web preview and a step-by-step video tutorial
- **+** MIT license
- **−** UI only: no auth, billing, database or backend included
- **−** No AI features despite the list it appears on
- **−** No tagged releases
- **−** README has no setup, customization or API documentation

<sub>Dart · Needs flutter_svg, google_fonts, provider · [Repo](https://github.com/abuanwar072/flutter-responsive-admin-panel-or-dashboard) · [▶️ Demo ↗](https://abuanwar072.github.io/Flutter-Responsive-Admin-Panel-or-Dashboard/#/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/flutter-responsive-admin-panel-or-dashboard/)</sub>

<a name="tauri-solid-ts-tailwind-vite"></a>
### #&#8288;153 [tauri-solid-ts-tailwind-vite](https://github.com/ar10dev/tauri-solid-ts-tailwind-vite) <sub>score [46](../README.md#-how-we-rank "Score 46/100. Adoption: niche (3) · Freshness: active (100) · Maintenance: fair (50) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 304 · MIT · Dec 2026</sub>

**Tauri app starter with a Solid frontend.**

This template wires Solid and TypeScript into a Tauri app with Vite, Tailwind CSS, ESLint, and Prettier. The production build embeds the frontend in a Rust binary and generates installers.

- **+** Frontend edits hot-reload, and Rust edits rebuild and restart the app.
- **+** Includes a GitHub Actions workflow for cross-compilation.
- **−** The first development run takes several minutes to download and compile Rust dependencies.
- **−** Switching from Bun requires editing the build configuration in tauri.conf.json.
- **−** Renaming the app requires edits in package.json, Cargo.toml, and tauri.conf.json.

<sub>TypeScript · Needs Rust toolchain, npm, pnpm, Yarn, or Bun · GitHub template · [Repo](https://github.com/ar10dev/tauri-solid-ts-tailwind-vite) · [📖 Docs ↗](https://tauri.app/start/prerequisites/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tauri-solid-ts-tailwind-vite/)</sub>

<a name="react-native-ai"></a>
### #&#8288;154 [react-native-ai](https://github.com/dabit3/react-native-ai) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: known (39) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2026</sub>

**Expo chat and image app with an Express proxy for multiple LLMs.**

Scaffolded with npx rn-ai: an Expo React Native app with streaming chat and image screens plus an Express server that proxies to OpenAI, Anthropic, Gemini, Z.ai GLM 5.2 and Moonshot Kimi K2.7, with Gemini image generation. Keys stay in server/.env; five themes ship and models are added by editing constants.ts and a server route. For teams starting a mobile AI assistant with keys off the device.

- **+** Server proxy keeps API keys off the device and leaves room for auth
- **+** Streaming responses from all five LLM providers
- **+** Gemini image generation wired on the server
- **+** Five themes with a documented pattern for adding more
- **−** Adding a model touches the app screen, constants, utils and a server route
- **−** No auth implemented; the proxy is where you add it
- **−** No persistence of chats described
- **−** Last commit 2026-07

<sub>TypeScript, OpenAI, Anthropic, Google Gemini, Z.ai · Needs OpenAI, Anthropic, Gemini, Z.ai or Moonshot API keys, GEMINI_API_KEY for images · GitHub template · [Repo](https://github.com/dabit3/react-native-ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/react-native-ai/)</sub>

<a name="react"></a>
### #&#8288;155 [react](https://github.com/duxianwei520/react) <sub>score [44](../README.md#-how-we-rank "Score 44/100. Adoption: popular (71) · Freshness: recent (75) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.3k · MIT · Jul 2026</sub>

**React 18 admin dashboard starter with login, role permissions and mock API.**

A Vite-based React 18 admin front-end template using Redux Toolkit, React Router 6, Ant Design 6 and Less. It ships login with permission control, user, role and module management pages, ECharts and DraftJS demos, and a Mock.js backend started with `npm start`. It has no AI features, and the README is mostly in Chinese.

- **+** Includes user, role and module permission management pages out of the box
- **+** Mock.js server runs with the dev server, so no backend is needed to try it
- **+** Current stack: React 18.3, Vite 6, Redux Toolkit 2, Ant Design 6
- **+** Companion Express and Node repos provide real login, register and user-info APIs
- **−** No AI or model integration despite the list's focus
- **−** No database, billing or server-side auth in this repo; data is mocked
- **−** README is in Chinese, with a QQ group for support
- **−** No Docker setup or tagged releases

<sub>JavaScript · Needs Node.js, npm · [Repo](https://github.com/duxianwei520/react) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/react/)</sub>

<a name="fulling"></a>
### #&#8288;156 [fulling](https://github.com/fullagent/fulling) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: popular (54) · Freshness: recent (78) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Jul 2026</sub>

**Next.js app with GitHub sign-in and per-user Kubernetes credential validation.**

Fulling is a Next.js and TypeScript app that is being rebuilt around persistent AI workspaces. The current v3 foundation provides GitHub-only sign-in via Better Auth, PostgreSQL-backed users and sessions, and storage of one kubeconfig per user, validated through Kubernetes SelfSubjectReview. The workspace features themselves (skills, files, memory, runtime) are the target model, not yet shipped.

- **+** Kubeconfig validation rejects exec plugins, local file credentials, proxies, non-HTTPS servers and redirects
- **+** Public app builds and runs without env vars, PostgreSQL or an OAuth provider
- **+** Deploys on Vercel's native Next.js flow with no vercel.json
- **+** Includes Vitest and Playwright tests plus Prisma schema validation commands
- **−** Kubeconfigs are stored as plaintext in PostgreSQL; database read access exposes them
- **−** Workspace runtime, skills and memory are a target model, not implemented yet
- **−** Any HTTPS API server address is allowed, an accepted SSRF boundary
- **−** v3 uses a new baseline schema and does not migrate v2 data

<sub>TypeScript · Needs Node.js 24, PostgreSQL, GitHub OAuth App, Kubernetes cluster · Docker · env example file · sign-in: Better Auth · [Repo](https://github.com/fullagent/fulling) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/fulling/)</sub>

<a name="oinone-pamirs"></a>
### #&#8288;157 [oinone-pamirs](https://github.com/oinone/oinone-pamirs) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: popular (52) · Freshness: active (91) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · AGPL-3.0 · Sep 2026</sub>

**Java back-end framework for metadata-driven low-code enterprise apps.**

Oinone Pamirs is the Java back end of a low-code framework in which models, views and logic are described as metadata, aimed at enterprise systems such as ERP, MES and OMS. The README also describes Aino, an agent layer built on the same metadata, and Spec practices for AI-assisted coding. The repo is split into modules such as pamirs-framework, pamirs-core, pamirs-boot and pamirs-middleware.

- **+** Metadata-driven design: one model definition feeds the back end and the visual designer
- **+** Modular packages (framework, core, boot, SPI, middleware) split by responsibility
- **+** Quickstart uses a compose file and serves the UI on port 88
- **+** Framework source is open, so AI coding tools can read it
- **−** AGPL-3.0 license imposes obligations on networked derivative works
- **−** A separate Enterprise Edition exists; the README does not list what it adds
- **−** The 7.x live demo is listed as not yet released
- **−** Front end is a separate repo (oinone-kunlun); the repo has no tagged release

<sub>Java · Needs Docker Compose (quickstart), Java · [Repo](https://github.com/oinone/oinone-pamirs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/oinone-pamirs/)</sub>

<a name="play-nextjs"></a>
### #&#8288;158 [play-nextjs](https://github.com/nextjstemplates/play-nextjs) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (24) · Freshness: active (100) · Maintenance: weak (11) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 606 · MIT · Dec 2026</sub>

**Next.js SaaS starter with NextAuth, Prisma/Postgres, Stripe and MDX blog.**

A Next.js 16 SaaS boilerplate styled with Tailwind CSS and TailGrids components. It wires in NextAuth for login (including magic link and password reset), PostgreSQL through Prisma, Stripe subscriptions and an MDX blog. The README describes a marketing-site-style template and mentions no AI features.

- **+** Auth, Postgres via Prisma, Stripe subscriptions and MDX blog already integrated
- **+** Ready-made login, signup, blog and about pages built with Tailwind
- **+** Tracks current Next.js: v2.2.2 upgraded to Next.js 16 in December 2025
- **+** MIT licensed, with Vercel and Netlify deploy buttons
- **−** No AI features or model integration described in the README
- **−** Install needs `npm install --legacy-peer-deps` because of React 19 peer conflicts
- **−** No Docker or compose setup provided
- **−** No tagged releases; changes are tracked in a README update log

<sub>TypeScript · Needs PostgreSQL, Stripe, Node.js · GitHub template · env example file · sign-in: Auth.js · [Repo](https://github.com/nextjstemplates/play-nextjs) · [▶️ Demo ↗](https://play.nextjstemplates.com/) · [📖 Docs ↗](https://nextjstemplates.com/docs) · [🌐 Site ↗](https://nextjstemplates.com/templates) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/play-nextjs/)</sub>

<a name="shopify-nextjs-prisma-app"></a>
### #&#8288;159 [shopify-nextjs-prisma-app](https://github.com/kinngh/shopify-nextjs-prisma-app) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (19) · Freshness: active (100) · Maintenance: weak (23) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 517 · MIT · Dec 2026</sub>

**Embedded Shopify app starter built on Next.js and Prisma.**

A JavaScript boilerplate for building embedded Shopify apps with Next.js and Prisma, aimed at serverless deployment. The README points to a setup guide, a snippets file, and migration guides for App Bridge CDN, managed installation, clientProvider and managed webhooks. A walkthrough video covers a theme extension and deploying with Vercel and PlanetScale.

- **+** Migration guides for managed installation, managed webhooks and App Bridge CDN
- **+** Includes snippets to speed up Shopify app development
- **+** Video walkthrough covers theme extension and Vercel plus PlanetScale deployment
- **+** MIT licensed, with companion Express and Polaris playground repos
- **−** No AI features; it is a Shopify app starter only
- **−** Tied to Shopify; not useful for other platforms
- **−** No tagged releases, so changes are tracked via commits and migration docs
- **−** No Docker or Compose setup provided

<sub>JavaScript · Needs Shopify Partner account, Prisma-supported database · GitHub template · env example file · [Repo](https://github.com/kinngh/shopify-nextjs-prisma-app) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shopify-nextjs-prisma-app/)</sub>

<a name="boring-stack"></a>
### #&#8288;160 [boring-stack](https://github.com/sailscastshq/boring-stack) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (18) · Freshness: active (100) · Maintenance: weak (25) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 502 · MIT · Dec 2026</sub>

**Sails, Inertia and Tailwind starter for Vue, React or Svelte apps.**

An opinionated full-stack JavaScript starter scaffolded with `npx create-sails`, pairing the Sails backend with Inertia and Tailwind CSS. You pick Vue, React or Svelte for the frontend. Routing stays on the server and page data arrives as props, so there is no separate API layer or client-side state management. The README does not mention AI features.

- **+** Scaffolds with one command and a Vue, React or Svelte flag
- **+** Inertia passes page data as props, so no separate SPA API or double routing
- **+** StackBlitz links let you try each template in the browser
- **+** MIT licensed, with docs and recent commits
- **−** README lists no AI or model integration, so it is a general web starter
- **−** Built on Sails, a smaller ecosystem than Next.js or Express
- **−** README does not name auth, billing or database choices
- **−** Tied to Inertia's server-driven page model

<sub>JavaScript · Needs Node.js, Sails, Inertia, Tailwind CSS · [Repo](https://github.com/sailscastshq/boring-stack) · [▶️ Demo ↗](https://stackblitz.com/github/sailscastshq/boring-stack/tree/main/templates/mellow-react) · [📖 Docs ↗](https://docs.sailscasts.com/boring-stack/) · [🌐 Site ↗](https://sailscasts.com/boring) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/boring-stack/)</sub>

<a name="turbo-expo-nextjs-clerk-convex-monorepo"></a>
### #&#8288;161 [turbo-expo-nextjs-clerk-convex-monorepo](https://github.com/convex/turbo-expo-nextjs-clerk-convex-monorepo) <sub>score [43](../README.md#-how-we-rank "Score 43/100. Adoption: niche (11) · Freshness: active (100) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 392 · Apache-2.0 · Dec 2026</sub>

**Turborepo notes app sharing a Convex backend between Next.js and Expo.**

A pnpm and Turborepo monorepo with a Next.js 16 web app, an Expo SDK 55 native app and a Convex backend, all in TypeScript. It implements a shared notes app with Clerk authentication, server-side note ownership checks in Convex, and optional OpenAI note summaries. It is a fullstack starter to fork, with AI as a small add-on feature.

- **+** Web and native apps share one Convex backend and generated API types
- **+** Clerk auth wired in, with note routes protected in apps/web/src/proxy.ts
- **+** Note ownership enforced server-side in packages/backend/convex/notes.ts
- **+** vercel.json preconfigured to deploy Convex and the web build together
- **−** No billing or payments included; only auth, database and a notes example
- **−** AI is limited to optional note summaries via OpenAI
- **−** Requires Convex and Clerk accounts; no self-hosted backend option described
- **−** Setup spans several env files across Convex, web and native apps

<sub>TypeScript, OpenAI (optional summaries) · Needs Convex, Clerk, OpenAI API (optional), pnpm, Turborepo · [Repo](https://github.com/convex/turbo-expo-nextjs-clerk-convex-monorepo) · [📖 Docs ↗](https://docs.convex.dev/auth/clerk) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/turbo-expo-nextjs-clerk-convex-monorepo/)</sub>

<a name="next-forge"></a>
### #&#8288;162 [next-forge](https://github.com/vercel/next-forge) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: popular (79) · Freshness: recent (60) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.8k · MIT · May 2026</sub>

**Turborepo monorepo template for SaaS apps built on Next.js.**

next-forge is a Turborepo monorepo scaffolded with `npx next-forge@latest init`. It includes a marketing site, main app, API, docs, email templates and Storybook, with shared packages for Clerk auth, a typed database ORM, Stripe payments, Resend email, analytics, Sentry and Arcjet security. An AI utilities package is included, but it is one package among many.

- **+** Auth, payments, email, analytics, observability and security packages are pre-wired in one monorepo
- **+** Each app is independently deployable; packages are shared across apps
- **+** Live demos for web, app, Storybook and API health check
- **+** Docs include migration guides for swapping providers
- **−** Default stack needs many third-party accounts: Clerk, Stripe, Resend, Sentry, Arcjet, PostHog
- **−** AI package is described only as 'AI integration utilities'; specifics not in README
- **−** Opinionated stack; replacing providers means following migration guides
- **−** Requires Node.js 20+ and Stripe CLI for local webhook testing

<sub>TypeScript · Needs Node.js 20+, Bun, Stripe CLI, Clerk, Stripe, Resend, Sentry, BetterStack, Arcjet, PostHog, Google Analytics · GitHub template · [Repo](https://github.com/vercel/next-forge) · [▶️ Demo ↗](https://demo.next-forge.com) · [📖 Docs ↗](https://www.next-forge.com/docs) · [🌐 Site ↗](https://www.next-forge.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-forge/)</sub>

<a name="kibo"></a>
### #&#8288;163 [kibo](https://github.com/shadcnblocks/kibo) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: popular (65) · Freshness: slowing (42) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · MIT · May 2026</sub>

**Component registry that extends shadcn/ui with higher-level building blocks.**

Kibo UI is a custom shadcn/ui registry of composable, accessible React components that use the shadcn/ui CSS variables. Components wrap logic from headless libraries, so you get larger pieces than the Radix-based primitives in shadcn/ui. It is a UI library rather than an app starter, and the README does not describe any auth, billing or AI features.

- **+** Uses shadcn/ui CSS variables, so it fits an existing shadcn theme
- **+** Components wrap headless libraries, reducing boilerplate for complex widgets
- **+** MIT licensed, published on npm as kibo-ui
- **+** Recent commits, last on 2026-05-04
- **−** Requires an existing shadcn/ui setup
- **−** No auth, billing or database; it is components only
- **−** Last release was 2025-10-29, months before the latest commit
- **−** README lists no components, so scope must be checked in the docs

<sub>TypeScript · Needs shadcn/ui · [Repo](https://github.com/shadcnblocks/kibo) · [📖 Docs ↗](https://www.kibo-ui.com/) · [🌐 Site ↗](https://www.kibo-ui.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/kibo/)</sub>

<a name="shipfree"></a>
### #&#8288;164 [shipfree](https://github.com/revokslab/shipfree) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: known (46) · Freshness: recent (66) · Maintenance: weak (0) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.7k · MIT · Jun 2026</sub>

**Next.js SaaS starter with Better-Auth, multi-provider billing and Postgres.**

ShipFree is a free ShipFast-style SaaS boilerplate built on Next.js, Bun, Drizzle ORM and Postgres. It wires in Better-Auth for login, six payment providers (Stripe, Polar, Autumn, Dodo Payments, Commet, Creem) and email via Resend, Postmark, Plunk or Nodemailer. It also includes next-intl routing for English, French and Spanish. The README does not describe any AI features.

- **+** Six billing providers supported, including Stripe, Polar and Creem
- **+** Four email options: Resend, Postmark, Plunk and Nodemailer
- **+** next-intl i18n with en, fr and es and as-needed locale prefixes
- **+** Drizzle ORM with Postgres and Better-Auth for authentication
- **−** README documents no AI features despite the list's AI focus
- **−** Requires Bun as runtime and package manager
- **−** Includes a premium-purchase module that must be removed manually
- **−** No Docker or compose files provided

<sub>TypeScript · Needs Postgres, Bun, Stripe, Resend · Docker · env example file · sign-in: Better Auth · README: alternative to ShipFast · [Repo](https://github.com/revokslab/shipfree) · [📖 Docs ↗](https://shipfree.revoks.dev/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shipfree/)</sub>

<a name="supa-next-starter"></a>
### #&#8288;165 [supa-next-starter](https://github.com/michaeltroya/supa-next-starter) <sub>score [42](../README.md#-how-we-rank "Score 42/100. Adoption: niche (9) · Freshness: active (100) · Maintenance: patchy (30) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 374 · MIT · Dec 2026</sub>

**Next.js and Supabase starter with auth, shadcn/ui, tests and CI.**

A Next.js 16 App Router template wired to Supabase through supabase-ssr, with email sign-up, confirmation and password recovery routes. It ships with Tailwind, shadcn/ui, TanStack Query, Vitest with React Testing Library and MSW, plus ESLint, Prettier, Husky and a GitHub Actions workflow. No AI features are included; it is a general web app base.

- **+** Supabase SSR auth works across App Router, client, server and middleware
- **+** Vitest, MSW, Husky, lint-staged and a CI workflow are preconfigured
- **+** Pinned toolchain: Node 26.13.0, pnpm 12.18.0, TypeScript 6, ESLint 9
- **+** MIT licensed, installable with create-next-app -e
- **−** No AI or LLM integration despite the list; AI code must be added
- **−** No billing or payments included, only auth and Supabase
- **−** Requires a Supabase project and manual auth email template setup
- **−** No Docker or compose files; no tagged releases

<sub>TypeScript · Needs Supabase project, Node.js >= 26.13.0, pnpm 12.18.0 · GitHub template · env example file · sign-in: Supabase Auth · [Repo](https://github.com/michaeltroya/supa-next-starter) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/supa-next-starter/)</sub>

<a name="ui"></a>
### #&#8288;166 [creativetimofficial/ui](https://github.com/creativetimofficial/ui) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: widely used (84) · Freshness: quiet (19) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 12k · MIT · Mar 2026</sub>

**shadcn/ui-based React components and page blocks installed through a CLI.**

Creative Tim UI is a component registry built on shadcn/ui. Its CLI (`npx @creative-tim/ui@latest add <name>`) copies components and page blocks into a Next.js project. Blocks cover modals, account, billing, testimonials, contact, footers, FAQs, blog, ecommerce and Web 3.0 sections.

- **+** Installs via the native shadcn CLI or its own npx command
- **+** Blocks include account and billing screens plus marketing and ecommerce sections
- **+** MIT licensed, and components are copied into your repo so you can edit them
- **+** Block counts are listed per category, such as 17 testimonials and 16 footers
- **−** No AI features described; it is a general UI kit, so it fits this list loosely
- **−** Requires Next.js, Tailwind CSS and an initialized shadcn/ui project
- **−** Front-end blocks only; no auth, billing or database backend is wired in
- **−** Last tagged release is from 2023-05-04, though commits continued into 2026

<sub>TypeScript · Needs Node.js 18+, Next.js, shadcn/ui, Tailwind CSS · [Repo](https://github.com/creativetimofficial/ui) · [📖 Docs ↗](https://creative-tim.com/ui/docs/components) · [🌐 Site ↗](https://creative-tim.com/ui) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ui/)</sub>

<a name="vuesion"></a>
### #&#8288;167 [vuesion](https://github.com/vuesion/vuesion) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: popular (57) · Freshness: recent (70) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · MIT · Oct 2026</sub>

**Archived Vue and Nuxt boilerplate with design system, auth and test setup.**

Vuesion 5 is a Vue and Nuxt boilerplate with a 35+ component design system, Nuxt auth module, i18n, PWA support and code generators for components, pages, REST APIs and Pinia stores. It ships with Vitest, Cypress and Testing Library setups (250+ example tests) and Storybook. The repository is no longer maintained; development continues in a commercial product at vuesion.dev.

- **+** Includes 250+ example tests using Vitest, Cypress and Testing Library
- **+** Design system with 35+ components, theming and a Figma UI kit
- **+** Code generators for components, pages, REST APIs and Pinia stores
- **+** Supports SSR, SPA or static generation through Nuxt
- **−** No new features or maintenance; last release was 2025-06-09
- **−** Current Vuesion version is commercial and closed source
- **−** No AI features or billing in this version; auth only
- **−** Uses vee-validate v3, an older major version

<sub>Vue · Needs Nuxt, Storybook, Cypress, Vitest · Docker · sign-in: Auth.js · [Repo](https://github.com/vuesion/vuesion) · [📖 Docs ↗](https://www.vuesion.dev/docs) · [🌐 Site ↗](https://www.vuesion.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vuesion/)</sub>

<a name="laravel-nuxt"></a>
### #&#8288;168 [laravel-nuxt](https://github.com/k2so-dev/laravel-nuxt) <sub>score [41](../README.md#-how-we-rank "Score 41/100. Adoption: niche (7) · Freshness: active (100) · Maintenance: patchy (30) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 346 · MIT · Oct 2026</sub>

**Laravel 13 and Nuxt 4 monorepo with auth, roles and image uploads.**

Monorepo template pairing a Laravel 13 API (apps/api, served by Octane) with a Nuxt 4 frontend (apps/web). It includes login, registration, password recovery, email confirmation, Socialite OAuth, Spatie role middleware, device management, and uploads optimized and signed through imgproxy. A docker-compose setup with Sail, Redis and just recipes is provided, along with a standalone install path.

- **+** Auth pages, Socialite OAuth and Spatie roles wired into Laravel and Nuxt middleware
- **+** imgproxy uploads: WebP optimization, signed URLs, PHP never decodes images
- **+** $http and useHttp wrappers handle base URL, auth headers and SSR proxy IP
- **+** Includes Pest tests, nginx reverse-proxy example and just task recipes
- **−** No billing or payments included
- **−** No AI features described in the README
- **−** Needs Redis for throttling and imgproxy for uploads
- **−** imgproxy does not cache results, so production needs a CDN or caching proxy

<sub>PHP · Needs PHP 8.4+, Node 20+ or Bun, Redis, imgproxy, just (Docker setup), Docker (optional) · GitHub template · env example file · [Repo](https://github.com/k2so-dev/laravel-nuxt) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/laravel-nuxt/)</sub>

<a name="art-design-pro"></a>
### #&#8288;169 [art-design-pro](https://github.com/daymychen/art-design-pro) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: popular (74) · Freshness: recent (60) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.1k · MIT · Jun 2026</sub>

**Vue 3 admin dashboard template built on Element Plus and Tailwind CSS.**

Front-end admin template written in Vue 3, TypeScript and Vite, with Element Plus components, Tailwind CSS styling, and light and dark themes. It ships helpers such as useTable and ArtForm, and a `pnpm clean:dev` script that strips the demo data. It has no AI features according to the README, so it fits this list only loosely as an app starter.

- **+** Includes useTable and ArtForm helpers for typical table and form pages
- **+** `pnpm clean:dev` removes demo data to leave a base project
- **+** Lint and commit tooling preconfigured: ESLint, Prettier, Stylelint, Husky, lint-staged, cz-git
- **+** MIT license with live demo and documentation site
- **−** No AI or model integration described; unrelated to this list's main theme
- **−** Front end only; README mentions no backend, auth service or database
- **−** No Docker or compose files provided
- **−** Support channel is a QQ group; docs and README partly Chinese-oriented

<sub>Vue · Needs pnpm · ⚠️ .env file committed · [Repo](https://github.com/daymychen/art-design-pro) · [▶️ Demo ↗](https://www.artd.pro) · [📖 Docs ↗](https://www.artd.pro/docs) · [🌐 Site ↗](https://www.artd.pro) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/art-design-pro/)</sub>

<a name="cool-admin-midway"></a>
### #&#8288;170 [cool-admin-midway](https://github.com/cool-team-official/cool-admin-midway) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: popular (60) · Freshness: recent (73) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.3k · custom license · Jul 2026</sub>

**Node.js and Vue admin backend with generated CRUD, multi-tenancy and plugins.**

cool-admin-midway is a TypeScript admin-panel backend built on Midway and TypeORM, paired with a separate Vue and Element Plus frontend. A controller decorator generates six CRUD endpoints (add, delete, update, info, list, page) from an entity class, and tables are created automatically on first start. It also lists AI-assisted code generation, drag-and-drop flow orchestration, multi-tenancy and LLM-based translation.

- **+** Decorator-based controller exposes six CRUD endpoints from one entity class
- **+** Supports MySQL, PostgreSQL and SQLite through TypeORM
- **+** Multi-tenancy via global query conditions, plus plugins for payment, SMS and email
- **+** Live demo available with login credentials in the README
- **−** Frontend lives in a separate repository (cool-admin-vue) and must be set up separately
- **−** README and community channels are mostly in Chinese
- **−** AI features target admin code generation, not an AI product for end users
- **−** License is detected as NOASSERTION although the README badge says MIT

<sub>TypeScript · Needs Node.js >=18, MySQL >=5.7 (8.0 recommended), PostgreSQL or SQLite · Docker · [Repo](https://github.com/cool-team-official/cool-admin-midway) · [▶️ Demo ↗](https://show.cool-admin.com) · [📖 Docs ↗](https://node.cool-admin.com/src/guide/deploy.html) · [🌐 Site ↗](https://cool-js.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cool-admin-midway/)</sub>

<a name="platformplatform"></a>
### #&#8288;171 [platformplatform](https://github.com/platformplatform/platformplatform) <sub>score [40](../README.md#-how-we-rank "Score 40/100. Adoption: niche (15) · Freshness: recent (69) · Maintenance: patchy (33) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 447 · MIT · Jul 2026</sub>

**.NET and React B2B SaaS boilerplate with Stripe billing and Azure deployment.**

A SaaS starter with a .NET 10 vertical-slice backend and a React 19 frontend. It includes tenant signup via email OTP or Google, Stripe subscriptions, feature flags, and a back-office dashboard. It deploys to Azure Container Apps with PostgreSQL through GitHub Actions and Bicep, and adds Claude Code rules, skills and an Agent Teams workflow.

- **+** Stripe upgrades, downgrades, dunning and webhook sync to the local database are already built
- **+** Back office covers MRR trends, invoices, billing events and feature flag overrides
- **+** One CLI command sets up CI/CD; Bicep infrastructure and passwordless GitHub Actions deploys included
- **+** Aspire AppHost starts PostgreSQL, blob storage emulator and mail server locally
- **−** Deployment targets Azure only; other clouds need the infrastructure code rewritten
- **−** Requires .NET 10, Node and Docker locally, plus Stripe sandbox setup for billing
- **−** AI workflow depends on Claude Code Agent Teams, not other coding agents
- **−** No tagged releases; you fork and track upstream changes manually

<sub>C#, Claude Code · Needs PostgreSQL, Azure, Stripe, Docker, NET 10, Node.js, Google OAuth (optional), Entra ID · [Repo](https://github.com/platformplatform/platformplatform) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/platformplatform/)</sub>

<a name="berry-free-react-admin-template"></a>
### #&#8288;172 [berry-free-react-admin-template](https://github.com/codedthemes/berry-free-react-admin-template) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: popular (50) · Freshness: active (81) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.2k · MIT · Sep 2026</sub>

**Material UI admin dashboard template for React with 7 demo pages.**

Berry Free is a React 19 and Material UI admin dashboard template with Redux and React Context state, React Router navigation, code splitting, and Vite support. It ships 7 demo pages; the paid edition adds TypeScript, authentication providers, dark mode and many more pages. It is a UI starter with no AI features beyond a mention of a prompt library, so it fits this list only loosely.

- **+** MIT licensed, with a live preview and a GitBook documentation guide
- **+** Plain React 19 and MUI stack with Redux, React Router and Vite support
- **+** Figma UI kit available separately for design handoff
- **−** Only 7 demo pages in the free edition versus 100+ in the paid one
- **−** No authentication, TypeScript, dark mode, RTL or multi-language in the free edition
- **−** No backend, database or billing included, and no AI functionality beyond a prompt library mention
- **−** README lists NextJS 16 in badges but marks it paid-only in the comparison table

<sub>JavaScript · [Repo](https://github.com/codedthemes/berry-free-react-admin-template) · [▶️ Demo ↗](https://berrydashboard.com/free/) · [📖 Docs ↗](https://codedthemes.gitbook.io/berry/) · [🌐 Site ↗](https://berrydashboard.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/berry-free-react-admin-template/)</sub>

<a name="nellavio"></a>
### #&#8288;173 [nellavio](https://github.com/nellavio/nellavio) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: niche (19) · Freshness: active (93) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 513 · MIT · Nov 2026</sub>

**Next.js admin dashboard starter with charts, tables, RBAC and i18n.**

Nellavio is a Next.js 16 and Tailwind 4 dashboard template built on Shadcn UI, with 90+ components, 60+ Recharts variations, TanStack tables, a FullCalendar page and Better-Auth login screens. It runs standalone on mock JSON data by default. It can optionally connect to a separate Node.js backend for real authentication and data, with admin, editor and viewer roles.

- **+** Runs with npm install and npm run dev; mock data needs no backend
- **+** Includes i18n (next-intl), dark/light themes, and Storybook docs
- **+** Vitest tests, ESLint, Prettier, Husky and GitHub Actions CI preconfigured
- **+** Optional backend adds Better-Auth login and role-based user management
- **−** No AI features; it is a generic admin UI template
- **−** Real auth and data need the separate nellavio-backend repo and a database
- **−** RBAC is enforced only on the User Management page by default
- **−** Forgot-password page is UI only with no backend integration

<sub>TypeScript · Needs Node.js, nellavio-backend (optional) · GitHub template · env example file · sign-in: Better Auth · [Repo](https://github.com/nellavio/nellavio) · [▶️ Demo ↗](https://demo.nellavio.com) · [📖 Docs ↗](https://auth.nellavio.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nellavio/)</sub>

<a name="ivy-framework"></a>
### #&#8288;174 [ivy-framework](https://github.com/ivy-interactive/ivy-framework) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: niche (14) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 440 · Apache-2.0 · Nov 2026</sub>

**C# framework for reactive web apps with React-style hooks and no JavaScript.**

Ivy is a C# framework for building internal tools and web apps using React-style components and hooks. State lives on the server and UI updates go over WebSocket to a prebuilt React frontend. The Ivy.Console CLI scaffolds projects, runs hot reload, and can generate apps with AI, though the agentic features need an account.

- **+** Whole app in C#; no HTML, CSS or JavaScript needed unless adding custom widgets
- **+** Built-in auth providers (Supabase, Auth0, Clerk, Entra) and many database integrations
- **+** Roslyn analyzer enforces Rules of Hooks at compile time, with auto-fix actions
- **+** Hot reload keeps state for method-level changes; CLI deploys to Azure, AWS, GCP, Sliplane
- **−** Ivy.Console is in beta; AI generation features require an Ivy account
- **−** Requires .NET 10 SDK plus the Vite+ CLI installed through npm
- **−** Server-held state over WebSocket; scaling and session limits are not documented
- **−** External React widget framework is described as coming soon

<sub>C# · Needs .NET 10 SDK, Node.js/npm (vite-plus CLI), Ivy.Console CLI · [Repo](https://github.com/ivy-interactive/ivy-framework) · [▶️ Demo ↗](https://samples.ivy.app) · [📖 Docs ↗](https://docs.ivy.app) · [🌐 Site ↗](https://ivy.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ivy-framework/)</sub>

<a name="vue-naive-admin"></a>
### #&#8288;175 [vue-naive-admin](https://github.com/zclzone/vue-naive-admin) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: popular (64) · Freshness: recent (62) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.0k · MIT · Aug 2026</sub>

**Vue 3 admin dashboard template with a NestJS and MySQL backend.**

Admin-panel template built on Vite, Vue 3, Pinia, Unocss and Naive UI, written in JavaScript rather than TypeScript. Version 2.0 pairs it with a separate NestJS, TypeORM and MySQL backend (isme-nest-serve) that provides JWT auth and RBAC. Routes are generated from permissions returned by the backend, and CRUD table, page and modal components are included. It contains no AI features.

- **+** Routes generated from backend permissions, with separate 403 and 404 pages
- **+** Ships CRUD table, Page and Modal components built on Naive UI
- **+** Community backends exist in Java and Go besides the NestJS one
- **+** MIT license, with a live 2.0 demo and a documentation site
- **−** No AI functionality; it is a generic admin template
- **−** Frontend is plain JavaScript, no TypeScript
- **−** Backend is a separate repository; menus are managed through it
- **−** Last release was 2023-12-20; no Docker or compose files

<sub>Vue · Needs NestJS backend (isme-nest-serve), MySQL, Redis · GitHub template · ⚠️ .env file committed · [Repo](https://github.com/zclzone/vue-naive-admin) · [▶️ Demo ↗](https://admin.isme.top) · [📖 Docs ↗](https://isme.top) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vue-naive-admin/)</sub>

<a name="nextjs-saas-starter-kit-lite"></a>
### #&#8288;176 [nextjs-saas-starter-kit-lite](https://github.com/makerkit/nextjs-saas-starter-kit-lite) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: niche (16) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 468 · MIT · Oct 2026</sub>

**Next.js and Supabase SaaS starter with auth and marketing pages.**

Turborepo monorepo with a Next.js app, Supabase authentication, protected routes, user profile and settings, i18n, and responsive marketing pages. It is the trimmed free edition of the paid Makerkit kit, so billing, team accounts, mailers and an admin panel are left out. Local development runs Supabase through its CLI, which needs a Docker daemon.

- **+** Auth logic isolated in a reusable @kit/auth package inside a Turborepo monorepo
- **+** Ships Supabase migrations and seed data, with pnpm scripts for local start, stop and reset
- **+** Tooling preconfigured: strict TypeScript, Oxlint, Oxfmt, Playwright, Tailwind v4, Shadcn UI
- **+** Deployment steps documented for Vercel, Cloudflare and Railway
- **−** No billing, team accounts, email sending or admin panel; those are in the paid edition
- **−** No AI features included
- **−** README says no support is provided and docs are still being updated
- **−** Requires Docker and the Supabase CLI for local development

<sub>TypeScript · Needs Supabase, Docker, Node.js 18+, PNPM · GitHub template · [Repo](https://github.com/makerkit/nextjs-saas-starter-kit-lite) · [🌐 Site ↗](https://makerkit.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nextjs-saas-starter-kit-lite/)</sub>

<a name="wot-starter"></a>
### #&#8288;177 [wot-starter](https://github.com/wot-ui/wot-starter) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: niche (12) · Freshness: active (86) · Maintenance: weak (0) · Agent-ready: ready (85) (each out of 100, weighted). Click for how we rank.") · ⭐ 395 · MIT · Aug 2026</sub>

**uni-app starter with Wot UI components, file-based routing and UnoCSS.**

Template for building uni-app projects with Vue 3, Vite and TypeScript, forked from vitesse-uni-app with the Wot UI V2 component library integrated. It adds file-based routing, auto-imported components and APIs, a layout system, Alova for requests, and a CI plugin for mini-program builds. The README describes no built-in AI features, so it fits this list only as a mobile and cross-platform app base.

- **+** File-based routing, component and API auto-import, and layouts preconfigured
- **+** Includes Alova for requests and Uni Echarts for charts
- **+** Uni Mini CI plugin automates mini-program build and upload
- **+** Online demo and documentation are published
- **−** No AI features, model integration or LLM examples in the README
- **−** No auth, billing or database included, only front-end scaffolding
- **−** Documentation and README are in Chinese only
- **−** Tied to the uni-app and Wot UI ecosystem

<sub>Vue · Needs Node.js, pnpm · GitHub template · [Repo](https://github.com/wot-ui/wot-starter) · [▶️ Demo ↗](https://starter.wot-ui.cn/demo/#/) · [📖 Docs ↗](https://starter.wot-ui.cn/guide/installation.html) · [🌐 Site ↗](https://starter.wot-ui.cn/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/wot-starter/)</sub>

<a name="mall-swarm"></a>
### #&#8288;178 [mall-swarm](https://github.com/macrozheng/mall-swarm) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: widely used (85) · Freshness: slowing (37) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 13k · Apache-2.0 · May 2026</sub>

**Spring Cloud microservice e-commerce system with Vue admin console.**

mall-swarm is a Java e-commerce backend split into microservices: auth, gateway, admin, portal, search and monitor. It is built on Spring Cloud 2025, Spring Boot 3.5, Sa-Token, MyBatis and Elasticsearch. It pairs with separate Vue admin and uni-app storefront repos, and includes a registry, config center, monitoring and Kubernetes deployment notes.

- **+** Full microservice split: gateway, auth, admin, portal, search, monitor, with Seata for transactions
- **+** Live demos for both the admin console and the mobile storefront
- **+** Extensive tutorials and video course; dev-v2 branch keeps Spring Boot 2.7
- **+** Deployment coverage includes Docker, Jenkins and Kubernetes
- **−** Heavy dependency stack: MySQL, Redis, Elasticsearch, MongoDB, RabbitMQ, Logstash, Nginx
- **−** Admin and mobile frontends live in separate repositories
- **−** Documentation and tutorials are mainly in Chinese
- **−** No Docker or Compose files detected; last release was 2024-03

<sub>Java · Needs JDK 17, MySQL 5.7, Redis 7.0, Elasticsearch 7.17.3, MongoDB 5.0, RabbitMQ 3.10.5, Nginx 1.22, Nacos, Logstash 7.17.3, Kibana 7.17.3 · [Repo](https://github.com/macrozheng/mall-swarm) · [▶️ Demo ↗](https://www.macrozheng.com/admin/index.html) · [📖 Docs ↗](https://cloud.macrozheng.com) · [🌐 Site ↗](https://cloud.macrozheng.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mall-swarm/)</sub>

<a name="nextbase-nextjs-supabase-starter"></a>
### #&#8288;179 [nextbase-nextjs-supabase-starter](https://github.com/imbhargav5/nextbase-nextjs-supabase-starter) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: known (30) · Freshness: recent (70) · Maintenance: weak (7) · Agent-ready: minimal (45) (each out of 100, weighted). Click for how we rank.") · ⭐ 830 · MIT · Oct 2026</sub>

**Next.js 16 and Supabase SaaS starter with auth, RLS and typed server actions.**

Turborepo monorepo with a Next.js 16 web app and a Supabase database app. It wires SSR-correct Supabase auth (email, magic link, OAuth), RLS-protected tables with timestamped migrations, and next-safe-action with Zod. UI is shadcn/ui on Tailwind v4, tested with Vitest and Playwright. Billing, teams, RBAC and AI kits are only in the paid NextBase kits.

- **+** RLS policies and timestamped SQL migrations on user-owned tables, with a pgTAP test scaffold
- **+** Auth works across browser, server components, actions and middleware via @supabase/ssr
- **+** Zod-validated next-safe-action clients, including one that rejects unauthenticated calls
- **+** Vitest and Playwright wired into Turbo pipelines, plus Changesets release automation
- **−** No Stripe billing, teams, RBAC or transactional email in the free starter
- **−** No AI features in the free repo; AI kits are in the paid edition
- **−** Tied to Supabase; the README says to use another starter for other backends
- **−** Last release was 2023-11-25; README demo and docs links are unfilled placeholders

<sub>TypeScript · Needs Supabase (local stack or hosted project), Node 22+, pnpm · env example file · [Repo](https://github.com/imbhargav5/nextbase-nextjs-supabase-starter) · [🌐 Site ↗](https://usenextbase.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nextbase-nextjs-supabase-starter/)</sub>

<a name="paddle-nextjs-starter-kit"></a>
### #&#8288;180 [paddle-nextjs-starter-kit](https://github.com/paddlehq/paddle-nextjs-starter-kit) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (8) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 360 · Apache-2.0 · Oct 2026</sub>

**Next.js SaaS starter with Paddle Billing subscriptions and Supabase auth.**

Next.js app that wires Paddle Billing into a SaaS skeleton: a localized three-tier pricing page, Paddle Checkout, and customer screens for subscriptions and payments. Supabase handles auth and user storage, and Paddle webhooks sync customer and subscription data into it. The UI uses shadcn/ui and Tailwind, and setup is built around a Vercel deploy.

- **+** Webhook endpoint at /api/webhook syncs Paddle customers and subscriptions into Supabase
- **+** Pricing page localized for 200+ markets via Paddle.js
- **+** Includes customer-facing subscription and payment history screens
- **+** Sandbox mode with test card allows end-to-end checkout testing before going live
- **−** Requires Paddle Billing; Paddle Classic is not supported
- **−** Tied to Supabase for auth and Vercel for the documented deploy path
- **−** Plan prices are set by editing pricing-tier.ts with Paddle price IDs
- **−** No AI features included despite the list's focus

<sub>TypeScript · Needs Paddle Billing account, Supabase, Vercel, Node.js >20 · env example file · sign-in: Supabase Auth · [Repo](https://github.com/paddlehq/paddle-nextjs-starter-kit) · [▶️ Demo ↗](https://paddle-billing.vercel.app/) · [📖 Docs ↗](https://developer.paddle.com/build/nextjs-supabase-vercel-starter-kit) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/paddle-nextjs-starter-kit/)</sub>

<a name="electrik"></a>
### #&#8288;181 [electrik](https://github.com/electrikhq/electrik) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: weak (10) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 310 · MIT · Dec 2026</sub>

**Laravel SaaS starter with team accounts and Stripe billing.**

Electrik adds authentication, team management, onboarding, and an operator console to Laravel 12 or 13 as a Composer package. It handles team subscriptions and metered billing through Stripe and Laravel Cashier, and ships account pages built with Livewire 4 and Slate 3.

- **+** Composer updates keep product routes and pages under the Electrik namespace.
- **+** Authentication includes passkeys, 2FA, magic links, and four social login providers.
- **+** Team roles use scoped Spatie permissions, and API tokens can be scoped to a team.
- **+** Team billing supports plans, add-ons, metered usage, and invoices.
- **−** Billing requires a Stripe account and webhook configuration.
- **−** React and Inertia frontends need separate scaffolding.
- **−** Older tags such as v5.0.0 retain Business Source License 1.1.

<sub>PHP · Needs PHP 8.3+, Laravel 12.x or 13.x, Livewire 4, Tailwind CSS v4, electrik/slate ^3.0, electrik/teamwork ^11.0, spatie/laravel-permission ^6.0, laravel/cashier ^15.0, Stripe account for billing · [Repo](https://github.com/electrikhq/electrik) · [▶️ Demo ↗](https://demo.electrik.dev) · [📖 Docs ↗](https://electrik.dev/docs) · [🌐 Site ↗](https://electrik.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/electrik/)</sub>

<a name="fantastic-mobile-basic"></a>
### #&#8288;182 [fantastic-mobile/basic](https://github.com/fantastic-mobile/basic) <sub>score [37](../README.md#-how-we-rank "Score 37/100. Adoption: niche (4) · Freshness: active (100) · Maintenance: weak (16) · Agent-ready: none (15) (each out of 100, weighted). Click for how we rank.") · ⭐ 308 · MIT · Nov 2026</sub>

**Vue 3 and Vite starter for mobile H5 apps with file-based routing.**

Fantastic-mobile is the basic edition of a Vue 3.6 / Vite 8 project template for mobile H5 apps. It bundles Pinia, UnoCSS, VueUse, TypeScript, ESLint and Stylelint, with Vant as the default UI library. It adds layout components, file-system routing, page keep-alive control, permission checks and i18n with RTL, and includes Skills for AI coding agents.

- **+** File-system routing and configurable page keep-alive for mobile H5 apps
- **+** Layout components cover top navbar, tab bar, back-to-top and scroll restore
- **+** Ships with i18n and RTL support
- **+** Includes Skills so AI coding agents can work with the project structure
- **−** Some listed features belong to the paid professional edition, not this basic repo
- **−** README is Chinese only and gives no setup or usage steps
- **−** No backend, auth service, billing or database included
- **−** Main branch may hold unreleased changes; README recommends release archives

<sub>Vue · GitHub template · [Repo](https://github.com/fantastic-mobile/basic) · [🌐 Site ↗](https://fantastic-mobile.hurui.me) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/fantastic-mobile-basic/)</sub>

<a name="paopao-ce"></a>
### #&#8288;183 [paopao-ce](https://github.com/rocboss/paopao-ce) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: popular (67) · Freshness: recent (53) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.5k · MIT · Jul 2026</sub>

**Self-hosted micro-community platform with a Go backend and Vue 3 web client.**

PaoPao is a social micro-community system: a Go backend (Gin, GORM) with a Vue 3 and Naive UI web client and an optional Tauri desktop app. It stores data in MySQL, PostgreSQL or SQLite, caches in Redis, searches with Meilisearch, and supports several object storage providers. Capability bundles are selected through Features suites in config.yaml. It has no AI functionality, so it is a loose fit for this list.

- **+** Backend, Vue 3 web client and Tauri desktop app live in one repository
- **+** Supports MySQL, PostgreSQL, SQLite, Redis, Meilisearch and local, MinIO, AliOSS, COS, OBS or S3 storage
- **+** Docker Compose brings up the app, Meilisearch and RedisInsight for local evaluation
- **+** Admin UI handles site, search and storage settings, so YAML stays small
- **−** No AI features; it is a community platform, not an AI starter
- **−** Source setup needs MySQL, Redis and Meilisearch plus Go 1.24+ and Node 20.19+
- **−** Some admin settings are restart-required, and others apply live
- **−** Last tagged release is April 2025, while commits continue on a staged branch model

<sub>Go · Needs MySQL, Redis, Meilisearch · Docker · [Repo](https://github.com/rocboss/paopao-ce) · [▶️ Demo ↗](https://paopao-demo.vercel.app/) · [📖 Docs ↗](https://www.yuque.com/rocs/paopao/about) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/paopao-ce/)</sub>

<a name="extensive-react-boilerplate"></a>
### #&#8288;184 [extensive-react-boilerplate](https://github.com/brocoders/extensive-react-boilerplate) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: niche (19) · Freshness: active (81) · Maintenance: weak (0) · Agent-ready: partly (55) (each out of 100, weighted). Click for how we rank.") · ⭐ 511 · MIT · Aug 2026</sub>

**Next.js admin starter with auth, user CRUD, i18n and shadcn/ui.**

A Next.js and TypeScript frontend boilerplate with sign in, sign up, password reset, email confirmation and refresh-token auth, plus user management CRUD and file upload. It uses shadcn/ui with Tailwind, React Hook Form, React Query and i18next, and ships Playwright E2E tests and GitHub Actions CI. It pairs with the same vendor's NestJS backend boilerplate and has no AI features.

- **+** Auth flow covers sign up, reset password, email confirmation and refresh tokens
- **+** Includes Playwright E2E tests and GitHub Actions CI out of the box
- **+** i18n and dark mode via i18next and shadcn/ui with Tailwind
- **+** Resource and field generators for adding CRUD pages
- **−** No AI features despite being listed in an AI starter list
- **−** No billing or payments wired in
- **−** Needs the separate NestJS backend for auth and users
- **−** No tagged releases and no Docker setup

<sub>TypeScript · Needs brocoders/nestjs-boilerplate backend · GitHub template · [Repo](https://github.com/brocoders/extensive-react-boilerplate) · [▶️ Demo ↗](https://react-boilerplate-coral.vercel.app) · [📖 Docs ↗](https://github.com/brocoders/extensive-react-boilerplate/blob/main/docs/README.md) · [🌐 Site ↗](https://bcboilerplates.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/extensive-react-boilerplate/)</sub>

<a name="flarestarter"></a>
### #&#8288;185 [flarestarter](https://github.com/flarestarter/flarestarter) <sub>score [36](../README.md#-how-we-rank "Score 36/100. Adoption: niche (16) · Freshness: active (81) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 477 · Apache-2.0 · Aug 2026</sub>

**TanStack Start SaaS starter for Cloudflare Workers with auth, Stripe and admin.**

FlareStarter is a TypeScript SaaS boilerplate built on TanStack Start (React 19) and Cloudflare Workers, using D1 with Drizzle, KV and R2. It wires in better-auth, Stripe subscriptions and lifetime purchases, Resend email, en/zh i18n, SEO and an admin console. It also ships llms.txt endpoints and an AGENTS.md so coding agents can work in the repo.

- **+** Auth, Stripe billing, R2 uploads, email and admin console are implemented, not stubbed
- **+** Optional integrations (Stripe, Resend, OAuth, Turnstile) turn off when keys are blank
- **+** Vitest unit tests plus Workers/D1 integration tests via @cloudflare/vitest-pool-workers
- **+** Ships AGENTS.md and llms.txt/llms-full.txt for coding agents and AI crawlers
- **−** Tied to Cloudflare Workers, D1, KV and R2; not portable to other hosts
- **−** Email uses string templates because React Email does not run on workerd
- **−** Only English and Chinese locales are included
- **−** No LLM or model features beyond llms.txt and agent docs

<sub>TypeScript · Needs Cloudflare Workers, Cloudflare D1, Cloudflare KV, Cloudflare R2, Stripe, Resend, better-auth, Node.js >= 22, pnpm >= 9 · sign-in: Better Auth · [Repo](https://github.com/flarestarter/flarestarter) · [▶️ Demo ↗](https://flarestarter.com) · [📖 Docs ↗](https://flarestarter.com/docs) · [🌐 Site ↗](https://flarestarter.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/flarestarter/)</sub>

<a name="create-t3-app"></a>
### #&#8288;186 [create-t3-app](https://github.com/t3-oss/create-t3-app) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: widely used (93) · Freshness: quiet (10) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 29k · MIT · Dec 2025</sub>

**CLI that scaffolds a typesafe Next.js app with tRPC and Prisma or Drizzle.**

create-t3-app is an npm CLI that generates a Next.js project from the T3 Stack: TypeScript, Tailwind CSS, tRPC, NextAuth.js, and Prisma or Drizzle. Each piece is optional and chosen through prompts, so the output matches the selected options. It ships no model or agent code; it is a general full-stack web scaffold.

- **+** Modular: tRPC, Prisma, Drizzle, NextAuth.js and Tailwind are each opt-in
- **+** Runs through npm, yarn, pnpm or bun with one create command
- **+** Typesafety from database schema to client via tRPC and TypeScript
- **+** MIT licensed, with a docs site and an active Discord
- **−** No AI features, model integrations or LLM examples included
- **−** No billing, state management or deployment setup; you bring your own
- **−** Opinionated stack: Next.js and TypeScript only, no other frameworks
- **−** No Docker or compose files provided

<sub>TypeScript · Needs Node.js, Next.js, tRPC, Tailwind CSS, Prisma, Drizzle, NextAuth.js · [Repo](https://github.com/t3-oss/create-t3-app) · [📖 Docs ↗](https://create.t3.gg/en/installation) · [🌐 Site ↗](https://create.t3.gg) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/create-t3-app/)</sub>

<a name="vite-electron-builder"></a>
### #&#8288;187 [vite-electron-builder](https://github.com/cawa-93/vite-electron-builder) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: popular (58) · Freshness: recent (55) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 3.0k · MIT · Jun 2026</sub>

**Electron app template with Vite, electron-builder, Playwright tests and auto-update.**

A monorepo template for desktop apps on Electron, with separate packages for the main process and preload scripts. The renderer is not included: `npm run init` creates a Vite renderer or integrates one under the name `@app/renderer`. electron-builder packages the app, and GitHub Actions publish releases to GitHub Releases, which the built-in auto-updater reads. It has no AI features.

- **+** Follows Electron security guidance with context isolation and a preload-only Node.js boundary
- **+** Preload exports can be imported directly in the renderer, with no manual exposeInMainWorld calls
- **+** End-to-end Playwright tests run against the compiled app
- **+** CI workflows type-check each push and publish releases for auto-update
- **−** No AI features, auth, billing or database, so it fits this list only loosely
- **−** No renderer ships; you must create or integrate one with `npm run init`
- **−** Auto-update is preconfigured for GitHub Releases only; other hosts need manual setup
- **−** Non-Vite bundlers may need changes to the dev-mode.js script

<sub>TypeScript · Needs Node.js, npm, Electron, electron-builder, Vite, Playwright, GitHub Actions · GitHub template · [Repo](https://github.com/cawa-93/vite-electron-builder) · [▶️ Demo ↗](https://github.com/cawa-93/vite-electron-builder/deployments) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/vite-electron-builder/)</sub>

<a name="main"></a>
### #&#8288;188 [main](https://github.com/fireact-dev/main) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (21) · Freshness: active (93) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 563 · MIT · Sep 2026</sub>

**React and Firebase SaaS framework with Stripe subscriptions and team roles.**

fireact.dev is a SaaS starter built on React, TypeScript, TailwindCSS and Firebase (Authentication, Firestore, Cloud Functions), with Stripe for subscriptions. A create-fireact-app CLI scaffolds a project, walks through Firebase and Stripe setup, and runs locally on the Firebase emulators. It also ships a Claude Code skill, /fireact-builder, with 8 customization playbooks.

- **+** Auth, role-based access, team invitations and Stripe billing portal included
- **+** CLI scaffolds the project and prompts for Firebase and Stripe configuration
- **+** Runs locally on Firebase emulators with a Stripe webhook forwarding workflow
- **+** Bundled Claude Code skill with 8 playbooks for post-install customization
- **−** Tied to Firebase and Stripe; no other database, auth or payment providers
- **−** AI is limited to the Claude Code skill; no in-app model features described
- **−** No tagged releases, so versioning is unclear
- **−** Stripe webhook secret sits in a JSON config file and needs a rebuild on change

<sub>TypeScript · Needs Firebase, Stripe, Node.js, Firebase CLI, Stripe CLI · [Repo](https://github.com/fireact-dev/main) · [▶️ Demo ↗](https://fireact.dev/demos/) · [📖 Docs ↗](https://docs.fireact.dev) · [🌐 Site ↗](https://fireact.dev) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/main/)</sub>

<a name="lastsaas"></a>
### #&#8288;189 [lastsaas](https://github.com/metavert-io/lastsaas) <sub>score [34](../README.md#-how-we-rank "Score 34/100. Adoption: niche (1) · Freshness: active (90) · Maintenance: weak (11) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 198 · MIT · Nov 2026</sub>

**Go and React multi-tenant SaaS boilerplate with Stripe billing and admin UI.**

LastSaaS is a SaaS starter with a Go backend, a React + TypeScript frontend and MongoDB. It covers multi-tenant accounts with owner/admin/user roles, JWT and OAuth login, MFA, Stripe subscriptions and credit bundles, white-label branding, API keys, outgoing webhooks and an admin interface. It also ships a read-only MCP server and a CLI for administration.

- **+** MIT-licensed Go backend with multi-tenant RBAC and per-tenant billing
- **+** Stripe subscriptions, per-seat pricing, trials, credit bundles, invoices and promo codes included
- **+** Outgoing webhooks with 19 event types, HMAC-SHA256 signing, plus scoped lsk_ API keys
- **+** Health monitoring and product analytics dashboards plus a read-only admin MCP server
- **−** Requires MongoDB; no SQL database option
- **−** Depends on Stripe for billing and Resend for email
- **−** AI is limited to a read-only admin MCP server, not in-product AI features
- **−** README gives conflicting MCP tool counts (32 in text, 26 in table)

<sub>Go · Needs MongoDB, Stripe, Resend · Docker · env example file · [Repo](https://github.com/metavert-io/lastsaas) · [🌐 Site ↗](https://metavert.io/lastsaas) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/lastsaas/)</sub>

<a name="electron-vite-vue"></a>
### #&#8288;190 [electron-vite-vue](https://github.com/electron-vite/electron-vite-vue) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: popular (69) · Freshness: slowing (40) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 4.9k · MIT · Jun 2026</sub>

**Electron, Vue 3 and Vite desktop app boilerplate in TypeScript.**

Minimal Electron starter built on the official Vite template-vue-ts, with separate entry points for the main process, preload scripts and the Vue renderer. It allows Node.js APIs and C/C++ native addons in the renderer through a Vite adapter. The README mentions no AI features, so it fits this list only as a generic desktop app base.

- **+** Stays close to the official Vite template-vue-ts, so few custom conventions to learn
- **+** Simple layout: electron/main, electron/preload and src for the renderer
- **+** Supports C/C++ native addons and Node.js modules via vite-plugin-electron-renderer
- **+** Multiple windows are described as easy to implement
- **−** No AI, auth, billing or database code is included
- **−** Last tagged release is from April 2024
- **−** Renderer Node.js access needs manual nodeIntegration setup and a security review
- **−** Vue only; React users need the separate electron-vite-react template

<sub>TypeScript · Needs Node.js, npm · GitHub template · [Repo](https://github.com/electron-vite/electron-vite-vue) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/electron-vite-vue/)</sub>

<a name="ant-design-pro-blazor"></a>
### #&#8288;191 [ant-design-pro-blazor](https://github.com/ant-design-blazor/ant-design-pro-blazor) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: known (31) · Freshness: slowing (47) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 834 · Apache-2.0 · Jun 2026</sub>

**Ant Design Pro admin UI as a Blazor dotnet project template.**

A `dotnet new` template that scaffolds a Blazor enterprise admin app based on Ant Design Pro, with prebuilt pages for dashboards, forms, lists, profiles, account, result, exception and login/register. It can target webapp, wasm or server hosting and use plain CSS or Less for themes. It has no AI features, so it fits this list only as a generic app starter.

- **+** Installs via `dotnet new install AntDesign.Templates`; no manual cloning needed
- **+** Supports webapp, wasm and server hosting models via `--host`
- **+** Ships many prebuilt pages: dashboards, step forms, lists, profiles, login, error pages
- **+** Optional Less theme compilation via `--styles less`
- **−** No AI functionality; unrelated to model or LLM workflows
- **−** README mentions no auth backend, billing or database wiring
- **−** Last release is 2025-05-13, older than the latest commits
- **−** Full page set requires the `--full` flag; default output is smaller

<sub>HTML · Needs .NET SDK, NodeJS (only for Less styles) · GitHub template · [Repo](https://github.com/ant-design-blazor/ant-design-pro-blazor) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ant-design-pro-blazor/)</sub>

<a name="nextjs-starter"></a>
### #&#8288;192 [nextjs-starter](https://github.com/once-ui-system/nextjs-starter) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: known (31) · Freshness: recent (70) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 831 · MIT · Oct 2026</sub>

**Next.js starter template built on the Once UI component library.**

Starter template that wires the Once UI Core package into a Next.js app, with a single-file design config, 100+ components, charts and SEO components for meta and schema setup. The README describes no AI features, auth, billing or database. Paid Once UI Pro products cover fuller apps.

- **+** Design config lives in a single file
- **+** Includes responsive chart components and SEO components for meta and schema
- **+** MIT licensed, with a live demo and separate docs site
- **+** Written in TypeScript on Next.js
- **−** No AI, auth, billing or database integration described
- **−** Full app templates (Stack) require the paid Once UI Pro
- **−** Last release is 2025-06-12, while commits continue to 2026-10-21
- **−** Ties the UI layer to Once UI instead of shadcn or Tailwind

<sub>TypeScript · Needs Once UI Core · GitHub template · env example file · [Repo](https://github.com/once-ui-system/nextjs-starter) · [▶️ Demo ↗](https://demo.once-ui.com) · [📖 Docs ↗](https://docs.once-ui.com/quick-start) · [🌐 Site ↗](https://once-ui.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nextjs-starter/)</sub>

<a name="minshop"></a>
### #&#8288;193 [minshop](https://github.com/ddyy/minshop) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: niche (1) · Freshness: active (88) · Maintenance: weak (11) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 232 · MIT · Aug 2026</sub>

**Astro store on Cloudflare Workers that agents can pay via Lightning or MCP.**

minshop is a server-rendered store for Cloudflare Workers with D1 and R2, a full admin, and Stripe, Lightning (phoenixd or LNbits), OpenNode and demo payment rails. Catalog and checkout are exposed as HTML, JSON (/api/products, /api/checkout) and an optional MCP server, so an agent can browse and pay a Lightning invoice without a human. It scaffolds with `npm create minshop@latest`.

- **+** Same checkout reachable over HTML, JSON and MCP, including agent-paid Lightning invoices
- **+** Payments and storage sit behind interfaces, so adding a rail is one adapter
- **+** Provider keys are entered in Admin and stored encrypted in D1; Worker needs two secrets
- **+** Fits Cloudflare free-plan allowances by default; live demo uses test payments
- **−** Tied to Cloudflare Workers, D1 and R2; no documented way to run elsewhere
- **−** /admin/setup is publicly open until an admin password is set
- **−** Discount codes are managed in the Stripe Dashboard, not in Admin
- **−** Tax calculation requires Stripe Tax to be activated separately

<sub>TypeScript · Needs Cloudflare Workers, Cloudflare D1, Cloudflare R2, Stripe, phoenixd or LNbits, Node >= 22.12 · [Repo](https://github.com/ddyy/minshop) · [▶️ Demo ↗](https://demo.minshop.dev/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/minshop/)</sub>

<a name="mkdirs"></a>
### #&#8288;194 [mkdirs](https://github.com/mkthingshq/mkdirs) <sub>score [32](../README.md#-how-we-rank "Score 32/100. Adoption: niche (3) · Freshness: active (81) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 306 · Apache-2.0 · Aug 2026</sub>

**Next.js starter for directories with AI-assisted submissions.**

Mkdirs provides searchable directory listings organized by categories, collections, and tags. It uses AI to assist website submissions and generate content, Auth.js for user accounts, and Stripe for paid and sponsored listings. Sanity manages directory content and blog posts, while Resend handles transactional email and newsletters.

- **+** Supports free, paid, and sponsored submissions.
- **+** Includes search, categories, collections, and tags for browsing listings.
- **+** Supports deployment on Vercel or with Docker.
- **−** Directory content and blog posts depend on Sanity.
- **−** Paid and sponsored submissions depend on Stripe.
- **−** Transactional email and newsletter delivery depend on Resend.

<sub>TypeScript · Needs Sanity, Stripe, Resend · Docker · env example file · sign-in: Auth.js · [Repo](https://github.com/mkthingshq/mkdirs) · [▶️ Demo ↗](https://demo.mkdirs.com) · [📖 Docs ↗](https://docs.mkdirs.com) · [🌐 Site ↗](https://mkdirs.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mkdirs/)</sub>

<a name="saas-starter-kit"></a>
### #&#8288;195 [saas-starter-kit](https://github.com/boxyhq/saas-starter-kit) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: popular (70) · Freshness: slowing (33) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 5.0k · Apache-2.0 · May 2026</sub>

**Next.js SaaS boilerplate with teams, SAML SSO, SCIM and audit logs.**

Next.js and TypeScript boilerplate for multi-tenant SaaS apps, using Prisma on Postgres and NextAuth.js for login. It includes team management, roles and permissions, SAML SSO and SCIM directory sync via BoxyHQ Jackson, Svix webhooks, Retraced audit logs and Stripe payments. It has no AI features built in; those are left to the user.

- **+** Enterprise features included: SAML SSO, SCIM directory sync, audit logs, roles and permissions
- **+** Login via email/password, magic link, Google and GitHub through NextAuth.js
- **+** Playwright E2E tests and a docker-compose file with Postgres for local setup
- **+** Deploy buttons for Vercel, Heroku and DigitalOcean
- **−** No AI features or model integrations; the AI part is entirely up to you
- **−** Billing and subscriptions are listed under Coming Soon; only Stripe payments exist
- **−** Webhooks and audit logs depend on external services (Svix, Retraced)
- **−** Unit and integration tests are not yet written; last release is 2024-12-24

<sub>TypeScript · Needs PostgreSQL, Node.js >=18, SMTP provider, Svix, Retraced, Stripe, BoxyHQ SAML Jackson · env example file · sign-in: Auth.js · [Repo](https://github.com/boxyhq/saas-starter-kit) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/saas-starter-kit/)</sub>

<a name="nextacular"></a>
### #&#8288;196 [nextacular](https://github.com/nextacular/nextacular) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: known (41) · Freshness: slowing (39) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.4k · MIT · May 2026</sub>

**Next.js starter for multi-tenant SaaS with workspaces, teams and billing.**

Nextacular is a Next.js, Tailwind and Prisma starter for multi-tenant SaaS apps. It includes authentication, workspaces and teams, custom domains, email through Nodemailer, and Stripe subscription billing. The README describes no AI features; it is a general SaaS boilerplate.

- **+** Multi-tenancy, workspaces, teams and custom domains included out of the box
- **+** Auth, Stripe billing, email and Prisma database already wired in
- **+** Live demo and hosted documentation available
- **+** One-click Vercel deploy button with the required env vars listed
- **−** README lists no AI features or model integrations
- **−** Pinned to Next.js 13.1.0, Prisma 4.4.0 and Stripe 10.13.0; dependencies are dated
- **−** Last release was 2022-12-28
- **−** Needs an external SQL/PostgreSQL database and an SMTP email service

<sub>TypeScript · Needs PostgreSQL, Stripe, SMTP email service, Vercel · GitHub template · env example file · sign-in: Auth.js · [Repo](https://github.com/nextacular/nextacular) · [▶️ Demo ↗](https://demo.nextacular.co) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nextacular/)</sub>

<a name="open-source-saas-boilerpate"></a>
### #&#8288;197 [open-source-saas-boilerpate](https://github.com/saasforge/open-source-saas-boilerpate) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: known (31) · Freshness: recent (71) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 841 · MIT · Jul 2026</sub>

**Flask and React SaaS starter with JWT email auth and PostgreSQL.**

A SaaS web app boilerplate with a Flask backend, a React frontend built with Webpack/Babel, and PostgreSQL. It ships email-confirmed registration, cookie-based JWT login, a profile page, a dashboard with JSON-driven menus, and a transactional email service. The README describes no AI features and no billing.

- **+** Auth included: email-confirmed registration, login, logout, cookie-based JWT with refresh
- **+** Files named api.py are auto-registered; menus and routes are generated from JSON
- **+** Docker Compose setup plus init script that creates tables and User/Admin roles
- **+** User, Role, Account and AccountHistory models with a flask dbupdate command
- **−** README targets Python 3.5, which is long past end of life
- **−** No billing or payments described, and no AI integration
- **−** init script drops all tables in the target database by default
- **−** Maker brand link may be removed but not replaced with your own brand

<sub>JavaScript · Needs PostgreSQL, SMTP mail server, Python, Node.js · Docker · [Repo](https://github.com/saasforge/open-source-saas-boilerpate) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/open-source-saas-boilerpate/)</sub>

<a name="nuxt-primevue-starter"></a>
### #&#8288;198 [nuxt-primevue-starter](https://github.com/sfxcode/nuxt-primevue-starter) <sub>score [31](../README.md#-how-we-rank "Score 31/100. Adoption: niche (8) · Freshness: active (84) · Maintenance: weak (10) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 369 · MIT · Oct 2026</sub>

**Nuxt 4 and PrimeVue 4 starter with FormKit validation and Pinia.**

A Vue starter built on Nuxt 4 with PrimeVue 4 (Aura theme) and the FormKit-PrimeVue-Nuxt module for form validation. It bundles Pinia, UnoCSS, VueUse, Nuxt Content, i18n, TipTap and Vitest. It has no AI features and no auth, billing or database layer.

- **+** Pre-wired PrimeVue 4 Aura theme with dark mode selector and auto-imported components
- **+** FormKit validation and i18n installed through the formkit-primevue-nuxt module
- **+** Includes Vitest, nuxt-test-utils and Compodium component playground
- **+** MIT licensed, with a PrimeVue 3 branch kept for older projects
- **−** No AI functionality, auth, billing or database included
- **−** README feature list says Nuxt 3 while the title says Nuxt 4
- **−** No Docker or compose files provided
- **−** Setup documented only for Node 20 and pnpm

<sub>Vue · Needs Node.js 20, pnpm · [Repo](https://github.com/sfxcode/nuxt-primevue-starter) · [▶️ Demo ↗](https://vite-primevue-starter.netlify.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nuxt-primevue-starter/)</sub>

<a name="unibest"></a>
### #&#8288;199 [codercup/unibest](https://github.com/codercup/unibest) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: popular (57) · Freshness: slowing (33) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · MIT · Mar 2026</sub>

**uniapp starter template with Vue 3, TypeScript, Vite and UnoCSS, scaffolded by CLI.**

unibest is a uniapp project template built on Vue 3, TypeScript, Vite 5, UnoCSS, wot-ui and z-paging. It runs H5, mini-program and App builds from the command line without HBuilderX, and ships file-based routing, layouts, request wrappers with interceptors, login interception and i18n. Projects are created with `pnpm create unibest`, which can add the i18n and login features at creation time or later.

- **+** Targets H5, iOS, Android and WeChat, ByteDance, Kuaishou, Alipay, DingTalk and Baidu mini-programs
- **+** CLI scaffolds projects and adds i18n or login features after creation
- **+** Built-in conventional routing, request interceptors, login guard and i18n
- **+** Dev and build run from the command line with hot reload
- **−** No AI features; it is a generic uniapp frontend template
- **−** Native App builds and cloud packaging still require HBuilderX
- **−** No backend, database or billing included
- **−** README is mostly Chinese, and the repo moved to feige996/unibest, so this one is stale

<sub>TypeScript · Needs Node >=18, pnpm >=9, HBuilderX (App builds), WeChat DevTools (mini-program) · GitHub template · [Repo](https://github.com/codercup/unibest) · [▶️ Demo ↗](https://unibest-tech.github.io/hello-unibest) · [📖 Docs ↗](https://unibest.tech/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/unibest/)</sub>

<a name="yas"></a>
### #&#8288;200 [yas](https://github.com/nashtech-garage/yas) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: known (49) · Freshness: slowing (42) · Maintenance: weak (8) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.0k · MIT · Jun 2026</sub>

**Java microservice e-commerce sample with Spring Boot, Keycloak, Kafka and Next.js.**

YAS (Yet Another Shop) is a pet project for practicing a microservice e-commerce application in Java 25 and Spring Boot 4.0. It ships a Next.js storefront and backoffice, per-domain services (product, cart, order, payment, inventory, tax, search and others), and Keycloak, Kafka, Elasticsearch and Grafana-based observability. It runs locally with Docker Compose or on Kubernetes. It contains no AI features.

- **+** Covers many services (cart, order, payment, inventory, tax, promotion) each with its own CI workflow
- **+** Includes observability stack: OpenTelemetry, Grafana, Loki, Prometheus, Tempo
- **+** Compose files split into core, search and observability, so a subset can run
- **+** Kubernetes deploy manifests and Swagger UI for all service APIs are provided
- **−** No AI functionality; it is a plain e-commerce reference, not an AI starter
- **−** Full stack needs at least 16GB RAM via Docker Compose
- **−** Requires editing the hosts file and manually running a source connectors script
- **−** First run may fail and need a restart; last release was 2024-11-11

<sub>Java · Needs Docker Compose, PostgreSQL, Keycloak, Kafka, Elasticsearch, Grafana, Loki, Prometheus, Tempo · Docker · ⚠️ .env file committed · [Repo](https://github.com/nashtech-garage/yas) · [📖 Docs ↗](https://github.com/nashtech-garage/yas/tree/main/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/yas/)</sub>

<a name="nextjs-billing"></a>
### #&#8288;201 [nextjs-billing](https://github.com/lmsqueezy/nextjs-billing) <sub>score [30](../README.md#-how-we-rank "Score 30/100. Adoption: niche (28) · Freshness: recent (62) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 743 · MIT · Jun 2026</sub>

**Next.js subscription billing starter with Lemon Squeezy and GitHub auth.**

A Next.js 14 App Router demo for subscription SaaS apps, with Lemon Squeezy billing, GitHub OAuth through Auth.js v5, and Postgres on Neon via Drizzle ORM. A webhook endpoint at /api/webhook processes subscription_created and subscription_updated events. The README notes that Lemon Squeezy's own Customer Portal covers the same features.

- **+** Auth, billing and database already wired together in one TypeScript codebase
- **+** Includes a Setup webhook action that registers the webhook via the Lemon Squeezy SDK
- **+** Drizzle with Neon serverless Postgres works with Vercel Edge Functions
- **+** MIT license
- **−** Tied to Lemon Squeezy, Neon and GitHub OAuth; swapping any means rewriting code
- **−** Only handles subscription_created and subscription_updated webhook events
- **−** Local webhook testing needs a tunnel such as ngrok or LocalCan
- **−** Pinned to Next.js 14; no release is published

<sub>TypeScript · Needs Lemon Squeezy account, Neon Postgres, GitHub OAuth app, ngrok or similar tunnel for local webhooks · env example file · sign-in: Auth.js · [Repo](https://github.com/lmsqueezy/nextjs-billing) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/nextjs-billing/)</sub>

<a name="django-react-boilerplate"></a>
### #&#8288;202 [django-react-boilerplate](https://github.com/vintasoftware/django-react-boilerplate) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: popular (51) · Freshness: slowing (46) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.3k · MIT · May 2026</sub>

**Django REST and React TypeScript project template with Celery and Render deploy config.**

A Django project template, installed with `django-admin startproject --template`, that pairs a DRF backend with a React, TypeScript, Tailwind and Webpack frontend. It generates a TypeScript API client from the drf-spectacular OpenAPI schema and includes Celery, Sentry, Postgres, a GitHub Actions CI file and a Render blueprint. The README describes no AI features.

- **+** Typed frontend client generated from the DRF OpenAPI schema via openapi-ts
- **+** Docker Compose setup with make targets, plus a non-Docker path using SQLite or Postgres
- **+** Ships Celery, Sentry, django-csp, django-defender and WhiteNoise preconfigured
- **+** Includes render.yaml, a build script and a CI workflow file for deployment
- **−** No AI or LLM integration; it is a general Django and React starter
- **−** Media storage on S3 or similar is not supported
- **−** Celery worker is commented out in render.yaml because Render workers cost money
- **−** Schema and client must be regenerated manually after any view change unless pre-commit is enabled

<sub>Python · Needs PostgreSQL, Redis, Celery, Mailhog, Sentry, SendGrid, Render.com · [Repo](https://github.com/vintasoftware/django-react-boilerplate) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/django-react-boilerplate/)</sub>

<a name="extro"></a>
### #&#8288;203 [extro](https://github.com/turbostarter/extro) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: niche (12) · Freshness: active (86) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 413 · MIT · Aug 2026</sub>

**WXT and React browser extension starter with Supabase auth and AI.**

Bun-based WXT project for Chrome (MV3) and Firefox (MV2) with every entrypoint (popup, side panel, devtools, new tab, options, content) preconfigured, Supabase OAuth shared across pages, storage, messaging, i18n, OpenPanel analytics, shadcn/ui, Biome, unit tests and a publish workflow. Native AI integration is marked experimental. For teams shipping a React extension with accounts; billing is marked coming soon.

- **+** All extension entrypoints wired, including side panel and devtools
- **+** Auth session and storage shared between popup, content and options pages
- **+** CI publishing to Chrome Web Store and Firefox Add-ons
- **+** Plasmo variant maintained on a separate branch
- **−** AI integration is marked experimental and thinly documented in the README
- **−** Billing is listed as coming soon
- **−** Firefox builds target MV2 and load only in temporary mode
- **−** Requires Bun

<sub>TypeScript, Vercel AI SDK, browser built-in AI (experimental) · Needs Supabase project, OpenPanel (analytics, optional) · GitHub template · env example file · [Repo](https://github.com/turbostarter/extro) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/extro/)</sub>

<a name="electron-vite-react"></a>
### #&#8288;204 [electron-vite-react](https://github.com/electron-vite/electron-vite-react) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: popular (53) · Freshness: slowing (40) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Jun 2026</sub>

**Electron desktop app starter with Vite, React and TypeScript.**

A clone-and-run template for Electron desktop apps, built on the official Vite react-ts template. It adds main/preload source under electron/, Electron auto-update, TailwindCSS v4, Vitest unit tests and Playwright end-to-end tests, and packages with electron-builder. It contains no AI features, so any model integration has to be added.

- **+** Includes auto-update, Vitest, Playwright and TailwindCSS v4 preconfigured
- **+** Supports C/C++ native addons and Node.js APIs in the renderer via a Vite adapter
- **+** Ships debugger configuration and a layout that extends to multiple windows
- **+** MIT licensed, with packaging through electron-builder
- **−** No AI, auth, billing or database wiring; it is a bare desktop shell
- **−** Last tagged release was 2023-03-30, so versioned releases are not maintained
- **−** Requires Node.js 20.19+ or 22.12+ and pnpm
- **−** Renderer Node access relies on a polyfill preset; real Node integration needs manual security review

<sub>TypeScript · Needs Node.js >= 20.19.0 or >= 22.12.0, pnpm · GitHub template · [Repo](https://github.com/electron-vite/electron-vite-react) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/electron-vite-react/)</sub>

<a name="cmsaasstarter"></a>
### #&#8288;205 [cmsaasstarter](https://github.com/scosman/cmsaasstarter) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: popular (53) · Freshness: slowing (30) · Maintenance: weak (11) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · MIT · Mar 2026</sub>

**SvelteKit SaaS template with Supabase auth and Stripe subscriptions.**

A SvelteKit boilerplate for SaaS products covering a marketing site, blog, pricing page, user dashboard, Supabase auth and Stripe Checkout billing with a self-serve portal. Styling uses Tailwind and DaisyUI, data lives in Supabase Postgres, and the documented deployment target is Cloudflare Pages. It has no built-in AI features; it is a general SaaS base.

- **+** Auth, Stripe billing, pricing page, onboarding and settings are already wired together
- **+** Marketing, pricing and blog pages are pre-rendered; README reports 100/100 PageSpeed
- **+** Step-by-step setup docs from clone to Cloudflare deployment, plus a live demo
- **+** CI workflows for build, formatting, linting and spell checking are included
- **−** No AI functionality included; LLM features must be added yourself
- **−** Tied to Supabase for auth and database, and Stripe for payments
- **−** Manual setup of Supabase schema, auth callbacks and Stripe portal required
- **−** No Docker or compose files; self-hosting the backend means using Supabase

<sub>Svelte · Needs Supabase (Auth, Postgres), Stripe, Cloudflare Pages (suggested), Node.js / npm · GitHub template · env example file · sign-in: Supabase Auth · [Repo](https://github.com/scosman/cmsaasstarter) · [▶️ Demo ↗](https://saasstarter.work) · [📖 Docs ↗](https://github.com/CriticalMoments/CMSaasStarter#quick-start) · [🌐 Site ↗](https://saasstarter.work) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cmsaasstarter/)</sub>

<a name="ship"></a>
### #&#8288;206 [ship](https://github.com/paralect/ship) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: niche (14) · Freshness: recent (58) · Maintenance: weak (0) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 437 · MIT · Jun 2026</sub>

**Full-stack TypeScript SaaS monorepo scaffold with opt-in plugins.**

Ship is a CLI (npx @paralect/ship init) that scaffolds a Turborepo and pnpm monorepo with a TanStack Start web app and an optional Hono, oRPC and Drizzle API on PostgreSQL. Auth, file storage, email, AI chat and an admin panel are plugins copied into your codebase. A web-only shape uses server functions instead of a separate API.

- **+** End-to-end typed API via oRPC contract and generated client in the full-stack shape
- **+** Plugins are copied into the repo, so every line is editable
- **+** Auth covers email/password, verification, reset and Google OAuth via better-auth
- **+** Web-only shape available when no separate API is needed
- **−** AI chat is an opt-in plugin; the README names no providers or models
- **−** Billing or payments integration is not among the listed features
- **−** No tagged releases, so you cannot pin to a release version
- **−** Fixed stack (TanStack, Hono, Drizzle, Postgres) with no alternative frameworks

<sub>TypeScript · Needs PostgreSQL, S3-compatible storage (Garage locally, Wasabi/AWS), Resend, Google OAuth · [Repo](https://github.com/paralect/ship) · [📖 Docs ↗](https://ship.paralect.com/docs/introduction) · [🌐 Site ↗](https://ship.paralect.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/ship/)</sub>

<a name="tauri2-svelte5-shadcn"></a>
### #&#8288;207 [tauri2-svelte5-shadcn](https://github.com/alysonhower/tauri2-svelte5-shadcn) <sub>score [28](../README.md#-how-we-rank "Score 28/100. Adoption: niche (10) · Freshness: active (84) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 384 · MIT · Jul 2026</sub>

**Tauri 2 desktop app template with Svelte 5 and shadcn-svelte.**

A GitHub template for starting a Tauri 2 desktop app with a Svelte 5 frontend and shadcn-svelte components. It uses npm, with `npm run tauri dev` for development and `npm run tauri build` to produce an executable. It contains no AI features, so it is only a general desktop UI base.

- **+** Combines Tauri 2, Svelte 5 and shadcn-svelte in one ready template
- **+** Components added with `npx shadcn-svelte@next add <component>`
- **+** Commits package-lock.json and recommends `npm ci` for reproducible installs
- **+** Follows Semantic Versioning 2.0.0 under the MIT license
- **−** No AI, auth, billing or database code included
- **−** Requires local Node (via nvm) and Rust; Windows also needs MSVC
- **−** README covers setup and commands only, no project structure notes
- **−** Uses the shadcn-svelte `@next` CLI channel, not a stable release

<sub>TypeScript · Needs Node.js (nvm), Rust, npm, MSVC Desktop development with C++ (Windows) · GitHub template · [Repo](https://github.com/alysonhower/tauri2-svelte5-shadcn) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/tauri2-svelte5-shadcn/)</sub>

<a name="create-t3-turbo"></a>
### #&#8288;208 [create-t3-turbo](https://github.com/t3-oss/create-t3-turbo) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: popular (74) · Freshness: quiet (0) · Maintenance: weak (17) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 6.1k · MIT · Dec 2025</sub>

**Turborepo starter for T3 apps: Next.js or TanStack Start, plus Expo.**

create-t3-turbo is a pnpm and Turborepo monorepo template that splits a T3 app into apps and shared packages. It ships a Next.js 15 or TanStack Start web app and an Expo SDK 54 mobile app, all calling a tRPC v11 API, with better-auth for authentication and Drizzle on Supabase Postgres for data. Shared ESLint, Prettier, Tailwind and TypeScript configs and a shadcn-ui package are included.

- **+** End-to-end typesafe tRPC calls shared across Next.js, TanStack Start and Expo apps
- **+** better-auth wired in, with an OAuth proxy plugin for Expo and preview deployments
- **+** Shared tooling packages and a turbo generator for adding new packages
- **+** Web framework is selectable: delete the Next.js or TanStack Start folder
- **−** No AI features or model integration in the described contents
- **−** DB package is preconfigured for Supabase with an edge-bound Vercel Postgres driver
- **−** Auth schema must be generated with a separate CLI step before auth works
- **−** Expo needs a deployed Next.js backend in production; TanStack Start is a release candidate

<sub>TypeScript · Needs pnpm, Turborepo, Supabase Postgres, better-auth, Expo / EAS, Vercel (suggested deployment) · GitHub template · env example file · [Repo](https://github.com/t3-oss/create-t3-turbo) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/create-t3-turbo/)</sub>

<a name="saas-starter"></a>
### #&#8288;209 [saas-starter](https://github.com/nextjs/saas-starter) <sub>score [26](../README.md#-how-we-rank "Score 26/100. Adoption: widely used (87) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 16k · MIT · Dec 2025</sub>

**Next.js SaaS template with Stripe billing, email/password auth and team dashboard.**

A minimal Next.js starter with a landing page, a pricing page wired to Stripe Checkout, and a dashboard with user and team CRUD. Auth is email/password with JWTs in cookies, roles are Owner and Member, and data lives in Postgres through Drizzle. The README describes it as a learning resource and points to paid templates for fuller feature sets.

- **+** Stripe Checkout, Customer Portal and webhook handling already wired up
- **+** Small stack: Next.js, Postgres, Drizzle, shadcn/ui, with migration and seed scripts
- **+** Activity logging and Zod-validated Server Action middleware included
- **+** MIT licensed, with a live demo on Vercel
- **−** No AI features included despite the list's AI focus
- **−** Only email/password auth; no OAuth or social login mentioned
- **−** Only two roles (Owner, Member); RBAC is basic
- **−** Requires Stripe CLI and a Stripe account even for local setup

<sub>TypeScript · Needs Postgres, Stripe, Stripe CLI, pnpm · env example file · [Repo](https://github.com/nextjs/saas-starter) · [▶️ Demo ↗](https://next-saas-start.vercel.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/saas-starter/)</sub>

<a name="create-next-stack"></a>
### #&#8288;210 [create-next-stack](https://github.com/akd-io/create-next-stack) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: niche (21) · Freshness: quiet (25) · Maintenance: patchy (33) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 569 · MIT · Mar 2026</sub>

**CLI and website that scaffolds Next.js apps with a chosen set of libraries.**

Create Next Stack is a CLI and companion website that generates a new Next.js project with the libraries you select already wired together. Options include styling (Emotion, styled-components, Tailwind CSS, CSS Modules with or without Sass), component and form libraries, Prisma, Prettier, Husky, GitHub Actions, Plausible, and Vercel or Netlify setup. It supports the App Router (default) and the Pages Router.

- **+** Combines many libraries in one run, unlike Create Next App's single template
- **+** Supports App Router (default) and Pages Router via a --router flag
- **+** Choice of pnpm, yarn or npm, and five styling methods
- **+** Non-interactive flags make scaffolding scriptable
- **−** No auth, billing or AI features; it is a generic Next.js scaffolder
- **−** Fixed technology list; anything not in the table is not offered
- **−** Prisma is the only data-layer option; no other ORM or backend
- **−** No tagged release; versions are published only on npm

<sub>TypeScript · Needs Node.js, pnpm, yarn or npm · [Repo](https://github.com/akd-io/create-next-stack) · [🌐 Site ↗](https://www.create-next-stack.com/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/create-next-stack/)</sub>

<a name="mern-authentication"></a>
### #&#8288;211 [mern-authentication](https://github.com/flaviuse/mern-authentication) <sub>score [22](../README.md#-how-we-rank "Score 22/100. Adoption: niche (18) · Freshness: recent (56) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 505 · MIT · May 2026</sub>

**MERN authentication boilerplate with email verification and server-side sessions.**

A TypeScript MERN starter that implements email-verified registration, login, resend and reset flows, and forgot-password using Passport local and server-side sessions. The React/Redux frontend (Create React App) and Express backend use MongoDB, with Docker Compose files for dev (hot reload) and prod (Nginx serves the static frontend). Verification emails are sent through SendGrid.

- **+** Token-based email verification with resend, reset and forgot-password flows included
- **+** Separate compose files for dev with hot reload and prod with Nginx
- **+** Server-side sessions via Passport local, not client-held JWTs
- **+** Full stack wired together: React/Redux, Express, MongoDB, TypeScript
- **−** App cannot run without a SendGrid API key
- **−** Validation links are sent over http; https requires editing server/routes/auth.js
- **−** Frontend uses Create React App, which is no longer actively maintained
- **−** No AI features; README says to audit the code before use

<sub>TypeScript · Needs MongoDB, SendGrid, Docker Compose · GitHub template · [Repo](https://github.com/flaviuse/mern-authentication) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/mern-authentication/)</sub>

<a name="next-supabase-stripe-starter"></a>
### #&#8288;212 [next-supabase-stripe-starter](https://github.com/kolbysisk/next-supabase-stripe-starter) <sub>score [21](../README.md#-how-we-rank "Score 21/100. Adoption: niche (30) · Freshness: slowing (39) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 825 · MIT · Apr 2026</sub>

**Next.js SaaS starter with Supabase auth and Stripe subscriptions.**

A Next.js 15 template that wires Supabase (Postgres and auth) to Stripe Checkout, subscriptions and the customer portal. Stripe webhooks sync products and subscriptions into Supabase, and a Stripe fixture file defines the pricing. It also includes React Email with Resend, Tailwind and shadcn/ui. It has no AI features built in.

- **+** Stripe webhook handler syncs products and subscriptions into Supabase automatically
- **+** Pricing defined in stripe-fixtures.json, with Zod-typed product metadata
- **+** Supabase migrations manage the schema from the CLI
- **+** Live demo available and a step-by-step setup guide
- **−** No AI functionality included despite the list's theme
- **−** Setup is long: Supabase, Stripe, Resend, Vercel, CLI migrations and fixtures
- **−** Deploy flow is built around Vercel; no Docker or compose files
- **−** No tagged releases; commands mix bun and npm

<sub>TypeScript · Needs Supabase, Stripe, Resend, Vercel, Stripe CLI · GitHub template · env example file · sign-in: Supabase Auth · [Repo](https://github.com/kolbysisk/next-supabase-stripe-starter) · [▶️ Demo ↗](https://next-supabase-stripe-starter-demo-mnqz.vercel.app) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-supabase-stripe-starter/)</sub>

<a name="admin-one-vue-tailwind"></a>
### #&#8288;213 [admin-one-vue-tailwind](https://github.com/justboil/admin-one-vue-tailwind) <sub>score [20](../README.md#-how-we-rank "Score 20/100. Adoption: popular (54) · Freshness: quiet (12) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.5k · MIT · Nov 2025</sub>

**Vue 3 and Tailwind 4 admin dashboard template with dark mode.**

Admin One is a front-end admin dashboard template built with Vue 3 (Composition API, script setup), Tailwind CSS 4, Pinia and Vue Router, using Vite for dev and build. It ships reusable components, responsive layouts and dark mode, with guides for Nuxt 3 and Laravel 12 (Inertia) integration. It includes no AI features and no backend, auth or billing.

- **+** MIT licensed, with a live demo and customization docs
- **+** Optional Nuxt 3 and Laravel 12 Inertia integration guides
- **+** Dark mode and responsive layouts for mobile, 1024px and desktop
- **+** Production CSS is about 38kb per the README
- **−** Front-end only: no auth, billing or database included
- **−** No AI functionality; it is a generic admin UI
- **−** Free edition has community support only, limited to bug reports and feature requests
- **−** A paid premium version exists as a separate product

<sub>Vue · Needs Node.js, npm · GitHub template · [Repo](https://github.com/justboil/admin-one-vue-tailwind) · [▶️ Demo ↗](https://justboil.github.io/admin-one-vue-tailwind/) · [📖 Docs ↗](https://justboil.github.io/docs/) · [🌐 Site ↗](https://justboil.me/tailwind-admin-templates/free-vue-dashboard/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/admin-one-vue-tailwind/)</sub>

<a name="sidebase"></a>
### #&#8288;214 [sidebase](https://github.com/sidebase/sidebase) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: known (32) · Freshness: slowing (32) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 850 · MIT · Mar 2026</sub>

**Nuxt fullstack TypeScript starter with Prisma, tests and CI.**

sidebase is a CLI (`npm create sidebase@latest`) that bootstraps a Nuxt project where frontend and backend share one TypeScript codebase. It includes a Prisma database layer, example tests for backend and components, test coverage, GitHub Actions CI and a Dockerfile. The README does not mention any AI features, so it is a general fullstack starter.

- **+** Scaffolds backend tests, component tests and coverage, which many Nuxt starters leave out
- **+** Prisma validates data at runtime before it reaches the database
- **+** Ships GitHub Actions CI and a Dockerfile; local development does not need Docker
- **+** Can switch between common SQL databases; can also build client-only apps
- **−** No AI or model integration described; it is a plain Nuxt starter
- **−** Tied to Nuxt and Prisma; no other framework or ORM options
- **−** No tagged releases on the repository

<sub>TypeScript · Needs Node.js, Prisma, SQL database · GitHub template · Docker · ⚠️ .env file committed · [Repo](https://github.com/sidebase/sidebase) · [📖 Docs ↗](https://sidebase.io/sidebase/welcome/) · [🌐 Site ↗](https://sidebase.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/sidebase/)</sub>

<a name="better-auth-starter"></a>
### #&#8288;215 [better-auth-starter](https://github.com/zexahq/better-auth-starter) <sub>score [19](../README.md#-how-we-rank "Score 19/100. Adoption: niche (9) · Freshness: recent (55) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 377 · MIT · May 2026</sub>

**Next.js starter with Better Auth, admin dashboard and user management.**

Next.js 16 App Router boilerplate using Better Auth for email/password login with email verification, sessions and role-based access (admin, user). It includes an admin dashboard for listing, editing, banning and deleting users and revoking sessions. Data lives in PostgreSQL via Drizzle ORM, and verification emails go through Resend. The README describes no AI features.

- **+** Admin UI covers ban with expiry, role assignment, session revocation and user deletion
- **+** Typed stack: Drizzle migrations, Zod and React Hook Form validation, Radix UI components
- **+** Email verification wired through Resend out of the box
- **+** Plain pnpm scripts for migrations, push and Drizzle Studio
- **−** No AI functionality described; only auth and admin scaffolding
- **−** Only email/password sign-in listed; no OAuth or social providers mentioned
- **−** No billing or payments included
- **−** No Dockerfile or compose file; needs external PostgreSQL and Resend account

<sub>TypeScript · Needs PostgreSQL, Resend, Node.js 18+, pnpm · GitHub template · env example file · sign-in: Better Auth · [Repo](https://github.com/zexahq/better-auth-starter) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/better-auth-starter/)</sub>

<a name="convex-saas"></a>
### #&#8288;216 [convex-saas](https://github.com/convex/convex-saas) <sub>score [17](../README.md#-how-we-rank "Score 17/100. Adoption: niche (10) · Freshness: slowing (45) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 381 · MIT · May 2026</sub>

**Convex and Vite SaaS template with Stripe subscriptions and email auth.**

A TypeScript SaaS starter built on a Convex backend, a Vite React frontend, TanStack Router, Tailwind and shadcn components. It wires in Stripe subscription plans and customer portal, email-code and social login, Resend with React Email, profile picture uploads and i18n. Includes landing, onboarding, dashboard and admin pages. It is a port of the Remix SaaS template.

- **+** Stripe subscriptions and customer portal already wired in
- **+** Convex supplies reactive typesafe backend, auth and file storage in one service
- **+** Ships landing, onboarding, dashboard and admin pages plus light/dark theming
- **+** MIT licensed, with a live demo and a docs folder
- **−** README lists no built-in AI features; it is a general SaaS boilerplate
- **−** Tied to Convex as the backend, so not portable to other databases
- **−** Billing and email need Stripe and Resend accounts
- **−** No tagged releases; changes land on the main branch only

<sub>TypeScript · Needs Convex, Stripe, Resend · GitHub template · sign-in: Auth.js · [Repo](https://github.com/convex/convex-saas) · [▶️ Demo ↗](https://convex-saas.netlify.app) · [📖 Docs ↗](https://github.com/get-convex/convex-saas/tree/main/docs) · [🌐 Site ↗](https://labs.convex.dev/convex-saas) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/convex-saas/)</sub>

<a name="cool-admin-vue"></a>
### #&#8288;217 [cool-admin-vue](https://github.com/cool-team-official/cool-admin-vue) <sub>score [16](../README.md#-how-we-rank "Score 16/100. Adoption: popular (54) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.4k · custom license · Dec 2025</sub>

**Vue 3 and TypeScript admin panel frontend with CRUD generation and plugins.**

Frontend for the cool-admin permission-management system, built with Vue 3, TypeScript and Vite. It pairs with the separate cool-admin-midway backend and targets fast CRUD page development, modular code and installable plugins such as payment, SMS and email. The README also lists AI-assisted code generation from a fine-tuned model and a drag-and-drop flow editor, but gives no setup detail for them.

- **+** Modular structure with a plugin system for payment, SMS and email extensions
- **+** Public demo available with login credentials provided
- **+** Standard Vue 3, TypeScript and Vite stack; pnpm i then pnpm dev
- **+** Backend repo is mirrored on Gitee and GitCode as well as GitHub
- **−** Needs the separate cool-admin-midway backend to be useful
- **−** README and docs are mostly in Chinese
- **−** Last tagged release is from 2021, though commits continue
- **−** AI code generation and flow editor are listed without setup or model details

<sub>Vue · Needs cool-admin-midway backend, Node.js, pnpm · Docker · ⚠️ .env file committed · [Repo](https://github.com/cool-team-official/cool-admin-vue) · [▶️ Demo ↗](https://show.cool-admin.com) · [📖 Docs ↗](https://cool-js.com) · [🌐 Site ↗](https://cool-js.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/cool-admin-vue/)</sub>

<a name="sizzle-starter"></a>
### #&#8288;218 [sizzle_starter](https://github.com/hawkkiller/sizzle_starter) <sub>score [15](../README.md#-how-we-rank "Score 15/100. Adoption: niche (15) · Freshness: quiet (24) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 460 · Apache-2.0 · Apr 2026</sub>

**Layered Flutter app template with logging, error reporting, analytics and database.**

Sizzle Starter is a Flutter project template with a layered architecture and managed dependencies. It bundles packages for logging, error reporting, analytics and a database. The README is brief and points to a separate documentation site for details. It contains no AI features.

- **+** Layered architecture prescribed up front for Flutter projects
- **+** Ships packages for logging, error reporting, analytics and database
- **+** Apache-2.0 license, with commits as recent as April 2026
- **−** No AI or model integration in the README
- **−** Last tagged release was January 2025
- **−** Flutter and Dart only, no web backend included

<sub>Dart · Needs Flutter · GitHub template · [Repo](https://github.com/hawkkiller/sizzle_starter) · [📖 Docs ↗](https://sizzle.lazebny.io) · [🌐 Site ↗](https://sizzle.lazebny.io) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/sizzle-starter/)</sub>

<a name="chadnext"></a>
### #&#8288;219 [chadnext](https://github.com/moinulmoin/chadnext) <sub>score [12](../README.md#-how-we-rank "Score 12/100. Adoption: known (40) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.3k · MIT · Dec 2025</sub>

**Next.js starter template with auth, Prisma database and UI components.**

ChadNext is a Next.js starter template with simple authentication, a Prisma-backed database and a prebuilt UI library. Setup is clone, pnpm install, fill in .env, run `pnpm prisma db push`, then `pnpm dev`. A Vercel deploy button is included. The README does not mention any AI features.

- **+** Vercel deploy button with the required env vars listed
- **+** Env vars indicate GitHub auth, Resend email and UploadThing uploads are wired in
- **+** MIT licensed TypeScript codebase
- **+** Short setup: five steps from clone to dev server
- **−** README describes no AI features or model integrations
- **−** Last release is 2024-11-23
- **−** Needs several external accounts and keys before it runs
- **−** README gives no docs, demo or database engine details

<sub>TypeScript · Needs Prisma, GitHub OAuth, Resend, UploadThing, Vercel, pnpm · GitHub template · env example file · [Repo](https://github.com/moinulmoin/chadnext) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/chadnext/)</sub>

<a name="turborepo-shadcn-ui"></a>
### #&#8288;220 [turborepo-shadcn-ui](https://github.com/dan5py/turborepo-shadcn-ui) <sub>score [12](../README.md#-how-we-rank "Score 12/100. Adoption: niche (26) · Freshness: quiet (13) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 660 · MIT · Dec 2025</sub>

**Turborepo monorepo starter with a shared shadcn/ui package and a Next.js app.**

A pnpm-based Turborepo with a Next.js app (`docs`) and a shared `@repo/ui` React package preconfigured with shadcn/ui. A `pnpm ui add <component-name>` script wraps the shadcn CLI so components land in the shared package. It also ships shared ESLint and TypeScript config packages, plus Prettier. It contains no AI features.

- **+** Shared `@repo/ui` package with a `pnpm ui add` script that mirrors the shadcn CLI
- **+** Shared ESLint and TypeScript config packages, all code in TypeScript
- **+** `turbo gen workspace` adds a new app, with an option to copy an existing one
- **+** A bun variant is available on a separate branch
- **−** No auth, billing, database or AI integration; only a UI monorepo scaffold
- **−** Ships a single Next.js app named `docs`, with a stub component library
- **−** Main branch assumes pnpm; bun requires switching branches
- **−** Remote caching requires a Vercel account

<sub>CSS · Needs pnpm, Node.js, Vercel account (optional, remote caching) · [Repo](https://github.com/dan5py/turborepo-shadcn-ui) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/turborepo-shadcn-ui/)</sub>

<a name="better-saas"></a>
### #&#8288;221 [better-saas](https://github.com/justnode/better-saas) <sub>score [11](../README.md#-how-we-rank "Score 11/100. Adoption: niche (5) · Freshness: slowing (32) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 319 · MIT · Apr 2026</sub>

**Next.js SaaS starter with authentication and Stripe billing.**

Better SaaS uses Next.js 15 and Better Auth for email/password and GitHub or Google sign-in, with PostgreSQL accessed through Drizzle ORM. It includes Stripe subscriptions, a billing dashboard, and configurable credits for API usage and storage.

- **+** Role-based route protection and an admin dashboard for managing users.
- **+** Upload, preview, and manage files backed by AWS S3 or Cloudflare R2.
- **+** Jest database integration tests and multi-browser Playwright end-to-end tests.
- **−** Billing requires a Stripe account and configured price IDs.
- **−** File storage requires AWS S3 or Cloudflare R2.
- **−** Ships with only English and Simplified Chinese translations.

<sub>MDX · Needs Node.js 18+, pnpm, PostgreSQL, Stripe (payments), AWS S3 or Cloudflare R2 (file storage), GitHub and Google OAuth credentials (social login) · env example file · sign-in: Better Auth · [Repo](https://github.com/justnode/better-saas) · [📖 Docs ↗](https://www.better-saas.org/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/better-saas/)</sub>

<a name="shadboard"></a>
### #&#8288;222 [shadboard](https://github.com/qualiora/shadboard) <sub>score [9](../README.md#-how-we-rank "Score 9/100. Adoption: niche (28) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 754 · MIT · Dec 2025</sub>

**Next.js 15 and shadcn/ui admin dashboard template with auth and prebuilt apps.**

Shadboard is an admin dashboard template built on Next.js 15, React 19, Tailwind CSS 4 and shadcn/ui. It ships NextAuth.js authentication, i18n, a theme customizer, and prebuilt pages such as email, chat, calendar, kanban, pricing and account settings. The README describes no AI features; it is a general UI starter.

- **+** Current stack: Next.js 15, React 19, Tailwind CSS 4, shadcn/ui
- **+** Includes sign-in, register, forgot-password and verify-email pages with NextAuth.js
- **+** Prebuilt email, chat, calendar and kanban apps plus billing and settings pages
- **+** Built-in i18n and a theme customizer for colors, radii and modes
- **−** No AI or model integration; the chat page is a UI app, not an LLM client
- **−** No Docker or compose files in the repo
- **−** Last release is June 2025, so versions may lag current Next.js
- **−** Billing and payment are UI pages; no payment provider integration is described

<sub>TypeScript · [Repo](https://github.com/qualiora/shadboard) · [▶️ Demo ↗](https://shadboard.vercel.app/) · [📖 Docs ↗](https://shadboard.vercel.app/docs) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/shadboard/)</sub>

<a name="qingwave-weave"></a>
### #&#8288;223 [qingwave/weave](https://github.com/qingwave/weave) <sub>score [9](../README.md#-how-we-rank "Score 9/100. Adoption: niche (23) · Freshness: quiet (7) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 602 · Apache-2.0 · Jan 2026</sub>

**Go and Vue3 full-stack starter with JWT auth, RBAC and container management.**

Weave is a Go (gin, gorm) backend paired with a Vue3 and element-plus frontend. It ships JWT and OAuth login, RBAC, Redis caching, rate limiting, Swagger docs, Prometheus metrics, a web shell, a code editor and Docker or Kubernetes application management. The README describes no AI features; it is a general application starter.

- **+** Backend includes JWT, OAuth, RBAC, rate limiting, Redis cache and Swagger out of the box
- **+** Prometheus metrics, pprof and graceful shutdown are built into the server
- **+** Frontend has web shell, codemirror editor and Markdown editor already wired up
- **+** Mock UI Docker image runs the frontend without a server or database
- **−** No AI or LLM functionality; it is a generic app starter
- **−** No billing or payments; only auth, storage and management features are listed
- **−** Non-admin users cannot call APIs until RBAC policies are configured manually
- **−** Dark theme and mobile UI are unchecked TODOs; no tagged releases

<sub>Go · Needs PostgreSQL, Redis, Go 1.18+, Node.js, Docker · Docker · [Repo](https://github.com/qingwave/weave) · [▶️ Demo ↗](https://qingwave.github.io/weave/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/qingwave-weave/)</sub>

<a name="next-ai-starter"></a>
### #&#8288;224 [next-ai-starter](https://github.com/kleneway/next-ai-starter) <sub>score [9](../README.md#-how-we-rank "Score 9/100. Adoption: niche (19) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 510 · MIT · Oct 2025</sub>

**Next.js 14, tRPC and Prisma starter with LLM SDKs and agent checklists.**

A Next.js 14 App Router template with tRPC, Prisma on Supabase Postgres, NextAuth, Resend email, S3 uploads and Inngest background jobs, plus SDK wiring for OpenAI, Anthropic, Perplexity and Groq. Its distinctive part is agent-helpers/ (a task checklist, scratchpad and logs) and Cursor slash commands that drive AI coding tools through the backlog; there is no billing. For solo builders working through an AI coding assistant.

- **+** Auth, database, email, uploads and background jobs wired
- **+** agent-helpers workflow and Cursor commands are ready for AI-assisted development
- **+** Database is swappable through DATABASE_URL; no Supabase client lock-in
- **−** Next.js 14 and dated model names (Sonnet 3.5, GPT-4); upgrade before use
- **−** No billing or usage metering
- **−** Author accepts no feature PRs; last commit 2025-10
- **−** No tests or Docker

<sub>TypeScript, openai, anthropic, perplexity, groq · Needs postgres, resend, aws-s3, inngest, model-api-keys · GitHub template · env example file · sign-in: Auth.js · [Repo](https://github.com/kleneway/next-ai-starter) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/next-ai-starter/)</sub>

<a name="supabase-nextjs-template"></a>
### #&#8288;225 [supabase-nextjs-template](https://github.com/razikus/supabase-nextjs-template) <sub>score [5](../README.md#-how-we-rank "Score 5/100. Adoption: niche (5) · Freshness: quiet (13) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 317 · Apache-2.0 · Dec 2025</sub>

**Next.js SaaS starter with Supabase auth and storage.**

This TypeScript starter uses Next.js 15, React 19, and Supabase for email login, MFA, user profiles, and file storage. It includes a real-time task demo backed by PostgreSQL and a React Native app that shares the same Supabase backend.

- **+** Includes email verification, password reset, and MFA.
- **+** Demonstrates PostgreSQL row-level security and secure file sharing.
- **+** The React Native app reuses the web app's Supabase backend.
- **−** Paddle billing, multiple organizations, and role-based access control require the paid template.
- **−** The documented local setup requires linking a Supabase project and applying migrations.

<sub>TypeScript · Needs Supabase · [Repo](https://github.com/razikus/supabase-nextjs-template) · [▶️ Demo ↗](https://basicsass.razikus.com) · [📖 Docs ↗](https://github.com/razikus/supabase-nextjs-template/blob/dbd4cb89979a76ebebe69659c57fb7dda520fc19/README_MOBILE.md) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/supabase-nextjs-template/)</sub>

<a name="unfoldadmin-turbo"></a>
### #&#8288;226 [unfoldadmin/turbo](https://github.com/unfoldadmin/turbo) <sub>score [4](../README.md#-how-we-rank "Score 4/100. Adoption: niche (13) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 417 · MIT · Dec 2025</sub>

**Django REST and Next.js monorepo starter with JWT auth and typed API client.**

A monorepo template pairing a Django REST backend with a Next.js frontend. It includes JWT login via simplejwt and next-auth, a registration form, profile editing, the Unfold admin theme, and a TypeScript API client generated from the backend's OpenAPI schema. It is a general web boilerplate with no AI features built in.

- **+** TypeScript types and API client generated from the drf-spectacular OpenAPI schema
- **+** Supports multiple Next.js microsites sharing ui and types packages
- **+** Backend pytest suite preconfigured with pytest-django and factory_boy
- **+** Ships VS Code devcontainers and a compose file that starts both services
- **−** No AI or model integration despite the list's focus
- **−** No billing or payments; auth is limited to credentials login
- **−** New accounts are inactive until a superuser activates them in admin
- **−** No client-side request examples; tests cover only the backend

<sub>TypeScript · Needs Docker Compose, Django, Django REST framework, Next.js, next-auth, uv, pnpm, Tailwind CSS · [Repo](https://github.com/unfoldadmin/turbo) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/unfoldadmin-turbo/)</sub>

<a name="titan"></a>
### #&#8288;227 [titan](https://github.com/rudrodip/titan) <sub>score [1](../README.md#-how-we-rank "Score 1/100. Adoption: niche (4) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 308 · MIT · Dec 2025</sub>

**Next.js starter with social login and Postgres.**

Titan is a TypeScript template that pairs Next.js 15-canary with Better Auth for Google, GitHub, and Discord sign-in. It uses Drizzle ORM with Neon Postgres by default and includes Next.js API routes, server actions, and middleware.

- **+** Better Auth integrates Google, GitHub, and Discord sign-in.
- **+** Bun scripts generate the Drizzle schema and apply database migrations.
- **−** Node.js middleware requires Next.js 15-canary.
- **−** Local Postgres setup requires adding the pg driver and editing the database client.

<sub>TypeScript · Needs Bun, PostgreSQL · GitHub template · env example file · sign-in: Better Auth · [Repo](https://github.com/rudrodip/titan) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/titan/)</sub>

<a name="multi-tenant-starter-template"></a>
### #&#8288;228 [multi-tenant-starter-template](https://github.com/hexclave/multi-tenant-starter-template) <sub>score [1](../README.md#-how-we-rank "Score 1/100. Adoption: niche (2) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 296 · MIT · Dec 2025</sub>

**Next.js starter for apps with team accounts.**

This TypeScript starter uses the Next.js 14 App Router to provide a landing page, dashboard, and account settings. Stack Auth handles sign-in and team membership, and users can switch between teams from the dashboard.

- **+** Includes a dashboard with a team switcher and account settings.
- **+** Uses Tailwind and shadcn/ui with dark mode.
- **−** You supply the application backend and database.
- **−** Setup requires manually enabling client team creation in Stack Auth.

<sub>TypeScript · Needs Stack Auth, Application backend, Application database · env example file · sign-in: Stack Auth · [Repo](https://github.com/hexclave/multi-tenant-starter-template) · [▶️ Demo ↗](https://stack-template.vercel.app/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/multi-tenant-starter-template/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-vibe-coding/issues/new/choose).</sub>
