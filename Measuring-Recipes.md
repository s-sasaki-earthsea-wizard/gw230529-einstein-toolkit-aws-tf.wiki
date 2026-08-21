# Measuring recipes

How to take the numbers on [Measured Numbers](Measured-Numbers) again. They
stop being true the moment the resolution, the rank count or the instance
type changes, so re-measuring has to be cheap enough that nobody is tempted
to extrapolate instead.

## The rule every probe follows

**A probe must end by itself.** The production parameter file evolves to
t = 2000 M; a probe that used it would depend on somebody remembering to stop
an instance costing 3.74 USD/h. Derive a parameter file that terminates at a
fixed iteration instead, and the self-termination guard the rest of the
design already leans on covers the probe too.

```
Cactus::terminate   = "iteration"
Cactus::cctk_itlast = <small>
```

The simulation repository's `scripts/make_smoke_par.sh` produces these.

---

## Memory probe

**Answers:** does this resolution and rank count fit on this instance?
**Costs:** about 12 minutes and 0.75 USD on m7a.48xlarge.
**Could cost less:** the answer appears about 3.5 minutes after launch. Stop
there and it is nearer 0.3 USD.

Carpet prints its grid structure statistics **before the initial data import
begins**, and the block ends with the whole answer:

```
INFO (Carpet): GF: vars: 428, pts: 4597M active, 6787M owned (+48%), 13215M total (+95%)
INFO (Carpet): GA: vars: 1398, pts: 1814M active, 1814M total (+0%)
INFO (Carpet): Total required memory: 125.273 GByte (for GAs and currently active GFs)
```

### Recipe

1. Derive a parameter file at the target resolution that stops almost
   immediately and writes no initial data checkpoint:

   ```
   scripts/make_smoke_par.sh 19.2 4 8 no
   ```

   `checkpoint_id=no` matters — otherwise Cactus writes a full checkpoint
   right after the import, which at full resolution is 85.7 GB.

2. Upload it beside the production inputs and point `parfile` at it.

