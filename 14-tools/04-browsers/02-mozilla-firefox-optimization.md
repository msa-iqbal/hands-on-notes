# Mozilla Firefox Optimization Guide

Best Performance, Security, Privacy & Developer Setup

Firefox remains one of the strongest mainstream browsers for users who prioritize privacy, open standards, customization, and developer productivity. This guide focuses on optimizing Firefox for **security, privacy, performance, Linux compatibility, and web development** without unnecessarily breaking website functionality.

# 🗁 UPDATE FIREFOX FIRST

Before changing settings, ensure Firefox is running a current version.

Check your current version:

```text
about:support
```

Or open:

```text
about:preferences#general
```

Firefox normally checks for updates automatically.

### 🖆 Ubuntu / Debian

For an APT-managed installation:

```bash
sudo apt update
sudo apt upgrade firefox
```

If Firefox was installed through Snap or Flatpak, update it using the corresponding package manager:

```bash
sudo snap refresh firefox
```

```bash
flatpak update org.mozilla.firefox
```

Check the installed version:

```bash
firefox --version
```

**Note:** Use the update mechanism associated with your installation method. APT, Snap, Flatpak, and Mozilla's direct distribution are managed differently.

# 🗁 SETTINGS: GENERAL

Navigate to:

```text
about:preferences#general
```

### 🖆 Performance

Firefox automatically selects performance settings based on available hardware and operating-system capabilities.

Recommended approach:

* Keep **Use recommended performance settings** enabled initially.
* Enable **Use hardware acceleration when available** when the option is exposed.
* Disable hardware acceleration only when troubleshooting graphics problems, flickering, crashes, or video playback issues.

To configure performance manually:

1. Open General settings.
2. Locate the Performance section.
3. Uncheck **Use recommended performance settings**.
4. Review the available performance options.

### 🖆 Content Process Limit

Firefox manages its content processes automatically. The process limit is not a universal optimization setting, and increasing it can increase memory consumption.

Use the default configuration unless you have measured a specific performance or memory problem.

General RAM considerations:

| Available RAM | Recommendation |
| --- | --- |
| 4 GB | Keep defaults; minimize open tabs |
| 8 GB | Keep defaults; monitor memory usage |
| 16 GB | Default configuration is generally suitable |
| 32 GB+ | Keep automatic management unless testing demonstrates a benefit |

Monitor browser resource usage through:

```text
about:processes
```

### 🖆 Startup

Recommended:

* **Open previous windows and tabs:** Optional, depending on your workflow.
* Keep frequently used pages bookmarked rather than maintaining unnecessary tabs.
* Avoid restoring large sessions automatically if they cause slow startup.

Session restoration is convenient, but restoring many resource-intensive tabs can increase startup time and memory usage.

### 🖆 Downloads

Recommended:

* Use a dedicated download directory.
* Enable a download-location prompt if you regularly save files to different project directories.
* Review downloaded executable files before running them.

# 🗁 SETTINGS: PRIVACY & SECURITY

Navigate to:

```text
about:preferences#privacy
```

Firefox provides several built-in privacy and security protections.

### 🖆 Enhanced Tracking Protection

Recommended starting point:

**Strict**

Strict protection blocks or restricts:

* Cross-site tracking cookies.
* Tracking content across websites.
* Cryptominers.
* Known fingerprinters.
* Social media trackers.

Benefits:

* Reduced cross-site tracking.
* Less unwanted tracking activity.
* Potentially faster page loading.
* Better protection against browser fingerprinting.

However, Strict protection can interfere with:

* Authentication and login workflows.
* Embedded videos.
* Payment integrations.
* Third-party widgets.
* Some enterprise applications.

If a website stops working:

1. Click the shield icon beside the address bar.
2. Temporarily disable Enhanced Tracking Protection for that website.
3. Reload the page.
4. Re-enable protection when the compatibility issue is resolved.

Use Standard protection if you prioritize maximum compatibility.

### 🖆 HTTPS-Only Mode

Enable:

**Enable HTTPS-Only Mode in all windows**

HTTPS-Only Mode attempts to upgrade HTTP connections to HTTPS.

Benefits:

* Encrypted connections when supported.
* Reduced exposure to unencrypted HTTP traffic.
* Better protection on public Wi-Fi networks.

Some legacy websites support only HTTP. Firefox can offer an exception when a secure connection is unavailable.

### 🖆 Cookies & Site Data

Recommended:

