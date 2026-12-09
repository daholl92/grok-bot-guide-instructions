---
name: task-card-system
description: Introduces a task card (overview of running jobs with percent bars, phase note, waiting and halt marks) and a ten-minute rhythm so that stuck or overly expensive jobs show up early. Use when several jobs or bots run in parallel, when a job runs longer than a few minutes, when the human wants to know what is running, or when a job starts, finishes, hangs or needs a decision. The card is an overview, not a saving measure.
license: MIT
compatibility: Python 3.9+, standard library only. Pillow optional (PNG); without Pillow you get an SVG card.
metadata:
  version: "1.0"
  language: en
---

# Task card system

Purpose: overview. Human and main bot see at a glance which jobs are running, which are stuck and which cost clearly more time or usage than planned. The card doesn’t save anything by itself; intervening early often does. Tools: `status.py`, `karte.py`, `postfach.py`, `postfach_hook.py` in `toolbox/`. Set `STARTER_LANG=en` for English output.

## When this skill applies (if → then)

| If … | then … |
|---|---|
| a job starts (even a small fix) | create a line with `status.py start` before the work starts or is handed on |
| progress is proven (partial result, checked file) | `set` or a log line with `--karte`; raise the percentage only for proven work |
| work is added | adjust the estimate and honestly lower the percentage, don’t sit at 99 % |
| you wait for the human’s decision | `wait` with a clear reason (“waiting for: …”) |
| a job rests on purpose | `halt`, later `weiter` (resume) |
| a job is done | `done`; finished lines are not reopened |
| at least one job is active | send a current card at least every ten minutes (adjustable) |
| `INHALT_UNVERAENDERT` (content unchanged) appears | don’t send the card again unless the rhythm requires it |
| `STALE` appears | check the job: if it hangs, ask or restart; otherwise `note` the status |
| an image is sent | say briefly what it shows and whether the human must act |

## Steps

1. **Set up.** Copy `toolbox/` to a writable place, set `STATUS_DIR` (e.g. `export STATUS_DIR="$HOME/taskcard-data"`), run the self-test `bash toolbox/test_werkzeugkasten.sh`.
2. **Create a job:** `python3 status.py start "<JOB>" 10`. Keep the name short and stable; it is the key.
3. **Note the phase:** `python3 status.py note "<JOB>" "Phase: draft, images open"`.
4. **Report progress:** `status.py set "<JOB>" 40` or via the mailbox: `python3 postfach.py post <MAILBOX> <BOT_NAME> --karte "<JOB>" "FORTSCHRITT 40 % part A checked"`. The hook evaluates only explicit lines (a keyword such as START, FORTSCHRITT, FERTIG, FEHLER, FRAGE, or `--karte`/`--id`).
5. **Send the card.** The last stdout line of `status.py` is the image path. Attach it. Only after confirmed delivery: `python3 status.py sent`.
6. **Finish.** `FERTIG` via the mailbox with `--karte` marks the job done. A webhook fires only if `FERTIG_WEBHOOK_URL` is set.

## Rules

- Every job goes on the card, even small ones; permanent automatic jobs don’t.
- New lines only with `start`; `set` on an unknown name is an error, so typos don’t create ghost lines.
- Webhook address and key never in files, chats or prompts, only as environment variables.
- Monitoring runs only while jobs are open. No extra model routine just to check (see skill `watchdog-without-llm`).

## Limits

The ten-minute rhythm is a suggestion (`STALE_MINUTES`). The card shows state, not measured usage; use the usage log for that.
