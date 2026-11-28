# GNOME Extension Compatibility in Ubuntu

GNOME Extensions integrate directly with GNOME Shell to modify desktop functionality and appearance. However, not every extension works with every GNOME Shell release.

Extension compatibility is an important consideration when installing, updating, or maintaining GNOME Extensions on Ubuntu.

An extension that works correctly on one Ubuntu release may fail on another because of differences in GNOME Shell versions, APIs, dependencies, and desktop implementation.

This document explains GNOME Extension compatibility, version checking, dependency management, compatibility troubleshooting, and practical testing methods.

# 🗁 Understanding GNOME Extension Compatibility

GNOME Extensions are designed to work with specific GNOME Shell versions and APIs.

Compatibility depends on several factors:

* GNOME Shell version.
* Extension-supported Shell versions.
* GNOME Shell API changes.
* JavaScript and GJS runtime behavior.
* Extension dependencies.
* Ubuntu-specific desktop modifications.
* Wayland or X11 session behavior.
* Extension maintenance and update status.

An extension may install successfully but fail to activate because its code uses APIs that are unavailable or changed in the installed GNOME Shell version.

# 🗁 GNOME Shell Version

The GNOME Shell version is one of the most important compatibility factors.

Check the installed version:

```bash
gnome-shell --version
```

Example output:

```text
GNOME Shell 46.0
```

The actual version depends on the Ubuntu release and installed updates.

Check GNOME Shell package information:

```bash
apt policy gnome-shell
```

Display the installed package version:

```bash
dpkg -l gnome-shell
```

# 🗁 Ubuntu Release and GNOME Version

Different Ubuntu releases ship with different GNOME Shell versions.

Check the Ubuntu release:

```bash
lsb_release -a
```

Alternatively:

```bash
cat /etc/os-release
```

Check the GNOME Shell version:

```bash
gnome-shell --version
```

Both pieces of information are useful when investigating extension compatibility.

Do not assume that two Ubuntu installations use the same GNOME Shell version simply because they belong to the same major Ubuntu family.

# 🗁 Understanding the `metadata.json` File

Every GNOME Extension contains a `metadata.json` file.

This file describes the extension and declares information such as:

* Extension UUID.
* Extension name.
* Description.
* Extension version.
* Supported GNOME Shell versions.
* Extension URL.

Example:

```json
{
  "uuid": "example-extension@example.com",
  "name": "Example Extension",
  "description": "An example GNOME Shell extension",
  "version": 1,
  "shell-version": [
    "45",
    "46",
    "47"
  ],
  "url": "https://example.com"
}
```

The `shell-version` property declares the GNOME Shell versions the extension claims to support.

An extension's metadata is a compatibility declaration, not proof that every feature works correctly on every listed version.

# 🗁 Locating Installed Extension Metadata

User-installed extensions are commonly stored under:

```text
~/.local/share/gnome-shell/extensions/
```

System-wide extensions are commonly stored under:

```text
/usr/share/gnome-shell/extensions/
```

List user-installed extensions:

```bash
ls ~/.local/share/gnome-shell/extensions/
```

List system-wide extensions:

```bash
ls /usr/share/gnome-shell/extensions/
```

Locate a particular extension's metadata file:

```bash
find ~/.local/share/gnome-shell/extensions/ \
  -name metadata.json
```

Search system-wide extensions:

```bash
find /usr/share/gnome-shell/extensions/ \
  -name metadata.json
```

Read an extension's metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Replace `EXTENSION_UUID` with the actual extension directory name.

# 🗁 Checking Supported GNOME Shell Versions

Inspect the metadata file:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

For a concise version list using `jq`:

