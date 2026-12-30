# What our results show that "Read the Paper, Write the Code" does not (2026-12-30)

**Their finding (social science):** agents can partly redo analyses from a methods description and the data;
failures come mostly from under-specified papers, then from agent errors. Our results agree with that, so the
new part has to be what is specific to SE tool papers.

Early patterns from 12 papers (not percentages). Details: `RQ_ANSWERS.md`.

1. **The paper often isn't the real spec; the code is.** In every paper where we compared, the authors' code
   differs from the text in at least one rule. In Data Repair and PromiseTune the released code even does
   better than the paper reports. "Read the Paper" never runs the original code on the same inputs, so it
   can't see this.
2. **Which numbers reproduce depends on the kind of number.** Counts the paper defines clearly come out the
   same (tests found, records repaired, attacks blocked). Timing, false-positive rates and coverage usually
   don't. Their results are regressions, so this split doesn't show up there.
3. **The gaps that decide the result are about how things are measured and set up.** Examples: what the timer
   covers (AccessRefinery), what counts as a hit (P4), the false-positive rule (CrossGuard), the verifier's
   settings (Loop Invariants), tool versions (DepReduce), RAM. That's typical for SE tools, which depend on
   other tools and the machine; statistics scripts mostly don't.
4. **The authors' own tool often can't run on a normal machine.** 3 of 12 ran out of RAM (DynCA needs about
   256 GB), and the papers don't say how much is needed.
5. **The conclusions survive even when the numbers don't.** Rankings and trends stayed the same, e.g. P4,
   Reynard, CrossGuard.

**Most distinct:** 1 and 3. Point 1 only shows up because we run the rebuilt tool next to the authors' tool.
