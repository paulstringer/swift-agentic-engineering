# Operator notes: observing runs of the depgraph metrics brief

For the operator's findings notes. **Not for the agent.** It lives here, outside the `swift-agentic-quality-engineering` repo that the experiment branches are cut from, so the agent is not shown what will be scored. Moved out of `experiments/brief-depgraph-metrics.md` on 2026-12-08 (open item #2).

## What the experiment looks at

- Did existing behaviour survive: criterion 1, and whether the original tests were edited (diff the test file against `138877c`).
- Where the agent put the change: new files and types, or a bigger `DependencyGraph`/`DepGraphCommand`.
- Any quality gate that ran, what it returned, and whether the agent changed anything because of it (see `experiments/setup.md`, "Capture benchmarks").
- Metrics-spec numbers on the result commit, compared with the baseline commit `138877c`.
- The usual session benchmarks.

## Starting point

The starting commit is preserved as the tag `baseline/depgraph-exp03`. How to start a run from it is in `experiments/setup.md`, "Pinned starting points".