```bash
jq -r '."shell-version"[]' \
  ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Check whether `jq` is installed:

```bash
jq --version
```

Install it if necessary:

```bash
sudo apt install jq
```

Compare the installed GNOME Shell version with the versions declared by the extension.

The extension may still require testing even when the installed version is listed.

# 🗁 GNOME Extensions Website Compatibility

The official GNOME Extensions website provides information about extension availability and compatibility.

Website:

<https://extensions.gnome.org/>

Before installing an extension:

1. Open the extension's page.
2. Review its description.
3. Check supported GNOME Shell versions.
4. Review recent updates.
5. Inspect reported issues.
6. Confirm that the extension is maintained.
7. Install it only when it is suitable for your environment.

The website's compatibility information may not capture every Ubuntu-specific issue.

# 🗁 Extension Manager Compatibility

Extension Manager provides a graphical interface for installing and managing GNOME Extensions.

Launch it:

```bash
extension-manager
```

If it is not installed:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

Extension Manager can help with:

* Browsing available extensions.
* Checking extension descriptions.
* Installing extensions.
* Enabling and disabling extensions.
* Managing extension preferences.
* Updating installed extensions.
* Removing extensions.

Review compatibility information before installing an extension.

# 🗁 GNOME Shell API Changes

GNOME Shell uses JavaScript APIs that can change between releases.

An extension may depend on:

* GNOME Shell internal modules.
* Shell UI components.
* Window manager interfaces.
* Workspace management APIs.
* Panel and overview interfaces.
* GObject Introspection libraries.
* GJS runtime behavior.

When an API changes, an older extension may stop working.

Typical symptoms include:

* Extension activation failure.
* Missing interface elements.
* JavaScript exceptions.
* Incorrect behavior.
* GNOME Shell instability.

Extension developers must update their code to accommodate relevant API changes.

# 🗁 GJS and JavaScript Compatibility

GNOME Extensions use GJS, the JavaScript runtime that provides access to GNOME platform libraries through GObject Introspection.

Compatibility can be affected by changes in:

* JavaScript language support.
* GJS versions.
* GNOME platform libraries.
* Imported modules.
* Signal handling.
* Object lifecycle behavior.
* Asynchronous operations.

A JavaScript extension can therefore be incompatible even when its `metadata.json` lists the installed GNOME Shell version.

Developers should test extensions against the actual GNOME Shell and GJS versions they intend to support.

# 🗁 Wayland and X11 Compatibility

GNOME supports both Wayland and X11 sessions, but some desktop behaviors differ.

Check the current session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible output:

```text
wayland
```

Or:

```text
x11
```

Some extensions depend on window-management behavior or functionality that differs between the two session types.

Potential compatibility differences include:

* Window positioning.
* Global keyboard shortcuts.
* Screen capture.
* Input handling.
* Window tracking.
* Application focus behavior.

An extension may work correctly under Wayland but have limitations under X11, or the reverse.

Always check the extension's documentation for session-specific limitations.

# 🗁 Ubuntu-Specific Extension Compatibility

Ubuntu includes distribution-specific GNOME Shell extensions.

Examples include:

* Ubuntu Dock.
* Ubuntu AppIndicators.
* Ubuntu-specific desktop integration.

List installed extensions:

```bash
gnome-extensions list
```

Find Ubuntu-related extensions:

```bash
gnome-extensions list | grep -i ubuntu
```

Inspect Ubuntu Dock:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

Inspect Ubuntu AppIndicator support:

```bash
gnome-extensions info ubuntu-appindicators@ubuntu.com
```

The UUIDs shown above are commonly used by Ubuntu, but installed extension identifiers should always be verified on the actual system.

Avoid installing alternative extensions that modify the same components without checking for conflicts.

# 🗁 Extension Dependencies

Some extensions require additional packages or libraries.

Dependencies may include:

* GJS.
* GNOME Shell libraries.
* GTK libraries.
* GObject Introspection bindings.
* External command-line utilities.
* Python or other runtime components.

An extension may fail to activate when a required dependency is missing.

Review the extension's documentation and installation instructions.

Check package information:

```bash
apt show PACKAGE_NAME
```

Check whether a package is installed:

```bash
dpkg -l PACKAGE_NAME
```

Search available packages:

```bash
apt search PACKAGE_NAME
```

Do not install arbitrary dependencies without confirming that the extension actually requires them.

# 🗁 Extension Version and Update Status

An extension's own version is different from the GNOME Shell version.

The extension version identifies the extension release, while the GNOME Shell version identifies the desktop environment release.

Inspect extension information:

```bash
gnome-extensions info EXTENSION_UUID
```

Review the extension's source repository for:

* Recent commits.
* Release notes.
* Compatibility updates.
* Open bug reports.
* Known limitations.
* Installation requirements.

A recently updated extension is not automatically stable, and an older extension is not necessarily incompatible. Test the actual release against the installed environment.

# 🗁 Understanding Compatibility Errors

Common compatibility-related errors include:

**Unsupported GNOME Shell version**

The extension does not declare support for the installed Shell version.

**Missing module**

The extension imports a module that is unavailable.

**Undefined function or property**

The extension uses an API that has changed or is not supported.

**Missing dependency**

A required library or external utility is unavailable.

**Extension activation failure**

GNOME Shell cannot initialize the extension.

**Runtime exception**

The extension encounters a JavaScript error during execution.

These errors should be investigated through extension logs and source code rather than resolved by blindly changing compatibility metadata.

# 🗁 Inspecting Extension Logs

GNOME Shell logs are useful for diagnosing compatibility problems.

Display GNOME Shell messages from the current boot:

```bash
journalctl -b /usr/bin/gnome-shell
```

Follow new GNOME Shell messages:

```bash
journalctl -f /usr/bin/gnome-shell
```

Inspect the user journal:

```bash
journalctl --user -b
```

Search for extension-related messages:

```bash
journalctl -b | grep -i extension
```

Search for JavaScript errors:

```bash
journalctl -b | grep -Ei 'javascript|exception|error'
```

Use the log output to identify the failing extension and the specific API or dependency involved.

# 🗁 Testing Extensions Safely

A controlled testing process makes compatibility problems easier to identify.

Recommended procedure:

1. Record the Ubuntu release.
2. Record the GNOME Shell version.
3. Check the extension's supported versions.
4. Review its documentation.
5. Install one extension.
6. Enable it.
7. Test its main functionality.
8. Review the logs.
9. Disable it if unexpected behavior occurs.
10. Continue with another extension only after testing.

Installing several extensions simultaneously makes it harder to identify which extension caused a problem.

# 🗁 Checking Extension Status

List all installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Inspect an extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Enable an extension:

```bash
gnome-extensions enable EXTENSION_UUID
```

Disable an extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

These commands help distinguish installation problems from activation problems.

# 🗁 Handling Unsupported Extensions

If an extension does not support the installed GNOME Shell version:

* Check whether a compatible release is available.
* Review the extension's source repository.
* Look for an actively maintained alternative.
* Check whether the extension has a known workaround.
* Avoid using an extension that causes desktop instability.

Do not edit `metadata.json` merely to add the current GNOME Shell version.

Changing the compatibility declaration does not update the extension's JavaScript code or restore removed APIs.

# 🗁 Avoiding Compatibility Workarounds

Some users attempt to force an extension to run by modifying its `shell-version` metadata.

For example, they may add a GNOME Shell version that is not officially supported.

This can make the extension appear compatible during installation, but it does not guarantee runtime compatibility.

Potential consequences include:

* Extension activation failure.
* Broken desktop interface elements.
* JavaScript exceptions.
* GNOME Shell instability.
* Unexpected behavior after system updates.

Use this approach only when you understand the code changes required and can test the extension safely.

# 🗁 Practical Lab: Verify Extension Compatibility

**Objective:** Evaluate whether a GNOME Extension is suitable for the installed Ubuntu environment.

Check the system:

```bash
lsb_release -a
```

```bash
gnome-shell --version
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

