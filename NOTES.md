# LogNexus re-implementation from the paper: notes

I built this C++17 implementation using only `paper/paper.pdf` and `paper.txt`, including the
figures on pp. 6, 9, 10, 11 and 13. Build it with `tool/build.sh`, which statically links PCRE2
and liblzma.

```
tool/lognexus compress IN.log OUT.lnx [--mode full|s1|s1s3|lzma] [--tau 0.02] [--chunk-lines 100000] [--threads 4]
tool/lognexus decompress IN.lnx OUT.log
# extra knobs (for the gap experiments below; defaults are the choices documented here):
#   --inner-threads N   internal Stage-1 workers per chunk ("LogNexus-P" uses 4)   default 1
#   --endpoint tau|any  stable-endpoint rule (text vs. Fig. 9)                      default tau
#   --merge-static 0|1  also merge two *static* siblings with equal signatures      default 0
#   --min-count N       lower bound of the count threshold derived from tau        default 2
#   --num-rule bounded|any|hex   Stage-3 numeric-part rule                         default bounded
#   --s1-layout row|col layout of variable strings in --mode s1                     default row
#   --preset N          LZMA preset                                                default 9
```

Results: in all four modes, all 16 datasets pass the token check, and every output is
**byte-identical** to the original (64 of 64 runs). Edge cases also round-trip byte-exactly:
an empty file, no final newline, CR/CRLF/lone CR, empty lines, multiple spaces and tabs,
bytes `\x01`/`\x02`/`\x03`/`\xff` in the input, 40-digit and 100-bit numbers, numbers with
leading zeros, multiple chunks, and several thread counts.

Source layout: `src/header.cpp` handles the patterned metadata fields (regexes and
format-preserving streams). `src/lognexus.cpp` holds Stages 1–3, the ablation modes, the
archive layout and the decompressor. `src/util.cpp` holds the varint/zigzag code, a minimal
ustar tar writer/reader and the LZMA wrapper.

---------------------------------------------------------------------------------------------

## 1. What was clear enough to implement directly

I implemented these parts as described:

* **Overall pipeline (Fig. 4).** Stage 1 builds the structural tree, Stage 2 encodes the
  variable subtrees, and Stage 3 processes the residuals. All outputs go into tar and then
  LZMA (Sec. 4.1.4).
* **Stage 1 pre-processing (Sec. 3.1.1, Fig. 3).**
  * Patterned header fields are replaced by placeholders (`<X>` month, `<dt>` date-time, `<P>`
    PID), and their values go to columnar streams in line order.
  * A token that contains a digit becomes `<*>`, and its text is appended to the line's varList.
  * For the running example my encoding reproduces Fig. 3 exactly: `Jan` gives `<X>`=1,
    `26 15:32:36` gives `<dt>`=26153236, `[3219]:` gives `<P>`=3219, and the token sequence is
    `<X> <dt> combo sshd(pam_unix)<P> authentication failure; <*> <*> <*> <*>`. Fig. 5 shows
    tokens like `httpd<P>`, which tells me the PID placeholder absorbs `[pid]:`.
* **Local prefix trees and global merge (Fig. 5).**
  * Terminal nodes need not be leaves.
  * Each terminal holds a Record of line IDs. The varLists are kept per line.
* **Subtree merging (Sec. 3.1.2, Fig. 6).**
  * The tree is traversed post-order.
  * Each child's signature is the canonical form of its downstream structure: child labels plus
    child signatures, with siblings sorted. A terminal flag is included, so lines of different
    lengths never merge.
  * When a static child has the same signature as a `<*>` sibling, its label is inserted into
    the varList at the right index for every line beneath it, and its Record is fused into the
    wildcard branch.
  * This reproduces Fig. 6 (a)→(b)→(c).
* **pathID assignment.** Structural pathIDs are numbered pre-order, and Stage-2 pathIDs continue
  the same global numbering (Fig. 7: 0–3; Fig. 9: 4–7 in pre-order).
