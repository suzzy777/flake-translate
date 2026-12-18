# Pipeline summary

**Goal:** can an agent rebuild a research tool from the paper alone and reproduce the paper's main table?

## How it works
One command runs five steps. Each step is a separate Claude agent in its own Docker container.

```
paper ──► 0. pick ──► 1. build ──► 2. curate ──► 3. grade ──► 4. compare
          (table)    (our tool)    (data)       (our table)   (theirs vs ours)
```

| # | Step | What it does | Sees the authors' code? | Step cap |
|---|---|---|---|---|
| 0 | pick | Chooses the paper's main results table | No | 15 |
| 1 | build | Builds the tool from the paper only. The tool is then **frozen**. | **No** | 120 |
| 2 | curate | Gets the inputs and the answer key from the artifact | Yes | 60 |
| 3 | grade | Runs our frozen tool and makes **our table** | No | 60 |
| 4a | compare-plan | Writes a script that runs **their** tool | Yes | 50 |
| 4b | compare-run | Runs that script. No agent, no Claude usage. | Yes | — |
| 4c | compare-explain | Writes `REPORT.md`: theirs vs ours, and why they differ | Yes (read-only) | 60 |

## How the builder is kept away from the authors' code
- The artifact is downloaded only after the tool is frozen.
- The builder's container sees only the paper and an empty folder.
- The builder's container has no internet. Only the Claude API is allowed, through a proxy that logs every connection.
- Web search and web fetch are turned off.
- Each step writes an `audit.md` that lists what it did and which sites it reached.

## Run it
```
cd flakeadapt/pipeline
python3 repro.py setup        # once
python3 repro.py run NAME --paper P.pdf --artifact URL [--table "Table 3"]
```
Useful options: `--phases`, `--image`, `--cpus`, `--memory`, `--hours`, `--max-turns`, `--registries`.

## Files
- `repro.py`: the runner
- `prompts/`: one prompt per step
- `docker/`: the container images (agent, Bazel agent, proxy)
- `runs/NAME/`: results of each run

## Cost (mpatch run)
About **$9.5** of plan usage and **38 minutes** in total. Build and compare are the biggest parts.

## Results so far
- **LogNexus:** our tool works, but the paper's numbers can't be reproduced. Key settings are only in the README.
- **mpatch:** close match. Automation was 48% for theirs and 51% for ours. F1 was 0.95 for both.
- **DepReduce:** paused before the build.
- **PPT4J:** dropped, because Claude may already know the paper.
