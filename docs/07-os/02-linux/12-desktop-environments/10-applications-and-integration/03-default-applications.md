# Default Applications in Linux

Default applications are programs automatically selected by the desktop environment to open particular file types, document formats, URLs, and other supported resources.

For example, when you double-click a PDF file in GNOME Files, Ubuntu normally opens it using the configured default document viewer. When you click an HTTP or HTTPS link, the system launches the default web browser.

Linux desktop environments use MIME types, desktop application metadata, and configuration databases to determine which application should handle a particular resource.

This document explains how default applications work, how to configure them in Ubuntu and GNOME, how to manage associations from the command line, and how to troubleshoot application-selection problems.

# 🗁 Understanding Default Applications

A default application is the preferred program associated with a particular type of content or action.

Examples include:

| Resource | Typical default application |
|---|---|
| PDF document | Document viewer |
| Plain-text file | Text editor |
| JPEG image | Image viewer |
| PNG image | Image viewer |
| MP4 video | Video player |
| MP3 audio | Music player |
| HTML document | Web browser |
| HTTP URL | Web browser |
| Mail link | Email application |
| Directory | File manager |

The actual application depends on installed software, desktop configuration, and user preferences.

Default applications help desktop environments provide consistent behavior across file managers, browsers, email clients, and other programs.

# 🗁 How Linux Selects Default Applications

Linux desktop environments commonly use several related technologies to select applications.

The main components are:

* MIME types: Identify the type of content.
* Desktop Entry files: Describe installed graphical applications.
* MIME associations: Map content types to applications.
* XDG configuration: Defines user-level and system-level application preferences.
* Desktop environment settings: Provide graphical controls for default applications.

The selection process can be summarized as follows:

```mermaid
flowchart TD
    A[User Opens a File or URL] --> B[Determine Content Type or Scheme]
    B --> C[Read Application Associations]
    C --> D{Default Application Configured?}
    D -->|Yes| E[Select Preferred Application]
    D -->|No| F[Use Available Fallback or Ask User]
    E --> G[Launch Application]
    F --> G
```

The exact selection behavior depends on the desktop environment and application-launching mechanism.

# 🗁 Understanding MIME Types

MIME stands for Multipurpose Internet Mail Extensions.

On Linux desktops, MIME types identify the format of files and help determine which applications can open them.

Examples include:

| MIME type | Description |
|---|---|
| `text/plain` | Plain-text document |
| `text/html` | HTML document |
| `application/pdf` | PDF document |
| `image/jpeg` | JPEG image |
| `image/png` | PNG image |
| `application/json` | JSON document |
| `application/zip` | ZIP archive |
| `video/mp4` | MP4 video |
| `audio/mpeg` | MPEG audio |
| `application/octet-stream` | Generic binary data |

A file extension is not the same as a MIME type.

For example, a file named `report.pdf` is commonly identified as `application/pdf`, but the filename alone does not guarantee that its contents are actually a valid PDF document.

# 🗁 Identifying a File's MIME Type

Ubuntu provides several ways to inspect MIME types.

**Using the file command**

```bash
file report.pdf
```

This identifies the file format using its contents and metadata.

**Using xdg-mime**

```bash
xdg-mime query filetype report.pdf
```

Example output:

```text
application/pdf
```

**Inspect an image:**

```bash
xdg-mime query filetype photo.jpg
```

**Inspect a JSON document:**

```bash
xdg-mime query filetype package.json
```

**Inspect an HTML document:**

```bash
xdg-mime query filetype index.html
```

The detected MIME type is used by desktop applications to locate suitable handlers.

# 🗁 Understanding Desktop Entry Files

Linux desktop applications commonly provide `.desktop` files that describe how they should appear and launch.

These files contain application metadata such as:

* Application name.
* Executable command.
* Icon.
* Application categories.
* MIME types handled.
* Whether the application should appear in menus.
* Startup behavior.

