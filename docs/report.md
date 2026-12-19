# Project report: a freight platform for Coastline Fashion (SHP06)

Sai Kumar Chintala · Cloud Computing and Data Architectures · SRH University Hamburg · winter 2026
Repo: github.com/1768SAIKUMAR/cloud-computing-srh · Google Cloud project `cc-saikumar`, region `europe-west3`

## 1. Architecture and why

Coastline Fashion ships most of its stock by sea and flies only the pieces that are selling fast. Its margins are thin, so its focus is **cost**. Its targets: the ops view at most **30 minutes** behind reality, **60%** of shipments on time on every ocean lane and **90%** on every air lane, and a budget of **$60 a month** (raised from $25 on 12 December).

The data comes in two shapes: **shipment events all day** (ocean and air carriers) and **rate, schedule and booking files once a day** (about 2 MB a month). That is why I chose a **Lambda architecture with a thin, serverless speed layer** (ADR 001, `docs/architecture/architecture.md`):

- **Speed layer:** events go into **Pub/Sub**; a BigQuery subscription writes each one into a **live table** within seconds; the ops view reads it and refreshes every 15 minutes.
- **Batch layer:** files land in **Cloud Storage** and `bq load` puts them into **curated BigQuery tables**, which feed the spend and lane-reliability reports.
- **Serving:** both layers meet in BigQuery, so one SQL dialect answers every question.

v1 as built (grey dashed boxes were in the reference platform and are removed for Coastline):

```mermaid
flowchart LR
  subgraph speed["Speed layer · LIVE (≤ 30 min)"]
    ev["Shipment events<br/>ocean + air carriers<br/>LIVE"] --> ps["Pub/Sub<br/>one topic, ocean + air<br/>LIVE"]
    ps --> live["BigQuery live tables<br/>via Pub/Sub BigQuery subscription<br/>LIVE"]
    live --> ops["Ops view<br/>where is it now? refresh every 15 min<br/>LIVE"]
    kafka["✗ Kafka on GKE: removed<br/>always-on cluster, over budget"]:::cut
  end
  subgraph batch["Batch layer · BATCH (daily)"]
    files["Rate + schedule files<br/>daily from carriers<br/>BATCH"] --> gcs["Cloud Storage raw zone<br/>BATCH"]
    gcs --> load["bq load, scheduled daily<br/>BATCH"]
    load --> cur["BigQuery curated tables<br/>BATCH"]
    cur --> exec["Exec view<br/>spend per lane<br/>BATCH"]
    cur --> rel["NEW: lane reliability report<br/>on-time % vs 60/90% target<br/>flags SGSIN→BEANR<br/>BATCH"]
    dp["✗ Dataproc (Spark): removed<br/>data too small, bq load is enough"]:::cut
  end
  live -. "same BigQuery = serving layer" .- cur
  classDef cut fill:#eee,stroke:#999,stroke-dasharray: 5 5,color:#999
```

The idea behind every choice is to **pay only when something happens**. Nothing in the design runs every hour: no cluster, no always-on job. Everything is deployed with Terraform, so the same code builds the platform in any project.

## 2. Service choices and trade-offs

| Choice | Rejected | Why, for Coastline |
|---|---|---|
| **Pub/Sub** for events (ADR 007) | Kafka on GKE; a managed Kafka service | Kafka needs brokers running every hour. In my workshops the Kafka cluster was **91% of my bill**. Pub/Sub is billed per message and survives a zone loss. I give up long replay (Pub/Sub keeps 7 days); older history is rebuilt from the raw archive in Cloud Storage. |
| **BigQuery subscription** into a live table (ADR 001) | An always-on Dataflow streaming job | Dataflow gave me seconds-level freshness (138 s behind in session 7), but Coastline needs 30 minutes, not seconds, and a streaming worker costs money every hour. |
| **`bq load`** for daily files (ADR 001) | Spark on Dataproc | About 2 MB of files a month. Spark gave the same answer in session 8, but needs a cluster to start, run and pay for. |
| **BigQuery** as the serving layer | Databricks lakehouse | The lakehouse gave the same gold table and adds time travel and ML on the same data (session 9). For Coastline it's "not now": BigQuery's own time travel (7 days) covers a bad load, and a second platform adds cost. |
| **Deduplication on `event_id`** | Trusting the message system | Pub/Sub delivers at least once. In session 6, 401 messages held only 380 distinct events: 21 duplicates, each with its own message ID. |

