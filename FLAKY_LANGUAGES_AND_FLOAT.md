# Flaky tests across languages, floating-point flaky tests, and FlakeSync

Meeting notes, December 2026.

---

## Part 1. Do papers say which languages have which flaky tests?

**Yes.** The main paper is **Barbosa et al., "Test Flakiness Across Programming Languages" (TSE 2023)**.
- They read 500 GitHub issues about flaky tests: 100 each for C, Go, Java, JavaScript and Python.
- They sorted each one by root cause.
- Dataset: https://github.com/Test-Flaky/TSE22

**Main causes per language** (number of issues):

| Cause | C | Go | Java | JS | Python |
|---|---|---|---|---|---|
| Async wait | 7 | **31** | **27** | **21** | 17 |
| Concurrency | 15 | **31** | **25** | 15 | 11 |
| Platform dependency | 16 | 8 | 9 | **24** | **30** |
| Network | 5 | **31** | 20 | 6 | 10 |
| Resource leak | **33** | 9 | 8 | 7 | 4 |
| Order dependency | 9 | 5 | 6 | 10 | 10 |
| Unordered collections | 0 | 4 | 4 | 8 | 12 |
| Floating point | 2 | 0 | 4 | 1 | 7 |

**What it says, simply:**
- Each language has its own top problems:
  - C: resource leaks;
  - Go: async, concurrency and network;
  - Java: async and concurrency;
  - JS and Python: platform dependency.
- Async wait and concurrency are big almost everywhere.
- **Order dependency (what iDFlakies finds) is small in every language.**
- The authors suggest flaky-test tools should be built for each language.
- They **don't** prove *why*: the language design itself, or just what each language is used for (Go for servers and networks, Python for science).

**Other studies, one language each:**

| Study | Language | Top causes |
|---|---|---|
| Luo et al. 2014 | Java | async wait 36%, concurrency 20%, order dependency 12% |
| Gruber et al. 2021 | Python | order dependency 59%, infrastructure 28% |
| Hashemi et al. 2022 | JavaScript | concurrency, then OS and network |
| Schroeder et al. 2025 | Rust | async wait 34%, concurrency 25% |
| FlakyGuard (Uber) 2025 | Go | thread-order randomness is #1 (37% of fixes): `select` 45%, async wait 42%, atomicity 13% |

**Why languages might differ** (a review paper, Parry et al. JSS 2023; ideas only, not tested):
- Rust's ownership rules may prevent some shared-state problems.
- JS's single event loop may avoid some thread problems.
- Java's threads expose races and deadlocks.

**Why this matters for FlakeTranslate:**
- Finding more order-dependent tests in other languages has small impact, because order dependency is a small cause everywhere.
- Bigger impact: bring tools for the **big** causes (async wait, concurrency) to languages that don't have them.

---

## Part 2. Floating-point flaky tests: what we tried and found

**What it is:** a test that passes or fails because numbers come out slightly different between runs. For example, the test expects exactly 0.6 but sometimes gets 0.6000000000000001.

### What prior work says
- **Barbosa (TSE 2023):** 14 floating-point cases out of 500 (about 3%): 7 Python, 4 Java, 2 C, 1 JS. All fixed by **loosening the test's check**. No tool proposed.
- **Luo (2014)** and **Dutta (2020)** also mention a few cases. These come from the ChatGPT summary; not checked by us.
- **Machine learning is already covered** (Dutta, Shi, Misailovic):
  - **FLASH** (2020): finds flaky tests in ML projects by changing random seeds.
  - **FLEX** (FSE 2021): fixes them by picking a safer limit for the check, using statistics. 35 tests fixed, 9 accepted by developers.
  - **FASER:** tightens checks that are too loose.

