# Pipeline summary 2: v2, v3 and v4

**Goal:** can an agent rebuild a research tool from its paper and reproduce the paper's main table?
All versions are kept. Nothing in an older version was changed or overwritten. **v4 is the latest** (see the v4 section).

|  | **v2** (`pipeline/repro2.py`) | **v3** (`pipeline/repro3.py`) | **v4** (`pipeline/repro4.py`) |
|---|---|---|---|
| Builder sees | the paper only | the paper **+ the real input files** (`data/inputs`, read-only) | **masked** paper (target table's results blanked) + input files |
| Table choice | given, or pick agent: "main results table" | same as v2 | given, or pick agent: **per-project, tool-made, effectiveness/efficiency** table |
| Order | build → curate → grade → compare | curate → leak check → build → grade → compare | curate → leak check → **mask** → build → grade → compare |
| Curate output | an agent copies and converts data itself | the agent outputs **only file paths**; a plain script copies them byte for byte | same as v3; "answers" defined as **ground truth** (exists without running any tool) |
| Leak check | none needed (the builder saw no data) | answer search (script) + leak-check agent, then a script applies fixes | same, but **strict**: any labelled hit left → stop |
| Grade | glue converts input formats for our tool | **no glue**: the script only runs the tool; unreadable input = tool failure | same as v3 |
| Dependencies | curate pre-fetches them (`data/deps`) | not yet (the builder installs its own packages inside `tool/`) | same as v3 |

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

## v3: paper + input files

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
- **Final result ($14.38):** the authors' tool matches the paper exactly. Ours blocks 36/37 hacks, but
  its FP% is too high (2.42% vs 0.26%), mostly because of a false-positive counting rule and hand-written
  per-protocol lists that are in the authors' code but not in the paper. Only 2/40 rows match fully.
- **Problem found afterwards:** the leak-check agent let the label file through ("ok"). The builder's notes
  say it did not use the file, but it saw it. This is why v4 makes the leak check strict.

## v4 (latest): v3 + masked table + strict leak check + new pick rules

```
paper + artifact ──► [pick] ──► fetch ──► curate ──► leak check ──► mask ──► build ──► grade ──► compare
                    (only if              (ground     (STRICT)      (blank    (masked
                    no --table)            truth)                   table     paper +
                                                                    numbers)  inputs)
```

| # | Step | Agent? | What changed from v3 |
|---|---|---|---|
| 0 | pick | Agent (paper only) | **New rules** (`pick_v4.md`): tags every table (per-project results? effectiveness / efficiency / other? made by the tool or by hand?) and picks a **per-project, tool-made effectiveness or efficiency** table; stops if none. Manual columns are listed and not compared |
| 2 | curate | Agent → script | "answers" are now defined as **ground truth** = facts that exist without running any tool. Test per file: *"would this file exist if the authors' tool had never been run?"* No → tool output, never pick |
| 3 | leak check | Script → agent | **Strict:** if any labelled ground-truth hit remains in the inputs after fixes, the run **stops**. Only a person can override (`--allow-leaks`) |
| 4 | mask (**new**) | No agent | `mask_table.py` blanks the target table's result cells in the PDF (real redaction), plus decimals in the text equal to a table value and "N of M" counts. Stops if nothing was blanked or a value is still in the PDF or text |
| 5 | build | Agent | gets the **masked** paper (+ a note not to recover the numbers). Grade and compare still use the original |

**Why mask?** If the builder sees the paper's numbers, it could tune its tool toward them, so a match would
prove less. Only the target table's **results** are blanked; method numbers (thresholds, sizes, settings)
stay, because they are the detail RQ1 asks about.

### Tested on CrossGuard (no full run yet)
- **pick** ($0.29, 1 min): tagged Tables 1–4 and chose **Table 3** (per project, effectiveness + efficiency,
  tool-made); listed the RQ4 columns (Not-Bypassable, Flash-Loan) as manual. Table 2 = data description,
  Table 4 = averages only.
- **mask** (free): 680 table cells + 26 places in the text blanked; 0 table values left in the PDF or text.
- **Known gap:** results written in words ("the only exceptions are A and B") are not masked.

## Limits (all versions)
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
# v4 (latest; leave out --table to let the pick agent choose)
python3 repro4.py run NAME --paper P.pdf (--artifact URL | --artifact-dir DIR) [--table "Table 3 (caption)"] \
    [--phases fetch,curate,leakcheck,mask,build,grade,compare] [--allow-leaks] [--budget-usd 20]
```
The paper is always a local PDF (never downloaded). The artifact can be a URL or a local folder.

## Files
| v2 | v3 | v4 |
|---|---|---|
| `repro.py`, `repro2.py` | `repro3.py`, `curate3.py` (reuses v1/v2 without changing them) | `repro4.py`, `mask_table.py` (reuses v3) |
| `prompts/build.md`, `curate_v2.md`, `grade_plan.md` | `prompts/build_v3.md`, `curate_v3.md`, `leakcheck_v3.md`, `grade_plan_v3.md` | `prompts/pick_v4.md`, `curate_v4.md`, `leakcheck_v4.md` (+ v3's build/grade prompts) |
| shared: `pick.md`, `grade_finish.md`, `compare_plan.md`, `compare_explain.md` | same (v3 adds a note that the artifact is read-only) | same as v3 |

Needs for v4 in addition: PyMuPDF (`pip install --user pymupdf`).

## Runs
| Paper | Version | Status | Cost |
|---|---|---|---|
| mpatch | v1/v2 | close match (automation 48% theirs vs 51% ours, F1 0.95 both) | ~$9.5 |
| DepReduce | v2 | not runnable here (RAM/time); paper omits the graph query | $11.73 |
| CrossGuard | v2 (`runs/crossguard1`) | ours 332/600 cells; FP% too high because the paper omits the FP scoring rule | $18.52 |
| CrossGuard | **v3** (`runs/crossguard_c3`) | done: theirs = paper exactly; ours Block? 36/37, FP% too high (2.42% vs 0.26%), 2/40 rows fully match; label file leaked into inputs (see above) | $14.38 |
| PromiseTune | **v3** (`runs/promisetune_v3`) | build + grade done; the authors' tool still running at compare (some jobs killed for memory) | $10.47 so far |
| CrossGuard | v4 (`runs/_v4picktest`, `runs/_v4masktest`) | pick + mask tested only; no full run yet | $0.29 |

With CrossGuard in v2 and v3, we can compare **paper only vs paper + inputs** on the same paper. A v4 run would add **paper (numbers hidden) + inputs**.
