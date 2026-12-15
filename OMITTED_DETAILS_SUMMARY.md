# What the papers left out: LogNexus vs. mpatch

**In one sentence:** both papers omitted certain implementation settings and evaluation details.
For mpatch these were minor, but for LogNexus they changed the results.

## LogNexus (ISSTA 2026): omissions mattered a lot

**Settings left out:**
- A different τ for each dataset (the paper says one value, 0.02).
- Hand-written date/time patterns for each dataset (the paper just says "predefined").
- Two thresholds instead of one.

**Evaluation detail stated wrongly:**
- The "Stage 1 only" test really works differently: it keeps the original line order, and its
  output can't be decompressed.

**Result:** our paper-only rebuild worked (lossless, avg compression 24.5 vs. their 22.9), but
couldn't reproduce some of the paper's numbers and conclusions (e.g. how much Stage 3 helps).

## mpatch (ICSE 2026): omissions mattered little

**Settings left out:**
- A "distance cutoff" setting (default 2) in the filter.
- Only Unix-style (`diff -Naur`) patch files are accepted, not `git diff` output.

**Evaluation details left out:**
- 3 extra outcome kinds (8 instead of the 5 in Table 1).
- How averages are taken (patches with nothing required are skipped).

**Result:** our paper-only rebuild matched the real tool almost exactly: the same outcome on 170 of
180 cases, and 81% vs. 80% fully automatic.

## Takeaway
- **Implementation:** a paper can be detailed enough to rebuild the core algorithm (both were).
- **Reproduction:** reproducing the exact results also depends on settings and evaluation details
  that papers often leave out.
- **How much this matters varies by paper:** small for mpatch, large for LogNexus.

Details: `lognexus/SUMMARY_SHORT.md`, `mpatch/SUMMARY_SHORT.md`.
