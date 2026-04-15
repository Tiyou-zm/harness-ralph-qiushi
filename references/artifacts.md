# Artifact Templates

Use these as compact starting points. Adapt rather than copy blindly.

## `AGENTS.md`

Include:

- project mission
- current phase
- read order
- working loop
- definition of done

## `docs/PRODUCT.md`

Include:

- product statement
- phase goal
- in-scope items
- out-of-scope items
- quality bar

## `docs/ARCHITECTURE.md`

Include:

- module map
- responsibility split
- stable external boundaries
- request flow or runtime flow

## `docs/API.md`

Include:

- public endpoints or callable interfaces
- request shape
- response shape
- error strategy
- compatibility rules

## `docs/CODE_MAP.md`

Include:

- reading order
- request flow
- key files and what they own
- "if you want to change X, go here"

## `docs/HANDOFF.md`

Include:

- module goal
- where to start reading
- project map
- main runtime path
- common mistakes for new maintainers
- known limits

## `tasks/<phase>.md`

Include:

- current phase name
- stories with checkboxes
- acceptance criteria
- open questions

## `progress.md`

Include:

- current state
- current goal
- next planned loop
- known risks
- self-critique after meaningful loops

## `scripts/verify.*`

Must:

- fail fast on command failure
- be obvious to run
- cover build and tests at minimum

Prefer:

- a separate smoke check step or documented follow-up command
