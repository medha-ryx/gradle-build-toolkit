# Spec Delta

## ADDED Requirements

### Requirement: Install without tests

The tool SHALL provide `install`, which publishes the toolkit and then packages and publishes every repository of type
`bom`, `library` and `service`, also those that are in the local repository already. It SHALL NOT run tests, static
analysis or checks.

#### Scenario: Install a workspace

- **WHEN** a user runs `install` and `WORKSPACE_JOBS` is not set
- **THEN** the repositories are packaged and published one after another in the listed order, stopping at the first
  failure
- **AND** the repositories of type `script` and `checks` are left out.

#### Scenario: Several at the same time

- **WHEN** `WORKSPACE_JOBS` is at least 2
- **THEN** repositories that do not need each other are installed at the same time.

### Requirement: Interrupted commands

`build`, `install`, `test`, `check`, `clean` and `clean-all` SHALL end with exit code 130 when they are interrupted by
Ctrl+C, a closed window or `kill`, and SHALL NOT say `SUCCESS`.

#### Scenario: Interruption after the first step

- **WHEN** one of these commands is interrupted and at least one step has finished
- **THEN** its table says `FAILED`, and the tool says that it was interrupted.
