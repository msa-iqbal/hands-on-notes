# Android Publishing

Android publishing is the process of preparing an application for distribution to users.

An application must go through several stages before it becomes publicly available:

* Finalize application functionality.
* Configure production build settings.
* Prepare application signing.
* Generate a release artifact.
* Test the release build.
* Configure the Google Play Console listing.
* Upload the application.
* Complete required declarations and reviews.
* Publish the application.
* Monitor and maintain the released application.

### 🖆 Android Distribution Channels

Android applications can be distributed through several channels.

| Distribution Channel | Description |
|---|---|
| Google Play Store | Official Android application marketplace |
| Internal distribution | Private distribution within an organization |
| Enterprise distribution | Distribution through managed enterprise environments |
| Direct APK distribution | Sharing APK files outside application stores |
| Alternative app stores | Distribution through third-party marketplaces |

Google Play is the primary distribution platform for many Android applications.

### 🖆 APK vs AAB

Android supports two important application packaging formats.

| Format | Description | Primary Use |
|---|---|---|
| APK | Android Package Kit | Installation and direct distribution |
| AAB | Android App Bundle | Publishing through Google Play |

An APK is directly installable on compatible Android devices.

An AAB is a publishing format that allows Google Play to generate optimized APKs for individual devices.

For most new Google Play applications, Android App Bundle is the recommended publishing format.

# 🗁 Prepare the Application for Release

Before generating a release artifact, verify that the application is ready for production.

### 🖆 Application Testing

Test all important application functionality.

Check:

* Application startup.
* Navigation.
* Authentication.
* API communication.
* Database operations.
* Data persistence.
* Permissions.
* Notifications.
* Background tasks.
* Error handling.
* Offline behavior.
* Different screen sizes.
* Different Android versions.

### 🖆 Remove Development Configuration

Production applications should not contain development-only configuration.

Review:

* Debug API endpoints.
* Test accounts.
* Temporary credentials.
* Development certificates.
* Debugging tools.
* Mock data.
* Test notifications.
* Development logging.
* Internal testing menus.

### 🖆 Production Environment Configuration

Use separate configurations for development, staging, and production.

Example environment structure:

```text
app/
├── src/
│   ├── main/
│   │   ├── java/
│   │   ├── res/
│   │   └── AndroidManifest.xml
│   │
│   ├── debug/
│   │
│   ├── staging/
│   │
│   └── release/
│
└── build.gradle.kts
```

Gradle product flavors and build types can help manage different environments.

Never place confidential backend credentials in application source code or build configuration that becomes part of the distributed application.

# 🗁 Configure Application Identity

Every Android application requires a unique application ID.

The application ID identifies the application on Android devices and in Google Play.

### 🖆 Application ID

Configure the application ID in the module-level Gradle file.

```kotlin
android {
    namespace = "com.example.myapp"

    defaultConfig {
        applicationId = "com.example.myapp"

        minSdk = 24
        targetSdk = 36

        versionCode = 1
        versionName = "1.0.0"
    }
}
```

The SDK values are illustrative. Select SDK versions according to current platform requirements and the application's compatibility strategy.

### 🖆 Application ID vs Namespace

These two Gradle properties serve different purposes.

| Property | Purpose |
|---|---|
| `applicationId` | Identifies the installed and published application |
| `namespace` | Defines the namespace for generated Android classes and resources |

Once an application is published, changing its application ID generally creates a different application rather than updating the existing one.

Choose the application ID carefully before the first release.

### 🖆 Version Code

`versionCode` is an integer used to identify application releases.

Each published update must use a higher version code than the previous release.

Example:

| Release | Version Code | Version Name |
|---|---:|---|
| Initial release | 1 | 1.0.0 |
| Bug fix | 2 | 1.0.1 |
| Feature update | 3 | 1.1.0 |
| Major update | 4 | 2.0.0 |

### 🖆 Version Name

`versionName` is the human-readable application version displayed to users.

Semantic versioning is commonly used:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

