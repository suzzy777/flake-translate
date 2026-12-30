# Draft answers to the research questions (2026-12-30)

Based on 12 papers. For each, an agent rebuilt the tool from the paper, and we ran the rebuilt tool next to the
authors' tool on the same inputs.

## Research questions
- **RQ1:** Does an SE tool paper contain enough detail to rebuild the tool and reproduce its results?
- **RQ2:** Which details needed to reproduce the results are missing from SE tool papers, and which of them change the
  results?
- **RQ3:** Does the authors' released tool reproduce the paper's results, and does its code match the paper's description?
  *(Kept for now; may be dropped because it overlaps with Artisan.)*
- **RQ4:** When the rebuilt tool's results differ from the authors' tool, what causes the difference: missing or wrong
  information in the paper, mistakes by the agent, or the experimental setup (machine, budget)?

## The runs

"Ours" = the tool the agent rebuilt from the paper. "Theirs" = the authors' released tool, run on our machine with the
same inputs. "Paper" = the number printed in the paper.

| # | Paper (table) | What is measured | Ours | Theirs | Paper | Ours vs. theirs |
|---|---|---|---|---|---|---|
| 1 | Reynard (Table 3) | number of tests per benchmark | same as theirs in 10/10 rows (1 bad run of 20: 535 vs. 635) | same as paper | same numbers as theirs | **Match** |
| 2 | Data Repair (Table 2) | records repaired, of 900 (higher = better) | 856 | 850 | 751 | **Match** |
| 3 | mpatch | automation rate (higher = better); F1 | 51%; 0.95 | 48%; 0.95 | not comparable: we used the authors' 85-patch check set; the ordering of tools is the same | **Match** |
| 4 | LogNexus (first test, by hand, small samples) | compression ratio (higher = better) | 24.5 | 22.9 | 88 (full datasets, not comparable) | **Match** (ours better on 14/16 files) |
| 5 | AccessRefinery (Table 2) | rounds; time per round at 15 statements (lower = faster) | 1024; 7.2 µs | 1024; 242 µs | 1024; 275 µs | **Partial:** rounds exact, timing 10–40× off |
| 6 | CrossGuard, pilot (Table 3) | cells matching the paper: blocked? / FP% / gas | 221/222; 91/296; 0/37 | 598/600 cells match | (the reference for the cell counts) | **Partial:** blocking matches, FP% and gas don't |
| 7 | PromiseTune (Table 3) | tuning quality, 44 comparable cells (lower = better) | 33/44 cells within ±0.02 of theirs | overall 0.059 | overall 0.069 | **Partial** |
| 8 | P4 (Table 2) | conditions hit in 12 h, e.g. setting C2 (higher = better) | 338 (57–60% of theirs over all settings) | 560 | 560 | **Partial** |
| 9 | Datalog (Table 4) | facts covered, average of domain SC (higher = better) | 2,823 (by domain vs. theirs: −34%, −23%, −4%, +50%, on runs where both finished) | 2,566 (killed runs count as 0; 10 of 62 killed, RAM) | 4,012 | **Partial** |
| 10 | DynCA (Table 2) | test-suite size, e.g. dreamcast (lower = better) | 954 (~1.8× paper overall) | 702, run killed (needs ~256 GB RAM) | 503 | **No** |
| 11 | Loop Invariants (Table 1) | tasks verified by Frama-C, of 42 / 321 / 236 (higher = better) | 0 / 129 / 18 | 31 / 177 / 67 | 32 / 182 / 63 | **No** |
| 12 | DepReduce | build cost | no result (Bazel version) | no result (RAM) | not compared (no final result from either tool) | **No result** |

## RQ1: Does the paper contain enough detail to rebuild the tool and reproduce its results?

**Short answer: enough for the main idea, rarely enough for the exact numbers.**
- In 11 of 12 papers the agent built a tool that runs and fills the whole table. The exception is DepReduce, where
  neither tool produced a result.
