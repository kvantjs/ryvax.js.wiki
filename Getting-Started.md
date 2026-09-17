# Getting Started

This guide takes a new project from installation to a verified production build. Ryvax.js targets Node.js 20 or newer and uses TypeScript as the primary application language.

## Prerequisites

- Node.js `>=20`
- npm or another compatible package manager
- A TypeScript project or permission to create one
- A deployment target with a documented Node.js or static capability

## Install the package

```bash
npm install @kvantjs/ryvax.js react react-dom
```

For a new project, use the scaffold command when you want the framework to create the initial structure:

```bash
npx create-ryvax-app my-app
cd my-app
npm install
```

## Project shape

A small application commonly contains a configuration file, a route directory, a client entry, and package scripts:

```text
my-app/
├── app/ or pages/
├── public/
├── src/
├── framework.config.ts
├── package.json
└── tsconfig.json
```

The `pages/` router is the compatibility-oriented route model. The `app/` model adds layouts, boundaries, route groups, loading states, and route handlers. Choose one model for a new slice and document any coexistence intentionally.

## First verification loop

```bash
npx ryvax generate
npx ryvax routes --json
npm run typecheck
npm test
npm run build
```

`generate` creates deterministic declarations. `routes --json` is useful in CI because it turns route discovery into machine-readable output. The build should be treated as a release artifact, not merely a development check.

## Development principles

Keep domain policy inside application code. Keep framework lifecycle behavior in the framework boundary. Validate input at the route boundary, propagate cancellation to downstream work, and make production configuration explicit rather than relying on local defaults.

## Next steps

- [[Architecture]] to understand compilation and runtime boundaries.
- [[Routing and Rendering]] to build the first page and API route.
- [[API Contracts]] to define HTTP behavior.
- [[Deployment and Operations]] before exposing the application publicly.
