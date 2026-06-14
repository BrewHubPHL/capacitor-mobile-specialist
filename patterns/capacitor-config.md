# Capacitor Config

**Impact:** CRITICAL  
**Tags:** capacitor, webDir, server.url

## Production shape

```typescript
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.example.app',
  appName: 'MyApp',
  webDir: 'out',
  iosScheme: 'https', // secure origin for Web Crypto + payment SDKs
  plugins: {
    Keyboard: { resize: 'none' },
    PushNotifications: { presentationOptions: ['badge', 'sound', 'alert'] },
  },
  ios: {
    contentInset: 'never',
    scrollEnabled: true,
  },
};
export default config;
```

## `server.url` rule

| Environment | `server.url` |
|-------------|--------------|
| Production / TestFlight | **Omitted** — load bundled `webDir` |
| Local dev live reload | Gitignored `capacitor.config.dev.ts` with LAN or `localhost` |

With `server.url` set, the native shell is a remote browser tab. Static export chunks (including mobile-only code paths) never load.

## Sync workflow

```bash
npm run build:mobile   # NEXT_PUBLIC_IS_MOBILE=true static export
doppler run -- npx cap sync ios
doppler run -- npx cap sync android
```

## Plugin blocks

Declare plugin config in `capacitor.config.ts` (Google Auth client IDs, push presentation options) — not in native files when the plugin supports it.

## References

- [Capacitor Configuration](https://capacitorjs.com/docs/config)
