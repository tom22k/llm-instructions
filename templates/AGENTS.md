<!-- Delete this comment. Template: copy to the repository root as AGENTS.md, replace every [placeholder], and delete sections that do not apply. Keep only facts an agent cannot find by reading the code, config or directory layout. -->

## Project Overview

[One or two sentences: what the project does and for whom.]

## Stack Choices

- [Non-obvious choice and why, e.g. "Drizzle over Prisma, because ..."]

## Commands

Only commands absent from the project's scripts, or with a gotcha (required env vars, services that must be running, slow suites).

| Task | Command | Gotcha |
| --- | --- | --- |
| [task] | `[command]` | [gotcha] |

Run build, lint and tests before reporting a change as done.

## Architecture

- Request or data flow: [e.g. route -> handler -> service -> repository], and why it is layered this way.
- [Directory whose name misleads, and what it actually holds]

## Docs

- When changing [area], read `[docs/file.md]`.

## Conventions

- [Rules that extend or override personal instructions, with the file or example to copy, e.g. "Return errors as `AppError` from `src/errors.ts`"]
- Commits and PRs: [convention or link]

## Boundaries

- Generated: `[path]`, regenerate from `[source]` with `[command]`.
- Never edit: [vendored code, applied migrations]; [where to make the change instead].
- Ask before: [repo-specific triggers, e.g. changes under `migrations/` or to the public SDK]
