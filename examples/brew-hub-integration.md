# BrewHub Integration (Abstract)

## Mobile shell

```
Next.js build:mobile → out/
        ↓ cap sync
iOS WKWebView / Android WebView (no server.url in prod)
        ↓
Worker API + Supabase (JWT, upsert_device_token)
```

## Critical production lessons (generalized)

| Lesson | Pattern |
|--------|---------|
| TestFlight blank screen | Remove `server.url`; bundle static export |
| OAuth Safari sheet | Native Apple Sign-In; deep link callback |
| Safe area bounce | `contentInset: 'never'` + CSS env() |
| Push token loss | Listeners before `register()` |
| Chat voice | ElevenLabs via protected function + quota |

## Secret flow

```
Doppler → cap sync (build-time public flags)
Doppler → API Worker / Netlify (RESEND, TWILIO, ELEVENLABS)
Runtime-fetch for high-byte keys where platform requires
```

## Fleet touchpoints

- Customer app: Capacitor + push + OAuth
- Shop iPad: same skill + LAN Pi APIs
- Brain tier: does not run TTS for customer chat if edge proxy exists

## Not in this skill

- Square payment webhooks
- Frank ADK tool routing
- Cloudflare tunnel operator steps
