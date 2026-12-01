# Kong AI Gateway monitoring & observability

Monitor Kong AI Gateway with OpenTelemetry. Kong sends traces and logs straight to Dynatrace, with no agent or Collector in between.

## Overview

[Kong AI Gateway](https://developer.konghq.com/ai-gateway/) puts one API in front of LLM providers such as Azure OpenAI, OpenAI, AWS Bedrock, and Anthropic. You manage it from Kong Konnect. Kong has a built-in OpenTelemetry exporter. You turn it on with an **OpenTelemetry policy** and point it at the Dynatrace OTLP API.

With this integration, you can:

- **Trace requests end to end.** Follow each request from your application, through Kong, to the LLM provider in one distributed trace.
- **Analyze GenAI calls.** Kong creates a `chat <model>` span for each LLM call. The span holds the provider, the requested and responding model, input and output tokens, and the finish reason.
- **Troubleshoot with access logs.** Kong sends one access log record per request, with the AI target, latencies, and sizes. Each record links to its trace.
- **Watch gateway health.** Kong runtime metrics (`kong.nginx.*`, `kong.memory.*`, `kong.cp.connection.status`) and runtime logs show how the data plane is doing.

```
 Your application  ── HTTP + traceparent ──►  Kong AI Gateway  ──────►  LLM provider
        │                                          │
        │ OTLP/HTTP (optional)                     │ OTLP/HTTP (OpenTelemetry policy)
        ▼                                          ▼
 ┌─────────────────────────────────────────────────────────────────────┐
 │  Dynatrace OTLP API   https://{your-environment-id}.live.dynatrace.com/api/v2/otlp │
 └─────────────────────────────────────────────────────────────────────┘
```

![Kong AI Gateway traces in Dynatrace AI Observability](kongai.webp)



> This page assumes you already run a Kong AI Gateway data plane connected to Konnect, with at least one provider and model set up. It covers only the telemetry setup.

## Prerequisites

- A Dynatrace SaaS environment
- Kong AI Gateway 2.x managed from Konnect, with a data plane that you can redeploy. Tested with Kong AI Gateway **2.3.0** (`kong/kong-ai-gateway:2.3.0-distroless`).
- Outbound HTTPS (port 443) from the data plane to your Dynatrace environment. See [Network and connectivity](#network-and-connectivity).

## Get started

### 1. Create a platform token

1. In Dynatrace, go to **My platform tokens** and select **Generate token**.

2. Add these scopes:
   
   | Scope                         | Needed for                   |
   | ----------------------------- | ---------------------------- |
   | `openpipeline:traces:ingest`  | Traces                       |
   | `openpipeline:logs:ingest`    | Runtime logs and access logs |
   | `openpipeline:metrics:ingest` | Metrics                      |

3. Copy the token (`dt0s16.…`) and store it in a secret store. Dynatrace shows it only once. You need it in step 3.

Kong sends the token in the header `Authorization: Bearer <token>`.

### 2. Turn on tracing on the data plane

Kong creates spans only when tracing is on in the data plane process. The OpenTelemetry policy alone isn't enough. Konnect can't change these settings for you, so set them where you run the data plane, and then redeploy it.

| Environment variable                      | Value | Why                                                                                                                                                                            |
| ----------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `KONG_TRACING_INSTRUMENTATIONS`           | `all` | Turns on span creation                                                                                                                                                         |
| `KONG_TRACING_SAMPLING_RATE`              | `1.0` | Records every request. Lower it for high traffic, for example `0.1` for 10%.                                                                                                   |
| `KONG_NGINX_HTTP_CLIENT_BODY_BUFFER_SIZE` | `10m` | Recommended. Kong's default buffer is 8 KB. Larger requests, such as agent prompts with tool definitions, spill to a temporary file, and those requests get **no GenAI span**. |

**Docker:** Add the variables to your `docker run` command, and then recreate the container. `docker restart` doesn't pick up new variables.

```bash
docker run -d --name kong-ai-gateway \
  -e "KONG_TRACING_INSTRUMENTATIONS=all" \
  -e "KONG_TRACING_SAMPLING_RATE=1.0" \
  -e "KONG_NGINX_HTTP_CLIENT_BODY_BUFFER_SIZE=10m" \
  ...   # the rest of your existing command
```

**Kubernetes (Helm):** Add the settings under `env` in your `values.yaml`. The chart adds the `KONG_` prefix.

```yaml
env:
  tracing_instrumentations: all
  tracing_sampling_rate: 1.0
  nginx_http_client_body_buffer_size: 10m
```

When the data plane is back, check that Konnect shows it as **Connected** and **In sync**.

### 3. Create the OpenTelemetry policy

In Konnect, open your AI gateway and go to **Policies** > **New policy** > **OpenTelemetry**. Make it global to cover all models, or attach it to specific models.

| Field                | Value                                                                        |
| -------------------- | ---------------------------------------------------------------------------- |
| Traces endpoint      | `https://{your-environment-id}.live.dynatrace.com/api/v2/otlp/v1/traces`     |
| Logs endpoint        | `https://{your-environment-id}.live.dynatrace.com/api/v2/otlp/v1/logs`       |
| Access logs endpoint | `https://{your-environment-id}.live.dynatrace.com/api/v2/otlp/v1/logs`       |
| Headers              | `Authorization` = `Bearer {your-platform-token}`                             |
| Resource attributes  | `service.name` = `kong-ai-gateway`, or any name you want to see in Dynatrace |
| Propagation: extract | `w3c`                                                                        |
| Propagation: inject  | `w3c`                                                                        |
| Sampling rate        | `1`                                                                          |
| Metrics endpoint     | Leave empty, or see [Metrics](#metrics)                                      |

- **Use the full signal path.** Kong doesn't add `/v1/traces` or `/v1/logs` for you, unlike OpenTelemetry SDKs. Without the path, Dynatrace returns `404`.
- **Keep `extract` set to `w3c`.** Without it, Kong starts a new trace for every request, and its spans don't join your application's trace.
- Kong exports OTLP over HTTP with binary Protobuf, which is the format Dynatrace accepts. You don't need to set a protocol.

Konnect pushes the policy to the data plane within a few seconds. You don't need to restart the data plane.

### 4. Optional: Connect your applications

If your application is instrumented with OpenTelemetry, Kong continues its trace. Your application's spans and Kong's spans then appear in one distributed trace.

For this, the application's outgoing HTTP calls must carry the W3C `traceparent` header. Turn on the HTTP client instrumentation that matches your client:

| Client                            | Instrumentation                                                                                      |
| --------------------------------- | ---------------------------------------------------------------------------------------------------- |
| OpenAI Python SDK v1/v2 (`httpx`) | `HTTPXClientInstrumentor().instrument()` from `opentelemetry-instrumentation-httpx`                  |
| OpenAI Python SDK v3+ (`httpx2`)  | `HTTPX2ClientInstrumentor().instrument()` from `opentelemetry-instrumentation-httpx` 0.65b0 or later |
| `requests`-based clients          | `RequestsInstrumentor().instrument()` from `opentelemetry-instrumentation-requests`                  |

OpenLLMetry (`traceloop-sdk`) with the HTTPX instrumentation injects `traceparent` for you.

## Verify the setup

### 1. Test the token and network path

Run this from the data plane host, or from any machine on the same network:

```bash
curl -i -X POST "https://{your-environment-id}.live.dynatrace.com/api/v2/otlp/v1/traces" \
  -H "Authorization: Bearer {your-platform-token}" \
  -H "Content-Type: application/x-protobuf" \
  --data-binary ''
```

| Response                                          | Meaning                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `200` or `400`                                    | Network path and token are fine. `400` only means the test payload is empty.           |
| `401`                                             | The token is wrong or expired, or it belongs to another environment                    |
| `403`                                             | The token is missing a scope. Repeat the test with `/v1/logs` to check the logs scope. |
| `404`                                             | Wrong URL. Check the environment ID and the path.                                      |
| Timeout, `Could not resolve host`, or a TLS error | Network problem. See [Network and connectivity](#network-and-connectivity).            |

The Kong AI Gateway image is distroless and has no shell or `curl`. To test from the container's own network, run `curl` in a helper container that shares it:

```bash
docker run --rm --network container:kong-ai-gateway curlimages/curl \
  -s -o /dev/null -w "%{http_code}\n" -X POST \
  "https://{your-environment-id}.live.dynatrace.com/api/v2/otlp/v1/traces" \
  -H "Authorization: Bearer {your-platform-token}" \
  -H "Content-Type: application/x-protobuf" --data-binary ''
```

### 2. Send a request through Kong

Use your own route path and model alias:

```bash
curl -s http://{kong-host}:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"{your-model-alias}","messages":[{"role":"user","content":"Say hi"}]}'
```

If your model uses an auth strategy, add the header it expects, such as your API key.

### 3. Check the data in Dynatrace

Open a Notebook and run these queries. Data usually appears within a minute.

**Kong GenAI spans**

```
fetch spans, from: now() - 30m
| filter service.name == "kong-ai-gateway" and startsWith(span.name, "chat")
| fields start_time, trace.id, gen_ai.provider.name, gen_ai.request.model, gen_ai.response.model,
         gen_ai.usage.input_tokens, gen_ai.usage.output_tokens, gen_ai.response.finish_reasons
| sort start_time desc
```

**Kong access logs**

```
fetch logs, from: now() - 30m
| filter service.name == "kong-ai-gateway" and log.type == "access"
| fields timestamp, trace_id, kong.gen_ai.proxy.tried_targets.1.provider,
         kong.gen_ai.proxy.tried_targets.1.model, kong.latency.total, kong.latency.upstream,
         http.request.size, http.response.size
| sort timestamp desc
```

**Application and Kong in the same trace** (only if you did [step 4](#4-optional-connect-your-applications))

```
fetch spans, from: now() - 30m
| summarize services = collectDistinct(service.name), by: {trace.id}
| filter in("kong-ai-gateway", services) and arraySize(services) > 1
```

## What you get

### Traces

| Span                       | What it shows                                                                                                                                                                            |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kong` and its child spans | The request through the gateway: routing, upstream call, and HTTP status                                                                                                                 |
| `chat <model>`             | The GenAI call: `gen_ai.provider.name`, `gen_ai.request.model`, `gen_ai.response.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, and `gen_ai.response.finish_reasons` |

### Logs

| Log          | How to find it         | What it contains                                                                                                                             |
| ------------ | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Access logs  | `log.type == "access"` | One record per request, with the AI provider and model, total and upstream latency, request and response sizes, and `trace_id` and `span_id` |
| Runtime logs | `log.type == "error"`  | Kong's process logs. They are sparse, because Kong logs at the `notice` level by default.                                                    |

Kong replaces provider credentials in access logs with `REDACTED`, for example `http.request.header.api-key`. Access logs don't contain token counts. Get those from the `chat <model>` spans.

### Metrics

If you set the policy's **Metrics endpoint** to `https://{your-environment-id}.live.dynatrace.com/api/v2/otlp/v1/metrics`, Kong's **gauge** metrics arrive in Dynatrace, such as `kong.nginx.*`, `kong.memory.*`, and `kong.cp.connection.status`.

Kong's GenAI metrics (`gen_ai.client.token.usage`, `gen_ai.client.operation.duration`, `kong.gen_ai.llm.cost`, and others) are counters and histograms with cumulative temporality. Kong has no option to export them as delta, and Dynatrace ingests counters and histograms only as delta. Dynatrace drops them and still returns `200`, so Kong logs no error.

To get GenAI metrics, send them through an [OpenTelemetry Collector](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector) with the `cumulativetodelta` processor. Point the policy's **Metrics endpoint** at the Collector, for example `http://otel-collector:4318/v1/metrics`. Until then, the `chat <model>` spans give you tokens per request.

## Network and connectivity

Kong exports from the **data plane**, not from Konnect. Every data plane node needs its own path to Dynatrace.

| Requirement        | Details                                                                                                                                                                                                     |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Outbound HTTPS     | TCP 443 from each data plane node to `{your-environment-id}.live.dynatrace.com`. Allow it in firewalls, security groups, and Kubernetes `NetworkPolicy` egress rules.                                       |
| DNS                | The data plane must resolve your Dynatrace host. If you set `KONG_DNS_RESOLVER`, that resolver must also resolve public names.                                                                              |
| TLS inspection     | If a proxy re-signs TLS traffic, Kong rejects the certificate. Add your corporate CA with `KONG_LUA_SSL_TRUSTED_CERTIFICATE=system,/path/to/corporate-ca.pem` and mount the file into the container.        |
| Egress proxy       | If the data plane can reach the internet only through an HTTP proxy, send the telemetry to something inside your network that can reach Dynatrace: an Environment ActiveGate or an OpenTelemetry Collector. |
| No internet access | Use an Environment ActiveGate. Replace the base URL in the policy with `https://{your-activegate-domain}:9999/e/{your-environment-id}/api/v2/otlp` and keep the signal paths.                               |

## Limitations

These limitations apply to Kong AI Gateway 2.3.0:

- **GenAI spans are missing for many streamed tool-calling requests.** Plain chat requests always get a `chat <model>` span, streamed or not. Requests whose streamed response contains tool calls, or whose request carries tool results, often get no GenAI span, or one without output tokens. Kong logs no error. The `kong` request spans and the end-to-end trace are still complete.
- **Streamed requests arrive late.** Kong exports the spans when the stream ends, so they can reach Dynatrace up to about a minute later.
- **GenAI metrics need a Collector.** See [Metrics](#metrics).

## Troubleshooting

| Symptom                                                                | Fix                                                                                                                                                                                        |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| No Kong spans at all                                                   | Check that `KONG_TRACING_INSTRUMENTATIONS` and `KONG_TRACING_SAMPLING_RATE` are set on the running container: `docker inspect kong-ai-gateway`. Recreate the container after you add them. |
| No data, and the Kong log shows `401` or `403`                         | Use a platform token (`dt0s16.…`) with the `Bearer ` prefix and all three ingest scopes. Test it as in [Verify the setup](#1-test-the-token-and-network-path).                             |
| No data, and the Kong log shows `404`                                  | Add the full signal path (`/v1/traces`, `/v1/logs`) to each endpoint.                                                                                                                      |
| No data, and the Kong log shows a timeout, a DNS error, or a TLS error | See [Network and connectivity](#network-and-connectivity).                                                                                                                                 |
| Traces arrive, but logs don't                                          | Check the `openpipeline:logs:ingest` scope and the logs endpoints in the policy.                                                                                                           |
| Kong spans aren't part of the application's trace                      | Set propagation **extract** to `w3c`, and turn on HTTP client instrumentation in your application. See [step 4](#4-optional-connect-your-applications).                                    |
| Few or no GenAI spans for large requests                               | Kong logs `a client request body is buffered to a temporary file`. Raise `KONG_NGINX_HTTP_CLIENT_BODY_BUFFER_SIZE`. See [step 2](#2-turn-on-tracing-on-the-data-plane).                    |
| Gauge metrics arrive, but GenAI metrics don't                          | Expected. See [Metrics](#metrics).                                                                                                                                                         |
| Policy changes have no effect                                          | Check in Konnect that the data plane is **In sync** and that the policy is global or attached to the model you call.                                                                       |

To find exporter errors, check the data plane logs:

```bash
docker logs kong-ai-gateway 2>&1 | grep -i -E "opentelemetry|otlp|export" | grep -i -E "error|fail|40[0-9]|timeout"
```

On Kubernetes, use `kubectl logs <data-plane-pod>` with the same filter.

## Related topics

- [OTLP API](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/otlp-api)
- [Dynatrace OpenTelemetry Collector](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector)
- [AI Observability app](https://docs.dynatrace.com/docs/shortlink/app-ai-observability)
- [Kong AI Gateway documentation](https://developer.konghq.com/ai-gateway/)
