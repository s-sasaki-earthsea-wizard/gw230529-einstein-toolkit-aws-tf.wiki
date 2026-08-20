# GW230529 on AWS — the measured record

This wiki records **what the hardware actually did**, with dates and with the
method that produced each number.

It is deliberately separate from the two repositories:

| Where | What it holds |
| --- | --- |
| [`docs/architecture.md`](https://github.com/s-sasaki-earthsea-wizard/gw230529-einstein-toolkit-aws-tf/blob/main/docs/architecture.md) | why the infrastructure is shaped the way it is |
| [simulation repository](https://github.com/s-sasaki-earthsea-wizard/gw230529-einstein-toolkit) | the physics, the container image, the parameter files |
| **this wiki** | the numbers, where they came from, and how to take them again |

The split exists because measurements age differently from design. A decision
stays valid until the reasoning changes; a measurement stops being true the
moment the resolution, the rank count or the instance type changes. Anything
here that is quoted in a repository should be quoted **with its conditions
attached** — dx, rank count, instance type, date.

## Pages

- **[Measured Numbers](Measured-Numbers)** — memory, checkpoint size, initial
  data import, sync throughput, image size, boot time. The reference table.
- **[Instance Selection](Instance-Selection)** — why the production run uses
  c7a.48xlarge, and what would move it.
- **[Measuring Recipes](Measuring-Recipes)** — how to take these numbers
  again, and what each probe costs.

## What is not settled

**Evolution throughput at full resolution has not been measured.** Everything
in the cost model still rests on extrapolating the reference run's
core-hours. See [Measured Numbers](Measured-Numbers#evolution-throughput).

## Reading a number from here

Every row names the run that produced it. If a row has no conditions or no
date, treat it as folklore and re-measure — the recipes are on this wiki
precisely so that re-measuring is cheap.
