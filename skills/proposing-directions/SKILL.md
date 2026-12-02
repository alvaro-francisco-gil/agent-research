---
name: proposing-directions
description: Use when asked what to research or try next, when an experiment or a paper changes the picture, at the end of an experiment session, when the list of research directions looks stale or ranks something a finding contradicts, when the agents have run out of runnable experiments, or when asked where the research has gaps or which assumptions are untested.
---

# Proposing directions

A direction is a line of research: a question, a budget, the first few experiments and a result that would end it.
Good directions come from **the decision they change**, not from what would be clever to try.

> **Layering.** Who may open a direction without asking is the human's call and belongs in the repo's instructions.
> This skill assumes the format in `keeping-research-knowledge`.

## Start from the decision

Before anything else, write down **which decision or product your answer changes**: what gets built, kept, dropped,
shipped or trusted if the answer is yes, and if it is no. Rank candidates by that.

Without this step, agents drift towards questions that are interesting, well-posed and low-stakes, refute them one
after another, and the night produces nothing that matters. With it, even a "no" comes fast, because the agent knows
what would settle it.

Default filter when nothing else steers: **an empty or thin map cell AND the truth is already on disk** (labels,
reference data or an evaluation that exists today). Questions that need data still to come wait behind those.

## Steps

1. **Read first:** findings, directions (with the Phase), the ledger (including `planned` and `running` rows, so you
   don't duplicate one), the assumptions, the research map's coverage and the state-of-the-art page of the task.
   **Search the archives** for the idea: a closed direction may have tried it.
2. **Verify what the proposal rests on.** The data exists and can be reached, the code reads its format, its licence
   or terms allow the use. Check, and write what you checked and when in Why.
3. **Write each proposal** with every field of the direction format. The kill criterion is a number on a named task
   and split, or a count; never "if it doesn't work".
4. **Re-rank the table** by **information per cost**: cheap experiments that can overturn a finding or unblock others
   go first. A direction waiting on a third party drops below runnable ones.
5. **Open it** if the repo's instructions delegate that to agents: status `approved`, Approved
   `agent YYYY-MM-DD (<the delegation it relies on>)`, a modest default budget. Never raise a budget the human set.
6. **Tell the human** in the session's report: each new or moved direction with its one-line why, cost and kill
   criterion. They can drop or re-rank any; that is final.

## Finding candidates fast: the scout

When several agents need work at once, spawn **one read-only scout** first. It reads the knowledge and returns about
eight candidates, each with: the decision it changes, the map cell, the assumption it tests, the truth already on
disk, the cost, and the kill criterion. Then fan out the top ones in one message, one agent each. A good scout feeds a
whole night of agents.

## Quality bar

| Ready when | Not ready when |
|---|---|
| It names the decision it changes | It is interesting |
| Its kill criterion is a number on a named task and split | "If it doesn't work" |
| Its first experiment fits the dev split | It needs the held-out data to say anything |
| It cites findings by id | It restates a plan |
| It names the data rights and new dependencies it needs | It assumes a dataset is free to use |
| In `explore`, it lands in an empty or thin cell or tests an untested assumption | It is the fourth variant in a full cell |

## Rules

- Never reopen a direction the human dropped; never change the Phase.
- Building code goes through a plan and the normal review flow; the direction links the plan.
- Dropping a direction: status `dropped`, with the experiment that ended it, moved verbatim to the archive.
- Results from restricted data never motivate a direction for an open or general edition, if the repo has both.
