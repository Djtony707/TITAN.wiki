Welcome to the official wiki for **TITAN** — The Intelligent Task Automation Network.

TITAN is a local-first autonomous AI agent framework designed to help you build, automate, and run AI systems on your own hardware — with full control and zero lock-in.

**Version:** 2026.10.22 | **34 Providers** | **15 Channels** | **~149 Tools** | **3,839 Tests**

This wiki is the central knowledge base for setup guides, architecture explanations, workflows, and advanced configuration.

---

## What is TITAN?

TITAN is built for builders who want more than a chatbot.

**Core capabilities:**

- **34 LLM Providers** — 4 native (Anthropic, OpenAI, Google, Ollama) + 30 OpenAI-compatible, with fallback chains and self-heal
- **15 Messaging Channels** — Discord, Telegram, Slack, WhatsApp, Matrix, Signal, MS Teams, Google Chat, WebChat, IRC, Mattermost, Lark/Feishu, Email IMAP, LINE, Zulip
- **~149 Built-in Tools** — Shell, browser automation, CAPTCHA solving, GitHub, email, voice, training, self-improvement, and more
- **Mission Control v2** — React 19 SPA with 17 admin panels
- **LiveKit WebRTC Voice** — Real-time voice with Orpheus TTS
- **MCP Server Mode** — Expose tools to other agents via JSON-RPC 2.0
- **Sub-Agent Orchestration** — Multi-agent with goals, self-initiative, autopilot
- **Self-Improvement** — LLM-as-judge eval, autoresearch, local model fine-tuning
- **Security-First** — Encrypted vault, prompt injection shield, sandbox, audit logging, RBAC
- **Mesh Networking** — mDNS + WebSocket, HMAC auth, cross-node routing
- **Graph Memory** — Entity extraction, RAG/vector search, continuous learning
- **Zero Native Dependencies** — Pure ESM TypeScript, Node.js 20+

---

## Quick Navigation

### Getting Started
- [[Getting Started|Installation]] (npm, one-line installer, cloud deploy)
- [[Getting Started|Onboarding wizard]]
- [[Getting Started|Running your first agent]]
- [[Dashboard|Mission Control v2 overview]]

### Core Concepts
- [[Architecture|Agents & autonomy modes]]
- [[Skills Reference|Skills system (~149 tools)]]
- [[Architecture|Memory systems (graph, RAG, learning)]]
- [[Configuration|Model routing & fallback chains]]
- [[Configuration|Autopilot configuration]]

### Advanced Features
- [[Security|Encrypted vault & audit logging]]
- [[Architecture|MCP Server mode]]
- [[Architecture|Mesh networking]]
- [[Skills Reference|Browser automation & CAPTCHA solving]]
- [[Skills Reference|Training & self-improvement]]
- [[CLI Commands|Skill scaffolding CLI]]
- [[Security|Team Mode with RBAC]]

### Development
- [[Architecture|Architecture overview]]
- [[CLI Commands|CLI reference]]
- [[Getting Started|Testing & build commands]]
- [[Roadmap|Release history (Phases 1–22)]]

---

## Project Info

- **Author:** Tony Elliott ([Djtony707](https://github.com/Djtony707))
- **License:** MIT
- **npm:** [`titan-agent`](https://www.npmjs.com/package/titan-agent)
- **GitHub:** [Djtony707/TITAN](https://github.com/Djtony707/TITAN)

---

TITAN is evolving rapidly. This is an experimental framework pushing toward truly autonomous local AI. Community feedback and experimentation help shape TITAN into something better with every release.

Use the [GitHub Discussions](https://github.com/Djtony707/TITAN/discussions) tab to ask questions, share setups, show custom workflows, and suggest improvements.
