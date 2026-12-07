# Metrics spec: deterministic quality metrics

**Status:** draft, rewritten 2026-12-07 for the single-agent arms (ADR 0001). Originally written 2026-10-07 for the swarm packs. Nothing here is implemented. The tools are built by the experimental agent against briefs, never by hand.

## Purpose

Give every experiment run the same set of numbers, so verification arms (A tests only, B + `ub-mode` skill, C + skill + gate tools, D + architecture check) can be compared on evidence. These are the numbers the measurement tools emit, plus the per-run measurements around them (see [benchmarks-first-runs](../findings/benchmarks-first-runs.md)).

## Dependency rule

The measurement tools use **Apple first-party dependencies only**: the Swift toolchain (including `swift test`, its code-coverage output and the LLVM coverage tools it ships), `apple/swift-syntax`, `apple/swift-argument-parser`, and other `apple/*` packages if needed. No third-party Swift packages (SwiftLint, Periphery, Muter and so on), and no commercial or hosted analysers. Reasons: runs stay reproducible from the toolchain alone, and the tools are small enough for the agent to build and for a reader to audit.

## Measurement is separate from treatment

Arm C gives the agent gate tools with thresholds. If the same tools also score the result, the score partly measures "did the agent satisfy the gate", not "is the code good" (the gate becomes the target). So:

