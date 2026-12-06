# GNU Make Automatic Variables

Automatic variables are special variables provided by GNU Make that contain information about the current target and its prerequisites.

They are automatically assigned when Make executes a recipe.

Automatic variables eliminate the need to hardcode filenames inside build commands.

For example:

```makefile
app: main.c utils.c
 gcc -o $@ $^
```

Here:

* `$@` represents the target (`app`).
* `$^` represents all prerequisites (`main.c utils.c`).

The equivalent command is:

```bash
gcc -o app main.c utils.c
```

Automatic variables are particularly useful in pattern rules, compilation workflows, and multi-file projects.

# 🗁 How Automatic Variables Work

Consider this rule:

```makefile
app: main.c utils.c
 gcc -o $@ $^
```

When Make executes the recipe, it assigns values to the automatic variables based on the current rule.

```mermaid
flowchart TD
    A["Make evaluates target: app"] --> B["Identify prerequisites"]
    B --> C["Assign automatic variables"]
    C --> D["$@ = app"]
    C --> E["$^ = main.c utils.c"]
    D --> F["Expand recipe"]
    E --> F
    F --> G["Execute compiler command"]
```

Automatic variables are generally available only within recipes and certain contexts associated with the rule.

# 🗁 The `$@` Variable

`$@` represents the name of the current target.

Example:

```makefile
app: main.c
 gcc main.c -o $@
```

When Make executes the recipe, `$@` becomes:

```text
app
```

Another example:

```makefile
build/app: main.c
 mkdir -p build
 gcc main.c -o $@
```

Here, `$@` becomes:

```text
build/app
```

Use `$@` whenever a recipe needs to reference the target filename.

# 🗁 The `$<` Variable

`$<` represents the first prerequisite of the current rule.

Example:

```makefile
main.o: main.c
 gcc -c $< -o $@
```

Values:

| Variable | Value |
|---|---|
| `$@` | `main.o` |
| `$<` | `main.c` |

This is particularly useful in pattern rules:

```makefile
%.o: %.c
 gcc -c $< -o $@
```

When Make builds `utils.o`, the recipe becomes:

```bash
gcc -c utils.c -o utils.o
```

# 🗁 The `$^` Variable

`$^` represents all prerequisites of the current rule, with duplicate prerequisites removed.

Example:

```makefile
app: main.o utils.o math.o
 gcc -o $@ $^
```

Values:

```text
$@ = app
$^ = main.o utils.o math.o
```

Equivalent command:

```bash
gcc -o app main.o utils.o math.o
```

Use `$^` when a recipe needs all unique prerequisites.

# 🗁 The `$+` Variable

`$+` represents all prerequisites, including duplicates, in the order they appear in the rule.

Example:

```makefile
app: main.o utils.o main.o
 gcc -o $@ $+
```

The expanded command is:

```bash
gcc -o app main.o utils.o main.o
```

Unlike `$^`, `$+` preserves duplicate entries.

This can be useful in linking commands where the order and repetition of libraries matter.

# 🗁 The `$?` Variable

`$?` represents prerequisites that are newer than the target.

Example:

```makefile
app: main.c utils.c config.h
 gcc -o $@ $?
```

Suppose the timestamps are:

| File | Modification time |
|---|---|
| `app` | 10:00 |
| `main.c` | 10:05 |
| `utils.c` | 09:50 |
| `config.h` | 10:10 |

Then:

```text
$? = main.c config.h
```

Only prerequisites newer than the target are included.

This variable is useful for incremental operations, although passing only changed source files to a compiler or linker is not always correct.

# 🗁 The `$*` Variable

`$*` represents the stem matched by the pattern in an implicit or static pattern rule.

Example:

```makefile
%.o: %.c
 gcc -c $< -o $@
```

For the target:

```text
main.o
```

The stem is:

```text
main
```

Therefore:

```text
$* = main
```

Another example:

```makefile
%.html: %.md
 pandoc $< -o $@
```

For `README.html`:

```text
$* = README
```

The stem is particularly useful when source and output filenames share a common base name.

# 🗁 Directory and Filename Variables

GNU Make provides automatic-variable variants that extract directory and filename components.

| Variable | Meaning |
|---|---|
| `$(@D)` | Directory part of the target. |
| `$(@F)` | Filename part of the target. |
| `$(<D)` | Directory part of the first prerequisite. |
| `$(<F)` | Filename part of the first prerequisite. |
| `$(^D)` | Directory parts of all prerequisites. |
| `$(^F)` | Filename parts of all prerequisites. |
| `$(+D)` | Directory parts of all prerequisites, including duplicates. |
| `$(+F)` | Filename parts of all prerequisites, including duplicates. |
| `$(?D)` | Directory parts of newer prerequisites. |
| `$(?F)` | Filename parts of newer prerequisites. |

Example:

```makefile
build/app.o: src/main.c include/config.h
 @echo "Target directory: $(@D)"
 @echo "Target filename: $(@F)"
 @echo "Source directory: $(<D)"
 @echo "Source filename: $(<F)"
```

