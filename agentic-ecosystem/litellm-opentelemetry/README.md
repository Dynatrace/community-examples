# Monitor LiteLLM Proxy with OpenTelemetry

LiteLLM Proxy is an open-source AI gateway. It exposes an OpenAI-compatible API in front of providers such as Azure OpenAI, OpenAI, AWS Bedrock, and Anthropic. LiteLLM has a built-in OpenTelemetry (OTel) exporter that can send traces and metrics directly to the Dynatrace OTLP API. You don't need an agent or a Collector.



With this integration, you can:

- Trace every request through the gateway, including authentication, pre-call hooks, routing, and the upstream provider call.
- Connect gateway spans to the calling application's distributed trace through W3C Trace Context, so the trace runs end to end: application → gateway → LLM provider.
- Collect GenAI metrics from the gateway: request duration, token usage, cost, time to first token, and time per output token.
- Analyze provider, model, token usage, and cost per request in Dynatrace AI Observability. Dynatrace recognizes the GenAI attributes on LiteLLM spans.
- Set SLOs and alerts on latency, error rate, or cost per model, using the same metrics.

![LiteLLM traces in Dynatrace AI Observability](litellm1.webp)

> **Validated version**
> *Last validated: 12/1/2026*
> 
> These instructions were validated with LiteLLM Proxy **v1.104.3** (`ghcr.io/berriai/litellm:v1.104.3`) using LiteLLM's default OpenTelemetry integration. LiteLLM changes quickly, so pin an image tag instead of using `main-latest`. Newer versions will likely work, but check that GenAI attributes still appear on the spans after upgrading.

## How it works

```
 Instrumented client  ── HTTP + traceparent ──►  LiteLLM Proxy  ──────►  LLM provider
 (any OTel / OpenLLMetry)                          callbacks: ["otel"]     (Azure OpenAI, ...)
        │                                               │
        │ OTLP/HTTP                                     │ OTLP/HTTP
        ▼                                               ▼
 ┌────────────────────────────────────────────────────────────────┐
 │  Dynatrace OTLP API                                            │
 │  https://{your-environment-id}.live.dynatrace.com/api/v2/otlp  │
 └────────────────────────────────────────────────────────────────┘
```

With the configuration in this guide, LiteLLM creates spans for each proxy request and records GenAI metric histograms. It exports both over OTLP/HTTP with Protobuf encoding. The Dynatrace OTLP API doesn't accept gRPC or JSON. It also requires delta temporality for metrics, so the configuration sets `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=delta`.

## Prerequisites

- A Dynatrace SaaS environment.
- LiteLLM Proxy that you run yourself (Docker, Kubernetes, or `pip install 'litellm[proxy]'`). This guide was validated with v1.104.3.
- Network access from the LiteLLM host to your Dynatrace OTLP endpoint over HTTPS (port 443).

### Permissions

LiteLLM authenticates against the OTLP API with a Dynatrace platform token, sent as `Authorization: Bearer <token>`. The token needs these scopes:

| Signal             | Scope                         | Required?                                                     |
| ------------------ | ----------------------------- | ------------------------------------------------------------- |
| Traces             | `openpipeline:traces:ingest`  | Yes                                                           |
| Metrics            | `openpipeline:metrics:ingest` | Yes                                                           |
| Logs (OTel events) | `openpipeline:logs:ingest`    | Only if you set `LITELLM_OTEL_INTEGRATION_ENABLE_EVENTS=true` |

LiteLLM uses a single header for all signals, so one token must carry both the traces and the metrics scope, plus the logs scope if you enable events.

> **Use the `Bearer` prefix**
> Platform tokens start with `dt0s16.` and must be sent with `Bearer`. If you use `Api-Token` instead, the API rejects the request with an authentication error.

To query the data afterward in Notebooks or Dashboards, users need read access to the relevant Grail data: `storage:buckets:read`, `storage:spans:read`, and `storage:metrics:read`. If you enable events, they also need `storage:logs:read`.

## Set up the integration

### Step 1: Create the platform token

