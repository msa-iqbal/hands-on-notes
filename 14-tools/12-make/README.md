# GNU Make

GNU Make is a build automation tool used to automate repetitive tasks such as compiling source code, generating files, running tests, and managing project workflows.

It reads instructions from a file called `Makefile` and determines which commands need to execute based on dependencies and file modification times.

Make is widely used in:

* C and C++ development.
* Linux system programming.
* Embedded systems.
* Backend development.
* DevOps automation.
* Build and deployment pipelines.
* Documentation generation.
* Database and infrastructure maintenance.

# 🗁 What Is GNU Make?

GNU Make automates tasks by defining targets, prerequisites, and recipes.

A basic Makefile looks like this:

```makefile
hello:
 echo "Hello, World!"
```

Run the target:

```bash
make hello
```

Output:

```text
echo "Hello, World!"
Hello, World!
```

Make executes the recipe associated with the requested target.

# 🗁 Why Use Make?

Without a build automation tool, developers often execute repetitive commands manually.

For example:

```bash
gcc -c main.c
gcc -c math.c
gcc main.o math.o -o app
./app
```

A Makefile can automate the entire workflow:

```makefile
app: main.o math.o
 gcc main.o math.o -o app

main.o: main.c
 gcc -c main.c

math.o: math.c
 gcc -c math.c

clean:
 rm -f main.o math.o app
```

Now the developer can simply run:

```bash
make
```

Make determines which prerequisites need rebuilding and executes the required commands.

# 🗁 Installing GNU Make

On Ubuntu and Debian:

```bash
sudo apt update
sudo apt install make
```

Install the build-essential package to obtain Make and common compilation tools:

```bash
sudo apt install build-essential
```

On Fedora:

```bash
sudo dnf install make
```

On Arch Linux:

```bash
sudo pacman -S make
```

On macOS with Homebrew:

```bash
brew install make
```

Check the installed version:

```bash
make --version
```

# 🗁 Makefile Basics

A Makefile contains rules.

The general syntax is:

```makefile
target: prerequisites
 recipe
```

Each part has a specific purpose:

| Component | Description |
|---|---|
| Target | The task or file Make should produce. |
| Prerequisites | Files or targets required before executing the recipe. |
| Recipe | Shell commands executed to build the target. |

Recipes must normally begin with a literal tab character.

Example:

```makefile
greet:
 echo "Welcome to GNU Make"
```

Execute:

```bash
make greet
```

# 🗁 Default Makefile Names

Make searches for commonly recognized filenames in the current directory.

The standard names include:

```text
GNUmakefile
makefile
Makefile
```

`GNUmakefile` takes precedence over `makefile`, which takes precedence over `Makefile`.

A custom filename can be specified:

```bash
make -f build.mk
```

# 🗁 First Practical Project

Create a project directory:

```bash
mkdir make-demo
cd make-demo
```

Create a Makefile:

```makefile
.PHONY: hello build clean

hello:
 echo "Hello from Make"

build:
 mkdir -p build
 echo "Build completed" > build/output.txt

clean:
 rm -rf build
```

Run the default target:

```bash
make hello
```

Run the build target:

```bash
make build
```

Inspect the generated file:

```bash
cat build/output.txt
```

Remove generated files:

```bash
make clean
```

# 🗁 Make Execution Model

Make evaluates the requested target and its prerequisites.

For file-based targets, it generally compares modification timestamps to determine whether rebuilding is necessary.

```mermaid
flowchart TD
    A["Run make"] --> B["Read Makefile"]
    B --> C["Select Requested Target"]
    C --> D["Inspect Prerequisites"]
    D --> E{"Prerequisites Need Building?"}
    E -->|Yes| F["Build Prerequisites"]
    E -->|No| G["Check Target Timestamp"]
    F --> G
    G --> H{"Target Needs Updating?"}
    H -->|Yes| I["Execute Recipe"]
    H -->|No| J["Target Is Up to Date"]
    I --> K["Update Target"]
    K --> L["Finish"]
    J --> L
```

# 🗁 Common Make Commands

Run the first target:

```bash
make
```

Run a specific target:

```bash
make build
```

Specify a Makefile:

```bash
make -f Makefile.dev
```

Display commands without executing them:

```bash
make -n build
```

Print commands before execution:

```bash
make --print-directory build
```

Run recipes in parallel:

```bash
make -j4
```

Force a target to be considered out of date:

```bash
make -B build
```

Display available targets only when the Makefile or another tool provides such a target:

```bash
make help
```

Make does not automatically provide a universal `help` target. Projects commonly define one themselves.

# 🗁 Make and Build Automation

Make is not limited to compiling C and C++ programs.

It can automate almost any task that can be executed through shell commands.

Examples include:

```makefile
.PHONY: install test lint format deploy

install:
 pnpm install

test:
 pnpm test

lint:
 pnpm lint

format:
 pnpm format

deploy:
 ./scripts/deploy.sh
```

This allows developers to use consistent commands across a project.

# 🗁 Important Concepts

* **Target:** The task or output requested from Make.
* **Prerequisite:** A dependency that must be checked or built first.
* **Recipe:** Commands executed to update a target.
* **Rule:** The complete definition of a target and its prerequisites.
* **Makefile:** The file containing build instructions.
* **Dependency graph:** The relationships between targets and prerequisites.
* **Incremental build:** Rebuilding only the parts that need updating.

These concepts form the foundation of GNU Make.