1. **One pinned build of the measurement tools scores every arm**, after the run, run by the operator. Arms A and B are scored after the arm C tools exist, using that same build. Record the tool commit hash in every findings note.
2. **Report gate-targeted and untargeted metrics separately.** For arm C, a metric the agent's gate enforced (for example CRAP under 10) is a compliance figure. Metrics the gate did not target, and the held-out checks below, are the independent evidence.
3. **Held-out acceptance checks the agent never sees.** The agent may write whatever tests fit its own code; that is allowed and is not what is being measured. Separately, the brief's concrete criteria are checked after the run on the result commit, with a checker the agent has not seen. Also check the original tests unmodified (diff against the baseline commit).

   How the held-out check is made (decided 2026-12-07):
   - A **separate agent** writes it, given the brief only and never the solution or the agent's tests. The operator does not write it.
   - It is a small, generic tool: it takes the built executable and an **expectations file** (the exact commands and outputs from the brief's criteria, as data) and reports pass or fail per criterion. One checker per brief.
   - It lives **outside every repo the experimental agent works in**, and is never on an experiment branch. Because the agent runs with permissions off, it could in principle read it, so check the transcript for any read of its path and record the result.

## Where the tools live (decided 2026-12-07)

- Arm C's agent builds the tools on its experiment branch. Nothing else is built there for scoring.
- `swift-ub-mode` holds the **clean, production-ready copy**. Code reaches it only by **promotion**: the user approves a result, and it is copied in verbatim. The operator does not edit it on the way (that would be hand-written product code). A change needed after review goes back to an agent.
- Each promotion is one commit in `swift-ub-mode`, recording the source branch and commit. That `swift-ub-mode` commit hash is the **pinned scoring build** used for every arm and recorded in every findings note.
- Until a promotion exists, arms A and B cannot be scored on complexity, duplication or mutation.

## Rules for a metric

1. **Deterministic.** Same source tree and same test suite give the same value on every run, on any machine with the same toolchain. No LLM judgement, no unseeded sampling, no wall-clock dependence.
2. **Machine-readable.** Every tool can print JSON (shape below) as well as human text, and exits non-zero only on a gate failure or a tool error, never on a plain measurement.
3. **Honest about absence.** A metric that was not computed is `null`, never `0`.
4. **Versioned.** Every report carries `schema` and `tool` versions.
5. **Not novel.** These are established software-engineering metrics. We claim no novelty in them (Project.md §475).

## Common report envelope

```json
{
  "schema": "1",
  "tool": { "name": "dependency-checker-swift", "version": "0.1.0" },
  "target": { "path": "Sources", "commit": "06e815f", "swift": "6.x" },
  "metrics": { },
  "findings": [ ],
  "gate": { "passed": true, "thresholds": { } }
}
```

- `metrics`: the named values below.
- `findings`: the detail behind a metric, one entry per item (cycle, clone group, survivor, over-threshold function), each with `file`, `line` where relevant, and a stable `id`.
- `gate`: only present when thresholds were supplied. Thresholds are inputs, so they appear in the output.
- Ordering: all lists sorted (by file, then line, then id) so output is byte-identical between runs.

## Metrics by tool

Tool names below are working names for the four capabilities, not products. The `ub-mode` tools (`crapper`, `dryer`, `mutator`) are reference points for the agent to read, not dependencies.

### Dependency checker (first)

| Metric | Unit | Definition |
|---|---|---|
| `components` | count | components found (top-level folder with a Swift source file) |
| `edges` | count | distinct component → module-component edges |
| `cycles` | count | strongly connected components with more than one member |
| `cycle_members` | list | members of each cycle, sorted |
| `ca` | per component | afferent coupling: components that depend on this one |
| `ce` | per component | efferent coupling: components this one depends on |
| `instability` | per component, 0–1 | `ce / (ca + ce)`; `null` if both are 0 |
| `max_depth` | count | longest path after collapsing cycles |
| `rule_violations` | count | edges breaking an allowed/forbidden rule (needs a rules file; later, arm D) |

Only import-level dependencies count until type-reference analysis exists. Imports of modules that are not components (Foundation, SwiftUI) are excluded from the graph and counted as `external_imports`.

### Duplication

| Metric | Unit | Definition |
|---|---|---|
| `clone_groups` | count | groups of structurally identical code above `min_tokens` |
| `duplicated_lines` | count | lines in any clone instance, counted once |
| `duplication_ratio` | 0–1 | `duplicated_lines / total_lines` |
| `largest_clone` | lines | size of the biggest group, with its instance count |

Structural match on SwiftSyntax token streams with identifiers and literals normalised. `min_tokens` is a parameter and part of the output.

### Complexity and coverage (CRAP)

| Metric | Unit | Definition |
|---|---|---|
| `complexity` | per function | cyclomatic: 1 + decision points counted from the syntax tree |
| `coverage` | per function, 0–1 | line coverage from `swift test --enable-code-coverage`; `null` if not run |
| `crap` | per function | `complexity² × (1 − coverage)³ + complexity`; `null` without coverage |
| `max_crap` | number | worst function |
| `over_threshold` | count | functions above the threshold (default 10, the `ub-mode` figure) |
| `function_length`, `nesting_depth` | per function | cheap syntax-tree add-ons |

### Mutation

| Metric | Unit | Definition |
|---|---|---|
| `mutants` | count | mutants generated |
| `killed`, `survived`, `timed_out`, `excluded` | count | outcome of each mutant |
| `mutation_score` | 0–1 | `killed / (mutants − excluded − timed_out)`, with `timed_out` reported separately |
| `survivors` | list | file, line, operator, for each survivor |

Determinism conditions: fixed mutation operator order, no random sampling (or a fixed seed recorded in the report), a fixed per-mutant timeout. Timeouts are the main source of drift, which is why they are excluded from the score and listed on their own. Built on SwiftSyntax; no third-party mutation tool (see the dependency rule).

### Code and tests (no new tool)

`source_lines`, `test_lines`, `test_count`, `assertion_count`, `build_warnings`, `files`. From `git ls-files`, `wc` and `swift test`. These can be computed for every arm today.

## Per-run metrics

Computed by running the pinned measurement tools at each commit the agent makes, after the run, so the output shows how quality moved during it.

| Metric | Definition |
|---|---|
| `delta_per_commit` | each tool metric at consecutive commits |
| `gate_history` | per commit, which gates passed (arms C and D; for A and B, which would have passed) |
| `iterations_to_green` | commits between a gate failing and next passing |
| `regressions` | any metric that got worse between consecutive commits |
| `gate_coverage` | which of the four disciplines (architecture, duplication, complexity, mutation) the agent ran at all |
| final-state scores | every metric above on the result commit |

Behavioural checks from the transcript and git history (ADR 0001, decision 7): failing test committed first, dead code deleted, log matches actions (arms B and up), "attack the premise" followed after repeated failures at one gate. These are checked by reading, and each is reported yes, no or not applicable, with the evidence.

Alongside these, the session benchmarks (cost, tokens, model, agent-active time) from `experiments/setup.md`. Those are measurements, not deterministic quality metrics, and are reported with n.

## Not metrics
- LLM review scores.
- Agent time, tokens or cost as a quality claim.
- Anything from a test suite with timing-dependent tests.
- Third-party or hosted analyser scores (for example SonarQube).

## Build order

Matches the arms (ADR 0001). Arms A and B need no tool before they run. Arm C needs steps 1 to 3, arm D adds step 4.

1. **Complexity and coverage (CRAP).** First, because the others lean on it: coverage plumbing (`swift test --enable-code-coverage`) and a stable function name and identity.
2. **Duplication.** Independent of the others (syntax tree only); can be built at any point.
3. **Mutation.** After step 1. In the reference `ub-mode` tools, `mutator` skips sites the coverage report does not hit, and takes its function names and namespaces from `crapper` (it needs `../crapper` checked out beside it). The Swift version should share that identity and coverage code, not duplicate it.
4. **Dependency checker** (arm D). The extension already exists as the exp-03 baseline and exp-04 result; the metrics brief `experiments/brief-depgraph-metrics.md` in `swift-agentic-quality-engineering` is the workload that adds Ca, Ce and instability.

Each tool is its own agent-built run and its own promotion to `swift-ub-mode`. Arm A and B scoring waits until steps 1 to 3 are promoted. Until then A and B are scored on the dependency metrics and the "Code and tests" row only.

## Open questions
- Which coverage source: SwiftPM's coverage JSON path (`swift test --show-codecov-path`) or `llvm-cov export` from the toolchain? Both are toolchain-provided.
- Per-function CRAP needs a stable function identity across commits (file + qualified name?) for the delta metrics. The reference `crapper` has none: a rename or move is a new entry.
- Reference gate semantics to decide on: `crapper --threshold N` exits 2 when the worst score is higher; `mutator` exits 3 when a mutant survives and 2 when the baseline tests fail; `dryer` reports pairs above a similarity threshold (default 0.82) and exits 0.
- JSON schema as a checked-in file, so agents and tests can validate against it.