* Keep cookies enabled.
* Use Strict Enhanced Tracking Protection if compatible with your websites.
* Clear cookies selectively when troubleshooting website login or session problems.

Optional:

**Delete cookies and site data when Firefox is closed**

Enable this only if you prefer automatic cleanup and understand that websites may require you to sign in again.

For most users, retaining cookies while using tracking protection provides a better balance between privacy and convenience.

### 🖆 Firefox Data Collection

Navigate to the Firefox Data Collection and Use section.

Depending on your privacy preferences, disable:

* Send technical and interaction data to Mozilla.
* Allow Firefox to install and run studies.
* Send daily usage ping to Mozilla.
* Automatically send crash reports.

These settings control different types of diagnostic and usage information. Disabling them is a privacy preference rather than a performance optimization.

# 🗁 SETTINGS: SEARCH

Navigate to:

```text
about:preferences#search
```

### 🖆 Recommended Search Engines

Privacy-focused:

* DuckDuckGo
* Brave Search

General research and development:

* Google
* Brave Search
* DuckDuckGo

Recommended default:

* Brave Search, if you prefer its search experience.
* DuckDuckGo, if you prefer its privacy-focused search experience.
* Google, if you depend on its search results and ecosystem.

You can also configure keyword shortcuts for frequently used search engines.

Example:

```text
g       Google
ddg     DuckDuckGo
brave   Brave Search
```

The available search engines and shortcut behavior depend on the installed Firefox version and configuration.

# 🗁 SETTINGS: PASSWORDS

Firefox includes a built-in password manager.

If you use Bitwarden or another dedicated password manager:

1. Install the official browser extension.
2. Configure the password manager.
3. Test autofill and login functionality.
4. Disable Firefox password saving only after confirming the alternative works.

Recommended:

* Enable password breach alerts where available.
* Use unique passwords for every account.
* Enable multifactor authentication for important accounts.
* Protect the password manager with a strong master password.

Do not disable your existing password manager before confirming that your replacement is configured correctly.

# 🗁 SETTINGS: DNS OVER HTTPS

Navigate to:

```text
about:preferences#privacy
```

Find **DNS over HTTPS** under the relevant DNS settings section.

DNS over HTTPS encrypts DNS requests between Firefox and the selected resolver.

### 🖆 Available Protection Levels

| Protection | Behavior |
| --- | --- |
| Default | Uses secure DNS when appropriate and can fall back to system DNS |
| Increased | Keeps the selected secure DNS provider active, with fallback behavior |
| Max | Requires secure DNS and displays an error if secure resolution fails |
| Custom | Allows more specific provider and fallback configuration |
| Off | Uses the system DNS resolver |

### 🖆 Recommended Configuration

For most users:

```text
Default Protection
```

For users who explicitly want a selected encrypted DNS provider:

```text
Increased Protection
```

For strict DNS privacy requirements:

```text
Max Protection
```

Max Protection can interrupt browsing when the selected resolver is unavailable. It can also conflict with captive portals, enterprise DNS policies, VPN configurations, and local network services.

### 🖆 Recommended DNS Providers

| Provider | DNS Address |
| --- | --- |
| Cloudflare | 1.1.1.1 |
| Quad9 | 9.9.9.9 |
| NextDNS | Custom configuration |

These addresses are conventional DNS resolver addresses. Firefox's custom DoH configuration requires the provider's HTTPS resolver endpoint, not simply an IP address.

For NextDNS, use the provider's generated Firefox-compatible configuration.

**Important:** DNS over HTTPS changes which resolver receives your DNS queries. Choose a provider whose privacy policy and operational model you trust.

# 🗁 SETTINGS: FIREFOX SYNC

Navigate to:

```text
about:preferences#sync
```

Sign in with your Mozilla account to synchronize supported browser data.

Recommended:

* Bookmarks.
* History.
* Settings.
* Open tabs.
* Passwords, if you want them synchronized and understand the security implications.

Optional:

* Extensions.
* Addresses.
* Payment methods, where supported.

Extension synchronization can be useful across devices, but different operating systems and browser configurations may require different extension setups.

# 🗁 ADVANCED PRIVACY SETTINGS

Open:

```text
about:config
```

Accept the configuration warning.

**Important:** Advanced preferences can change browser behavior, reduce compatibility, or disable security features. Modify only settings you understand, record their original values, and test after each change.

### 🖆 WebRTC Privacy

Search:

```text
media.peerconnection.enabled
```

Default:

