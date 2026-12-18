# LDA implementations in R and Python: a bake-off

**[tidylda](https://cran.r-project.org/package=tidylda) is the fastest off-the-shelf LDA
implementation measured here, and the only one that returns the same model regardless of how
many cores it runs on.** Twelve implementations across R, Python and Java were fit on identical
document-term matrices, with identical hyperparameters, and scored by one common code path.

tidylda runs about twice as fast as the next implementation and an order of magnitude faster than
most of the field. Quality is a wash — apart from gensim, scikit-learn and BigARTM, the
engines land within run-to-run noise of each other. Every number below is in
[`results/runs.csv`](results/runs.csv).

---

## Headline findings

**1. tidylda is the fastest implementation measured here** — single threaded *and*
multithreaded, on both corpora. On 20 Newsgroups it reaches 3.6s against tomotopy's 7.5s and
MALLET's 11.0s; single threaded it is 21.7s against tomotopy's 35.0s.

**2. It is the only implementation whose results do not change with thread count.** Every
other threaded engine here gives a different answer depending on how many cores it ran on.

**3. Model quality is broadly a wash.** Apart from gensim, scikit-learn and BigARTM, which
fit noticeably worse, the implementations land on top of each other on both coherence and R² —
by margins comparable to the run-to-run noise. This benchmark is about speed and
reproducibility; it does not establish that any of these engines finds better topics than
another.

### Speed

tidylda is roughly twice as fast as the next implementation, and an order of magnitude faster
than most of the field.

![Fastest time each implementation can reach](results/figures/fig-speed.png)

Best time each implementation can reach on 20 Newsgroups, k = 100, using as many cores as the
package supports:

| Implementation | Language | Best time | Cores used |
|---|---|---|---|
| **tidylda** | **R** | **3.6 s** | 12 |
| tomotopy | Python | 7.5 s | 12 |
| mallet | Java | 11.0 s | 12 |
| sklearn | Python | 19.0 s | 12 |
| text2vec | R | 43.5 s | 1 |
| gensim | Python | 56.0 s | 8 |
| lda | R | 59.2 s | 1 |
| bigartm | Python | 63.2 s | 12 |
| pylda | Python | 235 s | 1 |
| topicmodels-gibbs | R | 271 s | 1 |
| topicmodels-vem | R | 955 s | 1 |
| textmineR | R | 1660 s | 1 |

### Reproducibility across machines

Only tidylda gives the same answer on 12 cores that it gives on one. Every other threaded
engine's topics depend on the core count of the machine that fit them.

![Only tidylda gives the same answer regardless of core count](results/figures/fig-invariance.png)

Swing in mean topic coherence across 1–12 threads. Lower is more reproducible:

| Implementation | AP | 20 Newsgroups |
|---|---|---|
| **tidylda** | **0.0%** | **0.0%** |
| bigartm | 0.0% | 0.0% |
| tomotopy | 4.1% | 4.0% |
| sklearn | 13.8% | 8.1% |
| mallet | 6.8% | 9.5% |
| gensim | 7.0% | 28.4% |

tidylda seeds every work item independently and holds the topic-count vector read-only within
a pass, so its output is bit-identical at any thread count — verified by
[`scripts/98-verify.R`](scripts/98-verify.R), which also confirms that this benchmark's
scoring reproduces tidylda's own native R² and coherence exactly.

BigARTM comes very close but is not identical: its results differ across thread counts only by
floating-point rounding (topic-word probabilities by less than 10⁻⁶), too little to change any
topic's top words, which is why its line and swing look flat.

### Thread scaling

tidylda is also the best scaler in the set — 6.05× on 12 cores, against tomotopy's 4.67× and
MALLET's 3.41×.

![Speedup from additional cores](results/figures/fig-scaling.png)

### Quality against wall-clock time

Quality differences among most of these engines are within run-to-run noise. Only gensim,
scikit-learn and BigARTM separate from the pack, and all three separate downward.

![Quality against wall-clock time](results/figures/fig-frontier.png)

Comparing engines at equal iteration counts would be meaningless — a Gibbs sweep,
a metropolis-hastings accept/reject sweep, and a
variational pass are different units of work. So each engine is run at a ladder of iteration
counts and we plot the quality it reached against how long it took. Up and to the left is
better; a curve that sits above and left of another dominates it.

At the top of each ladder (20 Newsgroups, k = 100, single threaded). **Read the quality
columns as a cluster, not a ranking** — see the note below the table:

| Implementation | Iterations | Time | Peak RSS | R² | Coherence |
|---|---|---|---|---|---|
| tomotopy | 500 | 84 s | 233 MB | 0.578 | 0.1663 |
| textmineR | 500 | 4144 s | 394 MB | 0.553 | 0.1616 |
| topicmodels-gibbs | 500 | 671 s | 26318 MB | 0.542 | 0.1599 |
| topicmodels-vem | 25 | 2030 s | 23728 MB | 0.550 | 0.1594 |
| pylda | 500 | 585 s | 179 MB | 0.552 | 0.1591 |
| text2vec | 500 | 105 s | 400 MB | 0.542 | 0.1590 |
| mallet | 500 | 87 s | 1330 MB | 0.544 | 0.1572 |
| tidylda | 500 | 47 s | 435 MB | 0.552 | 0.1567 |
| lda | 500 | 149 s | 285 MB | 0.503 | 0.1504 |
| bigartm | 25 | 125 s | 4328 MB | 0.500 | 0.1281 |
| sklearn | 25 | 169 s | 288 MB | 0.537 | 0.1236 |
| gensim | 25 | 183 s | 248 MB | 0.481 | 0.1077 |

**Do not rank these engines on quality.** Two things put the differences in perspective:

- Re-running the *same* engine on the same configuration with a different seed moves mean
  coherence by up to **0.0104** (median 0.0039 across replicates).
- The whole spread across the nine clustered engines is **0.0159** — barely more than that
  noise, and less than a fifth of the topic-to-topic standard deviation *within* a single
  model (median 0.0891).

So the ordering of the pack is not a finding. What does survive is the bottom of the table:
**gensim, scikit-learn and BigARTM fit worse than the rest** on coherence (0.108, 0.124 and
0.128 against a 0.150–0.166 pack), and gensim, BigARTM and R's `lda` sit low on R² (0.481,
0.500 and 0.503 against 0.537–0.578). The two metrics disagree about the ordering —
scikit-learn is near the bottom on coherence but inside the pack on R², while `lda` is the
reverse — which is a further reason to hold the rest loosely. Establishing real quality
differences among the clustered engines would need repeated seeds and a significance test,
which is beyond what a speed-focused benchmark should claim.

