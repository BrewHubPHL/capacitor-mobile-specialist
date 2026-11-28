# Deep Links & OAuth

**Impact:** CRITICAL  
**Tags:** oauth, apple-sign-in, deep-links

## Custom URL scheme

Register `com.example.app://` in iOS URL types and Android intent filters. Auth callback example:

```
com.example.app://auth/callback?code=...
```

Add the same redirect URL in your auth provider allow-list (Supabase, etc.).

## Avoid Browser plugin for native OAuth

`@capacitor/browser` opening a custom-scheme redirect often leaves a **blank Safari sheet**. Prefer:

| Provider | Pattern |
|----------|---------|
| Apple | `@capgo/capacitor-social-login` (`provider: 'apple'`) native sheet → ID token |
| Google | `@capgo/capacitor-social-login` (`provider: 'google'`) native sheet → ID token, or deep link round-trip |
| Email magic link | Universal link or in-app WebView with known apex |

### Native sign-in plugin (Capacitor 8)

Use **`@capgo/capacitor-social-login`** for both Apple and Google. It peer-depends on
`@capacitor/core >=8`, ships a `Package.swift` (SPM) and resolves `capacitor-swift-pm` 8.x.

**Do not use on Capacitor 8 / SPM:**

- `@capacitor-community/apple-sign-in` — latest release (7.1.0) pins `capacitor-swift-pm`
  `from: "7.0.0"` (i.e. below 8), so it cannot share an SPM graph with any Cap 8 plugin and
  `cap build ios` fails at package resolution.
- `@codetrix-studio/capacitor-google-auth` — last published 2024 (3.4.0-rc.4), peer
  `@capacitor/core ^6`, CocoaPods only (no `Package.swift`). In an SPM-only project it is never
  linked, so `initialize()` / `signIn()` throw "plugin not implemented" at runtime.

Config is passed **at runtime**, not in `capacitor.config.ts` — the plugin does not read a
static Google block:

```typescript
if (Capacitor.isNativePlatform()) {
  const { SocialLogin } = await import('@capgo/capacitor-social-login');
  await SocialLogin.initialize({
    google: { webClientId, iOSClientId, iOSServerClientId: webClientId },
    apple: { clientId: 'com.example.app' }, // iOS native sheet
  });
}

const res = await SocialLogin.login({ provider: 'google', options: { scopes: ['email', 'profile'] } });
await supabase.auth.signInWithIdToken({ provider: 'google', token: res.result.idToken });
```

- Call `initialize()` once at app boot (root layout), not inside the button handler — a tap
  before the provider is registered fails before the sheet opens.
- iOS Google also needs the **reversed iOS client ID** as a `CFBundleURLSchemes` entry (and
  `GIDClientID`) in `Info.plist`; keep it identical to the `iOSClientId` you pass.
- `webClientId` / `iOSServerClientId` is the **Web** OAuth client ID — it must be in the
  Supabase Google provider's authorized client IDs, or the ID token's `aud` is rejected.
- Apple: pass Apple the **hashed** nonce (`options.nonce`) and Supabase the **raw** nonce
  (`signInWithIdToken({ ..., nonce: rawNonce })`).

## Deep link handler

```typescript
import { App } from '@capacitor/app';

App.addListener('appUrlOpen', async ({ url }) => {
  if (url.includes('auth/callback')) {
    const code = new URL(url).searchParams.get('code');
    await supabase.auth.exchangeCodeForSession(code);
  }
});
```

## Where the native session lives

`localStorage` is not durable in a native WebView, so the Supabase client needs a custom
`storage` adapter (`persistSession: true`). The refresh token and the PKCE verifier live in it,
so it must be the device secure store (iOS Keychain / Android Keystore), not
`@capacitor/preferences` — that is `NSUserDefaults` / plain `SharedPreferences` (plain text,
included in backups). Use **one** Supabase client singleton for every native auth call, or
the PKCE verifier written by one client is missing for the one that calls
`exchangeCodeForSession`.

## Universal links (optional)

Associated domains for `https://app.example.com/auth/*` — more setup, better UX than custom scheme alone.

## TestFlight checklist

- Airplane mode after first launch still renders UI (proves bundled `out/`)
- Apple sign-in does not open external Safari
- Callback URL matches dashboard allow-list exactly

## References

- [Capacitor App API](https://capacitorjs.com/docs/apis/app)
- [`@capgo/capacitor-social-login`](https://github.com/Cap-go/capacitor-social-login) — Apple / Google native sign-in for Cap 8 (SPM)
- [Supabase native deep linking](https://supabase.com/docs/guides/auth/native-mobile-deep-linking)
