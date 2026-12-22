# Lessons — rules learned from mistakes

`LESSONS.md` records what work on this project got wrong, and the rule that would have caught it before it shipped. Read it before changing code. It is how the harness learns: a mistake made once becomes a rule, and a rule broken on three separate days is proposed to the user as a standing project rule.

The brain records what is true about the project. Lessons record how to work on it. A lesson is never a fact about the system ("the cache key includes the version"). It is always a rule about the work ("an edit to a file a cache is keyed by bumps the key in the same commit").

## The file

`LESSONS.md` lives in the project root. Template:

```markdown
<!-- reviewed-through: <short-sha> (<YYYY-MM-DD>) -->
# Lessons

What work on this project got wrong, and the rule that would have caught it.
Read the relevant section before changing code. Each lesson is a rule, then
the evidence, then the check. "Seen" counts the separate days it was found.
A lesson seen on 3 or more days is proposed as a project rule. Once the
user confirms it, it goes into AGENTS.md and moves to the last section
with its evidence.

## Reading the request

## Fix the class, not the sample

## Verification

## Changes and merging

## Promoted to project rules
```

The `reviewed-through` watermark is the last commit a retro has covered. In a project with no commits, write `none` in place of the sha.

The starting sections cover where most mistakes come from:

- **Reading the request**: solving a different problem than the one asked, the reporter's case not reproduced, or a thread not read to its end.
- **Fix the class, not the sample**: the one instance fixed, its siblings left broken.
- **Verification**: a check too thin, the wrong tree tested, or "done" claimed without evidence.
- **Changes and merging**: scope creep, a broken contract, or a merge that should have been stopped.

Add a section only when a lesson fits none of these, and name it after the kind of work, not the incident.

## Entry format

An example. Its sha and issue number are illustrative; a real entry cites only identifiers that exist.

```markdown
**A fix reaches every caller of the function it changes.**
- 3f2a91c fixed the null check in `parseDate` for the API path; the CSV
  import calls it too and kept crashing (#41, fixed again in 8be04d7).
- Check: before committing a fix, grep for every caller of the changed
  function and run a case through each.
- Seen 1× (2026-12-21).
```

- **The rule.** One bold sentence. It is imperative or states the invariant, and it generalizes beyond this incident. Test it: would it have caught a *different* instance of the same mistake? "Handle null in parseDate" fails the test. "A fix reaches every caller" passes.
- **Evidence.** One bullet per occurrence, in date order, all before the Check: the commit sha, the issue or report, and what happened, in one or two plain sentences. Cite real identifiers only. If there is no sha or issue, say where it happened ("session on 2026-12-21, user correction").
- **Check.** The concrete action that would have caught it, specific enough to do: a command to run, a file to read, a question to ask.
- **Status.** Only from the ratchet on: a candidate, rejected, promoted, reworded, or retired line (see § The ratchet), or `Written by the user` on the entry of a rule the user wrote. An entry with no status line is an active lesson.
- **Seen.** `Seen N× (dates)`, where N is the number of *separate days* listed. The date of an occurrence is the day the mistake happened: the date of the commit that introduced it, or of the session where it occurred. It is not the day the lesson is written, so occurrences found later in a retro count on their own days. Two occurrences on one day count once.

## When to record a lesson

Record one at the end of the task, or as soon as you notice it, when any of these happened:

- Something already "fixed" had to be fixed again.
- A change was reverted.
- The user corrected the approach, the scope, or a claim you made.
- A check turned red after the work was called done: a `## Verify` command in `AGENTS.md`, CI, or a user's report.
- A review found something that should have blocked the merge.

Record only in tasks that allow writes (SKILL.md § Permissions). In a review or analysis, list the candidate lesson in the report instead.

A correction is evidence, not proof. If the code or history contradicts it, show the user what you found and record nothing until they settle it.

Do not record one-off typos, normal iteration while still exploring, or implementation details. If the right rule is unclear, write the evidence and a candidate rule, and tell the user. A vague rule is worse than none.

## Procedure: record a lesson

1. **Dedupe first.**
   - **The class.** List every rule sentence with `grep -n '^\*\*' LESSONS.md` (active, promoted, and retired), and read the `## Project rules` in `AGENTS.md`. Open the full entry only for a rule that may cover the same class of mistake. Two mistakes are in the same class when the same check would have caught both. If none does, go to step 2.
   - **The occurrence.** In the matching entry, look for a bullet about this same occurrence: the same source (sha, issue, or session) *and* the same mistake. If there is one, it is recorded: add nothing except a sha or issue the bullet lacks, and tell the user where it is. A shared sha, issue, or session alone proves nothing: one session can hold two different mistakes, and one issue can be reworked twice. Compare what happened, since a mistake recorded from a session may turn up again in a retro under its sha.

   For a new occurrence of a known class, by the state of its entry:
   - **Active lesson, candidate, or not promoted.** Add an evidence bullet after the existing ones. If the occurrence's date is not listed yet, add it and raise N. Sharpen the rule's wording only if the new case shows it was too narrow. A candidate keeps its status line and still waits for the user.
   - **Already a project rule.** The standing rule was broken. Add the evidence under its entry in `## Promoted to project rules`, and tell the user the rule did not hold. Ask whether it should be reworded or retired. A rule the user wrote has no entry yet: add one there, with the rule's exact sentence and the status line `- Written by the user.`
   - **A retired rule.** Add the evidence under its entry, and ask the user whether to restore it. Do not restore it yourself.

   Never write a second rule for a class that already has one.
