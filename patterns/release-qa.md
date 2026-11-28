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
doppler run -- npm run cap:sync   # build:mobile + npx cap sync, all under Doppler
# Xcode: Archive → Distribute → TestFlight
```

Run the **build** under Doppler too, not just the sync — `NEXT_PUBLIC_*` values are baked into
the static export at build time, so a `build:mobile` outside `doppler run` ships without them.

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
doppler run -- npm run cap:sync
# Android Studio: Build → Generate Signed Bundle
```

Test gesture nav, notification channels, back button behavior.

## Patches

Plugin code under `node_modules` needs a fix (e.g. a Gradle classpath pin in each plugin's own
`buildscript {}`)? Prefer a **postinstall script** that edits whatever version is installed
over version-locked `patch-package` files, which warn or fail on every plugin bump. Make it
idempotent, skip plugins that are not installed, and **fail the install** when the expected
anchor (e.g. `buildscript {`) is missing — silently dropping a security pin is worse than a
loud install. Pin the script's plugin list against `package.json` in a test so a new plugin
cannot be missed. `patch-package` is still fine for a one-off source fix to a single plugin;
document it and expect to re-roll it on upgrade.

## Store review notes

- **Guideline 4.8 (Login Services):** if a third-party or social login (Google, Facebook, …)
  sets up or signs in the user's primary account, also offer an equivalent login service that
  limits data to name + email, lets the user keep their email private, and does not collect
  app interactions for advertising without consent. Sign in with Apple qualifies; it is not the only option. Exemptions exist (own account
  system only, education/enterprise accounts, government eID, clients for a specific
  third-party service) — check the current guideline text.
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
