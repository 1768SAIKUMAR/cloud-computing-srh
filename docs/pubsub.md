# Session 6: air events through Pub/Sub

Launch customer: **SHP06 Coastline Fashion** (focus: cost, budget $25/month, freshness 30 minutes, air lanes PVG → FRA, SIN → LHR, ICN → FRA).

## Webhook

URL: https://cc-saikumar.ey.r.appspot.com (App Engine standard, `europe-west3`, scales to zero)

An AIR event is accepted and published to the `air-events` topic:

```
HTTP/2 202
{"message_id":"23631411341880237"}
```

An OCEAN event is rejected, because ocean events go to Kafka:

```
HTTP/2 400
{"error":"mode OCEAN not accepted: only AIR events go to Pub/Sub, ocean events go to Kafka"}
```

## Duplicates (step 6)

200 air events sent with `--duplicates 0.1`, counted over the last 15 minutes (this window also includes the 201 events from step 4):

```
+----------+--------------------+-----------------+
| messages | pubsub_message_ids | distinct_events |
+----------+--------------------+-----------------+
|      401 |                401 |             380 |
+----------+--------------------+-----------------+
```

401 − 380 = 21 duplicates. Each duplicate got its own Pub/Sub message ID, so Pub/Sub cannot spot them. Only `event_id` can, which means whatever reads this stream must deduplicate on `event_id`.

## Pub/Sub or Kafka for Coastline Fashion's air events?

I would keep Pub/Sub for Coastline Fashion's air events. They only fly the fast-selling pieces on three lanes, so the volume is small, and with Pub/Sub and App Engine they pay only for the messages they send, with nothing running when it is quiet. That fits a cost-focused customer with a $25 budget much better than adding more load to a Kafka cluster that has to run all the time. Ordering keys keep each shipment's events in order, and the 7-day retention with seek gives enough replay for a 30-minute freshness target. The trade-off is that replay has to be set up in advance and we must deduplicate on `event_id` ourselves.