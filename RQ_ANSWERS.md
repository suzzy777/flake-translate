# Draft answers to the research questions (2026-12-30)

Based on 11 papers. For each, an agent rebuilt the tool from the paper, and we ran the rebuilt tool next to the
authors' tool on the same inputs. Loop Invariants (#6) is still running.

## Research questions
- **RQ1:** Does an SE tool paper contain enough detail to rebuild the tool and reproduce its results?
- **RQ2:** Which details needed to reproduce the results are missing from SE tool papers, and which of them change the
  results?
- **RQ3:** Does the authors' released tool reproduce the paper's results, and does its code match the paper's description?
  *(Kept for now; may be dropped because it overlaps with Artisan.)*
- **RQ4:** When the rebuilt tool's results differ from the authors' tool, what causes the difference: missing or wrong
  information in the paper, mistakes by the agent, or the experimental setup (machine, budget)?

## The runs

| # | Paper | Table | Rebuilt tool vs. authors' tool, same inputs | Authors' tool vs. paper |
|---|---|---|---|---|
| 1 | Reynard† | Table 3 (tests) | **Same** in 10/10 rows (1 bad run of 20) | same |
| 2 | Data Repair (βMax) | Table 2 (records repaired) | **Close:** 856 vs. 850 of 900; ±3 in 15/18 rows | released code beats paper (850 vs. 751) |
| 3 | mpatch | automation / F1 | **Close:** automation 51% vs. 48%, F1 0.95 both | — |
| 4 | AccessRefinery | Table 2 (rounds, timing) | Rounds **exact**; timing per round **10–40× off** | same (0.8–1.5×) |
| 5 | CrossGuard (pilot, not in the 42) | Table 3 (block?, FP%, gas) | Block? **221/222**; FP% **91/296**; gas **0/37** (counted vs. paper; theirs ≈ paper) | same (598/600 cells) |
| 6 | PromiseTune | Table 3 (tuning quality) | **Partly:** 33/44 cells within ±0.02 | released code beats paper on 3 systems |
| 7 | P4† | Table 2 (conditions hit) | **Partly:** 57–60% of hits | same (±1%) |
| 8 | Datalog | Table 4 (facts covered) | **Partly:** −34%, −23%, −4%, +50% by domain | unclear (10 runs killed, memory) |
| 9 | DynCA | Table 2 (test-suite size) | **No:** ours ~1.8× bigger | not runnable here (needs ~256 GB RAM) |
| 10 | LogNexus (first test, run by hand) | compression ratio | **Match/better:** 24.5 vs. 22.9, better on 14/16 files (small 2k-line samples) | paper's 88 not checked (small samples; per-dataset τ) |
| 11 | DepReduce | build cost | **No result** from either tool (memory, Bazel version) | — |

† Extra help besides the paper and input data: **Reynard** got hand-written descriptions of the 3 test systems and
settings files, made from the authors' files (one check from the authors' test file helped the agent fix a bug).
**P4** got the authors' type rules, hand-made lists of what to leave out, and one round of feedback during the build.
All other runs used only the paper and the input data chosen by the pipeline.

## RQ1: Does the paper contain enough detail to rebuild the tool and reproduce its results?

**Short answer: enough for the main idea, rarely enough for the exact numbers.**
- In 10 of 11 papers the agent built a tool that runs and fills the whole table. The exception is DepReduce, where
  neither tool produced a result.
- **Matches:** 4 papers (Reynard, Data Repair, mpatch, LogNexus), plus the exact counts in AccessRefinery.
- **Partial:** 5 papers. Some columns match and others don't: CrossGuard, PromiseTune, P4, Datalog, and AccessRefinery's timing.
- **Not reproduced:** 1 paper (DynCA).
- **The paper's conclusions mostly hold for the rebuilt tool, even when the numbers don't.** Examples: P4's rankings of
  its settings, Reynard's effect of each setting, CrossGuard's attack blocking, and PromiseTune's overall trend.
- **What decides a match is the kind of number:**
  - Discrete outcomes that the paper defines are reproduced: tests found, records repaired, rounds, attacks blocked.
  - Numbers that depend on unstated rules usually are not: false-positive rate, timing, search quality, coverage.
- **Comparing with the authors' tool matters:** for Data Repair and PromiseTune the paper's own numbers don't match the
  released code. Comparing only with the paper would have blamed our rebuild.

## RQ2: Which details are missing from the papers, and which of them change the results?

155 gaps across the 6 papers that have a `gaps.csv` (Reynard, Datalog, P4, DynCA, Data Repair, AccessRefinery).
The agents were not equally detailed, so don't compare papers by count.

| Type | Count | Typical example |
|---|---|---|
| Algorithm detail (small rules) | 66 | which test to remove (DynCA); what to do with calls still open (Reynard) |
| Paper contradicts itself or its code | 32 | "remove a random test" but code is greedy (DynCA); paper's sampling ≠ code (Datalog) |
| Metric definition | 16 | what the "single-round" timer covers (AccessRefinery); what counts as a hit (P4) |
| Parameter values | 15 | κ and search rates not given (DynCA); per-dataset thresholds only in README (LogNexus) |
| Environment | 10 | memory (DynCA 256 GB+, Datalog 15 GB/run), threads |
| Data / selection | 9 | which 62 of 70 benchmarks (Datalog); 50 *shortest* vs. random examples (Data Repair) |
| Interface | 6 | input formats, tool flags |

- **Most gaps don't change the result.**
  - 22% (34) had an effect we could see.
  - 49% (76) had none.
  - 29% (45) are unknown.
  - Reynard had 26 gaps and still matched exactly.
