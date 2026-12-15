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

**1. Threshold τ**
- τ decides how often a value must appear to count as "common". With τ = 0.02, a value must appear
  in at least 2% of the lines.
- **The paper says** "we use 0.02".
- **But for its main results table,** they picked the best τ for each dataset separately (0.001 for
  Linux, 0.12 for Mac, …).
- It's like tuning settings per test and then reporting it as one fixed setting. Only the README
  admits this.

**2. "Stage 1 only" test**
- To show each stage helps, the paper runs the tool with stages turned off ("Stage 1 only", then
  "Stage 1 + 3", then all three).
- **The paper says** "Stage 1 only" groups similar lines together.
- **The code** doesn't group them; it keeps the original line order, which compresses worse. Its
  output also can't be turned back into the log, so it isn't a real working compressor.
- Because their "Stage 1 only" is weaker, adding Stage 3 looks like a big jump. Our rebuild followed
  the paper, so Stage 3 looked like it didn't help.

**3. Date/time patterns**
- Each log type writes dates differently: `Jun 14 15:16:01` vs `2015-07-29 17:41:44,747`.
- **The paper says** they use "predefined patterns".
- **The code** has a separate hand-written list for each of the 16 datasets, and you must tell it
  which dataset you're compressing.
- Our agent couldn't know this, so it wrote general patterns for all logs.

**4. Small extra rules**
- **The paper says** one threshold is used everywhere.
- **The code actually uses two:** "at least 5, or 2% of lines" in one step, and just "2% of lines"
  in another. It also has one extra rule that isn't in the paper.
- These are small, but they change the results.

## Takeaway
- **The paper is enough to build a working tool.** The main design matches the code.
- **It's not enough to reproduce the exact numbers.** Those depend on details the paper doesn't
  state.
- The agent's notes had already flagged most of these as unclear.
