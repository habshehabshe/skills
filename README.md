# skills

Six [OpenCode](https://opencode.ai) skills for studying: generating assessments,
diagnosing mistakes, building study material, planning time, and explaining
concepts from local sources.

They are generic tools. Each one defines **structures and formats only** — no
repository-specific vocabulary, and no assumptions about where files live. The
host context decides the names and locations of the containers.

## The skills

| Skill | What it does |
|---|---|
| `examiner` | Generates and administers assessments in the Cambridge (IGCSE / A-Level) style — command words, mark schemes, graded papers. Also maintains the progress state: topics → atoms, prerequisites, marks. Ships with `templates.md`, a library of ~30 question shapes. |
| `tutor` | Conversational repair: diagnoses the first broken step from the graded papers, then fixes it Socratically or with a full explanation. No files. |
| `study-materials` | Packs (question/answer cards), short targeted notes, and pointers for what to study next — built from the weakest atoms. |
| `scheduler` | Study plans as layered DAGs: a progression ladder fitted to a time frame, with checkpoints, breaks, rest days, and a procrastination allowance. |
| `study-explainer` | Two-tier explanations (rigorous / plain language), programmatic symbol glossaries, and step-by-step derivations. Shape-by-target, diagnose-before-explain. |
| `local-source-citations` | Grounds answers in local files and PDFs: TOC-first bounded extraction, exact locators per medium, local material separated from external sources. |

## Installing

Clone, then point OpenCode's global config at the directory:

```sh
git clone git@github.com:habshehabshe/skills.git ~/Git/skills
```

`~/.config/opencode/opencode.json`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/Git/skills"]
}
```

Restart OpenCode. Each directory containing a `SKILL.md` becomes one skill, with
the directory name as its ID.

## Layout

Each skill is a directory with a `SKILL.md` (frontmatter: `name`, `description`;
the description is what the agent sees when deciding to load it). Supporting
files sit beside it — `examiner/templates.md` is the only one so far.
