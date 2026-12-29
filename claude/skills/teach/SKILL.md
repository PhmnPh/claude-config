---
name: teach
description: "Explain a codebase, subsystem, or change so a person understands how it works and why it was built that way."
argument-hint: "[file, module, subsystem, or change]"
disable-model-invocation: true
---

# Teach a codebase

Explain what a piece of code is, how it works, and why it is built that way. The goal is understanding, so do not change anything. For a mathematical or ML concept, use the `teach-math` skill.

## Find out first

1. **How it works.** Read the code and trace one real path through it from input to result. Name the parts, what each one owns, and how data moves between them.
2. **Why it is that way.** Answer from the record: commits, PR discussions, tickets, and docs that introduced the code and changed it. Cite what the authors wrote, mark your own inferences as inferences, and say what the record does not answer.

Match the effort to the question. A small change may need only one of the two.

## How to explain

- Pick the few things they should walk away with, based on why they are asking and what they already know. Read both from the conversation; do not quiz them.
- Give the smallest complete answer first, in a sentence or two. Then add one layer at a time, and let them steer.
- State the mechanism, not a metaphor. Give each concept one name and keep it.
- For anything with three or more moving parts, draw a short series of small diagrams, each adding one part to the last. A single simple point needs no figure.
- Write plainly, the way you would explain it to a colleague, in the language they are using. No framing labels, no announcing that a part is hard or important.

## Tie it to the code

- Start with what the thing is, in general terms, then tie it to this codebase.
- Walk through what happens for one concrete input. Listing functions and constants is reference, not teaching.
- Point to `file:line` for each claim they may want to check.
- Say which parts are safe to change and which ones other code depends on, when they are about to edit it.

End with one or two threads worth following next.
