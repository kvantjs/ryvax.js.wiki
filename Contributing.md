# Contributing

Ryvax.js welcomes focused contributions that improve correctness, portability, documentation, or developer experience.

## Before opening a change

Read the repository's contribution guide, security policy, compatibility documentation, and current changelog. Search existing issues and pull requests. Keep a change narrowly scoped so reviewers can verify its behavior.

## Development loop

```bash
npm ci
npm run typecheck
npm test
npm run build
npm run release:check
```

Add tests for new behavior and conformance fixtures for changes that affect routing, rendering, HTTP contracts, build artifacts, or deployment adapters.

## Documentation standard

Document public behavior with examples, failure modes, runtime requirements, and ownership boundaries. Do not claim provider support, benchmark results, or compatibility without evidence.

## Commit and release policy

Use descriptive commits. Releases are tagged with semantic versions and published by GitHub Actions after validation. The npm registry does not allow replacing an existing version; a changed artifact requires a new version.

## Review checklist

- Is the public contract explicit?
- Are cancellation, limits, and error paths covered?
- Is the behavior portable across the claimed runtimes?
- Are secrets absent from tests, logs, fixtures, and generated files?
- Does the documentation explain migration impact?