Example desktop entry:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Example Text Editor
Comment=Open text documents
Exec=example-editor %F
Icon=accessories-text-editor
Terminal=false
Categories=Utility;TextEditor;
MimeType=text/plain;
```

Important fields:

| Field | Purpose |
|---|---|
| `Type` | Entry type |
| `Name` | Display name |
| `Comment` | Description |
| `Exec` | Command used to launch the application |
| `Icon` | Application icon |
| `Terminal` | Whether to launch inside a terminal |
| `Categories` | Application menu categories |
| `MimeType` | Supported MIME types |

The `%F` field code represents multiple local file arguments.

Other desktop-entry field codes include:

| Field code | Meaning |
|---|---|
| `%f` | One local file |
| `%F` | Multiple local files |
| `%u` | One URL |
| `%U` | Multiple URLs |

The application must correctly support the arguments passed to it.

# 🗁 Where Desktop Entry Files Are Stored

Desktop applications can install their `.desktop` files in system-wide or user-specific locations.

**System-wide applications:**

```text
/usr/share/applications/
```

**User-specific applications:**

```text
~/.local/share/applications/
```

**Flatpak applications:**

Common exported application entries include:

```text
/var/lib/flatpak/exports/share/applications/
```

User-installed Flatpak applications commonly expose entries through:

```text
~/.local/share/flatpak/exports/share/applications/
```

Inspect available desktop entries:

```bash
ls /usr/share/applications/
```

Inspect user-specific entries:

```bash
ls ~/.local/share/applications/
```

Search for a particular application:

```bash
find /usr/share/applications ~/.local/share/applications \
  -iname '*firefox*.desktop' 2>/dev/null
