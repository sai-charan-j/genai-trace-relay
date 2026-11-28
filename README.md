# genai-trace-relay

A throttle-safe OTLP relay for GenAI traces. It accepts traces from many applications, batches and retries them, and fans them out to several backends with per-tenant credentials, so traces are not lost when a backend throttles.

> **Status: in design.** There is no release yet and nothing to install. This README describes what v0.1 will do. The roadmap below tracks progress.

## The problem

AI applications instrumented with OpenTelemetry produce bursty trace traffic. When every application exports straight to an observability backend:

- a backend that throttles (HTTP 429) or fails (5xx) causes spans to be dropped, often without any visible error in the application
- every application holds the vendor's endpoint and API key, so changing backends means changing every application
- sending the same trace to more than one place (an observability tool and long-term storage) has to be built into every application

## What the relay does

- Receives OTLP over HTTP and replies right away, so applications are never slowed down by a backend
- Authenticates each tenant with its own API key and stamps a project name on its spans
- Queues spans per destination, flushes them in batches by size or time, and retries throttled or failed batches with exponential backoff and jitter
- Sends each span to one or more destinations: any OTLP HTTP backend, and an archive of JSONL files
- Writes batches that still fail after all retries to a dead-letter file, which can be replayed later
- Optionally masks configured PII patterns before spans leave the relay
- Exposes Prometheus metrics for every stage

## How it works

```mermaid
flowchart LR
  APP[Apps with OTel SDK] -->|OTLP HTTP| IN[Ingest API<br/>tenant API key]
  IN -->|202 Accepted| APP
  IN --> RD[Redactor<br/>optional]
  RD --> Q[(Bounded queue<br/>per destination)]
  Q --> BW[Batch worker<br/>size or time flush]
  BW -->|429 or 5xx| RB[Retry with backoff<br/>and jitter]
  RB --> BW
  BW --> D1[OTLP backend A]
  BW --> D2[OTLP backend B]
  BW --> D3[Archive sink<br/>JSONL on disk or S3]
  RB -->|retries exhausted| DLQ[(Dead-letter file)]
  BW --> M[Prometheus /metrics]
```

## What it stores

The relay has no database. On the normal path spans live only in memory.

| What | Where | Contents |
|---|---|---|
| Tenants and routes | `relay.yaml` | tenant id, hashed API key, project name to stamp, list of destinations |
| Destinations | `relay.yaml` | name, type (`otlp_http` or `archive`), endpoint, headers, batch size, flush interval, retry policy |
| Secrets | environment variables | backend API keys, referenced from the config as `${VAR_NAME}` and never written in the file |
| In-flight spans | memory, bounded queue | nothing is persisted on the normal path |
| Failed batches | `dlq/*.jsonl` | the batch, its destination, last error and attempt count |
| Archive copy | local folder or S3 | JSONL spans partitioned by `tenant/date/hour` |
| Metrics | `/metrics` | spans received, sent, retried, dropped, queue depth and flush latency per destination |

## Roadmap to v0.1

- [ ] OTLP HTTP ingest (protobuf and JSON) with tenant API key auth and project stamping
- [ ] Per-destination bounded queues with backpressure
- [ ] Batching, retry with exponential backoff and jitter
- [ ] OTLP HTTP sink and JSONL archive sink (local disk, then S3)
- [ ] Dead-letter file and a `replay` command
- [ ] Optional PII redaction rules
- [ ] Prometheus metrics
- [ ] Docker image and a `docker compose` demo
- [ ] Load test with Locust against a mock backend that throttles, comparing direct export with the relay

## Planned stack

Python, FastAPI, asyncio, OpenTelemetry protobuf definitions, pytest, ruff, uv.

## Related projects

- [trace-judge](https://github.com/sai-charan-j/trace-judge): runs LLM-as-Judge evaluations on the traces this relay archives
- [mcp-governance-gateway](https://github.com/sai-charan-j/mcp-governance-gateway): governs AI agents' tool calls and sends its spans through this relay

## Contributing

The design is still taking shape. Issues with questions or ideas are welcome. Pull requests go to the `develop` branch.

## License

[Apache License 2.0](LICENSE)
