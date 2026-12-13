# Runbook: Coastline Fashion (SHP06) freight platform

For whoever is on call. Project `cc-saikumar`, region `europe-west3`. Every alert email links here.

## Alert: "Air events are waiting too long"

**What it means:** the oldest unread event in the Pub/Sub subscription `air-events-dataflow` is older than **20 minutes**. Coastline's freshness target is **30 minutes**, so there are about 10 minutes before the target breaks.

**Check, in this order:**
1. Open the **Freight platform** dashboard (Monitoring → Dashboards). Is the backlog ("Air events waiting to be read") growing, or flat?
2. Is the reader running? Run `gcloud dataflow jobs list --region europe-west3 --status=active`. Empty means nothing is reading the subscription: start the pipeline again (`sessions/07-dataflow`).
3. Is it running but behind? Check "Dataflow: how far behind the pipeline is" on the dashboard. If it keeps rising, the job has too few workers for the volume (see `docs/what-if.md`).

**Fix or escalate:** restart or scale the reader. If the backlog isn't falling within 10 minutes, tell Coastline that the ops view is behind, and by how much.

## Alert: budget email (50%, 90% or forecast 100%)

**What it means:** this month's real cost (before credits) has passed that share of the **€50 budget (≈ $60)**.

**Check, in this order:**
1. **Billing → Reports**, this month, grouped by **Service**, credits unticked. Which service is growing?
2. Find anything running by the hour. Every list should be empty when no workshop or demo is running:

```
gcloud container clusters list
gcloud compute instances list
gcloud dataflow jobs list --region europe-west3 --status=active
gcloud dataproc clusters list --region europe-west3
```

3. Stop what shouldn't be running (next section).

**It has happened:** in December the 50% email came from a GKE cluster left running after the workshops, about **€25 in 11 days**. Deleted on 11 Dec.

## Switch off (stop everything that bills by the hour)

```
# Dataflow: drain the streaming job
JOB=$(gcloud dataflow jobs list --region europe-west3 --status=active --format="value(id)")
gcloud dataflow jobs drain $JOB --region europe-west3

# Dataproc: delete any cluster left over (check the list first)
gcloud dataproc clusters list --region europe-west3

# GKE: delete the cluster itself
gcloud container clusters delete freight --zone europe-west3-a
```

**Lesson learned:** `terraform apply -var node_count=0` (the workshops' teardown) removes the nodes but **keeps the cluster**, and GKE charges a management fee for every hour a cluster exists. For a real switch-off, delete the cluster (`terraform destroy` in `sessions/04-docker-and-kubernetes-on-gke/starter`, or the command above).

**What can stay on:** Pub/Sub topics, BigQuery tables, Cloud Storage buckets, the alert, the dashboard and the budget. With no events, they cost cents a month.

## Deploy from scratch

Each part is Terraform in its session folder. In each one, copy `terraform.tfvars.example` to `terraform.tfvars`, fill in your own `project_id` (never commit it), then run `terraform init` and `terraform apply`.

Order: `sessions/01` (project basics), `02` (storage and BigQuery), `06` (Pub/Sub), `10` (alert, dashboard, budget). The workshop parts (`04` GKE, `07` Dataflow, `08` Dataproc) are only for running the workshops, not part of my design for Coastline.

## Region lost (v2 design, a proposal)

See ADR 003: rebuild in `europe-west4` with the same Terraform and a different `region`, and reload tables from the dual-region archive. At most 15 minutes of data lost, about 4 hours to come back.
