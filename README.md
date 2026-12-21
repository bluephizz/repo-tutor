# repo-tutor

An agent skill that turns a coding assistant into an interactive, tree-structured tutor for an unfamiliar codebase.

Instead of dumping a file-by-file summary, it surveys the repo, calibrates to your background and goal, and walks you through a mental model one short turn at a time—backed by code citations, diagrams, prediction checks, and unlimited side branches.

## What it does

- **Surveys before teaching.** Reads manifests, entrypoints, tests, and git history, and records the commit hash it is teaching from.
- **Calibrates to you.** Asks a short set of 0–5 familiarity ratings (language, framework, domain, key libraries/patterns), your goal (own it end to end, contribute to one part, use it, or review it), and whether to keep lessons in chat only or also save them to files.
- **Teaches along a trunk (stations 0–8).** One idea per turn (~250–450 words plus a visual), following a single concrete example end to end and reusing it as new concepts appear.
- **Branches without losing the thread.** Any doubt, "why?", or zoom request opens a numbered branch (`2.a`, `2.a.i`, ...) with mechanism first, trade-offs second, and pointers to verify in code.
- **Labels claims by evidence.** Every claim about intent or behavior is tagged `[Code]`, `[Doc]`, `[History]`, `[Run]`, `[Inferred]`, or `[Unknown]`. Gaps in what the repo records are collected as questions for the original author instead of being filled with guesses.
- **Leaves the target repo untouched.** Runs exploratory commands in a temporary copy when needed and never edits project files unless you explicitly switch out of tutoring.

## Course trunk

| # | Station | Question it answers |
|---|---|---|
| 0 | Orientation | What is this for, and who or what uses it? |
| 1 | Boundaries and entrypoints | Where does control enter and leave? |
| 2 | Data flow and state | What happens to one real request, event, or input? |
| 3 | Architecture and patterns | How is it divided, and what depends on what? |
| 4 | Coding style and conventions | How would the author write the next function? |
| 5 | Library and design choices | Why these, and what was given up? |
| 6 | Workflows | How is it built, tested, configured, released, debugged? |
| 7 | Sharp edges and failure modes | What breaks, and what is dangerous to change? |
| 8 | Capstone | Can you plan a realistic change? |

Stations are adapted (renamed, merged, or reordered) to fit the size and shape of the repo.

## Navigation commands

You can use these in any wording during a session:

`map` · `back` · `next` · `deeper` · `simpler` · `zoom <file or symbol>` · `trace <input>` · `why` · `quiz` · `park` · `recap` · `skip`

## Installation

Place this folder in your agent's skills directory. For example, in Claude Code:

```bash
cp -r repo-tutor ~/.claude/skills/repo-tutor
```

Or symlink it so edits stay in sync:

```bash
ln -s /path/to/repo-tutor ~/.claude/skills/repo-tutor
```

## Usage

Open a codebase and ask for a walkthrough, tour, or onboarding, for example:

- *"Explain this project to me."*
- *"How does this repo work?"*
- *"I just inherited this code—walk me through it."*
- *"Just start"* (skips intake using defaults: full ownership, knows the language, new to the framework and domain, chat only).

If you choose saved files, notes are written outside the repo (default `~/repo-tutor-notes/<repo-name>/`) as `lessons.md` (with Mermaid diagrams) and `progress.md` (learner profile, map, glossary, parked items, open questions, commit hash). In chat, diagrams are rendered as ASCII trees, arrows, and tables.

Not intended for one-off code questions, bug fixes, or code reviews.

## Repository layout

```text
repo-tutor/
├── SKILL.md                  # Skill metadata, ground rules, turn shape, branching, and saving rules
└── references/
    ├── investigation.md      # Read-only survey order, git history checks, path tracing, conventions
    ├── calibration.md        # 0–5 rating scale, intake rounds, and goal-based course shaping
    ├── curriculum.md         # Per-station requirements, visuals, and completion checks
    └── diagrams.md           # Diagram selection guide, rules, Mermaid templates, and ASCII fallback
```
