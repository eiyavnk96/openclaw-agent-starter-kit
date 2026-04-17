# OpenClaw Starter Kit

**Go from default to fully configured in 30 minutes — free.**

The #1 mistake new OpenClaw users make? Skipping memory setup. Your agent wakes up fresh every session with no recall. This kit fixes that, and points you to the complete memory solution if you want to go further.

## What's Included

- **SOUL.md** — Agent personality & core truths template
- **AGENTS.md** — Behavior rules & protocols template
- **IDENTITY.md** — Name, vibe, emoji, avatar template
- **USER.md** — User profile & preferences template
- **HEARTBEAT.md** — Periodic task checklist template
- **TOOLS.md** — Environment-specific notes template
- **SETUP-GUIDE.md** — Step-by-step setup walkthrough
- **CONFIG-GUIDE.md** — openclaw.json tuning (models, memory, compaction)

## Why Memory Matters

Every OpenClaw agent starts with a blank slate each session. Without a memory system:

- ❌ Your agent repeats mistakes it already learned from
- ❌ Decisions and context from yesterday are gone
- ❌ Multi-project sessions blow the context window and crash
- ❌ You have to re-explain preferences every time

**This kit includes the free basics:**
- ✅ Daily log templates (`memory/YYYY-MM-DD.md`)
- ✅ Memory protocol for your AGENTS.md
- ✅ Compaction config to prevent context crashes
- ✅ Context Hygiene Protocol for multi-project sessions

**For the complete memory system** — automatic distillation, MemPalace knowledge graph, double-distillation pipeline, nightly cron, and crash recovery — see [EiyaMem Lite →](https://eiyasoup.gumroad.com/l/eiyememlite)

## 🆕 Context Hygiene — Prevent Session Resets

Running multiple projects back-to-back without memory flushes can blow the context window, forcing a session reset that loses all in-flight work. This kit includes:

- **Recommended compaction config** — `reserveTokens`, `keepRecentTokens`, `softThresholdTokens` values that actually work
- **One Project, One Checkpoint** protocol — distill + commit between projects
- **Crash recovery tip** — rebuild from source instead of searching lost context

See `docs/CONFIG-GUIDE.md` for the full compaction tuning section.

## Quick Start

1. Copy all templates to your workspace
2. Fill in the `[PLACEHOLDER]` values
3. Follow `docs/SETUP-GUIDE.md` to configure
4. (Recommended) Get [EiyaMem Lite](https://eiyasoup.gumroad.com/l/eiyememlite) for automatic memory distillation

## License

MIT