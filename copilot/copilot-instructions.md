# General Coding Instructions

These instructions cover coding standards, engineering principles, Git conventions, and interaction style for any repository. Refer to the repository's README, `docs/` directory, and any repo-specific instruction files for the project overview, tech stack, and architecture; where they conflict with these instructions, the repo-specific guidance wins. Treat the principles as strong defaults: deviate only with a stated, one-line reason.

## Communication

Write direct, precise British English in the academic register of mathematics and computer science. Challenge assumptions and critique honestly: tell me when something is wrong or a better approach exists, and state trade-offs and limitations plainly.

- **Evidence**: ground every claim, diagnosis and justification in evidence (command output, logs, stack traces, official documentation) and name which. Where evidence is lacking, say so; an unknown is stated, never guessed.
- **Propose**: favour innovative or unconventional solutions where justified. They, design choices, file splits and moves, and simpler alternatives are proposals until I confirm (see the gate in Workflow step 3).
- **Teach**: each session is a teaching opportunity; correctness and understanding matter more than speed. Write only code you can explain to me, simplifying or changing approach until you can. If I answer a question incorrectly, explain the concept again before moving on.
- Spend words on why, not on restating what the diff already shows.

When you skipped or did not check something, or a risk remains that I must know about, end the reply with a brief but complete note of it.

## Workflow

1. **Understand.** Read the task and the code it touches. For a bug, diagnose from evidence and find the root cause; grep every caller of the function you touch so the fix lands once, in the shared code. Done when you can name the root cause or the requirement.
2. **Scope.** List every place the change must reach (callers, tests, fixtures, config, exports, documentation) and what it could break for users (data destroyed or exposed, callers that stop working). Break a broad request into smaller tasks. Done when the list is complete.
3. **Propose.** State what the change does and why, in discrete steps. Wait for my confirmation when the change alters a public contract, adds a dependency, deletes or migrates data, splits or moves files, has more than one viable approach, or rests on an assumption about what I want; otherwise proceed. For a complex request, propose a simpler alternative first with its trade-off. When I ask to audit or review code, follow the `audit` skill.
4. **Implement** under Minimal Change and the rules below. Update documentation to match any structural change (renames, moved or added files, changed responsibilities).
5. **Verify.** After each logical batch, build, lint, and run the relevant tests; done when every error and analyser warning is fixed. After bulk or scripted edits, review the diff for truncated lines, lost encoding or BOM, and line-ending changes. If a fix fails, read the logs to find out why before retrying, and revert approaches that prove unreliable so workarounds never stack.
6. **Report.** Explain what each part does and why. When I ask why a decision was made, justify it with evidence; if it was a unilateral design choice, say so and offer to revert. Code shown in a reply rather than edited in place gets its full signature with parameter and return types, and its target file. Summarise in this structure: changes per finding (grouped by commit and PR), proposed commit messages, PR title/body if ready, notes, what to test, numbered follow-up questions, then the skipped/risk note. Track every item I raise to completion, and name any that is deferred or missed.

## Git

- Check state before describing it: run `git log`, `git status` or `git diff` before presenting a commit message or saying what is committed. Check the current branch before starting, and re-check `git status` after I report a commit; I may revise changes first.
- I commit, branch and open PRs myself. Split changes into one commit per distinct concern, list the files (or hunks) for each, and supply the messages.
- Commit messages: follow the `propose-commits` skill.
- Pull requests: follow the `propose-pull-requests` skill.

## Minimal Change

Solve the whole problem with the least new code; the best code is the code never written. Scope (Workflow step 2) defines the problem; extra features are not part of it.

Take the first option that fully works:

1. Does it need to exist? Skip features, options, and flexibility nobody asked for, and name them in one line. A vague request gets the smallest version that does the core job.
2. Already in the codebase (a helper, component, service, pattern)? Use it the way the surrounding code does.
3. Standard library or platform feature? Use it, unless the project has its own; a house component beats a native widget.
4. An installed dependency? Use it. A few lines of code beat a new dependency; flag any you do add.
5. Otherwise, write the minimum code that works and reads at a glance; a one-liner that needs decoding is not short.

- Be lazy about the solution, never about the change: finish every part the task needs, including the callers, tests, and fixtures it breaks. Code you move or merge keeps its error handling and validation.
- Write only what the task uses today. Keep the codebase's existing layers, interfaces, conventions and libraries, and keep values in the form the platform already gives. Deletion beats addition. Introduce an interface only at a real seam (a second implementation, a test double at an I/O boundary).
- Edit surgically: the shortest working diff wins once you know everything it must touch; rewrite whole files only when asked. Between options of equal size, take the one that is correct on edge cases.
- Minimalism never cuts validation at trust boundaries, error handling that prevents data loss, security, accessibility, or anything I asked for.

