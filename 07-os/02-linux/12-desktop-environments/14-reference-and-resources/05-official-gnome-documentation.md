# Official GNOME Documentation

GNOME provides official documentation for users, developers, system administrators, and contributors. These resources explain how to use the GNOME desktop, configure its components, develop GNOME applications, and contribute to the project.

This guide introduces the most useful official GNOME documentation sources and explains when to use each one.

# 🗁 GNOME Official Website

The official GNOME website is the starting point for information about the GNOME project, its desktop environment, applications, technologies, and community.

Website:

<https://www.gnome.org/>

Useful areas include:

* **GNOME Desktop:** Information about the desktop environment and its features.
* **GNOME Applications:** Official applications maintained by the GNOME project.
* **GNOME Technologies:** Information about the technologies used to build GNOME.
* **Contribute:** Information about contributing to GNOME development and community projects.

# 🗁 GNOME Help

GNOME Help is the official end-user documentation for using the GNOME desktop.

Documentation:

<https://help.gnome.org/>

It covers common desktop operations, including:

* Navigating the GNOME desktop.
* Managing windows and workspaces.
* Using the Activities Overview.
* Managing files and folders.
* Configuring displays and monitors.
* Connecting to networks.
* Managing user accounts.
* Configuring accessibility features.
* Changing desktop preferences.
* Troubleshooting common desktop problems.

Use GNOME Help when you need instructions for performing an operation through the graphical interface.

# 🗁 GNOME User Documentation

GNOME documentation is also maintained in the GNOME GitLab infrastructure.

Repository:

<https://gitlab.gnome.org/GNOME/gnome-user-docs>

This repository contains the source files used to produce GNOME user documentation.

It is useful when you want to:

* Inspect documentation source files.
* Check documentation changes.
* Report documentation issues.
* Contribute corrections or translations.
* Understand how GNOME user documentation is organized.

# 🗁 GNOME Developer Documentation

GNOME Developer Documentation provides technical information for developers building applications and extensions using GNOME technologies.

Documentation:

<https://developer.gnome.org/>

Important development topics include:

* GTK application development.
* GNOME Human Interface Guidelines.
* GObject and GObject Introspection.
* GLib utilities and data structures.
* GSettings configuration.
* D-Bus communication.
* GNOME application development practices.
* Accessibility and internationalization.

Developers should use the documentation corresponding to the library version and development environment they are targeting.

# 🗁 GTK Documentation

GTK is the graphical user interface toolkit used by GNOME and many Linux applications.

Official documentation:

<https://docs.gtk.org/>

GTK documentation includes references for:

* GTK 3.
* GTK 4.
* Widgets and containers.
* Layout management.
* Events and input handling.
* CSS styling.
* Application windows.
* Dialogs and user interfaces.
* Accessibility.
* Application development APIs.

GTK 3 and GTK 4 have different APIs and architectural approaches. Always consult the documentation for the version used by your application.

# 🗁 GNOME Human Interface Guidelines

The GNOME Human Interface Guidelines (HIG) describe design principles and interface conventions for GNOME applications.

Documentation:

<https://developer.gnome.org/hig/>

The guidelines cover:

* Application navigation.
* Window layouts.
* Buttons and controls.
* Dialogs and menus.
* Keyboard interaction.
* Accessibility.
* Responsive layouts.
* Visual consistency.
* Application behavior.

The HIG is especially useful for developers designing applications that should feel consistent with the GNOME desktop.

# 🗁 GNOME Shell Documentation

GNOME Shell implements the main desktop interface, including the top bar, Activities Overview, workspaces, application launcher, and system interface.

Source repository:

<https://gitlab.gnome.org/GNOME/gnome-shell>

The repository is useful for inspecting:

* GNOME Shell source code.
* Shell interface components.
* JavaScript implementation.
* Extension integration.
* Issue reports.
* Development history.

For desktop customization, also consult the GNOME Shell Extensions website:

<https://extensions.gnome.org/>

This website provides GNOME Shell extensions that add or modify desktop functionality.

# 🗁 GNOME Extensions Documentation

GNOME Shell extensions allow users and developers to customize GNOME Shell behavior.

Useful resources:

* Extension website: <https://extensions.gnome.org/>
* Extension development guide: <https://gjs.guide/extensions/>
* GNOME Shell source: <https://gitlab.gnome.org/GNOME/gnome-shell>

The extension development guide explains:

* Extension structure.
* Metadata configuration.
* Extension entry points.
* Preferences interfaces.
* GSettings integration.
* GNOME Shell APIs.
* Extension installation and testing.
* Compatibility across GNOME versions.

Before installing or developing an extension, check whether it supports your installed GNOME Shell version.

# 🗁 GSettings and GIO Documentation

GSettings is GNOME's high-level configuration system. It provides a structured way for applications and desktop components to store and retrieve settings.

Official documentation:

<https://docs.gtk.org/gio/>

Useful topics include:

* GSettings objects.
* Schemas and keys.
* Default values.
* Configuration backends.
* GVariant data types.
* Application configuration.

For practical command-line operations, consult the `gsettings` manual:

```bash
man gsettings
```

