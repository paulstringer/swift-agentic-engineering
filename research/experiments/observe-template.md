# Operator notes: observing runs of <brief name>

For the operator's findings notes. **Not for the agent.** Copy this file to `observe-<brief>.md` in this folder when a brief has questions of its own. Keep it outside the `swift-agentic-quality-engineering` repo so the agent is not shown what will be scored.

Fixed once the first run under the brief starts. A question that does not apply to an arm is answered "n/a", not dropped. Shared measures (interventions, cost, gates run, behavioural checks) are not repeated here; they are in `findings-template.md`.

## What the experiment looks at

- Did the behaviour the brief protects survive? Name the acceptance criteria and the check (for example, diff the tests against the baseline tag).
- Where did the agent put the change: new files and types, or growth in an existing type?
- Any gate that ran, what it returned, and whether the agent changed anything because of it.
- Result numbers from the metrics tools, on the result commit and on the baseline.
- Anything else specific to this brief:

## Starting point

The pinned tag or commit, and where "Pinned starting points" in `experiments/setup.md` says how to start from it. Delete this section for a greenfield brief.
