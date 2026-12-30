<div align="center">

# NOJI

Official cross-platform mobile shopping application for the Saudi fashion brand NOJI.

[![Flutter](https://img.shields.io/badge/Flutter-3.44%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.12%2B-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![BLoC](https://img.shields.io/badge/State-flutter__bloc%209.1-00B4AB)](https://pub.dev/packages/flutter_bloc)
[![InAppWebView](https://img.shields.io/badge/WebView-InAppWebView%206.1-333333)](https://pub.dev/packages/flutter_inappwebview)
[![OneSignal](https://img.shields.io/badge/Push-OneSignal%20v5-E54B4D?logo=onesignal&logoColor=white)](https://pub.dev/packages/onesignal_flutter)
[![Platforms](https://img.shields.io/badge/Platforms-iOS%20%7C%20Android-0C4A3E)](#overview)
[![App Store](https://img.shields.io/badge/App%20Store-Live-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/us/app/noji/id6840901907)

</div>

---

## Overview

**NOJI** is the official cross-platform mobile shopping application for the Saudi fashion brand NOJI ([nojiksa.com](https://nojiksa.com)), built to deliver a fast, native-feeling storefront experience on iOS and Android with resilient caching, custom URL routing, and production push notifications.

| Area | Implementation |
| --- | --- |
| **Platform Support** | iOS 15.0+ and Android (`com.brackets.noji`, release builds minified with R8) |
| **Store Availability** | iOS live on the [Apple App Store](https://apps.apple.com/us/app/noji/id6840901907); Android currently under Google Play review |
| **Storefront Integration** | `https://nojiksa.com/` powered by `flutter_inappwebview` with headless prewarming, keep-alive, DOM cleanup, and a native 4-tab bottom bar |
| **Push Infrastructure** | OneSignal Flutter SDK `5.8.0` (`com.onesignal:OneSignal:5.11.0` / `com.onesignal:core:5.11.0` + FCM on Android; `OneSignalXCFramework: 5.8.1` + production APNs on iOS) |
| **Automated Testing** | 222 passing unit and widget tests across 22 test files (`flutter test`) |

---

## Features

- **Hybrid WebView Storefront & Caching**
  - Prewarms the storefront on startup using `HeadlessInAppWebView` and `InAppWebViewKeepAlive` (`WebviewPrewarmer`) so initial navigation renders faster.
  - Configures persistent cookies, DOM storage, `USE_PROTOCOL_CACHE_POLICY`, and dynamic Android cache-mode switching (`LOAD_DEFAULT` online to `LOAD_CACHE_ELSE_NETWORK` when confirmed offline).
  - Applies platform-specific user agents: keeps WebKit's native user agent with Safari tokens on iOS (phone and iPad) for Cloudflare Turnstile compatibility, uses the default user agent on Android tablets, and applies a mobile user agent on Android phones.
  - Injects main-frame `UserScript` enhancements (`DomCleanerScript` / `DomCleanerCss`) to remove web announcement/marquee banners, suppress tap highlights and non-input touch callouts, and synchronize the storefront mobile menu drawer with the native bottom bar via the `navDrawer` JavaScript handler.
  - Provides a native 4-tab bottom navigation bar (`Home`, `Categories`, `Cart`, `Account`) that adapts its labels and directionality (`ar` / `en`) to the storefront page, automatically hides on `/auth`, `/checkout`, `/payment`, and `sso.zid.store` routes, and scrolls to top or reloads on active-tab re-tap.

- **External URL & Deep-Link Routing**
  - Restricts in-app WebView browsing to verified storefront and Zid SSO hosts (`nojiksa.com`, `sso.zid.store`, `zid.store`, `zid.sa`, and their subdomains) plus inline schemes (`about`, `data`, `blob`).
  - Allows non-communication subframe navigations (such as embedded verification iframes) without disrupting the page.
  - Intercepts external communication links (`tel:`, `mailto:`, `whatsapp:`, `wa.me`, `whatsapp.com`) and all non-internal external URLs, handing them off to native apps via `url_launcher` (`LaunchMode.externalApplication`).
  - Handles iOS `onCreateWindow` actions by loading internal hosts in the same WebView and opening external hosts outside the app.
  - Routes tapped OneSignal push notifications containing validated `https://nojiksa.com` (or subdomain) URLs directly into the in-app WebView for both warm and cold launches (`OneSignalService.sanitizeUrl`).

- **Offline Detection & Graceful Recovery**
  - Debounces `connectivity_plus` events (`1500 ms`) and confirms actual reachability via DNS lookup plus an HTTPS `HEAD` probe to `nojiksa.com` (`ConnectivityGuard`) to avoid false offline flashes.
  - Filters WebView errors through `OfflineErrorPolicy` so sub-resource failures, HTTP 4xx/5xx responses, and cancelled/aborted navigations do not dismiss the rendered storefront.
  - Preserves the mounted WebView stack and `failedUrl` behind an Arabic recovery screen (`OfflineView`) with one-tap retry.

- **Production OneSignal v5 Push Notifications**
  - **Android**: Custom Kotlin `NotificationServiceExtension` annotated with `@Keep` (preserving reflection instantiation under R8 release minification) implementing `com.onesignal.notifications.INotificationServiceExtension`; creates and enforces a dedicated `IMPORTANCE_HIGH` heads-up channel (`noji_high_importance_v1`, `"إشعارات نوجي"`) with sound, vibration, badge, and public lock-screen visibility; provides pure-white monochrome `ic_stat_onesignal_default.png` icons across `mdpi` through `xxxhdpi`; and clears fallback large icons (`setLargeIcon(null)`) when a push does not carry a distinct remote `bigPicture` or `largeIcon` URL.
  - **iOS**: Production APNs capability (`aps-environment = production`) configured in `ios/Runner/Runner.entitlements` and linked via `CODE_SIGN_ENTITLEMENTS` across `Debug`, `Release`, and `Profile` configurations of the `Runner` target, paired with `remote-notification` background mode and `OneSignal_suppress_launch_urls = true` in `Info.plist`.
  - **Flutter SDK Lifecycle**: Configures verbose logging only in `kDebugMode` prior to awaiting `OneSignal.initialize(...)`, registers idempotent click and foreground-display listeners (calling `event.preventDefault()` before `event.notification.display()` to prevent duplicate foreground alerts in `onesignal_flutter` `5.8.0`), requests permission once cleanly after initialization, and includes a post-onboarding Arabic permission bottom sheet (`NotificationPromptManager`) with a 3-day cooldown (up to 3 prompts).

- **Arabic RTL Experience, Branding & Onboarding**
  - Runs the app shell in Arabic RTL (`Directionality(textDirection: TextDirection.rtl)`) with clamped text scaling (`0.9`–`1.3`) and responsive phone/tablet layout helpers.
  - Includes a branded native splash (`flutter_native_splash`), animated Flutter splash (`SplashScreen`), responsive 3-slide onboarding (`OnboardingScreen`), in-app Arabic privacy policy (`PrivacyPolicyScreen`), and adaptive/monochrome launcher icons (`flutter_launcher_icons`).

- **State Management & Automated Testing**
  - Manages Splash, Onboarding, and WebView lifecycles with `flutter_bloc` (`Cubit`) and immutable `Equatable` states.
  - Backed by 222 automated tests covering WebView settings, cache mode switching, URL routing, DOM cleanup scripts, offline reachability policy, bottom-bar language syncing, OneSignal URL sanitization, prompt scheduling, and responsive UI layouts.

---

## Architecture

NOJI separates Flutter presentation and state management (`flutter_bloc`), WebView runtime services (prewarming, caching, DOM cleanup, URL interception, offline reachability), and native push pipelines (Android FCM + Kotlin `INotificationServiceExtension`, iOS APNs).

```mermaid
flowchart LR
    UI["Flutter UI & Cubits (Splash, Onboarding, WebviewCubit)"] --> WV["WebView Engine (InAppWebView, Prewarmer, Cache & DOM Scripts)"]
    UI --> Offline["ConnectivityGuard & OfflineErrorPolicy"]
    WV --> Router["UrlHandlerService (Allowlist & External Schemes)"]
    Router -->|Internal hosts| Store["NOJI Storefront (nojiksa.com & Zid SSO)"]
    Router -->|tel, mailto, whatsapp, external| ExtApps["Native Apps & System Browser"]

    OS["OneSignalService (Dart SDK v5)"] -->|Click deep-link URL| WV
    OS --> AndroidPush["Android Native (MainActivity + NotificationServiceExtension / FCM)"]
    OS --> IOSPush["iOS Native (Runner.entitlements / Production APNs)"]
```

Separating these layers keeps the WebView responsive (prewarming and debounced connectivity probes prevent redundant reloads and false error screens), maintainable (routing, offline classification, and URL sanitization are isolated in pure Dart classes covered by unit tests), and store-compliant (external communication links leave the WebView cleanly, iOS retains native WebKit/Safari compatibility and valid APNs entitlements, and Android handles high-importance channels and monochrome icons natively without modifying WebView code).

---

## Project Structure

### Flutter Source (`lib/`)

```text
lib/
├── main.dart
├── core/
│   ├── constants/        # AppConstants (storefront URL, allowed hosts, OneSignal App ID)
│   ├── responsive/       # Breakpoints, ResponsiveContext, OrientationManager
│   ├── services/         # CacheHelper, OneSignalService, NotificationPromptManager
│   ├── theme/            # AppColors, AppTheme
│   └── widgets/          # NotificationPermissionPrompt, PoweredByHout
└── features/
    ├── onboarding/
    │   ├── cubit/        # OnboardingCubit, OnboardingState
    │   ├── models/       # OnboardingItem
    │   └── presentation/
    │       ├── screens/  # OnboardingScreen
    │       └── widgets/  # Portrait/landscape slides, indicators, bottom bar
    ├── privacy/
    │   ├── data/         # PolicySection, Arabic privacy policy sections
    │   └── presentation/
    │       ├── screens/  # PrivacyPolicyScreen
    │       └── widgets/  # Header, highlights, expandable tiles, contact block
    ├── splash/
    │   ├── cubit/        # SplashCubit, SplashState
    │   └── presentation/
    │       ├── screens/  # SplashScreen
    │       └── widgets/  # AnimatedLogo, AnimatedGoldLine, SplashView
    └── webview/
        ├── data/         # WebviewSettings, UrlHandlerService, ConnectivityGuard,
        │   │             # OfflineErrorPolicy, WebviewPrewarmer, NavRoutes,
        │   │             # BarLanguageHelper, WebviewTiming, WebviewDiagnostics
        │   └── dom/      # DomCleanerCss, DomCleanerScript
        └── presentation/
            ├── cubit/    # WebviewCubit, WebviewState, WebviewOfflineDelegate
            ├── screens/  # MainWebViewScreen
            └── widgets/  # WebviewContentView, WebviewBrowserPane, OfflineView,
                │         # WebviewNavHelper, DiagnosticsDialog, status overlays
                └── bottom_nav/ # SolidBottomNavBar, NavTabItem, NavBarStyle, NavIndicatorLine
```

### Key Native Push Files (`android/` & `ios/`)

- **Android**
  - `android/app/src/main/AndroidManifest.xml` — `POST_NOTIFICATIONS` permission, OneSignal accent color (`FF0C4A3E`), `com.onesignal.suppressLaunchURLs`, `com.onesignal.NotificationServiceExtension`, `com.google.firebase.messaging.default_notification_channel_id`, and external URL `<queries>`.
  - `android/app/src/main/kotlin/com/brackets/noji/NotificationServiceExtension.kt` — `@Keep` Kotlin `INotificationServiceExtension` creating channel `noji_high_importance_v1`, applying `PRIORITY_HIGH` / `DEFAULT_ALL`, and suppressing duplicate fallback large icons.
  - `android/app/src/main/kotlin/com/brackets/noji/MainActivity.kt` — creates the `noji_high_importance_v1` notification channel during `onCreate`.
  - `android/app/build.gradle.kts` — applies `com.google.gms.google-services`, enables R8 minification/resource shrinking for release builds, and declares `com.onesignal:core:5.11.0`.
  - `android/app/src/main/res/drawable-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_stat_onesignal_default.png` — monochrome white-on-transparent status bar notification icons.
- **iOS**
  - `ios/Runner/Runner.entitlements` — declares `aps-environment = production`.
  - `ios/Runner.xcodeproj/project.pbxproj` — links `Runner.entitlements` via `CODE_SIGN_ENTITLEMENTS` on the `Runner` target (`Debug`, `Release`, and `Profile`).
  - `ios/Runner/Info.plist` — configures `UIBackgroundModes` (`remote-notification`), `OneSignal_suppress_launch_urls` (`true`), `LSApplicationQueriesSchemes`, and camera/photo usage descriptions.

---

## Tech Stack

| Layer | Package / Tool | Version / Details |
| --- | --- | --- |
| Framework & Language | Flutter / Dart | Dart SDK `^3.12.0` (Flutter `>=3.44.0`) |
| State Management | `flutter_bloc`, `equatable` | `^9.1.1`, `^3.0.0` |
| Hybrid WebView | `flutter_inappwebview` | `^6.1.5` |
| Push Notifications | `onesignal_flutter` | `^5.8.0` (Android SDK `5.11.0`, iOS XCFramework `5.8.1`) |
| Connectivity & Persistence | `connectivity_plus`, `shared_preferences` | `^7.3.2`, `^2.5.6` |
| External Routing & Icons | `url_launcher`, `cupertino_icons` | `^6.3.3`, `^1.0.8` |
| Native Android | Kotlin, Android Gradle Plugin, Google Services, R8 | Kotlin `2.4.0`, AGP `9.1.0`, `google-services` `4.4.2`, Java 17 |
| Native iOS | Swift, Xcode, APNs Entitlements | iOS 15.0+ deployment target, Swift 5.0 |
| Tooling & Quality | `flutter_lints`, `flutter_launcher_icons`, `flutter_native_splash` | `^6.0.0`, `^0.14.4`, `^2.4.4` |

---

## Getting Started

### Prerequisites

- Flutter SDK `>=3.44.0` with Dart `>=3.12.0`
- Android Studio / Android SDK with JDK 17 (for Android builds)
- Xcode on macOS with an Apple Developer signing identity and Push Notifications provisioning profile for `com.brackets.noji` (for iOS builds)

### Setup & Local Development

```bash
git clone https://github.com/M-I-Fekry/noji.git
cd noji
flutter pub get
flutter test
flutter run
```

### Configuration Files

- **Storefront Base URL & Allowed Hosts**: `lib/core/constants/app_constants.dart` (`AppConstants.baseUrl`, `AppConstants.allowedHosts`) and tab route paths in `lib/features/webview/data/nav_routes.dart`.
- **OneSignal App ID**: `lib/core/constants/app_constants.dart` (`AppConstants.oneSignalAppId`).
- **Android Push & Release Signing**: Provide Firebase configuration in `android/app/google-services.json` and local release signing credentials in `android/key.properties` (loaded by `android/app/build.gradle.kts`). Never commit private keystores or credentials.
- **iOS Push Signing**: Ensure the `com.brackets.noji` App ID has Push Notifications enabled in Apple Developer Portal and regenerate the provisioning profile matching `ios/Runner/Runner.entitlements`.

### Release Builds

```bash
# Android App Bundle (Google Play)
flutter build appbundle --release

# Android APK
flutter build apk --release

# iOS IPA (run on macOS with valid signing/provisioning)
flutter build ipa --release
```

---

## Roadmap

- [x] Hybrid WebView storefront (`nojiksa.com`) with headless prewarming, caching policies, and DOM cleanup
- [x] Smart URL interception (`tel`, `mailto`, `whatsapp`, external hosts) and Zid SSO handling
- [x] Push notification deep-linking to validated `nojiksa.com` product and collection URLs
- [x] Debounced connectivity guard, reachability probing, and offline recovery UI
- [x] Android `IMPORTANCE_HIGH` heads-up channel, `@Keep` Kotlin `INotificationServiceExtension`, and monochrome notification icons
- [x] iOS production APNs capability (`Runner.entitlements`) and deduplicated foreground push display
- [x] Automated unit and widget test suite (222 tests)
- [x] Apple App Store release (live)
- [ ] Google Play Store release (in review)
- [ ] iOS Notification Service Extension for rich-media push attachments and campaign outcome analytics
- [ ] Expanded English localization across native screens (onboarding, offline view, privacy policy, and notification prompt beyond the bilingual bottom navigation bar)
- [ ] Native share sheet enhancements for sharing storefront products directly from the app

---

## Contributing

Contributions are welcome. Please open an issue to discuss substantial changes first, keep pull requests focused, follow the existing `flutter_lints` rules, and run `flutter analyze` and `flutter test` before submitting.

---

## Author

- [M-I-Fekry](https://github.com/M-I-Fekry)
