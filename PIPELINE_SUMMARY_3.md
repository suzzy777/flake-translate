# Pipeline summary 3: the final pipeline (v4)

**Question:** is a paper detailed enough for an AI agent to rebuild its tool and reproduce one of its
result tables?

**Idea:** the agent builds the tool from the paper and the real input data. Then **our tool** and the
**authors' tool** run on the **same inputs**, and both tables are compared with the paper, cell by cell.

Code: `pipeline/repro4.py`. This is **v4, the final version** (v3 + new table rules, strict leak check, and masked table numbers).

## Steps (one paper, one table)
```
paper + artifact ─► pick ─► fetch ─► curate ─► leak check ─► mask ─► build ─► grade ─► compare
```

| # | Step | Who | What it does |
|---|---|---|---|
| 0 | pick | agent (paper only) | Chooses the table, only if you don't name one: a table with **per-project results**, about **effectiveness or efficiency**, **made by the tool** (not by hand). Stops if there is none |
| 1 | fetch | script | Downloads the authors' artifact, or uses a local folder |
| 2 | curate | agent, then script | The agent sorts the artifact's files into **inputs** (what the tool runs on) and **ground truth** (facts needed for scoring that exist without running any tool, e.g. which transaction was the hack). It never picks the authors' code or outputs. A script copies the files exactly |
| 3 | leak check | script, then agent | Searches the inputs for ground truth. Removes it. **Stops** if any is left |
| 4 | mask | script | Blanks the target table's result numbers in the builder's copy of the paper (and where the text repeats them) |
| 5 | build | agent | Builds the tool from the **masked paper + inputs** only. Writes notes on everything the paper left out. The tool is then frozen |
| 6 | grade | agent, script, agent | Runs our frozen tool on the inputs (no internet, no agent) and scores it → **our table** |
| 7 | compare | agent, script, agent | Runs the **authors' tool** on the same inputs → **their table**. Writes a report: paper vs theirs vs ours, and why they differ |

## Who sees what
| | Paper | Inputs | Ground truth | Authors' code |
|---|---|---|---|---|
| curate, leak check | ✓ | ✓ | ✓ | ✓ (read only) |
| **build** | ✓ (table numbers blanked) | ✓ | ✗ | ✗ |
| grade, compare | ✓ | ✓ | ✓ | compare only |

## Limits
- **Time:** each long run gets up to 24 h. If all projects won't fit, it runs the authors' reduced set,
  or some whole projects (compared exactly), or a random sample (trend only).
- **Money:** $20 cap per paper.

## What to look at after a run
- `compare/work/compare/REPORT.md`: the result (paper / theirs / ours, and why they differ).
- `frozen/tool/NOTES.md`: what the paper left out.
- Fairness checks: `data/LEAKCHECK.md` (0 hits), `paper_masked/MASK_REPORT.json` (0 values left).

## Run
```
cd flakeadapt/pipeline
python3 repro4.py run NAME --paper P.pdf --artifact URL [--table "Table 3 (caption)"]
```

## Results so far (with the earlier version, without masking)
- **CrossGuard:** the authors' tool matches the paper exactly. Ours blocks 36/37 hacks but has too many
  false positives (2.42% vs 0.26%), mainly because the paper leaves out a scoring rule and hand-written
  per-project lists. One input file had hack labels in it; the strict leak check now stops that.
- **PromiseTune:** built and graded; the authors' tool is still running.

Older versions and their differences: `PIPELINE_SUMMARY.md` (v1/v2) and `PIPELINE_SUMMARY_2.md` (v2–v4).