**The two `lda` packages are still worth reading against each other on speed.** R's `lda`
(Chang, in C) and Python's `pylda` (Riddell, in Cython) implement the same collapsed Gibbs
sampler, so the pair isolates the binding rather than the algorithm: Python's is **3.9×
slower** on 20 Newsgroups (585s vs 149s at 500 iterations) and 4.1× slower on AP. Their fit
numbers differ too, but by less than the replicate noise above, so nothing should be read
into that.

### Memory

topicmodels is the memory outlier by an order of magnitude, at 26 GB on 20 Newsgroups; every
other engine stays under 4.5 GB.

![Peak memory](results/figures/fig-memory.png)

These are whole-process peak RSS, so interpreter and JVM baselines are included rather than
subtracted.

---

## What is compared

Twelve implementations, chosen for being popular and easy to use from R or Python.

| Engine | Language | Family | Threads |
|---|---|---|---|
| tidylda | R | WarpLDA (Metropolis-Hastings) | `threads` |
| text2vec | R | WarpLDA | single threaded |
| textmineR | R | collapsed Gibbs | single threaded |
| topicmodels (Gibbs) | R | collapsed Gibbs | single threaded |
| topicmodels (VEM) | R | variational EM | single threaded |
| lda (Chang) | R | collapsed Gibbs | single threaded |
| MALLET | Java | collapsed Gibbs (SparseLDA) | `--num-threads` |
| gensim | Python | online variational Bayes | `workers` |
| scikit-learn | Python | online variational Bayes | `n_jobs` |
| tomotopy | Python | collapsed Gibbs | `workers` |
| pylda (Riddell) | Python | collapsed Gibbs | single threaded |
| BigARTM | Python | offline EM (regularized) | `num_processors` |

Faster implementations exist — the reference WarpLDA code almost surely beats everything here — but they are
not something you can `install.packages()` or `pip install` and call from a normal analysis, so
they are out of scope. `stm` is excluded as a different model rather than an LDA
implementation. Transfer learning, which only tidylda offers, is also out of scope.

