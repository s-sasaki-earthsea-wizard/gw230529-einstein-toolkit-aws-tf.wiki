# Measured numbers

Every figure here names the run that produced it. Conditions travel with the
number: a memory figure without `dx` and a rank count means nothing.

All cloud measurements are from **us-west-2d**, AMD Genoa at 3.7 GHz, SMT
disabled, 12 DDR5 channels. "Local" means the workstation the simulation
repository's Phase 1–2 ran on.

---

## Memory

The single most important measurement of the project: does a 192 rank full
resolution run fit on one node?

| dx | ranks | levels | Carpet `Total required memory` | Node total (`free`) | Instance | Date |
| --- | --- | --- | --- | --- | --- | --- |
| 28 | 32 | 8 | 42.347 GByte | 43–47 GiB | m7a.8xlarge (128 GiB) | 2026-08-20 |
| **19.2** | **192** | **8** | **125.273 GByte** | **134–136 GiB** | m7a.48xlarge (768 GiB) | 2026-08-20 |

**136 GiB is 35% of c7a.48xlarge's 384 GiB.** Single node holds; multi-node
MPI is not a requirement.

Carpet's figure covers grid arrays and currently active grid functions. The
node total is about 19 GiB higher at np=192 — MPI buffers for 192 ranks, HDF5,
and the OS. Both numbers are worth keeping: Carpet's appears **before the
initial data import starts** and is therefore the cheap one to obtain, while
the node total is what the instance has to actually hold.

### Grid function points, and why the rank count matters

| dx | ranks | active | owned | total |
| --- | --- | --- | --- | --- |
| 28 | 32 | 1,665M | 2,905M (+74%) | 4,889M (+68% over owned) |
| 19.2 | 192 | 4,597M | 6,787M (+48%) | 13,215M (+95% over owned) |

`total` over `owned` is the ghost zone and prolongation buffer overhead. It
grows as the decomposition gets finer, because ghost thickness is a fixed
number of cells per chunk face while the chunks shrink: **+68% at 32 ranks,
+95% at 192**.

This is what makes the reference run's memory figure misleading if quoted
without its rank count — see [Instance Selection](Instance-Selection).

---

## Checkpoint size

One HDF5 file per MPI rank.

| dx | ranks | Size | Files | Source |
| --- | --- | --- | --- | --- |
| 28 | 16 | 25 GB | — | simulation repo, Phase 2, local |
| 28 | 32 | 30.1 GB | 32 | 2026-08-20, cloud |
| **19.2** | **192** | **85.7 GB** (85,732,006,534 B) | **192** | 2026-08-20, cloud |

**Checkpoint size tracks Carpet's `total` grid function points**, so that
ratio is the way to carry a measurement to another resolution or rank count:

```
30.1 GB × (13,215M / 4,889M) = 81 GB      predicted
                               85.7 GB    measured      (5% low)
```

Two ways to get this wrong, both of which happened before the measurement
existed:

- **Scaling by resolution alone.** 25 GB at dx=28 was carried to 78 GB at
  dx=19.2 using cell counts only. It ignores that the production run also
  uses six times as many ranks. It happened to land within 10%, but by luck.
- **Scaling by resolution and then multiplying by a ghost factor.** This
  double-counts: `total` points already include the ghost zones. It predicted
  134 GB, which is 56% high.

At `checkpoint_generations_kept = 2` the measured size puts 171 GB on the
volume, against a 500 GB default.

---

## Initial data import (FUKA / Kadath)

Runs once per refinement level, and **the cost does not saturate** — the
finest level dominates.

| Level | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| dx=28, np=32 | 12.4 | 37.0 | 37.0 | 40.2 | 47.7 | 60.2 | 98.0 | **216.9** | **549 s** |
| dx=19.2, np=192 | 9.9 | 19.7 | 20.6 | 21.5 | 23.5 | 33.6 | 65.1 | **147.8** | **342 s** |

Seconds, from `INFO (KadathImporter): Filling took ... sec`.

At dx=28 the finest level alone is 39% of the total. Any estimate of the form
"drop refinement levels to make start-up cheaper" should be read against
this: dropping the finest level is most of the saving, and the finest level is
what resolves the neutron star.

For comparison, the same import took **24.9 minutes** at dx=28 and np=16 on
the local workstation. The import parallelises over MPI ranks, so both the
rank count and the core speed contribute; the two effects are not separable
from these three data points.

