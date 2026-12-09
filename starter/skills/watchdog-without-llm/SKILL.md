---
name: watchdog-without-llm
description: Sets up a watchdog that checks as a script, without a language model and without usage, whether anything happened, and wakes the bot only when there is a reason (with a lock period and a sign of life). Use when a routine only checks whether something changed, when routines cause a lot of usage, when stuck jobs or due dates should be detected, or when a bot is woken every minute.
license: MIT
compatibility: Any system with scripts (e.g. Python 3 or shell) and a way to wake a bot (webhook or event).
metadata:
  version: "1.0"
  language: en
---

# Watchdog without a language model

Separate the question “Did anything happen?” from “What does it mean?”. A script answers the first without usage. Only the second needs a language model. With the starter: `waechter_klein.py`, `waechter_schleife.sh`, `neu_im_ordner.py`.

## When this skill applies (if → then)

| If … | then … |
|---|---|
| a routine only checks and mostly finds nothing | replace it with a script that wakes only on a find |
| a bot should react to an event at once | use an event instead of constant checking, if the system offers it |
| several reasons are due at once | one message with all reasons |
| the same reason persists | wake again only after the lock period |
| monitoring is paused on purpose | document it: while paused, nobody warns |
| a job waits or rests on purpose | don’t count it as stuck |
| the watchdog itself could fail | write a sign of life and check it now and then |

## What the watchdog checks (examples)

Was a status overview sent at the agreed rhythm? Has a running job given no sign of life for too long? Are there new lines in the log (from the read mark)? Is a deadline approaching without confirmed completion? Progress is recognised only from explicit log lines, not from any percentage in the text.

## Steps

1. **List your routines** and how often each runs per week. Any that run often and rarely find something are candidates.
2. **Choose a cycle.** Five minutes or less often is usually enough.
3. **Have the script built** (template below) or use `waechter_klein.py`. The script must not call a language model.
4. **Wake rules:** one wake-up per cycle, a lock period per reason, a short reason in the text.
5. **Sign of life:** one line per run. If it stops, the watchdog itself is broken.
6. **Trial period:** watch several runs in dry-run mode (`--trocken`) and collect false alarms before trusting it.

## Job for the bot (template)

> Write a small Python script <WATCHDOG>.py without a language model. Every <N> minutes it checks (1) <CHECK A>, (2) <CHECK B>. It writes one line per run to <LOG>.log. When there is a reason it triggers the webhook once (address and key from environment variables), with a lock period of <M> minutes per reason. Test it with at least five cases (no reason, one reason, two reasons, persisting reason, halted job) and show me the test output.

## Credentials

The webhook address and its key are like a house key. They never go into a chat, a document or this template; only an environment variable or a protected file.

## Limits

A watchdog doesn’t replace usage control. It says that something happened, not whether it matters.
