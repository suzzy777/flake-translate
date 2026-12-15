# LogNexus: rebuilt from the paper only (short summary)

**What we did:** an agent got only the paper (no code), built LogNexus in C++ (15 min), and listed
where the paper was unclear. Then we ran it and the authors' real code on the same 16 log files.

## Results (compression ratio, higher = better)

| | Their code | Our rebuild |
|---|---|---|
| Average | 22.9 | **24.5** |
| Lossless? | yes (tokens) | yes (exact file) |

- The rebuild **works** and compresses as well as the original or a bit better (better on 14/16).
- Small 2,000-line samples, so the numbers are lower than the paper's (88).

## Main differences between the paper and the real code

1. **Threshold τ:** the paper says one value (0.02) for all. The main table actually used a
   **different value per dataset** (only mentioned in the README).
2. **"Stage 1 only" test:** the paper describes it differently from the code. In the code it keeps
   the original line order, and its output **can't be decompressed**. This changes how much Stage 3
   seems to help.
3. **Patterns for dates/times:** the code has **hand-written patterns for each dataset**. The paper
   just says "predefined".
4. **Small rules not in the paper:** two thresholds instead of one, plus an extra rule.

## Takeaway
- **The paper is enough to build a working tool.** The main design matches the code.
- **It's not enough to reproduce the exact numbers.** Those depend on details the paper doesn't
  state.
- The agent's notes had already flagged most of these as unclear.