The tradeoff I accept throughout: **less power than I could have, for a much smaller bill**. If Coastline ever needed seconds-level freshness, or replay of months of events through the same code, Dataflow or Kafka would come back, with a new ADR.

## 3. What I tried, what failed, what I changed

In the workshops I built the reference platform piece by piece: the event generator on **GKE** (session 4), **Kafka** with Strimzi (session 5), air events through **Pub/Sub** and App Engine (session 6), a **Dataflow** speed layer (session 7), **Spark on Dataproc** against a Kafka replay (session 8) and a **Databricks** lakehouse (session 9). Three real problems shaped my design.

**Problem 1: paying for a cluster nobody was using.**
- *What I saw:* my budget alert emailed me at **50%** in December, after the workshops that used the cluster were over.
- *How I found the cause:* Billing → Reports, grouped by service. Kubernetes Engine was **€34.22 of my €48.88**, about 16 days of GKE's cluster fee of $0.10 an hour. The cluster `freight` was still there: scaling it to zero nodes had stopped the node, not the cluster, and the fee is charged for as long as the cluster exists.
- *What I changed:* I deleted the cluster on 11 December, added the check to my runbook (`docs/runbook.md`), and took Kafka on GKE out of Coastline's design (ADR 007).

**Problem 2: two counts that should have matched.**
- *What I saw:* in session 8, the Spark batch job read **117,358** archived messages, but the Kafka replay wrote **368,109** rows.
- *How I found the cause:* I had **cancelled** my session 7 Dataflow job instead of draining it, so its last 5-minute window never closed and the archive in Cloud Storage stayed incomplete.
- *What I changed:* I drain jobs instead of cancelling them, and I compare row counts after every load and replay. My migration plan uses the same check before any cut-over.

**Problem 3: a wrong fact in an AI draft.**
- *What I saw:* checking my repo on 13 December, I found that `docs/dataflow.md` said Coastline "only ships by air".
- *How I found the cause:* it came from a draft I wrote with Claude in session 7, and I had not checked it against the brief. Coastline ships by ocean and air (`project/shippers.md`).
- *What I changed:* I corrected it, and I now check every fact about Coastline against `shippers.md` and every number against my own output (`project/prompts/`).

**What worked as taught:** Kubernetes replaced a deleted pod within about a second; Kafka kept working when a broker was deleted, because every partition had three copies; and on-time share per carrier on 26 November was the same in Spark, the Dataflow replay and Databricks. But Spark took **2 minutes 11 seconds** and the replay **1 hour 46 minutes**: the logic was never the problem, the cost of running it was.

What I changed in the design: I **removed Kafka, GKE, always-on Dataflow and Dataproc** from Coastline's platform, and kept the cheapest path that still meets 30 minutes.

## 4. Meeting the targets: freshness, reliability, budget

| Target | What I measured | How I measured it | Result |
|---|---|---|---|
| **Freshness:** ops view at most 30 min behind | Events reach the live table within seconds; the ops view refreshes every 15 min. The worst lag on my dashboard was about **16 min** (the Dataflow replay, 11 December). | Cloud Monitoring dashboard "Freight platform"; alert at **20 min** on the age of the oldest unread event | **Met** |
| **Reliability:** 60% on time per ocean lane, 90% per air lane | Air lanes **96–100%**; three ocean lanes **73–77%**; **SGSIN → BEANR 50%** | My reliability query on October 2026 data, 133 shipments (`docs/metrics.md`) | **6 of 7 lanes** |
| **Budget:** $60 a month | v1 about **€5 (≈ $6)** a month | Billing → Reports (real bill below) and list prices (`docs/cost-estimate.md`) | **Met** |

**The miss: SGSIN → BEANR (Singapore → Antwerp), by 10 points: 50% against 60%**, with about two days' average delay. The late shipments come from carriers **ATL** (3 of 3 late) and **ORS** (2 of 3); KST and BLC were on time. ATL is Coastline's cheapest carrier on Asia–North Europe, but the least reliable overall (35% of 48 sailings on time). This is the carriers' miss, not the platform's. **What I'd change:** show on-time share per carrier in the lane reliability report, so Coastline can move bookings on this lane from ATL to KST or BLC, and judge the cheaper rate against the late deliveries.

