---
name: research-before-building
description: Makes the bot search GitHub, PyPI, npm and the web briefly before every new script or tool, then decide whether to adopt, adapt or build. Use when a bot is to write a script, converter, check or tool, when a task sounds like a solved problem, or when the same manual work comes up a second time.
license: MIT
compatibility: Needs web search and file access; any runtime for scripts.
metadata:
  version: "1.0"
  language: en
---

# Research before building

What needs no intelligence should not use language-model tokens. An existing tool or a small script handles recurring work with less usage and more consistently. Before the bot builds one, it briefly checks whether it already exists.

## When this skill applies (if → then)

| If … | then … |
|---|---|
| the bot is to write a script or tool | search first (steps below), then decide |
| the task sounds like “surely this exists” (converting, comparing, checking, merging) | search first |
| the task is one-off and very small (a few lines) | exception: just do it, but don’t build it as a permanent solution |
| the same manual work comes up a second time | turn the one-off script into a template |
| the task needs real thinking (judging, wording) | leave it to the model |
| no hit is usable | build it yourself and note briefly why |

## Steps

1. **The need in one sentence.** What goes in, what comes out, which limits (language, license, no installation)?
2. **Search**, in this order, briefly each: your own work folder; the documentation of the system or the programming language (standard library); GitHub; package registries (PyPI, npm); a general web search for models and pitfalls.
3. **Assess** (at most three candidates): last maintained (within about a year), adoption, license, number of dependencies, known security issues, does it fit without much rework?
4. **Decide:** adopt, adapt, combine two or three small parts, or build it yourself (give a short reason).
5. **Check before use:** trustworthy source? License allows use? It must not send anything out or read credentials beyond its purpose. Test on copies first.
6. **Record:** one line in the log: need, source, decision, date. With the starter: `werkzeugkiste.py neu`.

## Job for the bot (template)

> I need <TASK>. Before you build anything: search briefly (at most ten minutes) on GitHub, PyPI/npm and the web for a tool. Give me up to three hits with link, maintenance status and license, and your recommendation (adopt, adapt or build). Wait for my approval before you install anything.

## Rules

- A script for just this one case stays the exception. If the case repeats, it becomes a template.
- Whether a tool pays off depends on effort versus repetition (break-even; `break_even.py` in the starter).
- Never run third-party code unchecked or with rights it doesn’t need.
- If the bot can’t read a page, it says so instead of guessing.

## Limits

Searching uses tokens too. Keep it short and record the result so the next task doesn’t start from scratch.
