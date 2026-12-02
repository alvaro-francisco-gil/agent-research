---
name: keeping-research-knowledge
description: Use before any research work in a repo run by agents (an experiment, a paper, a proposal), when an experiment ends and its result has to change what the project believes, when recording an assumption, when a finding, direction or assumption closes, or when asked where the research has gaps or what the project currently believes and why.
---

# Keeping research knowledge

Agents forget everything between sessions. What survives is what was written down, so a research repo keeps **what
it believes, why, what to try next, and what it takes for granted** in a few files every agent reads first and
updates as part of every experiment. Not as a chore at the end: an experiment that leaves the knowledge untouched is
unfinished.

> **Layering.** The repo's instructions name the files and win wherever they differ. Defaults below are what
> `bootstrapping-a-research-repo` creates under `docs/knowledge/`.

## The files

| File | Holds | Changes when |
|---|---|---|
| `README.md` | The reading order, the map of this folder, project-wide rules | A rule or a file changes |
| `findings.md` | Claims, with status, confidence, scope and evidence | An experiment confirms, refutes or scopes one |
| `directions.md` | Ranked lines of research with budget and kill criterion, and the **Phase** | One opens, moves, closes |
| `assumptions.md` | Things our results take for granted that no experiment has tested | A result rests on a new one |
| `research-map.md` | Axes of the research space, the phase rule, generated coverage | A ledger row is added |
| `sota/<task>.md` | What the field knows per task: method families, protocols, best numbers | A paper is digested |
| `papers/` | One digest per paper read, and an index | A paper is read |
| `*-archive.md` | Closed findings, directions and tested assumptions, moved **verbatim** | Something closes |

## Reading order (put it in the README)

1. `findings.md`, all of it.
2. `directions.md` (what is approved, in which order, and the Phase), then `research-map.md` and `assumptions.md`.
3. The ledger. Open only the records you need.
4. The state-of-the-art page of your task.
5. Only then the plans, for how things are built.

**Archives are not read up front.** Open one when tracing why something changed, or before proposing something a
closed direction may already have tried. An id cited without a hit in the live file is in its archive.

## Formats

**A finding**

```markdown
### F-<slug>: <the claim in one sentence>
- **Status:** supported | refuted | open | artefact
- **Confidence:** low | medium | high
- **Scope:** which data (real or simulated), which subsets, which task version
- **Evidence:** <experiment ids>
- **Since:** YYYY-MM-DD
<two to five lines: why we believe it, and what would change our mind>
```

- **A finding changes only with an experiment cited in Evidence.** No edits from opinion, a paper or a conversation:
  those become a direction or an assumption.
- **Confidence `high` only with real labels or a mechanism shown directly.** Simulated-only results are `medium` at most.
- Refuted findings, and artefacts that still warn against a setup, **stay live**: they stop the next agent from
  repeating the mistake. A retracted or superseded finding moves verbatim to the archive.

**A direction**

```markdown
### D-<slug>: <the question, in one line>
- **Status:** proposed | approved | blocked | running | done | dropped
- **Approved:** <who, when, in their words> | -
- **Budget:** <GPU-hours, experiments>
- **Why:** <finding ids and state-of-the-art points it rests on>
- **Map:** <cells of the first experiments, the coverage rows that show them empty or thin, the assumption tested>
- **Experiments:** <the first two to four, in order, each small>
- **Cost:** <compute, data, code to build>
- **Expected gain:** <what we learn if it works, and if it fails>
- **Kill criterion:** <an observable result on a named task and split that ends it>
- **Gates:** <data rights, new dependencies, changes to the judge, other directions first>
- **Progress:** <one line per experiment, newest last>
```

A ranked table sits at the top of `directions.md`, with the **Phase** line (`**Phase: explore.**` or
`**Phase: exploit <cells>.**`). How to propose: the `proposing-directions` skill.

**An assumption**

```markdown
### A-<slug>: <what we take for granted>
- **Status:** untested | tested-holds | refuted
- **Cells:** axis=value & axis=value; ...   (where on the map it matters)
- **Rests on it:** <findings, directions>
- **Test:** <the cheapest experiment that would check it>
```

Untested assumptions are the cheapest source of good experiments. A tested one moves verbatim to the archive with the
experiment id.

## The research map

Tag every experiment on a handful of axes, in `docs/experiments/map-tags.md` (one row per ledger row, same commit).
Typical axes: **task, data, reference or label source, method, signal, regime or population, scale**. The repo picks
its own values; the vocabulary is a table in `research-map.md`.

A small generator (specified in the bootstrap skill's `checks.md`) reads the tags and rewrites a coverage section:
two-axis tables of counts, empty and thin cells (thin is 1 or 2 model experiments), the last experiments and their
cells, and the untested assumptions per cell. It exists so that the **empty places become visible**: after many
experiments, a team tends to keep trying variants on one input and one method without noticing.

**The phase rule** (the human sets the phase; agents never change it):

- **explore:** a new experiment lands in an empty or thin cell, or tests an `untested` assumption. **At most three
  experiments in a row in one cell**; seeds, re-reads and re-grades count.
- **exploit `<cells>`:** go deep in the named cells; the three-in-a-row limit is lifted there only.
- After **three refutes in a row in one cell**, move to another cell or task, in either phase.

## Rules

- **Close by moving, not deleting.** Done or dropped directions, tested assumptions, retracted findings: moved
  verbatim to the archive, with the reason. The live files stay short enough to read in full.
- **Keep the human's notes separate.** Strategy notes and research notes the human writes are sources: read them,
  never edit them. Where the evidence contradicts them, say so in a finding and cite it.
- **Rules carry their rationale.** When the human sets a rule, write it with who, when and their words. A later agent
  that knows why a rule exists can tell when it applies.
- Every experiment updates: findings (Evidence), assumptions (Status), the direction (Progress), the map (tags).

## Common mistakes

| Mistake | Instead |
|---|---|
| Editing a finding because a paper disagrees | Propose a direction or record an assumption; findings move on experiments |
| Deleting a refuted finding | Keep it live: it is the warning the next agent needs |
| Live files that grow forever | Move closed entries verbatim to the archives |
| Proposing something a closed direction already tried | Search the archives first |
| A record committed without its map tags | Same commit, or the coverage check fails |
