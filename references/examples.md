# Public Intro And Example Uses

## Public Intro

Harness Ralph Qiushi is a project execution skill for coding agents.

Use it when you do not want the agent to stop at planning or produce a one-shot patch with weak follow-through. It helps the agent turn a software task into a bounded delivery loop with:

- repo-level context files instead of chat-only memory
- one-phase-at-a-time execution
- mandatory verification
- real smoke checks where possible
- self-critique and course correction
- strong handoff readiness for the next agent or teammate

It combines three ideas:

- Harness Engineering: make the environment and validation do real work
- Ralph-style loops: keep moving in small, complete steps
- Qiushi: investigate facts, identify the main contradiction, and correct from practice

In short:

Use this skill when you want an agent to build something continuously and responsibly, not just sound confident once.

## One-Sentence Pitch

Turn long-running agent work into small, verified, truth-seeking delivery loops.

## Short Release Blurb

A workflow skill for software agents that combines Harness Engineering, Ralph-style execution loops, and Qiushi problem framing. Best for modules, services, refactors, and other multi-step work that needs staged delivery, verification, and clean handoff.

## Example Prompts

### General

- `Use $harness-ralph-qiushi to turn this feature request into a bounded delivery loop and keep going until the module is usable.`
- `Use $harness-ralph-qiushi to structure this refactor into phases with verification gates and handoff-ready docs.`
- `Use $harness-ralph-qiushi to build this service end to end instead of stopping at the plan.`

### New Module

- `Use $harness-ralph-qiushi to create a standalone dialogue module with stable contracts, verification, and handoff documentation.`
- `Use $harness-ralph-qiushi to develop this SDK as a phased vertical slice, starting with the thinnest working end-to-end path.`

### Existing Codebase

- `Use $harness-ralph-qiushi to investigate this repo first, identify the main contradiction, then implement one bounded phase at a time.`
- `Use $harness-ralph-qiushi to stabilize this flaky pipeline with honest verification and progress write-backs after each loop.`

### Multi-Agent Continuity

- `Use $harness-ralph-qiushi to prepare this project so another agent can continue without reverse-engineering the repo.`
- `Use $harness-ralph-qiushi to set up repo artifacts, code maps, and a verification loop before deeper implementation.`

## When It Helps Most

Use it for:

- independent modules
- services and APIs
- feature slices
- structured refactors
- LLM-powered components with strong boundary requirements
- projects where another agent may take over later

## When Not To Use It

Do not use it for:

- trivial one-file edits
- very short ad hoc scripts
- purely exploratory brainstorming with no implementation target
