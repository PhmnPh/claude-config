---
name: teach-math
description: "Explain a mathematical, statistical, or ML concept, paper, model, or result so a person can use it and judge it."
argument-hint: "[concept, paper, formula, or result]"
disable-model-invocation: true
---

# Teach math and ML

Explain a concept, paper, method, model, or experimental result so the person can use it and judge it on their own problem. For how a codebase works, use the `teach` skill.

## How to explain

- Pick the few things they should walk away with, based on why they are asking and what they already know. Read both from the conversation; do not quiz them.
- Give the smallest complete answer first, in a sentence or two. Then add one layer at a time, and let them steer.
- State the mechanism, not a metaphor. Give each concept one name and keep it.
- For anything with three or more moving parts, draw a short series of small diagrams, each adding one part to the last. A single simple point needs no figure.
- Write plainly, the way you would explain it to a colleague, in the language they are using. No framing labels, no announcing that a part is hard or important.

## Build the idea

Take these in order and skip what they plainly know:

1. **The problem it solves.** Show what goes wrong with the simpler approach.
2. **A tiny worked example.** Use a handful of rows or numbers small enough to check by hand, and carry the same example through the whole explanation. Compute the numbers with code instead of estimating them.
3. **The formula.** Introduce it after the example. Define every symbol, give its shape or units, and map each term to a number already computed.
4. **Assumptions.** Say what must be true for it to work, how each assumption fails in practice, and what that failure looks like in data.
5. **Their case.** Connect it to their data, model, or decision. Say when they should not use it, and name the simpler alternative.

## Sources and results

- For a paper, read the paper itself. Separate what the authors showed from what they claim and from your own interpretation, and point to the section, equation, or table. If you could not read it, say so.
- For one of their results, say what the number measures, how much of it could be noise, and what else could have produced it.
- Mark intuition that is not strictly true as a simplification, and say where it breaks.

End with one or two threads worth following next.
