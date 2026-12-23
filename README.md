# smkiwi-honeypot

A passive request-event collector for [smkiwi](https://github.com/scott-the-programmer/smkiwi). The site emits structured events. The collector runs on a Raspberry Pi, stores events in PostgreSQL, and sends aggregate OpenTelemetry metrics to an observability service on the same Pi.

This repository starts with the [requirements and rollout plan](docs/requirements.md) and the [observability comparison](docs/observability-research.md). The first implementation phase is provisioning and verifying the metrics stack on the Pi.
