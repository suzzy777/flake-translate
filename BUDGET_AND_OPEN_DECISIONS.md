# Budget and open decisions (as of 2026-12-30)

Older version: `BUDGET_AND_OPEN_DECISIONS_2026-12-21.md`.

## 1. Cost, time and disk

### Measured: recent full runs (v6 pipeline)
| Paper | curate | build | grade | compare | gaps | **Total** |
|---|---|---|---|---|---|---|
| AccessRefinery | $0.28 | $2.17 | $0.52 | $0.99 | $1.40 | **$5.36** |
| Data Repair | $0.68 | $2.16 | $0.91 | $3.66 | $1.57 | **$8.98** |
| Loop Invariants | $0.46 | $6.85 | $1.05 | $4.34 | $1.80 | **$14.49** |
| DynCA | $0.35 | $11.58 | $1.08 | $1.07 | $1.54 | **$15.63** |

Earlier runs (v2–v3): CrossGuard $18.52 (v2) and $14.38 (v3), PromiseTune $12.73, DepReduce $11.73, mpatch ~$9.5.

- **Cost:** about **$5–16 per paper**; the build is the biggest part.
- **Time:** a few hours per paper of agent work. The tool runs themselves can take much longer
  (up to the 24 h limit); the authors' tool is often the slowest step.
- **Disk:** a v6 run folder is small (0.3–1.5 GB), because the input data is no longer copied by an agent.
  Custom Docker images add several GB each (e.g. the Frama-C image is 6.8 GB).
- **Free disk:** 32 GB (the disk is 97% full).

### Estimate for more papers
| Papers | API cost | Time (2 students, 2 machines) |
|---|---|---|
| 10 | ~$100–150 | ~2 days |
| 12–15 (the rest of the runnable 42) | ~$100–200 | ~2–3 days |

Extras:
- Reruns after pipeline fixes: about **+20%** (e.g. Loop Invariants must be rerun, ~$12).
- Planned experiments: the missing-detail rebuild (2–3 papers) and 2 repeat builds: ~$50–80.
- The artifact scan costs **$0** (no AI).
- This Claude Code chat is not included; it depends on the plan.
- **Usage limit:** the API workspace hit its limit (until 2027-01-01); runs now use the account's own usage.

## 2. Paper selection (Artisan's Sec. 3.3 method, on 2026 papers)

### Already decided
- Start: ICSE, FSE, ASE and ISSTA 2026 papers with the ACM **Available + Reusable** badges.
  That gives **141 papers** (ASE 61, ICSE 34, ISSTA 26, FSE 20); list in `badges_2026_all.csv`.
- **Docker:** recorded only, never used to drop a paper (Artisan dropped papers without Docker).
- **API rule:** drop on `openai` or `anthropic` in .py/.ipynb, or `etherscan` in .md/.pdf
  (same as Artisan).
- **GPU rule:** drop on `cuda`, `cudnn`, `tensorflow`, `nvidia-smi` or `gpus` in source files
  (same as Artisan).
- **Runtime:** search for "hour" and read the matching lines. The pipeline's 24 h limit replaces
  Artisan's manual 8 h reproduction.
- **Tool papers only, with no LLM inside the tool.**
- "Artifact has evaluation data" is not a selection rule. The pipeline checks it instead.
- Scan done: 140 of 141 scanned; **42 candidates** (`selection/candidates_2026.csv`); details in
  `FILTERING_CRITERIA.md`.
- **We pick the table** (`--table`), from the paper only, before looking at the artifact. Usually the main
  effectiveness or efficiency table that the tool produces.
- **No per-paper hints to the agent** (`--toolnote` not used), so every paper gets the same prompts.

### Done so far
12 papers run: Reynard, Data Repair, mpatch, LogNexus, AccessRefinery, CrossGuard (pilot), PromiseTune, P4,
Datalog, DynCA, Loop Invariants, DepReduce. Results: `RQ_SUMMARY.md` and `RQ_ANSWERS.md`.

### Not decided yet
1. **Keyword false positives.** One mention is enough to drop a paper, even in a comment. Look at the
   matching lines for papers with only a few hits? Artisan did not say they did.