- **Matches:** 4 papers (Reynard, Data Repair, mpatch, LogNexus), plus the exact counts in AccessRefinery.
- **Partial:** 5 papers. Some columns match and others don't: CrossGuard, PromiseTune, P4, Datalog, and AccessRefinery's timing.
- **Not reproduced:** 2 papers (DynCA, Loop Invariants).
- **The paper's conclusions mostly hold for the rebuilt tool, even when the numbers don't.** Examples: P4's rankings of
  its settings, Reynard's effect of each setting, CrossGuard's attack blocking, and PromiseTune's overall trend.
- **What decides a match is the kind of number:**
  - Discrete outcomes that the paper defines are usually reproduced: tests found, records repaired, rounds, attacks
    blocked. The exception is Loop Invariants: tasks verified is a count, but it depends on the verifier setup, which the
    paper does not describe.
  - Numbers that depend on unstated rules usually are not: false-positive rate, timing, search quality, coverage.
- **Comparing with the authors' tool matters:** for Data Repair and PromiseTune the paper's own numbers don't match the
  released code. Comparing only with the paper would have blamed our rebuild.

## RQ2: Which details are missing from the papers, and which of them change the results?

199 gaps across the 7 papers that have a `gaps.csv` (Reynard, Datalog, P4, DynCA, Data Repair, AccessRefinery, Loop Invariants).
The agents were not equally detailed, so don't compare papers by count.

| Type | Count | Typical example |
|---|---|---|
| Algorithm detail (small rules) | 85 | which test to remove (DynCA); what to do with calls still open (Reynard) |
| Paper contradicts itself or its code | 40 | "remove a random test" but code is greedy (DynCA); paper's sampling ≠ code (Datalog) |
| Metric definition | 20 | what the "single-round" timer covers (AccessRefinery); what counts as a hit (P4) |
| Parameter values | 17 | κ and search rates not given (DynCA); per-dataset thresholds only in README (LogNexus) |
| Environment | 13 | RAM needed (DynCA 256 GB+, Datalog 15 GB per run), number of threads |
| Data / selection | 15 | which 62 of 70 benchmarks (Datalog); 50 *shortest* vs. random examples (Data Repair) |
| Interface | 8 | input formats, tool flags |

- **Most gaps don't change the result.**
  - 27% (54) had an effect we could see.
  - 46% (92) had none.
  - 27% (53) are unknown.
  - Reynard had 26 gaps and still matched exactly.
- **The few gaps that decide the result:**
  - P4: the heuristics that find the 939 conditions (only 666 found);
  - CrossGuard: which transactions can be false positives;
  - DynCA: κ, the removal rule and the start generators;
  - AccessRefinery: timer scope;
  - PromiseTune: duplicate measurements and min vs. max;
  - LogNexus: per-dataset parameters;
  - Loop Invariants: the `loop assigns` clauses and the verifier's flags and proof scripts.
- **Patterns:**
  1. The main design is clear; the small rules ("which first", "when to keep", "what counts") are not.
  2. How the main number is measured is the most damaging omission: timers, hit counts, false-positive rules.
  3. Papers often contradict their own code, so the paper is not a reliable spec even when it is detailed.
  4. The authors' own tool runs out of RAM on a normal machine: DynCA (needs ~256 GB), Datalog (~15 GB per run),
     DepReduce (>19 GB). The DynCA and Datalog papers do not say how much RAM is needed (DepReduce not checked).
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
| mpatch | not checked: we ran both tools on the authors' 85-patch check set, not the paper's full data | paper simplifies code (distance cutoff, patch flags, 7 vs. 5 classes) | read the code |
| LogNexus | not checked: we ran both tools on small 2,000-line samples, not the paper's full logs | per-dataset thresholds/regexes only in README; ablation differs | read the code |
| Datalog | unclear: 10 of 62 runs killed (RAM) | sampling differs (random vs. dependency-based); negation direction; probability shortcuts | read the code |
| DynCA | not runnable here (~256 GB RAM) | removal is greedy, paper says random; parameters only in config file | read the code |
| Loop Invariants | same: 31 / 177 / 67 vs. paper 32 / 182 / 63 | the pipeline around the algorithm is not in the paper (loop assigns, verifier flags, proof scripts, `gcc -E`, `goto`, 17 built-in profiles); failure columns were filled in by hand | ran it + read the code |
| DepReduce | start cost exact (33,159), then OOM | — | ran it |

