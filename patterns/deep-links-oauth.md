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
| Apple | `@capacitor-community/apple-sign-in` native plugin |
| Google | `@codetrix-studio/capacitor-google-auth` or deep link round-trip |
| Email magic link | Universal link or in-app WebView with known apex |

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

## Universal links (optional)

Associated domains for `https://app.example.com/auth/*` — more setup, better UX than custom scheme alone.

## TestFlight checklist

- Airplane mode after first launch still renders UI (proves bundled `out/`)
- Apple sign-in does not open external Safari
- Callback URL matches dashboard allow-list exactly

## References

- [Capacitor App API](https://capacitorjs.com/docs/apis/app)
- [Supabase native deep linking](https://supabase.com/docs/guides/auth/native-mobile-deep-linking)
