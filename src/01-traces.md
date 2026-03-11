# Traces

---

## What is Traces

- Observability
  - Logs
  - Metrics
  - **Traces**

- Traces record the end-to-end path of one request across multiple components.

---

## Why Tracing

- A user says "this action is slow", but metrics only show averages
- Logs show isolated events, but not the full request path
- You need to know which step was slow or failed across multiple components

---

## Concepts (OTel Traces)

- Trace
  - One end-to-end operation
  - Example: one user click to final UI update
- Span
  - One unit of work inside a trace
  - Example: HTTP request, DB query, external API call
- Parent / child spans
  - Show how work is broken down across components

---

## Example - Authgear Login

![dataflow](../assets/02_flow_diagram.svg)

---

## Implementation - Frontend

- Create a span around meaningful user actions
- Propagate trace context on outgoing HTTP requests
- `@opentelemetry/instrumentation-fetch` can do this automatically

```typescript
import { trace, SpanStatusCode } from "@opentelemetry/api";

const tracer = trace.getTracer("frontend", "1.0.0");

async function onSubmit() {
  return tracer.startActiveSpan("submit login form", async (span) => {
    try {
      const response = await fetch("/login", { method: "POST" });
      return response;
    } catch (err) {
      span.setStatus({
        code: SpanStatusCode.ERROR,
        message: err instanceof Error ? err.message : String(err),
      });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

---

## Implementation - Backend

- Start a span for each incoming request

Example of create a span per request:

```golang
import (
	"net/http"
	"go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp"
)

func WithTracing(path string) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			otelhttp.NewHandler(next, path).ServeHTTP(w, r)
		})
	}
}
```

- Add child spans for important internal work
  - Database queries
  - External HTTP calls

- `authgear-server` SQL span example:
  https://github.com/authgear/authgear-server/blob/b175efdf7bd2766686f07c391cc60ac27350872c/pkg/lib/infra/db/sql_executor.go#L35

---

## What To Instrument

- Incoming HTTP requests
- Database queries
- External service calls
- Background jobs

Avoid:

- Creating spans for every tiny function
- Recording sensitive payloads in span attributes

---

## Data Flow

![dataflow](../assets/01_dataflow.svg)

- App exports traces via OTLP
- Collector receives spans, can sample them, then exports them
- Tempo stores the exported traces

Tempo:

https://grafana.com/docs/tempo/latest/

---

## OpenTelemetry Collector - Tail Sampling

Example config:

Keep 100% of error traces.
Keep 5% of normal traces.

```yaml
processors:
  tail_sampling:
    decision_wait: 1m # The time we wait until decision
    policies: # After 1 minute, evalute policies one by one
    - name: error-traces # If ERROR, keep
      type: status_code
      status_code:
        status_codes:
        - ERROR
    - name: probabilistic # If not ERROR, keep 5%
      type: probabilistic
      probabilistic:
        sampling_percentage: 5
```

- Reference https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md
- Example https://github.com/authgear/authgear-deploy-pandawork/blob/master/authgear-deploy/templates/observability-otel-collector.yaml#L33-L60
---

## Tempo

- Example: https://github.com/authgear/authgear-server/blob/main/tempo-config.yaml

Configurations you might need to adjust:

```yaml
compactor:
  compaction:
    block_retention: 168h # How long your data will be kept

storage:
  trace:
    backend: local # Where your data is saved
    local:
      path: /tmp/tempo/traces
    wal:
      path: /tmp/tempo/wal
```

- compactor.compaction.block_retention: How long your data will be kept
- storage: The storage backend. `local` means store as files in FS.

Doc: https://grafana.com/docs/tempo/latest/configuration/

---

## END
