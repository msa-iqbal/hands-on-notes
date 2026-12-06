# React Native Publishing

Publishing a React Native application means preparing, signing, building, testing, and distributing it through platforms such as the Google Play Store and Apple App Store.

A production release requires more than generating an APK or IPA. It involves application identity, version management, signing credentials, environment configuration, release builds, store metadata, compliance, and post-release monitoring.

The publishing process differs depending on whether the application uses:

* **React Native CLI:** Native Android and iOS projects are maintained directly.
* **Expo:** Expo Application Services (EAS) can simplify building, signing, and submitting applications.
* **Bare React Native with Expo modules:** Native projects remain available while selected Expo services are used.

# 🗁 Development and Production Builds

Development builds include tools and configurations that help developers debug applications. Production builds are optimized for distribution to users.

| Feature | Development Build | Production Build |
|---|---|---|
| Debugging | Enabled | Disabled or restricted |
| JavaScript bundling | Often served by Metro | Bundled into the application |
| Optimization | Development-oriented | Minified and optimized |
| Logging | Detailed | Controlled |
| Developer tools | Available | Generally excluded |
| Signing | Development credentials | Release credentials |

A typical release pipeline looks like this:

```mermaid
flowchart TD
    A["Application Development"] --> B["Code Review"]
    B --> C["Testing"]
    C --> D["Production Configuration"]
    D --> E["Version Management"]
    E --> F["Release Build"]
    F --> G["Application Signing"]
    G --> H["Device Testing"]
    H --> I["Store Submission"]
    I --> J["Review and Approval"]
    J --> K["Production Release"]
    K --> L["Monitoring"]
```

# 🗁 Application Identity

Every published application needs a unique identity.

On Android, this is the application ID, also called the package name.

Example:

```gradle
android {
    namespace "com.example.myapp"

    defaultConfig {
        applicationId "com.example.myapp"
    }
}
```

On iOS, the corresponding identifier is the Bundle Identifier.

Example:

```text
com.example.myapp
```

Important considerations:

* Use a reverse-domain naming convention.
* Choose a stable identifier before the first public release.
* Ensure the identifier is unique within the relevant application store.
* Avoid changing the identifier after publication because it affects application identity and update compatibility.

# 🗁 Application Versioning

Versioning helps users, stores, and developers identify application releases.

Android uses two important version properties:

* `versionName`: Human-readable version displayed to users.
* `versionCode`: Internal integer used to identify and order releases.

Example:

```gradle
android {
    defaultConfig {
        versionCode 2
        versionName "1.1.0"
    }
}
```

iOS uses:

* `CFBundleShortVersionString`: User-facing application version.
* `CFBundleVersion`: Build number.

Example:

```xml
<key>CFBundleShortVersionString</key>
<string>1.1.0</string>

<key>CFBundleVersion</key>
<string>2</string>
```

A common semantic versioning convention is:

```text
MAJOR.MINOR.PATCH
```

| Component | Meaning | Example |
|---|---|---|
| MAJOR | Breaking changes | 2.0.0 |
| MINOR | Backward-compatible features | 1.2.0 |
| PATCH | Backward-compatible fixes | 1.1.1 |

Version codes and build numbers must increase appropriately for subsequent store uploads.

# 🗁 Android Publishing

Android applications can be distributed through the Google Play Store or other distribution channels.

The primary production artifact for Google Play is the Android App Bundle (`.aab`).

Other formats include:

* APK: Android application package, useful for direct installation and certain distribution workflows.
* AAB: Android App Bundle, used by Google Play to generate optimized APKs for supported devices.

# 🗁 Android Release Configuration

Before building a release, configure the Android application module.

Example:

```gradle
android {
    namespace "com.example.myapp"

    defaultConfig {
        applicationId "com.example.myapp"
        minSdkVersion 23
        targetSdkVersion 35

        versionCode 1
        versionName "1.0.0"
    }

    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true

            proguardFiles(
                getDefaultProguardFile(
                    "proguard-android-optimize.txt"
                ),
                "proguard-rules.pro"
            )
        }
    }
}
```

