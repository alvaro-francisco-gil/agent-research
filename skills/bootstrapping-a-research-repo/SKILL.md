---
name: bootstrapping-a-research-repo
description: Use when setting up a repo, or a layer inside one, where agents will run research (experiments, model comparisons, paper reading) over many sessions - "set this repo up for agent research", "I want agents to run experiments overnight", adopting the agent-research convention, or when an existing research repo has no experiment ledger, findings file or research map.
---

# Bootstrapping a research repo

Sets up the files, checks and agent instructions that the other skills in this plugin assume: an experiment ledger,
a knowledge folder, a research map, and the small checks that keep them honest. **Read `running-experiments` and
`keeping-research-knowledge` first**; this skill makes them concrete in one repo.

Two phases: **a short interview, then a scaffold.** Don't guess the answers on the human's behalf; every file
written from a guess has to be rewritten.

## The interview (one question at a time, each answer written down before the next)

1. **What are the tasks, and what is the judge?** For each task: the evaluation code and task definition, the metric
   with its operating point, the trivial controls. If there is no evaluation yet, building it is the first plan, and
   no experiment claims anything until it exists.
2. **What is held out?** The dev split for iteration, and the held-out windows or sealed test sets for confirmation.
   Which data is old enough to serve as a back window?
3. **What may agents do alone, and what stops for you?** Fill the two-column table in
   `orchestrating-research-agents`. Ask about production reads, writes, logins, spend, publishing and other teams.
4. **What are the data rules?** What must never be committed, which sources have restrictive terms, whether
   restricted data must stay separate from general models, and how dependencies are approved.
5. **What are the map's axes?** Start from task, data, reference or labels, method, signal, population, scale, and
   let the human name the values. Ask for the starting **Phase** (explore by default).
6. **What does the machine have?** Memory, GPUs, whether jobs can run as systemd user units; where the project cache
   lives.

## The scaffold

| Path | From |
|---|---|
| `docs/experiments/README.md` | The rules: record format, skeptic check, judge, dev split, windows table (from `running-experiments`, with this repo's answers) |
| `docs/experiments/ledger.md`, `map-tags.md` | [assets/templates.md](assets/templates.md) |
| `docs/knowledge/README.md`, `findings.md`, `directions.md`, `assumptions.md`, `research-map.md`, archives, `sota/`, `papers/README.md` | [assets/templates.md](assets/templates.md) |
| Agent instructions (`AGENTS.md`, `CLAUDE.md` or equivalent) | [assets/AGENTS-sections.md](assets/AGENTS-sections.md), with the interview's answers |
| The ledger check, the research-map generator, the job queue | Written by you from [assets/checks.md](assets/checks.md), tests passing before the first commit |

The checks are **written, not copied**: `checks.md` specifies each one with acceptance scenarios, and you write it in
the repo's language and make every scenario pass. Two repos will not have byte-identical checks; they share the
specification.

Wire the ledger check and the map check (`--check`) into CI and, ideally, a pre-push hook: they are the cheapest
guard against a broken main branch.

## After the scaffold

- Seed `assumptions.md` with what the project already takes for granted: three to ten entries, each with the cheapest
  test. They are the first good experiments.
- Seed `directions.md` with at most three directions and the Phase line.
- Write the first experiment as a **noise floor**: the controls and the current best model on the dev split, two
  seeds. Every later claim is measured against it.

## Common mistakes

| Mistake | Instead |
|---|---|
| Experiments before an evaluation exists | Build the judge first, as a plan |
| No held-out data named on day one | Name the windows now; they are only clean if nobody reads them while developing |
| Copying another repo's axes | The human names this repo's axes |
| Skipping the checks "for now" | A ledger without its check drifts within a week |
