# Session 8: one table, two ways (Lambda vs Kappa)

Same question both times: on-time share per ocean carrier per arrival day.
Same SQL both times: `docs/reliability.sql` (LEFT JOIN arrivals to delays,
`COUNT(DISTINCT shipment_id)` so duplicate events cannot inflate the counts).

- **Lambda (batch layer):** Spark on a single-node Dataproc cluster
  (1x e2-standard-4) reads the raw JSON archive in GCS
  (`gs://cc-saikumar-raw/events/`, 497 files, 38 MB, 117,358 messages)
  and writes `freight.carrier_reliability_batch`.
- **Kappa (replay):** the Session 7 Dataflow pipeline, run with `--replay`
  (new consumer group, offset earliest, no commits), reads the whole Kafka log
  (369,127 messages on 3 partitions) into `freight.replay_events`.
  BigQuery then runs the same SQL into `freight.carrier_reliability_stream`.

## The comparison

|                 | Lambda (Spark batch)                    | Kappa (Dataflow replay)                        |
|-----------------|-----------------------------------------|------------------------------------------------|
| Time            | 2 min 11 s job (+ ~2 min cluster start) | 1 h 46 min (12:04 to 13:50 UTC)                |
| Compute         | 1x e2-standard-4, deleted after         | 1x e2-standard-2 (max 1) + GKE node for Kafka  |
| Cost (rough)    | a few cents (cluster up ~12 min)        | roughly €1-2 (GKE node + Dataflow for ~2 h)    |
| Code            | `reliability_job.py` + shared SQL       | existing pipeline + one flag, shared SQL       |
| Input           | 117,358 archived messages               | 368,109 rows written (1,018 dropped)           |
| Output rows     | 6 (one day: 26 Nov)                     | 30 (five days: 25, 26, 27 Nov, 3, 5 Dec)       |
| Match on 26 Nov | on-time share within 0.004 for all six carriers (KST 0.585 = 0.585, HRZ 1.000 = 1.000) | same |

Spark's physical plan showed 3 shuffles (Exchange) and a BroadcastHashJoin:
the delayed side is small, so Spark sends it to every task instead of
shuffling both sides.

## Why the two tables differ

1. **Different input, not different logic.** The GCS archive only holds what the
   live Session 7 job wrote before I drained it on 5 Dec with a backlog of about
   198k messages. Kafka still has the whole log. So batch sees only part of
   26 Nov (2,460 ATL arrivals) and no other day; the replay sees five days and
   all of 26 Nov (3,658 ATL arrivals).
2. **The shares still agree.** Where both have data, on-time share differs by at
   most 0.004 (ATL 0.159 vs 0.163). A carrier's delay rate is stable, so a
   partial day gives nearly the same share.
3. **The stream path drops some events on purpose.** 369,127 messages became
   368,109 rows. Most likely causes: the pipeline removes duplicates by
   `event_id`, and partner-feed events (`carrier_code` / `occurred_at`) fail
   parsing because `event_time` is required. The archive had no partner-feed
   events (Spark found only the 13 normal columns).

Lesson: an archive is only as complete as the job that writes it. Before
trusting a batch recompute, check the archive covers the same offsets as Kafka.

## Which path I would keep for SHP06 (Coastline Fashion)

SHP06 cares most about cost ($25 a month) and needs 30-minute freshness.
I would keep **Lambda-style recompute from the GCS archive**, with the
Dataflow job as the only always-on part:

- Freshness comes from the streaming job, not from the recompute.
- Recompute from GCS is fast (about 2 minutes) and the cluster only exists
  while it runs. Storage in GCS is far cheaper than keeping three years of
  history in Kafka, which Kappa would need for a full replay.
- The usual Lambda risk, two codebases, is small here: both paths run the
  same `reliability.sql`.

What I would fix first: make the archive complete (alert on consumer lag
before draining), and replace the NodePort Kafka address (it changed from
10.156.0.9 to 10.156.0.12 when the GKE node was recreated and broke my first
replay) with a stable internal load balancer.
