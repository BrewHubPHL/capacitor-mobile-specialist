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

### TestFlight specifics

- **Build number must be unique and monotonic.** App Store Connect rejects a re-upload
  with a build number already used for that version. Bump `CFBundleVersion`
  (`versionCode`-equivalent) every upload, even for the same marketing version.
- **Processing can take minutes to an hour.** "Missing Compliance" blocks the build
  from testers — set `ITSAppUsesNonExemptEncryption` in `Info.plist` (usually `false`
  for standard HTTPS) to skip the manual export-compliance prompt.
- **Upload dSYMs** so crash reports symbolicate. Xcode Organizer includes them in the
  archive by default; verify if you strip symbols in Release.
- **Sandbox vs production APNs:** TestFlight builds use the **production** APNs
  environment, not sandbox — test push against `api.push.apple.com`, not the sandbox host.

## Android

```bash
doppler run -- npx cap sync android
# Android Studio: Build → Generate Signed Bundle
```

Test gesture nav, notification channels, back button behavior.

## Patches

`patch-package` for community plugin fixes — document in README; re-apply after `npm install`.

## Store review notes

- **Sign in with Apple is required** if you offer any third-party social login
  (Google/Facebook) — Apple rejects apps that omit it (Guideline 4.8).
- Privacy nutrition labels (App Store) and Data Safety form (Play) must declare data
  collected via the WebView **and** the push token / device id.
- A WebView that's "just a website" gets rejected (Guideline 4.2) — make sure native
  capabilities (push, deep links, camera, etc.) are actually used and visible.
- Provide a working **demo account** in App Review notes if sign-in gates the app.

## Common rejections & fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| Blank screen on TestFlight, fine in dev | `server.url` left in prod config | Remove it; bundle `out/` locally (see `capacitor-config.md`) |
| "Missing Compliance" stuck | Export-compliance prompt unanswered | Set `ITSAppUsesNonExemptEncryption` in `Info.plist` |
| Push works in dev, silent in TestFlight | Sending to sandbox APNs | TestFlight = production APNs host |
| Build won't upload | Reused build number | Bump `CFBundleVersion` / `versionCode` |
| Crash logs unreadable | Missing dSYMs | Upload dSYMs with the archive |

## References

- [Capacitor iOS](https://capacitorjs.com/docs/ios)
- [Capacitor Android](https://capacitorjs.com/docs/android)
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