* Major: incompatible or substantial changes.
* Minor: new functionality.
* Patch: bug fixes and small improvements.

Android does not enforce semantic versioning; it is a versioning convention.

# 🗁 Configure the Production Build

Android Gradle Plugin provides build types and product flavors for managing application configurations.

### 🖆 Build Types

The most common build types are:

* Debug.
* Release.

Example:

```kotlin
android {
    buildTypes {
        debug {
            applicationIdSuffix = ".debug"
            versionNameSuffix = "-debug"
        }

        release {
            isMinifyEnabled = true
            isShrinkResources = true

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

### 🖆 Debug Build

Debug builds are intended for development and testing.

Typical characteristics:

* Debugging support.
* Development configuration.
* Test endpoints.
* Debug logging.
* Development signing.

Do not distribute debug builds as production releases.

### 🖆 Release Build

Release builds are prepared for distribution.

Typical characteristics:

* Production configuration.
* Release signing.
* Code shrinking.
* Resource shrinking.
* Appropriate logging restrictions.
* Final application testing.

### 🖆 Product Flavors

Product flavors allow multiple application variants to be generated from one codebase.

For example:

```kotlin
android {
    flavorDimensions += "environment"

    productFlavors {
        create("staging") {
            dimension = "environment"
            applicationIdSuffix = ".staging"
        }

        create("production") {
            dimension = "environment"
        }
    }
}
```

This configuration creates different variants for staging and production.

Keep environment-specific settings separate and ensure that production builds cannot accidentally connect to staging services.

# 🗁 Application Signing

Android requires applications to be digitally signed before installation or distribution.

Application signing establishes application identity and helps Android verify updates.

### 🖆 Signing Key Components

A signing setup commonly includes:

| Component | Description |
|---|---|
| Keystore | Container holding signing key information |
| Private key | Key used to sign the application |
| Certificate | Contains public identity information |
| Key alias | Identifies a particular key entry |
| Store password | Protects the keystore |
| Key password | Protects the private key entry |

### 🖆 Generate a Keystore

Android Studio provides a graphical interface for generating a signing key.

You can also use the Java `keytool` command.

```bash
keytool -genkeypair \
  -v \
  -keystore release-key.jks \
  -keyalg RSA \
  -keysize 4096 \
  -validity 10000 \
  -alias release
```

This creates a keystore containing a signing key.

Protect the keystore and its passwords carefully.

### 🖆 Inspect a Keystore

Use:

```bash
keytool -list -v \
  -keystore release-key.jks
```

This displays certificate and key information.

### 🖆 Configure Signing in Gradle

A release signing configuration can be defined in Gradle.

Avoid hardcoding passwords directly in the build script.

Example using environment variables:

```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file(
                System.getenv("ANDROID_KEYSTORE_PATH")
            )

            storePassword =
                System.getenv("ANDROID_KEYSTORE_PASSWORD")

            keyAlias =
                System.getenv("ANDROID_KEY_ALIAS")

            keyPassword =
                System.getenv("ANDROID_KEY_PASSWORD")
        }
    }

    buildTypes {
        release {
            signingConfig =
                signingConfigs.getByName("release")
        }
    }
}
```

Configure the environment variables securely in your development environment or CI/CD platform.

### 🖆 Protect Signing Credentials

Never commit the following to Git:

* `.jks` files.
* `.keystore` files.
* Keystore passwords.
* Private signing keys.
* Production credential files.

Add sensitive files to `.gitignore`.

```gitignore
*.jks
*.keystore
keystore.properties
```

If a signing credential is accidentally committed, removing it from the latest commit is not enough. Treat it as exposed and follow the appropriate key-rotation or recovery process.

# 🗁 Google Play App Signing

Google Play App Signing allows Google to manage the application signing key used to distribute applications.

It separates the upload key from the app signing key.

### 🖆 Upload Key

The upload key is used by the developer to sign the application bundle before uploading it to Google Play.

Google Play verifies the upload signature before accepting the artifact.

### 🖆 App Signing Key

The app signing key is used to sign the APKs distributed to users.

Google Play manages this key when Play App Signing is enabled.

### 🖆 Signing Workflow

```mermaid
flowchart TD
    A["Android Project"] --> B["Generate Release AAB"]
    B --> C["Sign with Upload Key"]
    C --> D["Upload to Google Play"]
    D --> E["Google Verifies Upload"]
    E --> F["Google Play App Signing"]
    F --> G["Generate Device-Specific APKs"]
    G --> H["Distribute to Users"]
