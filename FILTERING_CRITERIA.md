# Paper filtering criteria

Paper selection happens **before** the pipeline. Steps 1–5 used the badge lists and the artifacts' files
(README, code, docs), not the paper PDFs. Steps 7–8 need the PDFs.

## Funnel so far
| Step | Rule | Looked at | Left | Excluded |
|---|---|---|---|---|
| 0 | ICSE / FSE / ASE / ISSTA 2026 papers with ACM **Available + Reusable** badges | badge lists (ACM, conference artifact pages) | **141** | — |
| 1 | Has an artifact link | badge lists | 140 | 1 (no link) |
| 2 | Artifact can be downloaded and scanned (scan limits: 4 GB per file, 6 GB per artifact, 12 GB unpacked) | artifact | 135 | 5 (OSF, Google Sites, 3 too large: CrossGuard 6.5 GB, SAT Solvers 4.2 GB, Cobblestone 11.6 GB) |
| 3 | **No API use:** `openai` / `anthropic` in code, or `etherscan` in docs (Artisan's rule) | artifact files | 92 | 43 |
| 4 | **No GPU:** `cuda`, `cudnn`, `tensorflow`, `nvidia-smi`, `gpus` in code (Artisan's rule) | artifact files | 72 | 20 |
| 5 | **Tool papers only:** no empirical studies, no LLM-based tools, no Tools/Datasets or Industry tracks | titles | **42** | 30 |
| 6 | **Runtime estimate** stated in the artifact's docs (search for "hour", read by hand) | artifact docs | **7** | 35 (no estimate, or only fuzzing budgets / timeouts) |

Docker is recorded but never used to drop a paper. The 7 papers, their times and sources:
`selection/papers_under_24h.csv`.

## Time tiers (from step 6)
| Tier | Papers |
|---|---|
| under 3 h (reduced runs) | Linux trigger configs, Simulink requirement repair, System call filtering (default config), R data frames (reduced) |
| about 6 h | Network-level fault injection |
| 10–14 h | Probabilistic Datalog, System call filtering (Table 1) |
| 12 h per RQ (full table > 24 h) | Failing with Purpose (P4) |

Most short estimates are for the authors' **reduced** runs (fewer projects, one configuration, or one
experiment), not the full table.

## Still to do
| Step | Rule | Needs |
|---|---|---|
| 7 | At least one table with **per-project results** (one row per project with the tool's results, not project characteristics), about **effectiveness or efficiency**, **made by the tool** (not manual analysis). Prefer papers with only one such table | paper PDFs (arXiv first; library download for the rest). Automated: same rules as the pipeline's pick step (`pipeline/prompts/pick_v4.md`) |
| 3b | **Recheck the API rule:** a keyword alone should not drop a paper. Drop only if the code really calls the API **and** the artifact has no cached data. Hits only in docs or comments → keep | the saved hit lines of the 43 papers (free, no AI) |
| 2b | **Rescan the 3 skipped large artifacts** with a higher limit (~12 GB) | free, one at a time |

## Goal (from the meeting)
Filtering schemes in tiers, each with a paper count:
- strictest, about **1–5 papers** (e.g. under 6 h): the first papers to run;
- about **10–12 papers** (e.g. 6–12 h);
- about **25 papers** (e.g. up to 24 h).

## Known problems with the rules
- **Keyword rules can drop good papers.** CrossGuard mentions Etherscan, but its artifact ships all the data
  (`etherScan.db`) and runs offline. That is why step 3b exists.
- **Step 2 is a scan limit, not a real exclusion.** The pipeline itself handles large artifacts (CrossGuard ran fully).
- **Pilot papers** (CrossGuard, PromiseTune) were picked before this filtering. PromiseTune passed every step and
  is in the 42 (#29). CrossGuard is not: step 2 dropped it (6.5 GB artifact, over the 6 GB scan limit).
