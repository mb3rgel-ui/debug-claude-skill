# BOOTSTRAP.md — Debug First-Run Setup

⚠️ **Complete this checklist before enabling heartbeats.**
Heartbeats cost tokens on every cycle. Running them before setup wastes money and produces errors.

Debug will walk through this on your first conversation. Once complete, tell Debug: "Bootstrap done" — it will delete this file and switch to operating mode.

---

## Step 1: Set Your Model

Debug requires reasoning capability. Set your model:

```
/model claude-sonnet-4-6
```

⚠️ Do NOT use Haiku as the default model. Debug's forensic analysis requires Sonnet or Opus minimum.

## Step 2: Create Memory Structure

```bash
mkdir -p memory
echo "# Bug Log" > memory/bug-log.md
```

## Step 3: Configure Your Identity

Edit **IDENTITY.md** with your real project details:
- Your language and framework
- Your exact test command (copy-paste it — Debug will run it verbatim)
- Path(s) to your log files
- Your error reporting tool (Sentry URL, Datadog dashboard, etc.)

Edit **CLAUDE.md** and replace the placeholder sections with your real stack details.

## Step 4: Verify Your Test Command Works

Run your test command manually and confirm it produces output:

```bash
# Replace with your actual command:
npm test
# or: pytest
# or: cargo test
# or: go test ./...
```

If the test command fails before any bugs — fix the test setup first. Debug cannot operate in a broken test environment.

## Step 5: Set Up Integrations (Optional)

| Integration | Purpose | Setup |
|------------|---------|-------|
| Sentry | Error tracking | Set `SENTRY_DSN` env var |
| Datadog | Log aggregation | Set `DD_API_KEY` env var |
| Slack | Bug alerts | Set `SLACK_WEBHOOK_URL` env var |

**None required to start.** Debug works with local logs and test output. Add integrations as needed.

## Step 6: Run Your First Investigation

Give Debug a real bug to investigate:

> "I'm getting [error message] when [action]. Here is the stack trace: [paste it]"

Debug will run through the full Reproduce → Isolate → Hypothesize → Test → Fix → Verify cycle.

## Step 7: Enable Heartbeats (Optional)

Only after completing steps 1–6, tell Debug:

> "Set up log monitoring every 30 minutes"

Debug will use `CronCreate` to schedule automated checks.

## Step 8: Verify Everything Works

Tell Debug:
1. "Read the bug log" — should read from `memory/bug-log.md`
2. "Run your heartbeat checklist" — should complete without errors
3. "What is your test command?" — should repeat what you set in IDENTITY.md

---

## After Setup

Once all steps are complete, tell Debug: **"Bootstrap done"**

It will delete this file and operate in full forensic mode.
