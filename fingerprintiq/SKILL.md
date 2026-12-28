---
name: fingerprintiq
description: Use when integrating FingerprintIQ into any application — device fingerprinting, visitor IDs, bot/VPN/headless detection, server-side caller classification (AI agent vs browser vs CLI), or CLI/agent usage analytics. Trigger whenever the user mentions fingerprintiq, device fingerprint, visitor ID, bot detection, anti-fraud signals, Sybil scoring, "who is calling my API", blocking AI agents or scrapers, CLI telemetry, or wants to add any `@fingerprintiq/*` or `fingerprintiq` package. Covers JavaScript, TypeScript, React, Next.js, Vue, Hono, Express, FastAPI, Starlette, and Python.
---

# FingerprintIQ Integration Skill

FingerprintIQ tells an app who is calling: a person, a bot or an AI agent. It has three products. Pick the one that matches the user's problem — they are independent and installed separately.

| Product      | What it does                                                                                     | Package(s)                                         |
| ------------ | ------------------------------------------------------------------------------------------------ | -------------------------------------------------- |
| **Identify** | Browser fingerprint → `visitorId` + bot/VPN/headless verdicts. Client-side.        | `@fingerprintiq/js` (JS), `fingerprintiq` (Python server lookup) |
| **Sentinel** | Server-side caller classification: browser vs AI agent vs CLI vs bot. No client SDK needed.      | `@fingerprintiq/server` (Node), `fingerprintiq[fastapi]` (Python) |
| **Pulse**    | CLI / agent usage analytics: unique machines, commands, versions, retention. Hardware-fingerprinted. | `@fingerprintiq/pulse` (Node), `fingerprintiq` (Python) |

All three share one dashboard and one public key, `fiq_live_…`. Reading events and visitors from a server needs a separate secret key, `fiq_secret_…`. `fiq_test_…` keys work the same as live keys and **do** count toward the quota.

## Decision Guide — Which Product?

Before writing any code, map the user's intent:

- "I want to stop bot signups / detect account fraud / score checkout risk" → **Identify** (browser SDK).
- "I want to block AI agents / LangChain / scrapers / unauthenticated API callers" → **Sentinel** (server middleware).
- "I want to know how many people use my CLI / agent / dev tool" → **Pulse**.
- "I want to look up a visitor server-side that the browser already identified" → **Identify server-side lookup** via `GET /v1/events/:requestId` or `GET /v1/visitors/:visitorId` with the secret key.
- "I want both a client fingerprint and to classify unauthenticated traffic" → install **Identify + Sentinel**.

If the user says "fingerprint their device" or "get a visitor ID", they almost always mean Identify. If they say "fingerprint the request" or "classify the caller", they mean Sentinel. Don't mix these up — they solve different problems.

## Getting the API Key

Before writing any integration code, make sure the user has a key. There are three paths in priority order: **Path A** if they already have one, **Path B** (CLI) if they have Node, **Path C** (raw HTTP) as a last resort.

### Path A — user already has a key