* **Stage 2 (Sec. 3.2, Fig. 9).**
  * Per-position value filtering, and removal of a position when all its values are filtered out.
  * Ordering by total frequency (descending), then by number of distinct values (ascending).
    This reproduces `v3 → v0 → v2 → v1` for the example.
  * The subtree is built with `cnt`, a traversal stops at the first filtered value, nodes with
    `cnt < threshold` are pruned, and stable endpoints are leaves or nodes with
    `cnt − Σ children ≥ threshold`.
  * Each log gets the pathID of its deepest matched endpoint. Uncovered positions become
    residuals.
* **Stage 3 (Sec. 3.3, Fig. 10).**
  * The queue is processed in line-ID order.
  * Each residual is templatized: numeric parts become placeholders in a template, and the
    template goes into a template dictionary.
  * Template IDs go to `ResVar k` streams, where k is the index of the residual within its log.
    This matches Fig. 10, where ResVar 0 holds residuals from different groups.
  * Numbers go to per-placeholder value streams, encoded as Delta → ZigZag → Varint (the
    `<df_>` example 5001, 0, 1 is reproduced exactly).
* **Decompression (Sec. 3.4).**
  * Reverse lookup of the pathID gives the structural tokens plus the URT-covered values.
  * Residuals are filled from the ResVar streams and the template dictionary.
  * A final left-to-right placeholder substitution reads each header stream in order.
* **Ablation modes (Sec. 4.4).**
  * `lzma` is plain LZMA.
  * `s1` is Stage 1 (including subtree merging) with the varLists stored as raw strings.
  * `s1s3` skips Stage 2, so every variable is a residual.
  * `full` runs all three stages.
* **Chunking and threads.** Input is split into chunks of `--chunk-lines` lines, which
  `--threads` workers process in parallel. Each chunk has an independent URT and its own
  streams (`<chunk>/...` inside the tar).

---------------------------------------------------------------------------------------------

## 2. Gaps: where the paper does not say enough, and what I chose

Confidence is my estimate that the choice matches the original: **H** high, **M** medium,
**L** low.

