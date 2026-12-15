# ADR 007: Pub/Sub, not Kafka, for shipment events

## Status
Accepted

Date: 2026-12-13

## Context
Launch customer: Coastline Fashion (SHP06), focus cost, budget **$60 per month** (raised from $25 on 12 Dec 2026), freshness target **30 minutes**. Coastline ships by ocean and air, and both send shipment events all day.

In the workshops I ran both: Kafka on GKE (Strimzi, one topic, 3 partitions, 369,127 messages in the log by session 8) for ocean events, and Pub/Sub for air events. My bill from 16 Nov to 12 Dec (usage cost, before credits) was **€48.88**, and the Kafka cluster was most of it: **Kubernetes Engine €34.22 plus Compute Engine €10.20, 91% of the total**. The cluster was a single node in one zone (`europe-west3-a`), and it kept costing money while nobody used it until I deleted it on 11 Dec.

## Options considered
1. **Kafka on GKE, as built in the workshops:** a durable log that can be replayed from any offset (session 8 replayed the whole log in 1 h 46 min). But it needs a cluster running every hour: about **€175 a month** (cluster fee €63, node ≈ €110, disks; `docs/cost-estimate.md`), about three times Coastline's whole budget, and one zone going down stops it.
2. **A managed Kafka service:** no Kubernetes to run, same replay, but still billed for brokers every hour whether events arrive or not.
3. **Pub/Sub for ocean and air events, one topic:** serverless and global, billed per message, nothing to run, and it survives a zone loss. A BigQuery subscription writes each event straight into the live table.

## Decision
We chose **Option 3: Pub/Sub**, because Coastline's focus is cost and its freshness target is 30 minutes, not seconds. Pub/Sub delivers within seconds anyway, costs cents a month at our volume, and needs nobody to keep a cluster alive. For replay we use Pub/Sub's 7-day retention with seek, and the raw archive in Cloud Storage for anything older.

## Consequences
- **Cost:** from about €175 a month for the cluster to cents a month for messages. This is the single biggest saving in my design.
- **Freshness:** events reach BigQuery within seconds, well inside 30 minutes.
- **Complexity:** no cluster, nodes, Strimzi or partitions to manage. We must deduplicate on `event_id` ourselves, and use ordering keys if a shipment's events must stay in order.
- **What gets harder:** replay is limited to 7 days in Pub/Sub; older history is rebuilt from the raw archive, not replayed from a log. If Coastline ever needed to replay months of events through the same code, Kafka (option 1 or 2) would come back, and this ADR would be replaced.
