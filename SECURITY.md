# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

Email **support@oairoute.com** with `[security]` in the subject. Include:

- what you found and where (URL, endpoint or repository),
- steps to reproduce,
- the impact you believe it has,
- a way to contact you.

We aim to acknowledge reports within 3 business days. Please give us a reasonable window to fix the issue before publishing details.

## Scope

In scope:

- `api.oairoute.com`, `ark.oairoute.com`, `www.oairoute.com`, `docs.oairoute.com`
- the official GitHub repositories under [OAI-Route](https://github.com/OAI-Route)
- the hosted MCP endpoint at `https://www.oairoute.com/mcp`

Out of scope:

- findings that require access to another customer's account,
- denial-of-service testing, volumetric traffic or load tests,
- social engineering,
- vulnerabilities in third-party provider APIs (report those to the provider),
- reports produced only by an automated scanner without a demonstrated impact.

## Rules

- Do not access, modify or exfiltrate data that is not yours.
- Do not run destructive tests against production.
- Do not include API keys, tokens or customer data in a report or a public issue.
- If you accidentally encounter customer data, stop and tell us; do not copy it.

## Safe harbour

We will not pursue legal action for good-faith research that follows this policy and stays within the scope above. If you are unsure whether a test is allowed, email us first.
