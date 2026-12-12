# ADR 002: Shared tables with shipper_id and row-level access

## Status
Accepted

Date: 2026-12-12

## Context
The platform goes from one shipper (Coastline Fashion, SHP06) to 25, with about four times today's events. Each shipper may only ever see its own data, any shipper can ask to be deleted within 30 days, and adding the 25th shipper must be routine. Budget: $30 per shipper per month on average (half of Coastline's $60 launch budget), so $750 in total, with shared parts split 25 ways.

Today everything sits in one BigQuery dataset and one raw bucket, and the raw archive has never been changed or deleted. The data is small: about 38 MB for 117,358 events in my archive, so a few GB a year even at four times the volume.

## Options considered
1. **One Google Cloud project per shipper:** the strongest separation, but 25 copies of everything to deploy, monitor and pay for, and the benchmark would have to read across 25 projects.
2. **One BigQuery dataset per shipper:** clear separation and easy deletion (drop the dataset), but 25 copies of every table and scheduled query, and every schema change runs 25 times.
3. **Shared tables with a `shipper_id` column:** one copy of each table, partitioned by date and clustered by `shipper_id`, with a **row-level access policy** per shipper, so a shipper's group only ever sees its own rows. The raw archive gets one prefix per shipper.

## Decision
We chose **Option 3**, because the data is tiny and shared tables keep one pipeline, one schema and one set of queries for all 25 shippers. Row-level security is enforced by BigQuery itself, so a mistake in a dashboard can't show another shipper's rows. The benchmark needs data from all shippers in one place anyway.

For deletion, raw events land in a **landing bucket that deletes files after 30 days**. A daily job splits them into the archive under `shipper=<id>/date=<day>/`. To delete a shipper, `offboard_shipper.sh` removes its prefix and runs `DELETE … WHERE shipper_id = '<id>'` on each table. Onboarding is one Terraform module call (`module "shipper" { id = "SHP26" }`) that creates the access policy, the group and the API key, in about 15 minutes through a pull request.

## Consequences
- **Cost:** no extra copies. Clustering by `shipper_id` means a query for one shipper reads mainly that shipper's blocks, so query cost grows with each shipper's own data. Deletion is a small DML query, a few cents.
- **Freshness:** unchanged; events still arrive within seconds and the dashboards refresh hourly.
- **Complexity:** every new table needs `shipper_id` and an access policy; a test in CI checks that no table is missing one.
- **What gets harder:** separation depends on getting the policies right, not on separate projects. A shipper that demands its own project (for example for audits) would need option 1 for that one shipper.
