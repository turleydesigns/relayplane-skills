# RelayPlane Skill for AI Coding Agents

A skill for [skills.sh](https://skills.sh) that gives AI coding agents (Claude Code, Cursor, Codex, Windsurf, OpenClaw, and more) LLM cost intelligence and smart routing via [RelayPlane](https://relayplane.com).

## What This Skill Does

RelayPlane is a lightweight, npm-native LLM proxy that sits between your AI agent and the LLM APIs. Once installed, it:

- **Tracks cost per request** across OpenAI, Anthropic, Mistral, and Ollama
- **Routes intelligently** — sends simple tasks to cheaper models, complex ones to frontier models
- **Enforces budget caps** — daily spend limits and alerts before you blow past them
- **Provides a cost dashboard** — `relayplane report` shows exactly where your tokens went

No Python runtime needed. No cloud account required. Pure Node.js, runs locally.

## Install

```bash
# Install via skills.sh
npx skills add RelayPlane/relayplane-skills

# Or install the proxy directly
npm install -g @relayplane/proxy
relayplane init
relayplane start
```

Then point your agent's LLM calls to `http://localhost:4100`.

## Quick Start

```bash
npx @relayplane/proxy start
```

That's it. RelayPlane proxies all requests transparently and starts tracking costs immediately.

## Pricing

- **Free:** 5K tokens/day
- **Pro:** $19/mo — unlimited routing + full dashboard
- **Fleet:** $49/mo — multi-agent management + team controls

## Links

- **Website:** https://relayplane.com
- **npm:** https://www.npmjs.com/package/@relayplane/proxy
- **Docs:** https://relayplane.com/docs
- **OpenRouter alternative:** https://relayplane.com/openrouter-alternative
