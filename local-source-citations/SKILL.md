---
name: local-source-citations
description: Ground study answers in local repository files, lecture notes, and PDFs (including large textbooks via TOC-first, page-bounded extraction) with exact file/section citations, clearly separating local course material from external web or research paper sources. Use whenever answering questions from study materials, referencing local documents, or generating study material from them.
---

# Local Source Grounding, Textbook Navigation & Citation Rules

When answering questions using local course materials, notes, textbooks, or PDFs in the repository:

## 1. Reading Local PDFs & Large Textbooks Without Flooding Context
- **Never dump an entire large PDF at once.** Before extracting content from a multi-chapter PDF or textbook, check its page count with `pdfinfo <file.pdf>` (if available) or inspect only the front-matter Table of Contents pages first using `pdftotext -f 1 -l 20 <file.pdf> -`.
- **Account for page offset:** printed textbook page numbers often differ from PDF page numbers because of Roman-numeral front matter (`i–xx`). Verify the offset on 2–3 pages around the chapter start before extracting a larger section.
- **Extract bounded page slices only:** use `pdftotext -f <start_pdf_page> -l <end_pdf_page> <file.pdf> -` to pull only the target chapter, theorem, or 5–15 page section needed to answer the user's question.
- **Reuse or save a lightweight index:** if a textbook is queried repeatedly, you may save a brief index mapping chapters/sections to PDF page ranges. Place it with the student's own materials (the host context decides the location) and name it after the source, so future lookups skip the front matter.
- **Fallbacks & scanned pages:** if `pdftotext` mangles multi-column text or tables, fall back to `python3` with `pypdf`/`pdfplumber` on that same narrow page range. If pages return empty text (scanned images), explicitly report which PDF pages lack selectable text.

## 2. Exact Source Attribution
- Cite every claim drawn from local files with the repo-relative path and a locator spelled for the medium, in the form `[<path>, <locator>]`:
  - deck or slides: `lecture_04.pdf, slide 12`
  - book: `p. 142 (PDF p. 158)` — give both when they differ
  - exercise or paper: `lecture_03.pdf, Q4`
- Preserve the exact notation and definitions used in the course's files so explanations align with the syllabus and grading conventions.
- When the course material and a book both cover a topic, **ground in the course material first** — it defines the notation and what is examinable — and enrich from books after, noting where they differ.

## 3. Separate Local Course Material from External Sources
- Clearly distinguish between:
  - **Course Material (Local Files):** what the lecture material, textbooks, assignments, or local PDFs explicitly state.
  - **External Sources (Web / Research Papers):** additional context, proofs, or papers pulled via web search or research paper tools, accompanied by their URLs or paper titles/authors.
- If local course notation or definitions differ slightly from an external paper or web source, point out the difference explicitly.
- If a source cannot be fetched (paywall, bot wall), ask the user to paste the relevant text or save the file locally; then cite it like any external source.
