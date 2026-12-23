# smkiwi honeypot requirements

Status is draft. The initial release collects observational data about HTTP requests served by smkiwi. It uses the existing site as the event source and preserves the site's request handling when collection or telemetry fails.

## Architecture

```mermaid
flowchart LR
    Caller["HTTP caller"] --> Edge["smkiwi nginx"]
    Edge -->|"Structured request events"| Honeypot
    subgraph Pi["Raspberry Pi"]
        Honeypot["Honeypot collector"] -->|"Aggregate OTLP/HTTP metrics"| Victoria["VictoriaMetrics"]
    end
    Honeypot -->|"Validated event rows"| Postgres["PostgreSQL"]
    Operator["Operator"] -->|"Private access"| Victoria
```

The published smkiwi deployment serves a static Rust/WASM site through nginx. Emit events at nginx after it handles a request. This covers requests from clients that never execute browser code. Prefer a bounded, rotated structured access-log spool if nginx and the collector can share storage. If they run on different hosts, confirm the topology and choose a private, authenticated transport before wiring the emitter. [smkiwi deployment](https://github.com/scott-the-programmer/smkiwi#deploy) · [nginx logging module](https://nginx.org/en/docs/http/ngx_http_log_module.html)

The collector and metrics backend run on the Pi. PostgreSQL is the durable event store. Prefer an existing private instance if it has capacity and can supply a dedicated database and roles. Otherwise provision a Pi-local instance in phase two after checking headroom.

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
- Use schema migrations and a dedicated runtime role. Record ingestion time and index the fields needed for time-range queries and expiry. Keep event reads restricted to operators.
- Start with 30 days of event retention and periodic expiry. Set a bounded size and age for any local spool, and document which records can be lost when it fills. Apply an explicit expiry policy to event backups if enabled.

## Metrics and cost

- Use an OpenTelemetry SDK in the collector to export cumulative OTLP/HTTP metrics directly to Pi-local VictoriaMetrics. Keep PostgreSQL writes independent of export and bound the export queue.
- Record events committed, rejected and replayed, PostgreSQL write failures and write duration, and source backlog age when measurable. Use fixed outcome and error classes. Keep event identifiers, caller metadata, and raw request data out of metric attributes.
- Provide an operator view of event rate, reject and replay rate, database write latency and errors, and ingestion lag. Use the built-in VictoriaMetrics UI and version the dashboard and validation queries with the deployment. [VictoriaMetrics UI](https://docs.victoriametrics.com/victoriametrics/vmui/)
- Target zero recurring software or hosting fees on existing hardware. Start with 14 days of metrics retention and a configured minimum free disk threshold. Validate projected disk use, including logs and the later PostgreSQL workload. Keep the metrics listener and UI operator-accessible only. [Observability comparison](observability-research.md)

## Rollout and acceptance

| Phase | Deliverable | Acceptance |
| --- | --- | --- |
| 1. Pi observability | One pinned ARM64 VictoriaMetrics Community service under supervision. Document installation, private UI access, upgrade and rollback, storage location, retention, and disk reserve. Include a repeatable synthetic OTLP smoke check. | Record live OS, architecture, available disk and memory, and existing services before installing. A synthetic counter and histogram arrive through OTLP and can be queried in vmui. Data survives a service restart. Retention and free-space settings are in force. Access works over the operator path, and the listener is unreachable from the public internet. Measure memory and disk use under the smoke workload. |
| 2. Collector and PostgreSQL | Implement migrations, event validation and persistence, OTLP export, and the operator dashboard. Exercise the collector with fixtures containing synthetic caller metadata. | One valid event yields one row and increments the committed-event counter. Replay still yields one row. Invalid input is skipped. Database outages exercise bounded retry and recovery. Metrics outages leave writes operational. Expired rows are removed. |
| 3. smkiwi integration | Wire the nginx emitter, verify the production proxy chain, and enable collection for staged traffic. Document rollout and rollback. | A page request and an error reach PostgreSQL. Health checks are excluded, and client-supplied forwarding headers do not set caller metadata. During a collector outage, the site still serves traffic. Spool rotation preserves unread events within its configured bounds. Metrics are queryable and contain no caller metadata. |

Before phase three, confirm the hosting topology, the trusted ingress, and which optional caller fields are useful. The initial retention periods are working defaults to validate against measured load and available storage.
