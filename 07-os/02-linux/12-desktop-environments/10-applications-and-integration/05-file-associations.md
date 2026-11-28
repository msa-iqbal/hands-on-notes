# File Associations in Linux

File associations determine which applications are used to open particular file types, documents, and URLs in a Linux desktop environment.

For example, when you double-click a `.pdf` file in GNOME Files, the desktop environment identifies its MIME type and selects an application associated with that type.

File associations are closely related to default applications, MIME types, and Desktop Entry files. Understanding them helps you configure application behavior, troubleshoot incorrect file handling, and customize the GNOME desktop experience.

# 🗁 What Are File Associations?

A file association connects a file type with one or more applications capable of opening it.

Examples:

| File extension | Common MIME type | Typical application |
|---|---|---|
| `.pdf` | `application/pdf` | PDF viewer |
| `.txt` | `text/plain` | Text editor |
| `.html` | `text/html` | Web browser |
| `.jpg` | `image/jpeg` | Image viewer |
| `.png` | `image/png` | Image viewer |
| `.mp4` | `video/mp4` | Video player |
| `.mp3` | `audio/mpeg` | Audio player |
| `.zip` | `application/zip` | Archive manager |
| `.json` | `application/json` | Text editor or IDE |
| `.csv` | `text/csv` | Spreadsheet application |

A file association can identify several applications for the same MIME type.

One application is normally selected as the default, while other compatible applications remain available as alternatives.

# 🗁 How File Associations Work

Linux desktop environments commonly use MIME types to identify files and application associations to select handlers.

The general process is:

```mermaid
flowchart TD
    A[User Opens a File] --> B[Identify MIME Type]
    B --> C[Find Applications Supporting MIME Type]
    C --> D[Read Application Associations]
    D --> E{Default Application Available?}
    E -->|Yes| F[Launch Default Application]
    E -->|No| G[Select Alternative or Ask User]
    G --> H[Launch Selected Application]
    F --> I[File Opens]
    H --> I
```

For example, opening `report.pdf` involves identifying its MIME type as `application/pdf` and finding an application associated with that type.

# 🗁 File Extensions and MIME Types

A file extension is a suffix in a filename that commonly indicates its format.

Examples:

```text
report.pdf
photo.jpg
document.txt
video.mp4
```

A MIME type identifies the content format in a standardized way.

Examples:

```text
application/pdf
image/jpeg
text/plain
video/mp4
```

File extensions and MIME types are related, but they are not identical.

A filename ending in `.jpg` does not guarantee that its contents are a valid JPEG image.

Linux uses MIME identification mechanisms, including file extensions and file-content signatures, to determine the most appropriate type.

# 🗁 Identifying a File's MIME Type

The `file` command examines file contents and metadata.

```bash
file report.pdf
```

Example output:

```text
report.pdf: PDF document, version 1.7
```

Use `xdg-mime` to query the MIME type recognized by the desktop integration tools:

```bash
xdg-mime query filetype report.pdf
```

Example output:

```text
application/pdf
```

Check several files:

```bash
xdg-mime query filetype document.txt
xdg-mime query filetype photo.jpg
xdg-mime query filetype archive.zip
xdg-mime query filetype video.mp4
```

These commands help distinguish file-identification problems from application-association problems.

# 🗁 Understanding MIME Type Associations

MIME associations connect MIME types with application desktop entries.

For example:

```ini
[Default Applications]
application/pdf=org.gnome.Evince.desktop
text/plain=org.gnome.TextEditor.desktop
image/jpeg=org.gnome.Loupe.desktop
video/mp4=vlc.desktop
```

The value on the right is a desktop entry identifier, usually corresponding to a `.desktop` filename.

The actual identifiers depend on the applications installed on the system.

# 🗁 Understanding mimeapps.list

The `mimeapps.list` file stores application associations used by XDG-compatible desktop environments.

The primary user-level configuration file is:

```text
~/.config/mimeapps.list
```

It can contain several sections.

**Default Applications**

Defines preferred applications for MIME types and URL schemes.

```ini
[Default Applications]
application/pdf=org.gnome.Evince.desktop
text/plain=org.gnome.TextEditor.desktop
image/png=org.gnome.Loupe.desktop
```

**Added Associations**

Defines additional applications associated with MIME types.

```ini
[Added Associations]
application/pdf=org.gnome.Evince.desktop;org.kde.okular.desktop;
```

**Removed Associations**