```text
true
```

Setting it to:

```text
false
```

disables WebRTC functionality.

This can affect:

* Google Meet.
* Zoom Web.
* Microsoft Teams.
* Browser-based video conferencing.
* Real-time audio and video applications.

**Recommendation:** Keep the default value for normal browsing and development. Disable WebRTC only when you have a specific privacy requirement and accept the compatibility impact.

For VPN users, test the actual browser network behavior rather than assuming a VPN automatically prevents every possible IP disclosure.

### 🖆 Telemetry and Data Collection

Prefer the supported settings interface:

```text
about:preferences#privacy
```

Disable the data-collection options according to your privacy preferences.

Some historical preferences include:

```text
toolkit.telemetry.enabled
datareporting.healthreport.uploadEnabled
browser.ping-centre.telemetry
```

These preferences can vary in relevance across Firefox versions. They should not be treated as a complete or guaranteed telemetry-disable mechanism.

Use the current Firefox settings interface as the primary configuration method.

### 🖆 Disable Pocket

Search:

```text
extensions.pocket.enabled
```

Set:

```text
false
```

This preference may be unavailable or irrelevant in some Firefox versions.

Use the interface or supported customization options when available.

### 🖆 Prefetching

Search:

```text
network.prefetch-next
```

Default:

```text
true
```

Optional privacy-focused setting:

```text
false
```

Potential benefits:

* Fewer speculative network requests.
* Reduced background activity.
* Less preloading of pages you may never visit.

Trade-off:

* Some navigation may become slightly slower.

Treat this as an optional preference, not a mandatory performance optimization.

# 🗁 PERFORMANCE TWEAKS

### 🖆 Verify Hardware Acceleration

Open:

```text
about:support
```

Find the Graphics section.

Inspect:

```text
Compositing
```

Look for:

```text
WebRender
```

WebRender is Firefox's graphics rendering system. Its exact rendering backend and acceleration status depend on the GPU, driver, operating system, and Firefox build.

Also inspect:

* GPU information.
* Hardware video decoding.
* Driver version.
* Compositing status.
* WebGL renderer.

### 🖆 Linux Video Acceleration

Hardware video decoding can reduce CPU usage during supported video playback.

#### 🗎 Intel GPUs

On supported Ubuntu/Debian systems:

```bash
sudo apt update
sudo apt install intel-media-va-driver-non-free
```

Package availability and naming depend on the distribution release and enabled repositories.

#### 🗎 AMD GPUs

```bash
sudo apt update
sudo apt install mesa-va-drivers
```

#### 🗎 Verify VA-API

Install the diagnostic utility:

```bash
sudo apt install vainfo
```

Run:

```bash
vainfo
```

Check whether the expected VA-API driver and supported codec profiles are available.

Also inspect Firefox:

```text
about:support
```

Hardware acceleration and video decoding depend on more than installing a driver. Firefox build configuration, graphics drivers, codec support, compositor, and desktop session can all affect the result.

### 🖆 Monitor Browser Resource Usage

Open:

```text
about:processes
```

Use this page to identify tabs and processes consuming excessive CPU or memory.

For additional diagnostics:

```text
about:memory
```

Useful practices:

* Close unused tabs.
* Remove unnecessary extensions.
* Avoid keeping resource-intensive development tools open indefinitely.
* Update graphics drivers.
* Restart Firefox after significant configuration changes.

# 🗁 EXTENSION MANAGEMENT

Open:

```text
about:addons
```

Keep extensions minimal. Every extension introduces additional code, permissions, maintenance requirements, and potentially more attack surface.

Install extensions only from trusted sources.

### 🖆 Security & Privacy

