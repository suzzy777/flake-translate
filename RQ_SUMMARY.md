# RQ results: short summary (2026-12-30)

12 papers. For each, an agent rebuilt the tool from the paper; we ran the rebuilt tool and the authors' tool on the
same inputs and compared both with the paper. Full details: `RQ_ANSWERS.md`.

## RQ1: Does the paper contain enough detail to rebuild the tool and reproduce its results?
**Enough for the main idea, rarely enough for the exact numbers.**
- 4 match: Reynard, Data Repair, mpatch, LogNexus.
- 5 partly match: AccessRefinery, CrossGuard, PromiseTune, P4, Datalog.
- 1 doesn't match: DynCA.
- 1 has no result from either tool: DepReduce.
- Loop Invariants doesn't count yet: a setup bug on our side means it needs a rerun.
- Counts the paper defines clearly come out the same (tests found, records repaired, attacks blocked). Numbers that
  depend on rules the paper doesn't state usually don't (timing, false-positive rate, coverage).
- The paper's conclusions mostly still hold for the rebuilt tool, even when the numbers don't.

## RQ2: What details are missing from the papers, and do they change the results?
- 199 gaps in 7 papers. Most are small rules the paper never states ("which one first", "what counts"); 40 are
  places where the paper contradicts itself or its code.
- Most gaps don't change the result: 27% visibly did, 46% didn't, 27% unknown.
- The gaps that matter are mostly about **how the main number is measured** (timers, hit counts, false-positive
  rules) and missing parameter values.
- Papers often don't say how much RAM the tool needs (the authors' DynCA tool needs about 256 GB).

## RQ3: Does the authors' own tool reproduce the paper, and does its code match the paper? (kept for now)
- Mostly yes when it can run: 5 of 7 matched the paper, and PromiseTune mostly did.
- In Data Repair the released code does better than the paper (850 vs. 751 records repaired).
- 3 authors' tools ran out of RAM on our machine (DynCA, Datalog, DepReduce).
- In every paper we checked, the code differs from the text in at least one rule that matters.

## RQ4: What causes the differences: the paper, the agent, or the setup?
- **Mostly the paper:** missing details, unclear text, or text that doesn't match the code.
- **The agent's own mistakes** matter in 3–4 papers (P4, Datalog, AccessRefinery, and probably Loop Invariants).
- **The setup** (too little RAM) mostly stopped the authors' tools, not ours.
- No percentages yet. That needs the follow-up test: give the agent the missing detail, rebuild, and check whether
  the numbers then match.

## Next steps
1. The missing-detail test on 2–3 papers (for RQ4).
2. Repeat 2 builds to see how much the agent's results vary (for RQ1).
3. Rerun Loop Invariants after fixing the setup bug.
4. Run more papers from the 42.
