# Release & QA

**Impact:** HIGH  
**Tags:** testflight, play-store, signing

## Pre-flight

| Check | Pass criteria |
|-------|---------------|
| No `server.url` in prod config | Bundled `out/` loads offline |
| `build:mobile` used for sync | Mobile chunks present |
| Icons + splash | `@capacitor/assets` or manual xcassets |
| Version bump | `package.json` + native `CFBundleShortVersionString` / `versionCode` |
| Secrets | Doppler during sync, not committed |

## iOS TestFlight

```bash
npm run build:mobile
doppler run -- npx cap sync ios
# Xcode: Archive → Distribute → TestFlight
```

Verify on device: sign-in, push permission, safe-area on notched phone, keyboard over chat input.

## Android

```bash
doppler run -- npx cap sync android
# Android Studio: Build → Generate Signed Bundle
```

Test gesture nav, notification channels, back button behavior.

## Patches

`patch-package` for community plugin fixes — document in README; re-apply after `npm install`.

## Store review notes

- Explain Apple Sign-In if other social logins exist
- Privacy nutrition labels for data collected via WebView + push token

## References

- [Capacitor iOS](https://capacitorjs.com/docs/ios)
- [Capacitor Android](https://capacitorjs.com/docs/android)