Defines applications that should be excluded from associations.

```ini
[Removed Associations]
application/pdf=some-viewer.desktop;
```

The file follows the desktop MIME application association specification.

# 🗁 Locations of MIME Association Files

Linux uses user-level and system-level configuration files.

| Location | Purpose |
|---|---|
| `~/.config/mimeapps.list` | Primary user-specific associations |
| `~/.local/share/applications/mimeapps.list` | User-level application association configuration |
| `/etc/xdg/mimeapps.list` | Administrator-provided configuration |
| `/usr/local/share/applications/mimeapps.list` | Local system application associations |
| `/usr/share/applications/mimeapps.list` | Distribution-provided associations |

The effective configuration depends on the desktop environment, XDG lookup rules, and the available files.

User preferences generally take precedence over system defaults.

# 🗁 Inspecting the Current Default Application

Use `xdg-mime query default` to inspect the preferred application for a MIME type.

Check the PDF handler:

```bash
xdg-mime query default application/pdf
```

Check the plain-text handler:

```bash
xdg-mime query default text/plain
```

Check the JPEG handler:

```bash
xdg-mime query default image/jpeg
```

Check the HTML handler:

```bash
xdg-mime query default text/html
```

Inspect the default application for a URL scheme:

```bash
xdg-mime query default x-scheme-handler/https
```

The output is normally a desktop entry identifier.

If the command returns no association, a default application may not be explicitly configured for that MIME type.

# 🗁 Changing a File Association with xdg-mime

The `xdg-mime` utility can change the default application for a MIME type.

General syntax:

```bash
xdg-mime default APPLICATION.desktop MIME_TYPE
```

For example, set Evince as the PDF viewer:

```bash
xdg-mime default org.gnome.Evince.desktop application/pdf
```

Set GNOME Text Editor as the plain-text handler:

```bash
xdg-mime default org.gnome.TextEditor.desktop text/plain
```

Set Firefox as the HTML handler:

```bash
xdg-mime default firefox.desktop text/html
```

Verify the association:

```bash
xdg-mime query default application/pdf
```

The application must have a valid desktop entry available to the desktop environment.

# 🗁 Changing File Associations Through GNOME Files

GNOME Files provides a graphical method for managing file associations.

To change the default application:

1. Open Files.
2. Locate a file with the required format.
3. Right-click the file.
4. Select Properties.
5. Open the Open With tab.
6. Select an application from the available list.
7. Choose Set as Default when available.

For example, to change the default PDF viewer, select a PDF file and configure its Open With preference.

The association applies to the relevant file type rather than only the selected file.

# 🗁 Opening a File with a Different Application

Changing the default association is not always necessary.

You can open a file with another installed application for a single operation.

In GNOME Files:

1. Right-click the file.
2. Select Open With.
3. Choose another available application.

This does not necessarily change the default application.

You can also use the command line to launch an application directly:

```bash
evince report.pdf
```

Or open a file through the desktop environment:

```bash
xdg-open report.pdf
```

The first command launches a specific application, while the second uses the configured default handler.

# 🗁 Understanding Open With Alternatives

The Open With menu displays applications that can handle a particular file type.

For example, a PDF file might offer:

* Evince.
* Okular.
* Firefox.
* Chromium.

Applications appear in this menu when they declare support for the relevant MIME type or are otherwise recognized as suitable handlers.

The Open With list and the default application are different concepts.

An application can appear in the list without being the current default.

# 🗁 Associating Multiple Applications with a MIME Type

A MIME type can have multiple associated applications.

Example:

```ini
[Added Associations]
application/pdf=org.gnome.Evince.desktop;org.kde.okular.desktop;firefox.desktop;
```

This indicates that several applications can be associated with PDF files.

The preferred application is separately identified in the Default Applications section.

For example:

```ini
[Default Applications]
application/pdf=org.gnome.Evince.desktop
```

This makes Evince the preferred handler while retaining other applications as alternatives.

# 🗁 Understanding URL Scheme Associations

File associations also apply to URL schemes.

Examples include:

| Scheme | Purpose |
|---|---|
| `http` | Web addresses |
| `https` | Secure web addresses |
| `mailto` | Email composition |
| `ftp` | File transfer links where supported |
| `ssh` | SSH-related links where supported |

Inspect the default HTTPS handler:

```bash
xdg-mime query default x-scheme-handler/https
```

Inspect the email handler:

```bash
xdg-mime query default x-scheme-handler/mailto
```

