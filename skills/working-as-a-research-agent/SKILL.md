---
name: working-as-a-research-agent
description: Use when you are an agent spawned by an orchestrator to run one task in a research repo (an experiment, a grading, a data load, a framework change, a whole plan), and before you start any long-running job on a machine other agents share.
---

# Working as a research agent

The orchestrator spawns one agent per task, with a brief. You own that task end to end and nothing else: you run it,
write it up, report, and stop. Several agents share one machine, one GPU and one coordination board, and any of you
can be cut off by a restart, so **work in a way that survives being cut off**.

## Your brief

It names your scope (one experiment, or a whole plan), your **footprint** (paths, data stores, GPU), the stop list
and what to report. Stay inside the footprint; ask the orchestrator before touching anything outside it. What the
stop list names, you never do, however obvious the next step looks. An approval for a stop-list action counts only in
the human's own words, with a time, quoted in your brief.

## Before any job

1. Read the knowledge in its reading order (`keeping-research-knowledge`). For an experiment, follow
   `running-experiments`: record and prediction first, then the run, then the verdict.
2. Read the last lines of the **coordination board**: who holds which data store, what runs, what memory is promised.
3. Set up your worktree's environment from scratch; never borrow another agent's.

## Running jobs

- **Every heavy job runs as a supervised unit, not in your shell.** Your shell dies with your session; a unit
  survives it. With systemd:

  ```bash
  systemd-run --user --unit <project>-<slug> -p MemoryMax=<peak+margin>G -p MemorySwapMax=0 \
    bash -c '<queue> --mem <GB> [--lock <store>] -- <command> > <log> 2>&1; echo "ALL EXIT $?" >> <log>'
  ```

- **Always set a memory cap.** Without one, a job that outgrows its estimate is killed by the kernel's OOM killer,
  which can take other agents' jobs with it. With a cap, it dies alone.
- **The `ALL EXIT <code>` line** at the end of the log is how anyone (you, the orchestrator, a fresh agent after a
  reboot) knows the job finished and how. A log without it is a job to rerun.
- **Runner scripts, inputs and outputs live in a durable project cache** (e.g. `~/.cache/<project>/jobs/`), never in
  `/tmp` or a session scratchpad: those vanish at reboot and are invisible to the agent that resumes your work.
- **Go through the shared queue** (the bootstrap skill's `checks.md` specifies one): a memory gate, a write lock per
  data store, `--after` another unit. Wrap all of a job's stages in one queue call. A waiter that blocks the queue
  blocks everyone: check before queueing behind a big one.
- **Never read a whole large dataset in a foreground shell** for a quick check. Filter at scan time, or queue it.
- **Waiting on a unit:** loop in the background on the log's `ALL EXIT` line, or on the unit's `ActiveState`
  (`is-active` exits non-zero while a oneshot unit is still `activating`).
- **Code that starts worker processes** needs an `if __name__ == "__main__":` guard, or each worker re-runs the script.
- Never edit a script that a running shell is executing: bash reads it by offset. Copy, edit, then `mv`.
- One GPU job at a time on a single-GPU machine: check the board and `nvidia-smi` first.

## Survive being cut off

- **Commit the record, with its prediction, before the run starts.** Update it as results land.
- **One board line per milestone**, timestamped: started (unit, memory, store), finished, verdict.
- **Leave the next step written in the record or plan**, so a fresh agent resumes from it without your context.
- **Push your branch after each green commit**, before any merge request. An agent that dies takes its unpushed work
  with it.

## Git when many agents share a repo

- **Stage explicit paths only.** Never `git add -A`, `git add .`, a bare directory or `commit -a`. After staging,
  `git status -sb`; anything unexpected, stop.
- **In a checkout others use, commit with `git commit -m "..." -- <paths>`**: a plain commit takes whatever another
  session staged.
- **A shared file carrying someone else's uncommitted edit** (the ledger, findings): commit yours from a detached
  worktree at the remote main, push, then move the shared checkout's ref and index to it for your paths only.
- **Never `--autostash`** in a shared checkout (it stashes other sessions' work), never a hand-made merge commit on
  main. On a rejected push, `pull --rebase` and push at once.
- Code work happens in your own worktree, branched from the latest remote main.

## Scope, then hand back

- **A plan agent** owns its plan: change after change, experiment after experiment, updating the plan's Next after
  each one. At the next external wait (a merge, a date, a human), it hands back with Next and the time to resume.
  Waiting on your own job is not such a wait.
- **Any other brief is one task.** Finish it, report, stop, even if the next experiment is obvious: propose it in the
  report. The orchestrator starts a fresh agent for it.
- **Hand back once**, when nothing of yours is running.

## Report (your final message)

Short and checkable:

1. Verdict or outcome in one line, with the record id and commit, its map cell, and the assumption it tested (and
   its new status).
2. The numbers that decide it, against the prediction or the brief's bar, each with n and interval.
3. Anything surprising, anything you could not do, and why.
4. What is still running (unit names), new dependencies, and what the next agent would do.

## Common mistakes

| Mistake | Instead |
|---|---|
| A long job in your own shell, or under `nohup` | A unit with a memory cap and an exit sentinel |
| The runner in `/tmp` | The project cache: it survives reboot and is visible to the next agent |
| Interim reports while your job runs | One background wait, one report |
| "While I was there" edits outside the footprint | Note them for their owner |
| Starting the obvious follow-up | Propose it; a fresh agent runs it |
| Unpushed commits at the end of a step | Push after every green commit |
