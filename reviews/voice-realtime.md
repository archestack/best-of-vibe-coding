# 🎙️ Voice and realtime reviews · Best of Vibe Coding

Voice agents, realtime speech-to-speech apps and their web, phone and native clients. Back to the [leaderboard](../README.md#%EF%B8%8F-voice-and-realtime).

<sub>🌐 Also on the web: [Voice and realtime on archestack.com](https://archestack.com/best-of-vibe-coding/voice-realtime/), each project on its own page.</sub>

<a name="livekit"></a>
### 🥇 [livekit](https://github.com/livekit/livekit) <sub>score [87](../README.md#-how-we-rank "Score 87/100. Adoption: widely used (96) · Momentum: surging (100) · Freshness: active (100) · Maintenance: healthy (86) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 23k · Apache-2.0 · Dec 2026</sub>

**WebRTC SFU server for realtime audio, video and AI agent rooms.**

LiveKit server is a distributed WebRTC SFU written in Go on Pion. People, devices and AI agents join the same room as participants, with JWT access tokens, simulcast, SVC codecs (VP9, AV1), end-to-end encryption and SIP telephony. Agent logic lives in the separate LiveKit Agents SDK (Python, Node.js), not in this repository.

- **+** Single Go binary; also ships Docker images and Helm charts
- **+** Client SDKs for web, mobile, desktop, embedded and server languages
- **+** Distributed and multi-region deployment, with UDP, TCP and TURN connectivity
- **+** Dev mode (livekit-server --dev) starts with a placeholder API key pair
- **−** Server only: voice agents need the separate Agents SDK and model plugins
- **−** Egress, ingress and SIP are separate repositories to deploy
- **−** Self-hosting has no LiveKit Inference; you wire up provider plugins and keys yourself
- **−** Production setup (TURN, multi-region, scaling) needs networking knowledge

<sub>Go · Docker · [Repo](https://github.com/livekit/livekit) · [▶️ Demo ↗](https://meet.livekit.io) · [📖 Docs ↗](https://docs.livekit.io) · [🌐 Site ↗](https://livekit.com) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/livekit/)</sub>

<a name="openai-realtime-agents"></a>
### 🥈 [openai-realtime-agents](https://github.com/openai/openai-realtime-agents) <sub>score [78](../README.md#-how-we-rank "Score 78/100. Adoption: widely used (86) · Momentum: surging (89) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 7.1k · MIT · Dec 2026</sub>

**Next.js demo of multi-agent voice flows on the OpenAI Realtime API.**

Next.js app that talks to the OpenAI Realtime API over WebRTC via the OpenAI Agents SDK, with an ephemeral-token route and a transcript plus event-log UI. Ships two patterns to copy: chat-supervisor (a realtime agent defers tool calls to gpt-4.1) and sequential handoffs between specialist agents, plus output guardrails. For teams prototyping OpenAI voice agents; no auth, DB or tests.

- **+** Chat-supervisor and handoff patterns with a worked customer-service flow
- **+** WebRTC transport with ephemeral tokens; the API key stays server-side
- **+** Transcript and raw client/server event log for debugging sessions
- **+** Output guardrail check on every assistant message
- **−** OpenAI only; no provider abstraction
- **−** No auth, database, tests or Docker
- **−** Demo scope; maintainers decline PRs beyond the core patterns
- **−** Last commit 2026-01

<sub>TypeScript, OpenAI Realtime API, OpenAI Agents SDK (JS) · Needs OpenAI API key · env example file · [Repo](https://github.com/openai/openai-realtime-agents) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openai-realtime-agents/)</sub>

<a name="openai-fm"></a>
### 🥉 [openai-fm](https://github.com/openai/openai-fm) <sub>score [76](../README.md#-how-we-rank "Score 76/100. Adoption: popular (74) · Momentum: surging (83) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.9k · MIT · Dec 2026</sub>

**Next.js demo app for trying OpenAI text-to-speech models.**

OpenAI.fm is the source for the openai.fm demo, a web interface for generating speech through the OpenAI Speech API. It is a Next.js app that needs an OpenAI API key; an optional Postgres database enables a sharing feature. It is a demo reference rather than a general-purpose starter.

- **+** Official OpenAI reference for calling the Speech API from Next.js
- **+** Runs with only an API key; no database needed for core use
- **+** MIT license
- **+** Live hosted demo at openai.fm
- **−** Tied to the OpenAI API; no other TTS providers
- **−** No Dockerfile or compose file in the README
- **−** Sharing feature requires a hosted Postgres database
- **−** Maintainers say they may not review all issues or PRs

<sub>TypeScript, OpenAI text-to-speech models · Needs OpenAI API, Postgres (optional, sharing only) · env example file · [Repo](https://github.com/openai/openai-fm) · [▶️ Demo ↗](https://openai.fm) · [📖 Docs ↗](https://platform.openai.com/docs/guides/text-to-speech) · [🌐 Site ↗](https://openai.fm) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openai-fm/)</sub>

<a name="pipecat-examples"></a>
### #&#8288;4 [pipecat-examples](https://github.com/pipecat-ai/pipecat-examples) <sub>score [69](../README.md#-how-we-rank "Score 69/100. Adoption: known (32) · Momentum: rising (78) · Freshness: active (100) · Maintenance: fair (67) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 457 · BSD-2-Clause · Dec 2026</sub>

**Intermediate and advanced example bots built on the Pipecat voice framework.**

Python example apps for Pipecat, an open-source framework for voice and multimodal AI. They cover phone bots (Twilio, Telnyx, Plivo, Exotel, Genesys, Daily PSTN/SIP), web and mobile clients, WebRTC and WebSocket transports, plus deployment and tracing samples. Learning-level examples live in the main Pipecat repo.

- **+** Telephony coverage across Twilio, Telnyx, Plivo, Exotel, Genesys and Daily PSTN/SIP
- **+** simple-chatbot has clients for React, JavaScript, Swift, Kotlin and React Native
- **+** Deployment samples for Pipecat Cloud, Fly.io, Modal and Cerebrium
- **+** OpenTelemetry examples using Langfuse, LangSmith and Jaeger
- **−** Separate example directories, not a single app to fork
- **−** Needs third-party API keys such as OpenAI, Deepgram and Cartesia
- **−** Tied to the Pipecat framework; examples do not carry over to other stacks
- **−** No tagged releases to pin examples against

<sub>TypeScript, OpenAI, Gemini Live, Deepgram, Cartesia · Needs Python 3.11+, OpenAI, Deepgram, Cartesia, Twilio, Daily · Docker · [Repo](https://github.com/pipecat-ai/pipecat-examples) · [📖 Docs ↗](https://docs.pipecat.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/pipecat-examples/)</sub>

<a name="agent-starter-react"></a>
### #&#8288;5 [agent-starter-react](https://github.com/livekit-examples/agent-starter-react) <sub>score [60](../README.md#-how-we-rank "Score 60/100. Adoption: popular (53) · Momentum: rising (67) · Freshness: active (100) · Maintenance: patchy (42) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 980 · MIT · Dec 2026</sub>

**Next.js voice assistant frontend for LiveKit Agents.**

Next.js app on LiveKit Agents UI components and the LiveKit JS SDK: welcome and session views, chat transcript, media tiles, camera, screen share, avatar rendering and five audio visualizer styles. A route at app/api/token issues LiveKit tokens from your project credentials. Frontend only; pair it with a LiveKit agent such as agent-starter-python or agent-starter-node.

- **+** Transcript, media tiles, avatar video and visualizers already composed
- **+** Agents UI components are installed into components/ and editable in place
- **+** Token route included; development token server also supported
- **+** Matching Android, Swift, Flutter and React Native starters exist
- **−** Needs a separate LiveKit agent and a LiveKit Cloud or self-hosted server
- **−** Token route has no authentication; add one before production
- **−** No tests or Docker

<sub>TypeScript · Needs LiveKit Cloud or self-hosted LiveKit server, a LiveKit agent · GitHub template · env example file · [Repo](https://github.com/livekit-examples/agent-starter-react) · [📖 Docs ↗](https://docs.livekit.io/agents) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-starter-react/)</sub>

<a name="openai-realtime-solar-system"></a>
### #&#8288;6 [openai-realtime-solar-system](https://github.com/openai/openai-realtime-solar-system) <sub>score [58](../README.md#-how-we-rank "Score 58/100. Adoption: known (37) · Momentum: rising (61) · Freshness: active (100) · Maintenance: fair (54) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 526 · MIT · Dec 2026</sub>

**Next.js demo: talk to a 3D solar system via OpenAI Realtime.**

A Next.js app that connects the browser to the OpenAI Realtime API over WebRTC and lets you control a Spline 3D solar system by voice. The model calls functions to focus planets, show moons, draw bar or pie charts, fetch the ISS position and switch to an orbit view. Tools, instructions and voice are defined in lib/config.ts, and the scene URL in components/scene.tsx.

- **+** Working example of Realtime API function calls driving UI and Spline animations
- **+** Small codebase: tools and prompt in lib/config.ts, scene hooks in components/scene.tsx
- **+** MIT license, runs with npm install and an OPENAI_API_KEY
- **+** Planets also respond to clicks and keyboard shortcuts, not only voice
- **−** Requires an OpenAI API key; no other model providers supported
- **−** Demo, not a template: no auth, persistence or deployment config
- **−** Echo or background noise can interrupt the model, per the README
- **−** Custom scenes need Spline event setup; first scene load is heavy

<sub>TypeScript, OpenAI Realtime · Needs OpenAI Realtime API, Spline · env example file · [Repo](https://github.com/openai/openai-realtime-solar-system) · [📖 Docs ↗](https://platform.openai.com/docs/guides/realtime) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openai-realtime-solar-system/)</sub>

<a name="jarvis"></a>
### #&#8288;7 [ethanplusai/jarvis](https://github.com/ethanplusai/jarvis) <sub>score [57](../README.md#-how-we-rank "Score 57/100. Adoption: popular (58) · Momentum: surging (94) · Freshness: active (94) · Maintenance: weak (0) · Agent-ready: minimal (40) (each out of 100, weighted). Click for how we rank.") · ⭐ 1.1k · custom license · Sep 2026</sub>

**Voice interface that brainstorms specs and drives Claude Code sessions on macOS.**

JARVIS is a voice front end for Claude Code on macOS. A long-lived `claude -p` process on your own subscription brainstorms a design with you, writes it to a spec file in the project, then starts Claude Code runs that plan, review and execute it. It also watches every Claude Code session on the machine and says aloud which ones are waiting on you. Runs are logged in SQLite and shown on a local dashboard.

- **+** Runs on the Claude subscription login; strips ANTHROPIC_* env vars so no API key is billed
- **+** Watches all local Claude Code sessions and can answer a Terminal permission prompt
- **+** Every run is recorded in SQLite with prompt, status, tokens and events; six-tab dashboard
- **+** Extra tools via any MCP server in connections.json; other MCP configs are ignored
- **−** macOS only; terminal control, screenshots and notifications depend on AppleScript
- **−** Requires Chrome for Web Speech API; no server-side transcription fallback
- **−** Fish Audio API key is required; without it replies appear only as text
- **−** Spawned runs use --dangerously-skip-permissions by default, with full privileges on your machine

<sub>Python, Claude (Sonnet by default, via Claude Code) · Needs Claude Code CLI 2.1.224+ (logged in), Fish Audio API key, Google Chrome, Python 3.11+, Node.js 18+, Playwright Chromium, OpenSSL (self-signed certs) · env example file · [Repo](https://github.com/ethanplusai/jarvis) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/jarvis/)</sub>

<a name="voice-ui-kit"></a>
### #&#8288;8 [voice-ui-kit](https://github.com/pipecat-ai/voice-ui-kit) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: niche (29) · Momentum: flat (22) · Freshness: active (100) · Maintenance: fair (53) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 423 · BSD-2-Clause · Nov 2026</sub>

**React components and templates for Pipecat voice agent frontends.**

pnpm workspace publishing @pipecat-ai/voice-ui-kit: React components (connect button, control bar, voice visualizer, audio controls), hooks, a ConsoleTemplate debug UI and a ThemeProvider on Tailwind 4. Works over the Pipecat Daily or SmallWebRTC transports; examples cover the console template, custom components, Tailwind and Vite. For teams building a browser frontend for a Pipecat bot; the bot is separate.

- **+** Drop-in ConsoleTemplate for testing and benchmarking a Pipecat bot
- **+** Daily and SmallWebRTC transports supported
- **+** Tailwind 4 theme via CSS variables; Storybook included
- **+** Four example apps: console, components, Tailwind, Vite
- **−** Library plus examples, not a deployable app; you assemble the page
- **−** Requires a running Pipecat server exposing /api/offer or a Daily room
- **−** No auth or persistence

<sub>TypeScript · Needs Pipecat bot server, Daily account (optional transport) · [Repo](https://github.com/pipecat-ai/voice-ui-kit) · [📖 Docs ↗](https://voiceuikit.pipecat.ai) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/voice-ui-kit/)</sub>

<a name="agent-starter-python"></a>
### #&#8288;9 [agent-starter-python](https://github.com/livekit-examples/agent-starter-python) <sub>score [52](../README.md#-how-we-rank "Score 52/100. Adoption: niche (21) · Momentum: rising (56) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 283 · MIT · Dec 2026</sub>

**Python voice AI agent template for LiveKit Agents.**

A Python starter for a voice assistant built on LiveKit Agents and LiveKit Cloud. It runs an STT, LLM and TTS pipeline through LiveKit Inference, defaulting to Gemma 4 31B and Fish Audio S2.1 Pro. It adds turn detection, interruption handling, noise cancellation, CI simulations and an AGENTS.md for coding agents.

- **+** Turn detector (14 languages), adaptive interruption handling and background voice cancellation included
- **+** Simulations in scenarios.yaml run multi-turn conversations in CI on every merge to main
- **+** Ships AGENTS.md, a text-turn debugger CLI and a skills install for coding agents
- **+** Pairs with starter frontends for web, iOS, Android, Flutter, React Native and telephony
- **−** Defaults depend on LiveKit Cloud and Inference; self-hosting means swapping in model plugins
- **−** Setup needs LiveKit CLI 2.18.8 or later and a LiveKit Cloud account
- **−** Simulations use real inference, so they are not run on every pull request
- **−** Template does not track uv.lock; you must commit it yourself

<sub>Python, LiveKit Inference, Gemma 4 31B, Fish Audio S2.1 Pro, OpenAI · Needs LiveKit Cloud, LiveKit CLI, uv · GitHub template · Docker · env example file · [Repo](https://github.com/livekit-examples/agent-starter-python) · [📖 Docs ↗](https://docs.livekit.io/agents/start/voice-ai/) · [🌐 Site ↗](https://livekit.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-starter-python/)</sub>

<a name="aisearch-openai-rag-audio"></a>
### #&#8288;10 [aisearch-openai-rag-audio](https://github.com/azure-samples/aisearch-openai-rag-audio) <sub>score [49](../README.md#-how-we-rank "Score 49/100. Adoption: known (41) · Momentum: flat (0) · Freshness: active (100) · Maintenance: patchy (44) · Agent-ready: minimal (30) (each out of 100, weighted). Click for how we rank.") · ⭐ 567 · MIT · Nov 2026</sub>

**Voice-driven RAG sample using Azure AI Search and the GPT-4o Realtime API.**

Sample app where the browser captures microphone audio and sends it to a Python backend. The backend's RTMiddleTier relays it to the Azure OpenAI GPT-4o Realtime API, which calls a tool that searches Azure AI Search and answers in audio with citations. Infrastructure as code deploys it to Azure Container Apps with `azd up`.

- **+** `azd up` provisions Azure resources, deploys code and sets up vectorization for sample data
- **+** Shows retrieved search results as citations alongside the spoken answer
- **+** Supports Entra ID and managed identity, so API keys are optional
- **+** Clear RTMiddleTier pattern for adding a search tool to a realtime voice session
- **−** Requires Azure OpenAI and Azure AI Search; no other providers are described
- **−** Deployed resources incur immediate cost, mainly from AI Search, even if `azd up` is interrupted
- **−** Documented voice choices are limited to echo, alloy or shimmer
- **−** Sample code, not a product; support is via GitHub Issues from maintainers only

<sub>Python, gpt-4o-realtime-preview, text-embedding-3-large · Needs Azure OpenAI, Azure AI Search, Azure Container Apps, Azure Blob Storage, Azure Developer CLI, Node.js, Python 3.11+ · [Repo](https://github.com/azure-samples/aisearch-openai-rag-audio) · [🌐 Site ↗](https://aka.ms/voicerag) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/aisearch-openai-rag-audio/)</sub>

<a name="openai-realtime-meeting-assistant"></a>
### #&#8288;11 [openai-realtime-meeting-assistant](https://github.com/openai/openai-realtime-meeting-assistant) <sub>score [48](../README.md#-how-we-rank "Score 48/100. Adoption: niche (18) · Momentum: rising (50) · Freshness: active (100) · Maintenance: patchy (38) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 282 · MIT · Dec 2026</sub>

**Voice-operated shared Kanban board using the OpenAI Realtime API.**

A Go server that hosts a WebRTC room (Pion), mixes participant audio, and streams it to an OpenAI Realtime peer. The model uses function calling to create, move, tag, edit and delete Kanban cards, and changes are broadcast to everyone in the room. Instructions, tools and seed cards live in kanban.go.

- **+** Small Go codebase; instructions, tools and seed cards are all in kanban.go
- **+** Multiple participants share one room and one live board
- **+** Realtime model overridable via OPENAI_REALTIME_MODEL (default gpt-realtime-2)
- **+** MIT license
- **−** No authentication or access control; anyone with the URL can join
- **−** Requires an OpenAI API key; no local or other model providers
- **−** Background audio can be misread as board updates; headphones advised
- **−** No Docker setup; needs Go 1.24+ and the Opus library via pkg-config

<sub>Go, gpt-realtime-2 (default, configurable) · Needs OpenAI Realtime API, Go 1.24+, Opus library, pkg-config · [Repo](https://github.com/openai/openai-realtime-meeting-assistant) · [📖 Docs ↗](https://platform.openai.com/docs/guides/realtime) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/openai-realtime-meeting-assistant/)</sub>

<a name="elevenlabs-examples"></a>
### #&#8288;12 [elevenlabs/examples](https://github.com/elevenlabs/examples) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: known (45) · Momentum: steady (39) · Freshness: recent (70) · Maintenance: patchy (41) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 641 · MIT · Dec 2026</sub>

**Runnable ElevenLabs SDK examples for speech, music, sound effects and voice agents.**

A collection of small ElevenLabs projects covering text-to-speech, Scribe v2 speech-to-text, music, sound effects, voice isolation, dubbing and agents. Each one has a PROMPT.md and setup.sh that scaffold a runnable example/ directory from shared Expo, Next.js, Python or TypeScript templates. Most are quickstarts in TypeScript or Python, plus Next.js browser playgrounds and realtime voice demos.

- **+** Covers TTS, STT, music, sound effects, isolation, dubbing and agents in one repo
- **+** Quickstarts in both TypeScript and Python for several APIs
- **+** Includes realtime Next.js demos: live STT with VAD, voice agent, guardrails
- **+** MIT licensed; each example has its own README with setup steps
- **−** Requires an ElevenLabs account and API; examples are not usable offline
- **−** Regenerating examples needs the cursor CLI and pnpm
- **−** Last release was 2025-01-22; the legacy examples/ folder is being deprecated
- **−** Illustrative samples, not a product or production-ready app base

<sub>TypeScript, ElevenLabs TTS, Scribe v2, ElevenLabs Music, ElevenLabs Agents Platform · Needs ElevenLabs API, pnpm, cursor CLI (for generation) · [Repo](https://github.com/elevenlabs/examples) · [📖 Docs ↗](https://elevenlabs.io/docs/api-reference/getting-started) · [🌐 Site ↗](https://elevenlabs.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/elevenlabs-examples/)</sub>

<a name="agent-starter-node"></a>
### #&#8288;13 [agent-starter-node](https://github.com/livekit-examples/agent-starter-node) <sub>score [45](../README.md#-how-we-rank "Score 45/100. Adoption: niche (14) · Momentum: flat (22) · Freshness: active (100) · Maintenance: weak (26) · Agent-ready: partly (70) (each out of 100, weighted). Click for how we rank.") · ⭐ 121 · MIT · Dec 2026</sub>

**Node.js voice AI agent starter for LiveKit Agents.**

TypeScript starter for a voice AI assistant built on LiveKit Agents for Node.js. It wires up a speech pipeline through LiveKit Inference (default LLM Gemma 4 31B, default TTS Fish Audio S2.1 Pro), with turn detection, interruption handling and noise cancellation. It also includes simulation tests that run in CI and a Dockerfile for LiveKit Cloud deployment.

- **+** Models via LiveKit Inference need no separate provider API keys, including realtime models
- **+** Turn detector covers 14 languages; adaptive interruption handling and noise cancellation included
- **+** Simulation scenarios in scenarios.yaml run in GitHub Actions on every merge to main
- **+** Ships AGENTS.md, a CLI debugger and a Dockerfile; pairs with React, Swift, Flutter, Android starters
- **−** Defaults assume a LiveKit Cloud account; self-hosting means swapping in model plugins
- **−** Noise cancellation plugin is LiveKit Cloud only and must be removed when self-hosting
- **−** Simulations use real inference on LiveKit Cloud, so CI runs cost money
- **−** No frontend included; web or mobile client lives in a separate repo

<sub>TypeScript, Gemma 4 31B, Fish Audio S2.1 Pro, OpenAI, Cartesia · Needs LiveKit Cloud, LiveKit CLI 2.18.8+, pnpm · GitHub template · Docker · env example file · [Repo](https://github.com/livekit-examples/agent-starter-node) · [📖 Docs ↗](https://docs.livekit.io/agents/start/voice-ai/) · [🌐 Site ↗](https://livekit.io/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-starter-node/)</sub>

<a name="agent-starter-swift"></a>
### #&#8288;14 [agent-starter-swift](https://github.com/livekit-examples/agent-starter-swift) <sub>score [39](../README.md#-how-we-rank "Score 39/100. Adoption: niche (9) · Momentum: steady (39) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 103 · MIT · Dec 2026</sub>

**SwiftUI voice agent client for iOS, macOS and visionOS on LiveKit.**

Xcode project on the LiveKit Swift SDK with voice, text, camera and screen-share input, transcriptions and avatar rendering, built on the SDK's Session and LocalMedia observables with preconnect audio buffering on by default. Targets iOS, iPadOS, macOS and visionOS. Set AgentToConnect.current to a development token server id for your own agent, then swap in an EndpointTokenSource for production.

- **+** Voice, text, video and screen-share input toggled per feature in code
- **+** Preconnect audio buffer makes connects feel instant
- **+** Renders the agent's avatar video automatically when published
- **+** One codebase for iOS, iPadOS, macOS and visionOS
- **−** Video and screen share need a physical device, not the Simulator
- **−** Production token generation is left to you
- **−** No tests
- **−** App Store archive warns about missing LiveKitWebRTC dSYMs

<sub>Swift · Needs LiveKit Cloud project, a LiveKit agent, token server · GitHub template · [Repo](https://github.com/livekit-examples/agent-starter-swift) · [📖 Docs ↗](https://docs.livekit.io/agents/overview/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-starter-swift/)</sub>

<a name="agent-starter-android"></a>
### #&#8288;15 [agent-starter-android](https://github.com/livekit-examples/agent-starter-android) <sub>score [38](../README.md#-how-we-rank "Score 38/100. Adoption: niche (11) · Momentum: flat (22) · Freshness: active (100) · Maintenance: weak (27) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 111 · MIT · Nov 2026</sub>

**Kotlin and Jetpack Compose voice assistant client for LiveKit Agents.**

Android Studio project on the LiveKit Android SDK giving you a simple voice interface to a LiveKit agent, scaffolded with lk app create. It connects to the public LiveKit homepage agent by default; to reach your own agent you set a development token server id in TokenExt.kt. Client only: the agent and a production token server are yours to build.

- **+** Kotlin and Jetpack Compose on the official LiveKit Android SDK
- **+** Works immediately against the public LiveKit homepage agent
- **+** Pairs with the Python and Node agent starters
- **−** Token server id is hardcoded in TokenExt.kt; production token flow is yours
- **−** README does not document video, text input or avatar support
- **−** No tests

<sub>Kotlin · Needs LiveKit Cloud project, a LiveKit agent, token server · GitHub template · env example file · [Repo](https://github.com/livekit-examples/agent-starter-android) · [📖 Docs ↗](https://docs.livekit.io/agents/overview/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-starter-android/)</sub>

<a name="agent-starter-react-native"></a>
### #&#8288;16 [agent-starter-react-native](https://github.com/livekit-examples/agent-starter-react-native) <sub>score [33](../README.md#-how-we-rank "Score 33/100. Adoption: niche (0) · Momentum: flat (17) · Freshness: active (100) · Maintenance: weak (20) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 87 · MIT · Nov 2026</sub>

**Expo React Native voice assistant client for LiveKit Agents.**

Expo project on the LiveKit React Native SDK and its Expo config plugin, run on Android and iOS with npx expo run, giving a simple voice interface to a LiveKit agent. It connects to the public LiveKit homepage agent by default; set tokenServerId in hooks/useConnection.tsx for your own agent, then switch to TokenSource.endpoint before shipping. Client only.

- **+** Expo plugin handles the native LiveKit setup for iOS and Android
- **+** Token source is one line to swap for a real endpoint
- **+** Pairs with the Python and Node agent starters
- **−** README documents voice only; no video or text input described
- **−** Development token server lets any client request any permissions
- **−** No .env.example; configuration is edited in code

<sub>TypeScript · Needs LiveKit Cloud project, a LiveKit agent, token server · GitHub template · [Repo](https://github.com/livekit-examples/agent-starter-react-native) · [📖 Docs ↗](https://docs.livekit.io/agents/overview/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-starter-react-native/)</sub>

<a name="live-api-web-console"></a>
### #&#8288;17 [live-api-web-console](https://github.com/google-gemini/live-api-web-console) <sub>score [29](../README.md#-how-we-rank "Score 29/100. Adoption: popular (70) · Momentum: rising (72) · Freshness: quiet (0) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 2.6k · Apache-2.0 · Oct 2025</sub>

**React console for streaming audio and video to the Gemini Live API.**

Create React App project that opens a websocket to the Gemini Live API and wires mic, webcam and screen-capture input, streamed audio playback and an event log. Includes an event-emitting websocket client, an audio layer and a tool-call example rendering Vega charts. For developers starting a browser client on Gemini Live; the API key sits in the frontend .env, so add a proxy before shipping.

- **+** Websocket client, audio in/out and log view ready to reuse
- **+** Mic, webcam and screen capture wired as model input
- **+** Tool-call example with Google Search grounding and Vega rendering
- **−** Gemini API key is read from the frontend .env; no server proxy
- **−** Built on Create React App, which is no longer maintained
- **−** Labeled an experiment, not an official Google product
- **−** Gemini only; last commit 2025-10

<sub>TypeScript, Gemini Live API (websocket) · Needs Gemini API key · ⚠️ .env file committed · [Repo](https://github.com/google-gemini/live-api-web-console) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/live-api-web-console/)</sub>

<a name="agent-starter-embed"></a>
### #&#8288;18 [agent-starter-embed](https://github.com/livekit-examples/agent-starter-embed) <sub>score [27](../README.md#-how-we-rank "Score 27/100. Adoption: niche (0) · Momentum: flat (0) · Freshness: active (100) · Maintenance: weak (7) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 87 · MIT · Oct 2026</sub>

**Deprecated Next.js embed widget for a LiveKit voice agent.**

Next.js project that builds an embed-popup.js script and an iframe page so a website can open a LiveKit voice agent as a popup, with voice, transcriptions, camera, screen share, avatar support and theming set in app-config.ts. A connection-details route issues tokens from your LiveKit credentials. Marked deprecated in favor of LiveKit Cloud's built-in embed; fork only if you need to own the widget code.

- **+** Generates a copy-paste embed snippet from the welcome page
- **+** Popup and iframe variants with a local /test/popup page
- **+** Feature flags for chat, video, screen share and preconnect buffer
- **−** Deprecated by LiveKit; new projects are pointed to Cloud embeds
- **−** Needs a separate LiveKit agent and project credentials
- **−** Embed script must be rebuilt by hand after code changes
- **−** No tests

<sub>TypeScript · Needs LiveKit Cloud project, a LiveKit agent · GitHub template · env example file · [Repo](https://github.com/livekit-examples/agent-starter-embed) · [📖 Docs ↗](https://docs.livekit.io/agents) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-starter-embed/)</sub>

<a name="agent-starter-flutter"></a>
### #&#8288;19 [agent-starter-flutter](https://github.com/livekit-examples/agent-starter-flutter) <sub>score [24](../README.md#-how-we-rank "Score 24/100. Adoption: niche (6) · Momentum: flat (0) · Freshness: active (92) · Maintenance: weak (0) · Agent-ready: none (0) (each out of 100, weighted). Click for how we rank.") · ⭐ 94 · MIT · Sep 2026</sub>

**Flutter voice agent client for iOS, Android, macOS and web.**

Flutter project on the LiveKit Flutter SDK with voice, text and optional camera or screen-share input, transcriptions and agent video rendering, built around livekit_client.Session with preconnect audio buffering. Targets iOS, macOS, Android and web. Set LIVEKIT_TOKEN_SERVER_ID in assets/.env for development, then swap in an EndpointTokenSource in app_ctrl.dart before shipping.

- **+** Covers iOS, macOS, Android and web from one Flutter codebase
- **+** Voice, text, video and screen share input wired
- **+** Falls back to an audio visualizer when the agent publishes no video
- **+** Test suite present
- **−** Development token server lets any client request any permissions
- **−** Production token generation is yours to implement
- **−** Video input may need a physical device
- **−** Client only; needs a separate LiveKit agent

<sub>Dart · Needs LiveKit Cloud project, a LiveKit agent, token server · GitHub template · env example file · [Repo](https://github.com/livekit-examples/agent-starter-flutter) · [📖 Docs ↗](https://docs.livekit.io/agents/overview/) · [📊 Score breakdown ↗](https://archestack.com/best-of-vibe-coding/projects/agent-starter-flutter/)</sub>

<sub>Written from each project README and checked facts; see [how this works](../README.md#-how-this-works). Wrong? [Tell us](https://github.com/archestack/best-of-vibe-coding/issues/new/choose).</sub>
