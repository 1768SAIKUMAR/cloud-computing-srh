# Cost estimate

Launch customer: Coastline Fashion, SHP06 (budget €25 per month; my billing account is in euros)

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

- **Over budget by about €275 a month: roughly 12 times SHP06's €25.**
- **The most expensive part is the always-on cluster and streaming job** (GKE, its nodes and Dataflow: about €280 of the €300). They cost money every hour, even when no events arrive. SHP06 only needs data within 30 minutes, so it does not need a stream processed second by second.
- **What I'd change first:** drop Kafka on GKE and use Pub/Sub only (already in the platform, near free at this volume), and replace the always-on Dataflow job with a small job every 15 minutes (Cloud Run job or a scheduled BigQuery load). Data would be up to 15 minutes old instead of seconds, still inside SHP06's 30-minute target. SHP06 loses second-by-second updates, which it does not need.