**Vowpal Wabbit is excluded under the same criterion**, despite being a natural candidate. Its
LDA cannot be driven from its Python bindings at all — `example()`, `learn()` and `predict()`
each raise `RuntimeError: unsupported label parser used`, because LDA has no label parser —
and the pip wheel ships no `vw` binary, so reaching its LDA at all required building 9.11.2
from source with CMake and recursive submodules. That is a statement about the packaging of
one algorithm, not about VW, which is actively maintained. A working runner and build script
are kept in the repo (`runners/py/fit-vowpalwabbit.py`, `setup/install-vw.sh`) for anyone who
wants to widen the criterion; no VW numbers are reported here.

## How the comparison is kept fair

Every engine gets the same matrix and the same hyperparameters, and none of them reports its
own numbers.

**One shared DTM.** Every engine fits the same `dgCMatrix` (a sparse column-major matrix) with the same vocabulary in the
same column order. Python and MALLET are handed that vocabulary index directly rather than
tokenizing for themselves.

**One scorer.** Every run writes back `phi` (k × V) and `theta` (D × k);
[`scripts/03-score.R`](scripts/03-score.R) normalizes them, asserts they satisfy the contract,
and pushes all of them through the same two functions:

- **Probabilistic coherence** — `tidylda::calc_prob_coherence(beta, dtm, m = 5)`, averaged over topics.
- **R²** — `mvrsquared::calc_rsquared(y = dtm, yhat = list(x = rowSums(dtm) * theta, w = phi))`.

Both are in-sample, computed on the training DTM. That is how tidylda reports them natively.

**Identical hyperparameters, no tuning.** `alpha = 0.1` per topic, `eta`/`beta = 0.05`, and
every engine's hyperparameter optimizer explicitly disabled — verified per engine, not assumed:
`optimize_alpha = FALSE` (textmineR), `estimate.alpha = FALSE` (topicmodels-VEM),
`--optimize-interval 0` (MALLET), `optim_interval = 0` (tomotopy, whose default is 10), fixed
prior arrays for gensim and scikit-learn, and no optimizer at all in `lda`, `pylda`, text2vec
or tidylda. Where a package has a different convention the runner converts: MALLET's `--alpha`
is the sum over topics, so it gets `k * 0.1`.

**Verified optimized builds.** [`scripts/00-check-builds.R`](scripts/00-check-builds.R) reads
each engine's DWARF `DW_AT_producer` string and fails the run if anything was compiled
unoptimized.

**The iteration axis is not comparable across engines, and one case is worse than it looks.**
Beyond the Gibbs-vs-variational mismatch, text2vec's `fit_transform(n_iter = N)` runs N passes
with `update_topics = TRUE` and then, inside `transform_internal()`, a *second* run of N passes
with topics frozen to infer the document-topic matrix. At the same nominal `n_iter` it does
roughly twice the passes of every other engine. This does not affect the quality-vs-time
frontier, which never uses the iteration count as an axis, but no per-iteration claim should be
made from the raw `iters` column.

**One OS process per run**, launched under `/usr/bin/time -v`. That puts peak RSS on the same
footing across R, Python and the JVM, and stops runs from contaminating each other.

Two clocks are recorded. `fit_sec` is measured inside the runner and spans "here is the shared
DTM" through "training complete" — reshaping the matrix into whatever form the package demands
is included, because that is a real cost of using the package; extracting `phi`/`theta`
afterwards is excluded, because for some engines (gensim especially) that is an extra inference
pass that only our measurement protocol asks for. `wall_sec` is the whole process including
interpreter startup.

## Corpora

Two real corpora, pruned identically, plus a tiny smoke-test set.

| | docs | terms | tokens |
|---|---|---|---|
| `nih` (smoke test only) | 99 | 1,309 | 14,318 |
| `ap` (Associated Press, ships with topicmodels) | 2,242 | 9,172 | 424,341 |
| `20ng` (20 Newsgroups via sklearn) | 17,669 | 20,926 | 1,456,595 |

Pruning: terms in fewer than 5 documents or more than half of them are dropped, then documents
under 5 tokens, iterated to a fixed point.

## Reproducing

```bash
make setup     # GSL, R packages, Python venv, JDK + MALLET -- all into ~/opt, no root
make corpora
make smoke     # one cheap run per engine; do this first
make run       # the full grid, resumable
make score     # -> results/runs.csv
make figures   # -> results/figures/*.png
make report    # -> results/04-report.html
```

The full HTML report ([`results/04-report.html`](results/04-report.html)) has the same charts
plus the k-sweep, the per-run table, and the environment record. It needs to be downloaded or
hosted to view, which is why the results are reproduced above.