* [uBlock Origin](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/)
* [Bitwarden](https://addons.mozilla.org/en-US/firefox/addon/bitwarden-password-manager/)

### 🖆 Development

* [React Developer Tools](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)
* [Wappalyzer](https://addons.mozilla.org/en-US/firefox/addon/wappalyzer/)
* [JSON Viewer Pro](https://addons.mozilla.org/en-US/firefox/addon/json-viewer-pro/)
* [Lighthouse](https://addons.mozilla.org/en-US/firefox/addon/google-lighthouse/)
* [ColorZilla](https://addons.mozilla.org/en-US/firefox/addon/colorzilla/)

Check extension compatibility and maintenance before installing. Some tools may have alternative implementations or may work better as standalone developer tools.

### 🖆 Optional Privacy

* [Firefox Multi-Account Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/)

Benefits:

* Separate website identities.
* Isolated cookies between containers.
* Multiple accounts on the same website.
* Better separation between personal and work browsing.

Containers are useful for organizing sessions, but they are not a replacement for separate operating-system security boundaries.

# 🗁 DEVELOPER TOOLS SETUP

Open Developer Tools:

```text
F12
```

Or:

```text
Ctrl + Shift + I
```

### 🖆 Recommended Developer Tools

**Inspector**

* Inspect HTML elements.
* Modify CSS.
* Debug layout problems.
* Inspect computed styles.

**Console**

* Execute JavaScript.
* Inspect runtime errors.
* Debug application behavior.
* Monitor warnings.

**Debugger**

* Set breakpoints.
* Inspect variables.
* Step through JavaScript.
* Debug asynchronous code.

**Network**

* Inspect HTTP requests and responses.
* Analyze request headers.
* Inspect response payloads.
* Monitor API performance.
* Identify failed requests.

**Performance**

* Record page activity.
* Analyze rendering performance.
* Identify long-running tasks.
* Investigate responsiveness problems.

**Storage**

* Inspect cookies.
* Inspect local storage.
* Inspect session storage.
* Inspect IndexedDB.
* Debug service workers and cache behavior.

### 🖆 Disable HTTP Cache During Development

Open Developer Tools and navigate to the Network panel.

Enable:

```text
Disable Cache
```

This setting applies while Developer Tools is open.

It is useful for testing fresh asset delivery and avoiding stale cached resources.

### 🖆 Responsive Design Mode

Open:

```text
Ctrl + Shift + M
```

Use it to test:

* Mobile layouts.
* Tablet layouts.
* Responsive breakpoints.
* Touch interactions.
* Device viewport dimensions.

# 🗁 PROFILE MANAGEMENT

Use separate Firefox profiles to isolate different browsing environments.

Open:

```text
about:profiles
```

### 🖆 Personal Profile

Use for:

* Email.
* Social media.
* Banking.
* Personal browsing.
* Personal extensions.

### 🖆 Work Profile

Use for:

* GitHub.
* Company accounts.
* Development tools.
* Work email.
* Project management systems.

### 🖆 Testing Profile

Recommended configuration:

* No unnecessary extensions.
* Clean browsing history.
* Default privacy settings.
* No personal accounts.
* Isolated website testing.

A clean profile helps determine whether a problem comes from the website, browser configuration, extensions, or stored site data.

### 🖆 Create a New Profile

1. Open `about:profiles`.
2. Select Create a New Profile.
3. Follow the profile creation wizard.
4. Give the profile a descriptive name.
5. Launch the new profile.

**Important:** Do not manually delete Firefox profile directories without backing up important data.

# 🗁 USEFUL FIREFOX INTERNAL URLS

| URL | Purpose |
| --- | --- |
| `about:config` | Advanced preferences |
| `about:support` | Troubleshooting information |
| `about:profiles` | Profile management |
| `about:addons` | Extension management |
| `about:preferences` | Browser settings |
| `about:processes` | Process and resource monitoring |
| `about:memory` | Memory diagnostics |
| `about:networking` | Network diagnostics |
| `about:performance` | Performance monitoring |
| `about:policies` | Enterprise policy information |
| `about:cache` | Cache diagnostics, where supported |

Some internal pages and their available information may change between releases.

# 🗁 USEFUL KEYBOARD SHORTCUTS

| Action | Shortcut |
| --- | --- |
| New Tab | `Ctrl + T` |
| Close Tab | `Ctrl + W` |
| Restore Closed Tab | `Ctrl + Shift + T` |
| New Private Window | `Ctrl + Shift + P` |
| Search Tabs | `Ctrl + Shift + A` |
| Developer Tools | `F12` |
| Inspect Element | `Ctrl + Shift + C` |
| Responsive Design Mode | `Ctrl + Shift + M` |
| Find on Page | `Ctrl + F` |
| Open Downloads | `Ctrl + J` |
| Open History | `Ctrl + H` |
| Open Bookmarks | `Ctrl + Shift + O` |
| Reload Page | `Ctrl + R` |
| Hard Reload | `Ctrl + Shift + R` |

# 🗁 TROUBLESHOOTING FIREFOX

### 🖆 Website Is Not Loading Correctly

Try:

1. Reload the page.
2. Temporarily disable Enhanced Tracking Protection for the website.
3. Clear the website's cookies and cache.
4. Test the website in a private window.
5. Test with a clean Firefox profile.

### 🖆 High CPU or Memory Usage

Open:

```text
about:processes
```

Identify resource-intensive tabs and processes.

Then:

* Close unnecessary tabs.
* Disable unused extensions.
* Update Firefox.
* Check for problematic websites.
* Inspect hardware acceleration.

### 🖆 Graphics or Video Problems

Open:

```text
about:support
```

Inspect the Graphics section.

If problems continue:

1. Update graphics drivers.
2. Restart Firefox.
3. Test with hardware acceleration disabled.
4. Compare the result.

### 🖆 Extension Problems

Open:

```text
about:addons
```

Disable extensions individually to identify conflicts.

### 🖆 Troubleshoot Mode

Firefox includes a Troubleshoot Mode that temporarily disables extensions, themes, and certain customizations.

Open the Firefox menu, select Help, and choose Troubleshoot Mode.

Use it to determine whether browser customization is responsible for a problem.

### 🖆 Refresh Firefox

Firefox provides a refresh option that creates a clean browser configuration while preserving selected important personal data.

Use the Refresh Firefox option from the troubleshooting interface when ordinary troubleshooting is insufficient.

Back up important profile data before performing major recovery operations.

# 🗁 RECOMMENDED CONFIGURATION SUMMARY

### 🖆 Security

* HTTPS-Only Mode enabled.
* Password breach alerts enabled.
* Trusted password manager configured.
* Multifactor authentication enabled for important accounts.
* Firefox kept up to date.

### 🖆 Privacy

* Strict Enhanced Tracking Protection, if compatible.
* DNS over HTTPS configured according to network requirements.
* Unnecessary data collection disabled.
* Minimal extension permissions.
* WebRTC left enabled unless there is a specific reason to disable it.

### 🖆 Performance

* Hardware acceleration enabled when stable.
* WebRender and GPU status verified.
* Automatic process management retained.
* Unnecessary tabs and extensions removed.
* Resource usage monitored through `about:processes`.

### 🖆 Developer Essentials

* React Developer Tools.
* Wappalyzer.
* JSON Viewer Pro.
* Lighthouse, where compatible.
* ColorZilla.
* Firefox Multi-Account Containers.
* Bitwarden.
* uBlock Origin.

### 🖆 Linux

* Graphics drivers updated.
* VA-API support verified.
* `vainfo` used for diagnostics.
* WebRender status checked.
* Hardware video decoding tested.

# 🗁 PRACTICAL EXERCISES

1. Configure Enhanced Tracking Protection to Strict and test a website that uses third-party authentication.
2. Configure DNS over HTTPS and compare Default and Increased Protection.
3. Inspect Firefox's graphics information through `about:support`.
4. Use `about:processes` to identify a resource-intensive website.
5. Create Personal, Work, and Testing profiles.
6. Use Developer Tools to inspect an API request and its response headers.
7. Use Multi-Account Containers to sign in to two accounts on the same website.
8. Troubleshoot an extension conflict using Troubleshoot Mode.

# 🗁 FINAL RECOMMENDATION

Firefox provides a strong combination of privacy controls, open web standards, customization, and developer tools.

A balanced configuration should prioritize:

* Built-in tracking protection.
* HTTPS connections.
* Secure password management.
* Appropriate DNS protection.
* Stable hardware acceleration.
* Minimal extensions.
* Separate browser profiles.
* Developer Tools for debugging and performance analysis.

Avoid applying every advanced preference simply because it is available. The best configuration is one that improves privacy and security while preserving reliability, compatibility, and productivity.

# 🗁 RESOURCES & REFERENCES

* [Mozilla Firefox](https://www.mozilla.org/firefox/)
* [Firefox Support](https://support.mozilla.org/)
* [Firefox Performance Settings](https://support.mozilla.org/en-US/kb/performance-settings)
* [Enhanced Tracking Protection](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop)
* [DNS over HTTPS Configuration](https://support.mozilla.org/en-US/kb/dns-over-https)
* [Firefox Data Collection Settings](https://support.mozilla.org/en-US/kb/manage-firefox-data-collection-privacy-settings)
* [Firefox Developer Tools](https://firefox-source-docs.mozilla.org/devtools-user/)
* [Firefox Add-ons](https://addons.mozilla.org/)

**Related Hands-on-Notes documents:**

* `01-google-chrome-optimization.md`
* `03-brave-browser-optimization.md`
