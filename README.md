# smkiwi-honeypot

A passive request-event collector for [smkiwi](https://github.com/scott-the-programmer/smkiwi). The site emits structured events. The collector runs on a Raspberry Pi, stores events in PostgreSQL, and sends aggregate OpenTelemetry metrics to Prometheus on the same Pi. A periodic Pi cron job ships events and metrics to a larger server for indefinite retention.

This repository starts with the [requirements and rollout plan](docs/requirements.md) and the [observability comparison](docs/observability-research.md). The first implementation phase is provisioning Pi metrics and verifying the metrics archive.
