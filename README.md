<h1 align="center">Spec Repo Template</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-007EC6?style=flat-square" alt="MIT license"/></a>
  <img src="https://img.shields.io/badge/built_with-Markdown-083FA1?style=flat-square&logo=markdown&logoColor=white" alt="built with Markdown"/>
</p>

In age of AI-assisted development, it's fundamental to register and catalog human decisions that guided the project's core.

Because of this, I created a repository that provides a template for storing that information in the form of a repository of its own for those who want to use spec-based development.

It combines multiple existing methods based on [researches and papers](docs/method-citations.md) - this includes docs-as-code, MADR, architecture decision records, and spec-driven development. 

This is especially helpful in continuous development of projects that extend beyond a single day life cycle.

For example, when work continues several weeks or months after a certain point, the AI agent accesses the repository spec before continuing, which help ensures that further changes and new additions stay in line with what is determined in the spec without falling out of line or going beyond scope.

Co-authored with Claude Sonnet 5.5.

## What It Contains

The folders and templates follow [OpenSpec](https://github.com/Fission-AI/OpenSpec), which keeps current behavior apart from finished changes.

| Path | Holds |
| --- | --- |
| `AGENTS.md` | Instructions for Claude: reading rules, change process, code style, testing, security and performance. |
| `openspec/specs/<domain>/spec.md` | Current behavior, one folder per domain. |
| `openspec/changes/<change-name>/` | A change in progress. Finished changes move to `openspec/changes/archive/`. |
| `templates/` | Structure for each new file: spec, delta spec, proposal, design, tasks and decision record. |
| `docs/decisions/` | Decision records in MADR format, named `NNNN-title-with-dashes.md`. |
| `ARCHITECTURE.md` | Codemap, invariants and boundaries. |
| `DESIGN.md` | Visual identity tokens and rules. |
| `memory/constitution.md` | Principles that every change must satisfy. |
| `docs/method-citations.md` | Source of each method used here. A † marks a link that was not opened when the table was compiled. |
| `THIRD_PARTY_NOTICES.md` | Projects whose file structure the templates follow, with license texts. |

`ARCHITECTURE.md` and `memory/constitution.md` are optional, and so is `DESIGN.md` when the project has no user interface. When you delete one, delete its line in the Documentation section of `AGENTS.md` too.

## Setup for Claude on the Web

1. Copy the files into a GitHub repository. Replace this `README.md` with one for your project.
2. Fill the `[bracketed]` placeholders in `AGENTS.md` yourself. In one study of coding agents, files written by a language model lowered task success by about 3%. Files written by developers raised it by about 4% ([Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988), preprint).
3. Connect GitHub under **Customize > Connectors > GitHub Integration**. Then open a private Claude project, select **+** in project knowledge, select **GitHub** and pick the repository.
4. In the file browser, leave out `AGENTS.md`, `THIRD_PARTY_NOTICES.md` and `openspec/changes/archive/`, which holds finished changes already reflected in `openspec/specs/`.
5. Paste the text of `AGENTS.md` into the project instructions. Anthropic's [documentation for the GitHub integration](https://claude.com/docs/connectors/github) does not describe loading `AGENTS.md` or `CLAUDE.md` as instructions.
6. Ask Claude to list the files it can see. Several files share the name `spec.md`. Anthropic does not document whether folder paths reach Claude. The first heading of each template names its domain or change.
7. After each commit, select **Sync now** on the repository in project knowledge. Paste `AGENTS.md` again when it changes.

## Usage

`AGENTS.md` tells Claude to read the spec for a domain in full before it answers a question about behavior. A change follows three steps.

1. Ask Claude to draft a change. `AGENTS.md` instructs Claude to return whole files with their paths: `proposal.md`, `tasks.md` and, when behavior changes, a delta spec at `specs/<domain>/spec.md`, all under `openspec/changes/<change-name>/`.
2. Claude cannot commit, so commit the returned files yourself. Then select **Sync now**.
3. When the change is finished, ask Claude to draft the merged `openspec/specs/<domain>/spec.md`. Commit it, then move the change folder to `openspec/changes/archive/<YYYY-MM-DD>-<change-name>/`.

`AGENTS.md` also states when a change needs a `design.md` and when a decision needs a record in `docs/decisions/`.

## Requirements

- Any Claude plan, including Free, because the GitHub integration is available on every plan ([Anthropic documentation](https://claude.com/docs/connectors/github)).
- A GitHub account with access to the repository, whether public or private.
- One private Claude project, because the integration adds repository content only to projects not shared with other people.

## Known Limitations

- Claude on the web cannot edit code, run commands or open pull requests in the repository. Those tasks belong to Claude Code ([Anthropic documentation](https://claude.com/docs/connectors/github)).
- The integration retrieves file names and contents from one branch. It leaves out commit history, pull requests and issues ([Anthropic documentation](https://claude.com/docs/connectors/github)).
- On paid plans, project knowledge near the context limit is searched instead of loaded in full. Anthropic advises descriptive file names ([Anthropic help article](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)).
- The template omits the command line tools of OpenSpec and Spec Kit. If you run `openspec validate` yourself, a change with no delta spec needs `skip_specs: true` in its `.openspec.yaml` ([OpenSpec](https://github.com/Fission-AI/OpenSpec)).

## License and Legal

Douglas R. Lins licenses this repository under the MIT License ([LICENSE](LICENSE)). Several files follow the section structure of other projects. [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) lists each source with its license.
