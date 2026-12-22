# Brain — the project's persistent memory

The brain holds the project's durable knowledge: decisions, constraints, and concepts, with the reasons behind them. It is plain Markdown in the repository, so it travels in git and outlives every session and every agent.

There is no CLI. You edit brain files directly, following the procedures below exactly. Each procedure keeps an invariant that nothing else enforces. Skipping a step corrupts the brain silently.

## What belongs in the brain

Apply one test: **will this still matter in six months, and is it hard to rebuild from the code or git history?**

- Yes → write it in the brain. Examples: "config is stored as Markdown, not SQLite, because it must diff cleanly"; "the public API never breaks without a major version"; "the payment provider rate-limits at 10 req/s per key".
- No → leave it in the code and the commit message. Examples: function names, file layout, how a loop works, anything `git log` already says.

Do not write mistakes and how to avoid them here. They belong in `LESSONS.md` (see [lessons.md](lessons.md)).

## Layout

```
brain/
├── index.md          one line per page — the only file read at every task start
└── pages/
    └── <id>.md       one durable unit of knowledge per page
```

There is exactly one brain per project, at `./brain/`.

### `brain/index.md`

```markdown
# Brain index

- [[api-stability]] — The public API never breaks without a major version · constraint · active
- [[config-storage]] — Store config as Markdown, not SQLite · decision · active
```

The first line is the heading `# Brain index`, then a blank line, then one line per page in the form `- [[<id>]] — <title> · <category> · <status>`, sorted by id.

### `brain/pages/<id>.md`

```markdown
---
id: config-storage
title: Store config as Markdown, not SQLite
category: decision
status: active
created: 2026-12-21T10:00
updated: 2026-12-21T10:00
---

<!-- compiled_truth -->

Config lives in Markdown files under `config/`. We chose this over SQLite because
config must diff cleanly in review and must need no migrations. Trade-off accepted:
no query support; config reads scan files at startup. See [[api-stability]].

## Timeline

- time: 2026-12-21T10:00
  kind: decision
  summary: Chose Markdown over SQLite for config
  source: discussion with the user while designing the config loader
```

Fields:

| Field | Rule |
|---|---|
| `id` | kebab-case; equals the filename without `.md`; never changes. It names the *topic* (`config-storage`), not the conclusion, so it stays right after the conclusion is reversed |
| `title` | one line, states the current conclusion, not the topic ("Store config as Markdown", not "Config storage"). It changes when the understanding changes |
| `category` | `decision` (a choice made, with its why) · `constraint` (a limit we must respect: requirement, contract, external fact) · `concept` (a domain idea or term and what it means here) · `reference` (a pointer to an external source: doc, dashboard, spec) |
| `status` | `active` · `draft` (not settled yet) · `archived` (no longer true; kept for history) |
| `created` / `updated` | local time, `YYYY-MM-DDTHH:MM` |

Body:

- **compiled_truth** is everything between `<!-- compiled_truth -->` and `## Timeline`. It holds the *current best understanding*, and it may be rewritten whole.
- **Timeline** is the chain of evidence. It is **append-only**: never edit or delete an existing entry, even to fix a typo.
- Each entry has `time`, `kind`, `summary`, and `source`. `kind` is one of `decision` (the understanding was set or changed), `evidence` (new support or data), `reversal` (an earlier conclusion was overturned), or `note`.
- Link other pages as `[[<id>]]`, and only to ids that exist. Never wrap file paths, words, or guesses in `[[ ]]`.

Write the title, compiled_truth, and timeline in the user's working language. Keep ids, field names, and paths verbatim.

## Reading

- At task start, read `brain/index.md`, then open only the pages relevant to the task. Read narrowly. Only an explicit `check` reads every page.
- Day to day, use only `active` pages. Read `draft` and `archived` pages only when asked, or when tracing why something changed.
- When you mention a page to the user, use `[[<id>]]` with a few words of context.

## Write procedures

Write only in tasks that allow it (SKILL.md § Permissions). In a read-only task, list what you would write in the report instead.

Each procedure is one edit. Do all of its steps before doing anything else.

To choose between them, compare the new understanding with the current compiled_truth:

- It **contradicts** the current conclusion, so what we believed is no longer true → **Reverse a conclusion**.
- It **refines or extends** it, so what we believed still holds → **Update the understanding**.
- It **supports** it, and nothing changes → **Add evidence**.

Commit only as SKILL.md § Permissions allows: brain changes go in the same commit as the work they belong to. A commit that changes only `brain/` uses the subject `brain: <page title>`.

### Create a page

