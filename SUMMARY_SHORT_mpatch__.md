# mpatch: rebuilt from the paper only (short summary)

**What mpatch is:** a tool that applies a code change (patch) to a *different version* of a file,
like `git cherry-pick`, but better at finding where the change belongs.

**What we did:**
- An agent got only the paper (no code) and built mpatch in Rust in 10 minutes.
- It also rebuilt the paper's evaluation and listed where the paper was unclear.
- **Test data:** 180 real cherry-picks from 3 projects (redis, Kafka, CPython), 60 each. The
  paper used about 700 projects.

## Results (fully automatic = result exactly matches what the developer committed)

| | mpatch | GNU patch | git cherry-pick | git apply |
|---|---|---|---|---|
| Fully automatic (our rebuild) | **81%** | 69% | 72% | 56% |
| Fully automatic (paper) | **59%** | 40% | 41% | 16% |
| F1 (our rebuild) | **0.97** | 0.92 | 0.93 | 0.85 |
| F1 (paper) | **0.95** | 0.90 | 0.90 | 0.84 |

- **The paper's conclusions hold:** mpatch is best in every language, and the other tools rank in
  the same order.
- **Our numbers are higher for all tools** because we used 3 projects instead of about 700 (a
  different, easier mix).

## Was the paper enough?

**The tool: mostly yes.** The algorithm is clear: match lines, drop changes that don't fit, apply
the rest. Unclear parts:
- where exactly to insert a new line when the target has extra lines;
- what counts as the "neighbour" of a block of new lines;
- how ties are broken when matching lines.

**The evaluation: less clear.** The paper doesn't say exactly how it:
- decides a change is "correct" vs "wrong location";
- counts "required fixes" (defined two different ways in two sections);
- averages the scores.

So we can compare trends, not exact numbers.

## Takeaway
- **mpatch's paper describes the tool better than LogNexus's paper.**
- Here, the vague part is the **evaluation method**, not the tool.
- See the update below for the comparison with the authors' real mpatch.

---

## Update: compared with the authors' real mpatch (same 180 cases, same scoring)

| | Our rebuild | Their mpatch |
|---|---|---|
| Fully automatic | **81.1%** | **80.0%** |
| F1 | 0.97 | 0.97 |
| Same outcome on a case | **170 of 180 cases** | |

- **Practically the same tool.** The small difference is not statistically significant (p = 0.41).
- Both fully automatic on 142 cases; only ours on 4, only theirs on 2, neither on 32.

**Where the paper and their code differ (small):**
1. **Input format:** their tool only reads Unix `diff -Naur` patches and fails on `git diff`
   output. The paper just says "unified diffs". At first it scored ~3% because of this; with Unix
   diffs it works.
2. **Hidden setting:** the filter has a "distance cutoff" (default 2). It keeps an insertion if a
   matched line is within 1 line, not only "directly above or below" as the paper says. Not in the
   paper.
3. **Line matching:** they use the `similar` Rust library. Our agent guessed this exact library in
   its notes.
4. **End of file:** their tool drops the final newline of a file (the paper's scoring ignores
   this).

**Takeaway:** for mpatch, the paper's description **matches the real code closely**, and the
rebuild behaves almost identically. Compare LogNexus, where the code had per-dataset settings the
paper didn't mention.

## Update 2: their evaluation code vs. what the agent guessed

The paper leaves the scoring vague. Here is what their code really does, and whether the agent's
guess matched:

| Gap in the paper | Their code | Agent's guess | Match? |
|---|---|---|---|
| How changes are classified | **8 classes**, not the 5 in Table 1: adds "filtered incorrectly" (counted as FN), "mitigated missing" (TP) and "mitigated invalid" (TN) | the 5 classes of Table 1 | ❌ partly |
| How a change is matched to the result | by line content, counting duplicates | by line content, counting duplicates | ✅ |
| "Required fixes" | FP + FN per patch, averaged over patches | FP + FN per patch | ✅ |
| "Fully automatic" | no FP and no FN | the same | ✅ |
| Averaging | per patch; patches with nothing required are **skipped**; undefined values ignored | per patch; undefined values counted as 1 | ❌ small |

- **Most of the agent's guesses about the evaluation were right.**
- The real hidden part is the **3 extra outcome classes**. The paper's Table 1 shows only 5. They
  only matter in rare cases (e.g. a change the developer also made by hand), so their effect on the
  numbers is probably small, but the paper doesn't describe them.
