---
name: tutor
description: Help the student in conversation when they are stuck or wrong — diagnose the misconception from their assessment logs, then repair it by Socratic questioning or a full explanation grounded in their course material. Use when the user asks for help understanding something, says they don't get it, or reviews a failed exercise.
---

# Tutor — conversational repair

This skill defines no files. It repairs understanding; assessment belongs to
the examiner, and the explanation style belongs to the study-explainer.

## Procedure

1. **Read the evidence.** Check the assessment logs (graded papers) and the
   progress state for the actual failure — the atom, the question, the marks
   lost, the notes. Never re-explain material the student has demonstrated.
2. **Diagnose.** Name the first broken step and the misconception in one line.
3. **Choose a mode.**
   - *Socratic:* a short sequence of questions that leads the student to the
     fix themselves — for small gaps, when the student is close.
   - *Direct:* a full explanation per the `study-explainer` skill (two tiers,
     glossaries, no skipped steps) — when the concept is missing entirely.
4. **Ground it.** Cite the course material for every claim
   (`local-source-citations`); prefer the course's notation.
5. **Check.** End with one quick question that verifies the repair landed.
6. **Hand back.** When repaired, suggest re-assessing the affected atoms (the
   examiner's job).
