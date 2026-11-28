# Safe Areas & Keyboard

**Impact:** HIGH  
**Tags:** ios, safe-area, keyboard, css

## iOS WebView inset

Use `contentInset: 'never'` so UIKit does not auto-shift content on keyboard or Dynamic Island changes. You own safe-area math in CSS.

```css
:root {
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
}

.app-header {
  padding-top: max(var(--safe-top), 12px);
}

.app-footer {
  padding-bottom: max(var(--safe-bottom), 12px);
}
```

## Keyboard

```typescript
plugins: {
  Keyboard: { resize: 'none' },
}
```

Listen for `keyboardWillShow` / `keyboardWillHide` and adjust fixed footers manually. `resize: 'body'` fights fixed chat composers.

## Scroll

Keep `scrollEnabled: true` when `body` is the scroll container. Disabling UIScrollView freezes content taller than the viewport.

## Status bar

Capacitor 8 has two status-bar APIs. Pick one per app and say which in the config:

| Need | Use |
|------|-----|
| WebView drawn **under** the status bar (`overlaysWebView`), or a status-bar background colour | `@capacitor/status-bar` — Capacitor calls it the legacy plugin, but System Bars does not support `setOverlaysWebView()` / `setBackgroundColor()` |
| Pure edge-to-edge: style + show/hide of status and navigation bars only | `SystemBars` from `@capacitor/core` (bundled, no extra package) |

With `@capacitor/status-bar`, set the overlay **declaratively** in `capacitor.config.ts`
(`plugins.StatusBar.overlaysWebView: true`) so `env(safe-area-inset-top)` is correct on the
first paint; a runtime `setOverlaysWebView(true)` alone leaves the inset at `0px` until it runs,
which shows as a content-under-notch flash on cold start. Keep a runtime call at boot as a
backup and set the style once there — never per route (flicker). Native only.

## Android edge-to-edge

Capacitor 8+ edge-to-edge: use CSS safe-area on notched devices; test gesture nav bar overlap on Pixel.

Older Android WebViews (Chromium < 140) report wrong `env(safe-area-inset-*)` values. The
bundled SystemBars plugin's Android-only `insetsHandling` setting works around it: `css`
(the default) also injects `--safe-area-inset-*` CSS variables, `native` pads the WebView, and
`disable` leaves insets entirely to your code. If you read `env()` directly, test on an old
WebView; if you rely on the injected `--safe-area-inset-*` vars, leave `insetsHandling` on `css`.
Check the current System Bars docs before changing it — the default is documented to move to
`native` in Capacitor 9.

## References

- [Capacitor Keyboard](https://capacitorjs.com/docs/apis/keyboard)
- [Capacitor System Bars](https://capacitorjs.com/docs/apis/system-bars) · [Status Bar](https://capacitorjs.com/docs/apis/status-bar)
- [env(safe-area-inset-*)](https://developer.mozilla.org/en-US/docs/Web/CSS/env)