```

### 🖆 Signing Key Management

Important practices:

* Back up the upload key securely.
* Protect signing passwords.
* Limit access to signing credentials.
* Use secure CI/CD secret storage.
* Document key ownership and recovery procedures.
* Understand the distinction between upload-key reset and app-signing-key management.

# 🗁 Generate an Android App Bundle

An Android App Bundle is the recommended publishing artifact for most Google Play applications.

Its file extension is `.aab`.

### 🖆 Build an App Bundle

Using Android Studio:

1. Open the Android project.
2. Select the appropriate production build variant.
3. Open the Build menu.
4. Select Generate Signed Bundle or APK.
5. Select Android App Bundle.
6. Choose the release signing configuration.
7. Complete the build process.

Using Gradle:

```bash
./gradlew bundleRelease
```

For a product flavor:

```bash
./gradlew bundleProductionRelease
```

The generated bundle is usually located under:

```text
app/build/outputs/bundle/release/
```

The exact output directory depends on the module and build variant.

### 🖆 APK Generation

To generate a release APK:

```bash
./gradlew assembleRelease
```

The generated APK is usually located under:

```text
app/build/outputs/apk/release/
```

APK files are useful for direct installation and certain testing or distribution workflows.

### 🖆 Verify the Generated Artifact

Before publishing:

* Confirm the application ID.
* Confirm the version code.
* Confirm the version name.
* Verify signing information.
* Check application permissions.
* Verify production endpoints.
* Test installation and application startup.
* Review the artifact size.

Useful Android SDK tools include:

```bash
apksigner verify --verbose --print-certs app-release.apk
```

For APK analysis, use Android Studio's APK Analyzer.

# 🗁 Test the Release Build

A release build can behave differently from a debug build.

Code shrinking, obfuscation, signing, and production configuration may introduce problems that are not visible during development.

### 🖆 Release Testing

Test the actual release artifact before uploading it.

Important test areas:

| Test Area | What to Verify |
|---|---|
| Installation | Application installs successfully |
| Startup | No crash during startup |
| Authentication | Login and logout work correctly |
| Navigation | All major screens function |
| API | Production services respond correctly |
| Storage | Data persists as expected |
| Permissions | Permission workflows work correctly |
| Notifications | Notifications are delivered appropriately |
| Performance | Startup and screen transitions are responsive |
| Security | No development credentials or insecure configuration |

### 🖆 Install an APK for Testing

```bash
adb install app-release.apk
```

Replace the filename with the generated APK path.

### 🖆 Update an Existing Installation

```bash
adb install -r app-release.apk
```

The update must be compatible with the installed application's package identity and signing certificate.

### 🖆 Test on Multiple Devices

Test across:

* Different Android versions.
* Different screen sizes.
* Different screen densities.
* Different CPU architectures.
* Different network conditions.
* Different device manufacturers.

Use both physical devices and emulators.

# 🗁 Google Play Console

Google Play Console is Google's platform for publishing, managing, and monitoring Android applications.

It provides application release management, testing tracks, store listing configuration, policy declarations, analytics, and crash reporting.

### 🖆 Create a Developer Account

To publish through Google Play:

1. Open [Google Play Console](https://play.google.com/console).
2. Sign in with a Google account.
3. Register for a developer account.
4. Complete the required developer verification.
5. Pay the applicable registration fee.
6. Accept the developer agreements.
7. Complete the required account information.

Google may require additional verification depending on the developer account type and current policies.

### 🖆 Create an Application

After accessing Play Console:

1. Select Create app.
2. Enter the application name.
3. Select the default language.
4. Choose the application or game category.
5. Select the free or paid distribution model.
6. Complete the declarations.
7. Create the application entry.

The application ID in the uploaded artifact must match the application entry.

### 🖆 Play Console Dashboard

The dashboard provides access to:

* App setup.
* Testing.
* Production releases.
* Store listing.
* App content.
* Policy status.
* App integrity.
* Quality metrics.
* Statistics.

The exact dashboard layout and required tasks may change as Google updates Play Console.

# 🗁 Configure the Google Play Store Listing

The store listing provides users with information about the application.

A clear listing improves discoverability and helps users understand the application's functionality.

### 🖆 Application Name

Choose a name that:

* Clearly identifies the application.
* Is easy to remember.
* Represents its functionality.
* Avoids misleading claims.
* Follows Google Play metadata requirements.

### 🖆 Short Description

The short description summarizes the application's primary purpose.

It should explain the main value of the application in concise language.

### 🖆 Full Description

The full description should explain:

* Main features.
* Important functionality.
* Intended users.
* Supported workflows.
* Relevant requirements.
* Important limitations.

Avoid misleading claims and keyword stuffing.

### 🖆 Application Icon

Prepare a high-quality application icon according to current Google Play asset requirements.

Use the appropriate high-resolution launcher icon asset and follow the store listing specifications.

### 🖆 Screenshots

Screenshots should represent actual application functionality.

Prepare screenshots for supported device categories where required.

Good screenshots should:

* Use readable text.
* Show important features.
* Avoid misleading content.
* Maintain consistent branding.
* Represent the current application interface.

### 🖆 Feature Graphic

Google Play requires a feature graphic for certain store presentation surfaces.

Prepare the image according to the current Play Console specifications.

### 🖆 Store Listing Assets

| Asset | Purpose |
|---|---|
| App icon | Application identity |
| Short description | Brief application summary |
| Full description | Detailed functionality |
| Screenshots | Visual demonstration |
| Feature graphic | Promotional presentation |
| App category | Application classification |
| Contact information | Developer communication |

# 🗁 App Content and Policy Declarations

Google Play requires developers to provide accurate information about application behavior and data handling.

The declarations depend on application functionality and the applicable distribution policies.

### 🖆 Privacy Policy

Applications that collect, process, or share user data may have privacy-policy requirements.

A privacy policy should clearly explain:

* What information is collected.
* Why information is collected.
* How information is used.
* Whether information is shared.
* How information is protected.
* How users can request deletion where applicable.
* How users can contact the developer.

The privacy policy must accurately reflect actual application behavior.

### 🖆 Data Safety Section

The Data Safety section describes how an application collects, shares, and handles user data.

Review:

* Data collection.
* Data sharing.
* Data security practices.
* Data deletion mechanisms.
* Relevant third-party SDK behavior.

Declarations must include relevant data practices from integrated SDKs and services.

### 🖆 Content Rating

Complete the content-rating questionnaire accurately.

The assigned rating depends on application content and functionality.

### 🖆 Target Audience

Declare the intended audience correctly.

Applications targeting children must follow the additional applicable requirements and policies.

### 🖆 Advertising Declaration

Declare whether the application contains advertisements.

Ensure that advertising behavior complies with Google Play policies and applicable privacy requirements.

### 🖆 App Access

If the application requires login or special access, provide the necessary review instructions and credentials through the designated Play Console process.

Reviewers must be able to access functionality that requires evaluation.

### 🖆 Permissions Declaration

Some permissions require additional declarations or approval.

Review the application's permission usage and ensure that every sensitive permission has a valid user-facing purpose.

# 🗁 Testing Tracks in Google Play

Google Play provides testing tracks that allow developers to distribute applications before a production release.

### 🖆 Internal Testing

Internal testing is intended for quick testing with a limited group of testers.

Typical use cases:

* Developer verification.
* QA testing.
* Internal demonstrations.
* Early release validation.

### 🖆 Closed Testing

Closed testing allows controlled distribution to selected testers.

Typical use cases:

* Beta testing.
* Customer acceptance testing.
* Feature validation.
* Feedback collection.

### 🖆 Open Testing

Open testing allows a broader group of users to participate in testing, subject to the configured availability and eligibility.

It helps developers collect feedback before production publication.

### 🖆 Production Testing and Release

The production track distributes the application to users according to the configured rollout.

### 🖆 Testing Track Comparison

| Track | Audience | Purpose |
|---|---|---|
| Internal | Small internal group | Rapid validation |
| Closed | Selected testers | Controlled beta testing |
| Open | Broader testing audience | Public beta testing |
| Production | Intended users | General availability |

Some developer accounts may be subject to additional testing requirements before production access. Check the current Play Console requirements for the specific account.

# 🗁 Upload and Publish the Application

After completing release preparation and required Play Console tasks, upload the Android App Bundle.

### 🖆 Upload an Application Bundle

General workflow:

1. Open the application in Google Play Console.
2. Select the appropriate release track.
3. Create a new release.
4. Upload the signed `.aab` file.
5. Review the release details.
6. Add release notes.
7. Resolve any blocking errors.
8. Save the release.
9. Submit it for review or rollout as appropriate.

### 🖆 Release Notes

Release notes explain what changed in the new version.

Include:

* New features.
* Bug fixes.
* Performance improvements.
* Important changes.
* Relevant user-facing updates.

Keep release notes accurate and concise.

### 🖆 Review Process

Google Play may perform automated and manual reviews.

Review considerations include:

* Policy compliance.
* Application functionality.
* Permissions.
* Privacy declarations.
* Data safety.
* Content rating.
* Application behavior.
* Store listing accuracy.

A submitted application is not necessarily available immediately. Review time can vary.

### 🖆 Production Rollout

A staged rollout allows developers to release an update to a percentage of eligible users before expanding distribution.

Example:

```mermaid
flowchart TD
    A["Prepare Production Release"] --> B["Upload AAB"]
    B --> C["Complete Review"]
    C --> D["Start Staged Rollout"]
    D --> E["Monitor Stability"]
    E --> F{"Problems Detected?"}
    F -->|"Yes"| G["Halt Rollout and Investigate"]
    F -->|"No"| H["Increase Rollout"]
    H --> I["Full Availability"]
    G --> J["Prepare Fix"]