3. Use the memory probe profile in
   [`stacks/compute/terraform.tfvars.example`](https://github.com/s-sasaki-earthsea-wizard/gw230529-einstein-toolkit-aws-tf/blob/main/stacks/compute/terraform.tfvars.example):
   a small root volume, because nothing is checkpointed, and
   `sync_interval_minutes = 1`, because the answer is wanted while the
   instance is still billing.

4. Read the line out of the bootstrap log the sidecar pushes to
   `s3://<data-bucket>/<run_name>/logs/bootstrap.log`, or out of
   `.../output/<run_name>/run/cactus-stdout.log`.

5. `make stop`.

### Two numbers, not one

Carpet's figure covers grid arrays and active grid functions. The node total
from the heartbeat (`s3://<data-bucket>/<run_name>/heartbeat/latest.json`,
or `make heartbeat`) was 19 GiB higher at np=192 — MPI buffers, HDF5, OS.
Record both; the second is what the instance must hold.

### Note on the caveat

`checkpoint_on_terminate = "yes"` is set in the gallery parameter file and
survives into derived ones, so a probe that runs to its `cctk_itlast` **will
write one full checkpoint** on the way out. That is a useful accident if the
volume can hold it — it is how the 85.7 GB figure was obtained — and a
nuisance otherwise. Size the root volume accordingly: a full resolution
checkpoint took a 100 GB volume to 96%.

---

## Throughput probe

**Answers:** sec/iter at full resolution, and therefore the whole cost model.
**Run 2026-08-21: 4.16 sec/iter.** See
[Measured Numbers](Measured-Numbers#evolution-throughput).

Repeat it when something changes that could move the rate — a different
instance type, a different rank count, a rebuilt image — or to find out what
the merger costs once a production run is near t = 713 M.

### Recipe

```bash
make upload-probe PROBE_MINUTES=90
# then in stacks/compute/terraform.tfvars:
#   run_mode            = "simulation"
#   instance_type       = "c7a.48xlarge"
#   run_name            = "phase5-throughput-dx19p2"
#   parfile             = "bhns_gw230529_probe.par"
#   mpi_procs           = 192
#   root_volume_size_gb = 500
make run
make throughput          # read it, live or afterwards
```

Roughly 105 minutes of instance time, about 7 USD all in.

### Why it is built the way it is

**The parfile ends the run, nothing else does.** `make upload-probe` writes
`Cactus::terminate = "runtime"` and `Cactus::max_runtime = 90` into a copy of
the production parfile. That cap is the only thing bounding what a probe
bills: `auto_shutdown` fires when the run *exits*, and a full resolution run
does not exit for days. A probe launched against the production parfile is a
machine at 3 USD/h waiting to be noticed.

**Ninety minutes, not sixty.** Carpet averages its own reading over ten wall
clock minutes, the start of a run is dominated by things that happen once, and
the hourly checkpoint has to fall *inside* the window — the 76 seconds it
stops every rank belong in the budget as much as the evolution does.

**Nothing is switched off to make it look faster.** Checkpointing stays at the
production cadence. A probe that disabled it would measure a run nobody is
going to make.

**Do not sample a short window.** The mistake has been made twice: the
simulation repository read 30 sec/iter off iterations 32–36 of a run whose
settled rate was 43, and the 2026-08-20 memory probe stopped at iteration 4,
where Carpet reported 29.37 M/h against the 54.06 M/h a settled run gives.
That is a factor of 1.8 in the budget. `scripts/read_throughput.sh` refuses to
project from a window shorter than two Carpet averaging windows, and says
**NOT SETTLED** loudly when it does.

### Reading the answer

`make throughput` fetches the current run's log from the bucket and reports
both readings — Carpet's `physical_time_per_hour` and the wall clock between
stamped lines — plus the difference between them, which is the tax paid
outside the evolution loop. It also lists individual stalls, which is how the
checkpoint write and the 2D output get priced separately.

It works on any log, including ones from before the line stamping, because
Carpet's own figure needs no timestamps:

```bash
scripts/read_throughput.sh s3://<bucket>/<run>/output/<run>/run/cactus-stdout.log
scripts/read_throughput.sh --target-time 1500 --usd-per-hour 3.05 run.log
```

### What to compare against

The reference run managed **3.30 sec/iter at dt = 0.06 M with 480 ranks**
across 12 nodes. Equal per-core speed at 192 ranks would be 8.25 sec/iter.
Measured 4.16 puts a Genoa core at 2.07× the reference cluster's, just past
the optimistic end of the 1.5–2× that was assumed.

---

## Checkpoint size

Read it off the bucket after any run that wrote one:

```
aws s3 ls s3://<data-bucket>/<run_name>/checkpoints/ --recursive --summarize
```

Expect one file per rank in the slot the `CURRENT` marker names. A count that
is not exactly the rank count means the set is torn — the sidecar refuses to
push those, so seeing one in a slot would itself be a finding.

To carry a size to another resolution or rank count, scale by Carpet's
**`total` grid function points**, not by cell counts. See
[Measured Numbers](Measured-Numbers#checkpoint-size) for the two ways to get
this wrong.

---

## Image size in the registry

```
aws ecr describe-images --repository-name <repo> \
  --query 'imageDetails[].{tags:imageTags,bytes:imageSizeInBytes}'
```

The tagged entry is the OCI image index and reports the same size as its
amd64 child; the 1 KB entry is the buildkit attestation manifest. The figure
is the compressed size, which is what registry storage is billed on and what
a pull transfers — not what `docker images` shows as disk usage.

---

## Bootstrap timings

Everything before Cactus starts — the ECR pull, the two initial data path
rewrites, the handover of the run directories to the container's user — is
recorded in `/var/log/gw230529-bootstrap.log` on the node, which the sidecar
pushes to `s3://<data-bucket>/<run_name>/logs/bootstrap.log` on the sync
timer.

**Do not rely on the EC2 console output for this.** `GetConsoleOutput`
returns a 64 KB tail, and a run had already scrolled its entire bootstrap out
of that window by the time the initial data import finished — which is
precisely the window a failed bootstrap would need to be readable in.
