# Session 7: speed layer on Dataflow

Launch customer: SHP06 Coastline Fashion (focus: cost, budget $25/month, freshness target 30 minutes, air lanes PVG → FRA, SIN → LHR, ICN → FRA).

## What the pipeline does

The same Beam pipeline runs locally on a file, and on Dataflow against live sources. Box by box:

1. **Read**: ocean events come from Kafka on GKE, over the VPC listener on port 9094. Air events come from the Pub/Sub subscription `air-events-dataflow`.
2. **Archive**: the raw messages are written unchanged to `gs://cc-saikumar-raw/events/` every 5 minutes, so we can replay them later.
3. **Parse**: each message is turned into JSON. Broken JSON, missing required fields and unknown event types are dropped instead of crashing the job.
4. **Dedupe**: Pub/Sub delivers at least once, so the same event can arrive twice with different message IDs. We dedupe on `event_id`, not `shipment_id`, because one shipment has many events.
5. **Event time**: each event is stamped with its own `event_time`, not the time it arrived. Late events still land in the right window.
6. **Write**: every event goes to `freight.live_events` in BigQuery, and departures are counted per port in 5-minute windows into `freight.departures_by_port`. The view `freight.live_status` shows each shipment's latest status.

## Freshness

SHP06's target is 30 minutes (1,800 seconds). With the job running, `seconds_behind` was **138 seconds** after about 230 rows, well inside the target. The `DELAYED` view already showed SHP06 shipments, for example `LIVE-SHP06-003449`.

I cancelled the job instead of draining it, so the first 5-minute window never closed. As a result `departures_by_port` and the GCS archive stayed empty. Draining takes 10 to 15 minutes but flushes open windows, so I would drain next time.

## One thing I'd change for SHP06

I would not keep a streaming Dataflow job running all the time. SHP06 cares most about cost, and an always-on worker would probably use most of the $25 a month by itself. We are about 13 times faster than the target needs. SHP06's ocean and air events can both go through Pub/Sub (my v1 design), so I would drop the Kafka source for this customer and run a short batch job every 15 minutes over the Pub/Sub data. That still meets the 30-minute freshness target, and the worker only runs a few minutes each time. The trade-off is that the dashboard is up to 15 minutes old instead of about 2 minutes, which is still inside SHP06's 30-minute freshness target.