```

A staged rollout reduces the initial exposure of a potentially problematic release.

# 🗁 Application Updates and Version Management

Publishing an application is not the end of the development lifecycle.

Applications require ongoing maintenance, bug fixes, compatibility updates, and security improvements.

### 🖆 Increment Version Code

Every new release uploaded to an existing application must use an appropriate higher version code.

Example:

```kotlin
defaultConfig {
    versionCode = 5
    versionName = "1.2.0"
}
```

### 🖆 Version Management Strategy

A practical release strategy:

| Version | Change |
|---|---|
| 1.0.0 | Initial release |
| 1.0.1 | Critical bug fix |
| 1.1.0 | New feature |
| 1.1.1 | Minor correction |
| 2.0.0 | Major application update |

### 🖆 Database Migration

When application updates change the local database schema, implement appropriate migrations.

For Room:

```kotlin
@Database(
    entities = [User::class],
    version = 2,
    exportSchema = true
)
abstract class AppDatabase : RoomDatabase()
```

A migration should preserve existing user data whenever possible.

Test database migrations using realistic previous-version database states.

### 🖆 Backward Compatibility

Before releasing an update:

* Test existing user data.
* Verify API compatibility.
* Test older supported Android versions.
* Check notification behavior.
* Validate authentication sessions.
* Test upgrade paths.
* Avoid unexpected data loss.

# 🗁 CI/CD for Android Publishing

Continuous Integration and Continuous Delivery automate the process of building, testing, signing, and distributing Android applications.

### 🖆 Android CI/CD Workflow

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["CI Pipeline Starts"]
    B --> C["Install Dependencies"]
    C --> D["Run Static Analysis"]
    D --> E["Run Unit Tests"]
    E --> F["Build Release Artifact"]
    F --> G["Verify Signing and Configuration"]
    G --> H["Upload to Testing Track"]
    H --> I["Run Release Validation"]
    I --> J["Production Approval"]
    J --> K["Publish Release"]
```