1. Check the index for a page that already covers this. If one exists, update it instead.
2. Choose an `id` that is not taken.
3. Write `brain/pages/<id>.md` from the template above. Set `created` and `updated` to now. Add one timeline entry with `kind: decision` (or `evidence` for a `reference` or `concept` page) that says where the knowledge came from.
4. Add the page's line to `brain/index.md`, keeping the sort order.

### Update the understanding

1. Rewrite compiled_truth as a whole, so it reads as the current truth, not as a changelog.
2. Append a timeline entry with `kind: decision` that says what changed and why.
3. Set `updated` to now.
4. If the title changed, update the index line.

Steps 1–3 always happen together. A truth change with no timeline entry is the failure this procedure exists to prevent.

### Add evidence

1. Append a timeline entry (`evidence` or `note`).
2. Set `updated` to now.
3. If the evidence changes the understanding, use "Update the understanding" instead.

### Reverse a conclusion

1. Append a timeline entry with `kind: reversal` that names what was believed, what is believed now, and why.
2. Rewrite compiled_truth to the new understanding.
3. Set `updated` to now, and update the index line if the title changed.

### Archive a page

Use this when the knowledge no longer holds and nothing replaces it on this page.

1. Append a timeline entry with `kind: reversal` that says why it no longer holds, and link the replacing page if there is one.
2. Set `status: archived` and set `updated` to now.
3. Update the page's line in the index.
4. Never delete a page file.

### Change status

Use this to activate a `draft` page once its question is settled, or to restore an `archived` page whose knowledge holds again.

1. Append a timeline entry: `kind: decision` for draft → active, saying what settled it; `kind: reversal` for archived → active, saying why it holds again.
2. If the understanding changed, rewrite compiled_truth in the same edit.
3. Set `status: active` and set `updated` to now.
4. Update the page's line in the index.

## Self-check

Run all six checks when asked to `check`; that run reads every page. Before committing a change under `brain/`, run checks 1–5 only. It needs only `ls`, `grep`, and `git`, not a script.

Checks 4 and 5 look at the change being checked. Before a commit, that is `git diff HEAD -- brain/`; new pages are untracked, so also list them with `git status --short -uall brain/`. In a repository with no commits, `git diff HEAD` fails and every page is new: read each page in `brain/pages/` instead. For a change already committed, use `git show <commit> -- brain/`.

1. **Index matches pages.** Every file in `brain/pages/` has exactly one index line, every index line has a file, and the lines are sorted by id. Each line's title, category, and status equal the page's frontmatter: compare the index with `grep -E '^(id|title|category|status):' brain/pages/*.md`. When they differ, the page is right and the index line is corrected.
2. **Ids match filenames.** For each page, the `id:` field equals its filename.
3. **Links resolve.** Every `[[<id>]]` in the index, in compiled_truth, or in a reply names an existing page. Grep for `\[\[` and check each id.
4. **Timelines only grow.** The change removes or alters no line inside any `## Timeline`. It only adds lines at the end.
5. **Every truth change has its entry.** For each existing page whose compiled_truth changed, the same change adds a timeline entry with `kind: decision` or `reversal`. A new page needs at least one timeline entry, of any kind. (`updated` is set by every procedure, but it has minute resolution, so it is not checked.)
6. **Pages do not contradict each other.** No two `active` pages state conflicting conclusions. A decision that is not implemented yet is not a contradiction: the brain records what was decided, and the code may lag behind it. If an `active` page was overturned, run **Reverse a conclusion** or **Archive a page** on it.

If `brain/index.md` is missing while pages exist, rebuild it from the pages' frontmatter by re-running `init` (see [setup.md](setup.md)).

On an explicit `check`, report each failure and the procedure that would fix it; apply fixes only when the user asks. When a check fails on your own pending change, fix your change before committing. Fix only through the procedures, never by editing an existing timeline entry.

## Bootstrap

Run this after `init` when the brain is empty. Ask before starting it on a large codebase.

- **Existing project.** Read the README, docs, configuration, the main entry points, and `git log` (subjects and the bodies of large or reverting commits). Create pages only for knowledge that passes the six-month test *and* has evidence you can cite in `source`. Usually that is a handful of decisions and constraints, not a page per module. Do not invent a rationale the evidence does not show. If the why is unknown, write "reason not recorded" and ask the user.
- **New or near-empty project.** Interview the user: goals and non-goals, hard constraints, choices already made and why. Write one page per settled answer. Leave open questions out, or write them as `draft` pages.

Show the user the list of created pages, as `[[<id>]]` with their titles, when you finish.
