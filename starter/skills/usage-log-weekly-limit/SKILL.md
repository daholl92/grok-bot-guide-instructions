---
name: usage-log-weekly-limit
description: Keeps a uniform usage log for the weekly limit (status before and after larger jobs, one change at a time, know the noise) so that savings are checked against your own values. Use when usage is to be measured or compared, when a measure should take effect, when a larger job starts or ends, or when someone asks what a job costs.
license: MIT
compatibility: Any system that shows a weekly limit or budget in percent. Only a text file is needed.
metadata:
  version: "1.0"
  language: en
---

# Usage log for the weekly limit

One measured line is worth more than any estimate. Bots estimate effort badly; they can’t see their own usage. Without a baseline you can’t see an effect. With the starter: `messprotokoll.py`.

## When this skill applies (if → then)

| If … | then … |
|---|---|
| a larger job starts | “Start” line with the weekly-limit status |
| the job ends | “End” line with the status |
| once a week (fixed day) | “Weekly” line |
| something special runs in parallel | “Event” line with a note |
| you introduce a saving measure | “Change” line, measure before and after |
| someone asks “what will this cost?” | answer from your own lines for similar jobs, not from an estimate |
| a job will probably stay under about one percentage point | don’t measure it alone; group similar jobs or use the weekly status |

## Format

`<DATE>;<TIME>;<TYPE>;<STATUS_PERCENT>;<NOTE>` — the bot enters the time itself; the human gives the status, because the bot can’t see it.

## Three rules

1. **One job at a time.** During parallel work a line measures the whole system; note any parallel work.
2. **Compare like with like.** Jobs of the same kind and similar size.
3. **One change at a time.**

## Noise

The display has few decimals and rises even without your doing, because routines and other bots keep running. Measure a quiet period once to see the fluctuation. A difference smaller than that is no effect.

## Steps

1. Create the file once and store the rule with the main bot.
2. Put the status into your messages: “Start <JOB>. Note first: weekly limit <STATUS> %.”
3. Collect baseline values for at least one normal week before changing anything.
4. Introduce one measure, write the “Change” line, then measure a comparable week.
5. Evaluate: a clear difference larger than the noise? Keep it. Otherwise undo it or keep watching.

## Limits

- What one percentage point means in tokens can change. Compare only values you measured yourself under similar conditions and close in time.
- The log measures the whole account, not single bots.