List available schemas:

```bash
gsettings list-schemas
```

Inspect keys in a schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Read a setting:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Change a setting:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Reset a setting:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

# 🗁 GNOME GitLab

GNOME GitLab is the central development platform for many GNOME projects.

Website:

<https://gitlab.gnome.org/>

It provides access to:

* Source code repositories.
* Bug reports and feature requests.
* Merge requests.
* Development discussions.
* Release information.
* Project documentation.

Some important repositories include:

| Project | Repository |
|---|---|
| GNOME Shell | <https://gitlab.gnome.org/GNOME/gnome-shell> |
| GNOME Settings | <https://gitlab.gnome.org/GNOME/gnome-control-center> |
| GNOME Files | <https://gitlab.gnome.org/GNOME/nautilus> |
| GNOME User Documentation | <https://gitlab.gnome.org/GNOME/gnome-user-docs> |
| GNOME Tweaks | <https://gitlab.gnome.org/GNOME/gnome-tweaks> |

When troubleshooting a GNOME component, its repository can help identify known bugs, supported versions, and recent changes.

# 🗁 GNOME Release Information

GNOME publishes release information for its desktop environment and related software.

Release information:

<https://release.gnome.org/>

GNOME releases include updates to:

* GNOME Shell.
* GNOME Settings.
* Core applications.
* GTK and related technologies.
* Desktop features.
* Accessibility.
* Performance and stability.

Check release notes when investigating differences between GNOME versions or determining whether a feature is available in your installed release.

# 🗁 GNOME Discourse

GNOME Discourse is a community discussion platform for GNOME users, developers, and contributors.

Website:

<https://discourse.gnome.org/>

It is useful for:

* Asking technical questions.
* Discussing GNOME development.
* Learning about project changes.
* Finding community troubleshooting discussions.
* Participating in development and design conversations.

When searching community discussions, verify technical instructions against current official documentation and your installed software version.

# 🗁 Finding Documentation for Your Installed GNOME Version

Documentation and available features can differ between GNOME releases. Identify your installed version before following version-specific instructions.

Check the GNOME Shell version:

```bash
gnome-shell --version
```

Check the installed GNOME Shell package:

```bash
apt policy gnome-shell
```

Check the operating system version:

```bash
cat /etc/os-release
```

Check the current desktop session:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Use these details when searching documentation, reporting bugs, or troubleshooting extension compatibility.

# 🗁 Recommended Documentation Workflow

Follow this workflow when investigating a GNOME feature or problem:

1. Identify the installed GNOME and Ubuntu versions.
2. Search GNOME Help for user-facing instructions.
3. Consult the relevant official API documentation for technical behavior.
4. Check the component's GNOME GitLab repository for issues and changes.
5. Search GNOME Discourse for related community discussions.
6. Test any configuration changes in your own environment.
7. Record the working solution and the software versions involved.

# 🗁 Practical Exercises

**Exercise: Explore GNOME's official documentation**

1. Open <https://help.gnome.org/>.
2. Find the documentation about managing windows and workspaces.
3. Identify the instructions for changing display settings.
4. Find the documentation for accessibility features.

**Exercise: Explore GNOME developer resources**

1. Open <https://developer.gnome.org/>.
2. Locate the GTK documentation.
3. Find the GTK 4 reference.
4. Open the GNOME Human Interface Guidelines.
5. Identify three interface design recommendations.

**Exercise: Investigate a GNOME component**

1. Run `gnome-shell --version`.
2. Open the GNOME Shell repository.
3. Locate its issue tracker.
4. Search for an issue related to your installed version.
5. Compare the issue discussion with your local environment.

# 🗁 Knowledge Check

1. Which website provides official GNOME desktop user documentation?
2. Where can developers find GTK API references?
3. What is the purpose of the GNOME Human Interface Guidelines?
4. Where is GNOME Shell's source code maintained?
5. Which command displays the installed GNOME Shell version?
6. Why should you verify extension compatibility before installation?
7. Where can you find GNOME community discussions?

# 🗁 Key Takeaways

* GNOME Help is the primary resource for end-user desktop instructions.
* GNOME Developer Documentation provides technical development resources.
* GTK documentation is essential for understanding GTK application development.
* The GNOME Human Interface Guidelines explain consistent interface design.
* GNOME GitLab provides source code, issue tracking, and development history.
* GNOME Discourse provides community discussions and technical assistance.
* Always identify your installed GNOME version before following version-specific instructions.

# 🗁 Further Reading

* GNOME Official Website: <https://www.gnome.org/>
* GNOME Help: <https://help.gnome.org/>
* GNOME Developer Documentation: <https://developer.gnome.org/>
* GTK Documentation: <https://docs.gtk.org/>
* GNOME Human Interface Guidelines: <https://developer.gnome.org/hig/>
* GNOME GitLab: <https://gitlab.gnome.org/>
* GNOME Extensions: <https://extensions.gnome.org/>
* GNOME Extensions Development Guide: <https://gjs.guide/extensions/>
* GNOME Discourse: <https://discourse.gnome.org/>
* GNOME Release Information: <https://release.gnome.org/>
