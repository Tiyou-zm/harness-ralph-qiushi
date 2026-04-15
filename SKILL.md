---
name: harness-ralph-qiushi
description: Structure software projects into bounded, validated, truth-seeking delivery loops. Use when the user wants an agent to develop a module, feature, service, refactor, or multi-step implementation continuously instead of stopping at planning; especially when the work needs staged delivery, stable repo artifacts, verification gates, handoff readiness, or multi-agent continuity. Use for harness engineering, Ralph-style execution loops, and Qiushi-style problem framing. Do not use for trivial one-off edits or requests that do not benefit from a project workflow.
---

# Harness Ralph Qiushi

Use this skill to turn an implementation request into a durable delivery system rather than a one-shot coding attempt.

This skill combines:

- Harness Engineering: externalize constraints and verification
- Ralph-style loops: make one bounded move at a time
- Qiushi: investigate facts, identify the main contradiction, and self-correct from practice

## Quick Start

When this skill triggers, do the work in this order:

1. Investigate before committing to a plan.
2. State the current main contradiction in one sentence.
3. Create or update repo artifacts that hold context outside the chat.
4. Choose one bounded story or phase.
5. Implement the smallest viable vertical slice.
6. Run verification and a real smoke check when possible.
7. Record self-critique, new facts, and next steps in repo files.
8. Repeat until the requested outcome exists end to end.

## Step 1: Investigate

Start by separating facts from assumptions.

Capture:

- confirmed facts from the repo, runtime, or docs
- unresolved assumptions
- the user's actual desired outcome
- the current blocker or risk

Do not jump straight from request to architecture. Inspect the codebase, runtime shape, dependencies, and existing constraints first.

## Step 2: Name The Main Contradiction

Write one sentence that answers:

- what is the primary problem right now
- what this phase is not trying to solve

Examples:

- "The main contradiction is delivering a persona-stable dialogue hub without coupling LLM logic into the shell UI."
- "The main contradiction is replacing a flaky manual deploy step with a verified automated path, not redesigning the whole platform."

If the main contradiction changes, stop and realign the plan.

## Step 3: Externalize Context

Prefer repo files over chat memory.

Create or update the smallest useful set of artifacts. Typical set:

- `AGENTS.md`
- `docs/PRODUCT.md`
- `docs/ARCHITECTURE.md`
- `docs/API.md` when transport matters
- `docs/CODE_MAP.md` when handoff matters
- `docs/HANDOFF.md` when another agent or teammate may continue
- `tasks/<phase>.md`
- `progress.md`
- `scripts/verify.*`

Read `references/artifacts.md` when you need a compact template for these files.

## Step 4: Run Bounded Ralph Loops

Each loop should do one bounded story only.

Loop:

1. Read the current task and progress files.
2. Implement one concrete change.
3. Verify locally.
4. Run a real smoke check when possible.
5. Update task status.
6. Write self-critique and next facts into `progress.md`.

Do not batch unrelated goals into one loop.

## Step 5: Keep Verification Honest

Every project should have one obvious verification command or script.

Minimum standard:

- restore or install
- build
- tests

Preferred standard:

- restore/install
- build
- tests
- real smoke check against the running artifact or live integration boundary

If you discover the verification script can falsely pass, fix the script before trusting later loops.

## Step 6: Use Qiushi Self-Critique

At the end of each substantial loop, record:

- what worked
- what assumption was wrong
- what the next loop must correct

This should be short and factual. The goal is not confession; it is process correction.

## Step 7: Preserve Stable Boundaries

Keep a clear separation between:

- external contracts
- core business logic
- transport/runtime host
- tests and verification

When possible, make callers depend on DTOs and public interfaces, not internal prompt or provider logic.

## Step 8: Finish With Handoff Readiness

Before calling a project slice "done", make sure a new agent could continue without reverse-engineering the repo.

Minimum handoff bar:

- clear entrypoints
- stable contracts documented
- verification command documented
- current status and next steps written down
- sensitive secrets kept out of git

## Decision Rules

- Use this workflow for modules, services, features, refactors, pipelines, and other work that benefits from iteration.
- Use lighter-weight execution for tiny fixes or one-file edits.
- Prefer moving forward with a reasonable assumption unless the choice has hidden consequences.
- Escalate only when a decision changes architecture, security, cost, or integration shape in a non-obvious way.

## Anti-Patterns

Avoid these failure modes:

- planning without repo investigation
- building multiple phases at once
- relying on chat memory instead of repo artifacts
- treating build success as equivalent to runtime success
- letting internal provider details leak into public contracts
- shipping something that works only because the current agent remembers the context
