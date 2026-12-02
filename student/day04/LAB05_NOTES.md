# Day 4 — Lab 05 evidence notes

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Identity

- Lab: Day 4, Lab 05 (messages, events and checkpoints)
- Run date: 2026-12-02
- Code version: course repository main, commit e5d3d69
- Environment: Google Colab CPU runtime 2026.07, Python 3.12, OpenJDK 17, PySpark 3.5.8, delta-spark 3.3.3, local Apache Kafka broker 4.0.2, Great Expectations 1.7.0
- Dataset: MASAR_SMALL_V1, manifest SHA-256 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3
- Continued workspace: outputs/day01_bronze_9xnq4c3n (restored from day03_handoff.zip on Drive)

## What ran

Notebook day04 (STUDENT.ipynb): setup, saved-project cell (restored Day 3), the local Kafka broker cell (status STARTED_HEALTHY_LOCAL_BROKER on 127.0.0.1:9092) and the Lab 05 streaming cell. Nothing was skipped.

## Evidence and interpretation

Report: outputs/day01_bronze_9xnq4c3n/reports/day04_stream_latest.json (topic masar-day04-6389b0e6...). One checkpoint was used for all four phases.

| Phase | Kafka messages (transport rows) | Distinct event_id |
|---|---|---|
| base | 216 | 216 |
| restart (same checkpoint) | 216 | 216 |
| replay (2 messages sent again) | 218 | 216 |
| late (1 new late event) | 219 | 217 |

- A message is one delivery in Kafka (topic, partition, offset). An event is the business record identified by event_id. The 2 replayed messages have new offsets but the same event_id and the same payload, so they are not new events.
- Restarting with the same checkpoint kept the same query identity and did not read the old messages again (216 stayed 216).
- All checks were true, including producer_consumer_offsets_reconcile, event_content_matches_source, all_events_link_to_trusted_trips and late_event_retained.
- Event time (event_ts, when the GPS point happened) is not the same as arrival time (when Kafka got the message). The late event has an older event_ts but arrived last, and it was still kept.

Grain: raw table = one row per Kafka message; event table = one row per event_id.

What it does not prove (from the report): crash recovery stress, broker failover, distributed deployment and watermark execution.

## Rerun and recovery

The restart phase reused the same checkpoint and got the same counts with new execution IDs. The checkpoint belongs to this topic only, so it must not be reused with a new topic after the VM is deleted. Recovery for Day 5 uses day04_handoff.zip on Drive.

## Decision and next step

Decision: keep every Kafka message in the raw table and count business events by distinct event_id. Observed issue: if I counted messages I would report 219 events instead of 217. Next step: Lab 06 quality gate.

## Daily question

Keep your daily question answer in REFLECTION.md in this same folder. Use this lab note for the evidence and interpretation requested above.
