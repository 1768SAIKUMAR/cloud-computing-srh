# Impact of the evolution brief

Launch customer: Coastline Fashion (SHP06). Focus: cost. Launch budget **$60 per month** (raised from $25). For the redesign, the average per shipper across all 25 is **half of that: $30, so $750 a month for the whole platform**. My bill is in euros (€1 ≈ $1.15).

Starting point: my v1 design (`docs/architecture/architecture.md`, ADR 001), a thin serverless platform with Pub/Sub, BigQuery and Cloud Storage, and no Kafka, GKE, Dataproc or always-on Dataflow. Most of it survives. The brief mainly adds **tenancy, safety and process**, not more compute.

## Requirement by requirement

| Requirement | What it touches in today's platform | Keep, change, add or remove | Priority |
|---|---|---|---|
| 1. From one shipper to 25 | Pub/Sub topic, BigQuery live and curated tables, raw bucket, ops and exec views | **Change:** every table gets a `shipper_id` column, partitioned by date and clustered by `shipper_id`; row-level access policies per shipper (ADR 002). **Change:** raw archive moves to one prefix per shipper (`shipper=SHP06/…`), and a 30-day landing zone replaces the never-deleted archive. **Add:** `offboard_shipper.sh`, and an `onboard_shipper` Terraform module: onboarding the 25th shipper is one pull request, about 15 minutes, no redesign. | Now |
| 2. Cost per shipper | Billing, cost estimate | **Add:** labels `shipper` on per-shipper resources, and a monthly billing export to BigQuery to split shared cost 25 ways. **Change:** budget alert to $750 total. **The 26th shipper adds about €0.50 a month** (its own queries, storage and archive; the shared parts don't grow, see `docs/cost-estimate.md`). | Now |
| 3. Staying up | Single-zone GKE cluster (deleted), regional services | **Remove:** anything zonal (the GKE cluster is already gone). **Keep:** Pub/Sub, BigQuery and Cloud Storage, which are regional or global and survive a zone loss (the new API on Cloud Run is regional too). **Change:** raw archive to a dual-region bucket with turbo replication (≤ 15 min of data lost if a region goes). **Add:** a runbook to rebuild in `europe-west4` (ADR 003). | Now (zone), later (full second-region rebuild drill) |
| 4. A bigger team | Terraform state in my Cloud Shell, manual `terraform apply`, one project | **Add:** separate `dev` and `prod` projects; Terraform state in a versioned GCS bucket; GitHub Actions runs `plan` on every PR and `apply` on merge; branch protection; `docs/runbook.md` for every alert (ADR 004). **Remove:** manual changes in prod. | Now |
| 5. An API for shippers | Nothing today | **Add:** a small Cloud Run service behind API Gateway, one API key per shipper, a quota per key; it reads hourly per-shipper JSON snapshots in Cloud Storage, not BigQuery (ADR 005). | Later (migration phase 4: only the larger shippers asked, and the dashboards come first) |
| 6. A market benchmark | Curated tables, reliability SQL (`docs/reliability.sql`) | **Add:** a daily scheduled query writing `benchmark_lane_carrier` with no `shipper_id`; a lane is shown only with **at least 5 shippers and no shipper above 40% of its shipments** (ADR 005). | Now (it's what the investors pay for) |
| SHP06: self-service dashboards, hourly, same budget | Ops and exec views | **Change:** an hourly scheduled query builds small aggregate tables (spend and reliability per lane, carrier, day); Looker Studio dashboards read only those, with a 1-hour cache. **Each refresh is capped at 100 MB** (`maximum_bytes_billed`), about €0.0006 (ADR 006). | Now |
| SHP06: three years of history | Raw bucket, BigQuery tables | **Change:** keep events and spend for 3 years. BigQuery partitions older than 90 days become long-term storage automatically (half price); raw archive moves to Coldline after 90 days and Archive after 1 year; delete after 3 years (ADR 006). | Now |

Priority: **now** (in the redesign), **later** (planned, with a reason it can wait), or **push back** (I'd tell the company no, and why).

**Push back:** a full second-region copy of BigQuery (BigQuery's managed disaster recovery needs the Enterprise Plus edition, which would cost more than the rest of the platform together). Instead, a region loss loses at most 15 minutes of data (dual-region archive) but takes **about 4 hours** to rebuild from it. I'd tell the company that a region loss sits outside the 99.5% promise, or that keeping it inside costs a lot more.

**Not doing: AI.** Nothing in the brief asks for a model, and Coastline's focus is cost. A model on every event costs money per call and can give wrong answers that must be checked, so I leave it out. Later, free-text delay reasons from carriers could be classified with BigQuery's AI functions, costed like any other part and validated like any other input.

## Where the requirements pull against each other

- **Delete a shipper within 30 days vs a raw archive I never delete, and vs three years of history.** Decided: the raw landing zone keeps mixed events for only **30 days** (lifecycle rule), and a daily job splits them into the per-shipper archive. Deleting a shipper means deleting one prefix plus `DELETE … WHERE shipper_id = …` in BigQuery, all within 30 days. Three years of history applies only while a shipper is a customer.
- **The benchmark vs "no shipper may learn anything about another".** A lane with one or two shippers would give them away. Decided: show a lane only with at least 5 shippers and no single shipper above 40% of its shipments; otherwise the dashboard says "not enough shippers on this lane yet". A departing shipper drops out of the next daily refresh.
- **Hourly dashboards for 40 merchandisers vs the same budget ($30 per shipper).** Every click could run a query. Decided: dashboards read pre-built aggregate tables only, and Looker Studio caches for an hour, so cost depends on the number of refreshes, not on the number of people.
- **Staying up vs cost.** Two regions of everything would cost far more than the budget. Decided: survive a zone loss for free with regional services, and protect the data in two regions (cheap), but not the compute.

## What I assumed (questions I'd ask the company)

- "Four times today's events" covers all 25 shippers together, so the data stays a few GB a year.
- Shipments are tagged with a shipper through the bookings file (`shipper_id`), so every event can be matched to one shipper.
- Benchmark thresholds (5 shippers, 40%) are my choice; I'd check them with the company's lawyer.
- Coastline's merchandisers are fine with Looker Studio (free) and Google sign-in.
