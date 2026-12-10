# Experiment lifecycle: from a new brief to compared findings

How an experiment is set up, run and recorded, and which artefact is made, used and read by whom. Written 2026-12-08 for clarity. The rules themselves live in `CLAUDE.md`, ADR 0001 and `experiments/setup.md` in `swift-agentic-quality-engineering`. If this page disagrees with them, they win.

## The three roles

| Role | Who | Does | Never |
|---|---|---|---|
| Director | the human | decides, approves, runs the agent in a terminal, pastes prompts | |
| Operator | the Claude session that sets up and observes | writes briefs, observe files, findings, dashboard state; commits | builds the workload or gate tools |
| Experimental agent | a separate Claude Code run | builds the workload from the brief, under one arm's treatment | sees `CLAUDE.md` or observe files |

## The artefacts

| Artefact | Made by | Read by | Lives in | When |
|---|---|---|---|---|
| Brief `brief-<name>.md` | operator | the agent (first prompt, unchanged) | `swift-agentic-quality-engineering/experiments/` on `main` | once, before the first run |
| Observe file `observe-<brief>.md` (from `observe-template.md`) | operator, only if the brief has its own questions | operator | `swift-agentic-engineering/research/experiments/` (outside the repo the branches are cut from) | once, before the first run |
| Pinned starting point (tag) | operator | the agent (it starts from that code) | tag in `swift-agentic-quality-engineering` | only for briefs that extend existing code |
| Promoted tool (`swift-ub-mode/<folder>`) | verbatim copy of an approved agent-built result, committed by the operator | the arms' scoring and gates | `swift-ub-mode` | after the director approves a tool run |
| Arm treatment (skill, gate tools) | operator installs; the agent built the tools | the agent | the experiment branch only | per run, arms B to D |
| Experiment branch `exp-NN-arm-X` | operator | the agent works on it | `swift-agentic-quality-engineering`, never pushed or merged | per run |
| Product code (the workload) | the agent | operator inspects it | the experiment branch | during the run |
| Session transcripts | the harness | operator (benchmarks) | `~/.claude-exp/projects/` | during the run |
| Findings note `exp-NN-arm-X.md` | operator | operator, dashboard | `swift-agentic-engineering/research/findings/` | after each run |
| `dashboard` block (end of the findings note) | operator | `dashgen.py` | inside the findings note | after each run |
| `state.json`, `data.js` | operator edits `state.json`; `dashgen` writes `data.js` | the dashboard page | `dashboard/` (workspace root, unversioned) | whenever status changes |

## Flow: a new brief, then its runs

```mermaid
flowchart TD
    subgraph SETUP["Once per brief (operator)"]
        B1["Write the brief<br/>task, definitions, acceptance criteria, scope<br/>agent-facing content only"]
        B2["Write observe-&lt;brief&gt;.md<br/>brief-specific questions<br/>(only if needed)"]
        B3["Pin a starting point tag<br/>(only if the brief extends existing code)"]
        B4["Add an open item and update state.json<br/>run dashgen"]
        B1 --> B2 --> B3 --> B4
    end

    subgraph RUN["Once per arm, same brief unchanged (A, B, C, D)"]
        R1["Cut branch exp-NN-arm-X from main"]
        R2["Install the arm's treatment on the branch<br/>A none, B skill, C skill and gates, D plus architecture check<br/>pin and record the ub-mode commit for B and up"]
        R3["Director launches the agent<br/>CLAUDE_CONFIG_DIR=~/.claude-exp, permissions off"]
        R4["Give the agent the brief as the first prompt<br/>no coaching, count later operator messages as interventions"]
        R5["Agent builds the workload and stops"]
        R1 --> R2 --> R3 --> R4 --> R5
    end

    subgraph OBSERVE["After the agent stops (operator)"]
        O1["Capture benchmarks from transcripts, git and swift test"]
        O2["Read observe-&lt;brief&gt;.md and inspect the result against it"]
        O3["Write the findings note from the template<br/>plus the dashboard block<br/>null for anything not measured"]
        O4["Run dashgen, commit the findings"]
        O5["Delete the exp branch, it is throwaway"]
        O1 --> O2 --> O3 --> O4 --> O5
    end

    COMPARE["Compare arms: same questions, answers side by side<br/>B against C is the main comparison"]

    B4 --> R1
    R5 --> O1
    O5 -->|"next arm, same brief"| R1
    O4 --> COMPARE
```

