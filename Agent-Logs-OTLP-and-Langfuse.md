# Exchange application logs with OTLP and Langfuse

[中文](Agent-Logs-OTLP-and-Langfuse-CN)

Langfuse integration is provided by the public official [@taichuy/langfuse runtime plugin](https://github.com/taichuy/1flowbase-official-plugins/tree/main/runtime-extensions/%40taichuy/langfuse). Export **Agent Flow native chat history** and **Agent Logs collected history** to Langfuse, or import Langfuse traces into a selected **Agent Logs** application.

The host owns source adapters, conversation/task/event facts, standard OTLP, and authorization. The plugin owns Langfuse APIs, conversion, pagination, and connection settings. Both sources share exchange semantics while retaining their storage responsibilities. Imports create historical log facts, without creating executable Agent Flow runs.

## 1. Install the plugin and configure its service URL

1. Obtain the public official **Langfuse** runtime `.1flowbasepkg`, upload it in Extension Center, and activate it. Grant its required contribution permissions and the user's operation permissions. Use a host supporting the paired `ApplicationLogsV1` and `HttpEgressV1` callbacks; deploy that host before upgrading the plugin. This acceptance covers uploading the CI package; publishing a registry listing is a separate release step.
2. Open **Settings → Langfuse** (`/settings/langfuse`). The page supports English and Chinese.
3. Enter the Langfuse deployment base URL and the destination project's **Public key** and **Secret key**. Cloud and self-hosted deployments, including URL path prefixes, are supported. Do not enter a trace page, OTLP endpoint, or a URL containing credentials.
4. Click **Save**, then **Reload**, verify the saved URL, and click **Test connection**. The test accesses the real project API.

![Save and reload a Langfuse connection](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-01-saved-connection.png)

The URL is stored in plugin-owned configuration; the host credential service stores both keys. Reading configuration returns the URL and credential presence, without returning keys. Leave both key fields blank to retain saved credentials; provide both to replace them. Your 1flowbase server must be able to reach Langfuse. Host Network Center manages egress for the managed-plugin consumer.

## 2. Export 1flowbase chat history to Langfuse

1. Under **Export application logs**, choose an Agent Flow or Agent Logs source application.
2. Enter a record start-time range in RFC3339 with a timezone, for example `2026-10-01T00:00:00+08:00` to `2026-10-16T00:00:00+08:00`. The lower bound is inclusive; the upper bound is exclusive. The range selects complete records, rather than clipping their events.
3. Click **Export complete records**. The plugin traverses every selected page and sends each record's complete facts.
4. Review `exported_records`, `exported_spans`, and `trace_ids`. In the same Langfuse project, locate those trace IDs and inspect inputs, outputs, spans, and metadata.

![Export collected Agent Logs history](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-02-export-agent_logs.png)

![Export native Agent Flow chat history](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-02-export-agent_flow.png)

![Actual traces in Langfuse](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-03-langfuse-traces.png)

Records, conversations, traces, and events/spans are different units. A source conversation can contain several tasks. Native exports read full archives, canonical messages, and actual associated calls, rather than substituting UI summaries. Missing timestamps or text do not imply success or task completion.

## 3. Import Langfuse logs into a selected Agent Logs application

1. Under **Import into AgentLogs**, choose the destination Agent Logs application and enable its log reception.
2. Enter trace IDs separated by commas, whitespace, or newlines. Alternatively, enable **Select traces by date** and enter a timezone-aware range.
3. Click **Import complete traces**. Every observation page of a selected trace is read before that trace is converted and imported. Date selection uses the Trace start time with an inclusive lower bound and an exclusive upper bound, then imports the complete selected Trace. Langfuse v4 `events_only` deployments use the supported observations v2 API.
4. Review `accepted_events`, `duplicate_events`, and `record_ids`. Open the destination logs to inspect conversations and original trajectories. Unchanged repeated source facts are deduplicated; conflicting content under the same identity is rejected.

![Select a destination and review the import receipt](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-04-import-receipt.png)

![Import complete Traces by date](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-04-date-import-receipt.png)

![Imported conversation in the destination application](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/desktop-05-imported-logs.png)

The host rechecks the actual caller's application access, workspace, operation authorization, and reception state. System-scoped plugin activation does not give a user access to other workspaces. Application API keys authorize ingestion; plugin settings use a signed-in session, CSRF, and independent operation permissions.

## Completeness, failures, and retries

Self-export maps the neutral OTLP attribute `1flowbase.agent_log.source_fact` to Langfuse metadata `1flowbase_agent_log`, as a versioned base64 source-event string, and restores it on import. It preserves source identity, ordering, full content, tools, usage, relationships, and nested raw facts. Missing or conflicting facts are explicit. Malformed or ambiguous self-capsules are rejected. External traces are converted from their actual messages, tools, usage, and relationships; `endTime` does not imply task success.

Each source batch commits atomically, but a multi-source operation can partially complete. On failure, review the safe error code, confirmed progress, and current-step details. Missing record IDs are not fabricated. Retry unchanged source facts to finish safely; committed events are deduplicated. Remote export rejections or warnings also prevent a claim of complete success. Some deployments process exports asynchronously: an export receipt confirms acceptance; check the stored result in Langfuse.

The plugin adds no business record-count or content-size ceiling. Host deadlines, cancellation, and existing transport safety budgets apply. Exceeding a budget fails explicitly, without silent truncation. Narrow the date range before retrying if needed.

## Standard OTLP and native archives

The application Logs page retains **Exchange logs → Export/Import OTLP JSON**, and native ZIP archives remain separate. Standard OTLP export supports both native and collected sources; imports target Agent Logs.

| Endpoint | Input and result |
| --- | --- |
| `POST /api/console/applications/{id}/logs/otlp/export` | Exactly one nonempty `record_ids` or `log_conversation_ids` array; returns a standard OTLP JSON object |
| `POST /api/console/applications/{id}/logs/otlp/import` | `{ "otlp": { "resourceSpans": [...] } }`; receipt contains accepted/duplicate event counts and record IDs |

Plugin API prefix: `/api/console/managed-services/langfuse`, with `GET/PUT /config`, `POST /test`, `GET /applications`, `POST /records/query`, `POST /export`, and `POST /import`. Business results are under `data`; inspect `success`. Failures include `error.code`, optional `error.status`, and `error.details`. HTTP 2xx alone does not establish a complete exchange.

The former built-in `/logs/langfuse/export` and `/logs/langfuse/import` endpoints have been replaced by the installed settings page and plugin API. API consumers must migrate and use saved credentials. Standard OTLP console endpoints retain their HTTP error semantics, including `409 agent_logs_partial_import`; the public SDK receiver uses standard OTLP acknowledgements.

<details>
<summary>Mobile browser evidence</summary>

![Connection configuration on mobile](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/mobile-01-saved-connection.png)

![Native history export on mobile](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/mobile-02-export-agent_flow.png)

![Import receipt on mobile](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/mobile-04-import-receipt.png)

![Imported conversation on mobile](https://raw.githubusercontent.com/wiki/taichuy/1flowbase/assets/langfuse-plugin/mobile-05-imported-logs.png)

</details>

## Verified version and installation package

On 2026-10-15, plugin **0.1.2** passed actual desktop and mobile browser acceptance against **Langfuse v4.44.0 OSS**: [plugin CI and package artifacts](https://github.com/taichuy/1flowbase-official-plugins/actions/runs/38701528184), [paired host CI](https://github.com/taichuy/1flowbase/actions/runs/38701529354). Download the `.1flowbasepkg` from the plugin CI artifact and upload it in Extension Center. This acceptance package is unsigned; review and acknowledge the known-risk prompt shown during upload.

The tested pair is host `a72190c9b` and plugin source `463a78c0`. Actual exports covered 21 collected events (3 tasks, 2 sessions) and 5 native events, with all 26 unique facts read back from Langfuse. The selected target accepted 26 events on first import; repeat import accepted 0 with 26 duplicates. Date selection imported 2 traces, accepting 0 with 21 duplicates. Complete raw-event equality, stable identities, and historical imports without executable runs all passed. Host CI executed 106 passing tests across 24 nonempty selectors; the plugin passed 22 tests.

Package SHA-256: `6468494d77b96c59bea5ca46739c4da85971ffb1ac52dc8d2834f14bdd28de12`. Acceptance ran on isolated candidate ports; the existing 7600 / 7800 services were not restarted. A formal registry listing and hot reinstall into a running host were outside this verified scope.

## Send OpenLIT SDK traces directly

The receiver is **HTTP Trace only**: JSON or protobuf, optionally gzip, at `POST /api/logs/otlp/v1/traces`. This integration does not provide gRPC, Metrics or Logs receivers. Use an application API key as `Authorization: Bearer <APPLICATION_KEY>`.

The following configurations match OpenLIT TypeScript **1.15.0** and Python **1.45.0**. Initialize instrumentation before the SDK calls you want to observe, using the initialization/import order required by your framework. OpenLIT produces the facts available from the instrumented SDK; it does not automatically capture every human message, agent tool, or task completion.

### TypeScript

```typescript
import OpenLIT from 'openlit';

OpenLIT.init({
  otlpEndpoint: 'https://YOUR_HOST/api/logs/otlp',
  otlpHeaders: { Authorization: 'Bearer <APPLICATION_KEY>' },
  disableMetrics: true,
  disableEvents: true,
});
```

This SDK uses the HTTP JSON trace exporter and appends `/v1/traces` to `otlpEndpoint`. Do not put that suffix in this base URL twice.

### Python

```python
import os

# Set before importing OpenLIT so the HTTP exporter is selected.
os.environ['OTEL_EXPORTER_OTLP_PROTOCOL'] = 'http/protobuf'
os.environ['OTEL_EXPORTER_OTLP_TRACES_ENDPOINT'] = (
    'https://YOUR_HOST/api/logs/otlp/v1/traces'
)

import openlit

openlit.init(
    otlp_headers={'Authorization': 'Bearer <APPLICATION_KEY>'},
    disable_metrics=True,
    disable_events=True,
)
```

Python uses the HTTP protobuf exporter by default unless gRPC is configured. The signal-specific trace endpoint above is the full URL. After a real instrumented call, allow the SDK's batch exporter to flush before process exit, then check the application's log records and trajectory.

OpenLIT's CLI can emit Metrics alongside Trace. Configure each additional signal for a backend that supports it; pointing the CLI's general endpoint at this Trace receiver does not establish support for all CLI telemetry.


## Plugin dependency scope

This standalone Rust plugin declares the direct dependencies below, pinned by its committed Cargo.lock. Its UI reuses host React, Ant Design, and `@1flowbase/plugin-settings`; it adds no npm packages.

| Package and locked version | Purpose |
| --- | --- |
| `runtime-extension-sdk` 0.5.6, pinned to the paired host Git revision | Shared callbacks, credentials, plugin data, application logs, and egress clients |
| `tokio` 1.53.3 | Asynchronous managed worker |
| `serde` 1.0.229, `serde_json` 1.0.154 | Protocol and log JSON |
| `base64` 0.22.1, `sha2` 0.10.9 | Capsules, Basic authentication encoding, stable identifiers |
| `url` 2.5.8, `time` 0.3.55 | Service URLs and RFC3339 ranges |
| `prost` 0.14.1 | Standard OTLP protobuf acknowledgement decoding |
