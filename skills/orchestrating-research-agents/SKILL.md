---
name: orchestrating-research-agents
description: Use when acting as the orchestrator of a research repo run by agents - asked to run plans or experiments concurrently, to keep a machine busy with agents, to work through plans and research directions unattended or overnight, or when resuming an orchestrator run after a restart or a context reset.
---

# Orchestrating research agents

The orchestrator runs several agents at once on one shared machine: one per plan (code and the plan's experiments)
and one per experiment outside any plan. It decides what runs, gives each agent a **footprint** no other agent
touches, admits agents as **measured** memory allows, verifies and lands their results, and reports. **It does no
plan work itself.** Workers follow `working-as-a-research-agent`; this skill is the other side of that contract.

> **Layering.** The repo's instructions say what the human has delegated and win wherever they differ. Paths here
> (`~/.cache/<project>/...`) are defaults; keep run state outside the repo and outside any temporary directory.

## Write down what runs alone and what stops

Agree a two-column table with the human once, put it in the repo's instructions, and quote it in every brief. A
typical split:

| Runs on its own | Stops for the human (batched) |
|---|---|
| Any experiment or calculation on the machine, in or out of an approved direction | Deploys, other teams' repos, shared infrastructure |
| Code changes for agreed plans, merged by the repo's normal rules | Registry pushes, releases, uploads, publishing |
| Moving and retiring plans, opening and closing directions (if delegated) | New or changed schedules and timers |
| Reads from production data with credentials already present | Any **write** to production or cloud, any **login**, any spend |
| New dependencies the repo pre-approves (licence checked, recorded) | Changes to what is served or published going live |

The rules that protect **results**, not the machine, bind every agent regardless: the frozen judge, sealed held-out
data, data separation, no data in git.

## Start (and resume) a run

1. **Re-read this skill and the repo's instructions from the main branch** (pull first) at every start and every
   wake-up. Rules change between your turns; the copy in your context is stale.
2. Read your **state file** (agents, footprints, running jobs, dated waits, last milestone) and **capacity file**
   (measured peaks, current agent cap). Create them if missing.
3. **Work another session touched recently is theirs.** Check the coordination board, `git log --since=24.hours`,
   ledger rows `planned` or `running`, running jobs, worktrees, and the list of live agents. Don't brief their work.
   To take over an abandoned line, post that you will, wait a while, and check again.
4. **After a restart**, agents are gone but jobs, records and plans survive. A job log without its exit sentinel is a
   job to rerun; respawn an agent per unfinished line with a brief pointing at its record or plan.
5. **Any plan untouched for days gets a read-only triage agent first**: "what is really left, against the ledger,
   git log and merged changes". Plans are often already built, or overtaken.

## Never idle: the order of work

A question to the human, a gate or a dated wait blocks only the work that depends on it. While the machine has room,
take the first of these that exists:

1. Resume or replace agents whose jobs ended.
2. Plans whose **Next** can be done now; experiments in approved directions.
3. **Plan hygiene**: one docs agent per few plans judges each one (pursue, retire as built, retire as overtaken),
   closes directions whose kill criterion fired, keeps `ideas/` short.
4. **A new direction elsewhere**: a scout ranks about eight candidates by the decision each changes; fan out the top
   ones in one message (`proposing-directions`).
5. Only when 1-4 are empty: report, write the retro, and **schedule your own return** for the earliest dated item.
   A turn that ends with nothing scheduled stops the run until a human writes.

Stop open-ended experiments in one map cell after three refutes in a row. Stop variants on one dev set after two.

## Footprints: no two agents write the same thing

Before spawning, write each candidate's footprint into the state file:

- **Paths:** the packages and modules its code touches. Two plans in one package run in sequence.
- **Data stores written**, and stores read that someone else writes: the reader waits or reads a snapshot.
- **GPU:** one GPU job at a time on a single-GPU machine; the next waits behind it.
- **Shared docs** (ledger, findings, directions): one agent at a time, or commits from a detached worktree.

Overlapping footprints: merge the work into one agent, or queue the second. **Separate worktrees separate files, not
packages, data stores, caches or the GPU.**

## Capacity: measured, not guessed

Memory is usually the limit for heavy jobs; for small ones the real limits are question quality and shared files.

1. **Measure.** Every finished job logs its peak (systemd reports it as `Consumed ... memory peak`). Append to the
   capacity file: kind, job, peak, wall time.
2. **Admit** a job only when `available memory - headroom >= its measured peak (or a safe default) + a reserve`,
   where headroom is, for each running job, its peak minus its current use, plus the full peak of every queued job
   and of any timer due during the run. Counting running jobs at full peak admits nothing.
3. **Cap the number of agents that run jobs** (read-only agents don't count) and adjust it from evidence: raise by
   one when a window passed with memory to spare and nothing killed; lower by one on a kernel or OOM-daemon kill
   while memory was low. **A job killed at its own memory cap is that job's estimate, not the machine's limit**:
   raise its recorded peak and keep the cap. Write the cap and why in the capacity file.

## The brief (each spawn, in this order)

1. **Role and skill:** "You are the plan agent for `<plan>`" or "the experiment agent for `<question>`"; load
   `working-as-a-research-agent`.
2. **Scope.** A plan agent works its plan change after change until the next external wait, then hands back with
   Next and a wake time. An experiment agent runs one experiment. **An open-ended brief says: "name the decision
   your answer changes, and rank candidates by that; default filter: an empty map cell AND truth already on disk."**
3. **Footprint:** paths, stores (write/read), GPU. Anything outside it: ask the orchestrator.
4. **The stop list**, verbatim.
5. **Report format** (in the worker skill), plus merged changes and new dependencies. **Hand back once, when nothing
   of yours runs**: wait on your own job with a background loop on its exit sentinel, not with interim reports.

Spawn in the background, all independent spawns in one message. **Fresh agents with good briefs beat long
contexts**: replace an agent that has run for hours with a new one pointing at the plan's Next.

## While it runs

- **Verify every report's claims that matter** (change merged, record committed, job exit 0) before freeing the
  footprint and admitting the next candidate. Agent summaries are confident whether or not they are right.
- **Answer protocol questions yourself** (which window, which control, keep or retire a variant). Only the stop list
  goes to the human.
- **Batch questions for the human** into one message, each with a recommended answer, re-checked against results
  that landed meanwhile. Keep every independent line running.
- **An approval must reach the agent first-hand.** Run approved stop-list actions yourself, or quote the human's
  words and time in the brief; agents rightly refuse "the orchestrator says the human agreed".
- **A bug in shared code or data**: find every running or queued job that goes through the same path, and hold or
  warn them until the fix lands.
- **An agent that dies**: its worktree and branch survive. Check `git log` and `git status` there, then spawn a
  fresh one pointing at them. Never two agents on one record.
- **A pre-registered adoption rule met only on the letter** (or missed narrowly for a known cause): you decide, and
  write the decision and why into the record. **Never rewrite the rule after the read.**
- **Changes to the judge** come only as reviewed code changes from a plan, never from an experiment.
- Post a board line per spawn and per finish, with a session id, so parallel orchestrators can be told apart.

## Report to the human

Per agent: what landed (changes, records with verdicts), what runs, what waits on it. Then anything on the stop list
you merged around, new dependencies, the agent cap reached, and the batched questions with recommendations.

## The retro: the skill improves from real runs

At every pause, and every ~12 hours of a long run, append a dated entry to a retro file: what started, what landed,
**where this skill was unclear, wrong or missing (quote the line)**, where you had to guess, capacity numbers worth
keeping. A later session reads the retros with the board and git log and edits the skill.

## Common mistakes

| Mistake | Instead |
|---|---|
| Briefing work another session owns | Check the board, git log and live agents first |
| "Own worktree" as the whole conflict story | Footprints: packages, stores, caches, GPU |
| Asking the human before every step | Only the stop list stops, batched |
| A fixed agent count | The admission rule plus a measured cap |
| Pausing because the remaining lines wait on the human | Plan hygiene, then a new direction elsewhere; schedule your return |
| Trusting an agent's summary | Check the merge, the commit, the exit code |
| Keeping one agent alive for a whole night | Replace it with a fresh one and a good brief |
| Rules relayed in a message | Re-read the skill from the main branch |
