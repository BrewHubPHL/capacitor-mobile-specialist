# Native Project Discipline

**Impact:** CRITICAL  
**Tags:** ios, android, xcode, gradle

## Rules

1. **Read before edit** — `Info.plist`, `AppDelegate.swift`, `build.gradle`, `AndroidManifest.xml`
2. **Append, don't replace** — find insertion point (above `buildTypes`, end of class)
3. **Never delete** Capacitor registration lines
4. **Swift on iOS, Kotlin/Java on Android** — no JSX in native folders
5. **Plugins first** — custom native code only when no maintained plugin exists

## Common edits

| Task | Where |
|------|-------|
| URL scheme | `Info.plist` URL types; `AndroidManifest` intent-filter |
| Push entitlement | Xcode Signing & Capabilities |
| Microphone (voice) | `NSMicrophoneUsageDescription` |
| ATS / cleartext | Dev only; production HTTPS |

## Environment injection

Native code cannot read `.env`. Options:

- Build-time via Xcode build phases / Gradle `resValue`
- Runtime config fetched from JS after app boot
- `doppler run` wrapping `cap sync` for JS-accessible `process.env` at build time

## CI

Do not commit `Pods/` or `.gradle` caches. Use `npx cap sync` in release pipeline after web build artifact.

## References

- [Capacitor Custom Native Code](https://capacitorjs.com/docs/plugins/workflow)