The SDK versions above are illustrative. Choose versions supported by the React Native release, native dependencies, and current Google Play requirements.

For React Native projects, verify that release-specific configuration is compatible with the installed Android Gradle Plugin and React Native version.

# 🗁 Android Application Signing

Android requires applications to be signed before installation and distribution.

A release signing key establishes the identity used to sign the application.

Create a keystore using Java's `keytool`:

```bash
keytool -genkeypair \
  -v \
  -storetype PKCS12 \
  -keystore release-key.keystore \
  -alias release-key \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

The command creates a keystore containing a private signing key.

Important signing concepts:

| Concept | Description |
|---|---|
| Keystore | Container holding signing keys |
| Key alias | Identifier for a key inside the keystore |
| Store password | Password protecting the keystore |
| Key password | Password protecting the private key |
| Signing certificate | Public certificate associated with the signing key |

Never commit keystores, private keys, or passwords to source control.

Store signing credentials in a secure secrets manager or protected CI/CD environment.

# 🗁 Configure Android Release Signing

Configure signing properties outside the source-controlled repository.

Example `gradle.properties`:

```properties
MYAPP_UPLOAD_STORE_FILE=release-key.keystore
MYAPP_UPLOAD_KEY_ALIAS=release-key
MYAPP_UPLOAD_STORE_PASSWORD=your-store-password
MYAPP_UPLOAD_KEY_PASSWORD=your-key-password
```

This example illustrates the property names. Keep actual secrets outside committed configuration files.

Configure signing in the Android application module:

```gradle
android {
    signingConfigs {
        release {
            if (project.hasProperty("MYAPP_UPLOAD_STORE_FILE")) {
                storeFile file(MYAPP_UPLOAD_STORE_FILE)
                storePassword MYAPP_UPLOAD_STORE_PASSWORD
                keyAlias MYAPP_UPLOAD_KEY_ALIAS
                keyPassword MYAPP_UPLOAD_KEY_PASSWORD
            }
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
        }
    }
}
```

Make sure the release configuration actually receives the required credentials before producing a distributable build.

# 🗁 Generate an Android Release Build

Navigate to the Android project directory:

```bash
cd android
```

Generate an Android App Bundle:

```bash
./gradlew bundleRelease
```

Generate an APK when needed:

```bash
./gradlew assembleRelease
```

Typical output locations:

```text
android/app/build/outputs/bundle/release/app-release.aab

android/app/build/outputs/apk/release/app-release.apk
```

The exact output path may differ depending on build variants and Gradle configuration.

# 🗁 Test an Android Release Build

Before publishing, install and test the actual release build.

For an APK:

```bash
adb install app-release.apk
```

For an Android App Bundle, use `bundletool` to generate APKs suitable for installation and testing.

Example:

```bash
bundletool build-apks \
  --bundle=app-release.aab \
  --output=app-release.apks
```

Install the generated APK set:

```bash
bundletool install-apks \
  --apks=app-release.apks
```

Test important scenarios:

* Application startup and navigation.
* Authentication and authorization.
* API communication.
* Offline and poor-network behavior.
* Runtime permissions.
* Push notifications.
* Deep links.
* File uploads and downloads.
* Application updates.
* Device compatibility.

# 🗁 Google Play Console Publishing

The Google Play Console is used to manage Android application releases.

Publishing workflow:

```mermaid
flowchart TD
    A["Create Developer Account"] --> B["Create Application"]
    B --> C["Configure Store Listing"]
    C --> D["Complete App Content Declarations"]
    D --> E["Upload AAB"]
    E --> F["Configure Release"]
    F --> G["Run Testing Track"]
    G --> H["Submit for Review"]
    H --> I["Production Availability"]
