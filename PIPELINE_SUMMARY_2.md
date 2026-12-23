# Pipeline summary 2: v2 (before) and v3 (running now)

**Goal:** can an agent rebuild a research tool from its paper and reproduce the paper's main table?
Both versions are kept. Nothing in v2 was changed or overwritten.

|  | **v2** (`pipeline/repro2.py`) | **v3** (`pipeline/repro3.py`) |
|---|---|---|
| Builder sees | the paper only | the paper **+ the real input files** (`data/inputs`, read-only) |
| Order | build → curate → grade → compare | curate → leak check → build → grade → compare |
| Curate output | an agent copies and converts data itself | the agent outputs **only file paths**; a plain script copies them byte for byte |
| Leak check | none needed (the builder saw no data) | answer search (script) + leak-check agent, then a script applies fixes |
| Grade | glue converts input formats for our tool | **no glue**: the script only runs the tool; unreadable input = tool failure |
| Dependencies | curate pre-fetches them (`data/deps`) | not yet (the builder installs its own packages inside `tool/`) |

## v2 (before): paper only

```
paper ──► pick ──► build ──► curate ──► grade ─────────────► compare
         (table)  (frozen)  (data +    (plan → run → finish)  (plan → run → explain)
                             answers)
```

| # | Step | Agent? | What it does | Sees authors' code? | Internet |
|---|---|---|---|---|---|
| 0 | pick | Agent | picks the main results table | No | No |
| 1 | build | Agent | builds the tool **from the paper only**, then it is frozen (SHA-256) | No | No |
| 2 | curate | Agent | downloads the artifact; writes `data/inputs`, `data/answers`, `FORMAT.md`, `SCALE.json`; pre-fetches deps | Yes | Yes |
| 3a | grade-plan | Agent | scans input formats, writes **format-only glue** + `run_ours.sh` | No | No |
| 3b | grade-run | No agent | runs it, up to 24 h | No | No |
| 3c | grade-finish | Agent | checks the log, finishes `our_table.md` | No | No |
| 4a-c | compare | Agent / no agent / agent | runs the authors' tool on the same data, then `REPORT.md` explains every difference | Yes | Yes |

**Problem we saw:** the builder had to guess the input format. In CrossGuard the glue had to do real
work (rebuild missing call frames), so part of the result measured format guessing, not the method.

## v3 (running now): paper + input files

```
paper + artifact ──► fetch ──► curate ──► leak check ──► build ──► grade ──────────► compare
                              (paths     (search +      (paper +   (run only,        (same as v2;
                               only)      agent)         inputs)    no glue)          artifact read-only)
```

| # | Step | Agent? | What it does | Sees authors' code? | Internet |
|---|---|---|---|---|---|
| 0 | pick | Agent | as v2 (only if `--table` is not given) | No | No |
| 1 | fetch | No agent | downloads the artifact (Zenodo / GitHub / Figshare) to `runs/NAME/artifact/` | — | Yes |
| 2a | curate agent | Agent | reads anything in the artifact; outputs **only** `SELECTION.json` (paths, zip entries, or a variable name in a code file), `SCALE.json`, `NOTES.md` | Yes (read only) | No (Claude API only) |
| 2b | copy | No agent | checks each path, refuses code files, copies byte for byte (zip entries streamed, never unpacked), records hashes, `COPY_REPORT.md` | — | No |
| 3a | answer search | No agent | looks for answer values next to words like hack / bug / label in every input file | — | No |
| 3b | leak-check agent | Agent (small) | reviews the inputs and writes `LEAKS.json` (ok / fixes / stop) | No | No |
| 3c | apply fixes | No agent | drops lines or files as `LEAKS.json` says, logs it, searches again | — | No |
| 4 | build | Agent | **paper + `data/inputs` only** (no answers, no notes, no artifact); then frozen | No | No (+ package sites via logged proxy) |
| 5a | grade-plan | Agent | writes `run_ours.sh` that **only calls the tool**; only answers may be reformatted for `score.py` | No | No |
| 5b | grade-run | No agent | runs it, up to 24 h | No | No |
| 5c | grade-finish | Agent | as v2 | No | No |
| 6a-c | compare | Agent / no agent / agent | as v2; the artifact is mounted read-only | Yes | Yes |

