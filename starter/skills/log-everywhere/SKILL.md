---
name: log-everywhere
description: Replaces bot-to-bot messages with one line in a shared log file that the main bot reads only when needed. Use when several bots work together, when a specialist bot wants to report (start, progress, done, error, question), when the main bot is woken constantly, or when bot-to-bot messages make up a large share of usage.
license: MIT
compatibility: Any agent system with file access. No dependencies.
metadata:
  version: "1.0"
  language: en
---

# Log everywhere

Every message to a bot wakes it. On every wake-up it reads its profile, its skill list and its history, although it only needs to learn one line. Better: specialist bots write one line into a shared log. The human reads only the main bot’s chat; the main bot reads the log when it needs it. With the starter: `protokoll.py` and `postfach.py`.

## When this skill applies (if → then)

| If … | then … |
|---|---|
| a specialist bot starts a job | a START line in the log, no message to the main bot |
| there is an interim status | a FORTSCHRITT (progress) line only when needed; avoid 25/50/75 % reports |
| the job is done | a FERTIG (done) line with result or file pointer; wake once if agreed |
| an error or question blocks progress | a FEHLER (error) or FRAGE (question) line and wake once |
| the main bot wants the status | read the log from the read mark, not the bot chats |
| the human asks a question | the main bot answers from the log; the specialist bots are not asked |

## Line format

`#<NO> <TIMESTAMP> <BOT_NAME> | <TYPE> <TEXT>` — append only, never edit. Long content goes into a file; the line names only place and name. Volume 2 orders the same details as: time | bot | job | type | status % | result.

## Steps

1. **Create the file.** With several bots, one file per bot plus a collection file so simultaneous writes don’t collide.
2. **Rule in the profiles:** “Report start, done, error and question as one line in the log. Don’t write to the main bot directly, except for FRAGE or FEHLER.”
3. **Main-bot rule:** “Read the log only from the read mark. Remember the last number read.”
4. **Wake rule.** A line wakes nobody. Wake only on agreed events (e.g. FERTIG, FEHLER, FRAGE); several events in one cycle make one message. The watchdog `waechter_klein.py` does this without a language model.
5. **Bundle.** One “done, here is the result” instead of several interim reports.
6. **Check** after a week: how many wake-ups, how many were needed?

## Limits

- The log doesn’t replace decision questions to the human; those belong in the main bot’s chat.
- Credentials never go into the log.
