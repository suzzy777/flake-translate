# Pipeline summary 4: the current pipeline (v6 and v7)

**Question:** is a paper detailed enough for an AI agent to rebuild its tool and reproduce one of its
result tables?

**Idea:** the agent builds the tool from the paper (with the table's numbers hidden) and the real input data.
Then **our tool** and the **authors' tool** run on the **same inputs**, and both are compared with the paper.

Code: `pipeline/repro6.py` (v6) and `pipeline/repro7.py` (**v7, latest**). Older versions are kept unchanged;
see `PIPELINE_SUMMARY.md` (v1/v2), `PIPELINE_SUMMARY_2.md` (v2–v4), `PIPELINE_SUMMARY_3.md` (v4).

## Steps (one paper, one table)
```
paper + artifact ─► pick ─► fetch ─► curate ─► leak check ─► mask ─► build ─► grade ─► compare ─► gaps
```

| # | Step | Who | What it does |
|---|---|---|---|
| 0 | pick | agent (paper only) | Chooses the table if you don't name one: per-project, tool-made, effectiveness or efficiency |
| 1 | fetch | script | Downloads the authors' artifact, or uses a local folder |
| 2 | curate | agent, then script | The agent sorts the artifact's files into **inputs** and **ground truth**; a script copies them exactly and refuses code files (v7: see below) |
| 3 | leak check | script, then agent | Removes ground truth from the inputs. **Stops** if any is left |
| 4 | mask | script | Blanks **every number** in the target table (except row names) in the builder's copy of the paper. Lists sentences in the text that repeat results (%, ×, "faster by") for a quick check by hand |
| 5 | build | agent | Builds the tool from the **masked paper + inputs** only, and writes notes on what the paper left out. Then frozen |
| 6 | grade | agent, script, agent | Runs our frozen tool on the inputs → **our table** |
| 7 | compare | agent, script, agent | Runs **only the authors' own tool** (no baselines) on the same inputs → **their table**, then a report: paper vs. theirs vs. ours, and why they differ |
| 8 | gaps | agent | Lists every detail the paper left out or got wrong (`gaps.csv`): type, and whether it changed our result |

## What changed since v4
| Version | Change | Why |
|---|---|---|
| v6 | Build stops if the agent didn't finish or a required file is missing | Some builds ended half-done |
| v6 | Only the authors' own tool is built and run, not baselines | Baselines cost time and aren't what we measure |
| v6 | New mask: blank all numbers in the table, not just "result-looking" ones | The old mask missed values with units (e.g. "77.5 µs") |
| v6 | New **gaps** step | Gives RQ2 a list of missing details per paper |
| v7 | `--code-inputs` switch: code files can be copied as **inputs** when they are what the tool analyzes (e.g. C programs for a verifier). Off by default; every copied code file is listed for a check by hand | The loop-invariant paper's inputs are C programs |
| v7 | **Guard:** even with the switch on, a code file is refused if it looks like part of the authors' tool (folder like `src/`, `tool/`, or a build file next to it). `--accept-code-inputs` overrides after a check by hand | So the switch can't pass the authors' code to the builder |

## Who sees what
| | Paper | Inputs | Ground truth | Authors' code |
|---|---|---|---|---|
| curate, leak check | ✓ | ✓ | ✓ | ✓ (read only) |
| **build** | ✓ (table numbers blanked) | ✓ | ✗ | ✗ |
| grade | ✓ | ✓ | ✓ | ✗ |
| compare, gaps | ✓ | ✓ | ✓ | ✓ |

## Limits
- **Time:** each long run gets up to 24 h; if it won't fit, a reduced set or sample is used.
- **Money:** $20 cap per paper (most runs cost $5–15).

## Known issue (to fix)
- In a custom Docker image (e.g. the Frama-C image), tools installed outside the usual program folders are
  invisible to the build agent. This hid Frama-C in the loop-invariant run, so that run must be redone after the fix.

## What to look at after a run
- `compare/work/compare/REPORT.md`: paper / theirs / ours, and why they differ.
- `gaps/work/out/GAPS.md`: what the paper left out.
- Fairness checks: `data/LEAKCHECK.md`, `data/COPY_REPORT.md` (code inputs), `paper_masked/MASK_REPORT.json`.

## Run
```
cd flakeadapt/pipeline
python3 repro7.py run NAME --paper P.pdf (--artifact URL | --artifact-dir DIR) [--table "Table 3"] \
    [--code-inputs] [--accept-code-inputs] [--build-turns 400]
```

## Results so far
12 papers. Short version: 4 match, 5 partly match, 1 doesn't (DynCA), 1 has no result (DepReduce),
1 must be rerun (Loop Invariants). Details and RQ answers: `RQ_ANSWERS.md`.