```

# 🗁 Understanding MIME Association Files

Linux desktop environments use configuration files to associate MIME types with applications.

Important files include:

| File | Purpose |
|---|---|
| `~/.config/mimeapps.list` | User-specific application associations |
| `~/.local/share/applications/mimeapps.list` | Legacy or alternative user-level association location |
| `/etc/xdg/mimeapps.list` | System-level configuration |
| `/usr/share/applications/mimeapps.list` | Distribution-provided associations |

The standard XDG configuration mechanism allows user preferences to take precedence over system defaults.

The exact files consulted can vary with the desktop environment and implementation.

# 🗁 Understanding mimeapps.list

The `mimeapps.list` file stores application associations using desktop-entry identifiers.

A simplified example:

```ini
[Default Applications]
application/pdf=org.gnome.Evince.desktop
text/plain=org.gnome.TextEditor.desktop
image/jpeg=org.gnome.Loupe.desktop
text/html=firefox.desktop
```

The file can also contain additional application associations:

```ini
[Added Associations]
application/pdf=org.gnome.Evince.desktop;org.kde.okular.desktop;
```

A default association identifies the preferred application, while additional associations identify other applications that can be offered as alternatives.

An application identifier usually corresponds to a `.desktop` filename.

# 🗁 Viewing Default Applications Graphically

GNOME provides graphical settings for configuring common default applications.

To access them:

1. Open Settings.
2. Navigate to Default Applications.
3. Review the available categories.
4. Select the preferred application for each category.

Common categories include:

* Web.
* Mail.
* Calendar.
* Music.
* Video.
* Photos.

The exact categories and labels depend on the GNOME and Ubuntu versions.

For individual files, GNOME Files provides additional application-selection controls through the Properties dialog.

# 🗁 Changing the Default Application Through GNOME Files

You can configure the preferred application for a particular file type using GNOME Files.

1. Open Files.
2. Locate a file of the required type.
3. Right-click the file.
4. Select Properties.
5. Open the Open With tab.
6. Select the preferred application.
7. Choose Set as Default when available.

For example, to change the default PDF viewer:

1. Locate a PDF file.
2. Open its Properties.
3. Select Open With.
4. Choose another installed PDF application.
5. Set it as the default.

This changes the association for the relevant content type rather than only opening the selected file once.

# 🗁 Using the xdg-mime Command

`xdg-mime` is a command-line utility from the XDG desktop integration tools.

It can inspect and modify MIME associations.

Check whether it is installed:

```bash
command -v xdg-mime
```

Install the relevant package if necessary:

```bash
sudo apt install xdg-utils
```

Inspect the default application for PDF documents:

```bash
xdg-mime query default application/pdf
```

Inspect the default application for plain text:

```bash
xdg-mime query default text/plain
```

Set a default application:

```bash
xdg-mime default org.gnome.Evince.desktop application/pdf
```

Set a text editor as the default handler:

```bash
xdg-mime default org.gnome.TextEditor.desktop text/plain
```

The desktop entry identifier must exist and be discoverable by the desktop environment.

# 🗁 Changing the Default PDF Viewer

Ubuntu may use Evince, Document Viewer, or another PDF application depending on the release and installed software.

Install a PDF viewer:

```bash
sudo apt install evince
```

Find its desktop entry:

```bash
ls /usr/share/applications/ | grep -i evince
```

Inspect the current PDF handler:

```bash
xdg-mime query default application/pdf
```

Set Evince as the default:

```bash
xdg-mime default org.gnome.Evince.desktop application/pdf
```

Verify the association:

```bash
xdg-mime query default application/pdf
```

If the desktop entry identifier differs on your system, use the actual installed `.desktop` filename.

# 🗁 Changing the Default Web Browser

The default browser handles HTTP and HTTPS links when applications request that the desktop open a web address.

Install Firefox if necessary:

```bash
sudo apt install firefox
```

Inspect the default HTML handler:

```bash
xdg-mime query default text/html
```

Set a browser for HTML documents:

```bash
xdg-mime default firefox.desktop text/html
```

Inspect URL scheme handlers:

```bash
xdg-mime query default x-scheme-handler/http
xdg-mime query default x-scheme-handler/https
```

Set the browser for HTTP and HTTPS:

```bash
xdg-mime default firefox.desktop x-scheme-handler/http
xdg-mime default firefox.desktop x-scheme-handler/https
```

The correct desktop entry identifier depends on the installation method and package source.

For example, a browser installed through Flatpak may use a different identifier from its APT-installed version.

# 🗁 Changing the Default Text Editor

Ubuntu may provide GNOME Text Editor, Gedit, or another editor depending on the installed desktop configuration.

Inspect the current handler:

```bash
xdg-mime query default text/plain
```

Install a graphical text editor:

```bash
sudo apt install gedit
```

Inspect available desktop entries:

```bash
ls /usr/share/applications/ | grep -i gedit
```

Set Gedit as the default:

```bash
xdg-mime default org.gnome.gedit.desktop text/plain
```

Verify:

```bash
xdg-mime query default text/plain
```

Use the actual desktop entry identifier available on the system.

# 🗁 Changing Default Applications for Images

Image files use different MIME types depending on their format.

Examples:

```text
image/jpeg
image/png
image/gif
image/webp
image/svg+xml
```

Inspect the current JPEG handler:

```bash
xdg-mime query default image/jpeg
```

Inspect the PNG handler:

```bash
xdg-mime query default image/png
```

Install an image viewer:

```bash
sudo apt install eog
```

Set it as the default JPEG handler:

```bash
xdg-mime default org.gnome.eog.desktop image/jpeg
```

Set it as the default PNG handler:

```bash
xdg-mime default org.gnome.eog.desktop image/png
```

Use the actual desktop entry identifier if the installed image viewer differs.

# 🗁 Changing Default Video and Audio Applications

Media files use MIME types that identify their formats.

Examples:

| Format | MIME type |
|---|---|
| MP4 | `video/mp4` |
| WebM | `video/webm` |
| Matroska | `video/x-matroska` |
| MP3 | `audio/mpeg` |
| WAV | `audio/wav` |
| FLAC | `audio/flac` |

Install VLC:

```bash
sudo apt install vlc
```

Inspect the current MP4 handler:

```bash
xdg-mime query default video/mp4
```

Set VLC as the MP4 handler:

```bash
xdg-mime default vlc.desktop video/mp4
```

Set VLC as the MP3 handler:

```bash
xdg-mime default vlc.desktop audio/mpeg
```

Verify the associations:

```bash
xdg-mime query default video/mp4
xdg-mime query default audio/mpeg
```

The desktop entry identifier can differ between package formats.

# 🗁 Setting Default Applications for URL Schemes

Default applications are not limited to files.

Linux desktops also associate applications with URL schemes.

Common examples include:

| Scheme | Purpose |
|---|---|
| `http` | Web browsing |
| `https` | Secure web browsing |
| `mailto` | Email composition |
| `ftp` | File transfer where supported |
| `ssh` | SSH-related links when supported |

Inspect the HTTP handler:

```bash
xdg-mime query default x-scheme-handler/http
```

Inspect the HTTPS handler:

```bash
xdg-mime query default x-scheme-handler/https
```

Inspect the email handler:

```bash
xdg-mime query default x-scheme-handler/mailto
```

Set an email application:

```bash
xdg-mime default thunderbird.desktop x-scheme-handler/mailto
```

The application must provide a suitable desktop entry and support the requested URL scheme.

# 🗁 Using gio to Open Files and URLs

`gio` is a command-line utility that interacts with the GIO library and desktop integration services.

Open a file using its associated application:

```bash
gio open report.pdf
```

Open a URL:

```bash
gio open https://www.gnome.org/
```

Open a directory:

```bash
gio open ~/Documents
```

Inspect available GIO commands:

```bash
gio help
```

`gio open` asks the desktop environment to open the resource using its configured handler.

It does not independently define the default application.

# 🗁 Using xdg-open

`xdg-open` opens a file or URL using the preferred application in the current desktop environment.

Open a PDF:

```bash
xdg-open report.pdf
```

Open an image:

```bash
xdg-open photo.jpg
```

Open a directory:

```bash
xdg-open ~/Documents
```

Open a website:

```bash
xdg-open https://ubuntu.com/
```

This command is useful in shell scripts and development tools that need to open resources through the user's desktop configuration.

# 🗁 Understanding XDG MIME Tools

Several command-line utilities work together to manage desktop application associations.

| Command | Responsibility |
|---|---|
| `xdg-mime` | Query and configure MIME associations |
| `xdg-open` | Open a resource using its preferred handler |
| `xdg-settings` | Query or modify selected desktop environment settings |
| `gio open` | Open resources through GIO |
| `file` | Identify file formats |
| `update-mime-database` | Update MIME type information from shared-mime-info data |

Inspect the available `xdg-settings` commands:

```bash
xdg-settings --help
```

Query the default web browser when supported:

```bash
xdg-settings get default-web-browser
```

Set the default web browser when supported:

```bash
xdg-settings set default-web-browser firefox.desktop
```

Support for individual settings depends on the desktop environment and installed tools.

# 🗁 Understanding MIME Type Definitions

Linux systems commonly use the shared-mime-info database to identify file formats.

MIME type definitions are provided through XML files.

Common locations include:

```text
/usr/share/mime/
```

User-specific MIME definitions can be stored under:

```text
~/.local/share/mime/
```

The database contains information about:

* MIME type names.
* File extensions.
* File content patterns.
* MIME type inheritance.
* Application-related metadata.

List installed MIME information:

```bash
ls /usr/share/mime/
```

Update the shared MIME database after installing or modifying MIME definitions:

```bash
sudo update-mime-database /usr/share/mime
```

For user-specific definitions:

```bash
update-mime-database ~/.local/share/mime
```

Only update the database when the relevant MIME definitions have changed.

# 🗁 Understanding Application Fallbacks

Sometimes a file type has no explicitly configured default application.

The desktop environment may then:

1. Find applications that declare support for the MIME type.
2. Display an application-selection dialog.
3. Use an available fallback.
4. Report that no suitable application is installed.

The available choices depend on installed desktop entries and MIME association configuration.

An application appearing in an Open With menu does not necessarily mean it is the current default.

# 🗁 Understanding APT, Snap, and Flatpak Applications

Ubuntu supports several application distribution methods.

Each can provide desktop entries and MIME associations.

**APT applications**

Typically install desktop entries under:

```text
/usr/share/applications/
```

**Snap applications**

Expose application launchers through Snap integration mechanisms.

Inspect installed Snap applications:

```bash
snap list
```

**Flatpak applications**

Expose desktop entries through Flatpak export directories.

Inspect installed Flatpak applications:

```bash
flatpak list --app
```

List exported Flatpak desktop entries:

```bash
ls ~/.local/share/flatpak/exports/share/applications/ 2>/dev/null
```

System-wide Flatpak entries may be located under:

```bash
ls /var/lib/flatpak/exports/share/applications/ 2>/dev/null
```

The desktop entry identifier may include an application ID such as:

```text
org.mozilla.firefox.desktop
```

When changing an association, use the identifier actually exported by the installed application.

# 🗁 Troubleshooting Default Application Problems

Default application problems can occur when:

* An application is removed.
* A desktop entry is missing.
* MIME associations are incorrect.
* Multiple applications compete for the same file type.
* A Flatpak or Snap application is not correctly exported.
* User-level configuration overrides system defaults.
* The desktop environment does not recognize a recently installed application.

Use the following diagnostic steps.

**Inspect the detected MIME type:**

```bash
xdg-mime query filetype example.pdf
```

**Inspect the current default handler:**

```bash
xdg-mime query default application/pdf
```

**Check whether the desktop entry exists:**

```bash
find /usr/share/applications ~/.local/share/applications \
  -name 'org.gnome.Evince.desktop' 2>/dev/null
