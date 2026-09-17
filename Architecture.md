# Architecture

Ryvax.js is organized around explicit boundaries between discovery, compilation, request execution, rendering, and deployment. The framework is React-first, but the runtime is not limited to a UI renderer: it also owns HTTP contracts, lifecycle signals, diagnostics, and portable output.

## Execution model

```text
source files
    ↓
route and action discovery
    ↓
project graph and boundary diagnostics
    ↓
route bundles and deployment artifacts
    ↓
request context
    ↓
handler, loader, action, or renderer
    ↓
HTTP response or streamed response
```

The compiler should produce deterministic route metadata. The server should create a request-scoped context with parameters, headers, body state, environment access, runtime information, an abort signal, and deadline information.

## Ownership boundaries

| Boundary | Framework responsibility | Application responsibility |
| --- | --- | --- |
| Routing | Discover files and order routes deterministically. | Choose resource names and domain behavior. |
| Rendering | Invoke React rendering and streaming primitives. | Build components, data loaders, and error presentation. |
| HTTP | Normalize methods, status codes, headers, and body handling. | Validate domain input and select business responses. |
| Data | Expose provider-neutral contracts and lifecycle hooks. | Own queries, transactions, schema policy, and credentials. |
| Deployment | Produce compatible artifacts and capability diagnostics. | Select infrastructure, scale settings, and operational policy. |

## Server and client boundaries

Client code must not import server-only modules, private environment variables, database clients, or process-only APIs. Ryvax diagnostics inspect transitive local imports so an indirect boundary violation is reported before deployment.

When a module is intended for the browser, keep its dependencies browser-safe. When a module owns secrets or privileged data, keep it on the server and expose only the minimum serializable result.

## Request lifecycle

A request enters the server, receives a request ID and deadline, is parsed under configured body limits, passes through middleware, reaches a route or action, and returns a response. Abort propagation should be honored by database calls, upstream fetches, streams, and long-running application work.

## Runtime capability

Node and Edge are different capability sets. Filesystem access, process signals, native modules, persistent sockets, and certain database drivers may require Node. An adapter should declare its requirements rather than silently assuming that every host provides the same semantics.

## Design rule

The strongest Ryvax applications are explicit about what is portable, what is platform-specific, what is cancellable, and what can be retried safely.
