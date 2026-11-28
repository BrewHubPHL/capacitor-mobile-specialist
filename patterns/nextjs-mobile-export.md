# Next.js Mobile Export

**Impact:** HIGH  
**Tags:** nextjs, static-export, is-mobile

## Build flag

Mobile bundle needs compile-time gates:

```json
"build:mobile": "NEXT_PUBLIC_IS_MOBILE=true next build"
```

Output directory must match `webDir` (typically `out` with `output: 'export'` or OpenNext static path your adapter documents).

That one-liner only works for an app with **no route handlers**. `output: 'export'` fails the
build on any `route.ts` that is dynamic (force-dynamic, dynamic APIs, catch-all without
`generateStaticParams`). An app that also serves its API from Next.js needs a build script that
moves those handlers out of the way for the export and restores them afterwards — the native
shell calls the deployed API over HTTPS, so it never needs them.

## Dynamic imports

```typescript
async function openNativeAppleSignIn() {
  if (!Capacitor.isNativePlatform()) return;
  const { SocialLogin } = await import('@capgo/capacitor-social-login');
  // ... SocialLogin.login({ provider: 'apple', ... }) — see deep-links-oauth.md
}
```

Never top-level import native-only modules — web SSR will break.

## API base URL

Production native loads bundled assets — API calls use absolute HTTPS to your Worker/API host, not relative paths that assume apex Next.js.

## CORS

Native WebView origins are `capacitor://localhost` or `https://localhost` (with `iosScheme`). API must allow these origins or use a fetch shim that adds native CORS headers client-side (prefer server allowlist).

## CSP

If using strict CSP in Next middleware, ensure `connect-src` includes payment SDKs, TTS proxy, and Supabase.

## Pair with

`nextjs-specialist` — Server Actions are not available in pure static export; use REST to Worker/API.
