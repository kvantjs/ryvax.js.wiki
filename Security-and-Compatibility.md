# Security and Compatibility

Security is a boundary property. The framework provides primitives and diagnostics; applications must still define identity, authorization, data classification, retention, and operational ownership.

## Baseline controls

- Validate and bound every external input.
- Use secure cookies and CSRF protection for browser mutation flows.
- Keep secrets out of client modules, logs, repositories, and generated artifacts.
- Apply SSRF protection to user-controlled upstream URLs.
- Configure security headers, nonces, and Trusted Types where the application requires them.
- Redact sensitive values from error messages and telemetry.
- Keep dependencies and generated lockfiles reviewed.

## Compatibility discipline

Check the supported Node.js range, package exports, deployment runtime, and adapter capability matrix before upgrading. Do not infer that a feature available in Node is available in an Edge runtime or a serverless function.

## Boundaries to test

Test server-only imports, private environment access, serialization at client boundaries, route generation, API method contracts, static export behavior, and deployment artifact shape. A successful local development server is not sufficient evidence of production compatibility.

## Reporting a vulnerability

Use the repository's [security policy](https://github.com/kvantjs/ryvax.js/blob/main/SECURITY.md) for sensitive reports. Do not open a public issue containing an exploitable proof or a credential.
