# Cost estimate

Launch customer: Coastline Fashion, SHP06 (budget **$60 per month**, raised from $25 on 12 Dec 2026; redesign: **$30 per shipper, $750 for all 25**)

My billing account is in euros. At roughly €1 ≈ $1.15, $60 is about €52 and $30 is about €26. The gaps below are so large that the exchange rate doesn't change any conclusion.

## At a glance: against the new budgets

| Version | Cost per month | Budget | Fits? |
|---|---|---|---|
| **Workshop platform**, running 24/7 (Kafka on GKE + Dataflow) | about €300 (≈ $345) | $60 | **No**, about 6 times over |
| **v1, my design for Coastline** (Pub/Sub + BigQuery + Cloud Storage, nothing always on) | about €5 (≈ $6) | $60 | **Yes** |
| **v2, redesign for 25 shippers**, per shipper | about €0.90 (≈ $1) | $30 | **Yes** |
| **v2, redesign for 25 shippers**, all 25 | about €22 (≈ $25) | $750 | **Yes** |

My design already fitted the old $25 budget, so the raise changes nothing in it. The workshop version doesn't fit even at $60, which is why my design drops Kafka and the always-on Dataflow job (ADR 007).

## What you've spent so far

From **Billing → Reports**: project `cc-saikumar`, 16 Nov to 12 Dec 2026, grouped by **Service**. The figures are the **Usage cost** column: the real cost before the free-trial credits paid it.

| Service | Spent so far | What it was |
|---|---|---|
| Compute Engine | €10.20 | VMs and the GKE cluster's node |
| Kubernetes Engine | €34.22 | The GKE cluster `freight` (Kafka and the live pipeline) |
| Dataflow | €0.13 | The streaming job, run only in workshops |
| Dataproc | €0.00 | Not billed |
| BigQuery | €0.01 | Loading and querying the freight tables |
| Cloud Storage | €0.00 | Batch files (within the free tier) |
| Pub/Sub | €0.00 | Live events (within the free tier) |
| App Engine | €0.00 | Not used |
| Networking | €3.59 | Load balancer and traffic for the cluster |
| Cloud Monitoring | €0.73 | Alert, dashboard and metrics |
| **Total** | **€48.88** | Charged on 7 days, 18 to 24 Nov |

Kubernetes Engine is 70% of everything spent; with Compute Engine it is 91%. The cluster was left running after the workshop and only deleted on 11 Dec.

## What it would cost for a month in production

Method: the bill shows charges on 7 days, so I scaled each service from 7 days to a 30-day month running every hour (730 hours). Dataflow only ran for short periods, so its line is an estimate for one small streaming worker running all month.

| Part of your platform | What runs | Per month |
|---|---|---|
| Kafka on GKE | 1-node cluster (e2-standard-4), always on | €149 |
| Cluster nodes and VMs | Compute Engine behind the cluster | €44 |
| Networking | Load balancer and traffic | €16 |
| Live pipeline | Dataflow streaming job, 1 worker, always on (estimate) | €90 |
| Monitoring | Alert, dashboard, metrics | €3 |
| Storage, Pub/Sub, BigQuery | Batch files, events, warehouse tables | €1 |
| **Total** | | **about €300** |

## Against the budget

- **Over budget even after the raise: about €300 (≈ $345) against $60, roughly 6 times SHP06's budget.**
- **The most expensive part is the always-on cluster and streaming job** (GKE, its nodes and Dataflow: about €280 of the €300). They cost money every hour, even when no events arrive. SHP06 only needs data within 30 minutes, so it does not need a stream processed second by second.
- **What I'd change first:** drop Kafka on GKE and use Pub/Sub only (already in the platform, near free at this volume), and replace the always-on Dataflow job with a small job every 15 minutes (Cloud Run job or a scheduled BigQuery load). Data would be up to 15 minutes old instead of seconds, still inside SHP06's 30-minute target. SHP06 loses second-by-second updates, which it does not need.

## Cost at 25 shippers (the redesign)

The redesign (`docs/architecture/v2.md`) keeps v1's serverless design: no Kafka, no GKE, no always-on Dataflow, the parts that made the table above €300 a month. Data at four times today's volume is still only a few GB a month in total. Prices are list prices for `europe-west3`, rounded up, **without counting any free tiers**.

| Part | Shared or per shipper | Per month, all 25 | Per shipper |
|---|---|---|---|
| Pub/Sub (events in, two subscriptions) | Shared | €1 | €0.04 |
| BigQuery queries: hourly aggregates, daily benchmark, daily split, dashboards (about 1.5 TB) | Per shipper | €11 | €0.44 |
| BigQuery storage, up to 3 years, mostly long-term | Per shipper | €1 | €0.04 |
| Cloud Storage: landing bucket + dual-region archive with turbo replication | Per shipper | €1 | €0.04 |
| API: Cloud Run + API Gateway + hourly snapshots | Shared | €1 | €0.04 |
| Monitoring and logging | Shared | €3 | €0.12 |
| Dev project (same parts, almost no data) | Shared | €3 | €0.12 |
| Terraform state bucket, Scheduler, Secret Manager | Shared | €1 | €0.04 |
| **Total** | | **about €22** | **about €0.90** |

- **Against the budget:** about €0.90 (≈ $1) per shipper against $30, so about 3% of the budget; about €22 (≈ $25) for all 25 against $750. It already fitted before the budgets were raised. The budget alert moves to $750 for all 25 shippers.
- **The 26th shipper adds about €0.50 a month:** its own queries, storage and archive. The shared parts don't grow.
- **Biggest line:** BigQuery queries. They are capped (100 MB per dashboard refresh, ADR 006) and the API reads snapshots instead of querying (ADR 005), so heavy use can't push the bill up on its own.
- **If the bill came in 30% over:** first lower the dashboard refresh from hourly to every 2 hours (half the refresh queries), then turn off turbo replication, which keeps the data in two regions but with a longer replication delay.
- **What I'd add with the higher budget: nothing yet.** None of Coastline's targets needs an always-on Dataflow job or a cluster, so I don't add them back. If a shipper later asks for faster dashboards (BI Engine) or faster recovery from a region loss, the room is there, and I'd write a new ADR for it.
