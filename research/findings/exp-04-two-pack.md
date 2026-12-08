# Experiment 04 — two-pack — findings 

Date: 2026-10-08 · Branch: `exp-04-two-pack` (never pushed) · Backend/model: claude / `claude-sonnet-5-5` · Baseline commit: `138877c` (`baseline/depgraph-exp03`) · Brief: `brief-depgraph-metrics.md`, unchanged · Result commit: `d2f5be3`

Times below are local (BST); transcripts are UTC.

## Setup
1. `git checkout -b exp-04-two-pack` from `main`; `get-swarm-forge two-pack` (run by path, not on PATH).
2. Both roles set to `claude` + `--dangerously-skip-permissions`. Baseline files copied from the tag. Committed as `77e4dbb`.
3. **Launch from the long repo path failed again**: coder line truncated, despite the minimal `ZDOTDIR` (this is now 1 failure after "2 of 2" successes). Operator actions: `teardown.sh`, then relaunch from a short symlink: `ln -s <repo> /tmp/saqe; cd /tmp/saqe; ZDOTDIR=$HOME/.zdotdir-swarm CLAUDE_CONFIG_DIR=$HOME/.claude-swarm ./swarm /tmp/saqe`. Both agents started; liveness check passed. This is the first end-to-end test of the short-path option.
4. The brief was given to the coder as a task `tasks/task.md`: "work on @experiments/brief-depgraph-metrics.md" (a pointer, not a paste). The brief file is unchanged.
5. `swarmforge/scripts/shared-articles/` appeared untracked after the pack commit; `tasks/` was created by the swarm.

## Outcome
Verified by the operator on `d2f5be3` (clean `git archive` export, `swift test`, CLI run on each fixture):

| # | Criterion | Result |
|---|---|---|
| 1 | Existing behaviour unchanged, original tests unmodified | Pass. `depgraph Fixtures/Layered` prints the 3 edges + cycle, exit 1. The diff against `77e4dbb` removes no test line; `CLITests.swift` untouched. The coder first changed the usage message, then restored it in `1ff6063` ("Keep original usage message unchanged"). |
| 2 | `--metrics` lines | Pass (`Data Ca=1 Ce=0 I=0.00`, `Domain Ca=1 Ce=2 I=0.67`, `UI Ca=1 Ce=1 I=0.50`) |
| 3 | `--format json` | Pass on structure: `schema` (`depgraph.metrics/v1`), `components`, `edges`, `cycles`, sorted, byte-identical across two runs (same md5), `null` for undefined. Note: instability is unrounded in JSON (`0.67000000000000004`). |
| 4 | Layered metrics test | Pass: `testLayeredMetrics` |
| 5 | `Fixtures/Acyclic`, exit 0, exact metrics | Pass |
| 6 | `Fixtures/Isolated`, `Standalone Ca=0 Ce=0 I=n/a` / `null` | Pass |
| 7 | Cycle still reported with exit non-zero under `--metrics` / json | Pass (Layered: exit 1, cycle reported in both) |
| 8 | `swift test` passes | Pass: 22 tests, 0 failures (14 original + 8 new) |

## Measurements
| Measure | Value |
|---|---|
| Agent iterations / handoffs | 1 task. coder → cleaner (priority 50, `git_handoff`), cleaner → coder (priority 00). 3 commits after baseline: `633283f` feature, `1ff6063` usage fix (coder), `d2f5be3` "Extract report rendering from CLI.run" (cleaner) |
| Human interventions | 0 approval gates or clarification questions. Operator actions: failed long-path launch, teardown, short-path relaunch |
| Task window (board) | 18:56:57 to 18:59:20 (2 min 23 s) |
| Agent-active time, result-producing sessions | coder 17:56:11Z–17:59:33Z (3 min 22 s); cleaner 17:56:12Z–17:59:22Z (3 min 10 s) |
| Token / API cost, result-producing sessions | **0.81 USD**: coder 0.534 (out 7,958, thinking 1,045, cache read 1.42 M, cache write 41.6 k; API 68 s, tools 29 s), cleaner 0.274 (out 2,193, thinking 265, cache read 643 k, cache write 30.4 k; API 26 s, tools 60 s). Model `claude-sonnet-5-5`. |
| Token / API cost, all sessions | **1.65 USD** (0.81 + 0.84 setup, below). `costUSD` is Claude Code's estimate, not an invoice. |
| Cost of non-producing sessions (setup cost) | 6 earlier agent sessions (failed launch and relaunch idle sessions, 17:49Z to 17:54Z; the failed-launch sessions are an operator-side cost of the launch problem): 0.09 to 0.16 USD each, about 0.84 USD in total, all `claude-sonnet-5-5`, each only reading the constitution and getting `NO_TASK` |
| Code | 490 lines in Sources + Tests + Fixtures (baseline 153 source lines); new: `ComponentMetrics.swift` 28, `JSONReport.swift` 26, `MetricsTests.swift` 82; `CLI.swift` 58 lines (baseline 31); `GraphBuilder.swift` +5; Sources total 239 lines (baseline 153) |
| Tests | 22, 0.033 s |
| Quality gates that ran / fired | None. See below. |

## Gate behaviour
- Coder tool use: reads the constitution, the brief, the sources; writes fixtures and code; `swift test` runs; no linter, coverage, mutation or complexity tool was called.
- Cleaner: read the diff, ran `swift test`, refactored `CLI.run` (extracted report rendering), handed back.
- The constitution articles and role prompts name tools (`crap4clj`, `clj-mutate`, etc.) that are Clojure tools with no Swift counterpart in this pack. In this run the quality feedback available to the agents was the test suite and the cleaner's review only.
- The one self-correction (usage message) came from the brief's criterion 1, not from a gate.

## What went wrong or surprised us
- Launch-line truncation recurred on the long path (see Setup 3). The short path worked.
- Coder placed the change in new types (`ComponentMetrics`, `JSONReport`) plus a larger `CLI.run`; the cleaner then split rendering out of `CLI.run`.
- JSON instability is not rounded to 2 places; the brief only requires rounding for the text form.

## Does this answer the question?
Evidence only: with no Swift quality gates installed, the two-pack met all 8 criteria in about 3 minutes of agent-active time, kept the original tests untouched, and the only unprompted course-correction (usage text) was triggered by the brief's own criterion. Whether gates would change what agents do is not tested by this run; it is the two-pack baseline for the later four- and six-pack runs.

## Metrics-spec numbers (dependency-checker-swift) on `d2f5be3`
Baseline `138877c` printed edges and cycles only, no ca/ce/instability. On the result, `Fixtures/Layered`: components 3, edges 3, cycles 1, cycle members Domain and UI. `Acyclic`: 3 components, 2 edges, 0 cycles. `Isolated`: 4 components, 2 edges, 0 cycles. `max_depth` and `external_imports` are out of scope of the brief and not reported. Source size 153 → 239 lines (Sources only; tests 14 → 22 tests).

## Closing
Swarm stopped by the operator; benchmarks captured above before teardown. `teardown.sh` is the last step; the branch `exp-04-two-pack` is not pushed.

## Dashboard data
Read by `dashboard/dashgen.py`. Unmeasured values are `null`.

```dashboard
{"run": "exp-04", "date": "2026-10-08", "brief": "Depgraph metrics", "environment": "swarm-two-pack", "arm": null, "outcome": "Completed, launch redone by hand", "criteria_met": 8, "criteria_total": 8, "tests": 22, "cost_result_usd": 0.81, "cost_all_usd": 1.65, "agent_min": 3.4, "gates_ran": 0}
```