### 🖆 Build Android with Gradle

A basic CI build can execute:

```bash
./gradlew clean
./gradlew lint
./gradlew test
./gradlew bundleRelease
```

The actual tasks depend on the project's modules, flavors, and testing configuration.

### 🖆 CI/CD Platforms

Common automation platforms include:

* GitHub Actions.
* GitLab CI/CD.
* Jenkins.
* Bitrise.
* CircleCI.

### 🖆 Secure CI/CD Credentials

Use the CI/CD platform's secret-management system.

Protect:

* Upload keystores.
* Signing passwords.
* Play Console service-account credentials.
* API credentials.
* Deployment tokens.

Limit access to release credentials and avoid printing secrets in build logs.

### 🖆 Automated Play Store Upload

The Google Play Developer API can be used by authorized automation systems to manage releases.

Common automation options include:

* Gradle Play Publisher.
* Fastlane supply.
* Google Play Developer API integrations.

Test the automation workflow using an internal or closed testing track before automating production releases.

# 🗁 Monitor Application Performance and Quality

After publishing, monitor application quality and user experience.

Google Play Console provides reporting and quality information.

### 🖆 Android Vitals

Android Vitals provides information about important application quality metrics.

Common areas include:

* Crash rate.
* Application not responding (ANR) rate.
* Battery-related behavior.
* Startup performance.
* Excessive resource usage.

