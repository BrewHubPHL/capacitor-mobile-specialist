# Push Notifications

**Impact:** HIGH  
**Tags:** apns, fcm, push, supabase

## Plugin

`@capacitor/push-notifications` (or Firebase Messaging wrapper if FCM-first).

## Registration order

```typescript
// WRONG: register() then addListener('registration')
// RIGHT:
PushNotifications.addListener('registration', async ({ value }) => {
  await supabase.rpc('upsert_device_token', {
    p_token: value,
    p_platform: Capacitor.getPlatform(),
  });
});
let perm = await PushNotifications.checkPermissions();
if (perm.receive === 'prompt' || perm.receive === 'prompt-with-rationale') {
  perm = await PushNotifications.requestPermissions();
}
if (perm.receive === 'granted') await PushNotifications.register();
```

Attach listeners **before** `register()` or the first token event is lost.

## Server-side address book

| Requirement | Pattern |
|-------------|---------|
| Bind token to user | `SECURITY DEFINER` RPC with `auth.uid()` |
| Reclaim device on login | `UNIQUE(token)` upsert |
| No client INSERT policy | RLS: SELECT/DELETE own rows only |
| Stale tokens | Delete other rows for same user+platform when token changes |

## iOS prerequisites

- Xcode capability: Push Notifications
- APNs key in Firebase or direct APNs provider
- Provisioning profile includes push entitlement

## Android

`google-services.json`; notification channels for Android 8+.

## Sending push from the server

The device registration above is only half the loop — something has to *send*. If your
sender runs on a **serverless edge runtime** (Cloudflare Workers and similar), the naive
`fetch()` to APNs fails (APNs is HTTP/2-only; Node-style cert auth isn't available in the
isolate). Use **token-based ES256 auth signed with WebCrypto** — full receipt, working
code, and how to smoke-test without a device in
[apns-token-auth-edge.md](apns-token-auth-edge.md).

For FCM (Android), send via the FCM v1 HTTP API with an OAuth2 access token minted from a
service account — also doable from the edge with WebCrypto-signed JWTs.

## References

- [Capacitor Push Notifications](https://capacitorjs.com/docs/apis/push-notifications)
- [Token-auth APNs from an edge runtime](apns-token-auth-edge.md)
