# Instance selection

**The production run uses `c7a.48xlarge`** — 192 physical Genoa cores at
3.7 GHz, SMT disabled, 384 GiB, 12 DDR5 channels, 2.978 USD/h spot in
us-west-2d.

Decided 2026-08-20 on a measurement. The reasoning it replaced is kept below,
because it was wrong in an instructive way.

## The measurement

A full resolution run at `dx = 19.2`, 192 ranks and 8 refinement levels needs
**136 GiB across the node** — 125.273 GByte of it accounted for by Carpet.
That is 35% of this instance's memory. See
[Measured Numbers](Measured-Numbers#memory).

## What the earlier reasoning got wrong

The plan had been `m7a.48xlarge` (768 GiB), at 26% more per physical core, on
the grounds that:

> the reference run reports 438.5 GB across its 12 nodes, and 384 GiB is not
> a comfortable ceiling against that

**438.5 GB is not a floor for what 192 ranks need.** It is a scheduler's high
water mark, over a decomposition of 480 ranks spread across 12 nodes. Two
things inflate it relative to a single node at 192 ranks:

1. **Ghost zones are duplicated per chunk.** Ghost thickness is a fixed number
   of cells per chunk face, so the finer the decomposition the larger the
   fraction of duplicated data. Carpet reports this directly: grid function
   points run to **+95% over owned at 192 ranks, +68% at 32**. At 480 ranks
   the figure is higher again.
2. **A batch scheduler reports allocation, not working set** — page cache,
   MPI buffers, and whatever else the node held.

The error was treating a number measured under one decomposition as a
property of the problem. Memory per rank is not the same quantity as memory
for the problem, and the difference is exactly the ghost zone overhead the
rank count controls.

## What it costs

Measured 2026-08-21: **4.16 sec/iter**, so t = 2000 M is 33,333 iterations
and **38.5 hours**.

| | t = 2000 M, measured | truncated at 1500 M |
| --- | --- | --- |
| c7a.48xlarge at 2.978 USD/h | **115 USD, 38.5 h** | 86 USD, 28.9 h |
| m7a.48xlarge at 3.747 USD/h | 144 USD, 38.5 h | 108 USD, 28.9 h |

Against a 300 USD budget, the choice between the two types is worth 29 USD at
the measured length, against 59 at the old pessimistic 76 hours — the
projection this replaces read 38–76 hours and 113–226 USD, from the reference
run's ≈14,600 core-hours divided over 192 cores with a guessed factor of
1.5–2× for Genoa. It measures **2.07×**.

The condition travels with the number: the probe covered t = 0–63 M, pure
inspiral, so 38.5 hours is close to a floor. See
[Measured Numbers](Measured-Numbers#evolution-throughput).

## What would move the decision back

`m7a.48xlarge` (768 GiB) remains the documented fallback, and
`r7a.48xlarge` (1536 GiB) behind it. The trigger would be the working set
growing past the remaining 2.8x headroom — plausibly at merger, when the
refinement structure tracks two objects becoming one.

The 2026-08-21 throughput probe reproduced the memory figure on c7a.48xlarge
itself — Carpet 125.273 GByte, 137 of 369 GiB across the node — so the
decision no longer rests on a measurement taken on a different instance type.

That is worth watching rather than pre-paying for: the refinement box radii
are fixed in M by `CarpetRegrid2`, so the total cell count does not change
much as the objects move. The node heartbeat reports memory every five
minutes, so growth is visible while a run is in progress.

## Types that were ruled out

**`c7i.48xlarge`** — its hourly price is within 3% of c7a's, which is the
trap. Its 192 vCPUs are 96 physical Sapphire Rapids cores plus
hyperthreading, against 192 real cores, and it has 8 memory channels against
12. Per physical core-hour it costs **2.06x** c7a, for an evolution that is
bandwidth-bound.

**`c7a.24xlarge`** — 192 GiB does not hold a full resolution run, and it
costs 31% more per physical core than the 48xlarge.

## Region and zone

**us-west-2, zone us-west-2d**, fixed. ECR images and S3 objects are
region-bound, so moving means re-pushing the image and re-uploading every
result.

Zone names are shuffled per AWS account; `us-west-2d` here maps to zone ID
`usw2-az4`. Re-run `make region-scout` to get the mapping and current
placement scores for another account.

A spot interruption on 2026-08-20 reclaimed a `c7a.2xlarge` in us-west-2d for
lack of capacity, in a zone with a placement score of 9. Scores describe a
pool, and the pool for a 2xlarge is not the pool for a 48xlarge — but it is a
reminder that a high score is not a guarantee.
