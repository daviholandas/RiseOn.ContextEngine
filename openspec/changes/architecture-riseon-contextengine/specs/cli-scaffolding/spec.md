## ADDED Requirements

### Requirement: Interactive scaffolding
The CLI SHALL provide an interactive `init` command that scaffolds context directories.

#### Scenario: User runs initialization
- **WHEN** user executes `riseon init`
- **THEN** system scaffolds `.riseon` configuration folder using Spectre.Console prompts.

### Requirement: Skill bootstrapping
The CLI SHALL provide an `add-skill` command to bootstrap domains.

#### Scenario: User creates domain skill
- **WHEN** user executes `riseon add-skill <domain>`
- **THEN** system creates `<domain>.md` skill containing instruction templates inside `.riseon`.
