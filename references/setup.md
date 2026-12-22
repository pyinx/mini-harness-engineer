# Setup — `init` the harness in a project

`init` makes the harness always on. A skill loads only when its description matches the task. `AGENTS.md` is read at the start of every session by Codex, Cursor, and most agents, and by Claude Code through `CLAUDE.md`. So `init` writes a short managed block there, and creates the brain and lessons files.

`init` is idempotent. Running it again upgrades the managed block and adds only what is missing. It never overwrites or removes content outside the markers.

## Procedure

Run from the project root. Do every step, in order.

### 1. Inspect

Before writing anything, find out what exists:

- `AGENTS.md`: absent, present without the markers, or present with `<!-- BEGIN mini-harness -->` … `<!-- END mini-harness -->`.
- `AGENTS.md`: does it have a `## Project rules` heading and a `## Verify` heading, as heading lines outside the markers? Text inside the managed block mentions both names and does not count.
- `CLAUDE.md`: absent or present. If either it or `AGENTS.md` is a symlink, find the target: do both names resolve to the same file?
- `brain/index.md`, any pages in `brain/pages/`, and `LESSONS.md`: present or absent.
- Git: is this a repository, and does it have commits (`git rev-parse --short HEAD`)?

Tell the user in one or two lines what you found and what you will create or change.

### 2. `AGENTS.md`: the managed block

The block, exactly:

```markdown
<!-- BEGIN mini-harness -->
## Harness

This project runs the mini-harness. Its knowledge lives here:

- **Brain** (`brain/`): the project's persistent memory of decisions, constraints, and concepts, with their reasons. `brain/index.md` lists every page.
- **Lessons** (`LESSONS.md`): what work here got wrong, and the rule that would have caught it.
- **Project rules** (the `## Project rules` section of this file): standing rules, written by the user or promoted from lessons with the user's confirmation. Always follow them.
- **Verify** (the `## Verify` section of this file): the commands that define "done" here.

**Before writing to any of these, check the task.** Write only when the user asked for a change to the project (implement, fix, refactor) or for that harness action itself (init, bootstrap, retro, repair). In every other task (a question, a review, analysis, planning, a harness check) they are read only: list what you would record in the report instead. Record a listed item once the user agrees, or in a later task that allows writes if it still holds. This applies to every step below.

On every task:

1. **Start.** Read `brain/index.md` and the pages relevant to the task, the relevant sections of `LESSONS.md`, and the project rules.
2. **Work.** When a decision, requirement, or constraint settles, record it in `brain/` right away. When an earlier conclusion is overturned, record the reversal on its page.
3. **Finish.** If the task changed files, run the `## Verify` commands that cover what changed. Report each as passed, failed, or not run with the reason; never call work done while one of them fails. If `## Verify` lists no command, say that no command verified the work. If a check is added, removed, or changed, update `## Verify` in the same change. If something had to be fixed again, was reverted, was corrected by the user, or turned red after "done", record a lesson in `LESSONS.md`.

Never commit unless the user asks. Never change `## Project rules` without the user's confirmation.

Use the `mini-harness-engineer` skill for every coding, design, debugging, or review task here. It holds the working guidelines and the exact procedures for editing `brain/` and `LESSONS.md`. Never edit or delete an existing timeline entry in `brain/`.
<!-- END mini-harness -->
```

Write it:

- **No `AGENTS.md`.** Create the file with the block, then the project-rules section (below).
- **`AGENTS.md` without the markers.** Append a blank line and the block at the end. Leave everything above untouched.
- **`AGENTS.md` with only one of the two markers.** Stop and ask the user where the block ends. Replacing it by guess could delete their text.
- **`AGENTS.md` with the markers.** Replace only the text between and including the two markers with the block above. If it is already identical, change nothing.

Then make sure the file has the project-rules section **outside** the markers. If a `## Project rules` heading already exists anywhere outside the markers, leave it as it is. Otherwise insert it directly after the end marker, separated by a blank line, before any text that follows the block:

```markdown
## Project rules

<!-- Standing rules, one per line: written by the user, or promoted from LESSONS.md after the user confirms. -->
```

The section sits outside the markers so that re-running `init` never removes promoted rules.

### 3. `AGENTS.md`: the verify section

`## Verify` lists the commands that define "done" for this project. It is the only place they are written down. If a `## Verify` heading already exists outside the markers, leave it as it is. Otherwise find the commands, then append the section at the end of the file, after a blank line.