Set Firefox as the HTTP handler:

```bash
xdg-mime default firefox.desktop x-scheme-handler/http
```

Set Firefox as the HTTPS handler:

```bash
xdg-mime default firefox.desktop x-scheme-handler/https
```

Set Thunderbird as the email handler:

```bash
xdg-mime default thunderbird.desktop x-scheme-handler/mailto
```

The selected application must support the corresponding scheme.

# 🗁 Understanding MIME Type Inheritance

MIME types can inherit from more general MIME types.

For example, many image formats inherit from:

```text
image/*
```

Similarly, many audio formats inherit from:

```text
audio/*
```

MIME inheritance helps applications advertise support for broader categories of content.

A desktop application may declare support for several specific MIME types:

```ini
MimeType=image/jpeg;image/png;image/webp;
```

It may also support broader inherited types through the MIME database.

The desktop environment uses MIME information to determine which applications are suitable for a particular file.

# 🗁 Understanding MIME Type Definitions

The shared-mime-info database provides information about recognized MIME types.

Common system location:

```text
/usr/share/mime/
```

User-specific MIME definitions:

```text
~/.local/share/mime/
```

The database includes information such as:

* MIME type definitions.
* Filename patterns.
* File-content signatures.
* MIME type inheritance.
* Application-related metadata.

List the system MIME database:

```bash
ls /usr/share/mime/
```

List available MIME type definitions:

```bash
find /usr/share/mime/packages -type f
```

Update the system database after changing system MIME definitions:

```bash
sudo update-mime-database /usr/share/mime
```

Update user-specific MIME definitions:

```bash
update-mime-database ~/.local/share/mime
```

Do not run these commands routinely when only changing an application association. MIME database updates are intended for changes to MIME type definitions.

# 🗁 Understanding Application MIME Declarations

Applications declare supported file types in their desktop entries.

Example:

```ini
[Desktop Entry]
Type=Application
Name=Example Image Viewer
Exec=example-image-viewer %F
Icon=image-x-generic
Terminal=false
MimeType=image/jpeg;image/png;image/webp;
```

The `MimeType` property tells the desktop environment which MIME types the application can handle.

After installing or modifying desktop entries, the desktop application database may need updating:

```bash
update-desktop-database ~/.local/share/applications
```

For system-wide desktop entries:

```bash
sudo update-desktop-database /usr/share/applications
```

These commands update application MIME information. They do not directly change the preferred default application.

# 🗁 Understanding File Association Priority

Several configuration sources can provide associations for the same MIME type.

For example:

* User-level configuration.
* Administrator-managed configuration.
* Distribution-provided defaults.
* Application-provided defaults.

The effective association is determined by the XDG MIME application configuration rules and the desktop environment's implementation.

When troubleshooting, inspect the user-level configuration first:

```bash
cat ~/.config/mimeapps.list
```

Then inspect system-level configuration files:

```bash
cat /etc/xdg/mimeapps.list 2>/dev/null
cat /usr/share/applications/mimeapps.list 2>/dev/null
```

A user-level preference may override the default supplied by Ubuntu.

# 🗁 Understanding Application Installation Methods

Applications installed through APT, Snap, and Flatpak may provide different desktop entry identifiers.

**APT**

Desktop entries are commonly installed under:

```text
/usr/share/applications/
```

**Snap**

Snap desktop entries are commonly exported under:

```text
/var/lib/snapd/desktop/applications/
```

**Flatpak**

System-wide exported entries:

```text
/var/lib/flatpak/exports/share/applications/
```

User-level exported entries:

```text
~/.local/share/flatpak/exports/share/applications/
```

Inspect installed applications:

```bash
apt list --installed 2>/dev/null
```

```bash
snap list
```

```bash
flatpak list --app
```

When setting an association, use the desktop entry identifier provided by the installed application.

Do not assume that an APT-installed application and its Flatpak equivalent use the same identifier.

# 🗁 Understanding File Associations in Development Workflows

File associations are particularly useful for software development.

Developers frequently work with files such as:

| Extension | Typical MIME type | Suitable application |
|---|---|---|
| `.js` | `text/javascript` | Code editor |
| `.ts` | `text/typescript` or another recognized type | Code editor |
| `.json` | `application/json` | Code editor |
| `.html` | `text/html` | Code editor or browser |
| `.css` | `text/css` | Code editor |
| `.md` | `text/markdown` or `text/plain` | Markdown editor |
| `.yaml` | `application/yaml` or another recognized type | Code editor |
| `.py` | `text/x-python` or another recognized type | Code editor |
| `.sh` | `application/x-shellscript` or another recognized type | Text editor or shell |

