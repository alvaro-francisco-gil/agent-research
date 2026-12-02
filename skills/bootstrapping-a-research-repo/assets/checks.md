# The checks: specification and acceptance scenarios

**Specification version:** 0.1.0 (the agent-research plugin)

This plugin ships no code. You write each check below from this file, in the repo's language (Python 3 with the
standard library only, and POSIX `sh` plus `flock` for the queue, by default), run every scenario listed for it in a
scratch directory, and wire the first two into CI before the first experiment is recorded. Put a comment at the top
of each check naming this file and its version.

| Check | Default path | In CI |
|---|---|---|
| ledger check | `tests/test_experiments.py` (or `scripts/ledger_check.py`) | yes |
| map generator | `scripts/research_map.py` (`--check` in CI) | yes |
| job queue | `scripts/job-queue`, installed to `~/.cache/<project>/scripts/` | no |

A scenario that cannot be run as written is a defect in this file: run the closest honest equivalent and say so.

---

## 1. Ledger check

**What it is for.** The record format and the ledger are what every agent reads; it is easy to push one without the
other. This check fails fast when they disagree.

**Behaviour.** Reads `docs/experiments/ledger.md` and every `docs/experiments/<id>.md` whose name starts with a date.
Fails (exit 1, one line per problem) when:

- the ledger's header is not exactly `| id | status | verdict | direction | task | headline | record |`;
- an id is not `YYYY-MM-DD-<kebab-slug>` or appears twice;
- a ledger row has no record file, or a record has no ledger row;
- a record's title line is not `# <id>: <title>` with its own id;
- a record lacks one of the fields Status, Verdict, Direction, Task, Data, Code, Runs, Budget, or one of the nine
  sections, or has them out of order;
- a status or verdict is not in the lists in `running-experiments`, or the ledger row's status or verdict differs
  from the record's;
- a record with Status `done` and Verdict `supports` or `refutes` has an empty Skeptic check section;
- a record's `record` cell does not link `[<id>](<id>.md)`.

**Scenarios.**

1. An empty ledger (header only) and no records: exit 0.
2. One well-formed record and its row: exit 0.
3. Same as 2, the row's status `running` and the record's `done`: exit 1, output names the id and both values.
4. A record without a ledger row: exit 1, output names the id.
5. A record missing `## Controls`: exit 1, output names the id and the section.
6. Sections in the wrong order (Result before Prediction): exit 1.
7. Verdict `maybe`: exit 1.
8. A `done`, `supports` record whose Skeptic check is empty: exit 1.
9. A file `docs/experiments/README.md` (no date prefix): ignored, exit 0.

## 2. Map generator

**What it is for.** Makes the empty places in the research visible and enforces the phase rule mechanically.

**Inputs.** The vocabulary table between `<!-- vocabulary:start -->` and `<!-- vocabulary:end -->` in
`docs/knowledge/research-map.md` (columns axis, value, meaning); `docs/experiments/map-tags.md` (header `id` then
one column per axis, in vocabulary order); the ledger's ids, in ledger order; `docs/knowledge/assumptions.md` and its
archive (`### A-<slug>: claim`, `- **Status:**`, `- **Cells:** axis=value & axis=value; ...` or `-`); the last
`**Phase: ...**` line of `docs/knowledge/directions.md` (default `explore`).

**Configuration** (constants at the top): `CELL_AXES`, the axes whose first values define an experiment's cell
(default data, reference, method); `PAIRS`, the two-axis tables to show; `THIN = 2`.

**Modes.** No flag: rewrite the section between `<!-- coverage:start -->` and `<!-- coverage:end -->`. `--check`:
validate and exit 1 if anything is invalid or the section would change. `--print`: print the section, change nothing.

**Validation** (fails in every mode): a ledger id without a tags row or the reverse; a tag value not in the
vocabulary, or repeated in one cell; a wrong cell count; an assumption without an `A-<slug>` id, claim, Status or
Cells; a status outside `untested | tested-holds | refuted`; an assumption cell naming an unknown axis or value.

**The generated section**, in order:

1. One line: phase, number of experiments tagged, how many are model experiments (method other than only `census`).
2. **Last experiments and their cells**: the last ten ledger ids with their cell, and the length of the current run
   in one cell. When the phase is `explore` and the run is three or more, a line saying the next experiment must
   leave that cell.
3. **Two-axis tables** for each pair in `PAIRS`, counting model experiments (an experiment with several values counts
   in each), with empty cells shown as `0` and thin ones marked.
4. **Untested assumptions** with their cells and the count of experiments in each.

**Scenarios.**

1. Vocabulary with two axes, no experiments, no assumptions: the section says 0 experiments; tables are all `0`.
2. Three experiments in a row with the same cell, phase `explore`: the section reports a run of 3 and the warning line.
3. Same, phase `exploit <that cell>`: no warning.
4. A tag value not in the vocabulary: exit 1 in every mode, output names the id, axis and value.
5. A ledger id without a tags row: exit 1.
6. Run without flags twice: the second run changes nothing; then `--check` exits 0.
7. Edit a tag, run `--check` without regenerating: exit 1 (stale section).
8. A census-only experiment: counted in the total, not in the two-axis tables.

## 3. Job queue

**What it is for.** Many agents, one machine. Without a gate, three agents start memory-heavy jobs at once and the
kernel kills one at random, often someone else's.

**Command line.** `job-queue [--mem GB] [--lock NAME]... [--after UNIT]... -- command...`

**Behaviour.**

- `--after UNIT`: wait until that systemd user unit is no longer active.
- `--lock NAME`: hold an exclusive `flock` on `<locks>/store-NAME.lock` for the whole command (a write lock per data
  store). Write `<locks>/store-NAME.holder` (time, owner, pid) for humans; it is informational, the lock is the truth.
- `--mem GB`: wait until `MemAvailable` in `/proc/meminfo` is at least GB. Waiters larger than a small threshold
  (default 2 GB) first take a shared **start lock**, so two waiters never start on the same free memory, and the lock
  is **held for a while after start** (default 10 minutes) so the new job reaches its working size before the next
  measurement. Small jobs skip the start lock and only wait for their memory, so one big waiter cannot block them.
- **Priority:** while any `<locks>/priority-*.waiting` file exists, `--mem` waiters yield before taking the start lock.
- Log each wait and the start and exit to stdout, prefixed with a timestamp. Exit with the command's exit code.
- Overrides by environment for testing: lock directory, meminfo path, poll seconds, hold seconds, small threshold.
- **Installed copy:** units call the installed copy by path. Update it by writing a temp file next to it and `mv`;
  never edit it in place, because running shells read it by offset.

**Scenarios** (with a fake meminfo file, a temp lock directory, a 1-second poll and a 2-second hold):

1. No options: runs the command, exit code passes through (`-- sh -c 'exit 3'` exits 3).
2. `--mem 4` with fake MemAvailable at 2 GB: waits; set it to 6 GB: starts within one poll.
3. Two `--mem 4` waiters, memory raised to 6 GB: only one starts within the hold time.
4. A `--mem 1` job while a `--mem 8` waiter holds the start lock: starts at once.
5. Two jobs with `--lock a`: the second starts only after the first exits; with `--lock a` and `--lock b`, both run.
6. A `priority-x.waiting` file present: a `--mem` waiter does not start until it is removed.
7. Kill the holder of `--lock a`: the next waiter gets the lock (the lock dies with its process; the `.holder` file
   may remain and is ignored).
