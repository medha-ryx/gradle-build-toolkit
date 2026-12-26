# Proposal

## Why

Only `build` and `test` publish every repository of a workspace again, and both run all tests, which takes long. `run`
publishes only the libraries that are missing, so after a change in a library it uses the old artifact.

## What Changes

- New command `install`: publishes the toolkit, then runs `assemble publish` in every `bom`, `library` and `service`.
- It goes one repository after another in the listed order, unless `WORKSPACE_JOBS` is set.
- A command that is interrupted ends with `FAILED` and exit code 130. Before, its table could say `SUCCESS`.
- On Windows the toolkit is published into the workspace: `toolkitPublishUrl` has the `C:/...` path. Before, it had the `/c/...` path of
  Git Bash, which Java does not know, so the repositories did not find the toolkit.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `gradle-workspace`: new command `install`, and the end of an interrupted command.

## Impact

The other commands change only when they are interrupted. If only the tool gets the signal, a command that goes one
repository after another waits until the running Gradle has ended. What `install` publishes has not been tested.
