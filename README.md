# Harness Ralph Qiushi

Turn long-running agent work into small, verified, truth-seeking delivery loops.

`harness-ralph-qiushi` is a workflow skill for coding agents. It combines:

- Harness Engineering: use repo artifacts and verification to stabilize execution
- Ralph-style loops: move one bounded story at a time
- Qiushi: investigate facts, identify the main contradiction, and self-correct from practice

Use it when you do not want an agent to stop at planning or produce a one-shot patch with weak follow-through.

## What It Helps With

This skill is a good fit for:

- standalone modules
- services and APIs
- feature slices
- structured refactors
- LLM-powered components with strong boundary requirements
- projects that may be handed off to another agent later

It is not a good fit for:

- trivial one-file edits
- very short ad hoc scripts
- pure brainstorming with no implementation target

## What The Skill Pushes Agents To Do

- investigate the repo before committing to a plan
- state the current main contradiction
- externalize context into repo files instead of chat-only memory
- work in bounded phases
- run verification honestly
- add self-critique and next-step write-backs after meaningful loops
- leave the project handoff-ready

## Install

Copy this folder into your Codex skills directory:

```text
$CODEX_HOME/skills/harness-ralph-qiushi
```

If `CODEX_HOME` is unset, use:

```text
~/.codex/skills/harness-ralph-qiushi
```

## Trigger

Explicit invocation:

```text
$harness-ralph-qiushi
```

Example prompts:

- `Use $harness-ralph-qiushi to turn this feature request into a bounded delivery loop and keep going until the module is usable.`
- `Use $harness-ralph-qiushi to structure this refactor into phases with verification gates and handoff-ready docs.`
- `Use $harness-ralph-qiushi to investigate this repo first, identify the main contradiction, then implement one bounded phase at a time.`

More public intro copy and prompt examples live in:

- `references/examples.md`

## Repository Layout

- `SKILL.md`: the skill itself
- `agents/openai.yaml`: UI-facing metadata
- `references/artifacts.md`: compact templates for repo artifacts
- `references/examples.md`: public-facing intro copy and example prompts

## Why This Exists

Many agent workflows fail for the same reasons:

- they keep too much context in chat
- they batch too much work into one pass
- they treat build success as runtime success
- they do not leave enough structure for the next maintainer

This skill is meant to make those failure modes less likely.
