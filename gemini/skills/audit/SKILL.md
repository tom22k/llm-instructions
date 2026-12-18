---
name: audit
description: "Audit existing code in batches: numbered findings, approval before any change. Use when the user asks to audit, review, or clean up code."
argument-hint: "<folder or file group> [, <next batch> ...]"
---

# Audit

Audit the folders or file groups the user gives, in the order given. If none are given, ask which to audit.

## Steps

1. Run `git branch --show-current` and `git status`, and read the repository's README and instruction files.
2. Treat each folder (or file group) as one batch and audit only the first one now.
3. Read every file in the batch in full and check it against What to Look For. Done when every file has been checked against every category.
4. Report findings in the format below, followed by "Out of scope" and numbered questions.
5. Stop and wait for the user to approve findings by number.

After approval:

6. Re-check each approved finding against the current code, since the user may have changed it in between.
7. Fix exactly the approved findings; problems discovered while fixing become new numbered findings.
8. Map every finding to exactly one commit, or state why it was deferred or withdrawn.
9. Report with commits per the `propose-commits` skill and PR grouping per the `propose-pull-requests` skill, then stop for review.

## Scope and Batches

- Audit, fix, and report one batch at a time; start the next only once the user approves the current one.
- Re-read the repository's instruction files and re-check `git status`/`git diff` before each batch, since the user may have revised your changes or the conventions.
- The batch limits what you report and change, not what you read: read any file in the workspace (callers, usages, docs, project files) for context without asking.
- If problems are found outside the batch, record them under "Out of scope" without fixing them.

## What to Look For

Check each file for, in order of priority:

1. Bugs and errors: crashes, unhandled or swallowed exceptions, null dereferences, resource leaks, off-by-one and boundary errors, races.
2. Security: untrusted input, injection, secrets or personal data in logs.
3. Inconsistencies: the same thing done differently across files (naming, error handling, logging, validation).
4. Duplicated logic, including near-duplicates across files.
5. Performance: repeated passes over the same collection, repeated I/O or interop calls inside loops, work that could be hoisted.
6. Disorganisation and bloat: misplaced members, oversized methods, dead or unreachable code, unused members, imports, and parameters.
7. Violations of the loaded instruction files (comments, naming, structure), and comments or docs that contradict the code.

## Findings

- Number findings continuously across batches. Numbers are permanent: withdrawn findings keep theirs, marked as withdrawn with the reason.
- Group trivial mechanical findings (ordering, naming, comment clean-up) into one finding per file rather than one per line.
- Format each finding (unfenced, not in a code block) as:

  ```markdown
  N. [Severity] [Confirmed | Suspected] Short title
      - **Where:** [file link to the first line; range in text]
      - **Evidence:** [what the code does, and the input or state that triggers it]
      - **Fix:** [proposed change]
      - **Trade-offs:** [cost, risk, alternatives]
      - **Behaviour change:** [None | the behaviour change, as defined in the `propose-commits` skill]
      - **Test:** [Suspected only: steps that confirm or refute it]
  ```

- Give every field, in this order; write `None` rather than omitting one. Include `Test:` only for Suspected findings, and add no other fields.
- Severity: **High** (crash, data loss, security), **Medium** (wrong result in a reachable case), **Low** (maintainability, readability, performance without user impact).
- Confirmed means provable from the code alone. Otherwise mark it Suspected and ask the user to test it rather than fixing speculatively. When the user reports it does not reproduce, withdraw it with the reason or explain the exact conditions under which it occurs.
- End the findings list with "Out of scope" and numbered questions on ambiguous calls.
