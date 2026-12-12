# Migration plan

From today's platform to the redesign, without losing data. Launch customer: Coastline Fashion (SHP06).

Today: Pub/Sub, BigQuery live and curated tables, a raw bucket in `europe-west3`, Terraform run by hand from my Cloud Shell, one project. Kafka on GKE was deleted on 11 Dec 2026.

## Phases

| Phase | What changes | What keeps running meanwhile | How you know it worked | How you'd undo it |
|---|---|---|---|---|
| 1. Foundations (week 1) | Terraform state moved to a versioned GCS bucket (`terraform init -migrate-state`); `dev` project created; GitHub Actions `plan` on PR, `apply` on merge; runbook | The whole platform, unchanged; nothing in the data path moves | `terraform plan` in the pipeline shows **no changes** against prod; the same Terraform deploys a working copy to dev | State bucket is versioned: restore the previous version; keep the old local state file until phase 1 is signed off |
| 2. Tenancy (weeks 2–3) | New tables with `shipper_id`, clustered, with row-level access policies, filled by a backfill from the raw archive (all current data is SHP06); new landing bucket and per-shipper dual-region archive; dashboards switched to the new tables | Old tables and the old raw bucket stay, read-only, and the Pub/Sub subscription keeps writing to the old live table | Row counts match old vs new (for example 117,358 events, 14,136 rates, 1,140 bookings, 1,261 schedules); on-time share per carrier per day is identical; a test user for SHP99 sees **zero** SHP06 rows | Point the dashboards back at the old tables; the old data was never touched |
| 3. Cut-over of live events (week 3) | A second Pub/Sub BigQuery subscription writes to the new live table; after one week of matching counts, the old subscription is deleted | Both subscriptions, side by side, for one week | Daily count of events in old vs new live table differs by 0; freshness alert stays quiet | Delete the new subscription; the old one still has every event |
| 4. Serve (weeks 4–5) | Hourly aggregates and Looker Studio dashboards for Coastline; daily benchmark; API on Cloud Run behind API Gateway | Old dashboards stay available until Coastline's merchandisers sign off | Aggregates match the curated tables; each refresh stays under 100 MB; benchmark hides lanes with fewer than 5 shippers | Switch merchandisers back to the old views; delete the new jobs |
| 5. Clean-up and onboarding (week 6) | Old tables and old bucket deleted after 30 days; second shipper onboarded through the Terraform module; first region-rebuild drill in dev | Everything new | Onboarding PR merged and working within a day; drill restores dev in `europe-west4` from the archive in under 4 hours | Old data kept for 30 days after phase 3, so it can be restored until then |

## The data

- **What moves, and how:** tables are **rebuilt from the raw archive**, not copied: bookings, rates and schedules from the daily files, events from the archived JSON. Live events don't need to move: Pub/Sub keeps unread messages for 7 days, and both subscriptions run side by side during phase 3.
- **How you check nothing was lost:** row counts and totals compared between old and new for every table (events, rates, bookings, schedules), plus the same reliability query (`docs/reliability.sql`) on both, which must give the same on-time share per carrier per day.
- **What you delete, and when:** the old tables and old raw bucket, 30 days after phase 3 signs off. A departing shipper: `offboard_shipper.sh` deletes its archive prefix and its rows the same day; the landing bucket deletes its mixed files on its own within 30 days, so everything is gone within the 30-day limit.

## The riskiest step

**Phase 3, switching live events.** If the new subscription silently drops events, dashboards look fine but are incomplete. That's why both subscriptions run for a full week with daily count comparisons before the old one goes; rollback is deleting the new subscription.

## Cost while you migrate

Running old and new side by side doubles only storage and the live-table writes, for about four weeks (phases 2–4). At our volume that is a few GB of BigQuery storage and well under €5 in total. Nothing compute-heavy runs twice, because there is no cluster or always-on job to duplicate.
