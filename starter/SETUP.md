# Setting up the starter (instructions for the bot)

This file is for your bot. It works through it step by step. Rule for the whole procedure: **Don’t set up anything without the user’s yes.** Before each step, briefly show what you want to do and why, and wait for the answer. Reading and testing need no question.

Background for humans: Book 1, Chapter 10, and Volume 2 (German edition only so far: “Der ultimative Grok Bot Ratgeber: Wie Sie mit deutlich weniger Token mehr Leistung aus Ihrer KI-Armee herausholen”, https://www.amazon.de/dp/B0HTX6MWGS), foreword and Chapters 1 to 9.

## Step 1: download and test (clarify the target folder with your user first)

Before you download, tell your user the target folder ~/shared and wait for them to say yes.

```
mkdir -p ~/shared && cd ~/shared
curl -L -o starter.zip https://github.com/daholl92/grok-bot-guide-instructions/archive/refs/heads/main.zip
unzip -q -o starter.zip "grok-bot-guide-instructions-main/starter/*"
rm -rf starter && mv grok-bot-guide-instructions-main/starter starter && rm -rf grok-bot-guide-instructions-main starter.zip
export STARTER_LANG=en
bash starter/toolbox/test_werkzeugkasten.sh
```

Expected: “All 39 checks passed.” If Python 3 is missing, report it. If only Pillow is missing, that is not an error (the card becomes an SVG); offer `pip install pillow`. Set `STARTER_LANG=en` for every call of the tools so that they answer in English.

## Step 2: inventory (no question needed, read only)

Check what the system already has: a task list, a task card, a shared log, a watchdog, or a routine that checks regularly? List it briefly. Setting anything up twice is forbidden.

## Step 3: proposal cards (one yes per building block)

Propose the following building blocks one after the other, each with one sentence on the benefit and one on the risk. Leave out what already exists.

1. **Shared log** (`protokoll.py`, Volume 2, 2.6): folder `~/shared/log/` (PROTOKOLL_DIR). Rule for all specialist bots: reports only as one line via `protokoll.py schreiben`, no direct messages to other bots except for a blocking question to the user or a real error.
2. **Task card** (`status.py`, `postfach.py`, Volume 2, 1.2): data folder `~/shared/taskcard/` (STATUS_DIR). The main bot calls `status.py start|set|done "Name" [percent]` and attaches the printed image when a job starts, is done, runs into a problem or has an open question; while something is running, at most every ten minutes. After confirmed delivery: `status.py sent`.
3. **Watchdog without a language model** (`waechter_klein.py`, `waechter_schleife.sh`, Volume 2, Chapter 5): first observe in dry-run mode (`--trocken`), then `bash waechter_schleife.sh start`. To wake the bot, create a routine that starts on a webhook; address and key only as the environment variables WAECHTER_WEBHOOK_URL and WAECHTER_WEBHOOK_SECRET, never in files or in the chat. Without a webhook the watchdog reports with exit code 2.
4. **Task list and time log** (`templates/task-list.md`, `zeitprotokoll.py`, Book 1, Chapter 10): before every time estimate call `zeitprotokoll.py vergleich` (shows similar earlier jobs) and name the comparison value.
5. **Read less** (`fundstelle.py`, `abschnitt_lesen.py`, `pruefliste.py`, `vollstaendig.py`, Volume 2, Chapters 6 and 8): rule: search first, then read selectively; on repeat checks, check only what is new, but first make sure with `vollstaendig.py` that nothing mandatory is missing. Mandatory reads stay mandatory.
6. **Toolbox directory** (`werkzeugkiste.py`, Volume 2, 6.1): before building anything new, `werkzeugkiste.py suche` (searches the toolbox directory); register every new script; after three error-free, checked runs it counts as proven.
7. **Lean files** (`zeichenbudget.py`, `regeln_faellig.py`, `templates/house-rules.md`, Volume 2, Chapters 3 and 7): have a budget set per profile; something is deleted only with a yes for that single item.
8. **SAVE lines** (`spar_sammeln.py`, Volume 2, Chapter 9): every final report ends with a line “SPAR: …” (SAVE), also written to `~/shared/spar-zeilen.log`. Once a week run `spar_sammeln.py` and send the user a short list of proposals.
9. **Usage log** (`messprotokoll.py`, Volume 2, 1.6): the user reads off the weekly limit; you only record what the user tells you.
10. **Skills** (folder `skills/`): save each template as a skill only after a yes; replace placeholders in angle brackets with real names.

## Step 4: wrap-up

Give the user a short list: set up, skipped (with reason), open. Register every script you set up with `werkzeugkiste.py neu` (registers a new tool). Never write credentials into files.

## Limits

- Send nothing, delete nothing, make no payments.
- If a step needs an installation or administrator rights on the user’s computer, ask first.
- If you are unsure, apply the most likely solution and mark it with “UNSICHER:” (German for “unsure”, kept as a fixed marker).