A check is a command that can fail when a change is wrong and changes nothing outside the working tree: tests, lint, type check, build. Setup steps (`npm ci`, `pip install`), servers (`dev`, `start`), and anything that deploys, publishes, or writes to a shared system are not checks.

Find the commands only in files that define them, and prefer what CI runs:

- CI configuration: `.github/workflows/*.yml`, `.gitlab-ci.yml`, and the like. A step CI runs is the strongest evidence.
- Build files: `Makefile` targets, `package.json` scripts, `pyproject.toml` / `tox.ini`, `Cargo.toml`, `go.mod` (`go test ./...`, `go vet ./...`).

Write a command only if one of these files defines it. List them in the order CI runs them, then the rest. Write the source as the file names that define the command, plus `CI` if CI runs it. A command that is only mentioned in prose, or that you would guess, is not evidence: list it in the report as unconfirmed and ask the user. If prose elsewhere in `AGENTS.md` names a command no file defines, do not edit that text; tell the user the two disagree. Do not run the commands during `init`.

```markdown
## Verify

<!-- Commands that define "done" here, one per line: `command` — what it covers (source). Run the ones that cover a change before calling it done. Keep in sync with the build and CI. -->
- `npm test` — unit tests (package.json, CI)
- `npm run lint` — lint and type check (package.json, CI)
```

If no file defines any check, write the heading and the comment line only, and tell the user that nothing in this project can confirm a change works. Until a check is added, every report must say the work was not verified by any command.

### 4. `CLAUDE.md`: import `AGENTS.md`

Claude Code reads `CLAUDE.md`, not `AGENTS.md`, so `CLAUDE.md` must import it.

- **No `CLAUDE.md`.** Create it with the single line `@AGENTS.md`.
- **The same file as `AGENTS.md`,** whichever of the two is the symlink. Add nothing. It already shows the same content, and an import would make the file import itself.
- **A file that has an `@AGENTS.md` line** (or `@./AGENTS.md`). Change nothing.
- **Any other file.** Append a blank line and `@AGENTS.md` at the end. Leave the rest untouched.

### 5. `brain/`

- **`brain/index.md` exists.** Change nothing in `brain/`. If it disagrees with the pages, that is for `check` to report.
- **No index and no pages** (`brain/` absent or empty). Create `brain/index.md` containing only the heading line `# Brain index`. Pages are added below it with a blank line between (see [brain.md](brain.md)). `brain/pages/` is created along with the first page.
- **No index, but pages exist.** Rebuild `brain/index.md` from the pages' frontmatter, in the format in [brain.md](brain.md). Do not change any page. If a page's frontmatter is missing a field the line needs, leave that page out and name it in the report. Tell the user the index was missing and was rebuilt.

### 6. `LESSONS.md`

If `LESSONS.md` does not exist, create it from the template in [lessons.md](lessons.md) § The file. Set the watermark to the current commit and today's date: `<!-- reviewed-through: <git rev-parse --short HEAD> (<YYYY-MM-DD>) -->`. Write `none` if the repository has no commits or there is no git. If `LESSONS.md` already exists, change nothing in it.

The watermark starts at `HEAD` on purpose. A retro covers work done under the harness. To mine older history for lessons, run a retro with the watermark set to `none` or an older commit, and only when the user asks.

### 7. Report and offer bootstrap

- List the `## Verify` commands written, with their sources, and any unconfirmed ones. Ask the user to correct the list.
- List the files created or changed. If the project uses git, show `git status --short`. Do not commit unless the user asks.
- If the brain is empty, offer a bootstrap: seed it from code, docs, and history, or interview the user on a new project (see [brain.md](brain.md) § Bootstrap). Run it only if the user agrees.

## Re-running `init`

A second run on an unchanged project must change no file: the block matches, the project-rules and verify headings exist, the import is present, and `brain/index.md` and `LESSONS.md` exist. Confirm it with `git status --short` or `git diff`. When the skill's block template changes, a re-run replaces the text between the markers and adds any section a newer template requires that is missing; it never edits an existing section.

## Removing the harness

Delete the managed block, including its markers, from `AGENTS.md`, and the `@AGENTS.md` line from `CLAUDE.md` if `init` added it. Keep `brain/`, `LESSONS.md`, `## Project rules`, and `## Verify` unless the user explicitly asks to delete them. They are the project's knowledge, not the harness's.
