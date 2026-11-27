# Working rules for AI participants

gp keeps its own ledger, and follows the working rules of tots' `AGENTS.md` at the tag `governance-4`, apart from its sections on the box and on its secrets (D-001):
`git -C ~/code/tots show governance-4:AGENTS.md`, or https://git.sr.ht/~pepe/tots/tree/governance-4/item/AGENTS.md.
twm, tots and the thickets stand on gp, but rules are text: following them makes no dependency at run time. This file adds to them and never loosens them. If the two seem to conflict, ask the keeper.
Claude Code reads this file through `CLAUDE.md`.

## Before anything

1. `TELOS.md`, then `ledger.md` here, then tots' rules at the same tag.
2. `README.md` for the modules, and in `docs/` the contracts of the layers the work touches.

## Dependents

- twm stands on gp, and the thickets on both. A change made for a dependent refers to the dependent's decision: `Refs: twm D-###`, `Refs: metabolon D-###`.
- `make-send-email` exists in gp and in twm, and interstudy resolves twm's. The two copies are kept identical and changed together.

## Building and testing

- Work in the `dev` tree as `README.md` says under "Development". Tests import the installed gp: run `janet-pm install` before `janet-pm test`.
- The suite passes before a merge; both CI runs (builds.sr.ht, GitHub Actions) must stay green.

## Releases

- Releases are tags with the version in `bundle/info.jdn`, and only the keeper makes them. gp is at 0.x: its API may move between minor versions (D-003).
- Never rewrite a commit that a release tag, a dependent or an environment on the box names.

## Public

- This repository is public, and GitHub is a mirror of sr.ht (D-002). Never commit a secret, a host of the box, or anyone's data.
- Code taken from others keeps its own licence, as `README.md` lists under "License". A change to it, or to the `vendor/OpenCL-Headers` submodule, is named in the brief.