```

**Inspect MIME associations:**

```bash
cat ~/.config/mimeapps.list
```

**Inspect installed PDF applications:**

```bash
apt list --installed 2>/dev/null | grep -iE 'evince|okular|atril'
```

**Test opening a file:**

```bash
xdg-open example.pdf
```

These checks help identify whether the issue is related to file identification, application installation, or association configuration.

# 🗁 Removing an Incorrect Default Association

If an incorrect application is selected, you can replace it with the correct application.

Inspect the current association:

```bash
xdg-mime query default application/pdf
```

Set the preferred application:

```bash
xdg-mime default org.gnome.Evince.desktop application/pdf
```

Verify the result:

```bash
xdg-mime query default application/pdf
```

You can also modify the user-level `mimeapps.list` file.

However, avoid deleting the entire file to fix one incorrect association because it may contain unrelated application preferences.

# 🗁 Resetting Default Application Settings

GNOME and other desktop environments store default application preferences using desktop integration configuration files.

There is no universal reset command that safely restores every default application across all Linux desktop environments.

A safer approach is to:

1. Identify the affected MIME type.
2. Inspect its current association.
3. Determine the desired application.
4. Restore the intended association.
5. Verify that the application launches correctly.

For example:

```bash
xdg-mime query default text/plain
```

Restore GNOME Text Editor if its desktop entry exists:

```bash
xdg-mime default org.gnome.TextEditor.desktop text/plain
```

Verify:

```bash
xdg-mime query default text/plain
```

Back up user MIME associations before manually editing them:

```bash
cp ~/.config/mimeapps.list \
  ~/.config/mimeapps.list.backup