**This is why `IO::checkpoint_ID = "yes"` is mandatory for spot.** Without an
initial-data checkpoint, every interruption pays this again before evolution
can resume.

---

## Evolution throughput

**Not measured at full resolution.** This is the largest open number in the
project.

| dx | ranks | sec/iter | Confidence |
| --- | --- | --- | --- |
| 28 | 16 | 43 | measured (simulation repo, Phase 2) |
| 28 | 32 | 4.5–10 | **inferred, not measured** |
| 19.2 | 480 | 3.30 | reference run, dt = 0.06 M |
| **19.2** | **192** | **unknown** | — |

The dx=28 cloud figure is a range because the Cactus log carries no
per-line timestamps: the interval has to be bounded by S3 sync timestamps,
and the start of evolution — after the import and after the initial data
checkpoint is written — cannot be pinned down within it. All that can honestly
be said is "most of an order of magnitude faster than the local np=16 run".

A four-iteration probe cannot supply the number either: start-up analysis
(AHFinderDirect's first search, Multipole, 2D output at iteration 0) dominates
a sample that short. The simulation repository already learned this once —
an early sample at dx=28 read 30 sec/iter where the settled figure was 43.

Measuring it properly needs a run of **at least an hour** at full resolution,
and needs Cactus to emit elapsed time per iteration. See
[Measuring Recipes](Measuring-Recipes#throughput-probe).

---

## Container image and registry

| | Value | Date |
| --- | --- | --- |
| Compressed, as stored in ECR | **4,055,651,076 B = 4.06 GB** | 2026-08-20 |
| Unpacked on disk | 17 GB | 2026-08-20 |
| Push from workstation | 4 min 39 s (≈ 14.5 MB/s, ≈ 116 Mbit/s uplink) | 2026-08-20 |
| Registry storage | 0.41 USD/month at 0.10 USD/GB-month | — |

Earlier documents in both repositories said 5–8 GB and ~0.8 USD/month. Those
were estimates and they were high.

`docker push` from the containerd image store uploads an **OCI image index**:
the tag lands on the index while the amd64 manifest and the buildkit
attestation manifest stay untagged. A lifecycle rule expiring untagged images
does not break this — ECR refuses to expire an image referenced by a manifest
list until the list itself goes. The children are collected when a later push
takes the tag off the old index.

---

## Node bootstrap and S3 throughput

| Step | Duration | Conditions |
| --- | --- | --- |
| Instance launch → Cactus banner | **2 min 11 s** | m7a.8xlarge, includes `dnf update`, docker install and the 4.06 GB ECR pull |
| Cactus start → Carpet memory report | ≈ 1 min | before the import begins |

The ECR pull is fast and free of data transfer charges because image layers
come from S3 and the VPC has an S3 gateway endpoint.

### Checkpoint push to S3

| Payload | Duration | Rate |
| --- | --- | --- |
| 25 GB synthetic (`dd`) | 28 s | 893 MB/s |
| 30.1 GB real checkpoint | 42 s | 717 MB/s |
| **85.7 GB real checkpoint** | **142 s** | **604 MB/s** |

Real checkpoints push more slowly than synthetic ones — they are read back
from the gp3 volume rather than served out of page cache. At the production
size a push takes 142 s inside a 5 minute sync interval, a margin of 2.4x.

---

## Spot prices

us-west-2d, Linux/UNIX, measured 2026-08-20.

| Type | Physical cores | Memory | USD/h | USD per physical core-hour |
| --- | --- | --- | --- | --- |
| c7a.48xlarge | 192 | 384 GiB | 2.978 | **0.0155** |
| m7a.48xlarge | 192 | 768 GiB | 3.747 | 0.0195 |
| r7a.48xlarge | 192 | 1536 GiB | 4.220 | 0.0220 |
| m7a.8xlarge | 32 | 128 GiB | 0.771 | 0.0241 |
| c7a.8xlarge | 32 | 64 GiB | 0.581 | 0.0182 |
| c7a.2xlarge | 8 | 16 GiB | 0.147 | 0.0184 |

Spot prices move. Re-run `make region-scout` before committing to a number.

---

## What the probes cost

| Run | Instance | Duration | Cost |
| --- | --- | --- | --- |
| dx=28 smoke, 64 iterations | m7a.8xlarge | 23 min | ≈ 0.30 USD |
| Full resolution memory probe | m7a.48xlarge | 12 min | ≈ 0.75 USD |

Both self-terminated. See [Measuring Recipes](Measuring-Recipes).
