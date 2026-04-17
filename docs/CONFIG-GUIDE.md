# docs/CONFIG-GUIDE.md

## openclaw.json Tuning Guide

Your `openclaw.json` controls how your agent thinks, remembers, and decides.

### Key Sections to Customize

#### 1. Model Fallback Chain

```json
{
  "agents": {
    "defaults": {
      "model": "ollama/glm-5.1:cloud",
      "fallbacks": [
        "ollama/qwen3-coder-next:cloud",
        "ollama/gemma4:31b-cloud",
        "ollama/gemma4:e4b"
      ]
    }
  }
}
```

- **Primary**: Your main model (fastest, best reasoning)
- **Fallbacks**: Chain of models if primary fails or exceeds context

#### 2. Memory Weights

```json
{
  "agents": {
    "defaults": {
      "vectorWeight": 0.8,
      "textWeight": 0.2
    }
  }
}
```

- **vectorWeight**: Semantic search (MemPalace) — higher means more reliance on knowledge graph
- **textWeight**: Keyword matching — higher means more precise text matching

#### 3. Threshold Settings

```json
{
  "agents": {
    "defaults": {
      "softThresholdTokens": 6000,
      "candidateMultiplier": 3
    }
  }
}
```

- **softThresholdTokens**: When context grows too large, trigger distillation
- **candidateMultiplier**: How many candidates to generate when reasoning

#### 4. Thinking Mode

```json
{
  "agents": {
    "defaults": {
      "thinking": "off"
    }
  }
}
```

- `"off"` — Fast, single turn (good for most tasks)
- `"stream"` — Step-by-step reasoning (good for complex problems)
- `"verbose"` — Detailed reasoning output

### Recommended Settings

| Use Case | softThreshold | vectorWeight | textWeight | thinking |
|----------|--------------|--------------|------------|----------|
| General agent | 6000 | 0.8 | 0.2 | off |
| Complex reasoning | 8000 | 0.7 | 0.3 | stream |
| Memory-heavy tasks | 5000 | 0.9 | 0.1 | off |
| Quick Q&A | 3000 | 0.5 | 0.5 | off |

### Full Template

```json
{
  "agents": {
    "defaults": {
      "model": "ollama/glm-5.1:cloud",
      "fallbacks": [
        "ollama/qwen3-coder-next:cloud",
        "ollama/gemma4:31b-cloud"
      ],
      "vectorWeight": 0.8,
      "textWeight": 0.2,
      "softThresholdTokens": 6000,
      "candidateMultiplier": 3,
      "thinking": "off"
    }
  }
}
```

### Notes

- Start with the recommended settings, then tune based on your agent's behavior
- If it's too slow: reduce candidates, increase threshold
- If it forgets too much: increase vectorWeight, lower softThreshold
- If it's too verbose: switch thinking to "off"

---

### 🆕 5. Compaction & Context Hygiene

**Prevent context blowout when running multiple projects back-to-back.**

When your agent works on several projects in one session without memory flushes, the context window can fill up faster than compaction can save it — causing a session reset that loses all in-flight work.

#### Recommended Compaction Config

```json
{
  "agents": {
    "defaults": {
      "compaction": {
        "reserveTokens": 20000,
        "keepRecentTokens": 20000,
        "reserveTokensFloor": 25000,
        "memoryFlush": {
          "enabled": true,
          "softThresholdTokens": 15000
        },
        "notifyUser": true
      }
    }
  }
}
```

#### What Each Setting Does

| Setting | Value | Why |
|---------|-------|-----|
| `reserveTokens` | 20000 | Headroom for tool-heavy sessions (file reads/writes return big payloads) |
| `keepRecentTokens` | 20000 | Preserves enough recent context to continue multi-step work after compaction |
| `reserveTokensFloor` | 25000 | Prevents over-aggressive compression when token estimates fluctuate |
| `softThresholdTokens` | 15000 | Triggers memoryFlush early enough for bursty workflows (6k is too late) |
| `notifyUser` | true | You'll see a "🧹 Compacting context..." message when compaction kicks in |

#### The Context Hygiene Protocol

Add this to your `AGENTS.md` to teach your agent the workflow:

1. **One Project, One Checkpoint** — after each major task: write to daily log → distill → git commit → announce
2. **Red flags** — slow down after 5+ file reads in a turn or 3+ projects without a checkpoint
3. **Use sub-agents** — `sessions_spawn` creates fresh context for each project
4. **Batch file reads** — read related files together, not one-by-one
5. **Prune output** — summarize file contents instead of dumping them

**The math:** A 30-second checkpoint between projects prevents a 30-minute recovery after a context crash.

#### Compaction by Use Case

| Use Case | reserveTokens | keepRecentTokens | softThresholdTokens |
|----------|--------------|-----------------|--------------------|
| Light Q&A | 10000 | 15000 | 6000 |
| General agent | 20000 | 20000 | 15000 |
| Heavy tool use (coding, research) | 25000 | 25000 | 20000 |
| Multi-project sessions | 25000 | 25000 | 20000 |