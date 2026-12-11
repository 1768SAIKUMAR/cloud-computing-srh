# Week 3: one table, three engines

SHP06 Coastline Fashion · focus: cost (budget $25/month), freshness target 30 min

## Both versions running

| | Lambda-style (batch) | Kappa-style (replay) | Lakehouse (gold) |
|---|---|---|---|
| Engine | Spark on Dataproc, single node | Dataflow `--replay` of the Kafka log | Databricks Serverless, Delta tables |
| Input | GCS archive (117,358 messages) | Full Kafka log (368,109 rows) | Same GCS archive (117,358 messages) |
| Logic | `reliability.sql` | `reliability.sql` | `reliability.sql` (final SELECT pasted unchanged) |
| Result | 6 rows, 26 Nov only | 30 rows, 25 Nov to 5 Dec | 6 rows, 26 Nov only |

## What the comparison showed

- **Gold matches batch exactly**, row for row, on all six carriers (for example ATL 2,460 and BLC 2,479 in both). Same input, same SQL, different engine, same answer.
- **Stream has more days and higher counts**, because the replay read the whole Kafka log, while the archive was incomplete: the archiver was drained with a backlog. As in week 2, on 26 Nov the on-time shares still agree. The difference is in what each engine *saw*, not in the logic.
- **Bronze → silver removed nothing:** 117,358 bronze rows, 117,358 silver rows, 117,358 distinct event IDs. The archive already held one clean row per event. The filters still matter, because a live feed with retries would not be this clean.

## What the lakehouse adds

- **Delta time travel.** I overwrote silver with one carrier's events (22,549 rows), read version 0 back (117,358 rows) and restored it. A bad load becomes a one-line undo, not a rebuild from the archive.
- **Bronze/silver/gold in one place**, as open-format tables (Parquet plus a log), next to the notebook that built them.
- **ML on the same data.** Will an ocean shipment be delayed? (14,948 shipments, 45% delayed):

  | Run | Test accuracy | Balanced accuracy | "Always on time" |
  |---|---|---|---|
  | Lane only | 0.555 | 0.500 | 0.555 |
  | With carrier | 0.734 | 0.737 | 0.555 |

  Lane, origin and destination alone do no better than always guessing "on time". Adding the carrier lifts accuracy by about 18 points. The model is still useful to a shipper choosing a carrier: score the same lane once per candidate carrier before booking, and compare the predicted delay risk. MLflow logged both runs in the notebook's experiment.

## Where a lakehouse fits Coastline Fashion

**Not now.** SHP06 cares most about cost, with $25/month for the whole platform. Its reliability table is a small daily aggregate that BigQuery already serves, and the GCS archive plus a batch recompute (week 2's choice) covers rebuilds. A second platform means a second bill, second access control and second skill set for a table this size. BigQuery also has its own time travel (7 days), which covers the "undo a bad load" case.

**When it would fit:** if the delay model becomes a product feature (retrained regularly, served to shippers), or if several shippers' data grows to the point where open Delta/Parquet files on cheap storage beat warehouse storage costs. At that point the medallion layout here could sit on the existing GCS archive as bronze.
