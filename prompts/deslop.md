---
name: deslop
description: Remove AI-generated "slop" from a diff - redundant comments, defensive over-engineering, lazy type casts, style drift, and verbose code a human would have written shorter. Use when the user asks to deslop, clean up AI code, remove slop, or tidy a diff before review, or invokes /deslop.
---

# Remove AI Code Slop

Make the changed code look like the person who owns this codebase wrote it.
Remove everything a careful human would not have added.
Never change what the code does.

## Scope

$ARGUMENTS

- Empty: the diff against the main branch (`git diff main...HEAD`) plus uncommitted changes.
- Files, a commit, or a branch: only that.
- Touch only lines inside the scope. Do not clean up code that was already there, even if it has the same problems.

## Steps

1. Get the diff for the scope and list the changed files.
2. For each changed file, read the surrounding code and one or two neighbouring files. Learn the local style: naming, comment density, error handling, test layout.
3. Go through the diff hunk by hunk and apply the checklist below.
4. Run the project's formatter, linter, and the tests that cover the changed files. Fix anything you broke.
5. Report.

## Checklist

**Comments and docs**
- Delete comments that say *what* the code does. Keep only comments that say *why*, and only if the file already has that kind of comment.
- Delete docstrings that restate the signature ("Returns the user." on `get_user`). Keep docstrings the codebase expects on public APIs.
- Delete section banners, `// Step 1:` markers, `// TODO` notes you added, and comments that narrate the change ("Updated to handle X").
- Delete emoji and marketing tone from code, comments, logs, and docs.

**Defensive over-engineering**
- Remove null checks, `try/except`, and input validation on paths that are already trusted or validated upstream, unless the codebase does this everywhere.
- Remove fallbacks for cases that cannot happen. Let the code fail loudly like the rest of the codebase does.
- Remove feature flags, config options, or parameters that have exactly one caller and one value.

**Abstraction and size**
- Inline helpers, wrappers, and classes that are used once and add no meaning.
- Remove interfaces, base classes, or generics with a single implementation.
- Collapse `if x: return True else: return False` and similar. Remove `else` after `return`.
- Remove dead code, unused imports, unused variables, and commented-out blocks.
- If two new blocks duplicate each other, merge them. If a new block duplicates an existing utility, use the utility.

**Types**
- Replace `any`, `object`, `# type: ignore`, `as unknown as`, and lazy casts with the real type, or fix the root cause.
- Remove type annotations the codebase does not use (for example, annotating locals in a file that annotates only signatures).

**Naming and style**
- Rename generic names (`data`, `result`, `helper`, `temp`, `item2`, `handleStuff`) to what the thing is, using the vocabulary the codebase already uses.
- Match the file: quotes, import order, blank lines, line length, trailing commas, brace style, log format, error messages.
- Match how the codebase already does the same thing. Do not introduce a second pattern for logging, config, HTTP, or tests.

**Tests**
- Remove tests that assert nothing meaningful (only "does not throw", or asserting a mock was called with what you passed in).
- Remove excessive test comments and `Arrange / Act / Assert` labels unless the suite uses them.
- Keep tests that cover real behaviour, even if verbose.

## Rules

- Preserve behaviour exactly. If a change would alter output, side effects, or error handling, do not make it.
- Prefer clarity over brevity. Do not produce clever or dense rewrites.
- Do not refactor untouched code. Note it in the report instead if it matters.
- If a removal is a judgement call (for example, a guard that might be load-bearing), leave it and mention it in the report.
- Do not add new dependencies, comments, or files.

## Output

1-3 sentences on what you removed or changed and why.
Then, if any, one short list: judgement calls you left alone, and pre-existing problems outside the scope.
Then the test and lint result, in one line each.
No other preamble.