1. In Dynatrace, open **Platform tokens**.
2. Create a token with the scopes from [Permissions](#permissions).
3. Copy the token and store it in a secret store. Dynatrace shows the token only once. You need it in Step 3.

### Step 2: Enable the OTel callback in LiteLLM

Add the `otel` callback to your LiteLLM `config.yaml`:

```yaml
model_list:
  - model_name: gpt-5.1
    litellm_params:
      model: azure/gpt-5.1
      api_base: os.environ/AZURE_ENDPOINT
      api_key: os.environ/AZURE_API_KEY
      api_version: os.environ/AZURE_API_VERSION

litellm_settings:
  callbacks: ["otel"]

callback_settings:
  otel:
    attributes:
      # Remove per-request JSON blobs from metric dimensions (see "Metric cardinality")
      exclude_list: ["hidden_params", "metadata.requester_metadata"]

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

- Use `callbacks`. You don't need separate `success_callback` and `failure_callback` entries. `callbacks` covers both successful and failed requests.
- `callback_settings.otel.attributes` applies to **metrics only**. It doesn't change span attributes. Keep it: without it, every request creates a new metric time series. See [Metric cardinality](#metric-cardinality).

### Step 3: Configure the exporter environment variables

Set these environment variables for the LiteLLM process. For the Docker example in Step 4, save them in a file named `.env`, together with `AZURE_ENDPOINT`, `AZURE_API_KEY`, `AZURE_API_VERSION`, and `LITELLM_MASTER_KEY`, which `config.yaml` reads.

```bash
# Dynatrace OTLP endpoint: base URL only
OTEL_EXPORTER_OTLP_ENDPOINT=https://{your-environment-id}.live.dynatrace.com/api/v2/otlp

# Authentication: platform token with the Bearer prefix
OTEL_EXPORTER_OTLP_HEADERS=Authorization=Bearer {your-platform-token}

# How the gateway is named in Dynatrace
OTEL_SERVICE_NAME=litellm-gateway
OTEL_ENVIRONMENT_NAME=production

# GenAI metrics
LITELLM_OTEL_INTEGRATION_ENABLE_METRICS=true
OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=DELTA
```

| Variable                                             | Required    | Description                                                                                                                               |
| ---------------------------------------------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `OTEL_EXPORTER_OTLP_ENDPOINT`                        | Yes         | Base OTLP URL. LiteLLM adds the signal path (`/v1/traces`, `/v1/metrics`) for each exporter, so use the base URL.                         |
| `OTEL_EXPORTER_OTLP_HEADERS`                         | Yes         | `Authorization=Bearer {your-platform-token}`. Use a literal space. LiteLLM doesn't URL-decode this value, so `%20` breaks authentication. |
| `OTEL_SERVICE_NAME`                                  | Recommended | Service name for the gateway in Dynatrace. The default is `litellm`.                                                                      |
| `OTEL_ENVIRONMENT_NAME`                              | Optional    | Sets `deployment.environment`. The default is `production`.                                                                               |
| `LITELLM_OTEL_INTEGRATION_ENABLE_METRICS`            | Yes         | `true` turns on the GenAI metric histograms. LiteLLM's default is `false`, so without this variable you get traces only.                  |
| `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE`  | Yes         | Must be `DELTA`. Dynatrace accepts only delta metrics, and LiteLLM's default is cumulative.                                               |
| `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` | Optional    | Controls whether prompts and completions are captured. See [Data privacy](#data-privacy).                                                 |

> **Don't set the exporter protocol**
> When an endpoint is configured, LiteLLM automatically uses `otlp_http`, which is HTTP with Protobuf encoding. Leave `OTEL_EXPORTER` and `OTEL_EXPORTER_OTLP_PROTOCOL` unset. In particular, don't set them to `grpc` or `otlp_grpc`: the Dynatrace OTLP API doesn't accept gRPC.

LiteLLM also reads its older variable names `OTEL_ENDPOINT` and `OTEL_HEADERS`. If both forms are set, the standard `OTEL_EXPORTER_OTLP_*` variables take precedence.

### Step 4: Start or restart LiteLLM Proxy

Docker example:

```bash
docker run -d --name litellm --restart unless-stopped \
  -p 4000:4000 \
  --env-file .env \
  -v "$PWD/config.yaml:/app/config.yaml:ro" \
  ghcr.io/berriai/litellm:v1.104.3 \
  --config /app/config.yaml --port 4000
```

> **Docker `--env-file` pitfalls**
> 
> - Don't quote values. `docker run --env-file` keeps quotes as part of the value. (Docker Compose `env_file` strips them.)
> - Don't put comments after a value on the same line. They become part of the value.
> - `docker restart` doesn't re-read `--env-file`. After changing environment variables, remove the container and create it again. If you changed only `config.yaml`, a restart is enough.

On Kubernetes, put the token in a Secret, set the variables in the Deployment or Helm values, and mount `config.yaml` from a ConfigMap. The OTel settings are the same in every deployment model.

### Step 5 (optional): Connect client applications for end-to-end traces

LiteLLM continues an incoming W3C `traceparent` header. If the calling application is instrumented with OpenTelemetry, for example with OpenLLMetry (`traceloop-sdk`), the gateway spans become children of the application's spans in one distributed trace.

For this to work, the client's **outgoing HTTP request** must carry `traceparent`:

| Client stack                           | What to enable                                                                                    |
| -------------------------------------- | ------------------------------------------------------------------------------------------------- |
| OpenAI Python SDK v1/v2 (uses `httpx`) | `HTTPXClientInstrumentor().instrument()` from `opentelemetry-instrumentation-httpx`               |
| OpenAI Python SDK v3+ (uses `httpx2`)  | `HTTPX2ClientInstrumentor().instrument()` from `opentelemetry-instrumentation-httpx` **≥ 0.65b0** |
| `requests`-based clients               | `RequestsInstrumentor().instrument()` from `opentelemetry-instrumentation-requests`               |

```python
from opentelemetry.instrumentation.httpx import HTTPX2ClientInstrumentor

HTTPX2ClientInstrumentor().instrument()  # call once at startup, after the OTel SDK is initialized
```

> **LangChain streaming**
> OpenLLMetry's LangChain instrumentation injects `traceparent` only on non-streaming calls (`_generate` / `_agenerate`). Agents that stream, for example LangGraph with `graph.stream(...)`, need the HTTP client instrumentation above. Otherwise, the gateway spans appear as separate traces.

### Step 6: Verify

1. Send a request through the proxy:
   
   ```bash
   curl -s http://localhost:4000/v1/chat/completions \
     -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" \
     -d '{"model":"gpt-5.1","messages":[{"role":"user","content":"Say hi"}]}'
   ```

2. In a Notebook, check that gateway spans arrive and are linked to client traces:
   
   ```
   fetch spans, from:now()-30m
   | filter service.name == "litellm-gateway" and span.name == "Received Proxy Server Request"
   | summarize requests = count(), linked_to_client = countIf(isNotNull(span.parent_id)), p90 = percentile(duration, 90)
   ```
   
   `linked_to_client` equals `requests` when every call arrived with a `traceparent`.

3. Check that the metrics arrive. LiteLLM exports metrics every 5 seconds, so data should show up within a minute or so. In a Notebook, run:
   
   ```
   timeseries tokens = sum(gen_ai.client.token.usage), from:now()-30m
   ```

## Reference: Spans

Each proxied request produces the following spans. Span names come from LiteLLM.

```
Received Proxy Server Request        (server)  ← child of the client span when traceparent is present
├─ auth                              (internal)
├─ proxy_pre_call                    (internal)
├─ router                            (internal)  ← can appear more than once
├─ self                              (internal)
└─ litellm_request                   (internal)  ← GenAI attributes, tokens, cost
   └─ raw_gen_ai_request             (internal)  ← raw provider request payload
```

| Span                            | Kind     | Description                                                                                                                                                  |
| ------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Received Proxy Server Request` | Server   | Entry point for each HTTP request to the proxy. Carries `http.route`, `url.path`, and `http.response.status_code`. Its duration is the full gateway latency. |
| `auth`                          | Internal | API-key or virtual-key authentication.                                                                                                                       |
| `proxy_pre_call`                | Internal | Pre-call hooks, such as adding LiteLLM data to the request.                                                                                                  |
| `router`                        | Internal | Model routing and deployment selection. Emitted more than once per request.                                                                                  |
| `self`                          | Internal | LiteLLM's timing of the upstream API call. `call_type` names the provider function.                                                                          |
| `litellm_request`               | Internal | Main GenAI span with model, provider, usage, cost, and key and team metadata.                                                                                |
| `raw_gen_ai_request`            | Internal | The request as it was sent to the provider (`llm.<provider>.model`, `messages`, `tools`, `stream`).                                                          |

The span names and the queries in this guide assume LiteLLM's defaults. Two settings change them:

- A `generation_name` in the request `metadata` replaces the names `litellm_request` and `raw_gen_ai_request`.
- `OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_latest_experimental` renames `litellm_request` to `{operation} {model}` (for example `chat gpt-5.1`), and writes the provider to `gen_ai.provider.name` instead of `gen_ai.system`.

### Key attributes on `litellm_request`

| Attribute                                                                                                                     | Example              | Description                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------- | -------------------- | -------------------------------------------------------------------------------------------------- |
| `gen_ai.operation.name`                                                                                                       | `acompletion`        | LiteLLM call type                                                                                  |
| `gen_ai.provider.name`, `gen_ai.system`                                                                                       | `azure`              | Provider                                                                                           |
| `gen_ai.request.model`                                                                                                        | `gpt-5.1`            | Model requested by the client (LiteLLM `model_name`)                                               |
| `gen_ai.response.model`                                                                                                       | `gpt-5.1-2025-11-13` | Model version that answered                                                                        |
| `litellm.provider.model`                                                                                                      | `azure/gpt-5.1`      | Upstream deployment                                                                                |
| `litellm.model_group`                                                                                                         | `gpt-5.1`            | Router model group                                                                                 |
| `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.usage.total_tokens`                                        | `340`, `19`, `359`   | Token usage                                                                                        |
| `gen_ai.cost.total_cost`, `gen_ai.cost.input_cost`, `gen_ai.cost.output_cost`                                                 | `0.000615`           | Cost in USD, calculated by LiteLLM                                                                 |
| `gen_ai.response.finish_reasons`                                                                                              | `["tool_calls"]`     | Finish reasons                                                                                     |
| `llm.is_streaming`                                                                                                            | `True`               | Whether the response was streamed                                                                  |
| `litellm.call_id`                                                                                                             | UUID                 | LiteLLM request ID                                                                                 |
| `metadata.user_api_key_hash`, `metadata.user_api_key_alias`, `metadata.user_api_key_team_id`, `metadata.user_api_key_user_id` |                      | Key, team, and user that made the call (used with virtual keys)                                    |
| `metadata.requester_ip_address`                                                                                               | `172.17.0.1`         | Client IP address as seen by the proxy                                                             |
| `hidden_params`                                                                                                               | JSON                 | Provider response metadata, including `api_base`, `response_cost`, and provider rate-limit headers |
| `gen_ai.input.messages`, `gen_ai.output.messages`                                                                             | JSON                 | Prompt and completion content, if content capture is on                                            |

Spans that carry these `gen_ai.*` attributes are recognized as GenAI requests, with provider, model, and service entities, and appear in Dynatrace AI Observability.

### Example: cost, tokens, and provider rate-limit headroom from spans

Azure OpenAI returns rate-limit headers, and LiteLLM records them in `hidden_params`. You can query them without any metric:

```
fetch spans, from:now()-1h
| filter service.name == "litellm-gateway" and span.name == "litellm_request"
| parse hidden_params, "JSON:hp"
| fieldsAdd remaining_tokens = toLong(hp[additional_headers][x_ratelimit_remaining_tokens]),
            limit_tokens     = toLong(hp[additional_headers][x_ratelimit_limit_tokens]),
            region           = hp[additional_headers][`llm_provider-x-ms-region`]
| summarize requests = count(),
            cost_usd = sum(gen_ai.cost.total_cost),
            input_tokens = sum(toLong(gen_ai.usage.input_tokens)),
            output_tokens = sum(toLong(gen_ai.usage.output_tokens)),
            min_remaining_tokens = min(remaining_tokens),
            token_limit = max(limit_tokens),
            by:{gen_ai.provider.name, litellm.provider.model, region}
```

Which rate-limit headers are present depends on the provider.

## Reference: Metrics

With `LITELLM_OTEL_INTEGRATION_ENABLE_METRICS=true` (Step 3), LiteLLM records six histograms:

| Metric key                            | Unit      | Description                                                                                                |
| ------------------------------------- | --------- | ---------------------------------------------------------------------------------------------------------- |
| `gen_ai.client.operation.duration`    | s         | End-to-end duration of the GenAI operation in the gateway. Its count is the number of successful requests. |
| `gen_ai.client.token.usage`           | `{token}` | Tokens per request. Split by `gen_ai.token.type` (`input` / `output`).                                     |
| `gen_ai.usage.cost`                   | USD       | Cost per request, calculated by LiteLLM                                                                    |
| `gen_ai.server.time_to_first_token`   | s         | Time to first token (streaming requests)                                                                   |
| `gen_ai.server.time_per_output_token` | s         | Generation time divided by completion tokens                                                               |
| `gen_ai.client.response.duration`     | s         | Provider API generation time, excluding LiteLLM overhead                                                   |

In Dynatrace, each histogram is stored as `<metric key>` (sum, count, min, max) plus `<metric key>_bucket`, which has an `le` dimension for the bucket boundaries.

### Dimensions

| Dimension                                | Description                                                                           |
| ---------------------------------------- | ------------------------------------------------------------------------------------- |
| `gen_ai.operation.name`                  | Operation (`chat`)                                                                    |
| `gen_ai.system`                          | Provider (for example `azure`)                                                        |
| `gen_ai.request.model`                   | Requested model                                                                       |
| `gen_ai.framework`                       | Always `litellm`                                                                      |
| `gen_ai.token.type`                      | `input` / `output` (token usage only)                                                 |
| `metadata.user_api_key_*`                | Key, team, user, and org identifiers, and the user email (when virtual keys are used) |
| `metadata.requester_ip_address`          | Client IP address                                                                     |
| `service.name`, `deployment.environment` | From `OTEL_SERVICE_NAME` and `OTEL_ENVIRONMENT_NAME`                                  |

### Metric cardinality

By default, LiteLLM also adds `hidden_params` and `metadata.requester_metadata` as metric dimensions. Both contain per-request JSON: provider response headers and IDs, and the `metadata` object the client sends in the request body. As a result, **each request creates a new time series**. Exclude them as shown in [Step 2](#step-2-enable-the-otel-callback-in-litellm):

```yaml
callback_settings:
  otel:
    attributes:
      exclude_list: ["hidden_params", "metadata.requester_metadata"]
```

- To keep only selected dimensions, use `include_list` instead. You can't combine `include_list` and `exclude_list`.
- Allowed names are `gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.system`, `gen_ai.request.model`, `gen_ai.framework`, `hidden_params`, and `metadata.<key>` for LiteLLM's metric metadata keys. LiteLLM rejects unknown names.
- `gen_ai.token.type` can't be filtered.
- The filter applies **only to metrics**. Spans keep all attributes.

Series created before the change stay in Grail until they expire. To exclude them from a chart, add `isNull(hidden_params)` to the `timeseries` filter.

## Data privacy

By default (`SPAN_AND_EVENT`), LiteLLM's OTel spans contain prompt and completion content (`gen_ai.input.messages`, `gen_ai.output.messages`, `raw_gen_ai_request` payloads, tool definitions). Content is also emitted as OTel events, but only if events are enabled. Spans also carry key, team, and user metadata, including the user email when you use virtual keys. Metrics carry the same identifiers as dimensions, plus the client IP address. To remove them from metrics, add them to `exclude_list` (see [Metric cardinality](#metric-cardinality)).

| Goal                                               | Setting                                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Don't capture any message content                  | `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=NO_CONTENT`                             |
| Content on spans only, or as events only           | `SPAN_ONLY` / `EVENT_ONLY` (events also need `LITELLM_OTEL_INTEGRATION_ENABLE_EVENTS=true`) |
| Global switch for all LiteLLM logging integrations | `litellm_settings: turn_off_message_logging: true`                                          |
| Remove or mask attributes at ingest                | A Dynatrace OpenPipeline processing rule on the spans pipeline                              |

LiteLLM strips the client's `Authorization` header before it logs request metadata. Review `metadata.requester_metadata` (the client's request-body `metadata`) and `hidden_params` (provider response headers) for any other values that you don't want to store.

## Limitations

- **Metrics cover successful requests only.** LiteLLM records the histograms on success. To count failures, use span status (`span.status_code == "error"`) or `http.response.status_code` on `Received Proxy Server Request`.
- **No deployment health or router metrics.** Deployment state, cooldowns, fallbacks, and remaining rate limits are available only through LiteLLM's Prometheus metrics. See [Roadmap](#roadmap). Provider rate-limit headers are available on spans.
- **Gateway overhead is not a metric.** Derive it from spans: `Received Proxy Server Request` duration minus `raw_gen_ai_request` duration.
- **Export interval.** LiteLLM exports metrics every 5 seconds. This interval isn't configurable through environment variables.
- **LiteLLM's next-generation OTel adapter** (`LITELLM_OTEL_V2`) has not been validated with these instructions.

## Troubleshooting

| Symptom                                                      | Likely cause                                                                                                                   | Fix                                                                                                                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| No spans arrive, LiteLLM logs `401` / `403`                  | Not a platform token, wrong header prefix, or a missing scope                                                                  | Use a platform token (`dt0s16.`) with the `Bearer` prefix. Check the scopes.                                                                         |
| No spans arrive, LiteLLM logs `404`                          | Wrong host or path in the endpoint                                                                                             | Set `OTEL_EXPORTER_OTLP_ENDPOINT` to `https://{your-environment-id}.live.dynatrace.com/api/v2/otlp`                                                  |
| No spans arrive, no errors in the log                        | Exporter fell back to the console, for example because the endpoint variable isn't set or `OTEL_EXPORTER` has an unknown value | Check the variables with `docker inspect litellm`. Unset `OTEL_EXPORTER` and `OTEL_EXPORTER_OTLP_PROTOCOL`.                                          |
| Spans arrive, metrics don't                                  | `LITELLM_OTEL_INTEGRATION_ENABLE_METRICS` missing, metrics scope missing, or cumulative temporality                            | Set `LITELLM_OTEL_INTEGRATION_ENABLE_METRICS=true` and `OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE=DELTA`. Add `openpipeline:metrics:ingest`. |
| Upstream calls fail after moving the configuration to Docker | Quoted values in `--env-file`                                                                                                  | Remove the quotes                                                                                                                                    |
| New variables have no effect                                 | Container was restarted, not recreated                                                                                         | Run `docker rm -f litellm`, then `docker run` again.                                                                                                 |
| Gateway spans are separate traces                            | Client doesn't send `traceparent`                                                                                              | Instrument the client's HTTP library. See [Step 5](#step-5-optional-connect-client-applications-for-end-to-end-traces).                              |
| One time series per request                                  | `hidden_params` / `requester_metadata` used as dimensions                                                                      | Add `exclude_list`. See [Metric cardinality](#metric-cardinality).                                                                                   |

To see exporter errors, run:

```bash
docker logs litellm 2>&1 | grep -i -E "otel|opentelemetry|export" | grep -i -E "error|fail|40[0-9]"
```



### Related topics

- [OTLP API](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/otlp-api)
- [About OTLP metrics ingest (delta temporality)](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/otlp-api/ingest-otlp-metrics/about-metrics-ingest)
- [Get started with OpenLLMetry and AI Observability](https://docs.dynatrace.com/docs/observe/dynatrace-for-ai-observability/get-started/openllmetry)
- [LiteLLM: OpenTelemetry integration](https://docs.litellm.ai/docs/observability/opentelemetry_integration)
- [LiteLLM: Prometheus metrics](https://docs.litellm.ai/docs/proxy/prometheus)