2. **Artifacts the scan could not fully check** (huge single files, or only 1–4 files scanned): check by
   hand, or skip?
3. **Artifacts we can't download:** some Zenodo downloads are blocked (403) from this machine; others are
   on OSF or Google Sites. Get them by hand, or skip?
4. **Which of the remaining 42 to run next.** About 12–15 look runnable. Problem cases so far:
   Grammar Fuzzing (24 h × 5 repeats × 12 programs, built on other fuzzers), System Call Filtering
   (blocked download, 17.7 GB image, experience paper), Linux Kernel (uses an LLM). Next candidate: MiniPoly.
5. **Papers that need a lot of RAM** (DynCA's tool ~256 GB): count as "not reproducible here", or find a
   bigger machine?

## 3. Pipeline design

### Already decided (current pipeline: v7, see `PIPELINE_SUMMARY_4.md`)
- The builder sees **the paper with the target table's numbers hidden + the real input files**. No authors'
  code, no ground truth. The tool is frozen with SHA-256 hashes after the build.
- Curate: an agent only *picks* files; a script copies them byte for byte and refuses code files. v7 adds
  `--code-inputs` (code as inputs, e.g. C programs for a verifier), with a guard against the authors' tool.
- Strict leak check: the run stops if ground truth is left in the inputs.
- No grade glue: if our tool can't read an input, that counts against it.
- Compare runs **only the authors' own tool**, no baselines.
- A last **gaps** step lists what the paper left out (`gaps.csv`), for RQ2.
- $20 cap per run; 24 h run limit.

### Not decided yet
6. **Fix for custom Docker images:** tools installed outside the usual program folders are invisible to the
   build agent (this hid Frama-C in Loop Invariants). Fix it in v7 and rerun Loop Invariants (~$12)?
7. **Masking by hand:** every paper needed some hand fixes (results repeated in words in the text). Accept
   a quick check by hand as part of the method?
8. **Repeat builds:** one build per paper so far. Repeat 2 papers to see how much the agent varies?
9. **Missing-detail experiment (RQ4):** give the agent the detail the paper left out, rebuild, and see if
   the numbers match. Cheapest first tests: AccessRefinery (timer) and CrossGuard (false-positive rule).
10. **Disk between runs:** archive finished runs elsewhere, or delete the large parts and keep the reports?
    (Nothing is deleted without asking.)

## 4. Research questions (current, in `RQ_ANSWERS.md`)
1. Does an SE tool paper contain enough detail to rebuild the tool and reproduce its results?
2. Which details needed to reproduce the results are missing from SE tool papers, and which of them change
   the results?
3. Does the authors' released tool reproduce the paper's results, and does its code match the paper's
   description? (kept for now)
4. When the rebuilt tool's results differ from the authors' tool, what causes the difference: missing or
   wrong information in the paper, mistakes by the agent, or the experimental setup (machine, budget)?

## 5. Related work: how we compare
PDFs: `related_work/` (zip: `related_work.zip`).

| | Artisan (ASE'26) | Read the Paper, Write the Code (social science, 2026 preprint) | Revibing (HCI, UIST'26) | **Ours** |
|---|---|---|---|---|
| Question | Can an agent run the artifact to reproduce a table? | Can an agent redo the analysis from the methods text and the data? | Can agents rebuild a UI system from its paper? | **Can an agent rebuild an SE tool from its paper and reproduce the table?** |
| Agent sees | The artifact, plus the table with its numbers hidden | A structured methods description and the original data (no code, no results, not even the paper) | The paper | **The paper (target table's numbers hidden) + the real input files** (no code, no ground truth) |
| What is built | A script that runs the authors' code | A Python script per table (originals: Stata/R regressions, ~5.6k LOC) | A whole interactive app | **A whole tool** (analysis, testing, fuzzing, ...) |
| Inputs | The artifact's own | Data handed over, ready to use | n/a | Real benchmarks from the artifact, copied byte for byte; the tool must read them as they are |
| Judged by | Output judge (cell match) and method judge (copied vs. real) | Cell-level numbers vs. the paper | Revibeability score and author interviews | Numbers vs. the paper **and vs. the authors' tool on the same inputs** |
| Cause of failures | Paper-artifact mismatches (20 found) | LLM error attribution: mostly under-specified papers, then the agent | Author interviews | Paper vs. agent vs. setup (RQ4); a gaps list per paper |
| Selection | 2024 ICSE/FSE/ASE/ISSTA, Available + Reusable, Docker, no API/GPU | 48 papers verified reproducible (I4Replication) | Recent UIST papers | Artisan's rules on 2026 papers (Docker recorded only) |
| Scale | 23 papers, 60 tables | 48 papers, 222 tables | A handful of papers, several agents | 12 papers so far, 1 table each |

**Same as others:** rebuilding from text and comparing numbers (as in Read the Paper); rebuilding
whole systems, not scripts (as in Revibing); paper selection (as in Artisan).

**Only ours:**
1. The domain: SE research tools.
2. The rebuild and the authors' tool are run side by side on the same inputs. This separates
   "the paper left something out" from "the paper's own numbers don't match its tool", gives a
   fair comparison when the data is scaled down, and shows which inputs disagree, pointing at
   the missing detail.
3. A structured list of what each paper leaves out (199 gaps in 7 papers), with whether each one changed the result.

**Honest risk:** if the result is only "agents get partway, and papers are under-specified", the
social-science paper already showed that. The new parts have to be (a) which details SE tool papers
leave out, and (b) finding those spots automatically from input-level disagreements.

### Research questions compared
Artisan lists formal RQs. The other two papers do not; their questions below are taken from their
abstracts and introductions.

| | Artisan | Read the Paper (social science) | Revibing (HCI) | Ours |
|---|---|---|---|---|
| Can it be done? | RQ1: How effective is it at reproducing tables (by running the artifact)? | Can agents reproduce results from only the methods text and the data? | How close can agents get to rebuilding a system from the paper alone ("reimplementation floor")? | **RQ1:** Does an SE tool paper contain enough detail to rebuild the tool and reproduce its results? |
| What is missing from papers? | none | Partly: they find under-specification, but give no detailed list | Partly: from author interviews | **RQ2:** Which details needed to reproduce the results are missing, and which change the results? (most distinct) |
| Paper vs. artifact | RQ5: What paper-artifact inconsistencies does it find? | none | none | RQ3: Does the authors' tool reproduce the paper, and does its code match the paper? (kept for now; Artisan's topic) |
| Why do failures happen? | none | Yes: paper under-specification vs. agent errors | Partly: limits of revibing | **RQ4:** Is the cause the paper, the agent, or the setup (machine, budget)? |
| Cost / efficiency | RQ2: cost and time | Yes: tokens, runtime, cost | none | Measured but not an RQ (about $5–15 and a few hours per paper) |
| Design of the agent | RQ3: ablation; RQ4: copied-results scripts | Compares 4 scaffolds and 4 models | Compares Claude Code, Cursor and Gemini | None (one fixed agent) |
| Usefulness | none | none | Are rebuilds good enough to use as baselines? (author interviews) | None yet (see decision 12: use case) |

**Overlap:** our RQ1 matches the first question of both other papers; our RQ4 matches the social-science
paper's failure analysis. **Most distinct:** our RQ2 (a structured list of what SE tool papers leave out).
**Gaps others cover and we don't:** cost as an RQ, comparing agents or models, and whether the rebuild is
useful (e.g. as a baseline).

### Not decided yet (from this discussion)
11. **Drop RQ3** (paper vs. artifact)? That is Artisan's focus. Kept for now: it shows that comparing only
    with the paper would blame the rebuild for gaps between the paper and its own code.
12. **Main use case to pitch:** (1) authors checking their paper before submission (recommended),
    (2) rebuilding when the artifact is gone or broken, or (3) getting a baseline to compare against.
13. Should we cite "Read the Paper" as the closest work and position ours as its SE-tools version
    with a two-way comparison?