2. **Otherwise, add a new entry** in the matching section with `Seen 1× (<date of the occurrence>)`.
3. **Apply the ratchet** (below) if N was raised to 3 or more and the entry is an active lesson or not promoted. A candidate is already proposed: list it in the report again.
4. **Commit only when the user asks** (SKILL.md § Permissions). Lesson changes go in their own commit. The body states what was actually run, for example `Docs only. Lessons self-check: passed.`, or `Docs only: nothing run.` when that is true. The subject says what happened to the rule:
   - `lessons: <the rule>` for a new lesson;
   - `lessons: seen again: <the rule>` when evidence was added;
   - `lessons: promote: <the rule>`, `lessons: reword: <the rule>`, or `lessons: retire: <the rule>` when a project rule changed.

   When one commit covers several rules, put the first in the subject and each of the others on its own line in the body, in the same form. Then `git log --grep '^lessons:'` finds every one, since it also matches lines in the body.

## The ratchet: lesson → candidate → project rule

Three sightings show that a mistake repeats. They do not show that the rule written for it is right. So a project rule enters `AGENTS.md` only after the user confirms it, and it can be reworded or retired later.

### Propose a candidate

When a lesson is seen on **3 or more separate days**:

1. **Test the rule.** Do the occurrences share one cause, or only a symptom (a flaky environment, an outage)? Is the rule as narrow as the evidence supports? Does it conflict with the Guidelines, another project rule, a brain constraint, or an instruction from the user? Note what you find.
2. **Mark it.** Add the status line `- Candidate project rule (<YYYY-MM-DD>).` to the entry, above `Seen`, replacing a not-promoted line if there is one.
3. **Propose it.** Show the user the rule, a summary of the evidence, and what step 1 found. Ask them to confirm, reword, or reject it. If the user is not there to answer, for example in an unattended retro, leave it as a candidate and list it in the report.

### Promote, or record a rejection

- **Confirmed or reworded.**
  1. Add the rule, in the user's wording, to the `## Project rules` section of `AGENTS.md` as one bullet, `- <the rule's sentence>`, without bold. That section sits outside the managed harness block (see [setup.md](setup.md)).
  2. If the wording changed, update the entry's bold sentence to match.
  3. Replace the status line with `- Promoted <YYYY-MM-DD>, confirmed by the user.`
  4. Move the whole entry, with every evidence bullet, to `## Promoted to project rules`.
- **Rejected.** Replace the status line with `- Not promoted <YYYY-MM-DD>: <the user's reason>.` The entry stays in its section. Propose it again only when it is seen on a new day.

### Reword or retire a project rule

Do this when a project rule proves wrong, too broad, or obsolete, and the user agrees, or when the user asks for it.

- **Reword.** Replace its line in `## Project rules` and the entry's bold sentence. Add `- Reworded <YYYY-MM-DD>: <reason>.` to the entry.
- **Retire.** Remove its line from `## Project rules`. Add `- Retired <YYYY-MM-DD>: <reason>.` to the entry, and keep the entry and all its evidence under `## Promoted to project rules`.
- **A rule the user wrote that has no entry.** Change or remove only its line in `## Project rules`. Do not create an entry for it.

Promotion moves standing rules out of the sections read before each change, and the entries keep the history behind every rule, including the retired ones.

## Retro

Run this when the user asks for a retro: a review of recent commits for lessons. A code review of a change is not a retro. Each pass covers the commits after the watermark.

1. **Check the history and the watermark.** A retro needs git; without it, say so and stop. If `git rev-parse --is-shallow-repository` prints `true`, stop whatever the watermark is: commits may be missing even when the watermark resolves. Ask the user to fetch the full history (`git fetch --unshallow`), and leave the watermark as it is. If the watermark is `none`, review the whole log. Otherwise confirm that `git cat-file -e <sha>^{commit}` and `git merge-base --is-ancestor <sha> HEAD` both succeed. If either fails (rewritten history, a wrong sha), stop: report it, ask the user for a starting point, and leave the watermark as it is. Then list the commits: `git log --reverse <watermark>..HEAD`.
2. Look for the signs of a lesson:
   - a commit that fixes or reverts an earlier one (subjects with "fix", "revert", "again", "follow-up"; or the same files touched again within days)
   - a reopened issue
   - a commit body that admits something was not run or was red
3. For each finding, read the diff and decide what rule would have caught it before it merged. Then run "record a lesson", which dedupes both the event and the class.
4. Propose a candidate for every lesson that reached 3 days.
5. Move the watermark only when every commit listed in step 1 is reviewed: set it to the commit that was `HEAD` when you listed them, with today's date. If the retro stops early, leave the watermark as it is and say so. The next retro reviews the range again, and the dedupe keeps lessons already recorded from being added twice.
6. Report what was found: new lessons, extended lessons, candidates awaiting the user. If the retro reviewed the whole range and found nothing, report "No new lessons" and still move the watermark.

## Self-check

Run this when asked to `check`, after any retro, and after a promotion. Report each failure and the fix you would make; apply fixes only when the user asks (SKILL.md § Permissions).

1. **No duplicates.** No two entries in `LESSONS.md` cover the same class of mistake, whether active or promoted. A `## Project rules` line and its promoted entry are one rule, not two. Merge duplicates into the older entry, keeping all evidence.
2. **Counts are honest.** Each `Seen N×` equals the number of distinct dates listed.
3. **Nothing is left behind.** Every entry outside `## Promoted to project rules` with N ≥ 3 has a candidate or not-promoted status line. Every promoted entry that is not retired has its line in `## Project rules`, and no retired entry does. A `## Project rules` line with no entry was written by the user: it is valid, not a failure. Leave it alone.
4. **Evidence is real.** Every cited sha resolves (`git cat-file -e <sha>`), and every rule has at least one evidence bullet and a check.
5. **The watermark is a real commit and an ancestor of `HEAD`,** or `none`.
