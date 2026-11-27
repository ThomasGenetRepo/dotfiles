---
name: root-cause
description: Find the cause of a bug before fixing it. Use when code or tests fail, behave unexpectedly, are flaky or slow, or an earlier fix didn't hold. Not for GCP deploy or service failures (gcp-triage).
---

# Root cause

No fix until evidence shows the cause.
Approach adapted from the systematic-debugging skill in obra/superpowers (MIT).

## 1. Observe
- Read the whole error and stack trace. State expected against actual behavior.
- Check what changed: `git status`, `git diff`, `git log` on the affected paths.

## 2. Reproduce
- Find the smallest command that fails, ideally a failing test.
- Flaky: repeat it with a limit (for example 50 runs) and record the failure rate.
- Can't reproduce: say so and add logging where the evidence is missing. Don't guess a fix.

## 3. Locate
- Trace the bad value backwards to where it first goes wrong.
- Across components, check each boundary (browser, API, service, database, queue): what went in, what came out.
- Compare with a similar path that works, and list the differences.
- If it used to work, bisect.

## 4. Test one hypothesis
- State it, what you expect to see, and what would disprove it.
- Run the smallest experiment, changing one thing. Remove temporary instrumentation afterwards.

## 5. Fix
- Write the failing test first, then make one change at the cause, not at the symptom.
- Run that test and the project's full check. Look for the same mistake elsewhere.
- Never weaken or skip a test, or add a sleep or retry, to hide a failure.

## When to stop
After 2 failed fixes, stop. Report what you ruled out and question the design or your assumptions.

## By stack
- Go: `-race` for anything concurrent, `-run` and `-count` to isolate and repeat, `-timeout` to dump hung goroutines.
- Web UI: Playwright traces, browser console and network. Wait on a condition, never a fixed delay.
- Python: `pytest -x -k` to isolate.
- Cloud, Terraform and SSH: the user runs these. Give one command, its directory and the expected output.

## Report
Cause, the evidence for it, the fix, how it was verified, and what is still uncertain.
