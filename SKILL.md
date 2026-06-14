---
name: capacitor-mobile-specialist
description: Capacitor 8 hybrid mobile — iOS TestFlight, Android release, safe areas, push, deep links, OAuth, static export from Next.js, and native plugin discipline.
version: "1.0.0"
tags:
  - capacitor
  - ios
  - android
  - testflight
  - push-notifications
  - safe-area
  - nextjs
when_to_use:
  - Configuring capacitor.config.ts for production vs dev
  - Fixing safe-area, keyboard, or overscroll issues on native WebView
  - Implementing push registration, deep links, or native OAuth (Apple/Google)
  - Preparing TestFlight / Play Store builds from Next.js static export
  - Editing ios/ or android/ native projects (Info.plist, Gradle, entitlements)
invocation_examples:
  - "Why does TestFlight OAuth leave a blank Safari sheet?"
  - "Configure push token upsert with Supabase RPC on iOS"
  - "Review capacitor.config — should server.url be set in production?"
  - "Add safe-area padding for Dynamic Island without contentInset bounce"
disable-model-invocation: true
---

# Capacitor Mobile Specialist

Guidance for **Capacitor 8** shells wrapping a **Next.js static export**. One React codebase serves web + iOS + Android — native folders are thin bridges, not a second app.

## Progressive disclosure map

| Need | Load |
|------|------|
| Config, webDir, server.url | `patterns/capacitor-config.md` |
| Safe area, keyboard, scroll | `patterns/safe-areas-keyboard.md` |
| Push (APNs/FCM) — device side | `patterns/push-notifications.md` |
| Sending APNs from an edge runtime | `patterns/apns-token-auth-edge.md` |
| Deep links + OAuth | `patterns/deep-links-oauth.md` |
| Next.js mobile build | `patterns/nextjs-mobile-export.md` |
| TestFlight / Play release | `patterns/release-qa.md` |
| ios/ android/ edits | `patterns/native-project-discipline.md` |
| Mistakes | [anti-patterns.md](anti-patterns.md) |
| Abstract wiring | [examples/brew-hub-integration.md](examples/brew-hub-integration.md) |
| Links | [references/official-docs-links.md](references/official-docs-links.md) |

## Core principles

1. **Production omits `server.url`** — bundle `out/` locally or TestFlight becomes a remote Safari wrapper.
2. **Native files are sacred** — read before edit; never delete Capacitor boilerplate.
3. **Plugins over custom native code** — `@capacitor/*`, `@capacitor-community/*`, `@capgo/*` first.
4. **Secrets via Doppler at cap sync** — `doppler run -- npm run cap:sync`.
5. **Gate with `Capacitor.isNativePlatform()`** — web must not load native-only dynamic imports.

## Integration

| Skill | Handoff |
|-------|---------|
| `nextjs-specialist` | `build:mobile`, static export, CSP `connect-src` |
| `supabase-specialist` | `upsert_device_token` RPC, mobile auth storage |
| `raspberry-pi-specialist` | POS LAN APIs from shop iPad |
| `cloudflare-specialist` | Edge API from native fetch shim |

## Book-to-skill

`references/book-summaries/` — run `node scripts/validate-skill.mjs`.
