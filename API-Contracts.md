# API Contracts

Ryvax route handlers should make HTTP behavior predictable for clients, proxies, tests, and operators. A route is more than a function that returns JSON: method behavior, status, headers, body limits, cancellation, and failure semantics are part of the contract.

## Method behavior

Export named handlers for the methods a route supports. Unsupported methods should produce a clear `405 Method Not Allowed` response where appropriate. `OPTIONS` should describe allowed methods, and `HEAD` should preserve the metadata semantics of `GET` without sending a response body.

## Input handling

Set explicit request body limits. Malformed JSON should be rejected with a stable `400` response rather than becoming an ambiguous server error. Validate types, ranges, required fields, and authorization context before domain work begins.

## Response categories

| Situation | Expected behavior |
| --- | --- |
| Successful resource | Return a documented `2xx` status and stable representation. |
| Invalid input | Return `400` with safe field-level information. |
| Missing identity | Return `401` without leaking protected-resource details. |
| Policy denial | Return `403` when identity exists but policy rejects the action. |
| Missing resource | Return `404` without revealing sensitive existence information. |
| Unsupported method | Return `405` and an `Allow` header when applicable. |
| Upstream failure | Map the failure deliberately and preserve a request ID for diagnosis. |

## Cancellation and deadlines

A handler should stop expensive work when the request aborts or its deadline expires. Pass the request signal to upstream fetches and database operations that support it. If a library cannot cancel, bound the operation and avoid retaining state after the response closes.

## Streaming responses

For SSE or byte streams, set `Content-Type`, disable unsafe transformation, flush headers when supported, emit a terminal event or close signal, and handle client disconnects. Do not place credentials in event payloads.

## Testing contract behavior

Test the status code, headers, body shape, malformed input, unsupported methods, cancellation, and error path. A happy-path request alone does not prove an HTTP contract.
