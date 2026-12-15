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
- **Next:** run the authors' real mpatch on the same 180 cases to check whether the paper's design
  matches their code.
