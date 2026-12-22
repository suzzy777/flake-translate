# Budget and open decisions (as of 2026-12-21)

## 1. Cost, time and disk

### Measured: CrossGuard (ICSE 2026), one full run
| Step | Cost | Time |
|---|---|---|
| pick | $0.28 | ~10 min |
| build | $3.16 | ~15 min |
| curate | $3.24 | ~1 h |
| grade (plan + run + finish) | $3.43 | ~20 min |
| compare (plan + explain) | $3.51 | ~1 h |
| **First run total** | **~$13.6** | **~3 h** (Dec 19, 13:40 to 16:31) |
| Regrade with the format check, plus a new report | ~$4.9 | ~1 h (Dec 20) |
| **All in** | **$18.52** of the $20 cap | **~4 h** |

Disk: the run folder is **29 GB** (curate 15 GB, data 7.9 GB, grade 3.3 GB, old grade 1.7 GB,
compare 1.2 GB), plus Docker images.

### Estimate for more papers
Per paper: about **$15–20**, **3–4 h** and **~25 GB**.

| Papers | API cost | Time |
|---|---|---|
| 5 | ~$100 | ~1 day |
| 10 | ~$200 | ~2 days |
| 20 (near Artisan's 23) | ~$400 | ~4 days |

Extras:
- Running a paper both ways (paper only vs. paper + input format): **+$20 per paper**.
- Retries after pipeline fixes: about **+20%**. When we change the pipeline, steps get re-run on
  papers already done so that results stay comparable. For CrossGuard this was ~$5.
- The artifact scan costs **$0** (no AI).
- This Claude Code chat is not included; it depends on the plan.

**The main limit is disk, not money:** only 34 GB is free (the disk is 97% full), so only one run
fits at a time.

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
- **Tool papers only, with no LLM inside the tool.** Checked by reading the title and abstract,
  using the scan's LLM hit count as a hint.
- "Artifact has evaluation data" is not a selection rule. The pipeline checks it instead
  (`data_status` in curate).

### Status of the scan
- 96 of 141 scanned. 45 not tried yet and 11 failed on Zenodo server errors (500/504); both will
  be retried. Script: `selection/scan_artifacts.py`; results in `selection/scan_results.csv`.
- Downloads are deleted after each scan. There are guards for file size (4 GB), artifact size
  (6 GB), unpacked size (12 GB) and free disk (15 GB). A nested-zip artifact once filled the disk;
  that is fixed.

### Promising so far (no API or GPU hits, non-LLM tool papers; abstracts not yet read)
PromiseTune, PropCov (only 4 files scanned), Erwin (Solidity compiler testing), TypeCare,
Diffploit, AccessDroid, TLS Certificate differential testing, Grammar-based fuzzing
(coverage-equivalent inputs), Maximal Format-Free Data Repair, SemantiX, LogNexus,
Linux Kernel Trigger Configurations, WhyFlow, StorFuzz, Reynard, Dependency-aware Residual Risk,
Online Bayesian Inference Debugging, AccessRefinery, SwarmBox, Failing with Purpose.

### Not decided yet
1. **Keyword false positives.** One mention is enough to drop a paper, even in a comment. Should
   we look at the matching lines for papers with only a few hits (e.g. JS Pointer Analysis has 1
   GPU hit; Change-and-Cover, Defects4REST and E-Test have API hits)? Artisan did not say they did.
2. **Artifacts the scan could not fully check:** single huge files (SAT Solvers/Linux 4.2 GB,
   Cobblestone 11.6 GB), Quantum Squeeziness (a 99 GB zip, not unpacked), and artifacts where only
   1–4 files were scanned (Test Flimsiness, Tensor Fuzzing, MIP Solvers, Ethereum Storage, PropCov,
   SemantiX). Check these by hand, or skip them?
3. **Four ICSE artifact links need manual work:** OSF (osf.io/qeyk9), two Google Sites pages
   (DNN-MoDA; CrossGuard is already handled) and one paper with no link (React re-rendering).
4. **Which papers, and how many,** to run first. Suggestion: 3–5 (about $100).
5. **Who picks the table:** the pick agent (paper only), or us with `--table`?

## 3. Pipeline design

### Already decided
- The builder sees **only the paper**. The tool is frozen with SHA-256 hashes before curate
  starts, and grade checks that the hashes have not changed.
- Grade glue is **format only**. It scans every input's format, treats all inputs the same and
  never reads the answers. Inputs it cannot convert are marked "unsupported input" and counted
  as failures.
- `data_status` check in curate: the run stops if the artifact has no evaluation data.
- $20 cap per run; 24 h run limit.

### Not decided yet
6. **Should the builder see the input format?** Today it knows only what the paper says.
   - For: in real life the person rebuilding usually has the data. It also removes most of the glue
     (the weakest step), so failures reflect the method rather than parsing.
   - Against: the question changes from "paper alone" to "paper + input data", and the format
     description could leak hints.
   - If yes: give the builder `FORMAT.md` plus 1–2 sample inputs (no answers, no tool code, no
     results), run curate before build, and add a no-agent check that `FORMAT.md` describes only
     the data.
   - Option: run one paper both ways to measure the difference (+$20).
7. **Is CrossGuard's glue really "format only"?** It rebuilt missing call frames from storage
   records, because our tool expected full call trees and the data had only target-contract
   calls. Accept it as is, tighten the rule, or report it as a content mismatch (a gap in the
   paper)?
8. **Separate format mismatches from content mismatches in the results?** Format: expected, and
   handled by the glue. Content: the tool needs information the data lacks (a finding for RQ2).
9. **Check `data/` for leaks.** Curate reads the authors' whole artifact, and only the prompt stops
   it from copying tool code, tool outputs or scoring scripts into `data/`, which the grade agents
   later see. Add a no-agent check that flags suspicious files?
10. **Disk between runs:** archive each finished run elsewhere, or delete the large parts (curate's
    download, `data/`) and keep the reports? (Nothing is deleted without asking.)

## 4. Research questions (final, in PIPELINE_SUMMARY.md)
1. To what extent can an agent rebuild a research tool from its paper alone and reproduce the paper's table?
2. What information needed to reproduce the results is missing from papers?
3. Does the authors' artifact match what the paper describes and reports?
4. When a reproduction fails, is the cause the paper, the agent, or the pipeline?

Note: decision 6 changes how RQ1 is worded ("paper alone" vs. "paper + input data").

## 5. Related work: how we compare
PDFs: `related_work/` (zip: `related_work.zip`).

| | Artisan (ASE'26) | Read the Paper, Write the Code (social science, 2026 preprint) | Revibing (HCI, UIST'26) | **Ours** |
|---|---|---|---|---|
| Question | Can an agent run the artifact to reproduce a table? | Can an agent redo the analysis from the methods text and the data? | Can agents rebuild a UI system from its paper? | **Can an agent rebuild an SE tool from its paper and reproduce the table?** |
| Agent sees | The artifact, plus the table with its numbers hidden | A structured methods description and the original data (no code, no results, not even the paper) | The paper | **The paper only** (frozen before it sees any data) |
| What is built | A script that runs the authors' code | A Python script per table (originals: Stata/R regressions, ~5.6k LOC) | A whole interactive app | **A whole tool** (analysis, testing, fuzzing, ...) |
| Inputs | The artifact's own | Data handed over, ready to use | n/a | Real benchmarks; **the input format is part of the challenge** |
| Judged by | Output judge (cell match) and method judge (copied vs. real) | Cell-level numbers vs. the paper | Revibeability score and author interviews | Numbers vs. the paper **and vs. the authors' tool on the same inputs** |
| Cause of failures | Paper-artifact mismatches (20 found) | LLM error attribution: mostly under-specified papers, then the agent | Author interviews | Paper vs. agent vs. pipeline (RQ4); input-by-input diagnosis |
| Selection | 2024 ICSE/FSE/ASE/ISSTA, Available + Reusable, Docker, no API/GPU | 48 papers verified reproducible (I4Replication) | Recent UIST papers | Artisan's rules on 2026 papers (Docker recorded only) |
| Scale | 23 papers, 60 tables | 48 papers, 222 tables | A handful of papers, several agents | 1 done (CrossGuard); 3–5 planned |

**Same as others:** rebuilding from text and comparing numbers (as in Read the Paper); rebuilding
whole systems, not scripts (as in Revibing); paper selection (as in Artisan).

**Only ours:**
1. The domain: SE research tools.
2. The rebuild and the authors' tool are run side by side on the same inputs. This separates
   "the paper left something out" from "the paper's own numbers don't match its tool", gives a
   fair comparison when the data is scaled down, and shows which inputs disagree, pointing at
   the missing detail.
3. The input format is treated as part of what a paper must specify.

**Honest risk:** if the result is only "agents get partway, and papers are under-specified", the
social-science paper already showed that. The new parts have to be (a) which details SE tool papers
leave out, and (b) finding those spots automatically from input-level disagreements.

### Research questions compared
Artisan lists formal RQs. The other two papers do not; their questions below are taken from their
abstracts and introductions.

| | Artisan | Read the Paper (social science) | Revibing (HCI) | Ours |
|---|---|---|---|---|
| Can it be done? | RQ1: How effective is it at reproducing tables (by running the artifact)? | Can agents reproduce results from only the methods text and the data? | How close can agents get to rebuilding a system from the paper alone ("reimplementation floor")? | **RQ1:** To what extent can an agent rebuild a tool from its paper alone and reproduce the table? |
| What is missing from papers? | none | Partly: they find under-specification, but give no detailed list | Partly: from author interviews | **RQ2:** What information needed to reproduce the results is missing from papers? (most distinct) |
| Paper vs. artifact | RQ5: What paper-artifact inconsistencies does it find? | none | none | RQ3: Does the artifact match the paper? (maybe dropped; Artisan's topic) |
| Why do failures happen? | none | Yes: paper under-specification vs. agent errors | Partly: limits of revibing | **RQ4:** Is the cause the paper, the agent, or the pipeline? |
| Cost / efficiency | RQ2: cost and time | Yes: tokens, runtime, cost | none | Measured but not an RQ (~$18.52 and ~4 h for CrossGuard) |
| Design of the agent | RQ3: ablation; RQ4: copied-results scripts | Compares 4 scaffolds and 4 models | Compares Claude Code, Cursor and Gemini | None (one fixed agent) |
| Usefulness | none | none | Are rebuilds good enough to use as baselines? (author interviews) | None yet (see decision 12: use case) |

**Overlap:** our RQ1 matches the first question of both other papers; our RQ4 matches the social-science
paper's failure analysis. **Most distinct:** our RQ2 (a structured list of what SE tool papers leave out).
**Gaps others cover and we don't:** cost as an RQ, comparing agents or models, and whether the rebuild is
useful (e.g. as a baseline).

### Not decided yet (from this discussion)
11. **Drop RQ3** (paper vs. artifact)? That is Artisan's focus. For us, running the authors' tool is
    only a control.
12. **Main use case to pitch:** (1) authors checking their paper before submission (recommended),
    (2) rebuilding when the artifact is gone or broken, or (3) getting a baseline to compare against.
13. Should we cite "Read the Paper" as the closest work and position ours as its SE-tools version
    with a two-way comparison?
