# AI use: Sessions 5 to 7

Tool: Claude (chat). I typed and ran every command myself and made my own commits.

## Session 5: Kafka on GKE
- Prompt: "explain step by step, theory first, then commands"
- Used for: understanding Strimzi, topics and consumer groups; draft of the paragraph in docs/kafka.md.
- What I changed: checked the numbers against my own command output; reworded the paragraph.

## Session 6: Pub/Sub and App Engine
- Prompt: help with the TODO in app/main.py (reject non-AIR events) and a draft of docs/pubsub.md.
- Used for: the 400 response code for OCEAN events; the Pub/Sub-vs-Kafka paragraph for SHP06.
- What I changed: filled in my own webhook responses and duplicate counts (401 / 401 / 380).

## Session 7: Dataflow
- Prompt: help fixing the three TODOs in pipeline/transforms.py, and a draft of docs/dataflow.md.
- Used for: parse_event error handling, event_timestamp with fromisoformat, dedupe on event_id. I ran the tests myself (13/13 pass).
- What I changed: used my own measured seconds_behind (138 s) and DELAYED result.

## What I can explain
Why dedupe uses event_id, event time vs processing time, why the Kafka VPC listener is needed for Dataflow workers, and drain vs cancel.