Ask them to set `fiq_secret_…` for server code as `FINGERPRINTIQ_SECRET_KEY`, and `fiq_live_…` for browser bundles as `NEXT_PUBLIC_FINGERPRINTIQ_KEY` (or the bundler's own prefix), before you run anything. Never hardcode the key in source.

### Path B — CLI (recommended when the user has Node and no key yet)

The `@fingerprintiq/cli` package wraps the device-code grant in two commands. Prefer this over Path C — fewer round trips and the user gets a tool they can re-use later.

```bash
npx @fingerprintiq/cli login    # opens browser, polls until authorized
npx @fingerprintiq/cli init     # writes FINGERPRINTIQ_API_KEY and FINGERPRINTIQ_PUBLIC_KEY to ./.env
```

`login` saves both keys to `~/.config/fingerprintiq/config.json` (mode 0600) so later CLI calls work. `init` writes them to the project's `.env`. `FINGERPRINTIQ_API_KEY` is a **secret** key: use it on the server and never in a browser bundle. `FINGERPRINTIQ_PUBLIC_KEY` is for browser code; copy it to the name the bundler exposes, such as `NEXT_PUBLIC_FINGERPRINTIQ_KEY` or `VITE_FINGERPRINTIQ_KEY`. Run `ping` to check the key: it exits with 1 if the API refuses it. Other commands: `whoami`, `open dashboard`, `logout`. Both `fingerprintiq` and `fiq` are installed as bins.

If the user prefers a global install, `npm install -g @fingerprintiq/cli` ships the same binary. `init` warns if git would commit the file; add `.env` to `.gitignore` when it does. CLI versions before 0.2.0 save only the secret key.

### Path C — raw device-code HTTP (when Node isn't available)

FingerprintIQ exposes an OAuth-style device code grant so you can mint a key for the user without them leaving the chat or copy/pasting from the dashboard. Use this when Path B isn't available — for example, in a Python-only environment without a Node toolchain.

**Step 1 — start the grant.** Call:

```bash
curl -sS -X POST https://fingerprintiq.com/api/cli/device-code \
  -H 'content-type: application/json' \
  -d '{"client_name":"claude-code"}'
```

Set `client_name` to something recognizable (e.g. `claude-code`, `cursor`, `aider`) so the user sees *who* is asking on the consent screen. Response:

```json
{
  "device_code": "…opaque…",
  "user_code": "ABCD-EFGH",
  "verification_url": "https://fingerprintiq.com/cli/auth?code=ABCD-EFGH",
  "expires_in": 600,
  "interval": 3
}
```

**Step 2 — hand the URL to the user.** Print the `verification_url` and the `user_code` and tell them:

> Open this URL in your browser, sign in, pick the project, and click **Authorize**. I'll pick up the key automatically.
> `<verification_url>`
> Verification code: `<user_code>`

**Step 3 — poll for the key.** Poll `POST /api/cli/token` with the `device_code` every `interval` seconds until it returns `status: "authorized"` (or 410). Max lifetime is 10 minutes.

```bash
curl -sS -X POST https://fingerprintiq.com/api/cli/token \
  -H 'content-type: application/json' \
  -d '{"device_code":"…opaque…"}'
```

Responses:
- `{"status":"pending","interval":3}` — keep polling.
- `{"status":"authorized","api_key":"fiq_secret_…","public_key":"fiq_live_…"}` — success. `api_key` is secret: server code and CLI only. Use `public_key` in browser bundles. **The plaintext is returned exactly once**; save it immediately.
- `410` with `{"status":"expired"}` or `{"status":"consumed"}` — restart from step 1.

**Step 4 — use the key for the rest of the session.** Export it for the current shell:

```bash
export FINGERPRINTIQ_API_KEY='fiq_secret_…'
```

Then tell the user how to make it persistent if they want — **do not write it to a credentials file yourself**. Suggest they add the export to their `~/.zshrc` / `~/.bashrc` or their project's `.env` (and gitignore it). The key is also visible in the dashboard under API Keys and can be revoked there anytime.

### Security notes (apply to both paths)

For client-side Identify the key is publicly visible in the bundle — that's expected, because a public key can send events and cannot read them. Before going live, the user should limit it to their domains under API Keys in the dashboard. There they can also keep scores and checks out of the browser's answer, so that only the server sees them. A secret key (`fiq_secret_…`) must never reach a client bundle.

---

## Identify — Browser SDK

### Install and basic use (vanilla JS / TypeScript)

```bash
npm install @fingerprintiq/js
```

```typescript
import FingerprintIQ from '@fingerprintiq/js';

const fiq = new FingerprintIQ({
  apiKey: process.env.NEXT_PUBLIC_FINGERPRINTIQ_KEY!, // or inline for non-bundled apps
});

const result = await fiq.identify({
  tag: { page: 'checkout' },   // optional, attached to event
  linkedId: 'user_123',        // optional, your own user/session ID
});

console.log(result.visitorId);      // "iq_01hns3k6tez83695a6t714s6n1"
console.log(result.requestId);      // a UUID
console.log(result.confidence);     // 0.0 – 1.0
console.log(result.botProbability); // 0.0 – 1.0
console.log(result.verdicts.bot.result);       // boolean
console.log(result.verdicts.vpn.result);       // boolean
console.log(result.verdicts.incognito.result); // boolean
```

Default endpoint is `https://fingerprintiq.com` and default timeout is 5000 ms — don't set these without a reason. The SDK reads 31 signals. From version 0.7 the answer comes from the fast ones, and the slow ones follow in a second request that updates the event. Use `identify({ complete: true })` when a decision needs all of them; it takes a second or more. A site with a Content-Security-Policy needs `connect-src` for the endpoint and `worker-src blob:`.

The SDK stores no visitor ID by default. `persistence: 'auto'` (SDK 0.9) keeps a signed token in localStorage and a first-party cookie, except where people must agree first, such as the EU and the UK. Suggest it when the user wants to recognize people for longer. `'storage'` keeps it everywhere: only for people who have agreed. Call `fiq.clearVisitorToken()` when consent is withdrawn.

**Own domain.** To get past ad blockers, and to make Safari keep the token for 400 days instead of 7, serve the calls from a path on the site itself. It needs `@fingerprintiq/server` 0.6, SDK 0.7 and a secret key of the same project:

```typescript
// Next.js: app/visit/[...path]/route.ts
import { createProxy } from '@fingerprintiq/server/proxy';
export const POST = createProxy({ secretKey: process.env.FINGERPRINTIQ_SECRET_KEY! });
```

Then set `endpoint: '/visit'` in the browser. Express: `app.use('/visit', proxy({ secretKey }))` from `@fingerprintiq/server/express`. The visitor's IP is automatic on Cloudflare Workers and Vercel, and in Express when `trust proxy` is a number. Anywhere else set `clientIp`, from a header the visitor cannot forge. Use a path, not a subdomain. Hosts and errors: https://docs.fingerprintiq.com/guides/own-domain

### Framework subpaths

`@fingerprintiq/js` ships React, Next.js, and Vue hooks at subpaths. Prefer these over rolling your own — they handle Strict Mode and singletons correctly.

**React**

```tsx
import { useFingerprintIQ } from '@fingerprintiq/js/react';

function VisitorBadge() {
  const { result, loading, error, identify } = useFingerprintIQ({
    apiKey: process.env.NEXT_PUBLIC_FINGERPRINTIQ_KEY!,
  });
  if (loading) return <p>Identifying…</p>;
  if (error) return <p>Error: {error.message}</p>;
  return <p>Visitor: {result?.visitorId}</p>;
}
```

**Next.js (App Router)** — use the `/next` subpath from any client component:

```tsx
'use client';
import { useFingerprintIQ } from '@fingerprintiq/js/next';

export function VisitorGate() {
  const { result } = useFingerprintIQ({ apiKey: process.env.NEXT_PUBLIC_FINGERPRINTIQ_KEY! });
  return <p>Visitor: {result?.visitorId}</p>;
}
```

**Vue 3**

```vue
<script setup lang="ts">
import { useFingerprintIQ } from '@fingerprintiq/js/vue';
const { result, loading, error } = useFingerprintIQ({ apiKey: import.meta.env.VITE_FINGERPRINTIQ_KEY });
</script>
```

Each hook auto-calls `identify()` on mount. Pass `manual: true` to opt out and call `identify()` yourself — useful when you want to delay collection until after a user action.

### Caching (optional, recommended for SPAs)

```typescript
const fiq = new FingerprintIQ({
  apiKey: '...',
  cache: { storage: 'sessionStorage', ttl: 3600 }, // ttl in seconds
});
```

`cache.storage` is `'sessionStorage' | 'localStorage'`. Cached results include `cacheHit: true` and keep the old verdicts, so don't cache for trust decisions. The cache writes the visitor ID to the browser, so it belongs in the consent review.

### Wallet detection (Web3)

Passive by default. The SDK reads wallet objects that are already injected without triggering connect popups. Do **not** call `requestWalletConnection()` unless the user explicitly wants to prompt the visitor — that's a user-facing action and needs consent.

```typescript
const fiq = new FingerprintIQ({ apiKey: '...', detectWallets: true }); // default is true
```

### Server-side verification (always do this for trust decisions)

Never trust the client response alone. After `identify()`, send `result.requestId` to your backend and re-fetch the full event:

```typescript
// your backend (Node, Hono, Next.js API route, etc.)
const res = await fetch(`https://fingerprintiq.com/v1/events/${requestId}`, {
  headers: { Authorization: `Bearer ${process.env.FINGERPRINTIQ_SECRET_KEY}` },
});
const event = await res.json();

