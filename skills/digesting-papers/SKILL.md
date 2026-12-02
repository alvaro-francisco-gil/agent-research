---
name: digesting-papers
description: Use when reading a paper, preprint, benchmark or open-source project for a research repo run by agents, or when asked what the state of the art is for one of the repo's tasks.
---

# Digesting papers

A paper read here leaves three traces: **a digest** an agent can act on, **an updated state-of-the-art page**, and,
when it changes what to try, **a proposed direction**. Reading without writing these is lost work: the next agent
reads the same paper again.

## Steps

1. **Check the index** (`docs/knowledge/papers/README.md`). If a digest exists, update it.
2. **Read the paper itself**, not a summary or an abstract. Mark `abstract only` when that is all you could reach.
   Note the licences of the paper and of any code, weights or data it releases.
3. **Check the paper against itself.** Do the headline claims match its tables? Do the stated settings match the
   figures? Is a dataset it calls "real" real by that dataset's own documentation? Write discrepancies down.
4. **Write the digest** `docs/knowledge/papers/<firstauthor-year-topic>.md`:

   ```markdown
   # <title> (<first author>, <year>)
   - **Link:** <url> | **Read:** full text | abstract only | **Date read:** YYYY-MM-DD
   - **Licences:** paper, code, weights, data
   - **Task:** which of our tasks it informs
   ## What they compute (in our terms, not theirs)
   ## Data and protocol (event definition, tolerance, split, operating point)
   ## Reported numbers (selected, in prose, each with its protocol; never a copied table)
   ## Discrepancies
   ## What it means for us (findings it touches, directions it suggests)
   ```

5. **Update the index row** and **the state-of-the-art page**: the method-family row with its best reported numbers
   and their protocol, datasets, gaps. Link the digest from every claim it supports.
6. **If it changes what to try**, propose a direction (`proposing-directions`).
7. Commit digest, index and state-of-the-art page together.

## Comparing their numbers with ours

A number without its protocol does not go on a state-of-the-art page. Comparable only if:

| Their result | Comparable with ours only if |
|---|---|
| Recall, precision or F1 on events | Same event definition, matching tolerance and false-alarm budget |
| Point-adjusted F1 (common in time-series anomaly papers) | Never: point adjustment inflates scores |
| Per-time-step scores with a step tolerance | Never as an event result: no event matching, no budget |
| Numbers on simulated data | Their simulator's assumptions are stated, and ours are known |
| Accuracy on imbalanced classes | The class balance is stated; accuracy hides the rare class |

## Rules

- **Copyright:** notes and short quotes only. Never paste a paper's text, tables or figures into the repo.
- **Dependencies:** using a paper's code, weights or dataset is a new dependency. Check its licence first, and follow
  the repo's dependency rules.
- **Data terms bind everything trained on the data.**

## Common mistakes

- Copying the abstract as "the method": say what they actually compute.
- A headline number without its dataset, tolerance and operating point.
- A digest with the state-of-the-art page left unchanged: the page is what the next agent reads.
