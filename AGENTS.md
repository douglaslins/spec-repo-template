# [Project name]

## Project overview

[One to three sentences: what the system does and for whom.]

## AI integration

- You read this repository through Claude's GitHub integration. You have file names and contents from one branch, not commit history, issues or pull requests.
- You cannot commit or run commands in this repository. When you create or change a file, return the whole file with its path so a person can commit it.
- Before answering about behavior, read the spec for that domain in full.
- Mark anything the files do not settle as `[NEEDS CLARIFICATION: question]` and ask the person instead of guessing.

## Documentation

- `openspec/specs/[domain]/spec.md`: current behavior, one folder per domain.
- `openspec/changes/[change-name]/`: changes in progress.
- `openspec/changes/archive/`: finished changes.
- `docs/decisions/`: decision records.
- `docs/method-citations.md`: the source of each method used in this repository.
- `ARCHITECTURE.md`: codemap, invariants and boundaries.
- `DESIGN.md`: visual identity.
- `memory/constitution.md`: principles every change must satisfy.
- `templates/`: the structure for each new file.

## Development process

- A change lives in `openspec/changes/[change-name]/` and holds `proposal.md`, `tasks.md` and, when behavior changes, `specs/[domain]/spec.md` (the delta). Do not invent a requirement for a change that alters no behavior.
- Add `design.md` only for a cross-cutting change, a new dependency or data model change, security, performance or migration complexity, or an ambiguity that needs a decision first.
- A spec states observable behavior. Implementation belongs in `design.md` and `tasks.md`.
- Each requirement states one behavior with SHALL or MUST in 500 characters or fewer, and has at least one scenario with WHEN and THEN.
- When a change is finished, apply its delta to `openspec/specs/` and move the change folder to `openspec/changes/archive/[YYYY-MM-DD]-[change-name]/`.
- Record each architecturally significant decision in `docs/decisions/NNNN-title-with-dashes.md`. Keep a superseded record and mark it.
- Commit and pull request format: [format]

## Code style guidelines

[Rules]

## Testing instructions

[What a change must be tested for before it is done.]

## Security considerations

[Rules, including how secrets and personal data are handled.]

## Performance

[Targets and limits]

**Version**: [X.Y.Z] | **Last Amended**: [YYYY-MM-DD]