const recent = Date.now() - event.timestamp < 5 * 60 * 1000;
const looksHuman = !event.verdicts.bot.result && !event.verdicts.headless.result;
```

Also reject a `requestId` you accepted before. `confidence` measures how much signal arrived, not whether the ID is right. When `identity.lowEntropy` is true, many devices look alike, so don't treat the ID as one person. Prefer a challenge to a block.

### Python server lookup

Call the API with the secret key:

```python
import os
import httpx

res = httpx.get(
    f"https://fingerprintiq.com/v1/events/{request_id}",
    headers={"Authorization": f"Bearer {os.environ['FINGERPRINTIQ_SECRET_KEY']}"},
)
res.raise_for_status()
event = res.json()
```

---

## Sentinel — Server-Side Caller Classification

Use Sentinel when you want to know **who is calling your API** without asking them to identify themselves. It reads the user agent, which headers are present, the network and, if you pass one, the JA4 TLS fingerprint. For known AI agents, `agent.identity` says whether the claim is proven: `signed`, `ip_verified`, `declared` or `contradicted`.

### Caller types

| Type                 | Meaning                                                  |
| -------------------- | -------------------------------------------------------- |
| `BROWSER_HUMAN`      | Looks like an ordinary browser                           |
| `BROWSER_AUTOMATED`  | Puppeteer/Playwright, or a script posing as a browser    |
| `AI_AGENT`           | ChatGPT-User, Claude-User, agent frameworks, signed agents |
| `CLI_TOOL`           | `curl`, `httpie`, `wget`                                 |
| `SDK_CLIENT`         | `python-requests`, `node-fetch`, Go `net/http`           |
| `BOT_SCRAPER`        | Web scraper or crawler                                   |
| `UNKNOWN`            | Not enough signal to classify                            |

### Hono

```typescript
import { Hono } from 'hono';
import { sentinel } from '@fingerprintiq/server/hono';

