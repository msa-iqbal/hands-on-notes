# Obsidian

Obsidian is a Markdown-based note-taking and knowledge management application designed to help users create, connect, organize, and retrieve information.

It stores notes as local Markdown files inside a directory called a **vault**. Because notes are ordinary files, they can be accessed using other text editors, managed with Git, and backed up using standard filesystem tools.

Obsidian is particularly useful for developers who maintain technical documentation, programming references, learning notes, project records, and personal knowledge bases.

This guide covers installation, vault organization, configuration, themes, plugins, productivity workflows, performance optimization, backup strategies, and developer-focused customization.

# 🗁 What Is Obsidian?

Obsidian is a local-first knowledge management application built around plain-text Markdown files.

Its main capabilities include:

* Markdown-based note editing.
* Internal links between notes.
* Backlinks showing incoming references.
* Interactive graph visualization.
* Tags and structured properties.
* Templates for reusable note structures.
* Search across the vault.
* Daily notes and periodic notes.
* Community plugins and themes.
* Multiple workspaces and editing layouts.
* Optional synchronization and publishing services.

Obsidian provides optional paid services, including Obsidian Sync and Obsidian Publish. Community plugins and themes are maintained independently and may vary in quality, compatibility, and availability.

**Official resources:**

* Website: <https://obsidian.md/>
* Documentation: <https://help.obsidian.md/>
* Download: <https://obsidian.md/download>
* Community plugins: <https://obsidian.md/plugins>

# 🗁 Why Developers Use Obsidian

Developers regularly work with information from different sources, including documentation, tutorials, source code, APIs, debugging sessions, and project discussions.

Obsidian helps consolidate this information into a connected knowledge base.

| Use case | Example |
|---|---|
| Programming notes | JavaScript, Python, PHP, and TypeScript |
| Linux documentation | Commands, permissions, networking, and services |
| Database references | SQL queries, indexes, and optimization |
| DevOps notes | Docker, Kubernetes, CI/CD, and Nginx |
| API documentation | Endpoints, authentication, and request examples |
| Troubleshooting | Error messages and verified solutions |
| Architecture records | System design and technical decisions |
| Learning notes | Concepts, tutorials, and study summaries |
| Project management | Tasks, milestones, and implementation logs |

# 🗁 Understanding Obsidian Vaults

A vault is the main directory where Obsidian stores and manages notes.

Each vault is an ordinary directory on your filesystem. It contains Markdown files, attachments, and Obsidian configuration data.

Example:

```text
Developer-Knowledge-Base/
├── .obsidian/
│   ├── app.json
│   ├── appearance.json
│   ├── core-plugins.json
│   └── community-plugins.json
├── 00-Inbox/
├── 01-Projects/
├── 02-Areas/
├── 03-Resources/
├── 04-Archive/
├── Attachments/
├── Templates/
└── README.md
```

The `.obsidian/` directory stores vault-specific settings and plugin configuration. Avoid editing its files manually unless you understand their purpose.

# 🗁 Install and Update Obsidian

Download Obsidian from the official website:

<https://obsidian.md/download>

Choose the installer appropriate for your operating system.

**Installation steps:**

1. Download the application.
2. Install it using your operating system's installation method.
3. Launch Obsidian.
4. Create a new vault or open an existing vault.
5. Configure your preferred settings.

**Check the installed version:**

```text
Settings → About
```

Review the application version and check for available updates.

Keep Obsidian updated to receive bug fixes, security improvements, and new features.

For Linux, use an installation method supported by the official download page or your preferred package distribution method.

# 🗁 Creating Your First Vault

To create a vault:

1. Open Obsidian.
2. Select the option to create a new vault.
3. Enter a vault name.
4. Select a local directory.
5. Create the vault.

Recommended vault name:

```text
Developer-Knowledge-Base
```

Linux example:

```bash
mkdir -p ~/Documents/Developer-Knowledge-Base
```

You can select this directory when creating the vault.