### What we tried: FloatFlake (a small Python prototype)
- **Built from an idea in the ChatGPT discussion.** It runs a project's tests many times while changing:
  1. **set order** (Python's `PYTHONHASHSEED`): adding floats in a different order gives slightly different sums;
  2. **CPU rounding mode** (round up, down or toward zero): a test that only fails here is fragile, but not really flaky.
- **Result on 3 tests I planted:** all 3 labeled correctly (flaky, rounding-sensitive, stable).
- **Catch:** Python computes `0.1 + 0.2` written as plain numbers when it compiles the file, so changing the rounding can't affect those.

### What we found on real cases
We read all 7 Python "floating point" cases in the Barbosa dataset:

| Case | What it really is |
|---|---|
| mxnet #9853 | **real float flaky**: random inputs + float32 math + too-strict check |
| p2c2-base-image | **real float flaky**: robot simulation varies, distance limit too tight |
| golem | probably float flaky: values vary, edge check `0 < 0`; repo deleted |
| MXFusion | actually an **order** bug (dict order on old Python 3.4) |
| pandas, IC, mxnet #11448 | not flaky tests |

### Conclusion
- **None** of the real cases came from adding in a different order or from rounding. The real cause is **numbers that vary between runs** (random inputs, simulations) plus **a check that is too strict**.
- So FloatFlake's idea doesn't match reality. **Lesson: check real cases before building.**
- Floating-point flaky tests are **rare** (about 3%) and **easy to fix** once found (loosen the check).
- In ML they are **already covered** (FLASH, FLEX, FASER).
- A possible gap is **outside ML** (simulations, graphics), but we have only 2 real examples, which isn't enough.
- **Not worth making it the main direction.**

---

## Part 3. FlakeSync: translating a tool for async-wait flaky tests

### Why we did it
- Part 1 shows **async wait and concurrency** are among the biggest causes in almost every language. Order dependency (iDFlakies) is small.
- The tools for async wait are **Java-only**:
  - **FlakeRake** (Rahman et al. 2024) finds them;
  - **FlakeSync** (Rahman & Shi, ICSE 2024) fixes them. It fixed about 84% of 176 known async flaky tests.
- So translating them to other languages:
  - targets a **big** cause, not more order-dependent tests;
  - goes beyond detection, to **repair**;
  - is still translation, so it fits FlakeTranslate.
- It's also a **harder** translation than iDFlakies: FlakeSync changes the program while it runs, to add delays.

### What FlakeSync does
- **Input:** one test already known to be async-flaky.
- **Step 1, find the critical point:** add delays at different lines, with growing delays, until the test fails. The line where a delay causes the failure is the code that has to finish first.
- **Step 2, find the barrier point:** find where the test should wait for that line.
- **Step 3, write a patch:** add a "done" signal after the critical point, and "wait until done" at the barrier. This replaces "sleep and hope".
- It does **not** scan a project. But running step 1 on every test turns it into a **detector**.

### What we did
- A fresh Claude Code agent translated it **Java → Python (pytest)**, with no help, using our pipeline (agent → checks → feedback).
- **Answer key:** 3 planted timing flaky tests (a thread, a thread pool, asyncio), failing 5–15% of runs.
- **A fix only counts if** the patched test passes 20/20 runs **and** 5/5 runs with the slow code delayed by 1 second. A "sleep longer" fix can't pass the second part.

### Results
- **Answer key:**
  - **2 rounds, about $2:** all 3 planted tests repaired.
  - Threads were easy.
  - **asyncio** failed in round 1 of both runs, because Java has nothing like it. The agent had to rewrite the project's `async def` functions to delay them, and use a non-blocking wait.
- **The first run failed, mostly because of my mistakes:**
  - my check flagged a correct wait loop;
  - my planted tests were unrealistically flaky;
  - I demanded more than the original tool does.
- **As a detector on the answer key:** flagged exactly the 3 timing tests out of 5.
- **Real projects:**

| Project | Test | Source | Found failure? | Fix? |
|---|---|---|---|---|
| yamicache | `test_deco_timeout` | iDoFT | yes | no (correct: it checks a time *range*, which a wait can't fix) |
| sparts | `test_execute_async` | Barbosa (issue #95) | yes, the exact error the developers reported | no (reasonable: developers fixed it by retrying, not by waiting) |
| yamicache | whole suite (22 tests) as a detector | — | 18 thread-free tests skipped; 3 GC-thread tests flagged | — |
| yamicache | `test_gc` (found by the scan, not in iDoFT) | — | yes | **yes, and it works**: with the cleanup thread slowed by 2.5 s, the original fails 5/5 and the patched test passes 5/5 |

### What we learned
- Translating this kind of tool **works but is harder**. The parts with no Java counterpart, like asyncio, are where the agent struggles.
- **Detection works better than repair** on real tests. Many real timing tests can't be fixed with a wait.
- **Weak spot:** tests that wait for a fixed time (seconds) get flagged by large delays even if they rarely fail in real life.

## Part 4. Fray → Go
- **Why:**
  - in Go, thread-order randomness is the #1 cause (Uber's FlakyGuard);
  - Fray (OOPSLA 2025) controls thread order for Java tests and replays failures;
  - there's no known Go version (not fully verified).
- **Answer key:** a small Go project with 3 planted thread-order flaky tests:
  - `select` picks randomly (fails 100 in 50,000 plain runs);
  - async wait (336 in 20,000);
  - atomicity (4 in 400,000);
  - plus 2 correct tests that must not be flagged.
- **Result:** **all checks passed in round 1** (15 min, $2.29).
  - All 3 found, and each replay fails 20/20 times.
  - The 2 correct tests were not flagged.
  - The project was left unchanged.
- **How it works (different from Java, since Go has no JVM agent):**
  - it rewrites a copy of the code to add a switch point before every statement;
  - it runs tests with Go on one CPU and automatic switching off, so the tool alone decides the order;
  - strategies are random walk, PCT and POS-like, as in Fray.
- **Limits:**
  - only my 5 tests so far, no real Go project yet;
  - Go's own random choice inside `select` is not fully controlled.

Details: `flakesync_port/RESULTS.md`, `fray_port/RESULTS.md`.