const app = new Hono();
app.use('/api/*', sentinel({
  apiKey: process.env.FINGERPRINTIQ_API_KEY!,
  onResult: (caller, request) => {
    console.log(caller.callerType, new URL(request.url).pathname);
  },
}));

app.get('/api/data', (c) => {
  return c.json({ ok: true });
});
```

Sentinel middleware is non-blocking by default. Add `mode: 'blocking'` only when the route must inspect `c.get('sentinel')` before responding.

### Express

```typescript
import express from 'express';
import { sentinel } from '@fingerprintiq/server/express';

const app = express();
app.use(sentinel({
  apiKey: process.env.FINGERPRINTIQ_API_KEY!,
  onResult: (caller, request) => {
    console.log(caller.callerType, new URL(request.url).pathname);
  },
}));

app.get('/api/data', (req, res) => {
  res.json({ ok: true });
});
```

### FastAPI

```bash
pip install 'fingerprintiq[fastapi]'
```

```python
from fastapi import FastAPI, Request
from fingerprintiq.sentinel.fastapi import SentinelMiddleware

app = FastAPI()
app.add_middleware(
    SentinelMiddleware,
    api_key="fiq_live_…",
    mode="blocking",
    timeout=1.0,
)

@app.get("/api/data")
def handler(request: Request):
    result = request.state.sentinel  # SentinelResult | None
    if result and result.caller_type == "AI_AGENT":
        return {"blocked": True}
    return {"ok": True}
```

For Starlette / Litestar / custom ASGI: use `fingerprintiq.sentinel.asgi.SentinelASGIMiddleware` with the same kwargs.

### Programmatic (any runtime)

```typescript
import { createSentinel } from '@fingerprintiq/server';

const sentinel = createSentinel({ apiKey: process.env.FINGERPRINTIQ_API_KEY! });
const result = await sentinel.inspect(request); // standard Request
console.log(result.callerType);                 // "CLI_TOOL"
console.log(result.classification.library);     // "curl"
console.log(result.classification.framework);   // "langchain" | null
console.log(result.fingerprint.ja4);            // "t13d1516h2_8daaf6152771_02713d6af862"
```

### Verified agents

`result.agent` names the known agent, crawler, SDK or CLI a request claims to be. Only trust it when `agent.verified` is true (`verification` is `"signature"` or `"ip_range"`). `agent.contradicted` means a signature or the operator's own address list disproves the claim. `agent.identity` is the same answer in one word, and `agent.summary` explains it. A user agent alone is never proof.

Set `authority` when a proxy rewrites `Host` or the server accepts any `Host`. Set `clientIp` (Python: `client_ip`) so published IP lists can be checked; it is automatic on Cloudflare Workers, and in Express when `trust proxy` names the proxies.

### How to act on Sentinel results

`agent` names the agent, crawler or client the request says it is. `agent.verified` is true only with proof: a valid signature or a published IP range. A user agent alone proves nothing, so use `caller.agent?.verified` before you give an agent special treatment.

The middleware never blocks by default — it only classifies. The user's handler decides. Three common patterns:

1. **Hard block**: `if (caller.callerType === 'AI_AGENT') return 403` — for endpoints that must be human-only.
2. **Rate-tier**: AI agents and CLI tools get a smaller quota than browsers.
3. **Observability only**: log `callerType` for analytics, don't block anything.

Recommend pattern 3 first — tell the user to observe for a week before flipping on blocks, because false positives on `UNKNOWN` are the main risk.

---

## Pulse — CLI / Agent Usage Analytics

Use Pulse to measure how people use a CLI tool or agent: unique machines, command frequency, environment, version adoption, retention. Hardware identifiers are SHA-256 hashed before they leave the machine, and it honors `DO_NOT_TRACK=1` and `FINGERPRINTIQ_OPTOUT=1`.

### Node / TypeScript

```bash
npm install @fingerprintiq/pulse
```

```typescript
import { Pulse } from '@fingerprintiq/pulse';

