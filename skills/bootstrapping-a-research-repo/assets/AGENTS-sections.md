# Sections for the agents file

Paste the sections that apply into the repo's agent instructions (`AGENTS.md`, `CLAUDE.md` or equivalent) and fill
them with the interview's answers. Keep the file lean: when a section outgrows about ten lines of procedure, move it
into a skill and leave a pointer.

## Research

```markdown
## Research: experiments and knowledge

Before any research work, read `docs/knowledge/README.md` and follow its reading order.

- Every experiment has a record and a ledger row in `docs/experiments/` (rules in its README, skill
  `running-experiments`). The ledger check runs in CI.
- Results become findings in `docs/knowledge/findings.md`, with the experiments as evidence.
- Experiments never change the judge: <evaluation paths>. Iterate on <the dev split>; <held-out data> is read only by
  pre-registered confirmation runs, at most 3 per direction per window.
- Confirm on a held-out window that already exists, not on data still to come, unless the record names a `waits:`
  reason.
- What agents may do alone: <the table from the interview>. Everything else waits for <the human>, batched.
```

## Work modes (classify from the diff, never ask)

```markdown
## Work modes

1. **Interactive.** The human is iterating live: edit the main checkout, leave changes uncommitted.
2. **Direct.** The diff touches only docs (records, the ledger, knowledge, plans): commit and push to main.
3. **Autonomous.** Everything else: a worktree branched from the latest remote main, commits there, a merge request,
   merged by <the repo's rule> once the pipeline is green.

The main checkout always stays on main; parallel sessions share it.
```

## Staging and shared files

```markdown
## Staging commits

Stage explicit paths only: never `git add -A`, `git add .`, a bare directory or `commit -a`. Check `git status -sb`
after staging. In the main checkout, commit with `git commit -m "..." -- <paths>`, because sessions share its index.
When a shared file already carries another session's uncommitted edit, commit yours from a detached worktree at the
remote main and push, then move the main checkout to it for your paths only. Never `--autostash` there.
```

## Data

```markdown
## Data rules

- No data in git: no datasets, labels extracted from internal systems, weights, checkpoints, embeddings or
  credentials. Data lives in <the cache or store> and is referenced by path or URI from config. A repo hygiene test
  backs this up (tracked files over 1 MB, data and archive extensions, notebooks with outputs).
- Every training run records its data provenance: source, time range, query or snapshot id, filters.
- Records hold aggregates only, never individual rows.
- <Restricted data rules, if any: what stays separate, and that information may flow into a restricted edition, never
  out of it.>
- New dependencies: <the approval rule>; check the licence first (no copyleft unless <the human> says so) and record
  it.
```

## Tests in a research repo

```markdown
## Test weight

Keep tests light: pure functions on tiny seeded synthetic data, one behaviour per test. A test over 4 s is marked
`slow`; end-to-end runs and statistical checks are always `slow`. While working, run only the tests of the files you
touched, then the fast set. Never assert equality on large byte strings: compare digests.
```

## Keeping agent knowledge current

```markdown
## Keeping agent knowledge current

This file and the repo's skills are maintained by the agents that work here, as part of the work. Watch for: a trap
that cost time, a note that turned out wrong or stale, a multi-step procedure repeated without being written down, a
correction from <the human> that applies beyond the task.

- **Fix small, verified errors directly** (a renamed path, a wrong command) and mention it in the summary.
- **Propose anything larger** (a new skill, a changed rule) at the end of the task, with the exact diff and one line
  on why.
- Always-true conventions go here as short bullets; procedures needed only for some tasks go in a skill whose
  description says when to use it; personal preferences go nowhere in the repo.
- When <the human> sets a rule, write it with the date and their words, so a later agent knows why it exists.
```
