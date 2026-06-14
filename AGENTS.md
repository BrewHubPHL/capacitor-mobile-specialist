# AGENTS.md

Navigation for `capacitor-mobile-specialist` — Capacitor 8 shells wrapping a Next.js
static export. One React codebase serves web + iOS + Android; the native folders are thin
bridges, not a second app.

## Load order

1. `SKILL.md` — `when_to_use` + progressive-disclosure map
2. One `patterns/*.md` for the task at hand
3. `anti-patterns.md` **before** editing anything under `ios/` or `android/`
4. `examples/brew-hub-integration.md` for abstract product wiring (no secrets)

## Patterns at a glance

| File | Use when |
|------|----------|
| `patterns/capacitor-config.md` | `capacitor.config.ts`, `webDir`, `server.url`, prod vs dev |
| `patterns/safe-areas-keyboard.md` | Notch / Dynamic Island insets, keyboard resize, overscroll |
| `patterns/push-notifications.md` | Device registration, token address book (RPC) |
| `patterns/apns-token-auth-edge.md` | Sending APNs from a serverless edge runtime (token/ES256 auth) |
| `patterns/deep-links-oauth.md` | Universal Links, App Links, native OAuth sheets |
| `patterns/nextjs-mobile-export.md` | `build:mobile`, static export, CSP `connect-src` |
| `patterns/release-qa.md` | TestFlight / Play submission, signing, common rejections |
| `patterns/native-project-discipline.md` | Safe edits to `ios/` and `android/` |

## Working rules

- **Read native files before editing.** Capacitor regenerates parts of `ios/` and
  `android/`; never delete boilerplate or hand-merge what `cap sync` owns.
- **Production omits `server.url`.** Bundle `out/` locally or the app ships as a remote
  Safari wrapper.
- **Gate native-only code** behind `Capacitor.isNativePlatform()` so the web build never
  imports native plugins.
- **Secrets via Doppler at sync time** (`doppler run -- npm run cap:sync`), never
  committed into the native projects.

## Pair with

- `nextjs-specialist` — `build:mobile`, static export, mobile CSP
- `supabase-specialist` — `upsert_device_token` RPC, mobile auth storage
- `cloudflare-specialist` — Workers/edge sender for push (see `apns-token-auth-edge.md`)
- `raspberry-pi-specialist` — POS / LAN APIs reached from a shop tablet

## Operating principles

The fleet-wide philosophy (zero-trust the client, fail closed, idempotency on the money
path, etc.) lives in [PRINCIPLES.md](PRINCIPLES.md). Apply it on top of the domain
patterns in this repo.
