# Decision ledger

One entry per decision, newest last, except D-001, which says how this ledger is rooted. IDs are stable and never reused.
Status values: `proposed`, `accepted`, `superseded`, `withdrawn`.
A decision of a dependent is named by repository and ID (`twm D-009`); it binds there, not here.

D-002 and D-003 were extracted on 2026-11-23 from `README.md` and the history by Claude Opus 5.5, for the keeper to confirm. Each date is that of the commit that brought the decision in.

| ID | Date | Decision | Decided by | Grounds / source | Status | Where |
|---|---|---|---|---|---|---|
| D-001 | 2026-11-23 | gp keeps its own ledger, and follows the working rules of tots' `AGENTS.md` at a pinned tag, now `governance-2`, apart from its sections on the box and on its secrets, as twm does (twm D-009). twm, tots and the thickets stand on gp, but rules are text: following them makes no dependency at run time | Josef (proposed by Claude) | conversation with Claude, 2026-11-23: a change reaching from gp into twm needs gp's own brief, plan and branch | proposed | `AGENTS.md` |
| D-002 | 2026-10-01 | Development happens on sr.ht; GitHub is a mirror with issues and pull requests turned off; patches and reports go by mail | Josef | `3b23d9f` "Rewrite the README for the GitHub mirror" | proposed | `README.md` |
| D-003 | 2026-10-01 | gp is at 0.x, and its API may move between minor versions; a dependent pins a release tag | Josef | `3b23d9f` "Rewrite the README for the GitHub mirror" | proposed | `README.md` |
| D-004 | 2026-11-23 | The pin moves to tots' tag `governance-3`, which brings in tots D-051 (a change reaching into a library is split, the library first) | Josef | conversation with Claude, 2026-11-23; tots D-051 | accepted | `AGENTS.md` |
| D-005 | 2026-11-27 | The pin moves to tots' tag `governance-4`, which brings in tots D-052 (a thicket comes under tots with its `TELOS.md`, which the keeper writes) | Josef | conversation with Claude, 2026-11-27; tots D-052 | accepted | `AGENTS.md` |
| D-006 | 2026-11-27 | A watch's fiber that errors is counted finished, and its failure reported; the Manager never waits on a fiber that will not answer | Josef (proposed by Claude) | conversation with Claude, 2026-11-27; found by Rounds (its `briefs/2026-11-27-first-rounds.plan.md`, gp gap 1); `briefs/2026-11-27-watch-fiber-errors.md` | withdrawn | the brief's closing note |
