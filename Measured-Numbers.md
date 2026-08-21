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
| **19.2** | **192** | **8** | **125.273 GByte** | **137 of 369 GiB** | **c7a.48xlarge (384 GiB)** | **2026-08-21** |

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

Repeated on c7a.48xlarge on 2026-08-21 at the same dx and rank count: **343.7
s**, within 0.5% of the m7a figure. The import is not sensitive to which Genoa
part runs it.

**This is why `IO::checkpoint_ID = "yes"` is mandatory for spot.** Without an
initial-data checkpoint, every interruption pays this again before evolution
can resume — and it is not only the import that gets paid again.

### Starting a run costs 18 minutes, not 6

Visible for the first time on 2026-08-21, once the run log carried per-line
timestamps. c7a.48xlarge, dx=19.2, np=192:

| Phase | Wall clock |
| --- | --- |
| Instance launch → Cactus start | 95 s |
| Cactus start → Carpet memory report | 62 s |
| FUKA/Kadath import, 8 levels | 344 s |
| **Iteration 0 analysis, first AHFinderDirect search, 1D/2D/0D output** | **458 s** |
| Initial data checkpoint, 85.7 GB | 86 s |
| **Instance launch → first evolution step** | **~20 min** |
| **Container start → first evolution step** | **~18 min** |

The 458 s between the end of the import and the first horizon search had never
been visible: without timestamps one INFO line simply follows another in the
log. It is larger than it looks against the import, and it is paid on every
cold start.

---

## Evolution throughput

| dx | ranks | sec/iter | Instance | Confidence |
| --- | --- | --- | --- | --- |
| 28 | 16 | 43 | local workstation | measured (simulation repo, Phase 2) |
| 28 | 32 | 5.61 | m7a.8xlarge | 64 iterations, not settled |
| 19.2 | 480 | 3.30 | reference cluster, 12 nodes | reference run, dt = 0.06 M |
| **19.2** | **192** | **4.16** | **c7a.48xlarge** | **828 iterations over 57 min, 2026-08-21** |

**4.16 sec/iter at dt = 0.06 M**, so t = 2000 M is 33,333 iterations:
**38.5 hours, 115 USD**.

### Two readings, and the difference between them

| | Value | What it is |
| --- | --- | --- |
| Median sample | **3.75 sec/iter** | the evolution loop alone |
| Window mean | **4.16 sec/iter** | every overhead the run actually paid |
| `Carpet::physical_time_per_hour`, median | 54.06 M/h (= 4.00 sec/iter) | Carpet's own trailing average |
| Carpet / wall clock | **0.961** | the two agree to 3.9% |

The mean is the one the budget uses. The gap between mean and median is the
tax paid outside the evolution loop, and both contributors were caught
individually:

| Event | Cadence | Cost |
| --- | --- | --- |
| Checkpoint, 85.7 GB | hourly (wall clock) | ~76 s, = 2.1% of wall clock |
| 2D HDF5 output | every 1024 iterations | ~31 s, = 0.28 h over a full run |

Carpet's own figure sits between the two because it averages over the last 10
wall clock minutes (`Carpet::timing_average_window_minutes`), so the reading
at the end of a run does not carry the termination checkpoint.

**`Carpet::physical_time_per_hour` was in the log all along** — it is the
second column of every CarpetIOBasic info line, because the gallery parfile
lists it in `IOBasic::outInfo_vars`. The dx=28 row above was previously
recorded as "4.5–10, inferred": it could have been a value from the start.

### Against the reference run

The reference managed 3.30 sec/iter at 480 ranks. Equal per-core speed at 192
ranks would be 8.25; measured 4.16 makes a Genoa core **2.07×** the reference
cluster's. The projection it replaces assumed 1.5–2×, so this lands just past
the optimistic end of a 38–76 hour band.

### The condition that travels with the number

The probe covered **t = 0–63 M, 3% of the run and pure inspiral**. The merger
is at t ≈ 713 M and is not in the sample. Grid point counts will not grow —
`CarpetRegrid2` radii are fixed in M and `num_levels` is pinned at 8 — but
con2prim iteration counts can. **Treat 38.5 hours as close to a floor**, and
re-read the rate off the live log during the production run
(`make throughput`).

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
| Instance launch → Cactus banner | **1 min 35 s** | c7a.48xlarge, same steps, 2026-08-21 |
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

### Checkpoint write to the volume

Separate from the push to S3, and the one that stops every rank.

| Payload | Duration | Rate | Source |
| --- | --- | --- | --- |
| 85.7 GB, initial data checkpoint | **86 s** | **997 MB/s** | 2026-08-21, timestamps either side of the write |
| 85.7 GB, hourly checkpoint | ~76 s | ~1130 MB/s | 2026-08-21, 91 s stall minus ~15 s of evolution |

997 MB/s is exactly the 1000 MB/s `root_volume_throughput` provisions, so the
write is bandwidth-bound. That confirms the design assumption of 78 s for
78 GB: it scaled with the file, as a bandwidth-bound write should.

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

c7a.48xlarge in us-west-2d read **2.959 USD/h** on 2026-08-21, 0.6% below the
figure above.

Spot prices move. Re-run `make region-scout` before committing to a number.

---

## What the probes cost

| Run | Instance | Duration | Cost |
| --- | --- | --- | --- |
| dx=28 smoke, 64 iterations | m7a.8xlarge | 23 min | ≈ 0.30 USD |
| Full resolution memory probe | m7a.48xlarge | 12 min | ≈ 0.75 USD |
| **Full resolution throughput probe** | **c7a.48xlarge** | **101 min** | **≈ 7.1 USD** |

The throughput probe breaks down as 4.99 USD of instance, 0.19 of gp3, and
about 1.9 of S3 for the 347 GB of checkpoints it leaves behind until the 7 day
lifecycle expires them. It settled a 226 USD question.

All three self-terminated. See [Measuring Recipes](Measuring-Recipes).
