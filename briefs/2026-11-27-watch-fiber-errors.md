# Brief: A watch's fiber that errors is finished, and said

## Telos

A `:watch` may return a Fiber. The Manager runs it alongside, in the event loop, and transacts what it returns: this is how a Symbiont does I/O without threads, and Rounds runs one git fiber per repository so. But `_process-stream` counts such a fiber finished only when it ends well. One that errors is never counted down: `transact` waits on its channel for good, nothing after it runs, `:on-error` hears nothing, and the process stays until it is killed.
Rounds found it (Rounds' `briefs/2026-11-27-first-rounds.plan.md`, "gp gap 1") and works around it by catching every error inside its fibers. Every user of the pattern would have to do the same, and a missed `try` hangs the whole Thicket silently.
gp already fixed the same fault for Producers (`38eef23`): `await` counts a dead Producer as finished and says so. Errors in `:update`, `:watch` and `:effect` go through `report-error`, so `:on-error` and an open receipt see them.
Judge "done" by that: a watch's fiber that errors, or ends any other way than well, is counted finished and reported as any other failure in a transaction is; `transact` returns, and what follows it runs; shown by tests.

## What to read first

1. `AGENTS.md`, `TELOS.md` and `ledger.md` here (D-006, which this brief records), and through them tots' rules at `governance-4`.
2. `gp/events.janet`: `_process-stream` (its arms: `[:ok fiber]`, `[:yield fiber]`, and none for `:error` or `:exit`), `transact` (where a watch's Fiber is pushed onto the stream, apart from the Event whose watch returned it), `report-error`, `failed?`, `produce/applied` and the receipts, `default-on-error` (it raises on a string, and prints a tuple), `await` and its `[:error fiber]` arm.
3. `38eef23`, "Let a dying producer tell the manager it is done": the precedent, and its test in `test/events.janet`.
4. `test/events.janet`: "Transacting" (the Fiber event and "Yielding in the flow"), "Producers", "On error".
5. Rounds at `master`: `rounds/events.janet` `inspect`, whose docstring and `try` exist because of this; the repro the planner ran against gp `f13c2a5`:

   ```
   janet -e '(use gp/events) (def m (make-manager)) (print "before")
     (:transact m (make-watch (fn [&] (fiber/new (fn [] (error "boom"))))))
     (print "after")'
   ```

   It prints the error and `before`, never `after`, and hangs.

## What is decided

The keeper decided, in conversation with Claude on 2026-11-27 (D-006):

- A watch's fiber that errors is counted finished, and its failure is reported; the Manager never waits on a fiber that will not answer.
- The change is gp's alone. Rounds keeps its `try`, since a report saying a repository could not be read is wanted anyway; its docstring is corrected on a brief of its own there, once this is merged.

## To find out before the plan

These are the analyst's proposals for the planner to check against the code and bring back, not decisions already accepted.

- **How it is reported.** The proposal: through `report-error`, as a tuple like the others, `[:fiber event fiber]`, so `:on-error` and an open receipt see it. A string would make `default-on-error` raise in the middle of the loop. The fiber reaches `_process-stream` without the Event whose watch returned it: propose how the Event is kept with it (a table from fiber to Event when it is pushed, say), or what the tuple carries instead.
- **Whether it fails the command.** Under a receipt, a failure marks the command failed (`failed?`), and its successors are not run. Propose whether a fiber's failure does the same. Check first whether the receipt is still open when a fiber fails: the stream may reach `[:receipt/end scope]` while fibers still run, and then the failure could no longer fail it. Say what that means for `produce/applied`'s promise, without widening this work to fix it.
- **`:exit`.** `ev/go` gives `[:exit fiber]` too, and that has no arm either. The proposal: counted finished, as `await` counts it.
- **`[:yield fiber]`.** It raises "Fiber cannot yield in the flow" from inside the loop, and the test "Yielding in the flow" expects that. Say whether the count and `:processing` are left right after it raises; whether it changes is the keeper's, and not part of this brief unless the plan shows it must.
- **What else runs.** Confirm that after a failed fiber, the stream's later Events and the other fibers still run, as they do after a failed `:update` outside a receipt.

## The steps

1. Plan the change to `_process-stream` (and `transact`, if the Event is kept with its fiber), the docstrings it touches, and the tests: a watch's fiber that errors, alone and beside a fiber that ends well; `transact` returns; `:on-error` gets the failure with its Event; later Events still run; under `produce/applied` the outcome the plan proposes; a fiber that exits; the existing suites unchanged. Show the plan to the keeper before writing code.
2. Carry it out on `edit/2026-11-27-watch-fiber-errors`. The whole suite passes, run as `README.md` "Development" says (`janet-pm install` before `janet-pm test`).
3. Report the result and any deviation; the keeper merges, and decides whether and when a release is made. Then the analyst writes Rounds' brief for its docstring.

## Rules

- Plan first and show the plan to the keeper before writing code.
- Change only `gp/events.janet` and `test/events.janet`. Not twm, not Rounds.
- No release or tag; no push unless the keeper asks.
- Commits carry `Brief: briefs/2026-11-27-watch-fiber-errors.md`, `Drafted-by:` with the model and version, and `Refs: D-006`.

## Note, 2026-11-27: dropped

The fix was carried out and then dropped by the keeper. A fiber that does not trap its own error posts nothing to its supervisor, so gp would have had to run every watch's fiber nested in a trapping wrapper. That makes the fiber uncancellable from outside (`cannot cancel non-task fiber`), and it swaps Janet's stack trace for one line through `:on-error`. It costs two fibers per watch, for a gain only to a user who forgets a `try`. A watch's fiber traps its own errors, as Rounds' does. D-006 is withdrawn.