```

Common release tracks include:

| Track | Purpose |
|---|---|
| Internal testing | Rapid testing with a small group |
| Closed testing | Controlled testing with selected testers |
| Open testing | Public testing before general availability |
| Production | Public distribution |

Some developer accounts may have additional testing requirements before production access.

# 🗁 Google Play Store Listing

Prepare the application information required by the store.

Common listing assets and metadata include:

* Application name.
* Short description.
* Full description.
* Application icon.
* Feature graphic.
* Phone screenshots.
* Tablet screenshots when applicable.
* Category and tags.
* Contact information.
* Privacy policy URL.

The store listing should accurately describe the application's actual functionality.

# 🗁 Google Play Compliance

Complete the declarations and requirements applicable to the application.

Important areas include:

* Data safety declarations.
* Privacy policy.
* Content rating.
* Target audience.
* Advertising declarations.
* App access instructions for reviewers when authentication is required.
* Permissions and sensitive data handling.
* Target API level requirements.
* Account deletion requirements where applicable.

Store policies and technical requirements change over time. Review the current Play Console guidance before submitting a release.

# 🗁 iOS Publishing

iOS applications are distributed through Apple's ecosystem.

The main tools and services include:

* Xcode.
* Apple Developer Program.
* App Store Connect.
* TestFlight.
* App Store review.

The primary production distribution artifact is an iOS application archive uploaded to App Store Connect.

# 🗁 iOS Application Configuration

Configure the Bundle Identifier, version, build number, and deployment target.

Example configuration:

```text
Bundle Identifier: com.example.myapp
Version: 1.0.0
Build: 1
Deployment Target: Supported iOS Version
```

In Xcode, these values are managed through the application target's settings.

Important configuration areas include:

* Signing & Capabilities.
* General.
* Build Settings.
* Deployment Info.
* Info.plist.
* Entitlements.

# 🗁 iOS Code Signing

Apple requires appropriate signing configuration for iOS distribution.

Important concepts:

| Component | Purpose |
|---|---|
| Apple Developer account | Provides access to development and distribution services |
| Signing certificate | Identifies the signing authority |
| Provisioning profile | Associates the application with permitted signing and distribution settings |
| Bundle Identifier | Identifies the application |
| Entitlements | Define capabilities and permissions granted to the application |

Xcode can manage signing automatically when configured with a suitable Apple Developer account.

For manual signing, certificates and provisioning profiles must match the application identifier and intended distribution method.

# 🗁 Configure iOS Capabilities

Some application features require additional capabilities and configuration.

Examples include:

* Push Notifications.
* Associated Domains.
* Sign in with Apple.
* Background Modes.
* App Groups.
* Keychain Sharing.
* iCloud.

Enable only the capabilities the application actually needs.

Certain capabilities also require corresponding configuration in Apple Developer services.

# 🗁 Generate an iOS Release Archive

Open the iOS workspace:

```bash
open ios/MyApp.xcworkspace
```

In Xcode:

1. Select the application scheme.
2. Choose an appropriate generic iOS device destination.
3. Verify the release configuration.
4. Confirm signing settings.
5. Select Product → Archive.
6. Wait for the archive process to complete.
7. Open the archive in the Organizer window.

The archive can then be validated and distributed through the supported App Store Connect workflow.

# 🗁 Build iOS Using the Command Line

An iOS archive can also be generated using `xcodebuild`.

Example:

```bash
xcodebuild \
  -workspace ios/MyApp.xcworkspace \
  -scheme MyApp \
  -configuration Release \
  -destination "generic/platform=iOS" \
  -archivePath build/MyApp.xcarchive \
  archive
```

Export the archive using an appropriate export options configuration:

```bash
xcodebuild \
  -exportArchive \
  -archivePath build/MyApp.xcarchive \
  -exportOptionsPlist ExportOptions.plist \
  -exportPath build/ios