```

If the file does not exist, the copy command will report that it cannot find the source.

# 🗁 Practical Lab: Configure Default Applications

**Objective:** Configure several default applications using GNOME settings and command-line tools.

Inspect current associations:

```bash
xdg-mime query default application/pdf
xdg-mime query default text/plain
xdg-mime query default image/jpeg
xdg-mime query default video/mp4
```

Install example applications:

```bash
sudo apt update
sudo apt install evince gedit eog vlc
```

Configure handlers using the desktop entries available on your system:

```bash
xdg-mime default org.gnome.Evince.desktop application/pdf
xdg-mime default org.gnome.gedit.desktop text/plain
xdg-mime default org.gnome.eog.desktop image/jpeg
xdg-mime default vlc.desktop video/mp4
```

Verify the associations:

```bash
xdg-mime query default application/pdf
xdg-mime query default text/plain
xdg-mime query default image/jpeg
xdg-mime query default video/mp4
```

Open sample files using:

```bash
xdg-open example.pdf
```

```bash
xdg-open example.txt
```

```bash
xdg-open example.jpg
```

Record the configured application for each file type.

If an example desktop entry does not exist, locate the actual identifier before setting the association.

# 🗁 Practical Lab: Inspect Desktop Entry Metadata

**Objective:** Understand how desktop application entries declare MIME support.

Find installed desktop entries:

```bash
ls /usr/share/applications/
```

Inspect the PDF viewer entry:

```bash
grep -E '^(Name|Exec|Icon|MimeType)=' \
  /usr/share/applications/org.gnome.Evince.desktop
