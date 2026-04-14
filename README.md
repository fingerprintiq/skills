# FingerprintIQ Agent Skill

Public AI agent skill for [FingerprintIQ](https://fingerprintiq.com) — drop-in guidance that teaches Claude Code, Codex, Cursor, Windsurf, Aider, Continue, Zed, or any agent that reads `AGENTS.md` how to integrate the three FingerprintIQ products correctly on the first try.

- **Docs**: [docs.fingerprintiq.com/guides/ai-skill](https://docs.fingerprintiq.com/guides/ai-skill)
- **Public mirror**: [github.com/fingerprintiq/skills](https://github.com/fingerprintiq/skills)
- **Issues**: [github.com/fingerprintiq/skills/issues](https://github.com/fingerprintiq/skills/issues)

## Install

Canonical raw URL (idempotent — re-run any time for latest):

```
https://raw.githubusercontent.com/fingerprintiq/skills/main/fingerprintiq/SKILL.md
```

See the [install guide](https://docs.fingerprintiq.com/guides/ai-skill) for per-tool `curl` commands.

## What's in it

One file covering all three products:

- **Identify** — browser device fingerprinting, `visitorId`, bot/VPN/headless verdicts
- **Sentinel** — server-side caller classification (AI agent vs browser vs CLI)
- **Pulse** — CLI / agent usage analytics

Includes framework-specific examples for JavaScript, TypeScript, React, Next.js, Vue, Hono, Express, FastAPI, Starlette, and Python, plus an API endpoint reference and a checklist of common mistakes.

See [`fingerprintiq/SKILL.md`](./fingerprintiq/SKILL.md) for the skill itself.

## Contributing

This repo is a **read-only public mirror**. The master copy lives in the private FingerprintIQ monorepo and is synced here on every push to `main` that touches `skill/`. Please [file issues](https://github.com/fingerprintiq/skills/issues) rather than PRs.

## License

MIT
