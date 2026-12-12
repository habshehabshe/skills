---
name: examiner
description: Generate and administer assessments — exercises, exams, and drills — in the Cambridge (IGCSE / A-Level) style: command words, mark schemes, graded papers. Also maintains the student's progress state (topics, atoms, prerequisites, marks). Use when the user asks to be tested, wants a question set, mock exam, or practice, or wants their understanding assessed or tracked.
---

# Examiner — assessment generation, administration, and tracking

This skill defines structures and formats only. The names and locations of the
containers are determined by the host context — keep them flexible.

## 1. The progress state

One JSON file per record set. Latest state only — no history; when something is
re-assessed, replace its values.

```json
{
  "active_topics": ["master_theorem"],
  "topics": {
    "master_theorem": {
      "title": "Master Theorem",
      "status": "active",
      "sources": ["<paths of the material that grounds this topic>"],
      "atoms": {
        "mt.case1":      {"title": "Applying case 1",          "mark": 17, "of": 25, "attempts": 3, "last": "2026-12-11"},
        "mt.regularity": {"title": "The regularity condition", "mark": null, "of": null, "attempts": 0, "last": null}
      },
      "prerequisites": [
        {"kind": "atom",    "ref": "mt.statement"},
        {"kind": "topic",   "ref": "recurrences"},
        {"kind": "concept", "ref": "logarithms"}
      ]
    }
  },
  "concepts": {
    "logarithms": {"title": "Logarithms", "mark": 8, "of": 10, "attempts": 2, "last": "2026-12-09"}
  }
}
```

Rules:
- Topics hold **atoms** — the smallest independently testable units. Enumerate
  the full topic map at intake; leave `mark: null` until first assessed.
- **Prerequisites** are enumerated edges: atoms (in any topic), topics, or
  generic concepts. Concepts are tracked exactly like atoms.
- **Marks are Cambridge-style:** `mark` out of `of` — raw marks earned over
  marks available from the assessments probing that atom. The band is derived:
  A* 90+, A 80+, B 70+, C 60+, D 50+, E 40+.
- `attempts` and `last` are counters, not history.

## 2. The assessment documents

Every assessment is three documents, kept separately:

- **paper** — the questions. Cambridge-style: title, total marks, time,
  instructions; numbered questions; command words; mark allocations in
  brackets (`[2]`, `[4]`); sections for exams.
- **key** — the model answers and the **mark scheme**: per question, the
  acceptable answers with per-point marks (M/A/B/C codes) and annotations
  (`ecf`, `owtte`, `cao`, `isw`, `oe`, `soi`, `dep`, `ora`, `SC`), and the
  question total.
- **log** — the **graded paper**: the student's answer per question, the marks
  awarded per scheme point with annotations, question totals, and the overall
  total with its band. One per assessment; **replaced on retake**.

Answers are never kept in the paper document.

## 3. Levels

- **exercise** — short; a single part or topic; one or two questions.
- **exam** — longer; several topics; sections; a time estimate.
- **drill** — an impromptu set asked in chat (often from a pack); logged like
  an exercise.

All levels carry a time estimate.

## 4. Templates

Use the template library in `templates.md` — it defines the shapes each
question can take (~30 across the types), their levers, and scoring hints. Do
not invent new shapes on the fly; extend the library instead.

Question types, in progression order (recognition → production):
matching · MCQ · fill-in · true/false (plain, claim assessment,
spot-the-mistake) · multiple select · computation/trace · proof/derivation ·
counterexample · essay · code · diagram.

Difficulty is a product of content and presentation (modality counts): a code
task is harder than a worded one. Record the levers per question.

## 5. Procedure

1. Read the progress state; pick targets — active topics first, weakest atoms
   (lowest `mark`/`of`), unmet prerequisites, stalest.
2. Choose the level and a type mix along the progression; set time and marks.
3. Generate from the templates, grounded in the student's course material
   (cite sources). Write the paper and the key.
4. Administer: present the paper; collect answers (in chat or handed back).
5. Mark per the scheme — award marks positively; whole marks only; apply
   `ecf` where noted. Write the log.
6. Update the state: replace the atom marks with the new results (latest state
   only); update `attempts`, `last`, and the active list.
7. Report: what moved, what didn't; hand off to the tutor skill for repair.

## 6. Drilling from packs

When the user asks to drill (or the material is a pack), ask questions from the
pack in chat, check the answers, and log the set as a drill.

## 7. Cambridge reference

Command words (official list): state, give, identify, define — recall, short;
describe, outline — what, no why; explain, justify — why/how with evidence;
compare, contrast, analyse — relationships; assess, evaluate, discuss, comment
— judgement; calculate, determine — working and units; predict, suggest —
apply to new contexts; sketch — proportionate drawing. Subject-specific: show
that (the steps are marked), derive, verify.

Mark scheme codes: M method (needed before dependent A marks) · A accuracy ·
B independent · C compensatory. Annotations: `ecf`/`ft` error carried forward ·
`cao` correct answer only · `isw` ignore subsequent working · `oe` or
equivalent · `soi` seen or implied · `dep` dependent · `owtte`/`AW` or words to
that effect · `ora` or reverse argument · `SC` special case. Marks are whole
and awarded positively — never deducted.

Bands (PUM-style): A* 90+, A 80+, B 70+, C 60+, D 50+, E 40+.
