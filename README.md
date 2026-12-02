# agent-research

Conventions for research run by coding agents: experiments that agents plan, run and judge, knowledge they keep for
the next agent, and an orchestrator that keeps one machine busy with several of them at once.

An agent asked to "try a few things overnight" will run jobs and come back with numbers. Most of those numbers are
noise, some beat a baseline nobody ran, one was tuned on the data it was then scored on, and by the next morning
nobody, human or agent, remembers which was which. The model is not the problem. The missing piece is the discipline
a careful research group keeps by habit: predictions written down first, controls beside every number, an
evaluation nobody touches, held-out data read sparingly, and a written memory of what the group believes and why.

This plugin packages that discipline as skills, for Claude Code, Codex, Cursor, Gemini and anything else that can
read a `SKILL.md`. It grew out of a few months of agents running hundreds of experiments in one repo, mostly
unattended; every rule below exists because its absence cost a night.

## The rules

**1. One experiment, one question, a prediction first.** Every experiment has a record whose Question, Prediction,
"What would prove it wrong" and Controls are committed *before* the job starts. A prediction written after the result
is worthless, and a backfilled one says so.

**2. Verdicts are earned, not read off the number.** `supports` or `refutes` only after an eight-item skeptic check:
controls ran (a control at half the headline or more makes it an artefact), the gain clears the noise (lower bound
over the comparator's point estimate), two seeds, best-of-N re-run on new seeds, calibration at the operating point,
the evaluation untouched, no look-ahead, and scope named. Every number carries its n and interval.

**3. The judge is frozen.** Experiments never change the evaluation code. Changing it is its own reviewed change with
a new task version, and results across versions are not compared as equals.

**4. Confirm on held-out data that already exists.** A back window older than anything you tuned on, or a rolling
forward window development stops short of, answers today. At most three reads per direction per window. Waiting for
future data needs a named reason.

**5. Knowledge is written down, with its evidence.** Findings (status, confidence, scope, evidence), directions
(budget, kill criterion), untested assumptions, and archives where closed entries move verbatim. A finding changes
only with an experiment cited. Every agent reads them first; every experiment updates them.

**6. Map the research space so the gaps show.** Every experiment is tagged on a few axes; a generated coverage table
shows the empty cells. In the explore phase, no more than three experiments in a row in one cell; after three
refutes in a cell, move on.

**7. Start from the decision.** Every open-ended brief says: name the decision your answer changes, and rank by that.
Without it, agents pick clever, low-stakes questions and refute them one after another.

**8. Many agents, one machine: footprints and measured capacity.** Each agent gets paths, data stores and GPU no other
agent writes. Jobs run as supervised units with memory caps and an exit sentinel, through a queue that gates on
measured memory. The number of agents rises and falls with evidence, not guesses.

**9. Survive being cut off.** Records committed before the run, a board line per milestone, the next step written
down, branches pushed after every green commit, run state outside `/tmp`. A fresh agent resumes from files, never
from a dead agent's context.

**10. Fresh agents with good briefs beat long contexts.** Workers do one task and hand back once. The orchestrator
verifies their claims, answers protocol questions itself, batches questions for the human with a recommendation each,
and keeps a retro that improves its own skill.

## What ships

| Skill | Purpose |
|---|---|
| `running-experiments` | The record, the ledger, the skeptic check, the judge, held-out windows, and the unattended loop |
| `keeping-research-knowledge` | Findings, directions, assumptions, archives, the reading order and the research map |
| `proposing-directions` | Decision-led proposals with kill criteria, ranked by information per cost; the scout |
| `digesting-papers` | A digest, an updated state-of-the-art page, and when numbers from papers are comparable |
| `orchestrating-research-agents` | Autonomy table, footprints, capacity admission, briefs, never-idle order, retro |
| `working-as-a-research-agent` | Running jobs that survive restarts, git with parallel agents, scope and the report |
| `bootstrapping-a-research-repo` | Interview, scaffold, and specifications for the ledger check, the map generator and a job queue |

## Install

**Claude Code**

```
/plugin marketplace add alvaro-francisco-gil/agent-research
/plugin install agent-research
```

On Claude Code 2.1.275 or later, one step does both:

```
/plugin install agent-research --marketplace alvaro-francisco-gil/agent-research
```

**Codex**

```
codex plugin marketplace add alvaro-francisco-gil/agent-research
codex plugin add agent-research@agent-research
```

**Cursor**: the repo ships a `.cursor-plugin/` manifest pointing at the same `skills/` directory.

**Any other agent**: clone the repo and point your agent at `skills/`, or copy a skill directory into wherever your
tool keeps skills. Each skill is one Markdown file with YAML frontmatter.

> **Status.** The practices have been used daily, in one repo, with Claude Code. This packaging is new: the manifests
> follow the shape of the author's other plugins and are checked in CI, but installs from this marketplace have not
> yet been observed in Codex, Cursor or Gemini.

## The checks are written, not shipped

This repo contains no code. The bootstrap skill's [checks.md](skills/bootstrapping-a-research-repo/assets/checks.md)
specifies three small tools with acceptance scenarios: a **ledger check** (records and ledger agree), a **map
generator** (coverage tables, the phase rule) and a **job queue** (memory gate, per-store write locks, `--after`,
priority). Your agent writes them in your repo's language and makes every scenario pass.

## Try it

- "Set this repo up for agent research." The bootstrap interviews you (tasks and judge, held-out data, what agents
  may do alone, data rules, map axes, the machine), then scaffolds.
- "Run the noise floor on the dev split." A record with a prediction, the controls, two seeds, a verdict of `none`.
- "What should we try next?" Proposals that name the decision they change, with a kill criterion.
- "Work through the approved directions overnight." The orchestrator spawns agents with footprints, admits them by
  measured memory, and leaves a report and a retro.

## Privacy and data

The skills are Markdown instructions. They make no network requests and collect nothing. Everything they produce is
ordinary files in your repo and, for running jobs, in a cache directory on your machine.

## Layering

The skills define the method. Everything specific to your repo (the evaluation paths, the dev split, the windows,
what agents may do without asking, the map's axes) belongs in your own agent instructions, **which win wherever they
differ**.

Works well with [agent-plans](https://github.com/alvaro-francisco-gil/agent-plans) (where plans live and how they
move) and [agent-record](https://github.com/alvaro-francisco-gil/agent-record).

## Support

Questions and bugs: [GitHub issues](https://github.com/alvaro-francisco-gil/agent-research/issues).

## Licence

MIT. See [LICENSE](LICENSE).