# 🗁 Recommended Vault Organization

Before installing plugins, establish a clean and predictable folder structure.

The following organization follows the PARA methodology: Projects, Areas, Resources, and Archives.

# 🗁 Recommended Structure

```text
Developer-Knowledge-Base/
├── .obsidian/
├── 00-Inbox/
├── 01-Projects/
├── 02-Areas/
├── 03-Resources/
├── 04-Archive/
├── Attachments/
├── Templates/
└── README.md
```

# 🗁 Folder Purpose

| Folder | Purpose |
|---|---|
| `00-Inbox/` | Quick notes and temporary captures |
| `01-Projects/` | Active work with specific goals and deadlines |
| `02-Areas/` | Ongoing responsibilities and long-term activities |
| `03-Resources/` | Reference materials and reusable knowledge |
| `04-Archive/` | Completed or inactive notes |
| `Attachments/` | Images, PDFs, and other supporting files |
| `Templates/` | Reusable note templates |

# 🗁 Understanding PARA

PARA is a knowledge organization methodology based on four categories.

| Category | Meaning | Example |
|---|---|---|
| Projects | Activities with a defined outcome | Build an inventory management system |
| Areas | Ongoing responsibilities | Software development, IT administration |
| Resources | Useful reference information | Docker, PostgreSQL, Linux |
| Archives | Inactive or completed information | Completed projects and old documentation |

**Example organization:**

```text
01-Projects/
└── Inventory-System/
    ├── Overview.md
    ├── Requirements.md
    ├── Architecture.md
    └── Development-Log.md

02-Areas/
├── Software-Development/
└── IT-Infrastructure/

03-Resources/
├── Programming/
├── Databases/
├── DevOps/
├── Linux/
└── Tools/

04-Archive/
└── Completed-Projects/
```

The PARA methodology is a starting point, not a strict requirement. Customize the structure according to your workflow.

# 🗁 Core Settings

Open Obsidian settings:

```text
Settings → Options
```

The exact navigation labels may vary slightly between application versions.

Configure the following settings before building a large knowledge base.

# 🗁 Files and Links

Navigate to:

```text
Settings → Files and Links
```

**Default location for new notes**

Select:

```text
In the folder specified below
```

Recommended folder:

```text
00-Inbox
```

New notes created without an explicit folder destination will be placed in the Inbox.

**Default location for new attachments**

Select:

```text
In the folder specified below
```

Recommended folder:

```text
Attachments
```

This keeps images, PDFs, and other files separate from the main note directories.

**Automatically update internal links**

Enable:

* [x] Automatically update internal links

This helps Obsidian update references when notes are renamed or moved through the application.

**Other useful settings**

| Setting | Recommendation |
|---|---|
| New link format | Choose a consistent wikilink or Markdown format |
| Use Wikilinks | Enable if using Obsidian-specific linking |
| Default location for new notes | `00-Inbox` |
| Default location for new attachments | `Attachments` |
| Automatically update internal links | Enabled |

# 🗁 Editor Settings

Navigate to:

```text
Settings → Editor
```

Recommended options:

* [x] Readable line length
* [x] Fold headings
* [x] Fold indents
* [x] Properties in document

These settings improve readability and make large technical notes easier to navigate.

**Readable line length**

Limits the width of the editor content to improve reading comfort.

**Fold headings**

Allows sections under headings to be collapsed.

**Fold indents**

Allows indented content to be collapsed where supported.

**Properties in document**

Displays note properties in the editor.

# 🗁 Appearance Settings

Navigate to:

```text
Settings → Appearance
```

Configure the interface according to your display and reading preferences.

# 🗁 Interface Font

Recommended:

```text
Inter
```

Alternative:

```text
System Default
```

Inter is a modern sans-serif typeface with good readability for technical documentation.

If the selected font is unavailable on your operating system, Obsidian may use a fallback font.

# 🗁 Base Font Size

Recommended:

```text
15–16 px
```

