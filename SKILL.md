---
name: openclaw-starter-kit
displayName: "OpenClaw Starter Kit"
description: "Complete setup bundle for OpenClaw agents — personality templates, config guide with compaction tuning, Context Hygiene Protocol, and memory integration guidance. Go from default to fully configured in 30 minutes."
version: "1.0.0"
author: "eiyavnk96"
license: "MIT"
pricing: {
  "model": "free"
}
tags: ["setup", "starter", "templates", "config", "compaction", "context-hygiene", "onboarding", "memory-basics"]
repository: "https://github.com/eiyavnk96/Eiya-Home"
category: "setup"
}
---

# OpenClaw Starter Kit

**Your agent wakes up fresh every session. Without memory, it forgets everything.**

Go from default to fully configured in 30 minutes. This kit gives you the templates, config tuning, and protocols to run a production-ready OpenClaw agent.

## Why Memory Matters

Every OpenClaw agent starts with a blank slate each session. Without a memory system:

- ❌ Your agent repeats mistakes it already learned from
- ❌ Decisions and context from yesterday are gone
- ❌ Multi-project sessions blow the context window and crash
- ❌ You have to re-explain preferences every time

**This kit includes the basics:**
- ✅ Daily log templates (`memory/YYYY-MM-DD.md`)
- ✅ Memory protocol for your AGENTS.md
- ✅ Compaction config to prevent context crashes
- ✅ Context Hygiene Protocol for multi-project sessions

**For the complete memory system** — automatic distillation, MemPalace knowledge graph, double-distillation pipeline, nightly cron, and crash recovery — see **[EiyaMem Lite →](https://eiyasoup.gumroad.com/l/eiyememlite)**

## What You Get

- **Personality Templates** — SOUL.md, AGENTS.md, IDENTITY.md, USER.md, HEARTBEAT.md, TOOLS.md
- **Config Guide** — openclaw.json tuning for context management, model fallback, memory weights, and compaction
- **Memory Integration** — Daily log templates + AGENTS protocol for manual memory management
- **Context Hygiene Protocol** — prevent session resets during multi-project work
- **Heartbeat Protocol** — Proactive agent behavior without being annoying

## Templates

Each template includes:
- The structure and purpose of the file
- Fill-in-the-blank sections for your custom values
- Inline comments explaining what each section does
- Examples from real agent configurations

## Quick Start

1. Copy all templates to your OpenClaw workspace
2. Fill in the `[PLACEHOLDER]` values with your details
3. Follow the Config Guide to tune your openclaw.json
4. Set up memory (see SETUP-GUIDE.md for free vs. complete options)

See `docs/SETUP-GUIDE.md` for step-by-step instructions.

## Files

```
OpenClaw-Starter-Kit/
├── SKILL.md                     # This file
├── templates/
│   ├── SOUL.md.template         # Agent personality & values
│   ├── AGENTS.md.template       # Behavior rules & protocols
│   ├── IDENTITY.md.template     # Agent name, vibe, avatar
│   ├── USER.md.template         # User profile & preferences
│   ├── HEARTBEAT.md.template    # Periodic task checklist
│   └── TOOLS.md.template        # Environment-specific notes
├── docs/
│   ├── SETUP-GUIDE.md           # Step-by-step setup instructions
│   └── CONFIG-GUIDE.md          # openclaw.json tuning guide
└── README.md
```

## What This Kit Does NOT Include

- API keys, model names, or credentials
- Pre-configured model fallback chains (you choose your models)
- Specific tool configurations (those depend on your setup)
- **Automatic memory distillation** — that's what [EiyaMem Lite](https://eiyasoup.gumroad.com/l/eiyememlite) is for
- **MemPalace knowledge graph integration** — included in EiyaMem Lite
- **Nightly cron automation** — included in EiyaMem Lite

## License

MIT
