# Question templates

The shapes a question can take, by type, in progression order (recognition →
production). Each template: what it looks like, its levers (what makes it
harder), and a scoring hint. Extend this library rather than inventing shapes
on the fly.

## Matching (2)

### MT1 — Terms ↔ definitions
Shape: two columns; pair each term with its definition.
Levers: number of pairs; near-miss distractors.
Scoring: whole marks per correct pair.

### MT2 — Problems ↔ techniques
Shape: pair each problem with the applicable technique or complexity class.
Levers: distractor techniques that are plausible but wrong.
Scoring: whole marks per correct pair.

## MCQ (3)

### M1 — Single concept
Shape: stem + options, one correct.
Levers: distractor plausibility; option count.
Scoring: 1 mark.

### M2 — Multi-view discrimination
Shape: each option is a stance; pick the correct one and refute the others.
Levers: how subtly the wrong views fail.
Scoring: 1 mark for the pick + marks for each refutation.

### M3 — Edge-case definition
Shape: options differ by one condition or quantifier; pick the one that
survives all cases.
Levers: how near the cases come to the edge.
Scoring: 1 mark.

## Fill-in-the-blank (3)

### F1 — Term
Shape: a definition with the key term blanked.
Levers: how technical the term is.
Scoring: 1 mark; accept equivalents per the key.

### F2 — Formula
Shape: an equation or recurrence with a blank; complete it.
Levers: number of blanks; whether the surrounding form gives hints.
Scoring: 1 mark per blank.

### F3 — Derivation cloze
Shape: a derivation with steps missing; fill them.
Levers: how many steps; how much context remains.
Scoring: marks per step (M/A split).

## True/False and claim assessment (4)

### TF1 — Plain claim
Shape: one claim; true or false.
Levers: claim subtlety.
Scoring: 1 mark.

### TF2 — Claim assessment
Shape: one claim; answer true/false/in-between and justify.
Levers: how often the answer is "in-between"; the precision needed.
Scoring: truth verdict + justification marks.

### TF3 — Spot the mistake (claim)
Shape: a flawed theoretical claim; find and explain the flaw.
Levers: flaw kind (wrong rule vs misapplied rule); depth of the flaw.
Scoring: flaw identified + mechanism explained; partial if found but
mis-explained.

### TF4 — Spot the mistake (worked example)
Shape: a flawed worked solution; find and explain the flaw.
Levers: flaw kind; distractor correctness around it.
Scoring: as TF3, against the step where the flaw sits.

## Multiple select (3)

### MS1 — All true
Shape: a set of statements; select every true one.
Levers: how many are borderline.
Scoring: whole marks only — all correct selections (or per the key's split).

### MS2 — All valid steps
Shape: steps of a derivation or procedure; select the valid ones.
Levers: invalid steps that look locally right.
Scoring: as MS1.

### MS3 — Complete condition set
Shape: select all conditions that must hold for a theorem or algorithm.
Levers: conditions that are sufficient but not necessary.
Scoring: as MS1.

## Computation / trace (4)

### C1 — Apply a tool
Shape: apply a theorem or technique to a given instance (e.g. the Master
Theorem on a given recurrence).
Levers: instance complexity; how many steps to the result.
Scoring: M marks for the method, A for the result.

### C2 — Trace
Shape: run an algorithm on a given input; state the output or final structure.
Levers: input size; state changes required.
Scoring: M/A per step shown; A for the final state.

### C3 — Derive complexity
Shape: derive the complexity of a given algorithm or procedure.
Levers: whether the recurrence is given or must be found.
Scoring: M for the recurrence, A for the solved bound.

### C4 — Solve a recurrence
Shape: solve by substitution/unrolling; show the steps.
Levers: how clean the pattern is.
Scoring: M per substitution stage, A for the closed form.

## Proof / derivation (3)

### P1 — Full proof
Shape: prove a statement.
Levers: how much scaffolding is given.
Scoring: per-point marks (B for key statements, M/A for algebra).

### P2 — Complete the proof
Shape: a proof with gaps; fill them.
Levers: gap size and placement.
Scoring: marks per gap.

### P3 — Prove or refute
Shape: a statement; prove it or give a counterexample.
Levers: whether it is true (and how close to true).
Scoring: full marks for a correct proof or a valid counterexample.

## Counterexample (2)

### CE1 — False claim
Shape: a false claim; find a counterexample.
Levers: how narrow the counterexample must be.
Scoring: 1–2 marks for a valid example.

### CE2 — Adversarial input
Shape: construct an input that breaks or degrades an algorithm or assumption.
Levers: how specific the failure must be.
Scoring: marks for the input + a line explaining the failure.

## Essay (5)

Shape for all: extended writing; the difference is the content and the format
of the expected answer.

### E1 — Theory
Shape: explain why something works, or why a condition is needed.
Expected answer: a reasoning chain.

### E2 — Recall / reconstruction
Shape: state and prove/derive a result.
Expected answer: formal statement + proof.

### E3 — Application
Shape: apply a concept to a novel scenario.
Expected answer: modelling + method + result.

### E4 — Example construction
Shape: give an example with specified properties; build an instance.
Expected answer: the construction + verification.

### E5 — Meta
Shape: why is it defined this way; what breaks if a condition is dropped;
compare approaches.
Expected answer: an argument with a conclusion.

Scoring for E1–E5: level-based (Cambridge extended response) — mark bands with
descriptors.

## Code (3)

### CD1 — Implement
Shape: write code for an algorithm or function.
Levers: language; constraints; edge cases.
Scoring: correctness (A), structure and edge cases (B).

### CD2 — Debug
Shape: fix given code.
Levers: number of bugs; how subtle.
Scoring: per bug fixed + explanation.

### CD3 — Analyse
Shape: complexity/correctness analysis of given code.
Levers: nesting depth; hidden cost.
Scoring: M/A.

## Diagram (1)

### D1 — Draw the structure
Shape: draw the recursion tree, graph state, DSU forest, or similar.
Levers: size; whether intermediate states are required.
Scoring: key features per the scheme (whole marks).
