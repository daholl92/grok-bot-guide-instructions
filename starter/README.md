# Starter pack: tools and templates for an economical bot system

This folder contains everything you can download to set up an economical bot system: small scripts that run without a language model, templates and skills. The scripts do what needs no language model: counting, comparing, searching, checking whether anything has happened. Your bots then read only what really needs judgment, and that saves tokens.

Why this works and how the parts fit together is explained in the books. Here you find only what you need for the setup.

- Book 1: “The Ultimate Grok Bot Guide: How to Put a Whole AI Army to Work for You – Effortlessly” ([on Amazon](https://www.amazon.com/dp/B0HNSMS16C))
- Volume 2 (German edition only so far: “Der ultimative Grok Bot Ratgeber: Wie Sie mit deutlich weniger Token mehr Leistung aus Ihrer KI-Armee herausholen”, https://www.amazon.de/dp/B0HTX6MWGS)

The tools and templates come from Volume 2. The section numbers below refer to that volume.

## How to set up the starter pack

You don’t have to program anything. Copy this sentence into the chat of your main bot:

> Read https://daholl92.github.io/grok-bot-guide-instructions/starter/SETUP.md and set up the starter pack for me. Show me before each step what you want to add, and don’t set up anything without my yes.

Your bot downloads the files, runs the self-test and then proposes, step by step, what it will set up.

## Tools (folder `toolbox/`)

All tools need only Python 3 (3.9 or later). For a PNG image of the task card you also need Pillow; without it you get an SVG. The tools speak English when `STARTER_LANG=en` is set. Self-test: `STARTER_LANG=en bash toolbox/test_werkzeugkasten.sh` (expected: “All 39 checks passed.”). The file names are German; the table says what each one does.

| Tool | Purpose | More on this |
|---|---|---|
| `status.py`, `karte.py` | Task card: a small image with all open jobs | Book 1, 10.2; Volume 2, 1.2 |
| `postfach.py`, `postfach_hook.py` | Bot mailbox: one line per report, updates the task card | Volume 2, 1.2 |
| `protokoll.py` | Shared text log (START, FORTSCHRITT = progress, FERTIG = done, FRAGE = question, FEHLER = error) with archive | Volume 2, 2.6 and 3.3 |
| `waechter_klein.py`, `waechter_schleife.sh` | Watchdog without a language model: reports stuck jobs, a due task card and important log lines; wakes the bot by webhook | Volume 2, 4.1 and 5.4 to 5.7 |
| `neu_im_ordner.py` | Checks without a language model whether anything new is in a folder (with dry-run mode) | Volume 2, 5.7 |
| `auftrag_bauen.py` | Builds a job from five parts and reports what is missing | Book 1, Chapter 4; Volume 2, 4.3 |
| `zeitprotokoll.py` | Records estimated and actual duration, finds comparable jobs | Book 1, Chapter 10 |
| `pruefliste.py` | Remembers paragraphs already checked; the next pass checks only what is new | Volume 2, 8.5 |
| `vollstaendig.py` | Lock against silent omission: is the reading plan complete? | Volume 2, 8.7 |
| `fundstelle.py` | Search instead of reading: hits with line number and context | Volume 2, 6.4 |
| `abschnitt_lesen.py` | Reads only the section of a skill that is needed | Volume 2, 3.5 and 7.6 |
| `werkzeugkiste.py` | Directory of all tools with trial runs and error log | Volume 2, 6.1 and 6.5 |
| `zeichenbudget.py` | Checks the length of profiles and memory against a budget | Volume 2, 3.3 and 7.7 |
| `regeln_faellig.py` | Finds rules whose review date has come | Volume 2, 7.4 |
| `messprotokoll.py` | Records the weekly limit and compares weeks | Volume 2, 1.6 and 5.7 |
| `break_even.py` | Does a tool pay off? A rough calculation with your own measurements | Volume 2, 6.6 |
| `spar_sammeln.py` | Collects the bots’ SAVE lines without a language model | Volume 2, 9.2 to 9.4 |

## Templates (folder `templates/`)

| File | Purpose | More on this |
|---|---|---|
| `task-list.md` | The task manager’s task list | Book 1, 10.1 |
| `house-rules.md` | House rules with hard rules and review dates | Book 1, Chapter 6; Volume 2, 7.4 |
| `cheat-sheet.md` | A cheat sheet per service | Volume 2, 6.5 |
| `handover-brief.md` | A short handover brief with pointers instead of content | Volume 2, 3.4 and 3.5 |
| `log-example.txt` | What the shared log looks like | Volume 2, 2.6 |

## Skills (folder `skills/`)

Ready-made skill templates your bot can save as skills: task card system, watchdog without a language model, log everywhere, long-term logs and memory, usage log for the weekly limit, research before building.

## Safety

- The scripts send nothing and delete nothing. The log is only archived, never deleted.
- A webhook address and its key never go into a file, a chat or a document, only into environment variables (`WAECHTER_WEBHOOK_URL`, `WAECHTER_WEBHOOK_SECRET`).
- All examples and test data are invented.

License: MIT.
