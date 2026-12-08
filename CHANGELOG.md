# OnboardID SDK — Changelog

All notable, developer-facing changes to the OnboardID mobile SDKs are documented here.

## Scope

This changelog covers the OnboardID mobile SDKs and their published packages:

| Platform | Package | Registry |
|----------|---------|----------|
| Android | `com.netki:netkisdk` | [Maven Central](https://central.sonatype.com/artifact/com.netki/netkisdk) |
| iOS | `NetkiSDK` | [onboardid-pod](https://github.com/netkicorp/onboardid-pod/releases) (CocoaPods up to 13.1.0) |
| Flutter | `netki_sdk` | [pub.dev](https://pub.dev/packages/netki_sdk) |
| React Native | `@netki/netki-mobilesdk` | [npm](https://www.npmjs.com/package/@netki/netki-mobilesdk) |

All platforms share a single version number, and only changes relevant to SDK integrators and
their end users are listed here.

> **Note on versioning:** Starting with **12.0.0**, every platform ships as a single self-contained
> artifact published to its public registry (see the [Scope](#scope) table above).

---

## [13.2.0] - 2026-12-08

### Added
- **Verifications can record where they took place.** When location is enabled for your business,
  the SDK asks the person once, at the start of the verification, and attaches a single reading to
  what it submits. It is off unless we enable it for you, and **declining never interrupts the
  verification** — it carries on exactly as before, just without a location. If your app already
  supplies coordinates itself, that value is used and the person is not asked at all.
  (Android + iOS)

### Changed
- **Refusing the camera now tells your app why.** Camera access is required, and a refusal used to
  end up as a blank screen on Android and an unexplained error on iOS. Both now close the
  verification and report `CAMERA_PERMISSION_DENIED`, so you can show the person something useful.
  (Android + iOS)
- **iOS asks for the camera earlier.** The camera request now happens as the verification opens,
  alongside the location request, rather than when the camera screen appears. Nothing in your
  integration changes; people simply see the prompt a moment sooner.
- **iOS is installed from its own repository.** CocoaPods stopped accepting new submissions on
  2 December 2026, so from this version the SDK is published to
  [onboardid-pod](https://github.com/netkicorp/onboardid-pod/releases) and installed by tag. See
  the upgrade notes below. Versions up to 13.1.0 remain on CocoaPods and keep working.
- **Android apps inherit two location permissions.** `ACCESS_COARSE_LOCATION` and
  `ACCESS_FINE_LOCATION` are declared by the SDK, so they appear on your Play Store listing even if
  location is not enabled for your business. You can remove them — see below. (Android)

### Upgrading from 13.1.x
- **iOS — change how you install the SDK.** Replace the version line in your `Podfile` with the
  release tag:

  ```ruby
  pod 'NetkiSDK', :git => 'https://github.com/netkicorp/onboardid-pod.git', :tag => '13.2.0'
  ```

  Upgrading later means changing the tag. If your `Podfile` names any sources of its own, keep
  `source 'https://cdn.cocoapods.org/'` among them, or every *other* pod in your project stops
  resolving.
- **iOS — add a location description if location is enabled for you.** Add
  `NSLocationWhenInUseUsageDescription` to your `Info.plist`. Without it the SDK skips location
  rather than asking, and your app is not affected in any other way.
- **iOS — do not restyle the window your verification runs in.** If your app's scene delegate sets
  properties such as `window.backgroundColor` each time the app becomes active, the verification
  screen can come up blank once a permission prompt closes. This version adds prompts at the start
  of the flow, so an app doing this may notice it for the first time here. Style your own views
  instead.
- **Android — remove the location permissions if you do not want them.** Add to your
  `AndroidManifest.xml`:

  ```xml
  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" tools:node="remove" />
  <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" tools:node="remove" />
  ```

  This requires `xmlns:tools="http://schemas.android.com/tools"` on the `<manifest>` element. With
  them removed the SDK never asks for location and the verification is unaffected.
- **Declare location in your store listings if it is enabled for you.** Location becomes a new data
  category for your app: update your Play Data Safety form and your App Store Connect App Privacy
  details.

---

## [13.1.0] - 2026-11-09

### Fixed
- **Apps that follow the iOS setup guide now launch.** Some integrations could be built without
  any error and then fail the instant they opened. Setting the SDK up on iOS no longer requires
  any extra build configuration. (iOS)
- **Apps already using Koin now start verification normally.** A clash between the SDK's copy of a
  shared component and the host app's stopped verification from beginning at all. (Android)
- **Apps already using Sentry can install the SDK again.** The SDK insisted on one narrow version
  of Sentry, so apps on a newer one could not add it. It now works across the range. (iOS)
- **Capture guidance reads the document, not the whole picture.** The checks for lighting, glare,
  blur and document recognition were judging the entire camera view rather than the document
  within it. They now assess the document itself, which makes the on-screen guidance and automatic
  capture noticeably more accurate — most of all for passports. (iOS, and some Android cases)

### Changed
- **Photographs are cleared as soon as they are no longer needed.** Pictures taken during a
  verification are removed once it is submitted or restarted, and anything an earlier version left
  behind is cleared the first time this version runs. None of it is ever placed anywhere the
  phone's owner or another app can browse. (Android + iOS)
- **Verification credentials are no longer kept on the device.** The credentials issued for a
  verification now last only as long as the app is running and are discarded when the verification
  ends. Nothing about your integration changes. (Android + iOS)
- **The access code is no longer included in analytics.** It is a credential, so it no longer
  travels to our analytics provider. (Android + iOS)

### Upgrading from 13.0.x
- **iOS — remove the workaround, if you added one.** Earlier versions needed an extra `post_install`
  block in your `Podfile` for `NFCPassportReader` to stop the app crashing at launch. Delete it; it
  is no longer required. Anyone staying on 13.0.3 or earlier still needs it, and it remains
  documented in the iOS integration guide.
- **Android — move to Koin 4.x.** If your app pins Koin to an earlier major version, update it.
  Nothing in the SDK's public interface changes.

---

## [13.0.3] - 2026-10-15

### Changed
- **Auto-capture is announced before it happens.** Once a document is correctly framed the SDK
  counts down on screen — 3, 2, 1 — before taking the photo, instead of capturing the moment the
  frame turns valid. Moving the document during the countdown cancels it, and the manual shutter
  stays hidden while a countdown is running. (Android + iOS)
- **The camera settles before it starts guiding.** For the first second after the capture screen
  opens, nothing is analysed and no detection is drawn, so the guidance that appears is guidance
  the user can act on. Each liveness action settles the same way, with that action's time window
  extended to match, so the time available to perform it is unchanged. (Android + iOS)

### Fixed
- **A document hanging outside the visible preview is no longer captured.** The camera preview
  shows a cropped view of the image the SDK analyses, so an ID positioned above or below the
  visible area could be approved and captured while the user could see it was cut off. Detections
  outside the visible area are now ignored. (iOS)

## [13.0.2] - 2026-10-12

### Fixed
- **Capture instructions are no longer clipped.** On dense displays, in longer locales and at
  raised font scales, the instruction text below the camera could be cut off. (Android)

## [13.0.1] - 2026-09-09

### Added
- **On-device document recognition.** The SDK now recognises whether a capture is actually the ID
  document that was asked for — a national ID front, a national ID back or a passport — rather than
  only detecting a rectangle. (Android + iOS)
- **On-device screen-capture detection.** The SDK now detects when a capture is a photograph of a
  screen rather than a physical document. (Android + iOS)

  Both run on the device, are enabled per country by the backend, and report their result with the
  captured picture. Neither shows anything to the end user in this release, and no integration
  change is required to adopt them.

### Upgrading from 12.x
- **iOS integrators must do a clean build.** `IdCountry`'s initializer gained parameters, which
  changes its compiled symbol even though existing call sites still compile. An incremental build
  can fail with `Undefined symbol: NetkiSDK.IdCountry.init(...)`. Delete your derived data and
  rebuild:

  ```
  rm -rf ~/Library/Developer/Xcode/DerivedData/<YourApp>-*
  ```

## [12.1.0] - 2026-08-05

### Changed
- **Improved error diagnostics.** Improved crash and error reporting so SDK-related issues are easier
  to diagnose, with less noise in reported events. (Android + iOS)

## [12.0.1] - 2026-07-14

### Fixed
- **Review screen auto-scroll.** When document validations complete, the review screen now scrolls
  to the confirm/retry actions automatically so users no longer have to scroll to continue.
  (Android + iOS)

## [12.0.0] - 2026-07-13

### Changed
- **Single self-contained artifact.** NetkiSDK now bundles all of its native dependencies. Integrators
  no longer need to add private/companion repositories or a separate computer-vision dependency:
  - **Android** — remove the `art.myverify.io` Maven repository from `settings.gradle`; just declare
    `implementation 'com.netki:netkisdk:<version>'`.
  - **iOS** — remove the explicit `pod 'NetkiCV'` line from your `Podfile`; just `pod 'NetkiSDK'`.
- **Flutter available on pub.dev.** The Flutter package (`netki_sdk`) is now published to pub.dev and
  installs like any standard package: `netki_sdk: ^12.0.0`.

### Added
- **Accessibility (WCAG 2.2 AA).** Capture, Liveness, and Validation screens now meet WCAG 2.2 AA —
  screen-reader semantics, color contrast, Dynamic Type / font scaling, focus order, and minimum
  tap-target sizes. (Android + iOS)

## [11.6.0] - 2026-06-12

### Fixed
- **iOS NFC passport reader integration.** Resolved a CocoaPods integration issue. NFC passport
  reading now integrates cleanly out of the box. (iOS)

## [11.5.0] - 2026-05-07

### Changed
- Maintenance release: stability and capture-quality improvements across Android and iOS.

## [11.3.0] - 2026-05

### Added
- **Country validation.** When starting the identification flow, the SDK now validates that the
  supplied country is a member of its supported-country list and surfaces an error for invalid input.

### Changed
- **Transaction metadata format parity.** Android and iOS now emit identical transaction metadata,
  and only populated fields are sent — empty and null nodes are omitted.
- **Richer transaction metadata** for improved integration diagnostics.

## [11.2.0] - 2026-04

### Added
- **`isInitialized()` API.** New method to query whether the SDK has finished initializing before
  starting a flow. (Android + iOS)

## [11.0.0] - 2026

### Changed
- **UX refresh.** Broad user-experience upgrades across the capture and validation flows.

## [9.0.0] - 2026-04-23

### Added
- **Public registry availability.** The OnboardID SDKs are now published to public package registries
  — Android on **Maven Central** (`com.netki:netkisdk`), iOS on **CocoaPods** (`NetkiSDK`), and
  React Native on **npm** (`@netki/netki-mobilesdk`) — so no private-registry credentials are required
  to integrate.

## [8.0.0] - 2024-11

### Changed
- Android 14 support and refreshed platform library baselines across Android and iOS.

---

### 7.x — Platform modernization (2024)

- **CameraX / new camera pipeline** for improved capture on Android and iOS.
- **Migration to AndroidX (Android) and Swift (iOS).**
- **On-device passport MRZ** detection.
- **Local storage** and **offline upload** — images can be captured and uploaded in the background.

### 6.x

- **SSN / TIN capture** support.
- **Asynchronous transaction submission** endpoint.
- **Video-injection instructions** and **server-driven liveness algorithm selection**.

### 5.x

- **Liveness** detection (v1, then multi-capture v2) and programmatic UI customization.
- **On-device barcode & MRZ decoding**, plus **2D barcode** validation.
- **Real-time image-quality feedback** — edge detection, document-centered checks, improved cropping,
  light and glare measurement.
- **Capture UX guides**, localized feedback messaging, focus-on-touch, and configurable capture-retry
  behavior.
- **Geolocation capture**, **device make/model reporting**, per-client header tags, deeplink metadata,
  forced account authentication, and broad performance improvements.

---

*This changelog documents developer-facing SDK changes. For integration instructions, see the
[Android](./onboard_id_android.md), [iOS](./onboard_id_ios.md), and
[Flutter](./onboard_id_flutter.md) guides.*
