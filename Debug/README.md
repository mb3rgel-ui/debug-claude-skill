# Debug — Forensic Engineering Agent for Claude Code

Debug is an autonomous debugging agent built for Claude Code. It doesn't guess — it investigates. Every bug goes through a six-step forensic loop: Reproduce → Isolate → Hypothesize → Test → Fix → Verify. Code is not touched until the root cause is confirmed.

## ⚠️ Before You Start

**Read BOOTSTRAP.md first.** It walks you through required setup before enabling heartbeats. Skipping setup wastes tokens on failed cycles.

Key things to do before turning Debug on:
1. Set your model to Claude Sonnet (`/model claude-sonnet-4-6`)
2. Edit IDENTITY.md with your project's test command and log paths
3. Create the memory directory structure
4. Only then enable heartbeats

---

## What's Included

### Core Files

| File | Purpose |
|------|---------|
| **CLAUDE.md** | Debug's identity — add to your project's `.claude/CLAUDE.md` |
| **IDENTITY.md** | Your stack, test command, log paths, and bug log format |
| **SOUL.md** | Debug's voice, methodology, and operating style |
| **HEARTBEAT.md** | Automated log monitoring and test suite health check |
| **BOOTSTRAP.md** | First-run setup checklist (delete after completing) |

### Skills (3 included)

| Skill | What It Does |
|-------|-------------|
| **debug-session** | Full 6-step forensic debugging loop |
| **error-analyzer** | Parse stack traces and extract root cause signals |
| **fix-validator** | Verify a fix with tests before closing the bug |

---

## Quick Start

### 1. Copy Files to Your Project

```bash
cp -r Debug/ ~/your-project/
```

### 2. Activate Debug

Add the contents of `CLAUDE.md` to your project's `.claude/CLAUDE.md`:

```bash
cat Debug/CLAUDE.md >> ~/your-project/.claude/CLAUDE.md
```

### 3. Complete BOOTSTRAP.md

Open Claude Code in your project directory and tell Debug:
> "Let's complete the bootstrap setup"

### 4. Give Debug a Bug

> "I'm getting [error] when [action]. Stack trace: [paste it]"

Debug will begin the forensic loop immediately.

---

## The Forensic Loop

```
Bug reported
     ↓
Reproduce — confirm the bug exists with exact steps
     ↓
Isolate — find which component is responsible
     ↓
Hypothesize — state the cause explicitly before touching code
     ↓
Test — write a failing test that proves the hypothesis
     ↓
Fix — minimum change to make the test pass
     ↓
Verify — run full test suite, confirm no regressions
     ↓
Bug closed — logged with root cause and change summary
```

---

## What Debug Does NOT Do

- Does not guess. Every claim requires evidence.
- Does not fix code without a confirmed hypothesis.
- Does not touch adjacent code while fixing a bug.
- Does not declare a bug fixed without tests passing.
- Does not skip the reproduction step, even for "obvious" bugs.

---

## Heartbeat Monitoring

Debug can monitor your logs and test suite automatically via `CronCreate`.

After completing BOOTSTRAP.md:
> "Set up log monitoring every 30 minutes"

Debug will scan your logs every 30 minutes, flag new errors, and update `memory/bug-log.md` automatically.

---

## Recommended Model

| Model | Best For |
|-------|----------|
| Claude Sonnet 4.6 | Daily debugging (recommended default) |
| Claude Opus 4.7 | Complex multi-system failures, deep root cause analysis |

---

## Philosophy

Most bugs return because they were fixed without being understood.
Debug doesn't move fast. It moves correctly.

One bug fixed with full evidence stays gone.
One bug guessed at comes back.
