---
name: relayplane
description: LLM proxy with cost intelligence — route AI requests across providers with per-request cost tracking and spend caps. Supports OpenAI, Anthropic, Mistral, Ollama and more.
tags:
  - cost
  - llm
  - proxy
  - agents
install: npx @relayplane/proxy
---

# RelayPlane — LLM Proxy with Cost Intelligence

RelayPlane is a lightweight, npm-native LLM proxy that gives your AI agents cost visibility, routing, and spend controls.

## When to Use

Use this skill when you need to:
- Track per-request LLM costs across providers
- Route requests intelligently (cost vs. quality)
- Set spend caps and budget alerts for agents
- Switch or fallback between providers (OpenAI, Anthropic, Mistral, Ollama)

## Setup

```bash
npm install -g @relayplane/proxy
relayplane init
relayplane start
```

Or one-liner:

```bash
npx @relayplane/proxy start
```

## Configuration

Point your agent's LLM calls to `http://localhost:4100` — RelayPlane proxies all requests and tracks cost automatically.

```json
{
  "providers": {
    "anthropic": { "apiKey": "$ANTHROPIC_API_KEY" },
    "openai": { "apiKey": "$OPENAI_API_KEY" }
  },
  "routing": {
    "default": "anthropic/claude-haiku-3",
    "complex": "anthropic/claude-opus-4"
  },
  "budget": {
    "daily": 10.00,
    "alert": 8.00
  }
}
```

## Cost Dashboard

```bash
relayplane report          # Today's spend by model
relayplane report --week   # Weekly breakdown
```

## Pricing

- **Free:** 5K tokens/day — perfect for personal projects and evaluation
- **Pro:** $19/mo — unlimited routing, full cost dashboard, budget caps
- **Fleet:** $49/mo — multi-agent management, team spend controls, priority support

## Links

- npm: https://www.npmjs.com/package/@relayplane/proxy
- Docs: https://relayplane.com/docs
- OpenRouter alternative comparison: https://relayplane.com/openrouter-alternative
