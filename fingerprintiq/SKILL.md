---
name: fingerprintiq
description: Use when adding or changing FingerprintIQ in an app. It tells an app whether a visitor or caller is a person, a bot or an AI agent, and whether the device was here before. Use it for fake signups, repeated trials, account takeover, card testing, visitor IDs, device fingerprints, bots on a site, scrapers and AI agents on an API, or usage analytics of a CLI, and for any `@fingerprintiq/*` or `fingerprintiq` package. JavaScript, TypeScript, React, Next.js, Vue, Better Auth, Hono, Express, FastAPI and Python.
---

# FingerprintIQ

**Adding it to an app? Fetch https://fingerprintiq.com/get-started.md and follow it.** It has the code for each framework and goal. This page is what to know before that, and enough for a small change.

## Pick one product

| The person wants to know about | Product | Runs in | Package |
|---|---|---|---|
| Visitors of a website | Identify | The page, plus a check on the server | `@fingerprintiq/js` and `@fingerprintiq/server` |
| Callers of an API | Sentinel | The server only | `@fingerprintiq/server` |
| Use of a CLI | Pulse | The tool | `@fingerprintiq/pulse` |

In Python, `fingerprintiq` has all three: `check_visit`, Sentinel and Pulse.

## Two keys

- **Public**, `fiq_live_…`: for the page, Sentinel and Pulse. It sends and cannot read. It may be in source code.
- **Secret**, `fiq_secret_…`: for the server, to read visits. Only from an environment variable. Never in page code, a CLI you ship, a commit or the chat.

`npx @fingerprintiq/cli@latest init --project "Name of the app" --domain its-domain.example,localhost` opens the browser, where the person signs in and allows it. It makes a project and writes `FINGERPRINTIQ_SECRET_KEY` and `FINGERPRINTIQ_PUBLIC_KEY` to `.env`. For a project that exists, run `login` and then `init` without flags. Needs CLI 0.4.0: older ones ignore `--project`. For Sentinel, Pulse or a CLI leave out `--domain`, because their calls name no page.

**Test keys** work without an account and save nothing. Public: `fiq_test_person`, `fiq_test_returning`, `fiq_test_vpn`, `fiq_test_bot`, `fiq_test_agent`, `fiq_test_challenge`, `fiq_test_block`, and `fiq_test_down` for an outage. Secret: `fiq_secret_test`.

## Identify: the one pattern

The page sends a `requestId`. The server asks us what it was. Never decide in the page, because the visitor can change what runs there.

```typescript
// Page
import FingerprintIQ from '@fingerprintiq/js';

const fiq = new FingerprintIQ({ apiKey: 'fiq_live_...' });

// null when we are blocked or offline. Send the form anyway.
const requestId = await fiq.identify({ complete: true }).then((visit) => visit.requestId, () => null);
```

```typescript
// Server
import { checkVisit } from '@fingerprintiq/server';

const { visit, isBlocked, needsProof } = await checkVisit(body.requestId, {
  secretKey: process.env.FINGERPRINTIQ_SECRET_KEY!,
  use: 'signup', // one visit is good for one signup
});
if (isBlocked) return refuse();
if (needsProof) return askForProof(); // a confirmed email, a code
```

- `isBlocked`: a bot, or a rule in the dashboard says block.
- `needsProof`: a rule says challenge, or there is no visit. `problem` says why: `missing`, `unknown`, `used`, `too_old` or `unavailable`. Never refuse for that alone: ad blockers, slow networks and our own outages end up here.
- `visit.visitorId` is the device, for "was here before". When `visit.identity.lowEntropy` is true, many devices look alike, so ask for proof before you refuse.
- `checkVisit` never throws, and tries again by itself when the visit is not saved yet.

**The app uses Better Auth?** Then add the plugin `fingerprintiq({ secretKey })` from `@fingerprintiq/server/better-auth` (0.8.0 or newer) in place of `checkVisit`. The page sends `requestId` in the header `x-fingerprintiq-request-id`. By default a signup with a password is refused without a visit, also when an ad blocker stopped us. If the app can send a code, set `requireVisit: false` and ask these people for one: https://docs.fingerprintiq.com/guides/better-auth.md

Python: `FingerprintIQ(api_key=...).check_visit(request_id, use="signup")` gives `visit`, `is_blocked`, `needs_proof` and `problem`. It needs `fingerprintiq` 0.4.0. In async code, `await ...acheck_visit(...)`.

Other languages: https://docs.fingerprintiq.com/api/use-event.md

## Sentinel

```typescript
import { sentinel } from '@fingerprintiq/server/hono'; // or /express

app.use('/api/*', sentinel({ apiKey: 'fiq_live_...', mode: 'blocking' }));
// Hono: c.get('sentinel'). Express: req.sentinel. FastAPI: request.state.sentinel.
```

- It labels callers and blocks nobody. Your handler decides, by `callerType`: `BROWSER_HUMAN`, `BROWSER_AUTOMATED`, `AI_AGENT`, `CLI_TOOL`, `SDK_CLIENT`, `BOT_SCRAPER` or `UNKNOWN`.
- Without `mode: 'blocking'` it works in the background: nothing slows down, the handler gets no label, and callers show in the dashboard. Start there.
- The label is `null` when we did not answer in time. Let those through.
- Trust an agent's name only when `agent.verified` is true. Anyone can send the user agent of GPTBot.
- Do not block verified agents, or everything that is `UNKNOWN`, without asking the person.

## Pulse

```typescript
import { Pulse } from '@fingerprintiq/pulse';

const pulse = new Pulse({ apiKey: 'fiq_live_...', tool: 'my-cli', version: '1.2.3' });
await pulse.track('deploy', { durationMs: 1234, success: true });
await pulse.shutdown(); // sends what is queued
```

- Public key only, because it ships to every user of the CLI.
- Never send arguments, paths or file contents. They can hold secrets.
- Leave `DO_NOT_TRACK` and `FINGERPRINTIQ_OPTOUT` working.

## Check that it works

- Identify and `checkVisit`: use the test keys and try each answer that your code treats differently. If you drive a browser with a real key, you are the bot.
- Pulse: `FINGERPRINTIQ_DEBUG=1 my-cli deploy` prints what was sent or what went wrong.
- 401: the key is missing, wrong or revoked. 403: the key is not switched on for this product, domain or address. The message says what to do. Sentinel logs it once.
- The person sees visits at https://fingerprintiq.com/dashboard/activity

All docs, for agents: https://docs.fingerprintiq.com/llms.txt
