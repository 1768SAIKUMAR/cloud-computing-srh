# ADR 006: Hourly aggregates for self-service dashboards, 3 years in cheaper storage

## Status
Accepted

Date: 2026-12-12

## Context
Coastline Fashion (SHP06) wants its 40 merchandisers to answer their own questions with **self-service dashboards on spend and reliability, refreshed hourly**, and **three years of events and spend** for trends across seasons, all without raising the budget ($30 per shipper per month on average). Most of the history will hardly ever be read. Every refresh costs something, so we decide how much each one may cost.

## Options considered
1. **Dashboards query the raw tables directly:** always current, but 40 people clicking through filters each run queries over three years of data, with no limit on cost.
2. **BI Engine (in-memory acceleration):** fast and current, but billed per GB of reserved memory every hour, around €30 a month for 1 GB on its own.
3. **Hourly aggregate tables plus Looker Studio:** a scheduled query every hour rebuilds small tables (spend and on-time share per lane, carrier and day, per shipper) from only the new partitions. Looker Studio (free) reads only these, with a 1-hour cache.

For history:
1. **Keep everything in BigQuery active storage:** simple, but full price for data nobody reads.
2. **Let storage get cheaper as it ages:** BigQuery partitions not changed for 90 days are billed as long-term storage (half price) automatically; the raw archive moves to Coldline after 90 days and Archive after one year; both are deleted after three years.

## Decision
We chose **aggregates with Looker Studio** and **storage that gets cheaper as it ages**.

Each hourly refresh is limited to **100 MB with `maximum_bytes_billed`**, so one refresh costs at most about €0.0006. 24 refreshes a day for 30 days come to under 72 GB a month, and a refresh that would read more fails and raises an alert instead of costing money. Because of the cache, cost depends on the number of refreshes, not the number of merchandisers.

## Consequences
- **Cost:** under €1 a month for Coastline's refreshes and history: three years of its data is a few GB, mostly in long-term or Archive storage.
- **Freshness:** dashboards up to 1 hour old, as Coastline asked. The ops view still has events within seconds in the live table, which keeps the 30-minute target for anyone who needs it.
- **Complexity:** one scheduled query to maintain, and lifecycle rules in Terraform.
- **What gets harder:** merchandisers can only slice by the dimensions in the aggregates (lane, carrier, day, mode). A new question needs a new column through a pull request. Reading data from Archive storage is slow and costs per GB, so old raw files are for rebuilds, not for dashboards.