The exact MIME types can vary with the installed MIME database.

A developer may prefer:

* A code editor for source files.
* A browser for HTML previews.
* A terminal for shell scripts.
* A spreadsheet application for CSV files.
* A specialized editor for Markdown documents.

Configuring appropriate associations improves everyday development workflows.

# 🗁 Troubleshooting Incorrect File Associations

A file may open in an unexpected application.

Possible causes include:

* Incorrect default association.
* A user-level configuration overriding the system default.
* An application registering itself as a handler.
* A missing or outdated desktop entry.
* An incorrect MIME type.
* A stale desktop application database.
* Multiple applications claiming support for the same MIME type.

Start by checking the file's MIME type:

```bash
xdg-mime query filetype report.pdf
```

Check its current default:

```bash
xdg-mime query default application/pdf
```

Inspect the relevant configuration:

```bash
grep -n 'application/pdf' ~/.config/mimeapps.list
```

Check the desktop entry:

```bash
find /usr/share/applications \
  ~/.local/share/applications \
  -iname '*evince*.desktop' 2>/dev/null
```

Set the intended application:

```bash
xdg-mime default org.gnome.Evince.desktop application/pdf
```

Verify:

```bash
xdg-mime query default application/pdf
```

# 🗁 Troubleshooting a Missing Open With Application

An application may be installed but absent from the Open With menu.

Check whether its desktop entry exists:

```bash
find /usr/share/applications \
  ~/.local/share/applications \
  -iname '*application-name*.desktop' 2>/dev/null
```

Inspect the application's MIME declarations:

```bash
grep '^MimeType=' /usr/share/applications/example.desktop
```

Validate the desktop entry:

```bash
desktop-file-validate /usr/share/applications/example.desktop
```

Update the desktop database if the desktop entry was recently installed or modified:

```bash
update-desktop-database ~/.local/share/applications
```

Also verify that the desktop entry is not hidden through `NoDisplay=true` or an applicable user-level `Hidden=true` entry.

# 🗁 Troubleshooting a File That Opens in the Wrong Application

Use this diagnostic sequence:

```bash
FILE="example.pdf"

echo "Detected MIME type:"
xdg-mime query filetype "$FILE"

MIME_TYPE="$(xdg-mime query filetype "$FILE")"

echo "Current default application:"
xdg-mime query default "$MIME_TYPE"
```

Inspect the result.

If the MIME type is incorrect, investigate file identification and MIME database definitions.

If the MIME type is correct but the application is wrong, change the association:

```bash
xdg-mime default org.gnome.Evince.desktop application/pdf
```

Finally, test the file:

```bash
xdg-open example.pdf
```

This separates MIME identification problems from default application configuration problems.

# 🗁 Backing Up File Association Settings

Before making substantial changes, back up the user-level association file.

```bash
mkdir -p ~/Backups/desktop-settings

cp ~/.config/mimeapps.list \
  ~/Backups/desktop-settings/mimeapps.list.backup
```

If the configuration file does not exist, the copy command will report that the source is unavailable.

You can inspect the backup:

```bash
cat ~/Backups/desktop-settings/mimeapps.list.backup
```

To restore it:

```bash
cp ~/Backups/desktop-settings/mimeapps.list.backup \
  ~/.config/mimeapps.list
```

Log out and back in if the desktop environment does not immediately reflect the restored settings.

# 🗁 Resetting a Specific File Association

There is no universal `xdg-mime` command that safely removes every association for a MIME type across all desktop environments.

A targeted approach is preferable.

First inspect the current association:

```bash
xdg-mime query default application/pdf
```

Then explicitly select the intended application:

```bash
xdg-mime default org.gnome.Evince.desktop application/pdf
```

Verify the result:

```bash
xdg-mime query default application/pdf
```

For manual configuration changes, edit `~/.config/mimeapps.list` and modify only the relevant MIME type entry.

Back up the file before editing it.

# 🗁 Practical Lab: Configure PDF and Image Associations

**Objective:** Configure different applications for PDF and image files.

Install example applications:

```bash
sudo apt update
sudo apt install evince eog
```

Inspect available desktop entries:

```bash
ls /usr/share/applications/ | grep -iE 'evince|eog'
```