Typical output:

```text
Target directory: build
Target filename: app.o
Source directory: src
Source filename: main.c
```

If a filename has no directory component, its directory component is represented by `.`.

# 🗁 The `$(@D)` Variable

`$(@D)` extracts the directory portion of the current target.

Example:

```makefile
build/objects/main.o: src/main.c
 @echo "$(@D)"
```

Output:

```text
build/objects
```

This is useful for creating output directories:

```makefile
build/%.o: src/%.c
 mkdir -p $(@D)
 gcc -c $< -o $@
```

# 🗁 The `$(@F)` Variable

`$(@F)` extracts the filename portion of the target.

Example:

```makefile
build/objects/main.o: src/main.c
 @echo "$(@F)"
```

Output:

```text
main.o
```

It is useful when a recipe needs only the target's filename.

# 🗁 The `$(<D)` and `$(<F)` Variables

These variables extract directory and filename components from the first prerequisite.

Example:

```makefile
build/main.o: src/main.c
 @echo "Directory: $(<D)"
 @echo "Filename: $(<F)"
```

Output:

```text
Directory: src
Filename: main.c
```

They are useful when source and output directories are different.

# 🗁 Automatic Variables in Pattern Rules

Pattern rules frequently use automatic variables.

Example:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra

build/%.o: src/%.c
 mkdir -p $(@D)
 $(CC) $(CFLAGS) -c $< -o $@
```

For:

```text
build/main.o
```

The variables expand to:

```text
$@ = build/main.o
$< = src/main.c
$* = main
$(@D) = build
$(@F) = main.o
```

This allows one rule to compile multiple source files without hardcoding their names.

# 🗁 Automatic Variables With Multiple Prerequisites

Consider:

```makefile
app: main.o utils.o math.o
 gcc -o $@ $^
```

The automatic variables are:

| Variable | Expanded value |
|---|---|
| `$@` | `app` |
| `$<` | `main.o` |
| `$^` | `main.o utils.o math.o` |
| `$+` | `main.o utils.o math.o` |
| `$?` | Prerequisites newer than `app` |

The exact value of `$?` depends on file timestamps.

# 🗁 Automatic Variables and Static Pattern Rules

Automatic variables also work in static pattern rules.

Example:

```makefile
OBJECTS := main.o utils.o math.o

$(OBJECTS): %.o: %.c
 gcc -c $< -o $@
```

For each target, Make substitutes the corresponding stem.

For `utils.o`:

```text
$@ = utils.o
$< = utils.c
$* = utils
```

This makes static pattern rules concise and reusable.

# 🗁 Automatic Variables and Archives

GNU Make supports automatic variables for archive-related rules.

Two important variables are:

| Variable | Meaning |
|---|---|
| `$@` | Archive file name. |
| `$%` | Target member name inside the archive. |

Example:

```makefile
libmath.a(math.o): math.o
 ar rcs $@ $<
```

Here:

```text
$@ = libmath.a
$% = math.o
$< = math.o
```

Archive member targets are useful when working with static libraries.

# 🗁 Automatic Variables and Shell Commands

Make expands automatic variables before executing recipes.

Example:

```makefile
app: main.c
 @echo "Target is $@"
 @echo "Source is $<"
```

Make expands the variables and passes the resulting commands to the shell.

Remember the distinction between Make variables and shell variables.

Use double dollar signs when you want the shell to receive a dollar sign:

```makefile
show:
 @NAME=Application; echo "$$NAME"
```

Here:

* `$$NAME` becomes `$NAME` after Make expansion.
* The shell expands `$NAME` during command execution.

# 🗁 Automatic Variables Outside Recipes

Automatic variables are not generally available in ordinary variable assignments because they are evaluated in the context of a particular rule.

For example:

```makefile
OBJECT := $@
```

This does not reliably capture the target name because the assignment is evaluated outside a recipe context.

GNU Make supports secondary expansion for advanced prerequisite processing, where automatic variables can be used during a later expansion phase.

Example:

```makefile
.SECONDEXPANSION:

main.o: main.c
utils.o: utils.c

app: main.o utils.o
```

Secondary expansion is useful in more advanced Makefiles, but ordinary recipes are the most common place to use automatic variables.

# 🗁 Practical C Project Example

Project structure:

```text
project/
├── src/
│   ├── main.c
│   ├── math.c
│   └── utils.c
├── include/
│   └── config.h
├── build/
└── Makefile
```

Makefile:

```makefile
.DEFAULT_GOAL := all

CC := gcc
CFLAGS := -Wall -Wextra -Iinclude