- **Numbers:** the authors' tool ran fully for 7 papers. It matched the paper in 5 (CrossGuard, Reynard, P4,
  AccessRefinery, Loop Invariants) and mostly in PromiseTune. In Data Repair, and on 3 PromiseTune systems, the released code does
  **better** than the paper, probably because it is a later version. In 3 papers it could not run fully because of RAM
  (DynCA, Datalog, DepReduce). The DynCA and Datalog papers do not state the RAM needed (DepReduce not checked).
- **Description:** in every paper where we compared the code, it differs from the text in at least one rule that matters.
- **Why we may still drop it:** this overlaps with Artisan. Our point is narrower: comparing a rebuild only against the
  paper would blame the rebuild for gaps that are really between the paper and its own code.

## RQ4: What causes the differences between the rebuilt tool and the authors' tool: the paper, the agent, or the setup?

| Paper | Main difference | Caused by the paper | Caused by the agent | Caused by the setup |
|---|---|---|---|---|
| AccessRefinery | timing 10–40× | **timer not defined** | own BDD code instead of JavaBDD (paper names it) | — |
| CrossGuard | FP% | **FP rule missing** | — | — |
| DynCA | 1.8× larger suites | **parameters missing, contradiction, start generators not named** | — | authors' tool OOM |
| PromiseTune | 11/44 cells | **duplicates, min/max not stated** | — | — |
| P4 | 57–60% of hits | **heuristics missing** | **parser couldn't read newer syntax (goal was clear)** | budget ran out |
| Datalog | −34% … +50% | sampling differs from code | own solver instead of the available CVC5 | **RAM: 10 runs killed** |
| Data Repair | ours ≈ theirs > paper | **paper ≠ released code** | — | easier data split |
| Loop Invariants | 0 / 129 / 18 vs. 31 / 177 / 67 | **loop assigns, verifier flags, proof scripts, preprocessing not described** | wrong invariant for `a[i].field`; wrote its own header although the real one was in the inputs | — |
| DepReduce | no result | Bazel version probably not stated | — | **RAM; offline Bazel image had only 7 and 8** |

- **In most papers, the difference comes mainly from the paper:** a detail is missing, unclear, or does not match the code.
- **The agent's own choices matter in only 3–4 papers:** Loop Invariants (a bug for `a[i].field` writes, and it wrote
  its own header file although the real one was in the inputs), P4 (the goal, reading newer syntax, was clear, but the agent
  did not finish it before its budget ran out), partly Datalog (it used its own solver although CVC5 was available; likely
  why its DR row is higher), and partly AccessRefinery (the paper says JavaBDD; the agent wrote its own,
  faster BDD code, though the bigger cause is the undefined timer). Other agent "choices" filled gaps the paper left:
  DynCA's start generators are never named in the paper.
- **The setup also caused one rebuild failure:** DepReduce's rebuild targeted the wrong Bazel version; the paper does not
  seem to state the version, and our offline Bazel image only had versions 7 and 8.
- **The setup (too little RAM on our machine) mostly stopped the authors' tool, not ours:** DynCA, Datalog, DepReduce.
- **Not yet measured:** we can't give shares, e.g. "70% paper". That needs the planned experiment: give the agent the
  missing detail, rebuild, and re-run. If the numbers then match, that detail was the cause. AccessRefinery (timer scope)
  and CrossGuard (FP rule) are the cheapest first tests.

## Threats to validity
- **Different setups:**
  - pipeline versions v2–v6;
  - 2 runs got extra help: Reynard (hand-written input descriptions) and P4 (hand-made lists, feedback
    during the build);
  - LogNexus was the first test, run by hand on small samples (not the pipeline).
- **One build per paper.** We don't know the run-to-run spread of the agent.
- **The model may know the code.** Reynard is likely: the agent wrote internal names from the authors' code.
- **Masking needed hand fixes on every paper.**
- **Machine differences.** That is why we compare with the authors' tool on our machine.
- **12 papers.** Enough for patterns, not for percentages.

## Next steps for the paper
1. Run the rebuild-with-missing-detail experiment on 2–3 papers (answers RQ4).
2. Repeat 2 builds to measure agent spread (strengthens RQ1).
3. Run the remaining runnable papers of the 42.