```

The export options must match the intended distribution method and signing configuration.

# 🗁 TestFlight Distribution

TestFlight provides a way to distribute pre-release iOS builds to testers.

Typical workflow:

1. Upload an archive to App Store Connect.
2. Wait for processing.
3. Configure internal or external testing.
4. Add testers or tester groups.
5. Distribute the build.
6. Collect feedback and crash information.
7. Resolve issues and upload another build.

External testing may require a Beta App Review.

TestFlight builds are temporary and expire after their permitted testing period.

# 🗁 App Store Connect Publishing

App Store Connect is used to manage application metadata, builds, testing, and App Store releases.

Common publishing steps:

1. Create an application record.
2. Configure the Bundle Identifier.
3. Prepare the application listing.
4. Upload the release archive.
5. Select the uploaded build.
6. Complete required compliance information.
7. Configure pricing and availability.
8. Submit the application for review.
9. Resolve review feedback if necessary.
10. Release the approved application.

# 🗁 App Store Metadata

Prepare accurate information for the App Store listing.

Common metadata includes:

* App name.
* Subtitle.
* Description.
* Keywords.
* Promotional text.
* Screenshots.
* App icon.
* Support URL.
* Privacy policy URL.
* Category.
* Age rating.
* Copyright information.

Screenshots must represent the actual application experience and comply with Apple's current asset specifications.

# 🗁 React Native Environment Configuration

Production applications often require different configuration values from development applications.

Examples include:

* Production API URL.
* Analytics configuration.
* Feature flags.
* Logging configuration.
* Authentication endpoints.
* Third-party service identifiers.

Example:

```javascript
const config = {
  apiBaseUrl: 'https://api.example.com',
  environment: 'production',
};

export default config;
```

For larger applications, use a structured environment configuration strategy.

Important considerations:

* Do not include private server credentials in a mobile application.
* Treat client-side configuration values as publicly accessible.
* Keep development and production endpoints separate.
* Validate required configuration during the build process.
* Avoid accidentally publishing development endpoints or test credentials.

Environment variables bundled into a React Native application are not secret merely because they were supplied through build-time configuration.

# 🗁 Expo Application Services (EAS)

Expo Application Services provides cloud-based workflows for building, submitting, and managing React Native applications.

Common EAS services include:

| Service | Purpose |
|---|---|
| EAS Build | Build Android and iOS applications |
| EAS Submit | Submit builds to application stores |
| EAS Update | Deliver compatible JavaScript and asset updates |
| EAS Workflows | Automate development and release workflows |

EAS is particularly useful when a team wants managed build infrastructure and centralized release configuration.

# 🗁 Configure EAS Build

Install the EAS CLI:

```bash
npm install -g eas-cli
```

Authenticate:

```bash
eas login
```

Configure the project:

```bash
eas build:configure
```

This creates or updates the EAS build configuration.

Example `eas.json`:

```json
{
  "cli": {
    "version": ">= 12.0.0"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {}
  }
}
```

The example is illustrative. Select CLI and build settings compatible with the installed Expo SDK and project requirements.

# 🗁 Build with EAS

Build for Android:

```bash
eas build --platform android --profile production
```

Build for iOS:

```bash
eas build --platform ios --profile production
```

Build for both platforms:

```bash
eas build --platform all --profile production
```

EAS can manage supported signing credentials, or a team can configure its own credentials.

# 🗁 Submit with EAS

Submit an Android build:

```bash
eas submit --platform android
```

Submit an iOS build:

```bash
eas submit --platform ios
```

A successful submission uploads the build to the relevant store service. It does not necessarily publish the application immediately.

Store-side metadata, compliance, review, and release configuration may still be required.

# 🗁 Application Updates and Release Strategy

After publication, applications require ongoing maintenance.

Common release types include:

* Major releases.
* Minor feature releases.
* Patch releases.
* Emergency hotfixes.
* Security updates.

A controlled rollout reduces the risk of releasing a faulty version to every user simultaneously.

A typical release strategy:

```mermaid
flowchart TD
    A["Build Release Candidate"] --> B["Internal Testing"]
    B --> C["Beta Testing"]
    C --> D["Production Release"]
    D --> E["Limited Rollout"]
    E --> F{"Stable?"}
    F -->|Yes| G["Expand Rollout"]
    F -->|No| H["Investigate and Fix"]
    H --> I["Prepare New Build"]
    I --> B