- **The few gaps that decide the result:**
  - P4: the heuristics that find the 939 conditions (only 666 found);
  - CrossGuard: which transactions can be false positives;
  - DynCA: κ, the removal rule and the start generators;
  - AccessRefinery: timer scope;
  - PromiseTune: duplicate measurements and min vs. max;
  - LogNexus: per-dataset parameters.
- **Patterns:**
  1. The main design is clear; the small rules ("which first", "when to keep", "what counts") are not.
  2. How the main number is measured is the most damaging omission: timers, hit counts, false-positive rules.
  3. Papers often contradict their own code, so the paper is not a reliable spec even when it is detailed.
  4. Missing resource needs (memory) break the authors' own tool on normal machines: DynCA, Datalog, DepReduce.
- **The agent often knows where it guessed:** it flagged the decisive gap in P4, AccessRefinery and DynCA in `NOTES.md`.
  So a rebuild can point authors at their weakest sections.

## RQ3: Does the authors' released tool reproduce the paper, and does its code match the paper? (kept for now)

"How we know": **ran it** = we ran the authors' tool and counted; **read the code** = we compared the paper's text with
the authors' code.

**Short answer: the authors' tools mostly reproduce the paper's numbers when they can run, but the code often differs
from what the paper describes.**

| Paper | Authors' tool vs. paper's numbers | Code vs. paper's description | How we know |
|---|---|---|---|
| CrossGuard | same: 598/600 cells | per-benchmark hand-written lists not in paper | ran it |
| Reynard | same tests in 10/10 rows; space size differs in 3 | code checks open calls; paper does not | ran it + read the code |
| P4 | same: ±1% | heuristics for the 939 conditions only in code | ran it + read the code |
| AccessRefinery | same: 0.8–1.5× | undocumented pruning and `--rest` mode; table script prints wrong column | ran it + read the code |
| PromiseTune | mostly: 35/48 cells within ±0.02; **code better** on 3 systems | duplicate handling, min/max, normalisation not in paper | ran it + read the code |
| Data Repair | **code better:** 850 vs. 751 of 900 | 50 candidates/step not 1; extra positives; trains on 50 *shortest* (half are test originals); edit-distance search, not the parser described | ran it + read the code |
| mpatch | — | paper simplifies code (distance cutoff, patch flags, 7 vs. 5 classes) | read the code |
| LogNexus | — | per-dataset thresholds/regexes only in README; ablation differs | read the code |
| Datalog | unclear: 10 of 62 runs killed (memory) | sampling differs (random vs. dependency-based); negation direction; probability shortcuts | read the code |
| DynCA | not runnable here (~256 GB RAM) | removal is greedy, paper says random; parameters only in config file | read the code |
| DepReduce | start cost exact (33,159), then OOM | — | ran it |

- **Numbers:** the authors' tool ran fully for 6 papers. It matched the paper in 4 (CrossGuard, Reynard, P4,
  AccessRefinery) and mostly in PromiseTune. In Data Repair, and on 3 PromiseTune systems, the released code does
  **better** than the paper, probably because it is a later version. In 3 papers it could not run fully because of memory
  (DynCA, Datalog, DepReduce). The DynCA and Datalog papers do not state the memory needed (DepReduce not checked).
- **Description:** in every paper where we compared the code, it differs from the text in at least one rule that matters.
- **Why we may still drop it:** this overlaps with Artisan. Our point is narrower: comparing a rebuild only against the
  paper would blame the rebuild for gaps that are really between the paper and its own code.

## RQ4: What causes the differences between the rebuilt tool and the authors' tool: the paper, the agent, or the setup?

| Paper | Main difference | Caused by the paper | Caused by the agent | Caused by the setup |
|---|---|---|---|---|
| AccessRefinery | timing 10–40× | **timer not defined** | own BDD is faster | — |
| CrossGuard | FP% | **FP rule missing** | — | — |
| DynCA | 1.8× larger suites | **parameters missing, contradiction** | slow start generators | authors' tool OOM |
| PromiseTune | 11/44 cells | **duplicates, min/max not stated** | — | — |
| P4 | 57–60% of hits | **heuristics missing** | parser couldn't read new syntax | budget ran out |
| Datalog | −34% … +50% | sampling differs from code | own solver | **memory: 10 runs killed** |
| Data Repair | ours ≈ theirs > paper | **paper ≠ released code** | — | easier data split |
| DepReduce | no result | — | Bazel 7 vs. 6 | **memory** |

- **The paper is the main cause in most papers. The agent is a second cause in a few. The setup (memory) mainly hurts the
  authors' tool.**
- **Not yet measured:** we can't give shares, e.g. "70% paper". That needs the planned experiment: give the agent the
  missing detail, rebuild, and re-run. If the numbers then match, that detail was the cause. AccessRefinery (timer scope)
  and CrossGuard (FP rule) are the cheapest first tests.

## Threats to validity
- **Different setups:**
  - pipeline versions v2–v6;
  - 2 runs got extra help (marked †): Reynard (hand-written input descriptions) and P4 (hand-made lists, feedback
    during the build);
  - LogNexus was the first test, run by hand on small samples (not the pipeline).
- **One build per paper.** We don't know the run-to-run spread of the agent.
- **The model may know the code.** Reynard is likely: the agent wrote internal names from the authors' code.
- **Masking needed hand fixes on every paper.**
- **Machine differences.** That is why we compare with the authors' tool on our machine.
- **11 papers.** Enough for patterns, not for percentages.

## Next steps for the paper
1. Run the rebuild-with-missing-detail experiment on 2–3 papers (answers RQ4).
2. Repeat 2 builds to measure agent spread (strengthens RQ1).
3. Finish Loop Invariants and the remaining runnable papers of the 42.
