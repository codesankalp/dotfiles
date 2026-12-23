---
name: code-review-advanced
description: Review a diff, branch, or merge request in four passes - bugs (the built-in code-review skill), simplicity (the deslop checklist), readability, and break it (run the worst valid inputs) - and report one verified list of findings, each with the simplest fix. On a merge or pull request, also saves the findings as pending (unpublished) review comments. Use when the user asks for an advanced, deep, or maintainer-grade review, a review of someone else's merge request, or invokes /code-review-advanced.
---

# Advanced Code Review

Review like the maintainer who must own this code for years.
A bug pass alone misses what a maintainer rejects first: code that works but is larger, more defensive, or harder to read than it needs to be.
Reading alone misses what an attacker or a tired operator finds first: input that is valid and still does harm.

## Target

$ARGUMENTS

- Empty: the diff against the main branch plus uncommitted changes.
- A merge request, commit, branch, or path: only that.
- Stacked merge requests: review each against its own target branch, and report them separately.

This skill reports, and on a merge or pull request it also saves the findings as pending review comments.
It edits no code and publishes nothing: no submitted review, visible comment, approval, or thread resolution.

## Steps

1. Read the full diff, then the files around each hunk and one or two neighbouring files.
   Done when you know the local style: naming, comment density, error handling, how dependencies reach the code.
2. Read every existing review thread on the target.
   Done when you can say, for each thread, what was asked and what was answered.
3. Run the four passes below in order, each over the whole diff.
   A pass is done when every changed hunk has been checked against every item of that pass.
   On a re-review, the changes made to answer earlier comments are hunks too: a fix that answered a comment can add the complexity that Pass 2 exists to find.
4. Verify each finding (see Verify).
5. Save the findings as pending comments (see Pending comments).
6. Report (see Output).

## Pass 1: Bugs

Invoke the built-in `code-review` skill on the target and take its findings.
Pass the effort level through if the user gave one.

## Pass 2: Simplicity

Ask of every hunk: can the same behaviour ship with less code?

Apply the Checklist section of the `deslop` skill (`~/.claude/skills/deslop/SKILL.md`) as a read-only lens: each item it would remove is a finding here.
Then check what that checklist does not name:

- **Derived where a constant works.** Reflection, metaprogramming, or a runtime lookup that produces a value known at build time. A constant plus a test that pins it to the source is simpler.
- **Nil-safe by habit.** Nil or null checks on a receiver or argument that a correct caller never passes. A crash tells the caller to fix their code.
- **Hidden global state.** A fallback to a global logger, clock, config, or singleton. Look at how the package's neighbours receive the same dependency, and name the precedent in the finding.
- **Options with one value.** A parameter, flag, or interface with one caller or one implementation.
- **Error paths for impossible states.** A new failure mode added to handle a case the design can exclude.
- **Smaller diff, same behaviour.** A simpler design that removes the hunk altogether.

## Pass 3: Readability

Read each changed function as a person who has not seen the merge request description.

- **Names.** Each name says what the thing is, in the vocabulary the codebase already uses. One term for one thing.
- **Shape.** One job per function. Early returns over nesting. No boolean parameter that switches behaviour.
- **Flow.** A reader can follow the main path top to bottom without jumping between helpers that are used once.
- **Comments.** Each comment says why. A long comment that explains what the code does marks code to simplify, not to document.
- **Public surface.** Every new exported name is needed by a caller outside the package.
- **Tests.** Each test name states the behaviour. A failure message tells the reader what broke.
- **Consistency.** The same thing is done the same way as in the neighbouring code.

## Pass 4: Break it

Assume the change is wrong and prove it by running it.
The earlier passes ask whether the code does what the author meant. This pass asks what else it allows.

- **Worst valid input.** For each new input, check, or endpoint, write the most harmful value that still passes validation, and run it. Try: a missing or empty value, a value that every caller shares, the largest accepted size, an unsaved or stale object.
- **State over time.** Name every place the change stores state: rows, cache keys, counters, locks. Follow each one through create, replace, revoke, retry, and rollback, including a change of type or lifetime under the same key. Include a call from inside an outer transaction.
- **Narrow conditions.** For each condition on one name, type, or field, list the sibling values it leaves out, and say why each is safe. This includes checks that only moved in the diff.
- **Library assumptions.** For each thing the change relies on in a library or a database, such as order, expiry, units, or raised errors, read the source of the installed version. A comment, a thread, or a design document is not proof.
- **The design itself.** Take each rule that the issue or design states as given, and find the input for which it gives a harmful result.

Run on the local machine or in a throwaway environment only, never against a shared one.
When a case cannot run, trace it in the code and mark the finding "not run".
The pass is done when each new input, stored state, and condition in the diff has at least one attack with its result.

## Verify

Keep a finding only when all of these hold:

- You read the code it names at the reviewed commit, and the claim is true there.
- No existing thread already raised it, answered it, or decided it. This includes threads the user opened.
- It is not the documented design, or you can say why the documented design is wrong. Documentation that agrees with the code proves the code is deliberate, not that it is right.
- For an idiom or convention claim, you searched the repository for precedent. If the neighbours do the same thing, the finding is a preference: say so or drop it.
- For a bug, you can state the input and the wrong result.
- It names the root cause, not the symptom. Ask what design choice made the defect possible, and whether a simpler design removes it. A panic in a reflective lookup is a symptom: the finding is the reflection.

## Pending comments

When the target is a merge or pull request, save every finding that survived Verify as a pending comment, without asking.
The user reads them there and submits the review.
Dropped findings are not posted.
A local diff, branch, or path has nowhere to post, so only report.

- GitLab: one draft note each (`POST .../merge_requests/:iid/draft_notes`), with a `position` from the current `diff_refs` of the merge request. Send the body with `glab api --input`, not `-f`.
- GitHub: one pending review that holds all the comments. Leave out `event`, which would submit it.
- Never publish a draft or call `bulk_publish`. Submit only when the user asks.
- Read the existing drafts first. Do not add a second draft for a finding that already has one, and do not edit or delete a draft from before this run.
- A finding that continues an existing thread is a draft reply in that thread (`in_reply_to_discussion_id`).
- If the head moved during the review, check each finding against the new head before you post it.
- Write each comment to the author: the Conventional Comments label, the claim, and the fix. Keep it short, with no closing invitation. Use a `suggestion` block when the fix replaces the lines at the anchor.
- A finding on a line outside the diff goes in a draft without a position, and names `file:line`.
- Read the drafts back. Each one must have the intended body and, if anchored, a line.

## Output

One list, most severe first.
Each finding has:

- `file:line`
- Pass: bug, simplicity, readability, or break it.
- A Conventional Comments label and whether it blocks: `issue (blocking)`, `suggestion (non-blocking)`, `nitpick (non-blocking)`, `question`.
- The claim, in one or two sentences.
- **The simplest fix.** Name the change, with code when it is short. A question alone is allowed only when you cannot tell which behaviour is intended.

The fix must leave the code no larger than the defect requires.
If your fix adds a branch, an error path, or an option, look once more for the fix that removes code.

Then one short list: findings you dropped in Verify, with the reason for each.
Then one line for each pass that found nothing.
For Pass 4, add one short table of the attacks: input or state, result, and whether it ran.
End with one line that says how many pending comments you saved, with the link, or why you saved none.
No preamble.