const pulse = new Pulse({
  apiKey: process.env.FINGERPRINTIQ_API_KEY!,
  tool: 'my-cli',
  version: '1.2.3',
});

await pulse.track('command:deploy', { target: 'production', durationMs: 3400 });
await pulse.shutdown(); // flushes remaining events
```

### Python

```bash
pip install fingerprintiq
```

```python
from fingerprintiq.pulse import Pulse

pulse = Pulse(api_key="fiq_live_…", tool="my-cli", version="1.2.3")
pulse.track("command:deploy", metadata={"target": "production", "duration_ms": 3400})
pulse.shutdown()  # or let atexit handle it
```

The Node and Python SDKs produce **byte-compatible machine fingerprints**, so a user who runs both your Node CLI and your Python CLI on the same machine shows up as one entity.

### Privacy defaults — don't break them

- `DO_NOT_TRACK=1` and `FINGERPRINTIQ_OPTOUT=1` disable collection. Do **not** set `respectOptOut: false` / `respect_opt_out=False` unless the user explicitly asks for it.
- The SDK uses `.unref()` on its timer so it never keeps the process alive. Don't wrap it in something that does.
- If the user is building an internal tool and wants to disable opt-out checks, warn them first — it's a trust-eroding choice.

### When to call `track()`

- Once per command invocation, named `'command:<name>'` or similar stable slug.
- Include `durationMs` and a success/error boolean in metadata.
- Never send PII (emails, file contents, arg values that might leak secrets). Send dimensions, not data.

---

## API endpoints (for direct integrations)

If the user is implementing a custom client instead of using an SDK:

| Endpoint                                      | Auth                       | Purpose                                                              |
| --------------------------------------------- | -------------------------- | -------------------------------------------------------------------- |
| `POST /v1/identify`                           | `X-API-Key: fiq_live_…`    | Submit browser signals, get `visitorId` + compact verdicts.          |
| `GET /v1/events/:requestId`                   | `Authorization: Bearer …`  | Full server-side event with all signals. Use for trust decisions.    |
| `GET /v1/events?linkedId=…`                   | `Authorization: Bearer …`  | List events by `linkedId` or `visitorId`.                            |
| `GET /v1/visitors/:visitorId`                 | `Authorization: Bearer …`  | A visitor's history. Needs `visitors:read`, which new secret keys have.                |
| `POST /v1/sentinel/inspect`                   | `X-API-Key: fiq_live_…`    | Classify a caller from supplied headers + TLS hash.                  |
| `POST /v1/pulse/events`                       | `X-API-Key: fiq_live_…`    | Submit Pulse events (batched).                                       |

Base URL is `https://fingerprintiq.com`. Limits return `429`: per second with `Retry-After`, per month with a `usage`/`limit` body.

Prefer the SDKs when one exists for the user's runtime — they handle retries, batching, opt-out, and schema evolution.

---

## Common mistakes to avoid