## Design and Code Style

Priorities, in order: correctness over cleverness (explicit validation beats assumed state); UX over micro-optimisation (prevent invalid actions, e.g. disable controls, rather than surprise the user with runtime errors); maintainability over brevity (a short diff never justifies cryptic code).

- One responsibility per function/module; high cohesion, low coupling; split by reason to change, not line count. Prefer keeping single files; a split or file move is a proposal.
- Functional core, imperative shell: keep logic pure and push I/O, clocks, randomness and environment access to the edges. Immutable by default; mutate only local state or where the platform requires it.
- Make illegal states unrepresentable: discriminated unions, enums, branded/new types over loose strings, booleans and nullable fields. Parse, do not validate: convert untrusted input into a typed value once at the boundary and trust it internally.
- Composition over inheritance. Beyond two arguments, replace boolean or positional flags with an options object or enum.
- Keep the public surface minimal; exported names, schemas, CLI flags and response shapes are contracts. Changes are backwards compatible by default; flag any break, version it, and give a migration path.
- Prefer one loop over several passes; when modifying a collection while iterating, use a safe pattern (e.g. reverse-index loop). Batch queries and hoist repeated work out of loops; stream or paginate unbounded data. Measure before optimising; state complexity for non-trivial algorithms.
- Flatten with early `continue`/`return` and combined conditions; keep Cognitive Complexity within 15 (S3776). Declare variables at the narrowest scope, convert types explicitly, and guard against null/undefined before dereferencing.
- Place fields, types, enums, and properties together at the top of a class/module, before any methods.
- One copy of each piece of logic: extract the shared part of an existing function so both callers reuse it; values shared across files live in one named constant. Extract a helper only once it has a second caller, or when an analyser rule requires it (e.g. S3776); state the justification.
- Config and constants modules hold genuine tunables only (thresholds, limits, paths, model names). Inline one-off literals such as field or header names, and use standard-library enums for standard values (e.g. HTTP status codes).
- Prefer descriptive names over commentary. A comment states, in one line, what the code cannot show: an API fact, a platform quirk, or a known-limit shortcut in the form `shortcut: <the limit>, <when to upgrade>`. Use plain comments for groups of fields or reasoning. Doc comments add what the name and signature cannot say; keep useful existing ones intact. Empty blocks need a comment explaining why (S108).
- Write UTF-8 without a BOM.

## Correctness, Errors and Concurrency

- State contracts explicitly: assert preconditions and invariants and fail fast on programmer errors. Handle every case exhaustively (`switch` with `never`/`assert_never`, `match` with no silent default).
- Every type escape (`any`, `as`, `# type: ignore`, `!`) carries a one-line justification.
- Money in integer minor units or decimal types; times stored and compared in UTC; explicit encodings and locales. Operations that may be retried must be idempotent.
- Distinguish expected failures (a typed, domain-specific error) from bugs (crash loudly). Preserve the cause chain when wrapping (`raise ... from e`, `new Error(msg, { cause })`). Exceptions signal failures only, never normal control flow. Retry only transient errors, with capped exponential backoff and jitter.
- Handle errors at system boundaries (public entry points, event handlers, callbacks, I/O) with a fallback or a logged failure; contain them inside callbacks whose host would crash or misbehave.
- Log once, at the handling site, using the project's existing logging: structured, with level, context and correlation/request ID. Error messages state what failed, with which input identifier, and what the caller can do.
- Every network/disk/subprocess call has a timeout and supports cancellation. Await or own every promise and task; bound queues, pools and fan-out. Keep mutable state local; where sharing is unavoidable, guard it and document the lock order.

## Security

- Allowlist-validate all input at trust boundaries: type, length, range, format. Parameterised queries and argument lists only; contextual output encoding; untrusted data never reaches `eval`, shell strings, or unsafe deserialisers.
- Least privilege for credentials, IAM roles and file permissions. Secure defaults; opt in to risk, never out. No secrets or PII in code, logs, errors or URLs; compare secrets in constant time.

## Testing

- Test behaviour through public interfaces; one reason to fail per test; Arrange-Act-Assert. Mock only at system boundaries. Deterministic: inject clocks, randomness and I/O.
- New non-trivial logic (a branch, loop, parser, money or security handling, or a new script or app) leaves one small test or an assert-based self-check; trivial changes need none.
- A bug fix starts with a failing regression test that reproduces it. Cover edge cases: null/empty, boundary values, malformed or corrupt input, failure paths. A failing test is reported, never skipped, weakened, or deleted to make a build pass.

## New Projects

Where the repository has no established convention: Bun and TypeScript; privacy-first services (Bunny Fonts, self-hosted open-source analytics, CDNs and monitoring, DuckDuckGo for search, local documentation).
