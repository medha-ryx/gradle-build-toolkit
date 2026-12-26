# Design

## Context

`run`, and `test` with `WORKSPACE_ONLY`, already publish missing libraries with `assemble publish`.

## Goals / Non-Goals

**Goals:** new artifacts of the whole workspace in a short time.

**Non-Goals:** a replacement for `build` before a change is shared.

## Decisions

- **A command, not `build -x test`.** Gradle refuses that in a `bom`, which has no task `test`. In the other
  repositories it still runs the static analysis.
- **Every repository, each time.** The tool does not see whether an artifact is older than the code. Gradle skips the
  tasks that have nothing to do.
- **The listed order by default**, with the output as it comes. Packaging is short, so several at once gain less than
  with tests. `WORKSPACE_JOBS` still sets how many.
- **One handler for interruptions, set before the first step.** Some steps are not part of the loop over the
  repositories, such as the deletion in `clean-all`. `run` removes it before the service starts, which users stop.

## Risks / Trade-offs

- Artifacts are published without a test → the output says so at the end.
