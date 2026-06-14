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
await PushNotifications.checkPermissions();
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

## References

- [Capacitor Push Notifications](https://capacitorjs.com/docs/apis/push-notifications)
