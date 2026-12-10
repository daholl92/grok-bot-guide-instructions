# David Hollmer – The Ultimate Grok Bot Guide: Instructions and Optimization Packages

By David Hollmer. This collection belongs to the book “The Ultimate Grok Bot Guide: How to Put a Whole AI Army to Work for You – Effortlessly” (Book 1). It contains every copyable instruction from the book and three optimization packages that let your Grok Bot pick what is useful for you.

Web page to copy from: https://daholl92.github.io/grok-bot-guide-instructions/

## The books

- “The Ultimate Grok Bot Guide: How to Put a Whole AI Army to Work for You – Effortlessly”: [view the book on Amazon](https://www.amazon.com/dp/B0HNSMS16C)
- Volume 2 on saving tokens (German edition only so far): “Der ultimative Grok Bot Ratgeber: Wie Sie mit deutlich weniger Token mehr Leistung aus Ihrer KI-Armee herausholen”: [view on Amazon.de](https://www.amazon.de/dp/B0HTX6MWGS)

## How to proceed

1. **Your first bot.** Set it up and give it a first real task (Book 1, Chapter 3).
2. **Clear instructions.** Good instructions in five elements and the first tests (Book 1, Chapter 4).
3. **Several bots and lasting rules.** Lead bots, sub-bots, house rules (Book 1, Chapters 5 and 6).
4. **Keeping track.** Task list, task card, time estimates (Book 1, Chapter 10).
5. **The starter pack.** Basic rules, three packages and the toolbox in the folder [starter/](starter/README.md).

## Quick start: your bot makes the selection

Tell your bot this sentence:

> Read https://daholl92.github.io/grok-bot-guide-instructions/BOT-START.md and work through the Lean package for me. First check what my system already has, choose yourself what is useful to me, and then give me well-explained proposal cards one after the other. Don't set up anything without my yes.

Replace “Lean” with “Medium” or “Comprehensive” if you want another package. For the whole starter pack (basic rules, a package and the toolbox):

> Read https://daholl92.github.io/grok-bot-guide-instructions/starter/SETUP.md and set up the starter pack for me. First check what my system already has, and then give me proposal cards one after the other. Don’t set up anything without my yes.

Note for the bot: If your human says “Starter Pack”, propose only the building block “Basic Rules: Safety and Reliability”, on its own proposal card. If they say “starter”, follow [starter/SETUP.md](starter/SETUP.md); the order is given there: basic rules, package question, toolbox. If they say “the best”, recommend Comprehensive and still ask the package question.

Here is how it works: The bot first checks its own system, selects what could be useful, and gives you well-explained proposal cards with “Yes”, “No” or “Later”. Without your approval it sets up nothing.

## The three packages

| Package | Contents | Building blocks |
|---|---|---|
| [Lean](pakete/lean.md) | only the essentials: the basic rules for safety and reliability and a few building blocks with big benefit and small risk | up to 4 |
| [Medium](pakete/medium.md) | a fairly thorough optimization, contains Lean | up to 10 |
| [Comprehensive](pakete/comprehensive.md) | everything sensible, contains Medium and Lean, then further suggestions | up to 35 |

The bot proposes only what fits your system. In addition there are 25 examples, counterexamples and exercises from the book that are in no package and exist only for understanding. The English edition currently covers Book 1 only.

## Read the book anyway

Even with a package, it pays to read the relevant book each time. The package saves you the work, but not the understanding: the book explains why a rule helps, where it does not fit, and how to weigh effort against benefit.

That way you make better decisions on every proposal card, now and later, when your system changes and new questions about economy, efficiency and quality come up. If you only say “yes” without knowing why, you will hardly be able to maintain the optimization later. Each card therefore names the place in the book where you find the background.

## Layout of this repository

| Path | Contents |
|---|---|
| [starter/](starter/README.md) | Starter pack: toolbox (scripts with self-test), templates, skills, setup instructions for the bot |
| [BOT-START.md](BOT-START.md) | Entry point for bots: procedure, card format, safety rules |
| [pakete/](pakete/README.md) | the three package lists |
| [bausteine/](bausteine/README.md) | every building block as its own file, sorted by category |
| [bausteine.json](bausteine.json) | all building blocks with package, benefit, effort and risk, machine-readable |
| index.html | the web page to copy from, with every instruction from Book 1 |

Every building block has a fixed ID (for example `b1-k4-7`). With this ID you also reach it on the web page: `https://daholl92.github.io/grok-bot-guide-instructions/#b1-k4-7`.

## Notes

- The division into packages is a suggestion. It is not tailored to every system, which is why the bot checks what you already have first.
- Please do not copy the whole page into a chat at once. That uses a lot of allowance, and most instructions fit only one particular situation.
- Scripts in the starter folder: MIT license. [Legal notice (Impressum)](https://www.derletzteschliff.de/impressum/). This page uses no cookies, no tracking, and no external services.
