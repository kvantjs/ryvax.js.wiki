# Ryvax.js Wiki

Welcome to the official knowledge base for **Ryvax.js**, a React-first full-stack TypeScript framework for production applications.

Ryvax.js brings routing, rendering, APIs, request lifecycle control, platform contracts, diagnostics, and deployment adapters together while keeping provider ownership explicit.

## Start here

- [[Getting Started]] — Install Ryvax.js and create your first application.
- [[Architecture]] — Understand the runtime boundaries and compilation model.
- [[Routing and Rendering]] — Build pages, route handlers, SSR, SSG, and streaming experiences.
- [[Platform Capabilities]] — Add authentication, SQL, caching, jobs, storage, and observability.
- [[AI and Agents]] — Design controlled streaming and AI workflows.
- [[Deployment and Operations]] — Validate, deploy, monitor, and recover production systems.

## What Ryvax.js provides

| Area | Core capability |
| --- | --- |
| Application model | File-based routes, App Router conventions, layouts, boundaries, and typed route manifests. |
| React delivery | SSR, SSG, hydration, HTML streaming, client navigation, and an experimental RSC track. |
| HTTP platform | Typed handlers, JSON and stream responses, safe HEAD and OPTIONS behavior, deadlines, cancellation, and bounded bodies. |
| Data and identity | Provider-neutral SQL, storage, cache, jobs, sessions, authorization, and resilience contracts. |
| Developer experience | `create-ryvax-app`, `ryvax doctor`, route inspection, bundle analysis, benchmarks, and migration scaffolding. |
| Production | Node output, Docker, Vercel, Netlify, and explicit runtime capability boundaries. |

## Project principles

1. **Explicit ownership.** Framework lifecycle behavior and application policy should remain distinguishable.
2. **Portable providers.** Database, identity, cache, queue, storage, metrics, and hosting integrations should remain replaceable.
3. **Bounded work.** Requests, streams, retries, jobs, and upstream calls should have clear limits and cancellation behavior.
4. **Evidence over promises.** Compatibility and performance claims should be backed by tests, fixtures, and reproducible measurements.

## Official resources

- [Ryvax.js repository](https://github.com/kvantjs/ryvax.js)
- [Ryvax.js documentation](https://dryvax.kvant.sbs)
- [npm package](https://www.npmjs.com/package/@kvantjs/ryvax.js)
- [Changelog](https://github.com/kvantjs/ryvax.js/blob/main/CHANGELOG.md)
- [Security policy](https://github.com/kvantjs/ryvax.js/blob/main/SECURITY.md)
- [Contribution guide](https://github.com/kvantjs/ryvax.js/blob/main/CONTRIBUTING.md)

## Current release

The current package line is **2.3.x**. Consult the changelog and compatibility guide before upgrading production applications.

> This Wiki is a concise operational companion. The reference documentation remains the authoritative source for exact API contracts.