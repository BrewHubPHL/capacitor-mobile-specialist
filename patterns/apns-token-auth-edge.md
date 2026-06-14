# APNs Token Auth from an Edge Runtime

**Impact:** HIGH
**Tags:** apns, push, edge, workers, webcrypto, jwt, es256

Sending push to iOS from a serverless **edge runtime** (Cloudflare Workers / `workerd`,
Deno Deploy, and similar V8-isolate platforms) is not the same as sending from Node.
The naive "just `fetch()` the APNs endpoint" approach fails in non-obvious ways. This is
the battle-tested path.

---

## Why the obvious approaches fail

| Approach | What happens | Why |
|----------|--------------|-----|
| Node global `fetch` (undici) → APNs | Connection/protocol error on the response | APNs is **HTTP/2-only**; undici's `fetch` speaks HTTP/1.1 and chokes |
| `node:http2` + mTLS **client certificate** on `workerd` | Not supported | Edge isolates don't expose Node's TLS client-cert stack — this is the blocker that forces you off cert-based auth |
| Reading the `.p8` key from disk in the isolate | Returns null / throws | Edge runtimes have **no filesystem** — fetch credentials from a secrets vault asynchronously instead |

The runtime's own `fetch` **does** negotiate HTTP/2 natively on Workers-class platforms,
so push works there — just not via Node's `fetch`. Combine that with **token-based
auth** (not certificate auth) and the path is clean.

---

## Token-based auth (the working path)

APNs accepts a short-lived **ES256 JWT** as `authorization: bearer <jwt>`. You build it
from an APNs **AuthKey `.p8`** (one key works for all your apps under a team).

JWT shape:

```
header  { "alg": "ES256", "kid": "<APNS_KEY_ID>" }
claims  { "iss": "<APPLE_TEAM_ID>", "iat": <unix-seconds-now> }
```

Sign with **WebCrypto** — available in every edge runtime:

```typescript
// The .p8 is PEM-wrapped PKCS#8. Strip the armor, base64-decode to DER.
function pemToDer(pem: string): ArrayBuffer {
  const b64 = pem
    .replace(/-----BEGIN PRIVATE KEY-----/, '')
    .replace(/-----END PRIVATE KEY-----/, '')
    .replace(/\s+/g, '');
  const bin = atob(b64);
  const buf = new Uint8Array(bin.length);
  for (let i = 0; i < bin.length; i++) buf[i] = bin.charCodeAt(i);
  return buf.buffer;
}

const b64url = (b: ArrayBuffer | Uint8Array) => {
  const bytes = b instanceof ArrayBuffer ? new Uint8Array(b) : b;
  let s = '';
  for (const byte of bytes) s += String.fromCharCode(byte);
  return btoa(s).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
};

async function buildApnsJwt(p8Pem: string, keyId: string, teamId: string) {
  const key = await crypto.subtle.importKey(
    'pkcs8',
    pemToDer(p8Pem),
    { name: 'ECDSA', namedCurve: 'P-256' },
    false,
    ['sign'],
  );
  const header = b64url(new TextEncoder().encode(JSON.stringify({ alg: 'ES256', kid: keyId })));
  const claims = b64url(new TextEncoder().encode(JSON.stringify({ iss: teamId, iat: Math.floor(Date.now() / 1000) })));
  const signingInput = `${header}.${claims}`;
  const sig = await crypto.subtle.sign(
    { name: 'ECDSA', hash: 'SHA-256' },
    key,
    new TextEncoder().encode(signingInput),
  );
  return `${signingInput}.${b64url(sig)}`;
}
```

### The WebCrypto detail that makes this clean

WebCrypto's ECDSA P-256 emits a **raw IEEE-P1363 `r‖s` 64-byte signature** — which is
*exactly* the JWS/ES256 wire format. You base64url it and you're done.

`node:crypto` emits a **DER-encoded** signature, so a Node implementation has to
unwrap DER → `r‖s` before it's a valid JWS. That conversion is the usual source of
"signature invalid" bugs. The edge/WebCrypto path sidesteps it entirely — one more
reason the rewrite lands cleaner on the edge than ported from Node.

---

## Sending the notification

```typescript
const jwt = await getCachedApnsJwt(); // see caching below
const host = production ? 'https://api.push.apple.com' : 'https://api.sandbox.push.apple.com';

const res = await fetch(`${host}/3/device/${deviceToken}`, {
  method: 'POST',
  headers: {
    authorization: `bearer ${jwt}`,
    'apns-topic': bundleId,          // your app bundle id
    'apns-push-type': 'alert',       // or 'background', 'voip', ...
    'apns-priority': '10',
  },
  body: JSON.stringify({ aps: { alert: { title, body }, sound: 'default' } }),
});
```

**Cache the JWT ~50 minutes.** APNs accepts a token for up to 60 min and rate-limits
token *generation*; minting one per request gets you throttled. Cache the string in
module scope (or KV) with a timestamp and rebuild just before expiry.

---

## Smoke-testing without a device

You do not need a real device or a real token to prove the **auth** works:

- Send to a **dummy device token**. A `400 BadDeviceToken` response means APNs
  **accepted your JWT** and only rejected the (fake) device — that is your green light
  that key + team + kid + signing are all correct.
- A `403` with reason `InvalidProviderToken` / `ExpiredProviderToken` means the
  **key/team/kid or signature** is wrong — fix auth before anything else.

Locally (in Node, for a quick check before deploying to the edge), you **can** reach
APNs with `node:http2` directly — Node supports HTTP/2 as a *module*, it just doesn't
expose it through `fetch`. That's enough to validate the JWT end-to-end from your laptop:

```javascript
import http2 from 'node:http2';
const client = http2.connect('https://api.sandbox.push.apple.com');
const req = client.request({
  ':method': 'POST',
  ':path': `/3/device/${dummyToken}`,
  authorization: `bearer ${jwt}`,
  'apns-topic': bundleId,
});
req.on('response', (h) => console.log('status', h[':status'])); // expect 400 BadDeviceToken
req.end(JSON.stringify({ aps: { alert: 'test' } }));
```

| Response | Meaning |
|----------|---------|
| `400 BadDeviceToken` | ✅ auth accepted — the JWT is valid |
| `403 InvalidProviderToken` | ❌ wrong key id / team id, or signature malformed |
| `403 ExpiredProviderToken` | ❌ `iat` too old — rebuild the JWT |
| `200` | ✅ delivered (real token) |

---

## Credential handling on the edge

- **No filesystem.** Don't `readFileSync` the `.p8` — it returns null/throws in the
  isolate. Store the key (and `kid`, `teamId`, `bundleId`) in your secrets vault /
  binding and read them asynchronously at request time.
- Treat the `.p8` like any private key: never bundle it into client code, never log it.
- One AuthKey covers every app under the team — rotate via Apple Developer if leaked.

---

## References

- [APNs — sending notification requests](https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns)
- [Establishing a token-based connection to APNs](https://developer.apple.com/documentation/usernotifications/establishing-a-token-based-connection-to-apns)
- [WebCrypto `SubtleCrypto.sign` (ECDSA)](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/sign)
- Pairs with `cloudflare-specialist` (Workers fetch, secrets bindings) and the server-side token address book in [push-notifications.md](push-notifications.md).
