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

Use `@capacitor/status-bar` on native only — set style once at boot; avoid per-route flicker.

## Android edge-to-edge

Capacitor 8+ edge-to-edge: use CSS safe-area on notched devices; test gesture nav bar overlap on Pixel.

## References

- [Capacitor Keyboard](https://capacitorjs.com/docs/apis/keyboard)
- [env(safe-area-inset-*)](https://developer.mozilla.org/en-US/docs/Web/CSS/env)