Adjust the size according to screen resolution and personal preference.

# 🗁 Recommended Themes

Obsidian supports community themes in addition to its default theme.

The following are theme recommendations with subjective preference ratings.

| Theme | Preference | Description |
|---|---:|---|
| [Minimal](https://github.com/kepano/obsidian-minimal) | 3/5 | Clean and minimal interface |
| [Things](https://github.com/colineckert/obsidian-things) | 4/5 | Refined interface inspired by Things |
| [AnuPpuccin](https://github.com/anubisnekhet/AnuPpuccin) | 4/5 | Highly customizable, including purple styles |
| [Vesper](https://github.com/omarrashad/obsidian-vesper) | 5/5 | Dark black-and-white appearance |
| [Obsidianite](https://github.com/bennyxguo/Obsidian-Obsidianite) | 5/5 | Stylish visual customization |
| [Border](https://github.com/akifyss/obsidian-border) | 5/5 | Highly customized interface |
| Default | 5/5 | Native appearance and straightforward styling |

Theme ratings represent personal preference, not performance benchmarks.

**Recommendation:** Avoid overly complex themes if performance and simplicity are priorities.

# 🗁 Installing a Theme

1. Open Settings.
2. Navigate to Appearance.
3. Find the Themes section.
4. Select Manage.
5. Search for the theme.
6. Install and activate it.

You can change or remove themes without modifying your Markdown notes.

# 🗁 Core Plugins

Core plugins are built into Obsidian and provide additional functionality.

Navigate to:

```text
Settings → Core Plugins
```

Recommended plugins:

| Plugin | Recommendation | Purpose |
|---|---|---|
| Backlinks | Enabled | Display incoming links |
| Bookmarks | Enabled | Save frequently accessed notes |
| Bases | Optional | Work with structured note collections |
| Canvas | Optional | Visual organization of ideas |
| Command Palette | Enabled | Access commands quickly |
| Daily Notes | Optional | Create date-based notes |
| Files | Enabled | Manage vault files |
| File Recovery | Enabled | Recover certain previous file versions |
| Graph View | Optional | Visualize note relationships |
| Note Composer | Optional | Merge or split notes |
| Outgoing Links | Enabled | Display outgoing note references |
| Outline | Enabled | Navigate headings |
| Page Preview | Enabled | Preview linked notes |
| Quick Switcher | Enabled | Quickly open notes |
| Sync | Optional | Obsidian Sync functionality, where available |
| Search | Enabled | Search vault content |
| Templates | Enabled | Insert reusable note templates |
| Word Count | Optional | Display word and character counts |
| Web Viewer | Optional | View supported web content |
| Workspaces | Optional | Save and restore workspace layouts |

Plugin names and availability may change between Obsidian versions. Enable only the functionality you need.

**Important:** Obsidian Sync is a separate optional service. Enabling its core functionality does not provide a free synchronization subscription.

# 🗁 Daily Notes Configuration

Daily Notes automatically creates a note for the current date.

Enable the Daily Notes core plugin.

Recommended folder:

```text
Daily Notes
```

Recommended date format:

```text
YYYY-MM-DD
```

Example:

```text
2026-12-04.md
```

Configure the following:

| Setting | Value |
|---|---|
| New file location | `Daily Notes` |
| Date format | `YYYY-MM-DD` |
| Template file location | `Templates/Daily-Note-Template.md` |

A template is optional, but it makes daily note creation more consistent.

# 🗁 Community Plugins

Community plugins extend Obsidian with functionality beyond its built-in features.

Navigate to:

```text
Settings → Community Plugins
```

Community plugins may require disabling Restricted Mode, previously called Safe Mode, before installation.

Install plugins only from sources you trust. Review their permissions, maintenance history, compatibility, and data-handling behavior.

# 🗁 Recommended Community Plugins

The following plugins are selected for productivity, developer workflows, and knowledge management.

| Category | Plugin | Benefits | Preference |
|---|---|---|---:|
| Events | [Calendar](https://obsidian.md/plugins?id=calendar) | Daily note navigation, weekly planning, monthly overview | 3/5 |
| Todos | [Tasks](https://obsidian.md/plugins?id=obsidian-tasks-plugin) | Task tracking, due dates, project management | 3/5 |
| Notes | [QuickAdd](https://obsidian.md/plugins?id=quickadd) | Fast note capture, automated workflows, templates | 3/5 |
| Letter/Word Case | [Change Case](https://obsidian.md/plugins?id=change-case) | Convert text into different letter cases | 5/5 |
| Line Moving | [Outliner](https://obsidian.md/plugins?id=obsidian-outliner) | Move and organize lines in notes | 5/5 |
| Drawing | [Excalidraw](https://obsidian.md/plugins?id=obsidian-excalidraw-plugin) | Create and edit drawings and diagrams | 4/5 |
| Linting | [Markdownlint](https://obsidian.md/plugins?id=markdownlint) | Check Markdown formatting and quality | 5/5 |
| Search | [Omnisearch](https://obsidian.md/plugins?id=omnisearch) | Enhanced search and note discovery | 5/5 |
| Version Control | [Git](https://obsidian.md/plugins?id=obsidian-git) | Git integration, backups, version history | 4/5 |
| Terminal | [Terminal](https://obsidian.md/plugins?id=terminal) | Integrate terminal and shell workflows | 5/5 |
| Outline | [Modern Outline](https://obsidian.md/plugins?id=modern-outline) | Enhanced outline navigation | 5/5 |
| Minimap | [Markdown Minimap](https://obsidian.md/plugins?id=markdown-minimap) | Visual minimap for long notes | 5/5 |
| Screen Lock | [Lock Screen](https://obsidian.md/plugins?id=obsidian-lock-screen-plugin) | Additional application-level locking functionality | 5/5 |

Preference ratings are subjective. They do not represent official ratings or verified performance scores.

Plugin names, identifiers, and availability can change. Search for the plugin by name in the Community Plugins browser if a link no longer works.

# 🗁 Recommended Plugin Installation Order

Avoid installing every plugin at once.

A practical installation order is:

**Essential productivity plugins**

1. Tasks
2. QuickAdd
3. Calendar
4. Omnisearch

**Developer-oriented plugins**

1. Git
2. Markdownlint
3. Terminal
4. Excalidraw

**Additional customization**

1. Change Case
2. Outliner
3. Modern Outline
4. Markdown Minimap
5. Lock Screen

Test each plugin before installing another. This makes compatibility and performance problems easier to identify.

# 🗁 Dataview

Dataview is a popular community plugin for querying structured metadata from notes.

It can generate dynamic lists and tables using note properties.

Install it through Community Plugins:

```text
Settings → Community Plugins → Browse → Dataview
```

Example query:

```dataview
TABLE status, category
FROM "01-Projects"
SORT file.name ASC
```

This displays project notes with their status and category properties.

Example note metadata:

```yaml
---
status: In Progress
category: Development
---
```

Dataview is useful for dashboards and structured knowledge management. For new workflows, also consider Obsidian Bases, which provides built-in database-like views.

# 🗁 Graph View Optimization

Graph View visualizes connections between notes.

Navigate to:

```text
Graph View → Settings
```

Recommended configuration:

* [x] Hide isolated notes
* [x] Show tags, when tag relationships are useful

**Group by Tags**

Use tag-based grouping to distinguish related topics.

This can make the graph easier to understand when the vault contains many interconnected notes.

Avoid enabling too many visual groups or filters. The objective is to make relationships easier to discover rather than create visual clutter.

**Graph View recommendations:**

* Hide isolated notes when exploring connected knowledge.
* Use meaningful tags.
* Maintain descriptive note titles.
* Create links between related concepts.
* Avoid unnecessary links.
* Use Local Graph when investigating a specific topic.

# 🗁 Templates

Templates provide reusable structures for notes.

Create the following directory:

```text
Templates/
```

Enable the Templates core plugin and configure the template folder location.

# 🗁 Daily Note Template

Create:

```text
Templates/Daily-Note-Template.md
```

Content:

```markdown
# {{date}}

### Today's Goals

- [ ] 

### Notes

### Tasks

### Wins

### Tomorrow
```

The `{{date}}` variable is supported by Obsidian's core Templates plugin.

# 🗁 Technical Note Template

Create:

```text
Templates/Technical-Note-Template.md
```

Content:

```markdown
---
title: "{{title}}"
created: "{{date}}"
status: Learning
tags:
  - reference
---

# {{title}}

### Overview

Describe the topic.

### Key Concepts

- Concept 1
- Concept 2

### Examples

Add practical examples.

### Common Issues

Document known problems and solutions.

### References

- Official documentation:
- Related notes:
```

# 🗁 Project Note Template

Create:

```text
Templates/Project-Template.md
```

Content:

```markdown
---
status: Planning
created: "{{date}}"
tags:
  - project
---

# {{title}}

### Project Overview

Describe the project.

### Objectives

- [ ] Objective 1
- [ ] Objective 2

### Requirements

Document functional and technical requirements.

### Architecture

Describe the system architecture.

### Tasks

- [ ] Task 1
- [ ] Task 2

### Challenges

Record technical challenges.

### Decisions

Record important project decisions.

### References

- Related notes:
- Documentation:
```

# 🗁 Template Best Practices

* Keep templates short and practical.
* Use consistent headings.
* Include only useful metadata.
* Avoid unnecessary fields.
* Maintain separate templates for different note types.
* Update templates when your workflow changes.

For advanced conditional logic, dynamic prompts, and automation, consider the Templater community plugin.

# 🗁 Keyboard Shortcuts

Obsidian provides keyboard shortcuts for common operations.

The following are common default shortcuts on Windows and Linux. Some actions may require customization.

| Action | Shortcut |
|---|---|
| Command Palette | `Ctrl + P` |
| Quick Switcher | `Ctrl + O` |
| Global Search | `Ctrl + Shift + F` |
| Open Graph View | Configure a custom shortcut |
| Toggle Left Sidebar | `Ctrl + Shift + L` |
| Toggle Right Sidebar | `Ctrl + Shift + R` |
| Open Settings | `Ctrl + ,` |

**Daily Notes shortcut**

You can assign:

```text
Ctrl + Alt + D
```

Navigate to:

```text
Settings → Hotkeys
```

Search for the Daily Notes command and assign the shortcut.

**Graph View shortcut**

You can assign:

```text
Ctrl + G
```

Search for the Graph View command under Hotkeys and configure the shortcut.

Shortcuts can vary by operating system, application version, and existing key assignments. Check the Hotkeys settings for the actual bindings.

# 🗁 Backup Strategy

Never rely on a single copy of your vault.

A reliable backup strategy should provide:

* Version history.
* Independent backup copies.
* Recovery from accidental deletion.
* Protection against device failure.
* Synchronization between devices when required.

# 🗁 Local Backup

A Git repository is useful for tracking changes to Markdown notes.

Initialize Git inside your vault:

```bash
cd ~/Documents/Developer-Knowledge-Base

git init
git add .
git commit -m "Initial knowledge base"
```

After modifying notes:

```bash
git add .
git commit -m "Update developer documentation"
```

Git provides version history, but a repository on the same disk is not an independent backup.

# 🗁 Cloud Backup

Possible backup and synchronization services include:

* GitHub Private Repository
* Syncthing
* Dropbox
* Google Drive
* OneDrive

Choose a service based on your privacy, synchronization, and recovery requirements.

# 🗁 Recommended Backup Combination

Recommended:

* [x] Git for version history.
* [x] Syncthing for device synchronization.

This combination provides version control and synchronization without requiring Obsidian Sync.

However, synchronization is not a substitute for backup. File deletion and corruption may propagate between synchronized devices.

Maintain an additional independent backup, preferably on a separate device or storage location.

# 🗁 Git Backup Considerations

Example `.gitignore`:

```gitignore
# Operating system files
.DS_Store
Thumbs.db

# Optional Obsidian workspace state
.obsidian/workspace.json
.obsidian/workspace-mobile.json

# Temporary files
*.tmp
*.bak
```

Do not ignore the entire `.obsidian/` directory automatically. It may contain useful vault settings and plugin configuration.

Review the files before committing them. Never commit API keys, passwords, private credentials, or other sensitive information.

# 🗁 Performance Optimization

For large vaults, application performance depends on the number of files, attachments, plugins, theme complexity, and background operations.

Recommended practices:

* Disable unnecessary plugins.
* Remove plugins that are no longer maintained or needed.
* Avoid multiple graph visualization plugins.
* Avoid excessively complex themes.
* Reduce unnecessary dashboards.
* Keep attachment directories organized.
* Avoid unnecessarily large embedded files.
* Review plugins that perform frequent background indexing.
* Keep Obsidian updated.
* Restart the application after significant configuration changes.

# 🗁 Avoid Unnecessary Customization

Avoid:

* Multiple plugins providing the same functionality.
* Excessive visual effects.
* Unnecessary CSS snippets.
* Large numbers of automated dashboards.
* Complex folder structures without a clear purpose.
* Plugins that duplicate built-in features.

A simple and maintainable vault is generally easier to troubleshoot and back up.

# 🗁 Hardware Acceleration

Hardware acceleration can help with rendering performance on supported systems, but its behavior depends on the operating system, graphics driver, and application version.

If your Obsidian version exposes a hardware acceleration option, review it under:

```text
Settings → General
```

If enabled, restart Obsidian when requested.

Do not assume that enabling hardware acceleration always improves performance. If you experience graphical glitches, rendering problems, or crashes, test the application with the option disabled.

# 🗁 Troubleshooting Performance Issues

| Problem | Recommended action |
|---|---|
| Slow application startup | Disable unnecessary plugins |
| Slow search | Review indexing and vault size |
| High memory usage | Identify resource-intensive plugins |
| Slow graph rendering | Reduce graph complexity |
| Interface lag | Test the default theme |
| Plugin-related freezing | Disable plugins individually |
| Large vault synchronization delays | Review large files and sync configuration |

# 🗁 Security and Privacy

A local-first vault provides direct control over note files, but local storage does not automatically provide encryption or backup protection.

Follow these practices:

* Do not store passwords or API keys in ordinary notes.
* Protect your operating system account.
* Use encrypted storage when appropriate.
* Review community plugin permissions and source code when possible.
* Avoid untrusted plugins.
* Review what is synchronized to third-party services.
* Protect private repositories.
* Check the contents of notes before publishing them.
* Maintain independent backups.
* Test restoration procedures periodically.

For sensitive information, use a dedicated secrets manager rather than a general-purpose note-taking application.

# 🗁 Obsidian Local-First vs Cloud-Based Applications

| Feature | Obsidian local vault | Cloud-based note application |
|---|---|---|
| Primary storage | Local filesystem | Usually cloud-managed |
| File access | Direct Markdown files | Depends on application |
| Offline access | Available for local notes | Depends on application |
| Version control | Git-compatible | Depends on service |
| Synchronization | Optional service or other methods | Often built in |
| Collaboration | Requires additional workflows | Often integrated |
| Data portability | High for Markdown content | Varies by export options |
| Customization | Themes and plugins | Depends on application |

Local-first storage provides greater direct control over files, but it does not automatically provide backups, encryption, synchronization, or disaster recovery.

# 🗁 Practical Developer Workflows

Obsidian can serve as a central reference library for technical knowledge.

# 🗁 Programming Reference

Organize programming notes by language and concept.

Example:

```text
03-Resources/
└── Programming/
    ├── JavaScript/
    │   ├── JavaScript-Fundamentals.md
    │   ├── Variables.md
    │   ├── Functions.md
    │   ├── Promises.md
    │   └── Async-Await.md
    ├── Python/
    └── PHP/
```

Connect related notes using internal links.

Example:

```markdown
Related topics:

- [[JavaScript Fundamentals]]
- [[JavaScript Promises]]
- [[Async-Await]]
```

# 🗁 Troubleshooting Documentation

Record problems, environments, root causes, solutions, and verification results.

Example:

```markdown
# LAN Connection Troubleshooting

### Problem

Network connection disconnects repeatedly.

### Environment

- Operating System: Windows
- Connection: Ethernet

### Investigation

Document diagnostic steps.

### Root Cause

Record the verified cause.

### Solution

Document the corrective action.

### Verification

Record tests performed and their results.

### Related Notes

- [[Windows Networking]]
- [[Ethernet Troubleshooting]]
```

# 🗁 Project Documentation

Maintain project-specific notes.

Example:

```text
01-Projects/
└── Inventory-System/
    ├── Overview.md
    ├── Requirements.md
    ├── Architecture.md
    ├── Database-Design.md
    ├── API-Documentation.md
    └── Development-Log.md
```

# 🗁 Architecture Decision Records

Record important technical decisions and their reasoning.

Example:

```markdown
# ADR - Database Selection

### Status

Accepted

### Context

Describe the technical requirements.

### Decision

Document the selected database.

### Alternatives

- PostgreSQL
- MySQL
- SQLite

### Consequences

Explain the benefits and trade-offs.
```

# 🗁 Knowledge Base Workflow

A consistent workflow makes information easier to capture and retrieve.

```mermaid
flowchart TD
    A["Capture information"] --> B["Create a note in Inbox"]
    B --> C["Add useful metadata"]
    C --> D["Organize into Projects, Areas, or Resources"]
    D --> E["Add examples and references"]
    E --> F["Connect related notes"]
    F --> G["Review and update"]
    G --> H["Commit changes to Git"]
    H --> I["Maintain independent backups"]
```

# 🗁 Recommended Learning Path

Follow this sequence to become comfortable with Obsidian.

```mermaid
flowchart TD
    A["Install Obsidian"] --> B["Create a Vault"]
    B --> C["Organize Folders"]
    C --> D["Configure Core Settings"]
    D --> E["Learn Markdown"]
    E --> F["Create Internal Links"]
    F --> G["Understand Backlinks and Graph View"]
    G --> H["Use Tags and Properties"]
    H --> I["Create Templates"]
    I --> J["Configure Core Plugins"]
    J --> K["Explore Community Plugins"]
    K --> L["Configure Git and Backups"]
    L --> M["Build a Developer Knowledge Base"]
```

# 🗁 Common Obsidian Problems

| Problem | Possible solution |
|---|---|
| Notes are not appearing | Verify the selected vault and file location |
| Internal links are broken | Check note names and link paths |
| Images are missing | Verify attachment locations and file paths |
| Plugin is not loading | Check compatibility and plugin settings |
| Search returns unexpected results | Review search operators and filters |
| Sync conflicts occur | Review conflicting files and synchronization state |
| Graph View is empty | Check whether notes contain internal links |
| Formatting looks incorrect | Inspect Markdown syntax and editor mode |
| Application starts slowly | Disable unnecessary plugins |
| Theme causes visual issues | Switch temporarily to the default theme |

# 🗁 Best Practices

* Use descriptive filenames.
* Keep the folder structure understandable.
* Prefer portable Markdown.
* Use properties for structured metadata.
* Use tags for cross-category classification.
* Link related notes.
* Use templates for repeated documentation.
* Avoid excessive plugins.
* Review and update outdated documentation.
* Keep attachments organized.
* Maintain consistent naming conventions.
* Use Git when version history is useful.
* Keep independent backups.
* Avoid storing sensitive credentials in notes.
* Review plugin security and maintenance status.
* Avoid overengineering your knowledge management system.

# 🗁 Practice Exercises

**Exercise 1: Create a vault**

* Create a vault named `Developer-Knowledge-Base`.
* Create the recommended PARA folders.
* Create a `README.md` describing the vault.

**Exercise 2: Create linked notes**

Create these notes:

* `JavaScript.md`
* `Node.js.md`
* `Express.js.md`
* `REST-API.md`

Connect them using internal links.

**Exercise 3: Configure properties**

Add YAML properties to at least five notes.

Include:

* Title.
* Category.
* Status.
* Created date.
* Tags.

**Exercise 4: Create templates**

Create reusable templates for:

* Daily notes.
* Technical notes.
* Project documentation.

**Exercise 5: Install productivity plugins**

Install and configure:

* Tasks.
* QuickAdd.
* Calendar.
* Omnisearch.

Test each plugin before installing another.

**Exercise 6: Configure Git**

Initialize a Git repository inside your vault, commit the initial notes, and create another commit after editing a note.

**Exercise 7: Build a knowledge graph**

Create at least ten related notes and connect them with internal links. Explore Global Graph and Local Graph.

**Exercise 8: Configure backups**

Configure Git version control and an independent backup destination. Test that you can restore a copied vault.

# 🗁 Final Optimization Checklist

**Installation and organization**

* [ ] Obsidian is installed and updated.
* [ ] A vault has been created.
* [ ] PARA folder structure is established.
* [ ] Inbox is configured.
* [ ] Attachments folder is configured.
* [ ] Templates folder is configured.

**Core settings**

* [ ] Default note location is configured.
* [ ] Default attachment location is configured.
* [ ] Automatic internal link updates are enabled.
* [ ] Editor settings are configured.
* [ ] Appearance settings are configured.
* [ ] Preferred theme is installed.

**Plugins and productivity**

* [ ] Required core plugins are enabled.
* [ ] Daily Notes is configured if needed.
* [ ] Templates are configured.
* [ ] Required community plugins are installed.
* [ ] Unnecessary plugins are disabled.
* [ ] Keyboard shortcuts are customized.
* [ ] Graph View is configured if needed.

**Backup and security**

* [ ] Git version control is configured if needed.
* [ ] Independent backup is configured.
* [ ] Synchronization is configured if required.
* [ ] Sensitive information is protected.
* [ ] Community plugins have been reviewed.
* [ ] Backup restoration has been tested.

**Knowledge management**

* [ ] Notes use consistent naming.
* [ ] Properties are used where useful.
* [ ] Related notes are linked.
* [ ] Search is working.
* [ ] Technical documentation is organized.
* [ ] Outdated notes are reviewed periodically.

# 🗁 Official Resources

* Obsidian website: <https://obsidian.md/>
* Documentation: <https://help.obsidian.md/>
* Download: <https://obsidian.md/download>
* Community plugins: <https://obsidian.md/plugins>
* Themes: <https://obsidian.md/themes>
* Sync: <https://obsidian.md/sync>
* Publish: <https://obsidian.md/publish>
* Community forum: <https://forum.obsidian.md/>
* Git documentation: <https://git-scm.com/doc>

# 🗁 Summary

Obsidian provides a flexible environment for building a personal knowledge management system using local Markdown files.

A well-configured vault combines:

* A predictable folder structure.
* Consistent Markdown documentation.
* Internal links and backlinks.
* Useful properties and tags.
* Reusable templates.
* Carefully selected plugins.
* Practical keyboard shortcuts.
* Git version control.
* Independent backup and recovery.

For developers, Obsidian can become a long-term technical reference library containing programming notes, system documentation, project records, troubleshooting procedures, and learning resources.

The best setup is not the one with the most plugins or customization. It is the one that remains fast, organized, portable, secure, and easy to maintain.