### 🖆 Crash Monitoring

Use appropriate crash-reporting tools to identify application failures.

Common services include:

* Firebase Crashlytics.
* Google Play Console Android Vitals.
* Other maintained crash-reporting platforms.

Avoid including passwords, authentication tokens, or sensitive personal data in crash reports.

### 🖆 User Feedback

Monitor:

* User reviews.
* Application ratings.
* Support requests.
* Feature requests.
* Reported bugs.
* Device-specific problems.

Use feedback to prioritize fixes and improvements.

### 🖆 Post-Release Maintenance

Establish a maintenance process that includes:

* Monitoring application stability.
* Updating vulnerable dependencies.
* Fixing reported defects.
* Supporting new Android versions.
* Updating target SDK requirements.
* Reviewing permissions.
* Maintaining backend compatibility.
* Publishing security updates.

# 🗁 Common Android Publishing Problems

| Problem | Possible Cause | Recommended Solution |
|---|---|---|
| Upload rejected | Invalid artifact or signing configuration | Verify bundle and signing |
| Version code conflict | Version code not incremented | Increase version code |
| Signature mismatch | Incorrect signing key | Verify signing configuration |
| Application crashes after release | Release-only configuration or R8 issue | Test release artifact |
| Missing application listing information | Incomplete store listing | Complete required metadata |
| Policy rejection | Incorrect declaration or policy violation | Review the relevant policy |
| Installation failure | Device compatibility issue | Review SDK and device requirements |
| API requests fail | Incorrect production endpoint or TLS setup | Verify production configuration |
| Login fails after update | Backend or token compatibility issue | Test session and API compatibility |
| Database migration failure | Incorrect schema migration | Test migration paths |
| Large application download | Unoptimized resources and dependencies | Use bundle optimization and resource shrinking |

# 🗁 Android Publishing Best Practices

### 🖆 Before Release

* Complete functional testing.
* Test the signed release artifact.
* Verify application identity.
* Review permissions.
* Verify production configuration.
* Protect signing credentials.
* Inspect application dependencies.
* Complete security testing.

### 🖆 During Publishing

* Use Android App Bundles for Google Play.
* Complete store listing information.
* Provide accurate privacy and Data Safety declarations.
* Use appropriate testing tracks.
* Review policy requirements.
* Write clear release notes.
* Use staged rollout where appropriate.

