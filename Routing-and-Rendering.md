# Routing and Rendering

Ryvax.js supports a compatibility-oriented `pages/` router and an App Router-style `app/` model. Both compile into a deterministic route manifest that can be inspected before the server starts.

## Pages router

The pages model is useful for incremental adoption and straightforward page or API files. Dynamic segments and catch-all routes are represented in the generated manifest and ordered by specificity.

## App Router model

The App Router recognizes conventions such as:

- `page.tsx` for a page boundary;
- `route.ts` for an HTTP route handler;
- `layout.tsx` for persistent nested layout composition;
- `loading.tsx` for loading presentation;
- `error.tsx` and `not-found.tsx` for recovery boundaries;
- `forbidden.tsx` and `unauthorized.tsx` for policy failures;
- route groups and optional catch-all segments;
- `generateStaticParams` for static generation of dynamic paths.

## Rendering modes

### SSR

Server-side rendering produces HTML for a request. It is appropriate when the response depends on request identity, headers, fresh data, or server-only policy. Avoid serializing secrets or privileged records into the HTML payload.

### SSG

Static generation produces deployable files for content that can be resolved ahead of time. Dynamic static routes need a finite parameter source. A static export should not silently depend on a request-only value.

### Streaming

Streaming sends meaningful output as it becomes available. Set correct content type and cache headers, propagate abort signals, and close the stream on downstream failure. Backpressure is part of the design: do not enqueue unbounded output because a consumer is slow.

## Client navigation

The client package provides navigation and hydration helpers. Treat navigation as an enhancement, not as the only way to access a resource. Links should retain a usable server-rendered fallback and accessible focus behavior.

## Route inspection

```bash
npx ryvax routes
npx ryvax routes --json
npx ryvax inspect --json
```

Use route inspection in code review and CI to detect accidental route changes, missing boundaries, or unexpected dynamic behavior.
