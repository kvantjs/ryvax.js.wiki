# AI and Agents

Ryvax.js can host AI-enabled routes and agent workflows, but provider credentials, model policy, evaluation, and data governance remain application responsibilities.

## A safe AI boundary

Keep model calls on the server when they require secrets or privileged tools. Accept a validated input shape, attach identity and tenant context explicitly, enforce token and time budgets, and return a stable streaming or JSON contract.

```text
client request
    ↓
validation and authorization
    ↓
agent policy and tool selection
    ↓
model or upstream provider
    ↓
bounded stream / result
    ↓
evaluation, audit, and durable state
```

## Streaming design

SSE is useful for incremental text and progress events. Define event names, payload schemas, terminal behavior, reconnect policy, and cancellation. A disconnected browser must not leave an unbounded model request or tool execution running.

## Tools and permissions

Treat every tool as a privileged capability. Validate arguments, restrict network destinations, apply timeouts, record the actor and request ID, and separate read-only tools from mutations. Do not allow model output to bypass authorization or database constraints.

## Durable agent work

If an agent task can outlive a request, move it to a bounded job workflow. Store status, idempotency information, attempts, and a safe summary of outputs. The request should return a task identifier or a partial result rather than pretending the work is synchronous.

## Evaluation

Measure more than generated text. Record latency, cancellation rate, tool errors, schema-validity rate, cost or token usage where available, and task-level success criteria. Maintain representative fixtures and regression cases without placing private user data into tests.

## Operational checklist

- Keep provider keys server-side.
- Enforce request and response limits.
- Redact secrets and sensitive prompts from logs.
- Make model fallback explicit and observable.
- Version prompts and tool schemas.
- Define retention and deletion policy for conversation data.