tidylda is [on CRAN](https://cran.r-project.org/package=tidylda). These numbers come from a
source build of the development version after 0.1.1, at commit `4b82f70`, recorded in
[`results/env/tidylda-provenance.txt`](results/env/). `setup/install-r-deps.R` prefers that
local tree so a re-run reproduces the exact binary behind these numbers; edit it to benchmark
the CRAN build instead.

## Caveats

- **One machine, one OS, one set of library versions** (24 cores, 125 GB RAM). Absolute times will
  not transfer to other hardware; the ordering should. See [`results/env/`](results/env/).
- **Metrics are in-sample.** A held-out comparison would be a different, larger project.
- **Coherence and R² measure different things and need not agree.** Neither should be used to
  rank the clustered engines — the between-engine differences are on the order of the
  run-to-run noise. See the note under the quality table.
- **Peak RSS includes interpreter and JVM baselines** rather than subtracting them.
- **MALLET's `fit_sec` includes JVM startup**, since it is measured around the `train-topics`
  subprocess; its corpus import step is excluded as corpus preparation.
- **Thread scaling was measured to 12 cores**, not the host's 24.
- Three replicates where the corpus is cheap enough, no statistical testing. 398 runs, zero
  failures.

## Changelog

**2026-12-18 — tidylda updated to the development version at `4b82f70`.** That version
corrects tidylda's sampler so it draws from the LDA posterior
([tidylda#85](https://github.com/TommyJones/tidylda/issues/85)). The previous sampler effectively
ran with priors one larger than set; the corrected one excludes each token from its own
acceptance ratio and draws its proposals from Pólya urns. Its speed is unchanged: run against the
previous build on the same day, the median time ratio was 1.00. Its fit improved: at the top of
the ladder, 20 Newsgroups coherence went from 0.1517 to 0.1567 and R² from 0.546 to 0.552, and
AP coherence from 0.1526 to 0.1569 (median of three seeds). It still sits inside the quality
cluster, where differences of that size are close to the seed-to-seed noise. tidylda remains
bit-identical at any thread count.

As in September, the parallel engines and text2vec were re-measured alongside it, so the speed
table stays like-for-like; the five single-threaded engines are carried over, and their scores
are unchanged. The host ran about 1.05–1.09× slower than in September on single-threaded runs,
across every engine, so absolute times rose slightly while the ordering did not change. This
update also fixes the quality table above, whose time and memory columns still showed the
original 0.1.0-era runs.

**2026-09-10 — tidylda updated to the development version after 0.1.1.** Earlier numbers were
0.1.0. The new version cut the R work that runs after sampling, which the timer includes. Model
output is bit-identical to 0.1.0, so only timings moved. The engines that can use more than one
core were re-measured alongside it so the speed table stays like-for-like; the single-threaded
tail is carried over from the earlier runs.

**2026-09-10 — corrected the cores column.** The speed table listed text2vec and textmineR as
using 12 cores. Both are single threaded and always were; the measurements were right and the
label was wrong.

**2026-08-28 — corrected an unoptimized tidylda build.** The first published version of these
results measured a `-O0` build of tidylda and reported it roughly 5× slower than it is.
`~/tidylda/src/` held stale `.o` files from a `devtools`/`pkgbuild` debug build, and
`install.packages()` on a source *directory* relinks such objects instead of recompiling them.
CRAN builds from a tarball, which strips them, so **released tidylda was never affected** —
only this benchmark was. All tidylda runs were redone with a verified `-O2` build, and the
build check described above was added so it cannot recur. Because the two builds are
bit-identical in output, only timings and memory changed.

**2026-08-28 — corrected tomotopy's hyperparameter optimizer.** tomotopy's `optim_interval`
defaults to 10, so it was re-estimating an asymmetric alpha every 10 iterations (measured
drift: 0.1 → ~0.3–0.5 over 100 iterations) while every other engine ran a fixed symmetric
prior. That broke the fairness rule in both directions — it cost tomotopy time nobody else
spent, and bought it fit quality nobody else was allowed. It is a settable attribute rather
than a constructor argument, which is how it was missed. All tomotopy runs were redone with
`optim_interval = 0`; it got faster and fit slightly worse (coherence 0.1780 → 0.1663, R²
0.590 → 0.578), exactly as expected. The other nine engines were then audited the same way and
are clean.
