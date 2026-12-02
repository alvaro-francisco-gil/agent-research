---
name: running-experiments
description: Use when planning, running, resuming or writing up an experiment in a research repo run by agents (a training run, a model comparison, a baseline, an ablation, a diagnostic or a count over a dataset), when a result needs a verdict, or when asked to work through a research direction unattended or overnight.
---

# Running experiments

An experiment answers **one question**. It has a prediction written down before it runs, and it leaves behind a
record, a ledger row and updated knowledge. An agent that runs a job and reports a number has done a third of that.

> **Layering.** This skill defines the method. The repo's own instructions (`AGENTS.md`, `CLAUDE.md` or equivalent)
> name the paths, the evaluation code, the dev task and the held-out windows, and **win wherever they differ**.
> Paths below are the defaults the `bootstrapping-a-research-repo` skill creates.

## The record

`docs/experiments/<id>.md`, id `YYYY-MM-DD-<slug>` (the date it was planned). Fields under the title, then nine
sections in this order:

```markdown
# <id>: <one-line title>

- **Status:** planned | running | done | abandoned | crashed
- **Verdict:** supports | refutes | inconclusive | artefact | none
- **Direction:** D-<slug> | none
- **Task:** <evaluation task>@<version>, split(s), label set(s)
- **Data:** dataset or snapshot id, licence or rights class
- **Code:** commit or tag
- **Runs:** run ids, or the script that made them
- **Budget:** planned / used (wall time, GPU time)

## Question
## Prediction
## What would prove it wrong
## Controls
## Setup
## Result
## Skeptic check
## Reading
## Next
```

- **Before the run** (Status `planned`, committed and pushed): Question, Prediction, What would prove it wrong,
  Controls, Setup. Unknown fields say `pending`.
- **A prediction is a number with a direction**: "B beats A by at least 0.05 recall on the dev split". A prediction
  written after the result is worthless; a backfilled record says `not recorded (backfilled)`, never a guess.
- **After the run:** Result, Skeptic check, Reading (what it means), Next (what it suggests), and the fields.
- **Several seeds or models of one question are one experiment.** Result lists each seed; the headline gives the range.
- **Every headline number carries its n and a 95% interval**: `n=59, 0.22 [0.13, 0.34]`. A number without its n is
  not a result. Use Wilson intervals for proportions, bootstrap for the rest.
- **Verdict `none`** is for descriptive runs (a count, a timing, a noise measurement). They still write a prediction,
  so a surprise is visible.
- **One screen where it can be.** Long tables live in the run's output; the record cites them.

## The ledger

`docs/experiments/ledger.md` is one Markdown table, one row per experiment, appended when planned and updated when
done:

```
| id | status | verdict | direction | task | headline | record |
```

`headline` is one line: the main number with n and interval, beside the controls. `-` before the run. No `|` inside
a cell. A check in CI (see the bootstrap skill) fails when a record and its row disagree, a section is missing, or a
status or verdict is not in the lists above. Most broken main branches come from a record pushed without its row.

## The skeptic check: verdicts are earned

`supports` or `refutes` only if **every** item holds. Otherwise `inconclusive`, or `artefact` when a control or a
property of the data explains the result. The Skeptic check section answers each item in one line.

1. **Controls ran.** Trivial baselines on the same task and split (a count, a constant, "time since last event",
   the previous model). **If a control reaches half the model's headline or more, the verdict is `artefact`** until
   explained.
2. **Noise.** A gain counts only when the model's interval lower bound clears the comparator's point estimate. Cells
   below the task's minimum label count support no claim.
3. **Seeds and selection.** A claim about a seed-dependent model holds on at least 2 seeds, each reported. A
   deterministic model needs one run; its seed tests nothing. **A variant picked as the best of several must hold on
   new seeds**, not the ones it was picked on: picking inflates the score.
4. **Calibration.** A claim at an operating point (a false-alarm budget, a threshold) needs the observed rate within
   2x its target, or the record says it isn't.
5. **The judge was frozen.** `git diff <base> -- <evaluation paths>` is empty for the experiment's code.
6. **No look-ahead.** No input carries information from after the prediction time; no hindsight-only channel.
7. **Scope.** The claim names its data. A result on simulated or synthetic data is never written up as a real one.
8. **Held-out data was untouched.** Iteration used the dev split; the held-out window or sealed test was read only by
   a pre-registered confirmation run.

The verdict follows from the items, not from how good the number looks.

## The judge, the dev split and the held-out data

- **The judge** is the evaluation code and task definitions. **Experiments never change it.** Changing it is its own
  change with a new task version, and results across task versions are never compared as equals.
- **Iterate on a dev split.** Stop making variants on one dev set after two experiments on it: the next one fits the
  dev noise.
- **Confirm on a held-out window that already exists**, not on data still to come. Independence comes from a split in
  time or source, not from the calendar:
  - a **back window**: history older than anything the method was chosen or tuned on (weaker on drift; say so);
  - a **rolling forward window**: development stops at a cutoff and the weeks after it stay sealed. When its reads are
    spent, it folds into development and the next window is sealed.
- **Read budget: at most 3 confirmation reads per direction per window**, each its own record with the prediction
  committed first, each listed in a windows table in the repo's experiment rules. A variant picked across reads is
  tuned on the window.
- **Waiting for future data needs a named reason** in the Task field, `waits: <reason>`: the truth has no history,
  the question is about the live system itself, or no window can be built (say why in one line).
- **Point in time.** A replay uses only what was published by each as-of time, as a live run would.

## One experiment, in order

1. **Read the knowledge first** (the `keeping-research-knowledge` skill: the reading order). Resume before starting:
   a ledger row `planned` or `running` is the first job.
2. **Plan it.** Write the record (Status `planned`), the ledger row and its research-map tags. Run the ledger check.
   Commit and push **before** any job starts.
3. **Run it** from a detached worktree at the commit you record, so the code under the result is the code named.
   Long jobs follow `working-as-a-research-agent` ("Running jobs"). Status `running`.
4. **Check it.** Answer the eight items.
5. **Record it.** Result, Skeptic check, Reading, Next, the fields, the ledger row.
6. **Update the knowledge.** Every finding the result confirms, refutes or scopes gets the id in its Evidence (or a
   new finding). Every assumption it tests gets its status. The direction's Progress line moves. Commit and push.

## The loop (a direction, unattended)

- Repeat "one experiment" without asking until the budget is spent, the kill criterion fires, a blocker needs a
  human, or three runs in a row crash.
- **Choose the next experiment from what the last one taught**, not from the original list alone.
- A candidate that wins on dev gets new seeds before a confirmation read.
- Before stopping: records, ledger, findings and the direction's Progress all committed. End with a summary the human
  reads later: experiments, verdicts, findings changed, proposals and blockers.

## Common mistakes

| Mistake | Instead |
|---|---|
| Writing the prediction after seeing the result | Commit it before the run; a backfill says `not recorded` |
| A headline without n, interval or controls beside it | `n=59, 0.22 [0.13, 0.34]`, controls in the same row |
| "Fixing" the evaluation inside an experiment | A separate change, a new task version |
| Pre-registering a read months ahead | Read a held-out window that already exists, today |
| Ending the session with findings untouched | The next agent starts from findings, not from your record |
| Calling a best-of-five variant a win on the seeds it was picked on | New seeds first |
| A fifth variant on the same dev set | Two per dev set, then a new question or a confirmation |
