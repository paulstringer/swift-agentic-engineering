# ADR 0001: Move from SwarmForge packs to single-agent verification regimes

- Status: Accepted
- Date: 2026-10-30

## Context

The research question is unchanged: can established quality disciplines
(architecture, duplication, complexity, mutation, tests) work as executable
feedback for coding agents (Project.md §4)?

Experiments exp-01 to exp-04 used Uncle Bob's SwarmForge as the environment,
with the condition being the pack size (two-, four-, six-pack).

Two things have changed.

**1. The upstream rationale for the swarm has gone.** Agentic Discipline
episode 7 says a single agent used to handle only small tasks, so larger work
needed a coordinating harness such as SwarmForge. Models have since improved
and a single agent can take larger tasks. The episode says it is time to
"step away from the swarm-forge harness" in favour of "a disciplined approach
to using a single agent."
Source: https://cleancoders.com/episode/agentic-discipline-7 (public summary
only; the episode itself has not been viewed).

**2. Our own runs showed the pack was not the variable.** From exp-04
(two-pack):

- The task met 8 of 8 criteria in about 3 minutes of agent-active time for
  0.81 USD. One agent could plausibly have done it.
- No quality gate ran. The constitution names Clojure tools (`crap4clj`,
  `clj-mutate`) with no Swift counterpart, so the only feedback was the test
  suite and the cleaner's review.
- Swarm overhead hit the measurements: launch-line truncation recurred
  (exp-01, exp-04), setup sessions cost about 0.84 USD, more than the task, and
  the board cannot distinguish "queued" from "being worked on" (exp-01).
  Git hooks also leak onto `main`.

So a four- or six-pack run would mostly add agents, not gates, and would
risk a false "gates do not help" result when the real result is "the gates
were absent".

Bob's replacement is the `ub-mode` skill plus four tools.

- `SKILL.md` is a prose discipline: TDD, smallest edit, subtract before adding,
  root-cause fixes, behaviour tests, and gates by threshold (CRAP below 10,
  duplication rank 0.8 or above eliminated, mutants killed), plus a log and
  small ordered commits.
- `crapper`, `dryer`, `mutator` and `uml-viewer` are separate tools. `uml-viewer`
  is a human-facing view and is not mentioned in the skill.
- The skill gives no tool invocations or stop rules.

Sources: https://github.com/unclebob/ub-mode (README),
https://github.com/unclebob/ub-mode/blob/master/SKILL.md. The tool repos have
not yet been read, so their CLI and output formats are unknown.

## Decision

1. **Single agent is the environment.** Experiments run one Claude Code agent.
   SwarmForge is no longer the experimental environment. exp-01 to exp-04 are
   kept as the swarm-era baseline.
2. **The condition is the verification regime, not the pack.** This is the
   Agent A/B/C design already in Project.md §12, plus one arm:

   | Arm | Agent gets |
   |---|---|
   | A | Tests only |
   | B | + `ub-mode` skill (instruction only, no tools) |
   | C | + skill + gate tools (complexity/coverage, duplication, mutation) |
   | D | + architecture (dependency direction) check |

   B against C separates discipline in prose from enforcement by a failing
   gate. That comparison is the main result sought.
3. **Briefs stay fixed.** Existing briefs are reused unchanged. Results
   from the new environment are compared with exp-04 only with the change of
   environment noted.
4. **Gate tools are built by the agent and consumed by it.** Following Bob's
   advice (point the agent at the reference tools and build your own), they are
   not ports. Existing Swift tools (for example for mutation) are evaluated
   before anything is built (Project.md §8).
5. **The skill is a pinned treatment.** Each run records the `ub-mode` commit
   hash. Unmodified use credits the source. A modified copy is a different
   treatment and is named as such.
6. **`uml-viewer` is deferred.** It helps humans. Dependency direction enters as
   an agent-facing gate in arm D.
7. **Measures change.** Pack-era counts (handoffs, panes) drop. Added measures
   are behavioural and checkable from the run: failing test committed first,
   dead code deleted, log matches actions, and the "attack the premise" rule
   followed after repeated failures at one gate. Cost, wall-clock, human
   interventions, and quality metrics stay.

## Consequences

- `CLAUDE.md` rules and the experiment pattern, `Project.md` §5 and §17
  (tasks 4 to 5), `experiments/setup.md` and `teardown.sh`, and `ROADMAP.md`
  (SwarmForge items) are now out of date. They are changed only after this ADR
  is accepted.
- The operator no-hand-written-product-code rule is kept, because it protects
  the experiment. Its subject changes from "SwarmForge builds it" to "the
  experimental agent builds it under a fixed brief".
- The four- and six-pack runs (exp-05 onward) are cancelled, not run.
- Swift-specific work reduces to the gate tools, since the skill is generic.
  The existing dependency-graph prototype becomes the architecture gate for
  arm D.
- Positioning is unaffected, and arguably clearer: the work is about controls
  and verification around coding agents, with no dependency on a third-party
  framework.

## Open items

- Read the `crapper`, `dryer` and `mutator` repos for invocation and output
  formats before writing the arm C brief.
- Confirm whether the episode itself says more about the "new wrinkle" on
  Crap, Mutate and Dry.
- Decide whether a skill-only arm B can run before any Swift gate exists
  (it can, and it is the first run to do).
- exp-01 to exp-04 compared packs on briefs that suit one agent. Whether that
  weakens their value as baselines is open.

## Amendment 2026-12-07

- **Decision 4 narrowed.** Existing Swift mutation tools are no longer evaluated as candidates. The gate and measurement tools use Apple first-party dependencies only (toolchain, `apple/swift-syntax`, `apple/swift-argument-parser` and other `apple/*` packages), with no third-party packages and no commercial or hosted analysers. See `research/experiments/metrics-spec.md`, "Dependency rule".
- **Scoring is separate from treatment.** Arms A and B are scored after the arm C tools exist, with the same pinned build as arm C. See the metrics spec, "Measurement is separate from treatment".

## Clarification 2026-12-08: why the dependency check is arm D, not a step of arm C

The decision above lists the architecture check as arm D without stating why it is not part of arm C. The reasons below are inferred from how the arms are built, not recorded at the time of the decision.

1. **Arms are cumulative, so each step isolates one treatment.** D adds the architecture check on top of C. Folding it into C would mix three code-level gates and one structural gate, so a C result could not be attributed to any one of them. Keeping D separate allows a C-against-D comparison of what the architecture check adds.
2. **B against C stays clean.** That comparison separates discipline in prose from enforcement by a failing gate, and is the main result sought. C therefore holds only the code-level gates (complexity/coverage, duplication, mutation).
3. **The check is a different kind of feedback.** The C gates judge local code quality. A dependency-direction check judges structure across modules, and only informs a brief that has enough layering to violate.
4. **Readiness differs.** The dependency-graph prototype is still an investigation (Project.md, Task 5). Putting it in C would block arm C on the tool furthest from ready. As arm D it can follow without delaying B against C.

**Trade-off:** treating the dependency check as part of C would lose the C-against-D comparison.
