# What-if questions: 10 times the volume, and 30% over budget

Launch customer: Coastline Fashion (SHP06). Budget $60 per month, freshness 30 minutes, reliability 60% ocean / 90% air.

## 1. Coastline's volume goes up 10 times

Today my raw archive holds **117,358 events (38 MB)**. Ten times that is about **1.2 million events, under 400 MB**: still small for these services.

### On the platform as built in the workshops
- **What runs out first:** the single always-on pieces. Kafka ran on **one GKE node** (e2-standard-4) with **3 partitions**, and the Dataflow job was limited to **1 worker**. At 10 times the events, the consumer falls behind and the backlog grows.
- **How I'd see it:** the age of the oldest unread event climbs on my dashboard, and the alert fires at **20 minutes**, 10 minutes before the 30-minute target breaks.
- **What I'd change:** more Dataflow workers and more Kafka partitions and nodes, so cost grows with every extra node and worker running every hour.

### On my design (v1 and v2: Pub/Sub, BigQuery, Cloud Storage)
- **Nothing breaks:** Pub/Sub and the BigQuery subscription scale on their own, with no partitions or workers to add.
- **What runs out first:** the **100 MB cap per dashboard refresh** (ADR 006). If a refresh reads whole tables, ten times the data pushes it over the cap; it fails and raises an alert instead of costing money.
- **What I'd change:** make every refresh read only the new partitions (incremental), and raise the cap if needed.
- **Cost:** roughly 10 times more messages and query bytes, still a few euros a month, well inside $60.

## 2. This month's bill comes in 30% over budget

The budget is $60, so 30% over is about **$78**.

**It has already happened in a smaller way.** In December my budget alert emailed me at **50%**: a GKE cluster left running after the workshop had cost about **€25 in 11 days**. I found it in **Billing → Reports** (grouped by service) and deleted it the same day.

### What I cut first, in order
1. **Anything that runs every hour without being needed.** On the platform as built, that's the cluster and any streaming Dataflow job, about 90% of my bill. My design has none, so this is checked first, every time.
2. **Dashboard refresh from hourly to every 2 hours.** That halves the refresh queries. **Coastline loses:** dashboards up to 2 hours old instead of 1. The ops view still has events within seconds, so the 30-minute freshness target holds.
3. **Turbo replication on the archive** (v2 only). Data stays in two regions, but a region loss could lose more than 15 minutes of events.

### What I would not cut
- **The live path** (Pub/Sub into the BigQuery live table): it's what keeps the 30-minute target, and it costs cents.
- **The budget alert and freshness alert:** they cost almost nothing, and they're how I hear about the problem in the first place.
