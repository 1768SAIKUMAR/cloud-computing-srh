# ADR 003: Regional serverless services, data protected in two regions

## Status
Accepted

Date: 2026-12-12

## Context
Contracts now promise that the ops view is available **99.5% of every month** (under 4 hours of downtime). Losing one zone must not take the platform down, and losing a whole region may lose at most **one hour of data**. Budget: $30 per shipper per month on average ($750 in total).

During the course, Kafka ran on a single-zone GKE cluster in `europe-west3-a`. It was 70% of my bill (€34.22 of €48.88) and would be about €175 a month on its own if it ran all month (cluster fee, node and disks) (`docs/cost-estimate.md`). My v1 design already replaced it with Pub/Sub.

## Options considered
1. **Make the cluster regional:** a regional GKE cluster with nodes in three zones, plus Kafka replicated across them. Survives a zone, but about three times the node cost, still one region, and more to run.
2. **Regional serverless only:** Pub/Sub (global), BigQuery, Cloud Storage and Cloud Run are already spread across zones by Google, so a zone loss is covered without doing anything. No protection against a region loss.
3. **Option 2, plus the raw archive in a dual-region bucket with turbo replication, and a runbook to rebuild in `europe-west4`.**
4. **Everything active in two regions:** BigQuery cross-region replication (needs the Enterprise Plus edition), two copies of every job. Hours of downtime avoided, costing many times more than the rest of the platform.

## Decision
We chose **Option 3**. A zone loss is handled by the services themselves. For a region loss, the raw archive is written to a dual-region bucket (Frankfurt and Netherlands) with **turbo replication, which copies new objects within 15 minutes**, so at most 15 minutes of data is lost, inside the one-hour limit. Pub/Sub keeps unread messages for 7 days and is not tied to one region.

To come back, Terraform deploys the same platform to `europe-west4` (the code is the same with a different `region` variable), and the tables are reloaded from the archive. We estimate **about 4 hours**, to be checked with a drill once a quarter.

## Consequences
- **Cost:** dual-region storage and turbo writes cost a few cents a month at our volume (a few GB); no second copy of the compute.
- **Freshness:** unchanged in normal running. During a region loss, dashboards are down until the rebuild finishes.
- **Complexity:** one runbook (`docs/runbook.md`, "Region lost") and a quarterly rebuild drill in the dev project.
- **What gets harder:** about 4 hours to recover from a region loss would use up the whole month's 99.5% allowance. We tell the company this: a region loss is treated as a disaster outside the promise, or the company pays for option 4.