```

# 🗁 Over-the-Air Updates

Over-the-air (OTA) updates can deliver compatible JavaScript and asset changes without requiring users to install a new native application binary.

Expo EAS Update is one example of an OTA update service.

OTA updates are appropriate for compatible changes to:

* JavaScript code.
* Application logic.
* Supported bundled assets.
* UI behavior.

OTA updates cannot independently replace native code or add native capabilities that are absent from the installed binary.

Changes to native dependencies, native configuration, permissions, or platform-specific capabilities generally require a new native build and store distribution.

Always maintain compatibility between an OTA update and the native runtime installed on the device.

# 🗁 Continuous Integration and Continuous Deployment

CI/CD automates application validation and release preparation.

A typical mobile pipeline includes:

* Dependency installation.
* Static analysis.
* Formatting checks.
* Unit tests.
* Integration tests.
* Build generation.
* Signing.
* Artifact storage.
* Internal distribution.
* Store submission.

Example pipeline:

```mermaid
flowchart TD
    A["Git Push"] --> B["CI Trigger"]
    B --> C["Install Dependencies"]
    C --> D["Lint and Type Check"]
    D --> E["Run Tests"]
    E --> F{"Checks Passed?"}
    F -->|No| G["Report Failure"]
    F -->|Yes| H["Build Application"]
    H --> I["Sign Artifact"]
    I --> J["Upload Artifact"]
    J --> K["Release Approval"]
    K --> L["Store Submission"]
```

GitHub Actions, GitLab CI/CD, Bitrise, and EAS Workflows are examples of platforms that can support mobile CI/CD.

# 🗁 Release Automation with GitHub Actions

A simplified workflow for validating a React Native project:

```yaml
name: React Native CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  validate:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Lint
        run: npm run lint --if-present

      - name: Run Tests
        run: npm test -- --runInBand
