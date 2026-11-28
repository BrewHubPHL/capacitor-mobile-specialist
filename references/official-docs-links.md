# Official Docs Links

Curated index for Capacitor 8 + Next.js static export. The patterns carry opinionated production decisions; use these links for schema details, native setup, and store requirements.

## Config & workflow

- [Capacitor Docs (v8)](https://capacitorjs.com/docs) — entry point
- [Configuration (full schema)](https://capacitorjs.com/docs/config) — `webDir`, `server.*`, `ios.contentInset`, `SystemBars`, `buildOptions`
- [Configuring Your App](https://capacitorjs.com/docs/basics/configuring-your-app) — Capacitor config vs native project config
- [Development Workflow](https://capacitorjs.com/docs/basics/workflow) — `cap sync`, `cap run`, `cap build`, `cap open`
- [Live Reload](https://capacitorjs.com/docs/guides/live-reload) — dev-only `server.url` and `cleartext` (never production)
- [CLI Reference](https://capacitorjs.com/docs/cli) — command list and flags

## Guides

- [Deep Links](https://capacitorjs.com/docs/guides/deep-links) — Universal Links, App Links, `.well-known` association files
- [Push Notifications — Firebase](https://capacitorjs.com/docs/guides/push-notifications-firebase) — FCM/APNs native setup walkthrough
- [Splash Screens and Icons](https://capacitorjs.com/docs/guides/splash-screens-and-icons) — `@capacitor/assets` generate workflow
- [Autofill Credentials](https://capacitorjs.com/docs/guides/autofill-credentials) — `server.hostname` + Associated Domains for password managers

## iOS

- [iOS overview](https://capacitorjs.com/docs/ios)
- [Configuring iOS](https://capacitorjs.com/docs/ios/configuration) — Info.plist, capabilities, Associated Domains, iPadOS 26 compatibility
- [Deploying to App Store](https://capacitorjs.com/docs/ios/deploying-to-app-store) — TestFlight / App Store submission pointers
- [Privacy Manifest](https://capacitorjs.com/docs/ios/privacy-manifest) — `PrivacyInfo.xcprivacy` for required-reason API declarations
- [Swift Package Manager](https://capacitorjs.com/docs/ios/spm) — new projects and CocoaPods → SPM migration

## Android

- [Android overview](https://capacitorjs.com/docs/android)
- [Configuring Android](https://capacitorjs.com/docs/android/configuration) — manifest, intent filters, App Links, `custom_url_scheme`
- [Deploying to Google Play](https://capacitorjs.com/docs/android/deploying-to-google-play) — Play Store submission pointers
- [Troubleshooting Android](https://capacitorjs.com/docs/android/troubleshooting) — Gradle sync, plugin-not-implemented, ProGuard

## Plugin APIs

- [App](https://capacitorjs.com/docs/apis/app) — `appUrlOpen`, `getLaunchUrl`, back button
- [Push Notifications](https://capacitorjs.com/docs/apis/push-notifications) — registration, listeners, presentation options
- [Keyboard](https://capacitorjs.com/docs/apis/keyboard) — resize mode, show/hide events
- [System Bars](https://capacitorjs.com/docs/apis/system-bars) — bundled with `@capacitor/core` in Cap 8; edge-to-edge style/visibility; Android `insetsHandling` (default `css` also injects `--safe-area-inset-*`). No `setOverlaysWebView()` / `setBackgroundColor()`
- [Status Bar](https://capacitorjs.com/docs/apis/status-bar) — the "legacy functionality" plugin; still the one to use when you need `overlaysWebView` or a background colour (see `safe-areas-keyboard.md`)
- [Splash Screen](https://capacitorjs.com/docs/apis/splash-screen) — programmatic show/hide after assets generation

## Upgrades

- [Updating to Capacitor 8.0](https://capacitorjs.com/docs/updating/8-0) — breaking changes and migration steps
- [Updating plugins to 8.0](https://capacitorjs.com/docs/updating/plugins/8-0) — community plugin compatibility

## Community plugins

- [`@capgo/capacitor-social-login`](https://github.com/Cap-go/capacitor-social-login) — Apple + Google (and others) native sign-in; peer `@capacitor/core >=8`, ships `Package.swift`
- [Social Login docs (Capgo)](https://capgo.app/docs/plugins/social-login/) — provider setup, `initialize()` options

**Do not use on Capacitor 8 / SPM** (kept for reference only):

- [Apple Sign-In (`@capacitor-community/apple-sign-in`)](https://github.com/capacitor-community/apple-sign-in) — `Package.swift` pins `capacitor-swift-pm` below 8; conflicts with Cap 8 SPM resolution
- [Google Auth (`@codetrix-studio/capacitor-google-auth`)](https://github.com/CodetrixStudio/CapacitorGoogleAuth) — unmaintained (last publish 2024, peer Cap ^6), CocoaPods only

## Auth

- [Supabase native deep linking](https://supabase.com/docs/guides/auth/native-mobile-deep-linking)

## Next.js

- [Static exports](https://nextjs.org/docs/app/building-your-application/deploying/static-exports)

## Ionic Framework (v8)

This skill assumes **Capacitor + Next.js**, not Ionic UI components. Ionic and Capacitor share the same parent (OutSystems); these links cover WebView behavior, debugging, store signing, and CSP that Capacitor docs omit. Skip Ionic component/theming/React integration guides unless the app adds `@ionic/*`.

### Core concepts

- [Ionic Docs (v8)](https://ionicframework.com/docs) — entry point
- [Web View](https://ionicframework.com/docs/core-concepts/webview) — WKWebView, CORS in native shells, `Capacitor.convertFileSrc()`
- [Cross Platform](https://ionicframework.com/docs/core-concepts/cross-platform) — hybrid vs browser API fallbacks (prefer `Capacitor.isNativePlatform()` in this skill)

### Developing

- [Keyboard](https://ionicframework.com/docs/developing/keyboard) — `inputmode`, `enterkeyhint`; native theme/accessory bar → Capacitor Keyboard plugin
- [Development Tips](https://ionicframework.com/docs/developing/tips) — npm permission errors, dependency updates, debugger breakpoints
- [Developing for iOS](https://ionicframework.com/docs/developing/ios) — redirects to Capacitor iOS docs (legacy Cordova guide linked from there)
- [Developing for Android](https://ionicframework.com/docs/developing/android) — redirects to Capacitor Android docs

### Deployment

- [iOS App Store](https://ionicframework.com/docs/deployment/app-store) — signing certs, Archive → Upload, version bump checklist
- [Google Play Store](https://ionicframework.com/docs/deployment/play-store) — AAB signing, Play App Signing, `versionCode` increment

### Troubleshooting

- [Debugging](https://ionicframework.com/docs/troubleshooting/debugging) — Safari Web Inspector (iOS), `chrome://inspect` (Android WebView)
- [Native Errors](https://ionicframework.com/docs/troubleshooting/native) — provisioning/profile mismatches, Xcode error 65, Google Play Services version clashes
- [Runtime Issues](https://ionicframework.com/docs/troubleshooting/runtime) — blank WebView, plugin-not-available warnings (mostly Ionic/Angular; skim for blank-screen causes)
- [Build Errors](https://ionicframework.com/docs/troubleshooting/build) — Angular/Ionic compile errors (low relevance for Next.js apps)
- [CORS Errors](https://ionicframework.com/docs/troubleshooting/cors) — API calls blocked in WebView context

### Techniques

- [Security](https://ionicframework.com/docs/techniques/security) — CSP headers and nonce setup (pairs with `nextjs-specialist` mobile CSP)
