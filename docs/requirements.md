# smkiwi honeypot requirements

Status is draft. The initial release collects observational data about HTTP requests served by smkiwi. It uses the existing site as the event source and preserves the site's request handling when collection or telemetry fails. Archive committed events and stored metrics indefinitely on the larger desktop or server.

## Architecture

```mermaid
flowchart LR
    Caller["HTTP caller"] --> Edge["smkiwi nginx"]
    Edge -->|"Structured request events"| Honeypot
    subgraph Pi["Raspberry Pi"]
        Honeypot["Honeypot collector"] -->|"Aggregate OTLP/HTTP metrics"| Prometheus["Prometheus"]
        Cron["Hourly archive job"]
    end
    Honeypot -->|"Validated event rows"| Postgres["PostgreSQL"]
    Prometheus -->|"Metrics snapshots"| Cron
    Postgres -->|"Committed event batches"| Cron
    Cron -->|"Verified batches over SSH"| Archive["Desktop or server archive"]
    Operator["Operator"] -->|"Private access"| Prometheus
```

The published smkiwi deployment serves a static Rust/WASM site through nginx. Emit events at nginx after it handles a request. This covers requests from clients that never execute browser code. Prefer a bounded, rotated structured access-log spool if nginx and the collector can share storage. If they run on different hosts, confirm the topology and choose a private, authenticated transport before wiring the emitter. [smkiwi deployment](https://github.com/scott-the-programmer/smkiwi#deploy) · [nginx logging module](https://nginx.org/en/docs/http/ngx_http_log_module.html)

The collector, metrics backend, and scheduled archive job run on the Pi. PostgreSQL stores newly collected events. Prefer an existing private instance if it has capacity and can supply a dedicated database and roles. Otherwise provision a Pi-local instance in phase two after checking headroom. The archive on the larger server holds the long-term copy.

## Request events

Emit one versioned event per handled request in scope. Capture normal page requests, static assets, and errors so the same pipeline can observe regular and unusual traffic. Exclude known health checks. Keep the source identifier and event ID stable across retries. Generate IDs at the emitter.

| Field | Initial contract |
| --- | --- |
| `schema_version`, `source` | Version `1` and source `smkiwi` |
| `event_id` | Server-generated unique request identifier |
| `occurred_at` | UTC timestamp recorded at the site |
| `method` | Recognized HTTP method or `other` |
| `route_group` | Bounded classification such as `page`, `asset`, or `other` |
| `status_code` | Final HTTP response status |
| `duration_ms`, `response_bytes` | Nonnegative duration and response body size |
| `client_network` | Optional coarsened network prefix derived at the trusted edge. Use IPv4 /24 or IPv6 /48 initially if trustworthy origin data and safe transformation are available. Otherwise omit the field. |
| `user_agent_family` | Optional bounded family such as `browser`, `bot`, or `other`. Omit it when unavailable. |

Resolve source identity from the accepted connection or verified, explicitly trusted ingress metadata. Test the proxy chain before enabling caller network capture. Persist only the coarsened prefix. Exclude raw addresses, full user-agent strings, URLs, query strings, referrers, credentials, cookies, and bodies from project event spools, database rows, and collector diagnostics. Use an allowlist of fields and validate event size and field bounds before storage.

## Collector and PostgreSQL

- Read events asynchronously. A collector, database, or exporter outage must leave site responses independent of collection. Bound buffers and retries. Count observed losses and rejected events once the collector is able to report them.
- Commit a unique `(source, event_id)` row once even if a batch is retried. Advance the source checkpoint after database commit. If a commit succeeds before a checkpoint is saved, replay is safe. Invalid records are skipped with a count and reason code. [PostgreSQL INSERT](https://www.postgresql.org/docs/17/sql-insert.html)
- Use schema migrations and a dedicated runtime role. Record ingestion time and index the fields needed for time-range queries and archive selection. Keep event reads restricted to operators.
- Set a bounded size and age for any pre-ingest spool, and document which records can be lost when it fills. Keep replay safe when archived rows are pruned locally. Preserve source checkpoints and deduplicate restored rows by `(source, event_id)`.

## Metrics and cost

- Use an OpenTelemetry SDK in the collector to export cumulative OTLP/HTTP metrics directly to Pi-local Prometheus. Keep PostgreSQL writes independent of export and bound the export queue.
- Record events committed, rejected and replayed, PostgreSQL write failures and write duration, and source backlog age when measurable. Use fixed outcome and error classes. Keep event identifiers, caller metadata, and raw request data out of metric attributes.
- Provide saved queries for event rate, reject and replay rate, database write latency and errors, and ingestion lag. Use the built-in Prometheus UI for recent data. Keep the listener and UI private. [Prometheus UI](https://prometheus.io/docs/visualization/browser/)
- Target zero recurring software or hosting fees on existing hardware. Measure local working disk, transfer backlog, and storage growth on the archive host. [Observability comparison](observability-research.md)

## Scheduled archive and local cleanup

- Run one non-overlapping archive job from Pi cron once an hour by default. Make the schedule configurable. Send committed PostgreSQL rows and finalized Prometheus data using consistent exports and snapshots. Copy finalized blocks from the supported snapshot interface so the archive preserves stored samples, labels and timestamps at their original resolution. Keep enough time between finalizing a window and shipping it to account for late samples. [PostgreSQL COPY](https://www.postgresql.org/docs/17/sql-copy.html) · [Prometheus snapshots](https://prometheus.io/docs/prometheus/latest/querying/api/#snapshot)
- Transfer each batch over SSH with a stable ID, a manifest of its coverage, and checksums. Restrict the shipping account to the archive transfer and keep archive reads private. The destination verifies and durably publishes the batch before acknowledging it. Save progress only after acknowledgement. A partial transfer, unavailable destination, or restart must leave the batch eligible for retry. Reuse verified content on retries. Test that overlapping metrics snapshots can be restored without gaps or double-counting.
- Maintain a small recent window on the Pi for troubleshooting. Size that window and the outage buffer after measuring disk headroom. Disable automatic age- and size-based pruning in the working stores. Reclaim eligible local data only after verifying its archive coverage, using supported database operations and explicit bounds. Check and reserve disk for exports and compaction.
- Keep the destination archive without an expiration policy. Provide a documented restore procedure for historical queries and test a restore of each dataset. Track destination free space, Pi free space, backlog age, and last successful shipment. If the archive stays unavailable and the Pi reaches its critical disk reserve, pause affected ingestion and report the gap. Site responses must continue during the pause.

## Rollout and acceptance

| Phase | Deliverable | Acceptance |
| --- | --- | --- |
| 1. Pi observability and metrics archive | One pinned ARM64 Prometheus service under supervision, synthetic OTLP smoke check, and scheduled metrics export to the archive host. Document installation, private UI access, upgrade and rollback, disk reserve, and restore. | Check live Pi resources and existing services before installing. A synthetic counter and histogram arrive over OTLP and survive a restart. A scheduled batch reaches the archive and can be restored and queried. An interrupted transfer leaves unconfirmed data intact. Prove that verified data can be retired locally and that newer samples remain queryable. Measure Pi and destination disk use under the smoke workload. |
| 2. Collector and PostgreSQL | Implement migrations, event validation and persistence, OTLP export, operator queries, and scheduled event archiving. Exercise the collector with synthetic caller metadata. | One valid event yields one row and increments the committed-event counter. Replay still yields one row. Invalid input is skipped. Database outages exercise bounded retry and recovery. Metrics outages leave writes operational. Restore an acknowledged event batch and prove local cleanup skips unacknowledged rows. |
| 3. smkiwi integration | Wire the nginx emitter, verify the production proxy chain, and enable collection for staged traffic. Document rollout and rollback. | A page request and an error reach PostgreSQL. Health checks are excluded, and client-supplied forwarding headers do not set caller metadata. During a collector outage, the site still serves traffic. Spool rotation preserves unread events within its configured bounds. Metrics are queryable and contain no caller metadata. |

Confirm the destination host, archive path, and initial disk reserve during phase one. Before phase three, confirm the hosting topology, the trusted ingress, and which optional caller fields are useful.