### Rules that keep v3 fair
- **The curate agent can read code but can't pass on what it read.** Its only influence on the builder is
  *which files* it picks. A script does all copying; hashes prove nothing was changed.
- **Code files are refused.** The only exception: a literal value (e.g. a list of target contracts) can be read
  out of a code file by a safe parser (no code is run).
- **Answers never reach the builder.** `data/answers` and `NOTES.md` are not mounted in build. The leak check
  catches answers hidden inside input files (e.g. a label file that names the hack).
- **No grade glue.** If our tool can't read an input, that counts against the tool.
- The tool is frozen after build and re-hashed at grade, as in v2.

### What we learned testing v3 on CrossGuard
- Curate (paths only): 5 min, **$2.02** (v2: 60 min, $3.24); picked the same 40 protocols as v2.
- Copy: 1.5M files, 8.6 GB, 0 hash errors, nothing unpacked.
- The curate agent picked a label file that also named each hack transaction. The answer search flagged it
  (38/38 hits, and no false hits on the 40 transaction lists). The leak-check agent then judged it fine,
  because each hack transaction is already the last line of its transaction list by design, and the
  Table 3 results themselves (blocked? FP%, gas) are in no input.
- Build with inputs: **$7.84** (v2: $3.16): it explored and tested on real data.
- Grade-plan: **$0.70** (v2: $3.01), with **no glue and no answer conversion**.

## Limits (both versions)
- **Time:** each long run gets up to 24 h; if the full input won't fit, curate picks full → the authors'
  sample → whole subjects → seeded random sample.
- **Money:** one cap for the whole run, **$20** (`--budget-usd`), tracked in `runs/NAME/spend.json`.

## Run it
```
cd flakeadapt/pipeline
# v2 (paper only)
python3 repro2.py run NAME --paper P.pdf --artifact URL [--table "Table 3"] [--budget-usd 20]
# v3 (paper + inputs)
python3 repro3.py run NAME --paper P.pdf (--artifact URL | --artifact-dir DIR) [--table "Table 3"] \
    [--phases fetch,curate,leakcheck,build,grade,compare] [--registries pypi] [--budget-usd 20]
```

## Files
| v2 | v3 |
|---|---|
| `repro.py`, `repro2.py` | `repro3.py`, `curate3.py` (reuses `repro.py` / `repro2.py` without changing them) |
| `prompts/build.md`, `curate_v2.md`, `grade_plan.md` | `prompts/build_v3.md`, `curate_v3.md`, `leakcheck_v3.md`, `grade_plan_v3.md` |
| shared: `pick.md`, `grade_finish.md`, `compare_plan.md`, `compare_explain.md` | same (v3 adds a note that the artifact is read-only) |

## Runs
| Paper | Version | Status | Cost |
|---|---|---|---|
| mpatch | v1/v2 | close match (automation 48% theirs vs 51% ours, F1 0.95 both) | ~$9.5 |
| DepReduce | v2 | not runnable here (RAM/time); paper omits the graph query | $11.73 |
| CrossGuard | v2 (`runs/crossguard1`) | ours 332/600 cells; FP% too high because the paper omits the FP scoring rule | $18.52 |
| CrossGuard | **v3** (`runs/crossguard_c3`) | **running**: build done, grade run in progress, then compare | $10.88 so far |
| PromiseTune | **v3** (`runs/promisetune_v3`) | curate + leak check done; **queued** after CrossGuard | $0.73 so far |

With CrossGuard in both versions, we can compare **paper only vs paper + inputs** on the same paper.
