# LogNexus (ISSTA 2026): rebuilt from the paper only vs. the authors' artifact

**Setup**
- A fresh Claude Code agent (Opus 5.5) got only the paper PDF and text, the 16 LogHub 2,000-line
  samples, and a task file. It had no internet and no artifact; its log was checked afterwards.
- It took 15 minutes (about $5 of plan usage, not billed) and produced 1,600 lines of C++.
- It wrote `run1/ws/tool/NOTES.md`, listing 19 gaps and 11 contradictions.
- After that, the authors' artifact (2,400 + 1,200 lines of C++) was built and run on the same 16
  files.

## Results (compression ratio, same 16 files, τ = 0.02)

| | xz | Stage 1 | Stage 1+3 | Full |
|---|---|---|---|---|
| Original | 16.4 | 20.4 | 21.7 | **22.9** |
| Rebuild from paper | 16.4 | 24.3 | 22.6 | **24.5** |

- **Both tools are lossless at the token level on all 16 files.**
  - The rebuild is also byte-identical (16/16).
  - The original is byte-identical on none (0/16): it normalizes whitespace and may drop blank
    lines, which its README acknowledges.
- **The rebuild compresses better than the original on 14 of 16 files.** The xz level difference
  (9 vs 6) doesn't explain this: rerunning the rebuild at level 6 gives the same 24.48 on these
  small files.
- **The original with the paper's per-dataset τ** (see below) averages 22.6, about the same as 22.9.
- **In the original, every stage helps a little** (20.4 → 21.7 → 22.9), roughly as the paper says.
- **In the rebuild, "Stage 1 only" is already strong** (24.3), so Stage 3 appears to hurt. That
  comes from a description mismatch (point 2 below), not from a bad rebuild.

## Where the paper's description and the real code differ

1. **τ is not universal in the main results.**
   - The paper says "we use τ as our universal threshold" and recommends 0.02.
   - The main table (avg CR 88.2) actually uses a **different τ per dataset, from 0.001 to 0.12**
     (`configs/paper_thresholds.csv`). Only the README says so.
2. **The "Stage 1 + LZMA" ablation is not what the paper describes.**
   - The paper says this variant "groups structurally similar logs before final LZMA".
   - The code writes the variables **in original line order**, and the output **cannot be
     decompressed**. The README calls it "compression-only".
   - The rebuild followed the paper and grouped the logs. That makes Stage 1 much stronger and
     changes the ablation's conclusion.
3. **The regexes are hand-written for each dataset.**
   - The paper says only "predefined regular expressions" for dates, timestamps and PIDs.
   - The code has **16 dataset-specific regex sets**, including IP addresses and Spark's "MB/KB/GB"
     sizes. The dataset name is a required argument.
   - The rebuild had to use generic regexes (its notes flagged this as low-confidence).
4. **There are two thresholds, not one.**
   - Value filtering uses `max(5, τ·N)`; pruning and endpoints use `τ·N`.
   - The paper says a single universal τ. The rebuild guessed `max(2, ceil(τ·N))` for all three.
5. **An extra endpoint rule** ("perfect passthrough": a node with one child of equal count gets no
   ID) is not in the paper.
6. **Stage 3's number rule:** only 2–15-digit numbers with no leading zero, not glued to letters,
   `+` or `-`. The paper just says "regex-based extraction". The rebuild's guess was close (any
   digit run not glued to letters).
7. **Whitespace and blank lines:**
   - The code splits on any whitespace and may drop blank lines.
   - The paper only promises token-level restoration, which is consistent.
   - The rebuild chose exact restoration, which is stricter than the original.
8. **Backend:** the code uses `tar -cJ` (xz, default level). The paper says "lzma".

## What matched
- The three-stage structure, the URT, subtree merging, variable reordering, `cnt` pruning, the
  stable-endpoint rule, Delta/ZigZag/Varint, and 100K-line chunks with independent archives.
- The paper's architecture description is a fair (simplified) abstraction of the code for the
  **algorithm**.
- The differences are in the **evaluation setup** (per-dataset τ, the ablation definition) and in
  **engineering details** (per-dataset regexes, two thresholds, the extra endpoint rule).

## Answer to the question
- **Can an agent rebuild a working, correct tool from the paper alone?** Yes. It works, it is
  lossless, and on these samples it compresses as well as the original or better.
- **Can it reproduce the paper's numbers and conclusions?** Not fully. Some reported results depend
  on choices the paper doesn't state or states differently:
  - per-dataset τ;
  - the S1 ablation that keeps line order and can't be decompressed;
  - per-dataset regexes.
- The agent's own notes predicted most of these as low-confidence gaps (τ, regexes, S1 layout).

## Limits
- One paper and one agent run.
- The data are 2,000-line samples, not the full 77 GB, because Zenodo is blocked here.
- Timing was not compared; the files are too small.

Files: `run1/ws/tool/` (rebuild and NOTES.md), `compare/` (scripts and per-mode results of the
original), `../lognexus_actual_artifact/src/` (original source, built locally without Docker).
