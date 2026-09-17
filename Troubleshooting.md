# Troubleshooting

## The route is not in the manifest

Run `npx ryvax generate` and then `npx ryvax routes --json`. Check the filename, route directory, route group, and whether the file uses a supported convention. Remove stale generated output before comparing results.

## A client boundary imports a server module

Trace the local import graph from the client entry. Move database, filesystem, process, secret, and privileged provider code behind a server route or server-only module. Return a serializable result instead of importing the server dependency into the client.

## Static export fails for a dynamic route

Provide a finite `generateStaticParams` source or change the route to a request-time rendering mode. Static generation cannot invent a complete set of dynamic parameters.

## Streaming stops early

Check abort handling, response headers, proxy transformation, upstream timeouts, and whether the producer closes the stream after an error. Capture a request ID and test with a direct client that does not buffer output.

## Readiness is unhealthy

Inspect the structured dependency report rather than only the HTTP status. Verify credentials, network access, migration state, pool limits, and the configured deadline. Keep liveness independent from dependency readiness.

## Build output differs between environments

Pin the runtime and lockfile, run a clean install, inspect the selected builder, and compare route and bundle diagnostics. Avoid depending on undeclared files or local filesystem state.

## A retry makes an incident worse

Confirm the operation is idempotent, add a bounded retry count and jitter, and use a circuit breaker for repeated upstream failure. Mutations should have an idempotency key or durable deduplication strategy.
