# Roadmap

Status as of 2026-09-18. Inventory, daemon, incremental compile, native
compile for the supported input types, references, dependency fetching,
Python resolvers and the language server are in place; the reference inventory
renders and compiles byte-identical to kapitan 0.36.3. The binary is
`krab` (releases before 2.0.0-alpha.4 shipped it as `kapitan`).

## Where the roadmap lives

Planned work and ideas are tracked on the GitHub project board, one issue
per item:

- Board: https://github.com/orgs/kapicorp/projects/5 (krab roadmap)
- Issues: https://github.com/kapicorp/krab/issues?q=is%3Aissue+label%3Aroadmap
  for planned items, `label:idea` for directions not yet planned

Each item carries an `area:` label (`lsp`, `compile`, `inventory`, `llm`,
`packaging`) and the board's Area field groups them the same way. Status
is `Idea`, `Todo`, `In Progress` or `Done`. Add new work as an issue on the
board rather than editing this file; see CONTRIBUTING.md for the
issue-branch-PR flow.

## How to resume

```sh
cargo build --release                                     # krab on PATH is a symlink to the build
cd path/to/an/inventory/repo                              # the directory holding .kapitan
krab inventory check && krab compile --dry-run    # daemon + manifest sanity
python3 path/to/krab/scripts/lsp-smoke.py . inventory/targets/some/target.yml 1:10 20:24
```

The live smoke test uses the checked-in fixtures, not the current inventory:

```sh
python3 path/to/krab/scripts/lsp-smoke-live.py    # edits and restores a fixture class
```

Parity check after engine changes: `krab compile --force` in the
inventory repo, then `git status compiled` must be clean. The reference
implementation is the Python kapitan (a PEX; run scripts with
`PEX_INTERPRETER=1`).
[broken](https://github.com/Moep90/krab/blob/main/does-not-exist.md)
