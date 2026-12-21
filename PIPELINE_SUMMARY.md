# Pipeline summary (v2, `pipeline/repro2.py`)

**Goal:** can an agent rebuild a research tool from the paper alone and reproduce the paper's main table?

```
paper ──► 0. pick ──► 1. build ──► 2. curate ──► 3. grade ──────────────► 4. compare
          (table)    (our tool,    (data +       (plan → run → finish)    (plan → run → explain)
                      frozen)       answers)      = our table              = their table + REPORT
```

## Steps: which use an agent (Claude, costs money) and which don't

| # | Step | Agent? | What it does | Sees authors' code? | Internet | Turn cap |
|---|---|---|---|---|---|---|
| 0 | pick | **Agent** | Picks the paper's main results table | No | No | 15 |
| 1 | build | **Agent** | Builds the tool from the paper only. Then the tool is **frozen** (SHA hashes saved). | **No** | No | 120 |
| 2 | curate | **Agent** | Downloads the artifact. Makes `data/inputs` + `data/answers`. Checks if the full input fits in 24 h and whether the data exists (`SCALE.json`; stops the run if data is missing). Pre-downloads dependencies into `data/deps`. | Yes | Yes | 60 |
| 3a | grade-plan | **Agent** | Scans every input's format, writes format-only glue + `run_ours.sh`, tests one item per subject | No | No | 60 |
| 3b | grade-run | **No agent** (free) | Runs `run_ours.sh` on all inputs, up to 24 h | No | No (or allow-list proxy) | — |
| 3c | grade-finish | **Agent** | Reads the log, finishes `our_table.md`, notes failures | No | No | 20 |
| 4a | compare-plan | **Agent** | Writes `run_theirs.sh` for the authors' tool, tests on a small input | Yes | Yes | 50 |
| 4b | compare-run | **No agent** (free) | Runs `run_theirs.sh`, up to 24 h | Yes | Yes | — |
| 4c | compare-explain | **Agent** | Writes `REPORT.md`: paper vs theirs vs ours, and why they differ | Yes (read-only) | No | 60 |

So: **7 agent steps** (cost money) and **2 no-agent steps** (the long runs, free).

## Rules that keep it fair
- **Builder never sees the authors' code.** The artifact is downloaded only after the tool is frozen.
  The build container has only the paper, no internet (only the Claude API, logged), and no web search.
- **The tool can't change after build.** Grading checks its SHA hashes (`grade/audit.md`).
- **Grade glue is format-only.** It converts input formats into what our tool accepts. It does no
  analysis, never reads the answer files, and treats every input the same. Inputs it can't convert
  honestly are marked "unsupported input" and count as failures.
- **Answers are used only for scoring**, by the builder's own `score.py`, after the run.
- Every step writes an `audit.md` (what it did, which sites it reached).

## Limits
- **Time:** each long run (3b, 4b) gets up to **24 h**. If the full input won't fit, curate picks:
  1. full → 2. the authors' own sample → 3. whole subjects/projects from the table → 4. seeded random sample.
- **Money:** one cap for the **whole run, $20** (`--budget-usd`). Spending is tracked in `runs/NAME/spend.json`.
- **Internet in grade:** off. If needed, only an allow-list of package sites via a logging proxy.

## Run it
```
cd flakeadapt/pipeline
python3 repro.py setup                     # once
python3 repro2.py run NAME --paper P.pdf --artifact URL [--table "Table 3"] \
    [--budget-hours 24] [--budget-usd 20] [--phases grade] [--cpus 6 --memory 24g]
```

## Files
- `repro.py` (base runner), `repro2.py` (v2: time check, split grade, proxy, money cap)
- `prompts/`: one prompt per step
- `docker/`: container images (agent, Bazel agent, proxy)
- `runs/NAME/`: results of each run

## Research questions
1. To what extent can an agent rebuild a research tool from its paper alone and reproduce the paper's table?
2. What information needed to reproduce the results is missing from papers?
3. Does the authors' artifact match what the paper describes and reports?
4. When a reproduction fails, is the cause the paper, the agent, or the pipeline?

## Results so far
| Paper | Result | Cost |
|---|---|---|
| mpatch | Close match (automation 48% theirs vs 51% ours, F1 0.95 both) | ~$9.5 (plan usage) |
| LogNexus | Our tool works; paper numbers not reproducible (settings only in README) | — |
| DepReduce | Not runnable here (too much RAM/time); paper omits the graph query | $11.73 |
| CrossGuard | Theirs 600/600 cells (2 differ only by a paper typo). Ours 332/600, all 40 protocols ran after adding the format check; Block? 221/222, FP% too high because the paper omits the FP scoring rule (with that rule, hacked FP cells 44 to 119/185) | $18.52 |
| PPT4J | Dropped (Claude may already know it) | — |