```

Find applications declaring PDF support:

```bash
grep -l 'application/pdf' \
  /usr/share/applications/*.desktop 2>/dev/null
```

Compare the entries and identify:

1. Application name.
2. Executable command.
3. Icon identifier.
4. Supported MIME types.
5. Desktop entry filename.

This exercise demonstrates how desktop environments discover available file handlers.

# 🗁 Practical Lab: Create a Custom File Association

**Objective:** Understand how a custom desktop entry can become an application handler.

Create a test application launcher:

```bash
mkdir -p ~/.local/share/applications
```

Create a desktop entry:

```bash
cat > ~/.local/share/applications/custom-text-handler.desktop <<'EOF'
[Desktop Entry]
Version=1.0
Type=Application
Name=Custom Text Handler
Comment=Open text files with a terminal editor
Exec=gnome-terminal -- bash -lc 'nano "$1"; exec bash' -- %f
Icon=utilities-terminal
Terminal=false
Categories=Utility;TextEditor;
MimeType=text/plain;
EOF
```

Update the user MIME database if required by custom MIME definitions:

```bash
update-mime-database ~/.local/share/mime
```

Set the custom handler:

```bash
xdg-mime default custom-text-handler.desktop text/plain
```

Verify the association:

```bash
xdg-mime query default text/plain
```

This example is intended for a local learning environment. A production desktop entry should be designed and tested carefully for correct argument handling and application behavior.

# 🗁 Best Practices

* Use MIME types rather than relying only on file extensions.
* Inspect the actual desktop entry identifier before changing associations.
* Configure common defaults through GNOME Settings when possible.
* Use `xdg-mime` for targeted command-line changes.
* Back up MIME association files before editing them manually.
* Avoid deleting the entire `mimeapps.list` file to fix one application.
* Verify the selected application after changing an association.
* Consider APT, Snap, and Flatpak application identifiers separately.
* Keep system-wide defaults and user-specific preferences organized.
* Use `xdg-open` when scripts should respect desktop application preferences.

# 🗁 Knowledge Check

1. What is a default application?
2. What is a MIME type?
3. What is the difference between a file extension and a MIME type?
4. What is the purpose of a `.desktop` file?
5. Where are system-wide desktop entries commonly stored?
6. What does the `Exec` field define?
7. What is the purpose of `mimeapps.list`?
8. How can you inspect the default PDF viewer?
9. Which command changes a MIME association?
10. What is the difference between `xdg-open` and `xdg-mime`?
11. How are URL schemes associated with applications?
12. Why can Flatpak and Snap applications have different desktop entry identifiers?
13. How can you identify the MIME type of a file?
14. Why should you avoid deleting the entire MIME association file when fixing one problem?

# 🗁 Key Takeaways

* Default applications determine which programs open particular files and URLs.
* MIME types identify content formats and connect them to application handlers.
* Desktop Entry files describe installed graphical applications.
* `mimeapps.list` stores application associations and preferences.
* GNOME Settings provides graphical controls for common default applications.
* `xdg-mime` can inspect and configure MIME associations.
* `xdg-open` and `gio open` launch resources through desktop integration.
* APT, Snap, and Flatpak applications can expose different desktop entry identifiers.
* Targeted configuration changes are safer than resetting all application associations.

# 🗁 Further Reading

* XDG MIME Applications Specification: <https://specifications.freedesktop.org/mime-apps-spec/latest/>
* Desktop Entry Specification: <https://specifications.freedesktop.org/desktop-entry-spec/latest/>
* Shared MIME Info Specification: <https://specifications.freedesktop.org/shared-mime-info-spec/latest/>
* XDG Utilities: <https://www.freedesktop.org/wiki/Software/xdg-utils/>
* GNOME Documentation: <https://help.gnome.org/>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
* `xdg-mime` Manual: <https://man.archlinux.org/man/xdg-mime.1>
* `xdg-open` Manual: <https://man.archlinux.org/man/xdg-open.1>
