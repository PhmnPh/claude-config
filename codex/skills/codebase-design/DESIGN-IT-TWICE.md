# Design It Twice

When the user wants to explore alternative interfaces for a chosen deepening candidate, compare meaningfully different designs. Based on "Design It Twice" (Ousterhout): considering alternatives can reveal weaknesses in the first idea. Independent agents are optional.

Uses the vocabulary in [SKILL.md](SKILL.md): **module**, **interface**, **seam**, **adapter**, **leverage**.

## Process

### 1. Frame the problem space

Briefly explain the problem space for the chosen candidate:

- The constraints any new interface would need to satisfy
- The dependencies it would rely on, and which category they fall into (see [DEEPENING.md](DEEPENING.md))
- A rough illustrative code sketch to ground the constraints, not a proposal, just a way to make the constraints concrete

Show this to the user, then proceed to Step 2 unless a material requirement is unresolved.

### 2. Develop alternatives

For a small design decision, develop the alternatives yourself. For a substantial decision, independent proposals can be useful if agent slots and budget are available. Choose enough alternatives to expose the actual tradeoff; there is no fixed agent count. Each proposal should explore a meaningfully different interface without inventing unnecessary complexity.

If delegating, give each agent a bounded technical brief (file paths, coupling details, relevant dependencies from [DEEPENING.md](DEEPENING.md), what sits behind the seam), an output format, and a stop condition. Agents are read-only and must not delegate further. Possible design constraints include:

- "Minimize the interface while covering the required behavior."
- "Support the documented extension needs without speculative generalization."
- "Optimise for the most common caller: make the default case trivial."
- "Explore ports and adapters where cross-module dependencies warrant them."

Include both [SKILL.md](SKILL.md) vocabulary and CONTEXT.md vocabulary in the brief so each sub-agent names things consistently with the architecture language and the project's domain language.

Each proposal includes:

1. Interface (types, methods, params, plus invariants, ordering, error modes)
2. Usage example showing how callers use it
3. What the implementation hides behind the seam
4. Dependency strategy and adapters (see [DEEPENING.md](DEEPENING.md))
5. Trade-offs: where leverage is high, where it's thin

### 3. Present and compare

Present designs sequentially so the user can absorb each one, then compare them in prose. Contrast by **depth** (leverage at the interface), **locality** (where change concentrates), and **seam placement**.

After comparing, give your own recommendation: which design you think is strongest and why. If elements from different designs would combine well, propose a hybrid. Be opinionated: the user wants a strong read, not a menu.