```

This example performs validation only. Android and iOS production builds require additional platform-specific runners, SDKs, signing credentials, and release configuration.

# 🗁 Secure Release Credentials

Mobile release credentials must be protected because compromised credentials can affect application distribution and update integrity.

Recommended practices:

* Store signing keys in protected secret storage.
* Restrict access to release credentials.
* Use CI/CD secret management.
* Avoid printing credentials in build logs.
* Rotate credentials when supported and appropriate.
* Maintain secure backups of required signing material.
* Separate development and production credentials.
* Require approval for production releases.

For Android applications using Play App Signing, understand the distinction between the upload key and the app signing key. Protect the upload key and follow Google's recovery procedures if it is compromised.

For iOS, protect distribution certificates, private keys, and associated provisioning information.

# 🗁 Store Review and Release Readiness

Before submitting a release, verify that the application meets the relevant store requirements.

| Area | Verification |
|---|---|
| Functionality | Core workflows work correctly |
| Performance | No major freezes or unacceptable startup delays |
| Stability | No known critical crashes |
| Privacy | Privacy disclosures match actual behavior |
| Permissions | Only necessary permissions are requested |
| Security | Sensitive information is handled appropriately |
| Metadata | Descriptions and screenshots are accurate |
| Accessibility | Important interactions are accessible |
| Compatibility | Supported devices and OS versions work |
| Signing | Correct production signing configuration is used |

Provide reviewers with valid access instructions when the application requires authentication or special access.

# 🗁 Post-Release Monitoring

Publishing is not the end of the release process.

Monitor the application after users begin installing it.

Important metrics include:

* Crash-free sessions.
* Crash rate.
* Application startup time.
* API failure rate.
* Network request latency.
* User retention.
* Application adoption.
* Uninstall rate.
* User feedback.
* Store ratings and reviews.

Common monitoring and analytics tools include Firebase Crashlytics, Sentry, and platform-specific store analytics.

Monitoring data should be collected and handled according to applicable privacy requirements.

# 🗁 Rollback and Recovery Strategy

A release rollback strategy helps teams respond to production incidents.

Possible recovery actions include:

* Stop or pause a staged rollout where supported.
* Fix the issue and submit a new application version.
* Disable a problematic feature through a remote feature flag.
* Revert a compatible OTA update.
* Restore a previously stable backend deployment.
* Communicate significant service disruptions to users.

Mobile applications generally cannot be rolled back in the same way as a server deployment. Existing installations may continue running the problematic version until users receive and install an update.

Plan recovery mechanisms before the release rather than after an incident occurs.

# 🗁 Common Publishing Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Android signing failure | Incorrect keystore configuration | Verify keystore, alias, and passwords |
| Google Play rejects upload | Invalid version code | Increment the version code |
| iOS archive failure | Incorrect signing configuration | Check certificates and provisioning profiles |
| App Store upload failure | Invalid bundle identifier or build metadata | Verify target configuration |
| Application crashes after release | Release-only configuration or optimization issue | Test the production build and inspect crash reports |
| API requests fail | Incorrect production endpoint | Verify environment configuration |
| Push notifications fail | Incorrect platform credentials or capabilities | Verify notification configuration |
| Deep links fail | Missing platform association configuration | Verify URL schemes and associated domains |
| OTA update does not apply | Runtime compatibility mismatch | Verify runtime version and native binary compatibility |

# 🗁 Publishing Checklist

Use this checklist before every production release.

**Application Configuration**

* [ ] Verify application ID and Bundle Identifier.
* [ ] Verify application name and icon.
* [ ] Increment application version and build number.
* [ ] Confirm production environment configuration.
* [ ] Verify API endpoints and feature flags.

**Build and Signing**

* [ ] Generate a production build.
* [ ] Verify signing configuration.
* [ ] Protect signing credentials.
* [ ] Confirm the correct build artifact.
* [ ] Test the production build on physical devices.

**Testing**

* [ ] Run unit tests.
* [ ] Run integration tests.
* [ ] Test authentication and authorization.
* [ ] Test network and offline behavior.
* [ ] Test notifications and deep links.
* [ ] Check performance and crash reports.

**Store Submission**

* [ ] Update store metadata.
* [ ] Upload screenshots and required graphics.
* [ ] Complete privacy and compliance declarations.
* [ ] Configure testing or production tracks.
* [ ] Submit the build for review.

**Post-Release**

* [ ] Monitor crashes and performance.
* [ ] Monitor API errors.
* [ ] Review user feedback.
* [ ] Track rollout progress.
* [ ] Prepare a hotfix or rollback strategy.

# 🗁 Best Practices

1. Automate repeatable build and validation tasks.
2. Test release builds instead of relying exclusively on development builds.
3. Keep application identifiers stable after publication.
4. Increment version and build numbers correctly.
5. Protect signing credentials and production secrets.
6. Separate development, staging, and production environments.
7. Use staged rollouts when available.
8. Maintain compatibility between OTA updates and native binaries.
9. Monitor production crashes and application performance.
10. Document the release process so that another team member can reproduce it.

# 🗁 Summary

React Native publishing is a structured release process involving application configuration, versioning, native builds, signing, testing, store submission, and production monitoring.

For Android, the primary distribution workflow uses Android App Bundles and Google Play Console. For iOS, developers use Xcode archives, App Store Connect, and TestFlight.

Expo Application Services can simplify build and submission workflows, while CI/CD platforms help automate validation and release operations.

A reliable publishing process protects application identity, signing credentials, user data, and release quality throughout the application's lifecycle.