SOURCES := $(wildcard src/*.c)
OBJECTS := $(patsubst src/%.c,build/%.o,$(SOURCES))

TARGET := build/app

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJECTS)
 $(CC) -o $@ $^

build/%.o: src/%.c include/config.h
 mkdir -p $(@D)
 $(CC) $(CFLAGS) -c $< -o $@

clean:
 rm -rf build
```

Build:

```bash
make
```

The pattern rule uses:

* `$@` to identify the output object file.
* `$<` to identify the source file.
* `$(@D)` to create the output directory.
* `$^` to pass all object files to the linker.

Clean:

```bash
make clean
```

# 🗁 Practical Library Example

Automatic variables are useful when building static libraries.

Project structure:

```text
project/
├── src/
│   ├── math.c
│   └── utils.c
└── Makefile
```

Makefile:

```makefile
CC := gcc
AR := ar
CFLAGS := -Wall -Wextra

OBJECTS := math.o utils.o
LIBRARY := libutils.a

.PHONY: all clean

all: $(LIBRARY)

$(LIBRARY): $(OBJECTS)
 $(AR) rcs $@ $^

%.o: src/%.c
 $(CC) $(CFLAGS) -c $< -o $@

clean:
 rm -f $(OBJECTS) $(LIBRARY)
```

Build:

```bash
make
```

The library target uses `$@` for the archive name and `$^` for its object-file prerequisites.

# 🗁 Debugging Automatic Variables

Use Make's dry-run option:

```bash
make -n build/app
```

Display detailed execution information:

```bash
make --trace build/app
```

Temporarily print automatic-variable values inside a recipe:

```makefile
build/main.o: src/main.c
 @echo "Target: $@"
 @echo "First prerequisite: $<"
 @echo "All prerequisites: $^"
 @echo "Stem: $*"
```

This is useful when a pattern rule expands filenames unexpectedly.

# 🗁 Common Mistakes

**Using `$@` as the source filename**

Incorrect:

```makefile
%.o: %.c
 gcc -c $@ -o $@
```

The target filename is not the source filename.

Correct:

```makefile
%.o: %.c
 gcc -c $< -o $@
```

**Using `$<` when all prerequisites are needed**

Incorrect for a linker rule:

```makefile
app: main.o utils.o
 gcc -o $@ $<
```

This includes only the first prerequisite.

Correct:

```makefile
app: main.o utils.o
 gcc -o $@ $^
```

**Confusing `$^` and `$+`**

`$^` removes duplicate prerequisites, while `$+` preserves them.

Choose the appropriate variable based on the command being executed.

**Using automatic variables in global assignments**

Automatic variables depend on the current rule context.

Use them inside recipes or supported secondary-expansion contexts.

**Forgetting shell dollar escaping**

Incorrect:

```makefile
show:
 echo "$NAME"
```

Make may interpret `$N` as a Make variable reference.

Correct:

```makefile
show:
 echo "$$NAME"
```

# 🗁 Best Practices

* Use `$@` for output filenames.
* Use `$<` for the first input file.
* Use `$^` for all unique prerequisites.
* Use `$+` when duplicate prerequisites must be preserved.
* Use `$?` for prerequisites newer than the target.
* Use `$*` when the matched pattern stem is needed.
* Use directory and filename variants for path handling.
* Prefer automatic variables over hardcoded filenames.
* Escape shell variable references with `$$`.
* Test complex rules using `make -n`.
* Keep recipes reusable and easy to understand.

# 🗁 Practical Exercises

1. Create a rule that compiles `main.c` into `main.o` using `$@` and `$<`.
2. Create an executable using `$@` and `$^`.
3. Define a pattern rule for compiling several C files.
4. Print the values of `$@`, `$<`, `$^`, and `$*`.
5. Use `$(@D)` to create output directories.
6. Use `$(@F)` to print target filenames.
7. Compare `$^` and `$+` using duplicate prerequisites.
8. Use `$?` to identify newer prerequisites.
9. Build a static library using `$@` and `$^`.
10. Create a static pattern rule and inspect its automatic variables.
11. Demonstrate shell variable escaping using `$$`.
12. Inspect automatic-variable expansion with `make -n`.

# 🗁 Quick Reference

| Variable | Description |
|---|---|
| `$@` | Current target. |
| `$<` | First prerequisite. |
| `$^` | All unique prerequisites. |
| `$+` | All prerequisites, including duplicates. |
| `$?` | Prerequisites newer than the target. |
| `$*` | Matched pattern stem. |
| `$%` | Archive member name. |
| `$(@D)` | Target directory. |
| `$(@F)` | Target filename. |
| `$(<D)` | First prerequisite directory. |
| `$(<F)` | First prerequisite filename. |
| `$(^D)` | Directories of all unique prerequisites. |
| `$(^F)` | Filenames of all unique prerequisites. |
| `$(+D)` | Directories of all prerequisites, including duplicates. |
| `$(+F)` | Filenames of all prerequisites, including duplicates. |
| `$(?D)` | Directories of newer prerequisites. |
| `$(?F)` | Filenames of newer prerequisites. |
| `$$` | Pass a literal dollar sign to the shell. |

# 🗁 Conclusion

Automatic variables make GNU Make recipes dynamic and reusable.

They provide direct access to target names, prerequisite names, matched stems, and path components without requiring hardcoded filenames.

Mastering `$@`, `$<`, `$^`, `$+`, `$?`, and `$*` is essential for writing clean pattern rules and scalable build automation.
