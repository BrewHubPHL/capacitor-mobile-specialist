# Anti-patterns — Capacitor Mobile

## CRITICAL

| Anti-pattern | Why it breaks | Fix |
|--------------|---------------|-----|
| `server.url` in committed production config | WKWebView ignores bundled `out/`; TestFlight = remote site | Omit in prod; gitignored `capacitor.config.dev.ts` for live reload |
| `@capacitor/browser` for OAuth custom-scheme return | Blank Safari sheet after redirect | Native Apple Sign-In plugin; deep link + `exchangeCodeForSession` |
| Deleting Capacitor boilerplate in `AppDelegate` / `MainActivity` | Plugins never register | Append only; read file first |
| `.env` in native Gradle/Xcode | Secrets in repo | Doppler at `cap sync`; runtime fetch in JS |
| `dynamic import()` of native plugins on web | Build/runtime crash on SSR | `Capacitor.isNativePlatform()` gate |

## HIGH

| Anti-pattern | Fix |
|--------------|-----|
| `contentInset: 'automatic'` on iOS | Use `contentInset: 'never'` + CSS `env(safe-area-inset-*)` |
| `Keyboard.resize: Body` with fixed footers | `Keyboard.resize: None` + manual padding |
| Push listeners after `register()` | Attach `registration` listener **before** `checkPermissions` |
| Client-side `upsert_device_token` INSERT | `SECURITY DEFINER` RPC binding `auth.uid()` |
| Custom Swift/Java plugin without ask | Search `@capacitor/*` and community plugins first |

## MEDIUM

| Anti-pattern | Fix |
|--------------|-----|
| Building mobile without `NEXT_PUBLIC_IS_MOBILE=true` | Dedicated `build:mobile` script |
| Square Web Payments without `iosScheme: 'https'` | Secure origin for Web Crypto |
| Hardcoded LAN IP in committed config | Dev-only overlay file |