## Who sees what

```mermaid
flowchart LR
    subgraph AGENT["Visible to the agent (on its branch)"]
        A1["Brief"]
        A2["Arm treatment"]
        A3["setup.md and findings template"]
    end
    subgraph OPERATOR["Operator only"]
        P1["Observe file"]
        P2["Findings notes"]
        P3["Dashboard, ADRs, metrics spec"]
        P4["CLAUDE.md"]
    end
```

The brief and `setup.md` sit on the agent's branch, so they hold nothing the agent should not know. Anything that reveals what will be scored belongs on the operator side.

## Rules that keep arms comparable

- The brief is never edited to suit a run. If its wording must change, record the revision in the brief's note, and only before runs under it.
- The observe file's questions are fixed once the first run starts. A question that does not apply to an arm (for example "did a gate change anything" in arm A) is answered "n/a", not dropped.
- Arms A and B are scored with the same pinned build of the arm C tools, so the measurements come from the same instruments (`research/experiments/metrics-spec.md`, "Measurement is separate from treatment").
- A recorded failure is a valid result. A working tool is a bonus.

## What is shared and what is per brief

- **Shared by every brief and arm:** interventions, cost, gates available and run, behavioural checks (`findings-template.md`, "Capture benchmarks" in `setup.md`).
- **Per brief:** the observe file.
- **Per run:** the branch, the findings note and its dashboard block.

## Promoting a tool

A gate tool is built by the agent in its own run, on an experiment branch. Promotion copies the approved result into `swift-ub-mode`, the clean copy that arms are scored with. The rules (`swift-ub-mode/README.md`, `metrics-spec.md`): the director approves, the copy is verbatim with no operator edits, and there is one commit per promotion naming the source branch and commit.

The operator runs one script, and its code is the record of the procedure:

```
python3 scripts/promote.py <folder> --branch exp-NN-arm-X --path <tool folder in the branch> --tag <tag> --approved
```

`--approved` means the director approved the result, and the script refuses without it. `--dry-run` checks and reports without changing anything. `--tag` tags the result commit so the build stays reachable after the throwaway branch is deleted. It then shows as "Built" on the dashboard once the tag is set as `built_tag` in `state.json`, which is still a manual edit.

The script stops without changing anything if the branch or path is missing, `swift-ub-mode` has uncommitted changes, a tag points at a different commit, or the copy would be identical. Otherwise it copies from the branch's committed state, makes one commit touching only that folder with the `Promoted-From: <branch>@<commit>` trailer that `dashgen` reads, runs `dashgen`, and prints the new `swift-ub-mode` commit. That hash is the pinned scoring build to record in the findings notes. The tests are `scripts/test_promote.py`.

**Build rule:** a tool is built inside one named folder on its branch (`<folder>/` matching its `swift-ub-mode` folder in `state.json`, e.g. `depgraph/`), as a self-contained package with its own manifest, sources, tests and fixtures. Tool briefs must say so. `promote.py --path` takes that folder, so promotion needs no restructuring.

Otherwise, if the tool is not in a single folder of its branch (as with the exp-03 `depgraph`, built at the repo root), restructure it first with a plain headless agent run (`claude -p`, same config dir and flag as experiments). This is tool prep, not an experiment: no brief, arm or findings note.

Not covered: a tool with no `swift-ub-mode` folder yet is created by the script, but the folder must be listed in `state.json`.

## Gaps still open

- The comparison of result-commit metrics against the baseline commit has no written procedure yet, because the gate tools do not exist.
- Nothing flags a brief that lacks an observe file. The skeleton is `research/experiments/observe-template.md`, and `setup.md` step 6 and `findings-template.md` now point to the file.