| # | Gap | What the paper says | My choice | Conf. |
|---|---|---|---|---|
| G1 | **Tokenization** | "logs are tokenized" (3.1.1); nothing more. | Split each line on the single space character `' '`. Consecutive spaces produce empty tokens, which are ordinary static tokens, so the original whitespace is restored exactly. Tabs stay inside tokens. Lines are split on `\n`. A trailing `\r` is removed and stored as a per-line EOL flag (one byte per chunk if uniform). A missing final newline is a flag. | M (they probably split on whitespace and only guarantee token-equality, which is the paper's own check) |
| G2 | **Header regular expressions** | "dates, timestamps, and PIDs… identified using regular expressions" (3.1.1); examples `<X>` month, `<dt>`, `<P>`. The Threats section says they are "predefined". | Three generic PCRE2 patterns, not per-dataset log formats (`src/header.cpp`). **`<X>`**: month abbreviation followed by a day number, or weekday abbreviation followed by a month; value 1..19. **`<dt>`**: optional date prefix (`yyyy-mm-dd[ T_-:]`, `yyyymmdd-`, `mm-dd[-yy] `, `dd `) + `hh:mm:ss[.,:frac]`; or an ISO date followed by a dotted time (BGL); or a bare `yyyy-mm-dd`/`yyyy.mm.dd`. **`<P>`**: `\[(0\|[1-9]\d*)\]:`. Patterns are applied to the whole line, not only to a header prefix. | L for the exact regexes (they may use LogHub per-dataset formats); H for the placeholders shown in Fig. 3/5 |
| G3 | **What a `<dt>` value is / format metadata** | Fig. 3: value `26153236` for `26 15:32:36`. "pattern-specific placeholders whose decoders preserve the format information… such as the original widths" (3.1.1). | The value is the concatenated digits (exactly Fig. 3's 26153236). The format is the matched text with every digit replaced by `d` (e.g. `dd dd:dd:dd`), interned in a per-chunk format dictionary, with one format ID per occurrence. Matches with more than 18 digits are split into 18-digit pieces. Delta is computed per (format, piece). | H for the value, M for the metadata representation |
| G4 | **Where placeholders live** | Placeholders are tokens such as `httpd<P>`. | A 2-byte marker `\x01`+letter. A literal `\x01` in the input is escaped as `\x01E`, so arbitrary bytes are safe. | (implementation detail) |
| G5 | **How τ becomes a count** | τ=0.02 is "universal" (3.2.1, 4.5). The example uses "threshold=2" on a group of 7 logs. Fig. 11 calls a higher τ "a higher threshold". | threshold = `max(2, ceil(τ · N_group))`. The same count is used for value filtering, subtree pruning and the endpoint residual. The lower bound of 2 is mine: a value seen once can never be shared. | M |
| G6 | **Stable endpoint vs. Fig. 9** | Text: residual `cnt − Σchild ≥ τ`. Fig. 9 marks uid=509 (residual 1, threshold 2) as an endpoint. | I follow the text (`--endpoint tau`). A log whose deepest matched node is not an endpoint falls back to the deepest endpoint *ancestor*, or to the structural pathID, and the rest becomes residual. The paper never says what happens to such logs; this fallback is my choice. `--endpoint any` (residual ≥ 1, as in Fig. 9) is +0.2% on average. | M |
| G7 | **Which siblings merge in subtree merging** | The principle covers a "static subtree and a wildcard subtree"; the algorithm says "any sibling subtrees sharing identical signatures… merges them". | By default only a static child merges into a `<*>` sibling. `--merge-static 1` also merges ≥2 static siblings into a new `<*>` (avg CR −0.2%). The varList insertion index is the number of `<*>` on the path above the merged node. | M |
| G8 | **Signature definition** | "concatenating its descendant tokens (with lexicographical sorting of multiple branches)". | An interned canonical ID of (is-terminal, sorted list of (child label, child signature)). The node's own label is excluded, so that `rhost=julia…` and `<*>` can match. | H |
| G9 | **Stage-2 traversal on a filtered value** | "terminates prematurely". | Stop at the first value that is filtered, or whose node was pruned. No gap-skipping. | H |
| G10 | **Stage-3 numeric-part regex** | "regex-based extraction… invariant static fragments and dynamic numeric parts"; `rhost=srv2.alfahost.nl` "cannot be further deconstructed" (atomic). | A numeric part is `(?<![A-Za-z0-9])[0-9]+(?![A-Za-z0-9])`, i.e. a digit run not glued to letters. That makes `srv2…` atomic, as in Fig. 10. Digit runs longer than 18 are split into ≤18-digit pieces. Alternatives in §4. | M (consistent with the figure; real regex unknown) |
| G11 | **Placeholder classes** | Follows Denum: "intrinsic features (e.g., length, first digit)"; Fig. 10 shows `<jb_>` (1119799950), `<c_>` (864), `<fg_>` (693295), `<df_>` (5001). | Class = length, plus the first digit only for numbers of ≥4 digits. This is the only rule I found that reproduces all four Fig. 10 labels (j=10,b=1; c=3; f=6,g=6; d=4,f=5). Because the length is part of the class, leading zeros are always restorable, so the "store the original string" fallback is never needed. | M |
| G12 | **ResVar stream definition** | "ResVar streams" (plural); Fig. 10 shows "ResVar 0" with residuals from different groups. | Stream k holds the template ID of the k-th residual of each log that has at least k+1 residuals. | M |
| G13 | **Serialization of URT, dictionaries, streams** | Not described. | All files are per chunk. `urt` has one line per structural pathID: the token path, `<*>` written as `\x03`. `subtree` holds, per group, the variable order and the number of endpoints. `subpath` has one line per Stage-2 pathID listing the values along its subtree path. Also `pathid` (varints in line order), `tdict` (templates, `\n`-separated), `resvar` (length-prefixed ResVar streams), `values` (class byte + length-prefixed stream), header streams `hX`/`hP`/`hDfmt`/`hDid`/`hDval`, `eol`, and `meta`. A pre-order binary tree with a label dictionary was ~10–15% larger after LZMA than "one path per line", so I switched to the latter. | L (any lossless layout works; sizes differ by a few %) |
| G14 | **Number of files in the tar** | "packs intermediate files with tar and compresses them with lzma". | The ~12–16 files per chunk listed above go in one ustar archive, compressed as one `.lzma` (alone format, preset 9), with a 5-byte magic+mode header. I grouped the many ResVar and value streams into one file each so that 512-byte tar headers do not dominate small inputs. | M |
| G15 | **Chunking semantics** | Sec. 3.1: chunks go to worker threads and the local trees are *merged into one global tree*. Sec. 4.1.4 and 4.3: each 100K-line chunk builds an *independent* URT, and LogNexus-P adds 4 internal workers per chunk. | Two levels. (a) `--chunk-lines` chunks are fully independent archives, processed by `--threads` workers and concatenated in the tar. (b) Inside a chunk, `--inner-threads` partitions build local trees, which are merged into the chunk's global tree. I merge in partition order rather than truly on arrival, so output is deterministic. | M |
| G16 | **S1+LZMA ablation output** | "keeps Stage 1 only… groups structurally similar logs before final LZMA". | Header streams, the URT skeleton and pathIDs are as in full mode. The varList strings are written grouped by pathID, one log per row (`--s1-layout row`). A column layout (`col`) is also available, and is stronger (avg 25.29). | L; this choice strongly affects the S1 vs. S1+S3 comparison |
| G17 | **Stage-2 parallelism, Stage-2 for groups without variables, determinism** | Stage-2 groups are processed "in parallel" (4.3). | Sequential (the paper's speed claims are not a goal here). Groups with no variables are skipped. Children are serialized in sorted label order. | (perf only) |
| G18 | **Which numeric streams are delta-encoded** | `<dt>` and the Stage-3 value streams. | `<dt>` (per format/piece), `<P>`, and every Stage-3 class stream: Delta→ZigZag→Varint. `<X>` is one raw byte. I checked delta against raw values: avg CR 23.7 with delta vs. 22.3 without, so delta clearly helps. | H |
| G19 | **LZMA settings** | "lzma". | liblzma preset 9 (same as `xz -9`). Preset 9e would add +0.6%. | M |

---------------------------------------------------------------------------------------------

## 3. Mismatches and contradictions found in the paper

1. **Fig. 9 vs. the stable-endpoint rule (Sec. 3.2.2).** The text puts the threshold at 2 in
   the example (Fig. 9a: "Filtering (threshold=2)") and requires residual ≥ τ. But `uid=509`
   (cnt 3, child cnt 2 → residual 1) is assigned pathID=4, and L6 is encoded as pathID 4. The
   text sidesteps this: "*If* this residual meets the threshold…".
2. **varList order in Fig. 5 vs. Figs. 3/9.** Fig. 5 labels the sshd varList as
   `rhost=pok… user=test1 uid=509 euid=0` (rhost first). Fig. 3 and Fig. 9 have
   `[user=test1, rhost=…, uid=509, euid=0]`, which is the line order.
3. **Fig. 5 vs. subtree merging.** Fig. 5's local tree (b) and global tree (c) already show
   `user=root`, then `rhost=ju`, as *static* nodes, with Groups 5/6 holding only 2–3
   variables. Fig. 6 then merges them. That is consistent with the text, but Fig. 5's "Group 3"
   lists 4 variables starting with rhost, which conflicts with item 2.
4. **Fig. 10 placeholder naming.** `<c_>` (864) has no first-digit letter, while `<jb_>`,
   `<fg_>` and `<df_>` do. The text says "e.g., length, first digit". I resolved this in G11.
5. **Chunking.** Sec. 3.1 merges all chunk-local trees into one global tree. Sec. 4.3 says each
   100K-line chunk builds an independent URT. These are two different levels of parallelism
   that the paper never cleanly separates (G15).
6. **τ as a fraction vs. an absolute threshold.** τ=0.02 (Sec. 4.5) vs. "threshold=2" and
   "cnt falls below the pruning threshold τ" (Sec. 3.2) (G5).
7. **Ablation percentages (Sec. 4.4) use two different averaging methods.** The CR gains
   (83.25%, 34.33%, 11.48%) are means of per-dataset ratios. The speed gains (31.74%, 7.64%,
   49.93%) are ratios of the Table-5 averages. I recomputed both from Table 5. Ratios of
   averages give 81.2%, 41.2% and 8.5% for CR. Means of ratios give 42.2%, 6.8% and 56.2% for
   speed.
8. **Table 5 speeds vs. Table 1.** Table 5's "Full" speed column equals Table 1's
   *LogNexus-P* column (e.g. Android 34.116), while its CR column equals plain LogNexus. The
   text says it uses "the same chunked and parallel setting as RQ1", so the speed ablation is
   effectively for LogNexus-P.
9. **Abstract vs. Sec. 4.2.** The abstract says 9.48%, Sec. 4.2 says 9.47% (minor).
10. **Fig. 4 backend.** It shows gzip/bzip2/lzma as alternative backends. The evaluation uses
    only tar+lzma.
11. **Sec. 3.1.1's leading-zero promise vs. Stage 3.** The text says a placeholder is emitted
    "only when the original token form can be restored… Otherwise, LogNexus stores the original
    token string". With length-based classes (Fig. 10) restoration is always possible, so the
    fallback is only needed if a class does *not* encode the length. The paper's actual class
    rule is not given.

---------------------------------------------------------------------------------------------

## 4. Results (2,000-line LogHub samples, default settings, single chunk)

The full per-mode tables are in `results_full.md`, `results_s1s3.md`, `results_s1.md` and
`results_lzma.md` in the workspace root. All runs pass the token check 16/16 and are
byte-identical 16/16.

| Dataset | xz -9 | lzma | s1 | s1s3 | full | full CS MB/s | full DS MB/s |
|---|---|---|---|---|---|---|---|
| Android | 16.57 | 16.61 | 22.86 | 19.26 | 21.72 | 9.6 | 76.1 |
| Apache | 23.66 | 23.80 | 40.21 | 41.41 | 47.34 | 13.0 | 72.9 |
| BGL | 7.96 | 7.97 | 9.06 | 9.41 | 9.45 | 6.0 | 55.9 |
| HDFS | 6.73 | 6.74 | 7.40 | 7.41 | 7.99 | 6.6 | 54.5 |
| HPC | 8.00 | 8.02 | 8.55 | 10.73 | 10.53 | 5.7 | 49.6 |
| Hadoop | 29.28 | 29.37 | 44.12 | 38.73 | 43.61 | 16.2 | 104.2 |
| HealthApp | 14.09 | 14.13 | 17.69 | 20.85 | 21.55 | 8.6 | 63.7 |
| Linux | 18.53 | 18.59 | 29.66 | 26.81 | 28.48 | 10.0 | 74.7 |
| Mac | 9.20 | 9.21 | 10.16 | 9.46 | 9.72 | 6.0 | 52.9 |
| OpenSSH | 19.02 | 19.09 | 44.06 | 41.81 | 45.39 | 12.9 | 83.5 |
| OpenStack | 14.18 | 14.19 | 18.04 | 16.25 | 17.75 | 13.4 | 94.2 |
| Proxifier | 13.19 | 13.22 | 16.70 | 15.05 | 16.43 | 8.1 | 66.1 |
| Spark | 19.77 | 19.85 | 29.21 | 27.44 | 28.82 | 10.3 | 70.1 |
| Thunderbird | 15.74 | 15.77 | 18.83 | 12.96 | 14.41 | 7.6 | 67.2 |
| Windows | 29.76 | 29.89 | 45.31 | 40.54 | 40.49 | 11.8 | 87.1 |
| Zookeeper | 15.99 | 16.02 | 27.37 | 22.74 | 28.01 | 12.4 | 84.5 |
| **Avg** | 16.35 | 16.41 | 24.33 | 22.55 | **24.48** | 9.9 | 72.3 |

Average compression speed: lzma 7.2, s1 9.4, s1s3 9.4, full 9.9 MB/s. The timings are very
noisy on files of about 0.3 MB.

### Comparison with the paper's trends (Tables 1, 2, 5)

* **Beats general-purpose LZMA/xz.** This holds: full beats `xz -9` on 15 of 16 datasets, by
  +43.7% on average (mean of ratios). The exception is Thunderbird, discussed below. The paper
  reports 88.2 vs. 31.8 on full datasets. Absolute numbers are much lower here because a
  2k-line sample gives far less redundancy, and the dictionaries and URT do not amortize.
* **Stage 1 helps (paper: +83.25% over LZMA).** This holds: +40.9% (mean of ratios), and
  better on all 16 datasets. S1 is also faster than plain LZMA (paper: +31.7%; here about +30%).
* **Stage 3 helps on top of Stage 1 (paper: +34.33%).** This does **not** reproduce: s1s3 is
  5.3% *worse* than s1 on average, and better on only 5 of 16 datasets (Apache, BGL, HDFS,
  HPC, HealthApp). The reasons I found:
  1. On 2k lines, the per-chunk template dictionary and the per-class value streams do not
     amortize.
  2. Splitting repeated composite strings (IPs, hostnames, paths) into numbers spread across
     class streams destroys the long exact repeats that LZMA exploits in the raw-string S1
     layout. Plain S1 strings are already very LZMA-friendly at this size.
  3. G10/G11/G16 are guesses. In particular the S1 output layout is unspecified, and a
     columnar S1 is even stronger (25.29).
  4. Thunderbird is the worst case. Messages like `… source name bn526 bn527 bn528 …`
     produce thousands of unique atomic templates under the figure-consistent numeric rule.
* **Stage 2 helps on top of S1+S3 (paper: +11.48%).** This reproduces: +7.8% (mean of ratios),
  better on 14 of 16 datasets. Full is also the fastest LogNexus variant (paper: Stage 2 is
  the main speed accelerator), but the gain is small here (+4.8%).
* **Datasets where the paper's LogNexus is relatively weak (HDFS, Spark).** This can't be
  compared directly because there are no baseline compressors here. Spark is one of 9 datasets
  where full ends slightly below my (row-layout) s1. HDFS gains +8% over s1 but stays the
  hardest dataset in absolute terms (CR 7.99).
* **τ sensitivity (Fig. 11).** Average full CR for τ = 0.002 / 0.005 / 0.01 / **0.02** / 0.05 /
  0.1 / 0.15 is 24.33 / 24.21 / 24.34 / **24.48** / 24.34 / 24.31 / 24.12. The curve is flat,
  and the best fixed τ is 0.02, the same conclusion as the paper.
* **Chunk size (Table 6).** Smaller chunks lose ratio: `--chunk-lines 500` gives 21.40 vs.
  24.48 for one chunk. This is the same direction as the paper.
* **Decompression (Table 2).** All 16 datasets restore every token, as the paper reports for
  LogNexus. Here the output is also byte-identical.

### Variants of the unclear choices (average full CR over the 16 datasets)

| Variant | avg CR | Note |
|---|---|---|
| default (all choices above) | 24.48 | |
| `--endpoint any` (Fig. 9 reading of G6) | 24.53 | |
| `--merge-static 1` (G7) | 24.43 | |
| `--min-count 1` / `3` (G5) | 24.43 / 24.52 | |
| `--num-rule any` (every digit run numeric; G10) | 24.94 | s1s3 22.47; Thunderbird 21.9, OpenStack 14.5 |
| `--num-rule hex` (digits glued to letters are numeric unless the word is all-hex) | **25.25** | s1s3 22.92; Thunderbird 23.3 |
| LZMA preset 9e | 24.64 | |

The best average comes from `--num-rule hex`. I did **not** make it the default, because it
contradicts the paper's own worked example: it would split `srv2` in `rhost=srv2.alfahost.nl`,
which Fig. 10 shows as an atomic template. The figure-consistent rule is the more faithful
reading. The difference is listed so the reader can see how much this one unspecified regex
matters, mostly on Thunderbird and Windows.

---------------------------------------------------------------------------------------------

## 5. Was the paper enough to rebuild the tool?

**Mostly yes for the algorithms.** Stage 1 subtree merging, Stage 2 filtering, reordering,
pruning and endpoints, and the Stage 3 stream structure are described well enough, with a fully
worked example, that I could check each step against Figs. 3 and 5–10. Lossless restoration
needed no guesswork beyond the format-preserving rule.

**No for reproducing the numbers.** The parts that decide the compression ratio are
unspecified:

* the exact regexes (header fields and the Stage-3 numeric parts),
* the placeholder class rule,
* how τ becomes a count,
* the serialization of the URT, dictionaries and streams,
* the S1 ablation output.

Changing one of these alone (e.g. the numeric-part rule) moves the average CR by about 3% here
and by up to 60% on single datasets. The Stage-3 benefit reported in the paper did not
reproduce on the 2k-line samples with my choices, while the Stage-1 and Stage-2 benefits did.