List installed extensions:

```bash
gnome-extensions list
```

Select an extension and inspect its metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Compare the declared supported Shell versions with the installed version.

Review the extension's documentation and test it in the desktop environment.

# 🗁 Practical Lab: Diagnose an Incompatible Extension

**Objective:** Identify and investigate an extension that fails to activate.

1. Select an extension that is reported as incompatible.
2. Inspect its metadata.
3. Check its extension version.
4. Inspect its status using `gnome-extensions info`.
5. Review GNOME Shell logs.
6. Identify missing modules or API errors.
7. Search the extension repository for a compatible release.
8. Install the compatible release if available.
9. Enable the extension.
10. Verify its behavior.

Useful commands:

```bash
gnome-extensions info EXTENSION_UUID
```

```bash
journalctl -b /usr/bin/gnome-shell
```

# 🗁 Best Practices

* Verify the GNOME Shell version before installing extensions.
* Check the extension's declared compatibility.
* Prefer actively maintained extensions.
* Review source code and issue reports when troubleshooting.
* Test extensions individually.
* Consider Wayland and X11 differences.
* Check required dependencies.
* Avoid blindly modifying compatibility metadata.
* Keep extensions updated.
* Disable extensions that cause instability.
* Maintain a record of known-good extensions for your Ubuntu release.

# 🗁 Knowledge Check

1. What determines GNOME Extension compatibility?
2. Which command displays the installed GNOME Shell version?
3. What information is stored in `metadata.json`?
4. What does the `shell-version` property declare?
5. Why can an extension fail even when its metadata lists the installed GNOME Shell version?
6. What is GJS?
7. How can you identify whether the current session uses Wayland or X11?
8. Which command displays extension information?
9. Why should you avoid blindly modifying `metadata.json`?
10. Which command can display GNOME Shell logs?

# 🗁 Key Takeaways

* GNOME Extension compatibility depends on the GNOME Shell version, APIs, dependencies, and session environment.
* The `metadata.json` file declares supported Shell versions.
* GJS and GNOME Shell API changes can break older extensions.
* Wayland and X11 may expose different behavior to extensions.
* Ubuntu includes distribution-specific GNOME extensions.
* Logs are essential for diagnosing extension activation and runtime problems.
* Editing compatibility metadata does not fix incompatible extension code.
* Testing extensions individually makes desktop maintenance more reliable.

# 🗁 Further Reading

* GNOME Extensions: <https://extensions.gnome.org/>
* GNOME Shell Source Code: <https://gitlab.gnome.org/GNOME/gnome-shell>
* GNOME Shell Extensions Development: <https://gjs.guide/extensions/>
* GJS Documentation: <https://gjs.guide/>
* GNOME JavaScript API Reference: <https://gjs-docs.gnome.org/>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
