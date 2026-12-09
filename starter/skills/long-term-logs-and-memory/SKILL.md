---
name: long-term-logs-and-memory
description: Separates memory (rules and facts only), a history log per bot and a shared log, and defines selective reading. Use when a bot runs long and often, when memory or profile grows, when a bot reads a lot on every call, or when the bot should know after a long pause what happened before.
license: MIT
compatibility: Any agent system with file access and a memory function. No dependencies.
metadata:
  version: "1.0"
  language: en
---

# Long-term logs and memory

A bot’s memory is read on every call. The bigger it is, the more every call costs, even the smallest. So: only what should always apply goes into memory. Everything that happened goes into a log that is read selectively.

## When this skill applies (if → then)

| If … | then … |
|---|---|
| something should apply permanently (rule, preference, fixed fact) | a short sentence in memory |
| something only describes what happened (status, interim result, dated decision) | a line in this bot’s history log |
| a report is meant for other bots or the main bot | a line in the shared log (see skill `log-everywhere`) |
| a bot wants to know what happened earlier | search selectively (keyword, date) and read from a read mark, don’t load everything |
| memory grows beyond about two screens | delete what is outdated; move details to topic files, memory stays an index |
| the bot is small and runs rarely | introduce none of this; a short memory is enough |

## Layout

```
<WORK_FOLDER>/
  logs/
    <BOT_NAME>.log      # this bot's history, append only
    SHARED.log          # reports between bots
  topics/
    <TOPIC>.md          # details that don't fit into memory
```

## Steps

1. **Sort.** Go through existing memory: rules and facts stay; history moves to the log; outdated items go.
2. **Create logs.** One file per bot plus the shared file. Line format: `#<NO> <TIMESTAMP> <BOT_NAME> | <TEXT>`. With the starter: `protokoll.py`.
3. **Writing rule.** After every finished job the bot writes one line: what, when, result, open points. No chat transcripts.
4. **Reading rule.** At start the bot reads only its memory. Earlier events it finds by keyword or reads the last lines from the read mark. Never the whole file when a search will do.
5. **Tidy up.** Every few weeks move old log lines to an archive file (`protokoll.py archivieren`) and check memory for currency; `zeichenbudget.py` shows its length.
6. **Check the effect** before and after with the usage log (skill `usage-log-weekly-limit`).

Test for every line in memory: would a new call in six months benefit from it? If not, it belongs in the log or gets deleted.

## Limits

- How much memory is loaded per call depends on the system. Check it in yours.
- Logs can contain confidential content. Never write credentials into them.
