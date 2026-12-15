# ADR 005: API from snapshots, benchmark only on lanes with enough shippers

## Status
Accepted

Date: 2026-12-12

## Context
Larger shippers want to pull their own shipment status and carrier reliability through an authenticated API, and one shipper's heavy use must not slow the others. Every shipper should see its carriers against the average of all shippers on the same lanes, refreshed daily, without learning anything about another shipper.

BigQuery bills at least 10 MB for every query. If each API call ran a query, 25 shippers polling every 5 minutes (about 216,000 calls a month) would be about 2 TB of queries a month, more than the rest of the platform.

## Options considered
1. **API queries BigQuery directly:** always current, but cost per call, and slow (a second or more per query).
2. **API reads snapshots:** an hourly job writes one small JSON file per shipper to Cloud Storage; a Cloud Run service behind API Gateway returns it. API Gateway checks the shipper's key and enforces a quota per key.
3. **A database for serving (Firestore or Cloud SQL):** fast lookups, but another store to keep in sync and pay for; Cloud SQL runs all the time.

For the benchmark:
1. **Show every lane:** on a lane with two shippers, each could work out the other's figures.
2. **Show a lane only with at least 5 shippers and no shipper above 40% of its shipments**, otherwise "not enough shippers on this lane yet".

## Decision
We chose **snapshots (option 2)** for the API, because hourly data meets every freshness target, the cost per call is almost nothing, and the quota per key stops one shipper from slowing the others. Cloud Run scales to zero when nobody calls.

We chose **the threshold (option 2)** for the benchmark. A daily scheduled query writes `benchmark_lane_carrier` with no `shipper_id` column at all, so it can't leak one shipper's rows, and it only includes current shippers.

## Consequences
- **Cost:** about €1 a month for the API at 25 shippers, even without free tiers (API Gateway is about $3 per million calls, and Cloud Run scales to zero); the benchmark is one daily query over a few GB.
- **Freshness:** API data up to 1 hour old; benchmark up to 1 day old, as the brief allows.
- **Complexity:** one service, one gateway config, one key per shipper (created by the onboarding module).
- **What gets harder:** a shipper wanting live (seconds-old) data through the API would need option 1 or 3. Lanes with few shippers, such as new rail lanes, show no benchmark until enough shippers use them.