### 🖆 After Release

* Monitor crash and ANR rates.
* Review user feedback.
* Fix critical defects.
* Update dependencies.
* Maintain backend compatibility.
* Publish security updates.
* Track application version adoption.

# 🗁 Practical Exercises

### 🖆 Exercise: Configure a Production Build

Create a production build configuration.

Requirements:

* Set a unique application ID.
* Configure version code and version name.
* Separate staging and production environments.
* Enable release code shrinking.
* Disable development-only behavior.

### 🖆 Exercise: Generate a Signing Key

Generate an Android signing key using `keytool`.

Requirements:

* Create a keystore.
* Define a key alias.
* Protect the passwords.
* Inspect the certificate.
* Add sensitive files to `.gitignore`.
* Document a secure backup procedure.

### 🖆 Exercise: Generate an Android App Bundle

Generate a signed Android App Bundle.

Requirements:

* Select the production build variant.
* Use the correct signing configuration.
* Generate the `.aab` file.
* Verify the application ID.
* Verify the version information.
* Inspect the artifact.

### 🖆 Exercise: Prepare a Play Store Listing

Create a sample store listing.

Requirements:

* Application name.
* Short description.
* Full description.
* Application icon.
* Screenshots.
* Feature graphic.
* Contact information.
* Privacy policy.

### 🖆 Exercise: Configure Internal Testing

Use Google Play Console to configure an internal testing release.

Requirements:

* Create an internal testing track.
* Add authorized testers.
* Upload a signed application bundle.
* Add release notes.
* Publish the testing release.
* Install and test the distributed application.

### 🖆 Exercise: Build an Android CI Pipeline

Create a basic CI workflow.

Requirements:

* Trigger on code pushes.
* Install the required JDK.
* Build the Android project.
* Run Android Lint.
* Execute unit tests.
* Generate a release bundle.
* Store signing credentials securely.

### 🖆 Exercise: Release Monitoring

Prepare a post-release monitoring report.

Include:

* Application version.
* Release date.
* Crash rate.
* ANR rate.
* User feedback.
* Reported defects.
* Performance observations.
* Planned corrective actions.

# 🗁 Official Documentation and References

### 🖆 Android Build and Publishing

* [Publish Your App](https://developer.android.com/studio/publish)
* [Build Your App](https://developer.android.com/build)
* [Configure Build Variants](https://developer.android.com/build/build-variants)
* [Android App Bundle](https://developer.android.com/guide/app-bundle)
* [App Signing](https://developer.android.com/studio/publish/app-signing)
* [APK Analyzer](https://developer.android.com/studio/debug/apk-analyzer)

### 🖆 Google Play Console

* [Google Play Console](https://play.google.com/console)
* [Play Console Help](https://support.google.com/googleplay/android-developer/)
* [Prepare Your App for Review](https://support.google.com/googleplay/android-developer/answer/9859455)
* [Create and Set Up Your App](https://support.google.com/googleplay/android-developer/answer/9859152)
* [Testing Your App](https://support.google.com/googleplay/android-developer/answer/9845334)
* [Store Listing](https://support.google.com/googleplay/android-developer/answer/9859152)

### 🖆 Quality and Automation

* [Android Vitals](https://developer.android.com/topic/performance/vitals)
* [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics)
* [Google Play Developer API](https://developers.google.com/android-publisher)
* [Gradle](https://docs.gradle.org/)
* [GitHub Actions](https://docs.github.com/en/actions)

# 🗁 Summary

Android publishing involves more than generating an APK or uploading an AAB.

A successful release requires:

* Correct application identity and versioning.
* Production build configuration.
* Secure application signing.
* Release artifact generation.
* Thorough release testing.
* Accurate Google Play declarations.
* Store listing preparation.
* Testing and production deployment.
* Continuous monitoring and maintenance.

A reliable publishing workflow should be repeatable, automated where practical, and protected by appropriate security controls.
