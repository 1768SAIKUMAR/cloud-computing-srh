# Project report: a freight platform for Coastline Fashion (SHP06)

Sai Kumar Chintala · Cloud Computing and Data Architectures · SRH University Hamburg · winter 2026
Repo: github.com/1768SAIKUMAR/cloud-computing-srh · Google Cloud project `cc-saikumar`, region `europe-west3`

## 1. Architecture and why

Coastline Fashion ships most of its stock by sea and flies only the pieces that are selling fast. Its margins are thin, so its focus is **cost**. Its targets: the ops view at most **30 minutes** behind reality, **60%** of shipments on time on every ocean lane and **90%** on every air lane, and a budget of **$60 a month** (raised from $25 on 12 December).

The data comes in two shapes: **shipment events all day** (ocean and air carriers) and **rate, schedule and booking files once a day** (about 2 MB a month). That is why I chose a **Lambda architecture with a thin, serverless speed layer** (ADR 001, `docs/architecture/architecture.md`):

- **Speed layer:** events go into **Pub/Sub**; a BigQuery subscription writes each one into a **live table** within seconds; the ops view reads it and refreshes every 15 minutes.
- **Batch layer:** files land in **Cloud Storage** and `bq load` puts them into **curated BigQuery tables**, which feed the spend and lane-reliability reports.
- **Serving:** both layers meet in BigQuery, so one SQL dialect answers every question.

The idea behind every choice is to **pay only when something happens**. Nothing in the design runs every hour: no cluster, no always-on job. Everything is deployed with Terraform, so the same code builds the platform in any project.

## 2. Service choices and tradeoffs

| Choice | Rejected | Why, for Coastline |
|---|---|---|
| **Pub/Sub** for events (ADR 007) | Kafka on GKE; a managed Kafka service | Kafka needs brokers running every hour. In my workshops the Kafka cluster was **91% of my bill**. Pub/Sub is billed per message and survives a zone loss. I give up long replay (Pub/Sub keeps 7 days); older history is rebuilt from the raw archive in Cloud Storage. |
| **BigQuery subscription** into a live table | An always-on Dataflow streaming job | Dataflow gave me seconds-level freshness (138 s behind in session 7), but Coastline needs 30 minutes, not seconds, and a streaming worker costs money every hour. |
| **`bq load`** for daily files | Spark on Dataproc | About 2 MB of files a month. Spark gave the same answer in session 8, but needs a cluster to start, run and pay for. |
| **BigQuery** as the serving layer | Databricks lakehouse | The lakehouse gave the same gold table and adds time travel and ML on the same data (session 9). For Coastline it's "not now": BigQuery's own time travel (7 days) covers a bad load, and a second platform adds cost. |
| **Deduplication on `event_id`** | Trusting the message system | Pub/Sub delivers at least once. In session 6, 401 messages held only 380 distinct events: 21 duplicates, each with its own message ID. |

The tradeoff I accept throughout: **less power than I could have, for a much smaller bill**. If Coastline ever needed seconds-level freshness, or replay of months of events through the same code, Dataflow or Kafka would come back, with a new ADR.

## 3. What I tried, what failed, what I changed

In the workshops I built the reference platform piece by piece: the event generator on **GKE** (session 4), **Kafka** with Strimzi (session 5), air events through **Pub/Sub** and App Engine (session 6), a **Dataflow** speed layer (session 7), **Spark on Dataproc** against a Kafka replay (session 8) and a **Databricks** lakehouse (session 9).

What I learned, and what I changed because of it:

- **Kubernetes heals itself.** When I deleted a generator pod, the Deployment started a new one within about a second, because the desired state (the replica count) no longer matched the actual state.
- **Kafka survives a broker loss.** With broker 1 deleted, partition 0 moved its leader to broker 2 and the producer kept working, because every partition had three copies.
- **I cancelled a Dataflow job instead of draining it**, so the first 5-minute window never closed and the GCS archive stayed incomplete. That is why my batch run in session 8 saw 117,358 messages while the Kafka replay saw 368,109 rows. Lesson: drain, don't cancel.
- **Same question, three engines, same answer.** On-time share per carrier on 26 November matched between Spark batch, Dataflow replay and the Databricks gold table. But Spark took **2 minutes 11 seconds** for a few cents, while the replay took **1 hour 46 minutes**. The logic was never the problem; the cost of running it was.
- **The biggest failure was cost, not code.** My budget alert emailed me at **50%** in December. Billing → Reports showed the cause: the GKE cluster `freight` was still running after the workshops. Scaling a cluster to zero nodes still leaves the cluster, which is billed by the hour. I deleted it on 11 December and wrote it into the runbook.

What I changed in the design: I **removed Kafka, GKE, always-on Dataflow and Dataproc** from Coastline's platform, and kept the cheapest path that still meets 30 minutes.

## 4. Meeting the targets: freshness, reliability, budget

