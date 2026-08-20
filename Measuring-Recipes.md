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
**Status: not yet run.** This is the open task.

### Prerequisite

The Cactus log carries **no per-line timestamps**, which is why the dx=28
figure on [Measured Numbers](Measured-Numbers#evolution-throughput) is a range
rather than a value. Before running this, arrange for elapsed time to appear
per iteration — through Carpet's timer output, or by timestamping in the
bootstrap log.

### Recipe

1. A full resolution parameter file with `cctk_itlast` set so the run lasts
   **at least an hour** after the import. A short sample is worse than no
   sample: the simulation repository once read 30 sec/iter from iterations
   32–36 where the settled figure was 43, and the first iterations of any run
   are dominated by start-up analysis — AHFinderDirect's first horizon search,
   Multipole, and the 2D output at iteration 0.
2. `c7a.48xlarge`, np=192, the production instance.
3. Discard the first several minutes of iterations before fitting a rate.
4. About 3 USD.

### What to compare against

The reference run managed **3.30 sec/iter at dt = 0.06 M with 480 ranks**
across 12 nodes. Same per-core speed at 192 ranks would be 8.25 sec/iter;
faster cores should beat that; a bandwidth-bound evolution on one node might
not scale the way rank count alone suggests. That spread is the whole
uncertainty in the 38–76 hour band.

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
