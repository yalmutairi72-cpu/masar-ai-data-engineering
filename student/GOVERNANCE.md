# Governance evidence

[Course home](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)

## Dataset and ownership

- Dataset: MASAR_SMALL_V1, a synthetic transport dataset made for this course (trips, drivers, GPS events). No real people or real personal data. Manifest SHA-256 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3.
- Source path: data/masar-small-v1 in the course repository. The source files are kept unchanged.
- Steward role: the course data steward (instructor) owns the dataset; I am the student engineer who runs the pipeline in my own workspace.
- Permitted use: training and learning in SDA-DSC-214 only.

## Lineage and access

| Layer | Input | Transformation | Output | Intended access |
|---|---|---|---|---|
| Source | CSV/JSON files | none | data/masar-small-v1 | read only |
| Bronze | source files, Kafka messages | append every delivery with _batch_id and _source_file | bronze trips, drivers, gps, raw Kafka table | data engineer only (has raw identifiers) |
| Silver | Bronze | types, city cleanup, dedup by trip_id, revision-aware MERGE, quality gate | silver trips (75 rows), distinct events, quarantine table | data engineer and analyst |
| Gold / BI | Silver | aggregates (Day 5) | data products for reports | business users, no raw identifiers |

Raw identifiers (trip_id, driver_id, raw JSON in quarantine) stay in Bronze, Silver and quarantine. BI outputs should only show aggregated values. In this course these access rules are design decisions; permissions were not enforced in Colab.

## Quality and retention

- Quality evidence: outputs/day01_bronze_9xnq4c3n/reports/day04_quality_latest.json. The 82-row candidate failed GX, 7 rows were quarantined with reason codes (MISSING_TRIP_ID, INVALID_FARE, UNKNOWN_DRIVER, INVALID_TIMESTAMP, INVALID_DURATION, INVALID_DISTANCE, INVALID_CITY), and the 75-row recheck passed.
- Monitoring observations: quarantined rows per reason, GX checkpoint result, freshness (delivery 240 s of 300 s, source event 33540 s of 43200 s, both PASS) and city distribution (25/25/25).
- Retention: the workspace lives in the Colab runtime and is deleted when the VM ends. The daily handoff ZIP in my Google Drive (MyDrive/Masar_Project) is the only copy and I will delete it after the course. Erasure is done by deleting the handoff ZIPs and the Drive copies; Delta history and VACUUM were only dry-run in Day 3, so old files are not physically removed inside a running workspace.

Executed controls: quality gate and quarantine, freshness checks, revision rules, constraint rejection. Design decisions only (not enforced): layer access permissions and retention schedule. This is not legal advice or a compliance certificate.
