# Netki OnboardID SDK - iOS

The OnboardID SDK enables you to integrate identity verification directly into your iOS application. Users can capture ID documents and selfies without leaving your app.

---

### Quick Start

To get up and running, complete the [Installation](#installation) and [Core Integration](#core-integration) sections. Everything else is optional.

---

## Table of Contents

- [Requirements](#requirements)
  - [Location (13.2.0 and later)](#location-1320-and-later)
  - [Scene configuration](#scene-configuration)
  - [ePassport (NFC)](#epassport-nfc)
- [Installation](#installation)
- [Core Integration](#core-integration)
- [Optional Features](#optional-features)
  - [Phone Verification](#phone-verification)
  - [Biometrics Re-capture](#biometrics-re-capture)
  - [Configuration Options](#configuration-options)
- [API Reference](#api-reference)
- [Error Handling](#error-handling)
- [Theming](#theming)

## Requirements

- iOS 17.0 or higher
- Camera permission
- Photo Library permission

Add the following keys to your `Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required to capture ID documents</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Photo library access is required to store captured images</string>
<key>NSPhotoLibraryAddUsageDescription</key>
<string>Photo library access is required to store captured images</string>
```

That is everything the SDK needs to capture and verify identity documents.

### Location (13.2.0 and later)

If your business has geolocation enabled, add a location usage description as well:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Location is recorded with your identification</string>
```

The SDK checks for this key before asking. If it is missing, location is skipped and the flow runs
normally — your app will not be terminated for a missing description. Businesses without geolocation
enabled do not need the key at all.

### Scene configuration

Do not take over the scene's windows in your `SceneDelegate`. Setting properties such as
`window.backgroundColor` on every activation — including when a system permission alert closes —
can leave the identification screen blank, because the SDK's UI is presented inside your scene.
Let SwiftUI or UIKit manage the window and style your own views instead.

### ePassport (NFC)

**Only required if you need passport chip reading.** Without it the SDK still captures and verifies
documents; the ePassport step reports NFC as unavailable and the user can skip it. If you do not
offer passport verification, skip this section entirely.

Add two more keys to your `Info.plist`:

```xml
<key>NFCReaderUsageDescription</key>
<string>Used to read NFC chip data from your passport for identity verification.</string>
<key>com.apple.developer.nfc.readersession.iso7816.select-identifiers</key>
<array>
    <string>A0000002471001</string>
</array>
```

> **About `A0000002471001`:** this is the ICAO 9303 ePassport Application Identifier (AID) — a fixed
> standard value used by all ePassport chips worldwide. Copy it verbatim; it is not
> application-specific.

Enable the **Near Field Communication Tag Reading** capability in your target's *Signing &
Capabilities* tab. Xcode will add the following to your `.entitlements` file:

```xml
<key>com.apple.developer.nfc.readersession.formats</key>
<array>
    <string>TAG</string>
</array>
```

#### Enable NFC on your App ID in Apple Developer Portal

Info.plist keys and entitlements alone are not enough — the App ID itself must have the NFC
capability enabled in the Apple Developer Portal, otherwise provisioning strips the entitlement and
`NFCTagReaderSession.readingAvailable` returns `false` at runtime.

1. Sign in at [developer.apple.com/account](https://developer.apple.com/account).
2. Left nav → **Certificates, Identifiers & Profiles** → **Identifiers**.
3. Filter to **App IDs** and open the App ID matching your app's bundle identifier.
4. In the **Capabilities** list, tick **NFC Tag Reading** and click **Save**.
5. Enabling the capability invalidates existing provisioning profiles. Go to **Profiles**, filter to
   that bundle ID, and click **Edit → Save** on each affected profile so Apple re-issues them with
   the new entitlement.
6. In Xcode: Settings → Accounts → your Apple ID → **Download Manual Profiles** (or let automatic
   signing re-fetch on next build).

Repeat for every build configuration whose bundle ID differs (Development / QA / Production
typically have three separate App IDs — enable NFC on each).

## Installation

### Step 1: Add the Dependency

In your `Podfile`, add the Netki SDK:

```ruby
pod 'NetkiSDK', '~> {latest.version}'
```

Then run:

```bash
pod install
```

> **Note:** Replace `{latest.version}` with the current version. Check [CocoaPods](https://cocoapods.org/pods/NetkiSDK) for available versions.

### CocoaPods spec source

From **2 December 2026** CocoaPods Trunk stops accepting new Podspecs
([announcement](https://blog.cocoapods.org/CocoaPods-Specs-Repo/)). Netki publishes to its own
spec source as well, so add both to your `Podfile`:

```ruby
source 'https://cdn.cocoapods.org/'
source 'https://github.com/netkicorp/Specs.git'
```

> **Keep the first line.** CocoaPods only uses the CDN implicitly while a `Podfile` declares no
> sources of its own. Adding ours without it drops the default, and every *other* pod in your
> project stops resolving — with errors naming those pods rather than this change.

Versions already on Trunk stay there and keep resolving, so existing builds are unaffected.

#### If you are on 13.0.3 or earlier

Those versions crash on launch with a message like:

```
dyld: Symbol not found: _$s17NFCPassportReader08PassportB0C04readC06mrzKey...TjTu
  Referenced from: .../NetkiSDK.framework/NetkiSDK
  Expected in: .../NFCPassportReader.framework/NFCPassportReader
```

The build succeeds and the app dies at startup. Add this to your `Podfile` and run `pod install`
again:

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    if target.name == 'NFCPassportReader'
      target.build_configurations.each do |config|
        config.build_settings['BUILD_LIBRARY_FOR_DISTRIBUTION'] = 'YES'
      end
    end
  end
end
```

**13.1.0 and later do not need this** — the hook can be removed once you upgrade. Pinning a
different `NFCPassportReader` version does not help; the fix is in how the SDK itself is built.

### Step 2: Import the SDK

In your Swift files, import the SDK:

```swift
import NetkiSDK
```

## Core Integration

This section covers everything you need to integrate the SDK. Complete these 4 steps for a fully working implementation.

The SDK uses Swift async/await for asynchronous operations. For more information, see the [Swift concurrency documentation](https://developer.apple.com/documentation/swift/concurrency).

### Step 1: Initialize the SDK

Initialize the SDK once, typically in your `AppDelegate` or before starting the identification flow.

```swift
OnBoardId.shared.initialize()
```

### Step 2: Configure with Your API Token

Configure the SDK with the API token provided by Netki. This is an async function that must be called from a Task.

```swift
Task {
    let result = await OnBoardId.shared.configureWithToken(token: token)

    if result.isSuccessful() {
        // SDK is ready - proceed to capture
    } else {
        // Handle configuration error
    }
}
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | String | Yes | Your API token from Netki |
| `accessCode` | String | No | Optional access code for the transaction |

> **Note:** We recommend keeping your API token on your own backend rather than
> shipping it inside the app. Have the app request the token from your server at
> runtime over an authenticated channel, hold it in memory, and pass it to
> `configureWithToken`. Values compiled into the app — `Info.plist` entries,
> `.xcconfig` values, or source constants — can be recovered from a published
> IPA, and a token held on your server can be rotated without releasing a new
> version.

### Step 3: Start the Identification Flow

Create a view to display the document capture UI.

```swift
let availableIdTypes = OnBoardId.shared.getAvailableIdTypes()
let availableCountries = OnBoardId.shared.getAvailableCountries()

let identificationView = OnBoardId.shared.getIdentificationView(
    idType: selectedIdType,
    idCountry: selectedCountry,
    identificationDelegate: self
)
```

**ID Types:**

| Type | Description |
|------|-------------|
| `IdType.DRIVERS_LICENSE` | Driver's license |
| `IdType.PASSPORT` | Passport |
| `IdType.GOVERNMENT_ID` | National ID card |

**Handling the Result:**

Implement the `IdentificationDelegate` protocol to receive capture results:

```swift
extension YourViewController: IdentificationDelegate {
    func onCaptureIdentificationSuccessfully() {
        // Capture successful - proceed to submit
        submitIdentification()
    }

    func onCaptureIdentificationCancelled(resultInfo: ResultInfo) {
        // User cancelled or error occurred
    }
}
```

### Step 4: Submit the Identification

After a successful capture, submit the data to Netki for processing.

```swift
Task {
    let result = await OnBoardId.shared.submitIdentification()

    if result.isSuccessful() {
        // Success - transaction is being processed
        // Results will be sent to your backend callback
        let transactionData = result.extraData
    } else {
        // Handle submission error
    }
}
```

Once submitted successfully, the identification results will be delivered to your configured [backend callback](./api/best_practices_internal_callbacks.md).

---

## Optional Features

The following features extend the core integration. Add them based on your requirements.

### Phone Verification

Add phone number verification to your identification flow. This sends an SMS code to the user's phone for verification.

**Prerequisites:** Complete Steps 1 and 2 from Core Integration first.

#### Request a Security Code

Send an SMS verification code to the user's phone:

```swift
Task {
    let result = await OnBoardId.shared.requestSecurityCode(phoneNumber: "+14155551234")

    if result.isSuccessful() {
        // Code sent - show UI for user to enter the code
    } else {
        // Handle error
    }
}
```

#### Confirm the Security Code

Verify the code entered by the user:

```swift
Task {
    let result = await OnBoardId.shared.confirmSecurityCode(
        phoneNumber: "+14155551234",
        securityCode: userEnteredCode
    )

    if result.isSuccessful() {
        // Phone verified - proceed with identification
    } else {
        // Handle error
    }
}
```

### Biometrics Re-capture

If you need to re-capture biometric data for an existing transaction (e.g., after a failed liveness check), use the biometrics flow.

**Prerequisites:** Complete Steps 1 and 2 from Core Integration first.

```swift
let biometricsView = OnBoardId.shared.getBiometricsView(
    transactionId: transactionId,
    identificationDelegate: self
)
```

After capturing, submit the biometrics:

```swift
Task {
    let result = await OnBoardId.shared.submitBiometrics()

    if result.isSuccessful() {
        // Biometrics submitted successfully
    } else {
        // Handle submission error
    }
}
```

### Configuration Options

#### Business Metadata

Attach custom metadata to the transaction for your internal tracking:

```swift
let metadata = [
    "internal_user_id": "12345",
    "signup_source": "mobile_app"
]
OnBoardId.shared.setBusinessMetadata(businessMetadata: metadata)
```

#### Client GUID

Set a custom identifier to link the transaction to your system:

```swift
OnBoardId.shared.setClientGuid(clientGuid: "your-unique-identifier")
```

#### Geolocation

From 13.2.0 the SDK can collect the location itself. When your business has geolocation enabled, it
asks for location permission once at the start of the identification flow — immediately after the
camera prompt — and attaches a single fix to the submitted transaction. It requires
`NSLocationWhenInUseUsageDescription` in your `Info.plist` (see Requirements).

The feature is off by default and enabled per business in the backend. If it is not enabled, the SDK
never asks for location and never collects it.

**Refusing location never blocks, delays, or fails the flow.** The user continues as normal and the
transaction is submitted without coordinates.

You can still supply the coordinates yourself. A value set before the flow starts takes precedence,
and the SDK will not prompt:

```swift
OnBoardId.shared.setLocation(lat: "37.7749", lon: "-122.4194")
```

Every submitted transaction records how the coordinates were, or were not, obtained:

| Status | Meaning |
|--------|---------|
| `collected` | Permission granted and a fix was obtained |
| `host_provided` | Your app supplied the coordinates via `setLocation()` |
| `denied` | The user was asked and declined |
| `unavailable` | Permission granted but no fix — location services off, provider error, or timeout |
| `not_requested` | Geolocation is not enabled for the business, so nothing was asked |

Only `denied` reflects a user decision; the rest are configuration or environment.

**Privacy declaration:** if your business uses geolocation, declare location collection in your App
Privacy details on App Store Connect.

#### Liveness Detection

Enable or disable liveness detection for selfie capture:

```swift
OnBoardId.shared.setLivenessSettings(enabled: true)
```

---

## Error Handling

All SDK operations return a `ResultInfo` object:

```swift
struct ResultInfo {
    let status: RequestStatus
    let extraData: [String: String]?
    let errorType: ErrorType?
    let message: String?
}
```

Check the result using:

```swift
if result.isSuccessful() {
    // Handle success
} else {
    // Handle error based on result.errorType and result.message
}
```

**Error Types:**

| Error Type | Description |
|------------|-------------|
| `NO_INTERNET` | No network connection available |
| `INVALID_DATA` | Invalid data provided to the SDK |
| `INVALID_TOKEN` | API token is invalid or expired |
| `INVALID_ACCESS_CODE` | Access code is invalid |
| `INVALID_PHONE_NUMBER` | Phone number format is invalid |
| `INVALID_CONFIRMATION_CODE` | SMS confirmation code is incorrect |
| `USER_CANCEL_IDENTIFICATION` | User cancelled the identification flow |
| `TRANSACTION_NOT_FOUND` | Transaction ID does not exist |
| `CONFIGURATION_ERROR` | SDK configuration error |
| `CAMERA_PERMISSION_DENIED` | The user refused camera permission, so the flow cannot continue |
| `UNEXPECTED_ERROR` | An unexpected error occurred |

Camera permission is required and is requested at the start of the identification flow from 13.2.0.
If the user refuses it, the flow closes and reports `CAMERA_PERMISSION_DENIED` through
`onCaptureIdentificationCancelled`.

---

## API Reference

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `initialize()` | Void | Initialize the SDK. Call once before any other methods. |
| `configureWithToken(token:accessCode:)` | ResultInfo | Configure SDK with API credentials. Async function. |
| `getIdentificationView(idType:idCountry:identificationDelegate:)` | IdentificationView | Get view to launch the identification capture flow. |
| `submitIdentification(additionalData:)` | ResultInfo | Submit captured identification data. Async function. |
| `getBiometricsView(transactionId:identificationDelegate:)` | IdentificationView | Get view to re-capture biometrics for a transaction. |
| `submitBiometrics(additionalData:)` | ResultInfo | Submit re-captured biometric data. Async function. |
| `requestSecurityCode(phoneNumber:)` | ResultInfo | Send SMS verification code. Async function. |
| `confirmSecurityCode(phoneNumber:securityCode:)` | ResultInfo | Verify SMS code. Async function. |
| `setBusinessMetadata(businessMetadata:)` | Void | Attach custom metadata to the transaction. |
| `setClientGuid(clientGuid:)` | Void | Set custom identifier for the transaction. |
| `setLocation(lat:lon:)` | Void | Supply the user's coordinates yourself. Takes precedence over SDK collection and suppresses the prompt. |
| `setLivenessSettings(enabled:)` | Void | Enable/disable liveness detection. |
| `getAvailableIdTypes()` | [IdType] | Get list of supported document types. |
| `getAvailableCountries()` | [IdCountry] | Get list of supported countries. |
| `getBusinessConfiguration()` | BusinessConfiguration | Get client-specific configuration. |

### Models

#### ResultInfo

Returned by all async SDK operations.

```swift
struct ResultInfo {
    let status: RequestStatus
    let extraData: [String: String]?
    let errorType: ErrorType?
    let message: String?
}
```

#### Picture

Represents a captured image with extracted data.

```swift
struct Picture {
    let path: String?
    let barcodes: [Barcode]
    let passportContent: PassportContent?
    let ePassportContent: EPassportContent?
    let livenessInformation: LivenessInformation?
    let type: PictureType
}
```

#### Barcode

Data extracted from document barcodes (typically driver's licenses).

```swift
struct Barcode {
    let rawValue: String?
    let displayValue: String?
    let valueFormat: Int?
    let driverLicense: DriverLicense?
}

struct DriverLicense {
    let documentType: String?
    let firstName: String?
    let middleName: String?
    let lastName: String?
    let gender: String?
    let addressStreet: String?
    let addressCity: String?
    let addressState: String?
    let addressZip: String?
    let licenseNumber: String?
    let issueDate: String?
    let expiryDate: String?
    let birthDate: String?
    let height: String?
    let eyeColor: String?
    let issuingCountry: String?
}
```

#### PassportContent

Data extracted from passport MRZ (Machine Readable Zone).

```swift
struct PassportContent {
    let text: String?
    let passportType: String?
    let countryCode: String?
    let lastName: String?
    let firstName: String?
    let passportNumber: String?
    let nationality: String?
    let birthDate: String?
    let gender: String?
    let expirationDate: String?
    let isValid: Bool?
    let confidence: Float?
}
```

#### LivenessInformation

Liveness detection results from selfie capture.

```swift
struct LivenessInformation {
    let isLive: Bool?
    let livenessScore: Float?
    let livenessActionAttempts: LivenessActionAttempts?
}
```

#### EPassportContent

Data extracted from NFC-enabled passports.

```swift
struct EPassportContent {
    let isValid: Bool
    let documentCode: String?
    let issuingState: String?
    let primaryIdentifier: String?
    let secondaryIdentifier: String?
    let nationality: String?
    let documentNumber: String?
    let dateOfBirth: String?
    let gender: Gender?
    let dateOfExpiry: String?
    let faceImagePath: String?
    let additionalPersonalData: AdditionalPersonalData?
}
```

#### AdditionalPersonalData

Extended personal data from NFC passports.

```swift
struct AdditionalPersonalData {
    let nameOfHolder: String?
    let placeOfBirth: String?
    let permanentAddress: String?
    let telephone: String?
    let profession: String?
    let personalNumber: String?
    let custodyInformation: String?
    let title: String?
}
```

#### IdCountry

Represents a supported country for document capture.

```swift
struct IdCountry {
    let name: String
    let alpha2: String
    let alpha3: String
    let countryCallingCode: String
    let hasBarcodeId: Bool
    let flag: String?
    let isBanned: Bool
    let hasNfcPassport: Bool
}
```

#### BusinessConfiguration

Client-specific configuration returned by `getBusinessConfiguration()`.

```swift
struct BusinessConfiguration {
    let name: String?
    let identificationId: String?
    let welcomeMessage: String?
    let logoLight: String?
    let idRequiredFields: [IdRequiredField]?
    let minimumAppVersion: String?
    let phonePinTimeout: Int?
    let phoneRetryAttemptLimit: Int?
    let phoneUseAutomaticBypass: Bool?
    let clientGuid: String?
    let redirectBackLink: String?
    let completedMessage: String?
    let isGeolocationEnabled: Bool
}
```

### Enums

#### RequestStatus

```swift
enum RequestStatus {
    case SUCCESS
    case ERROR
}
```

#### IdType

```swift
enum IdType {
    case DRIVERS_LICENSE
    case PASSPORT
    case GOVERNMENT_ID
}
```

#### PictureType

```swift
enum PictureType {
    case FRONT
    case BACK
    case SELFIE
    case LIVENESS
    case EPASSPORT
}
```

#### ErrorType

| Value | Description |
|-------|-------------|
| `NO_INTERNET` | No network connection available |
| `INVALID_DATA` | Invalid data provided to the SDK |
| `INVALID_TOKEN` | API token is invalid or expired |
| `INVALID_ACCESS_CODE` | Access code is invalid |
| `INVALID_PHONE_NUMBER` | Phone number format is invalid |
| `INVALID_CONFIRMATION_CODE` | SMS confirmation code is incorrect |
| `USER_CANCEL_IDENTIFICATION` | User cancelled the identification flow |
| `TRANSACTION_NOT_FOUND` | Transaction ID does not exist |
| `CONFIGURATION_ERROR` | SDK configuration error |
| `CAMERA_PERMISSION_DENIED` | The user refused camera permission, so the flow cannot continue |
| `UNEXPECTED_ERROR` | An unexpected error occurred |

Camera permission is required and is requested at the start of the identification flow from 13.2.0.
If the user refuses it, the flow closes and reports `CAMERA_PERMISSION_DENIED` through
`onCaptureIdentificationCancelled`.

#### AdditionalDataField

Fields that can be passed to `submitIdentification()` or `submitBiometrics()`:

| Field | Key | Description |
|-------|-----|-------------|
| `FIRST_NAME` | "first_name" | User's first name |
| `LAST_NAME` | "last_name" | User's last name |
| `MIDDLE_NAME` | "middle_name" | User's middle name |
| `ALIAS` | "alias" | Alternative name |
| `CLIENT_GUID` | "client_guid" | Custom client identifier |
| `GENDER` | "gender" | Gender |
| `COUNTRY_CODE` | "country_code" | Country code |
| `BIRTH_DATE` | "birth_date" | Date of birth |
| `DEATH_DATE` | "death_date" | Date of death |
| `BIRTH_LOCATION` | "birth_location" | Place of birth |
| `PHONE_NUMBER` | "phone_number" | Phone number |
| `EMAIL` | "email" | Email address |
| `SSN` | "ssn" | Social Security Number |
| `TIN` | "tin" | Tax Identification Number |
| `DUI_NUMBER` | "dui_number" | DUI number |
| `MEDICAL_LICENSE` | "medical_license" | Medical license number |
| `INVESTOR_TYPE` | "investor_type" | Type of investor |
| `IS_ACCREDITED_INVESTOR` | "is_accredited_investor" | Accredited investor status |
| `IS_PHONE_VALIDATED` | "is_phone_validated" | Phone validation status |

---

## Theming

To customize the look and feel of the SDK screens to match your app's design, see the [Theme Documentation](./onboard_id_theme.md).
