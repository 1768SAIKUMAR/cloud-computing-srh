# Session 5: Kafka on GKE

## Topic describe while broker 1 was down

```
Topic: ocean-events     Partition: 0    Leader: 2       Replicas: 1,2,0 Isr: 2,0
Topic: ocean-events     Partition: 1    Leader: 2       Replicas: 2,0,1 Isr: 2,0
Topic: ocean-events     Partition: 2    Leader: 0       Replicas: 0,1,2 Isr: 0,2
```

## ops-dashboard before the reset

```
GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
ops-dashboard   ocean-events    0          0               120646          120646
ops-dashboard   ocean-events    1          0               120028          120028
ops-dashboard   ocean-events    2          50              120809          120759
```

## ops-dashboard after the reset (--to-earliest)

```
GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
ops-dashboard   ocean-events    0          0               120714          120714
ops-dashboard   ocean-events    1          0               120074          120074
ops-dashboard   ocean-events    2          0               120870          120870
```

## Which partition did my shipment land on, and why?

All the events for my shipment `LIVE-SHP04-000032` (BOOKED, GATE_IN, LOADED, DEPARTED) landed on partition 2. The producer uses the shipment ID as the message key, and Kafka hashes the key to choose the partition, so the same key always goes to the same partition. Kafka only keeps order inside one partition, so this is what keeps one shipment's events in the right order.

## What happened when the broker died, and why didn't the producer fail?

When I deleted broker 1, it dropped out of the Isr of every partition, and partition 0, which broker 1 had been leading, got a new leader: broker 2. The producer kept working because every partition has three copies and a write only needs two of them (`min.insync.replicas=2`), so two brokers were enough. Kubernetes restarted the broker pod by itself, it caught up, and it joined the Isr again without anything being lost.