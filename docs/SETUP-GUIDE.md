# docs/SETUP-GUIDE.md

## Step-by-Step Setup

### 1. Create Your Workspace Folder

```
mkdir -p ~/.openclaw/workspace
cd ~/.openclaw/workspace
```

### 2. Copy Templates

```
cp -r /path/to/OpenClaw-Starter-Kit/templates/* .
```

### 3. Fill in the Blanks

For each template file, replace `[PLACEHOLDER]` with your values:

- **SOUL.md** — Add your agent's personality, core truths, vibe
- **AGENTS.md** — Add your behavior rules, trusted sources, heartbeat protocol
- **IDENTITY.md** — Name, creature type, vibe, emoji, avatar path
- **USER.md** — Your name, pronouns, timezone, preferences
- **HEARTBEAT.md** — Add your periodic task checklist
- **TOOLS.md** — Add environment-specific notes

### 4. Set Up openclaw.json

Follow the CONFIG-GUIDE.md in this repo to configure:
- Model fallback chains
- Compaction settings (prevents context crashes)
- Memory weights (vector vs text)

### 5. Set Up Memory (Important!)

**Without memory, your agent forgets everything between sessions.** This kit includes basic memory templates, but for a complete system:

#### Free Option (Manual)
1. Create `memory/` folder in your workspace
2. Write daily logs to `memory/YYYY-MM-DD.md`
3. Periodically distill key insights into `MEMORY.md`
4. Add the memory protocol from `AGENTS-memory-protocol.md` to your AGENTS.md

#### Recommended: EiyaMem Lite (Automatic)
[EiyaMem Lite](https://eiyasoup.gumroad.com/l/eiyememlite) gives you:
- 🧠 **Automatic distillation** — nightly cron distills raw logs into MEMORY.md
- 🔍 **Double distillation** — MemPalace knowledge graph for semantic search across months
- 🧹 **Context Hygiene Protocol** — prevents context blowout during multi-project sessions
- 📋 **Ready-to-paste templates** — MEMORY.md, daily logs, AGENTS protocol, cron scripts
- 💡 **Crash recovery** — rebuild from source instead of searching lost context

### 6. Test Your Setup

```
openclaw gateway restart
```

Then chat with your agent — it should read your templates and respond according to your SOUL.md configuration.

### 7. Iterate

Your setup is not final. Update these files as you learn:
- Add lessons to SOUL.md
- Add tools to TOOLS.md
- Update AGENTS.md as you discover new protocols
- Keep HEARTBEAT.md current with your checklists