Inspect the current PDF association:

```bash
xdg-mime query default application/pdf
```

Set the PDF viewer:

```bash
xdg-mime default org.gnome.Evince.desktop application/pdf
```

Set the JPEG image viewer:

```bash
xdg-mime default org.gnome.eog.desktop image/jpeg
```

Set the PNG image viewer:

```bash
xdg-mime default org.gnome.eog.desktop image/png
```

Verify all three associations:

```bash
xdg-mime query default application/pdf
xdg-mime query default image/jpeg
xdg-mime query default image/png
```

Open sample files using GNOME Files or:

```bash
xdg-open example.pdf
xdg-open example.jpg
xdg-open example.png
```

If a desktop entry identifier differs, locate the actual installed identifier and use it instead.

# 🗁 Practical Lab: Configure Development File Associations

**Objective:** Configure and inspect file associations commonly used in software development.

Inspect the MIME types:

```bash
xdg-mime query filetype package.json
xdg-mime query filetype index.html
xdg-mime query filetype styles.css
xdg-mime query filetype app.js
xdg-mime query filetype README.md
```

Inspect their current default applications:

```bash
xdg-mime query default application/json
xdg-mime query default text/html
xdg-mime query default text/css
```

The MIME types reported by your system may differ from these examples.

If you use a graphical code editor, identify its desktop entry:

```bash
find /usr/share/applications \
  ~/.local/share/applications \
  -iname '*code*.desktop' 2>/dev/null
```

Use the correct desktop entry identifier to configure the desired associations.

For example, if the editor uses `code.desktop`:

```bash
xdg-mime default code.desktop application/json
```

Verify the association:

```bash
xdg-mime query default application/json
```

Open a JSON file:

```bash
xdg-open package.json
```

# 🗁 Best Practices

* Understand the difference between file extensions and MIME types.
* Inspect the detected MIME type before changing an association.
* Use `xdg-mime` for targeted default application changes.
* Use GNOME Files for straightforward graphical configuration.
* Keep custom user preferences in the appropriate user-level configuration.
* Back up `mimeapps.list` before manual modifications.
* Use valid desktop entry identifiers.
* Avoid editing package-managed desktop entries directly.
* Keep MIME type definitions separate from application associations.
* Verify changes by querying the association and opening a test file.
* Use the actual MIME types recognized by your installed system.
* Avoid resetting unrelated associations when troubleshooting one file type.

# 🗁 Knowledge Check

1. What is a file association?
2. How is a MIME type different from a file extension?
3. What is the purpose of `mimeapps.list`?
4. Where is the primary user-level MIME association file stored?
5. What is the difference between Default Applications and Added Associations?
6. Which command identifies a file's MIME type?
7. Which command queries the default application for a MIME type?
8. How can you set a PDF viewer using `xdg-mime`?
9. What is the purpose of the `MimeType` property in a desktop entry?
10. How do URL scheme associations work?
11. Why might an application be missing from the Open With menu?
12. What is the difference between changing a default application and selecting Open With?
13. Why should MIME type definitions not be confused with application associations?
14. How can user-level configuration override a system default?
15. Why should you back up `mimeapps.list` before manually editing it?

# 🗁 Key Takeaways

* File associations connect MIME types with applications.
* MIME types identify file formats independently of filename extensions.
* `mimeapps.list` stores default, additional, and removed application associations.
* `xdg-mime` can query and change default application handlers.
* GNOME Files provides graphical controls through the Open With interface.
* Applications declare supported MIME types through desktop entry files.
* URL schemes such as HTTP, HTTPS, and mailto also use application associations.
* User-level settings can override system-provided defaults.
* APT, Snap, and Flatpak applications may use different desktop entry identifiers.
* Correct troubleshooting begins by checking MIME identification and the current application association separately.

# 🗁 Further Reading

* XDG MIME Applications Specification: <https://specifications.freedesktop.org/mime-apps-spec/latest/>
* Shared MIME Info Specification: <https://specifications.freedesktop.org/shared-mime-info-spec/latest/>
* Desktop Entry Specification: <https://specifications.freedesktop.org/desktop-entry-spec/latest/>
* XDG Base Directory Specification: <https://specifications.freedesktop.org/basedir-spec/latest/>
* XDG Utilities: <https://www.freedesktop.org/wiki/Software/xdg-utils/>
* GNOME Documentation: <https://help.gnome.org/>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