1. **Trusting the client response for access decisions.** `identify()` can be spoofed by a sophisticated attacker. Always re-verify with `GET /v1/events/:requestId` on your server before granting access, issuing refunds, or marking accounts legit.
2. **Mixing test data with real data.** `fiq_test_` keys count toward the quota like live ones. Use a second project for development.
3. **Using a public key on a server endpoint.** `/v1/events` and `/v1/visitors` answer 401 unless the key starts with `fiq_secret_`.
4. **Mixing up products.** Sentinel ≠ Identify. Sentinel has no client SDK and doesn't return a `visitorId`; it returns a `callerType` and `callerId`.
5. **Triggering wallet connect popups.** `detectWallets` is passive — it reads already-injected provider objects. Only call `requestWalletConnection()` behind an explicit user action.
6. **Saying "Cloudflare" in marketing surfaces.** Fine to mention in technical docs and code; prefer "at the edge" for any copy that a customer will read.
7. **Hardcoding secret keys.** `fiq_secret_…` / the Events API bearer key is server-only. Never put it in a frontend bundle or client env var.
8. **Disabling Pulse opt-out.** `DO_NOT_TRACK` and `FINGERPRINTIQ_OPTOUT` are respected by default for a reason. Flipping that off without the user's explicit request is a broken-trust move.

---

## Response types (quick reference)

```typescript
// Identify
interface IdentifyResponse {
  requestId: string;               // UUID
  visitorId: string;               // "iq_<ulid>"
  confidence: number;              // 0.0 – 1.0, share of signals that arrived
  botProbability: number;          // 0.0 – 1.0
  suspectScore: number;            // 0 – 100
  visitCount: number;
  firstSeenAt: number;             // ms since epoch
  lastSeenAt: number | null;
  identity: {                       // current engine
    method: 'token' | 'exact' | 'fuzzy' | 'new';
    confidence: number;
    lowEntropy: boolean;
  };
  riskFactors: string[];           // e.g. ["datacenter_asn", "ua_ja4_mismatch"]
  verdicts: {
    bot:            { result: boolean; probability: number; kind: string | null; name: string | null };
    vpn:            { result: boolean; confidence: number };
    tor:            { result: boolean };
    proxy:          { result: boolean };
    incognito:      { result: boolean };
    tampering:      { result: boolean; anomalyScore: number };
    headless:       { result: boolean };
    virtualMachine: { result: boolean };
    devtools:       { result: boolean };
    privacyBrowser: { result: boolean; name: string | null };
    highActivity:   { result: boolean };
    ipBlocklist:    { result: boolean };
  };
  ip: string;
  ipLocation: { country: string; city: string; region: string; latitude: number; longitude: number };
  timestamp: number;
  cacheHit?: boolean;
}

// Sentinel
interface SentinelResult {
  callerId: string;
  callerType: 'BROWSER_HUMAN' | 'BROWSER_AUTOMATED' | 'AI_AGENT' | 'CLI_TOOL' | 'SDK_CLIENT' | 'BOT_SCRAPER' | 'UNKNOWN';
  callerConfidence: number;
  classification: {
    category: SentinelResult['callerType'];
    subcategory: string | null;
    framework: string | null;  // "langchain", "crewai", …
    runtime: string | null;    // "python", "node", "go", …
    library: string | null;    // "requests", "httpx", "curl", …
  };
  fingerprint: {
    hash: string;
    ja4: string | null;
    uaMismatch: boolean;
    likelyBrowser: boolean;
    isDatacenter: boolean;
  };
  agent?: {
    name: string;              // "GPTBot"
    operator: string;          // "OpenAI"
    purpose: 'training' | 'search' | 'user_action' | 'preview' | 'seo' | 'framework' | 'sdk' | 'cli' | null;
    verified: boolean;
    verification: 'signature' | 'ip_range' | null;
    contradicted: boolean;
    reason: string | null;
  } | null;
}
```

---

## Before you finish

When the integration is written, check:

- [ ] API key is loaded from env var, not hardcoded.
- [ ] Any trust decision (auth, payment, access) re-verifies on the server via `/v1/events/:requestId` — not from the client response alone.
- [ ] The secret key is only on the server, and the browser has the public one.
- [ ] For Sentinel, blocking rules are behind a feature flag or log-only mode first.
- [ ] For Pulse, opt-out env vars are respected.
- [ ] The user knows where to watch the data land: https://fingerprintiq.com/dashboard.

## Further reading

- Docs: https://docs.fingerprintiq.com
- Identify quickstart: https://docs.fingerprintiq.com/quickstart
- Sentinel guide: https://docs.fingerprintiq.com/guides/sentinel
- Pulse guide: https://docs.fingerprintiq.com/guides/pulse
- API reference: https://docs.fingerprintiq.com/api/identify
- Signal reference (31 client signals): https://docs.fingerprintiq.com/signals/overview
- GitHub: https://github.com/fingerprintiq