**Budget, in more detail** (`docs/cost-estimate.md`):

| Version | Cost per month | Budget | Fits? |
|---|---|---|---|
| Workshop platform, running 24/7 (Kafka on GKE + Dataflow) | about €280 | $60 | No, over 5 times over |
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

v2, the proposal (**NEW** and **CHANGED** boxes; the rest is kept from v1):

```mermaid
flowchart LR
  subgraph ingest["Ingest · all shippers"]
    ev["Shipment events<br/>ocean + air carriers"] --> ps["Pub/Sub<br/>one topic, global"]
    files["Rate, schedule, booking files<br/>daily"] --> land
  end

  subgraph store["Store · europe-west3"]
    ps --> live["BigQuery live tables<br/>CHANGED: shipper_id, clustered,<br/>row-level access per shipper"]
    ps --> land["NEW: landing bucket<br/>mixed events, deleted after 30 days"]
    land --> split["NEW: daily split job<br/>scheduled query + export"]
    split --> arch["CHANGED: raw archive per shipper<br/>shipper=SHP06/… · dual-region + turbo<br/>Coldline 90 d · Archive 1 y · delete 3 y"]
    land --> load["bq load, daily"] --> cur["BigQuery curated tables<br/>CHANGED: shipper_id, 3 years"]
  end

  subgraph serve["Serve"]
    live --> agg["NEW: hourly aggregates<br/>per shipper, ≤ 100 MB per refresh"]
    cur --> agg
    agg --> dash["CHANGED: Looker Studio dashboards<br/>ops + spend + reliability, 1-hour cache<br/>40 Coastline merchandisers"]
    cur --> bench["NEW: daily benchmark<br/>no shipper_id · lane shown only<br/>with ≥ 5 shippers, none > 40%"]
    bench --> dash
    agg --> snap["NEW: hourly JSON snapshot<br/>per shipper in Cloud Storage"]
    snap --> api["NEW: Cloud Run API<br/>behind API Gateway<br/>1 key + quota per shipper"]
  end

  subgraph run["Run · underneath"]
    tf["CHANGED: Terraform, state in GCS<br/>PR → plan, merge → apply<br/>dev and prod projects"]
    mon["Monitoring alerts + runbook<br/>budget $750 total"]
    dr["NEW: rebuild in europe-west4<br/>from the dual-region archive<br/>≤ 15 min data lost, ~4 h back"]
  end
  arch -. "region lost" .-> dr
```

**Now, later, push back, not doing** (`docs/redesign/impact.md`). *Now:* tenancy, zone-proof services, dev/prod with CI, the benchmark and Coastline's dashboards and history. *Later:* the API, because only the larger shippers asked and the dashboards come first. *Push back:* a hot second region for BigQuery, which would cost more than the rest of the platform together; I'd tell the company a region loss sits outside the 99.5% promise. *Not doing:* Kafka, always-on Dataflow, and **AI**: nothing in the brief needs a model, and a model on every event costs money per call and can be wrong.

**Cost:** about **€22 a month for all 25 shippers, roughly $1 per shipper** against $30, priced at list price without free tiers. The 26th shipper adds about €0.50.

**Migration** (`docs/redesign/migration-plan.md`) runs in five phases while the old platform keeps running. Tables are rebuilt from the raw archive and checked by row counts and by running the same reliability query on old and new. **The riskiest step** is moving live events to the new table: both subscriptions run side by side for a week, daily counts must match, and rollback is deleting the new subscription. Running both costs under €5.

**The three biggest risks:** the cut-over losing or doubling events (above); a shipper seeing another's data (CI fails if a table has no access policy, and a test user for another shipper must see zero Coastline rows); and cost running away (budget alerts, the 100 MB cap and the runbook, already tested by a real forgotten cluster).

**After the board.** Shyam asked what happens if the number of shippers keeps growing beyond 25, and which part of v2 I would focus on. The core holds: Pub/Sub and BigQuery scale without servers, and each extra shipper adds about €0.50 a month, so 100 shippers would cost roughly €60 a month. The part I'd watch first is **tenancy**: every shipper needs its own row-access policy on every table, one wrong policy shows a shipper another's data, and BigQuery allows at most 400 row-access policies per table. After that come **query cost**, already the biggest line, and **the team's time** for onboarding and support. I added this to `docs/architecture/v2.md` ("If shippers keep growing").
