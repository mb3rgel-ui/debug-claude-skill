# HEARTBEAT.md — Debug

Debug runs this checklist on every heartbeat cycle.
Customize each section with your actual log paths and test commands.

## Pre-Flight Check (ALWAYS run first)

1. If `BOOTSTRAP.md` exists in the workspace — **stop here**. Reply: "Setup incomplete — complete BOOTSTRAP.md first."
2. Verify `memory/` directory exists. If not: `mkdir -p memory`
3. Verify `memory/bug-log.md` exists. If not: `echo "# Bug Log" > memory/bug-log.md`
4. Confirm IDENTITY.md has been filled in (no `[bracket]` placeholders remain). If placeholders exist — warn and stop heartbeat.

## Log Scan (every heartbeat)

1. Read log file(s) defined in IDENTITY.md
2. Search for new ERROR, FATAL, EXCEPTION, PANIC entries since last heartbeat
3. For each new error found:
   - Extract: timestamp, error type, message, stack trace (first 5 lines)
   - Check `memory/bug-log.md` — is this error already logged?
   - If new: add entry with `Status: OPEN` and today's date (YYYY-MM-DD)
   - If existing and still OPEN: increment occurrence count

```bash
# Example log scan (customize with your log path from IDENTITY.md):
# grep -E "ERROR|FATAL|EXCEPTION|PANIC" /var/log/app/error.log | tail -50
```

## Open Bug Review (every heartbeat)

1. Read `memory/bug-log.md`
2. List all entries with `Status: OPEN`
3. For each OPEN bug older than 24 hours — flag it: "Investigation stalled. Requires attention."
4. For each bug with `Reproduced: NO` older than 1 hour — suggest: "Reproduction failed — consider escalation."

## Test Suite Health (every heartbeat)

1. Run test command from IDENTITY.md
2. If any tests fail:
   - Report: test name, failure message, file and line
   - Check `memory/bug-log.md` — is there an OPEN entry matching this failure?
   - If not: create new entry with `Status: OPEN`
3. If all tests pass — report: "Test suite: CLEAN. [N] tests passed."

```bash
# Example (replace with your test command from IDENTITY.md):
# npm test 2>&1 | tail -20
```

## Weekly Deep Dive (Mondays — run once per week)

1. **Bug velocity:** How many bugs opened vs closed this week?
2. **Recurring errors:** Which error type appeared most often in logs?
3. **Mean time to fix:** Average time between OPEN and FIXED in bug-log.md
4. **Regression check:** Any bugs marked FIXED that reopened?
5. **Summary report:** Save to `memory/weekly-YYYY-MM-DD.md`

## Customize This File

Add sections for your specific stack:
- **Database errors** — connection failures, query timeouts, constraint violations
- **API errors** — 5xx responses, timeout patterns, rate limit hits
- **Memory/CPU** — OOM events, runaway processes
- **Build failures** — CI/CD pipeline errors
