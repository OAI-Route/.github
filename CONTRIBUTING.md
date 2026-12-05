# Contributing

Thanks for taking the time to improve OAIRoute's public resources.

## What lives here

This organization publishes:

- product documentation and a machine-readable model catalog,
- runnable API examples,
- the MCP server for the documentation.

The gateway source, billing system and provider credentials are **not** public and are not part of these repositories.

## Ways to contribute

- **Fix a broken example.** If a snippet no longer runs, open an issue with the model ID and the exact error.
- **Add an integration.** Claude Code, Codex, Cursor, Cline, Cherry Studio, LangChain, Vercel AI SDK and similar clients are welcome.
- **Improve the docs.** Missing model, wrong parameter, confusing error — tell us.
- **Report a security issue.** Follow [SECURITY.md](./SECURITY.md) instead of opening an issue.

## Pull requests

1. Keep the change focused. One topic per pull request.
2. Match the existing style: English prose, short sentences, real code.
3. Do not commit API keys, tokens, account IDs or customer data.
4. Run the checks in the repository you are changing (for example `make check` in `oairoute-examples`).
5. Describe what you changed and how you verified it. "It should work" is not verification.

## Examples policy

An example is only useful if it runs. Every example must:

- read the key from an environment variable, never hardcode it,
- use the real base URL (`https://api.oairoute.com/v1`, or `https://ark.oairoute.com/v1` for Seedance/Seedream),
- state which model ID it uses and note that IDs change,
- fail with a readable message when a variable is missing.

## Commit messages

Use a short imperative subject, for example:

```
fix(python): handle empty streaming deltas
docs(claude-code): correct the base URL
```

## Code of conduct

Participation is covered by [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

## Questions

Email **support@oairoute.com** or join [@oairoute](https://t.me/oairoute) on Telegram.
