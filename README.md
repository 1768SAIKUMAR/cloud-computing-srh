# Freight platform for Coastline Fashion (SHP06)

My project for **Cloud Computing and Data Architectures**, SRH University Hamburg, winter 2026. Built on Google Cloud (project `cc-saikumar`, region `europe-west3`) by Sai Kumar Chintala.

The course material (sessions, setup guides, the event generator) is kept from the course repo: see [COURSE_OVERVIEW.md](COURSE_OVERVIEW.md). Everything about my own platform is in `docs/`.

## 1. The customer and the targets

Coastline Fashion ships most of its stock by sea and flies only the pieces that are selling fast. Margins are thin, so its focus is **cost**.

| Target | Value |
|---|---|
| Freshness | the ops view at most **30 minutes** behind reality |
| Reliability | **60%** on time on every ocean lane, **90%** on every air lane |
| Budget | **$60 per month** (raised from $25 on 12 Dec 2026) |
| Lanes | Ocean: CNSHA → ITGOA, SGSIN → BEANR, DEHAM → USNYC, GBFXT → CNSHA. Air: PVG → FRA, SIN → LHR, ICN → FRA |

## 2. The architecture at a glance

### v1: my design for Coastline
A **Lambda architecture with a thin, serverless speed layer** ([ADR 001](docs/adr/001-processing-pattern.md), [diagram](docs/architecture/architecture.md)):

- **Speed layer:** ocean and air shipment events → **Pub/Sub** → a BigQuery subscription writes them into a **live table** within seconds → the ops view refreshes every 15 minutes.
- **Batch layer:** daily rate, schedule and booking files → **Cloud Storage** → `bq load` → **curated BigQuery tables** → spend and lane-reliability reports.
- **Removed from the reference platform:** Kafka on GKE, always-on Dataflow and Dataproc. They are too expensive for a 30-minute target ([ADR 007](docs/adr/007-pubsub-not-kafka.md)).

### v2: my proposal for 25 shippers
The evolution brief asks for 25 shippers, cost per shipper, 99.5% uptime, a bigger team, an API and a market benchmark, and for Coastline hourly self-service dashboards and three years of history. My proposal keeps v1's serverless design and adds tenancy, safety and process ([diagram](docs/architecture/v2.md), [impact](docs/redesign/impact.md)):

| Change | ADR |
|---|---|
| Shared tables with `shipper_id` and row-level access; a per-shipper archive so one shipper can be deleted | [002](docs/adr/002-multi-tenancy.md) |
| Regional serverless services; the raw archive in two regions | [003](docs/adr/003-staying-up.md) |
| Dev and prod projects; every change through a pull request and a pipeline | [004](docs/adr/004-environments-and-pipeline.md) |
| An API that reads hourly snapshots; a benchmark shown only on lanes with 5 or more shippers | [005](docs/adr/005-api-and-benchmark.md) |
| Hourly dashboard aggregates capped at 100 MB per refresh; 3 years of history in cheaper storage | [006](docs/adr/006-coastline-dashboards-and-history.md) |

**Cost:** about **€22 a month for all 25 shippers, roughly $1 per shipper** against a budget of $30 per shipper ($750 in total), priced without free tiers or credits ([cost estimate](docs/cost-estimate.md)). Migration in five phases without losing data: [migration plan](docs/redesign/migration-plan.md).

## 3. Where to find everything

| What | Where |
|---|---|
| Architecture v1 and v2 | [docs/architecture/](docs/architecture/) |
| Decisions (ADRs 001–007) | [docs/adr/](docs/adr/) |
| Cost: spent so far, a production month, 25 shippers | [docs/cost-estimate.md](docs/cost-estimate.md) |
| Reliability per lane (SGSIN → BEANR misses its target) | [docs/metrics.md](docs/metrics.md) |
| What-if: 10 times the volume, 30% over budget | [docs/what-if.md](docs/what-if.md) |
| Runbook: alerts, switch off, deploy | [docs/runbook.md](docs/runbook.md) |
| Redesign: impact and migration plan | [docs/redesign/](docs/redesign/) |
| Workshop write-ups | [kubernetes](docs/kubernetes.md), [Kafka](docs/kafka.md), [Pub/Sub](docs/pubsub.md), [Dataflow](docs/dataflow.md), [Lambda vs Kappa](docs/lambda-vs-kappa.md), [lakehouse](docs/week-3.md) |
| Code | [docs/reliability.sql](docs/reliability.sql), [docs/transforms.py](docs/transforms.py), [Databricks notebook](docs/freight-lakehouse.ipynb) |
| Terraform | `sessions/*/starter/` (01, 02, 04, 06, 07, 08, 10) |
| Board slides (18 Dec) | [online](https://claude.ai/artifact/KKMBVqLueCeXUKE6Bct8BC) · [PowerPoint](docs/board-slides.pptx) |
| How I used AI | [project/prompts/](project/prompts/) |

## 4. What I learned from v1, and what v2 does about it

- **Always-on parts dominate the bill.** My real cost from 16 Nov to 12 Dec was **€48.88**, and **91%** of it was the Kafka cluster on GKE and its node. Running all month, the platform as built would cost about **€280**, over five times Coastline's budget. So v1 and v2 have nothing that runs every hour.
- **A switched-off cluster can still cost money.** Scaling GKE to zero nodes keeps the cluster, which is billed by the hour. My budget alert caught it at 50% (about €25 in 11 days), and I deleted it on 11 Dec.
- **Same answer, very different cost.** In session 8, Spark batch computed on-time share per carrier in about 2 minutes for a few cents; a Kafka replay through Dataflow gave the same numbers in 1 h 46 min ([Lambda vs Kappa](docs/lambda-vs-kappa.md)).
- **Reliability needs watching per lane.** 6 of 7 lanes meet the target, but SGSIN → BEANR is at 50% against 60%, mostly because of carriers ATL and ORS ([metrics](docs/metrics.md)).

## 5. Deploy and switch off

Terraform in each session folder deploys to any project through `project_id`. Copy `terraform.tfvars.example` to `terraform.tfvars` (never commit it), then `terraform init` and `terraform apply`. The order and the switch-off commands are in the [runbook](docs/runbook.md).

To check nothing billable is left running:
```
gcloud container clusters list
gcloud compute instances list
gcloud dataflow jobs list --region europe-west3 --status=active
gcloud dataproc clusters list --region europe-west3
```
Every list should be empty.

## 6. How I'd hear the platform has stopped being fresh

A Cloud Monitoring alert (Terraform in `sessions/10-production-readiness-and-project-lab/starter`) emails me when the oldest unread air event in the `air-events-dataflow` subscription is older than **20 minutes**. Coastline's freshness target is **30 minutes**, so the alert fires about 10 minutes before the target breaks. A budget of about **€50 a month (≈ $60)** emails me at 50% and 90% of spend, and when the forecast passes 100%. What to do when either fires is in the [runbook](docs/runbook.md).
