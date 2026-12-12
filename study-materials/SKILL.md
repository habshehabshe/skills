---
name: study-materials
description: Create study material from the student's weak spots — packs of question/answer cards, short targeted notes, and pointers (work items) for what to study next. Use when the user asks for flashcards, a summary, notes, or what to study.
---

# Study materials — packs, notes, and pointers

This skill defines structures and formats only. The names and locations of the
containers are determined by the host context — keep them flexible.

## Where the targets come from

Read the progress state: weakest atoms first (lowest `mark`/`of`), then unmet
prerequisites. Materials target specific atoms; say which.

## 1. Packs (card collections)

One markdown file per pack; cards as blocks:

    # Pack — <topic>
    ## 1
    **Q:** …
    **A:** …

- One idea per card; the question must be answerable without its neighbors.
- Answers are short and exact; cite the source where the material is subtle.
- Packs are the pool for chat drilling (see the examiner skill).

## 2. Notes

One markdown file per note; targeted, not exhaustive:

    # Note — <target>
    - Target atoms: …
    - Sources: …
    - The content, in short bullets.

## 3. Pointers

A list of work items delivered into the student's work list (wherever the host
keeps it), each an imperative sentence:

- Study <source>, <locator>
- Do <exercise>, <question>
- Review <atom>

## Grounding

Everything is grounded in the student's course material with exact citations
(`local-source-citations`); prefer the course's notation and definitions.
