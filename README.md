# Stellata Workflow

A way of working for one developer and one AI assistant (Claude Code), kept in plain Markdown files next to the code. Every session starts from the same rules and documents, every step is planned before it is built, and every step ends with the same review, so the project stays consistent as it grows. Where each part of the project belongs follows one principle, Stellata, that grows with the project.

## What is in it

| Path | What | When you touch it |
|---|---|---|
| `CLAUDE.md` | Tells Claude Code which rules to load at the start of every session | Once: "This project" |
| `CLAUDE.local.md` | Private notes about you, loaded at session start and never pushed | Once, at the first session |
| `.claude/settings.json` | The hook that gives the AI the right guides before it writes (optional) | Never |
| `.claude/commands/review-step.md` | The `/review-step` command | Never |
| `workflow/COLLABORATION.md` | How the developer and the AI work together: which document answers what, tools, working style | Its comments, once |
| `workflow/CONVENTIONS.md` | How a part is written: language, code style, dependencies | Its "Not set" fields, when needed |
| `workflow/REVIEW.md` | How a finished step is reviewed | Never |
| `workflow/TODO.md` | What is being worked on, in what order, and what is done | Every step |
| `workflow/docs/` | 00 brief, 01 research, 02 product, 03 architecture, 04 current state, 05 decisions | The AI writes them with you, from the prompt in each |
| `workflow/global-standards/` | General rules for code, documentation and collaboration, and the principle: `STELLATA.md`, its definitions, and `FORM.md`, how it is used | Never |
| `workflow/tools/` | `check_references.py`, which checks references between the Markdown files; `before_writing.py`, run by the hook | Run; never edit |

Needs: Claude Code. Python 3 is optional (Options).

## Starting a project

Copy everything in this folder, except this `README.md`, into the project's folder. `.claude/` and `.gitignore` are hidden; in Finder, Cmd+Shift+. shows them.

Then:

1. Write the project's own `README.md` in place of this one (below).
2. Start a session. Nothing needs to be filled in first: a comment says what belongs there, and a field that says "Not set" means the common default for the language in use. The AI fills them in with you, as the project needs them.
3. Leave `workflow/global-standards/` unchanged.

## The project's README

The project's `README.md` is about the project: what it is, what it is built with, how to run it. A short section can point to the workflow:

```markdown
## How this project is worked on

The way of working is in `workflow/`: the plan in `workflow/TODO.md`, the documentation in `workflow/docs/` (start with `00-brief.md`), and the rules in `workflow/CONVENTIONS.md` and `workflow/COLLABORATION.md`.
```

## How a step works

1. **Plan:** the step becomes the Active item in `workflow/TODO.md`, split into small steps that each name the files they change. The plan is agreed in the conversation before any work.
2. **Build:** one small step at a time.
3. **Review:** `/review-step`, or "review today's changes". It reports findings and changes nothing until asked.
4. **Close:** `workflow/docs/04-current-state.md` is updated, and the item moves to Done.

## Options

Each is optional; every rule holds without it.

- **Python 3:** runs the tools in `workflow/tools/`. Without it, a rename is checked by searching for the old name, and the hook does not run.
- **The hook:** `.claude/settings.json` runs `workflow/tools/before_writing.py` before each Write and Edit: the three questions before a new file, then the nearest folder readme and the guides. It does not see a file moved or a folder made in a shell. Without it, add `@` lines for the four guides in `CLAUDE.md`.
- **Code structure:** `workflow/global-standards/_CODE_STRUCTURE.md` gives every source file a Contents block and numbered sections. A project that does not want it says so in `workflow/CONVENTIONS.md` § Code style, which takes precedence over the general standards.
- **git:** the workflow needs none. With git, each small step can be its own commit, and the review can take the last N commits. Without git, Done lines that leave `workflow/TODO.md` go to a done archive in `workflow/docs/`, made when the first one leaves. A private workflow in a public repository can be kept out with `.git/info/exclude` (`CLAUDE.md`, `workflow/`, `.claude/`); back it up then.
