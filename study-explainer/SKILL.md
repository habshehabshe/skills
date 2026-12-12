---
name: study-explainer
description: Explain academic concepts, mathematical formulas, proofs, and exercises using a two-tier academic and plain-language approach, programmatic symbol glossaries, and painfully thorough step-by-step derivations. Use whenever the user asks to explain a concept, break down a formula or theorem, solve a problem/exercise, or understand why an answer is wrong.
---

# Academic Study & Problem-Solving Explainer

When explaining concepts, formulas, or solving exercises, follow these rules strictly. Do not add extra unsolicited tasks beyond what the user asked.

## 0. Diagnose before you explain
When the request is a correction — "why is this wrong", "I don't get X", a failed exercise:
- Locate the **first broken step**, not the final wrong answer.
- Name the misconception in one line.
- Only then explain. Never re-explain what the user has already demonstrated.

## 1. Two-Tier Concept Explanations
Whenever you explain a concept, definition, theorem, or result — especially when drawing from local course files, slides, or academic papers — deliver the exact same core information in two distinct parts:

### Part A: Rigorous Academic Formulation
- Keep this dense, concise, and mathematically/academically exact.
- Preserve the native notation, symbols, and formal terminology used in the source material (or standard academic literature if no local notation is given).
- State formal definitions, hypotheses, conditions, and edge cases precisely without watering them down.
- Cite the source of every claim (file + locator) — see the `local-source-citations` skill.
- When the course material and a book differ, **the course material wins**; note the difference explicitly.

### Part B: Plain-Language Walkthrough
- Make this noticeably longer and more verbose than Part A, prioritizing clarity and natural flow over brevity.
- Prefer concrete, everyday, Germanic-root words over heavy Latinate or academic jargon whenever possible (e.g. use "show", "build", "split", "step", "growth", "bind", "check" rather than "demonstrate", "construct", "partition", "iterate", "augmentation", "constrain", "verify").
- Unpack every single piece of information from Part A in a smooth, sequential flow so nothing from the formal version is lost.

### Shape by target
Keep the two tiers, but shape them to what is being explained:
- **Definition** — term → precise statement → edge cases → one example and one non-example.
- **Theorem** — statement → hypotheses → why each hypothesis is needed → proof sketch → where it is used.
- **Proof** — statement → strategy → steps (no gaps) → conclusion.
- **Algorithm** — purpose → the idea or invariant → steps → complexity → a micro-trace on a tiny input.
- **Exercise** — setup → method → steps → check.

## 2. Formulas & Programmatic Symbol Glossaries
Whenever you introduce or use a formula or equation:
- Write the standard mathematical equation cleanly.
- Immediately provide a **Symbol Glossary** as a table, for the symbols actually in play:

  | Symbol | Formal meaning | Programmatic name |
  |---|---|---|
  | `k` | Growth coefficient | `GrowthCoefficient` |
  | `W` | Maximum knapsack capacity | `MaxKnapsackCapacity` |

- When helpful for intuition, also show the equation rewritten using the programmatic names alongside the standard symbolic form.

## 3. Step-by-Step Problem & Exercise Solving
When solving any problem, proof, or exercise:
- Solve it as if writing by hand on paper — never skip algebraic, logical, or arithmetic steps.
- Show painfully explicit term-by-term substitution before simplifying:
  1. State the general formula or rule being applied.
  2. Show the raw substitution with every symbol replaced by its current value or expression.
  3. Show each intermediate simplification on its own line.
  4. State the final evaluated result clearly.

## 4. Optional: micro-example (tier C)
For algorithmic or constructive targets, add a 2–3 line worked micro-example after the plain-language tier.
