# Deployment and Operations

A production deployment is a verified artifact plus an explicit runtime contract. Ryvax.js can produce portable Node output and includes adapter paths for Docker, Vercel Build Output, Netlify functions, and Edge capabilities where the application fits the runtime.

## Release pipeline

A practical pipeline is:

```bash
npm ci
npm run typecheck
npm test
npm run build
npm pack --dry-run
npm audit --audit-level=high
```

Inspect the package contents and run a clean consumer import before publishing. Release workflows should publish from a protected tag and record provenance where the registry supports it.

## Environment configuration

Build-time configuration and runtime secrets have different ownership. Never bake private keys into client bundles or static artifacts. Validate required variables at startup and fail with an actionable message before accepting traffic.

## Health and rollout

Expose liveness and readiness separately. During rollout, wait for readiness before routing traffic. Use gradual deployment, observe error rate and latency, and retain a rollback artifact.

## Platform selection

| Target | Suitable when | Verify |
| --- | --- | --- |
| Node server | Long-lived process, custom networking, or broad Node APIs. | Signals, memory, concurrency, and graceful shutdown. |
| Docker | Reproducible image and infrastructure-controlled runtime. | Health probe, filesystem, user, and resource limits. |
| Vercel | Application fits the Build Output and function capability model. | Region, duration, streaming, and filesystem semantics. |
| Netlify | Routes fit the Node Function and static output model. | Function limits, background work, and asset behavior. |
| Edge | Code is compatible with the restricted runtime. | APIs, package compatibility, CPU, and data access. |

## Shutdown and recovery

Drain new work, stop accepting new requests when required, allow bounded in-flight work to finish, close queues and database pools, and exit within a configured deadline. A shutdown that waits forever is an availability bug.

## Incident notes

Record the request ID, release identifier, route, dependency signal, timeline, mitigation, and follow-up. Avoid placing credentials or raw personal data in incident artifacts.