**Freshness (target 30 minutes): met.** Events reach the BigQuery live table within seconds, and the ops view refreshes every 15 minutes. A Cloud Monitoring alert emails me when the oldest unread event is older than **20 minutes**, 10 minutes before the target breaks. My monitoring dashboard showed the Dataflow replay on 11 December running up to about 16 minutes behind: still inside 30 minutes, and below the alert.

**Reliability (60% ocean, 90% air): 6 of 7 lanes met** (`docs/metrics.md`, October 2026 data, 133 shipments). All three air lanes are at 96–100%. Three ocean lanes are at 73–77%. **SGSIN → BEANR (Singapore → Antwerp) misses: 50% against 60%**, with about two days' average delay. The late shipments come from carriers **ATL** (3 of 3 late) and **ORS** (2 of 3); KST and BLC were on time. This is the carriers' miss, not the platform's: the platform's job is to make it visible, so Coastline can move bookings on that lane away from its cheapest, least reliable carrier.

**Budget ($60 a month): met** (`docs/cost-estimate.md`).

| Version | Cost per month | Budget | Fits? |
|---|---|---|---|
| Workshop platform, running 24/7 (Kafka on GKE + Dataflow) | about €300 | $60 | No, about 6 times over |
| **My design (v1)** | **about €5** | $60 | **Yes** |

My real bill from 16 November to 12 December was **€48.88** before credits, almost all of it the GKE cluster. A budget alert at €50 (≈ $60, my account bills in euros) sends emails at 50%, 90% and a forecast of 100%, and it already caught one real problem.

## 5. The redesign

The evolution brief takes the platform from one shipper to **25**: each shipper sees only its own data and can be deleted within 30 days, the ops view must be up 99.5% of each month, a team of five joins, larger shippers want an API, and every shipper wants a market benchmark. Coastline adds two asks: **self-service dashboards for 40 merchandisers, refreshed hourly**, and **three years of history**, at the same budget. The redesign budget is **$30 per shipper on average, $750 a month in total** (half the launch budget).

**My proposal keeps v1's serverless core** and adds tenancy, safety and process (`docs/architecture/v2.md`, ADRs 002–006):

- **Tenancy (ADR 002):** shared tables with a `shipper_id` column, clustered by it, with a row-level access policy per shipper. Raw events land in a bucket that deletes them after 30 days; a daily job splits them into one archive folder per shipper, so deleting a shipper is one folder plus one `DELETE`. I rejected a project or a dataset per shipper: 25 copies of everything, and the benchmark needs all data in one place.
- **Staying up (ADR 003):** regional serverless services survive a zone loss on their own. The raw archive is dual-region with turbo replication, so a region loss loses at most 15 minutes of data; rebuilding in `europe-west4` takes about 4 hours.
- **A bigger team (ADR 004):** separate dev and prod projects, Terraform state in a versioned bucket, every change through a pull request with `plan` and `apply` in CI, and a runbook for every alert.
- **API and benchmark (ADR 005):** a Cloud Run service behind API Gateway reads hourly per-shipper snapshots, not BigQuery, with a quota per key. The benchmark shows a lane only when at least 5 shippers use it and no shipper has more than 40% of its shipments.
- **Coastline's asks (ADR 006):** hourly aggregate tables feed Looker Studio with a 1-hour cache; each refresh is capped at 100 MB. History gets cheaper as it ages (BigQuery long-term storage after 90 days, Coldline then Archive for raw files).

**Now, later, push back, not doing** (`docs/redesign/impact.md`). *Now:* tenancy, zone-proof services, dev/prod with CI, the benchmark and Coastline's dashboards and history. *Later:* the API, because only the larger shippers asked and the dashboards come first. *Push back:* a hot second region for BigQuery, which would cost more than the rest of the platform together; I'd tell the company a region loss sits outside the 99.5% promise. *Not doing:* Kafka, always-on Dataflow, and **AI**: nothing in the brief needs a model, and a model on every event costs money per call and can be wrong.

**Cost:** about **€22 a month for all 25 shippers, roughly $1 per shipper** against $30, priced at list price without free tiers. The 26th shipper adds about €0.50.

**Migration** (`docs/redesign/migration-plan.md`) runs in five phases while the old platform keeps running. Tables are rebuilt from the raw archive and checked by row counts and by running the same reliability query on old and new. **The riskiest step** is moving live events to the new table: both subscriptions run side by side for a week, daily counts must match, and rollback is deleting the new subscription. Running both costs under €5.

**The three biggest risks:** the cut-over losing or doubling events (above); a shipper seeing another's data (CI fails if a table has no access policy, and a test user for another shipper must see zero Coastline rows); and cost running away (budget alerts, the 100 MB cap and the runbook, already tested by a real forgotten cluster).

[after the board: the questions I was asked, the feedback I got, and what I changed or would change because of it]
