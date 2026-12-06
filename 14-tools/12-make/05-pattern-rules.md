# GNU Make Pattern Rules

Pattern rules are a powerful GNU Make feature that defines reusable instructions for generating files from other files.

Instead of writing a separate rule for every output file, you can define one rule that matches multiple filenames.

For example, a C project may contain:

```text
src/
├── main.c
├── math.c
└── utils.c
```

Each source file needs to be compiled into an object file:

```text
build/
├── main.o
├── math.o
└── utils.o
```

Without pattern rules, you would need separate compilation rules for every object file.

With a pattern rule:

```makefile
build/%.o: src/%.c
 gcc -c $< -o $@
```

GNU Make can apply the same compilation instructions to all matching source files.

# 🗁 What Is a Pattern Rule?

A pattern rule contains a target pattern with a `%` wildcard.

Basic syntax:

```makefile
target-pattern: prerequisite-pattern
 recipe
```

Example:

```makefile
%.o: %.c
 gcc -c $< -o $@
```

Here:

* `%.o` matches object filenames.
* `%.c` matches corresponding C source filenames.
* `%` represents the matching stem.
* `$<` represents the first prerequisite.
* `$@` represents the target.

For example, when Make needs `main.o`, it can match the rule and look for `main.c`.

# 🗁 Understanding the Percent Symbol

The `%` symbol represents a stem that matches part of a filename.

Consider:

```makefile
%.o: %.c
 gcc -c $< -o $@
```

If the target is:

```text
main.o
```

The stem is:

```text
main
```

The corresponding prerequisite becomes:

```text
main.c
```

Other examples:

| Target | Stem | Prerequisite |
|---|---|---|
| `main.o` | `main` | `main.c` |
| `math.o` | `math` | `math.c` |
| `utils.o` | `utils` | `utils.c` |
| `server.o` | `server` | `server.c` |

# 🗁 Basic Pattern Rule Example

Create a Makefile:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra

%.o: %.c
 $(CC) $(CFLAGS) -c $< -o $@
```

Create a source file:

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, Make!\n");
    return 0;
}
```

Save it as `main.c`.

Run:

```bash
make main.o
```

GNU Make uses the pattern rule to execute:

```bash
gcc -Wall -Wextra -c main.c -o main.o
```

The generated file is:

```text
main.o
```

# 🗁 Multiple Source Files

A single pattern rule can handle many files.

Project structure:

```text
project/
├── main.c
├── math.c
├── utils.c
└── Makefile
```

Makefile:

```makefile
CC := gcc
CFLAGS := -Wall -Wextra

OBJECTS := main.o math.o utils.o

.PHONY: all clean

all: app

app: $(OBJECTS)
 $(CC) $(OBJECTS) -o $@

%.o: %.c
 $(CC) $(CFLAGS) -c $< -o $@

clean:
 rm -f app $(OBJECTS)
```

Run:

```bash
make
```

Make generates the required object files using the same pattern rule and then links them into the application.

# 🗁 Pattern Rules With Different Directories

Pattern rules can match filenames containing directory components.

Example:

```makefile
build/%.o: src/%.c
 gcc -c $< -o $@
```

This rule matches:

```text
build/main.o
```

with:

```text
src/main.c
```

The stem is `main`.

For nested directories, a pattern can also contain directory components:

```makefile
build/%.o: src/%.c
 mkdir -p $(dir $@)
 gcc -c $< -o $@
```

For example:

```text
src/modules/auth.c
```

can correspond to:

```text
build/modules/auth.o
```

The `$(dir $@)` function extracts the target directory.

# 🗁 Multiple Percent Symbols

A pattern rule's target pattern has one `%` wildcard.

The prerequisite patterns can also contain `%` symbols, which are replaced using the target's matched stem.

Example:

```makefile
%.o: %.c
 gcc -c $< -o $@
```

For a target named `main.o`, the same stem is substituted into the prerequisite pattern.

Do not treat `%` as a general-purpose regular expression. It is a Make pattern wildcard with specific matching rules.

# 🗁 Pattern Rules With Multiple Prerequisites

A pattern rule can define multiple prerequisites.

```makefile
%.o: %.c config.h
 gcc -c $< -o $@
```

For `main.o`, Make checks:

* `main.c`
* `config.h`

If a required prerequisite is missing and cannot be generated, Make reports an error.

A more realistic example:

```makefile
build/%.o: src/%.c include/config.h
 mkdir -p build
 gcc -Iinclude -c $< -o $@
```

Changes to `include/config.h` can trigger recompilation of affected object files.

# 🗁 Pattern Rules With Multiple Outputs

Traditional pattern rules describe a target and its prerequisites. They do not automatically declare every additional file produced by the recipe as another target.

For multiple outputs generated together, GNU Make supports grouped targets.

Example:

```makefile
parser.c parser.h &: parser.y
 bison -d -o parser.c parser.y
```

The `&:` operator declares the outputs as a grouped target set.

This feature requires GNU Make 4.3 or later.

For older GNU Make versions, use a different build design or carefully maintained explicit rules.

# 🗁 Pattern Rules Without Prerequisites

A pattern rule can define a recipe without prerequisites.

```makefile
generated-%.txt:
 echo "Generated file: $@" > $@
```

Run:

```bash
make generated-report.txt
```

The output is:

```text
Generated file: generated-report.txt
```

Because the rule has no prerequisites, the target is normally considered out of date when the recipe is applicable and the target does not exist.

For generated files that must be refreshed on every request, a phony prerequisite can be used, but unnecessary rebuilding should be avoided.

# 🗁 Pattern Rule Search

When Make needs a target, it searches for applicable rules.

For an implicit pattern rule, Make considers whether:

* The target matches the target pattern.
* The required prerequisites exist or can themselves be built.
* The rule can produce the requested target.

For example:

```makefile
%.o: %.c
 gcc -c $< -o $@
```

When requesting:

```bash
make main.o
```

Make can identify `main.c` as the prerequisite.

The general process is:

```mermaid
flowchart TD
    A["Request target: main.o"] --> B["Search applicable pattern rules"]
    B --> C["Match %.o"]
    C --> D["Substitute stem: main"]
    D --> E["Find prerequisite: main.c"]
    E --> F{"Prerequisite available?"}
    F -->|Yes| G["Execute recipe"]
    F -->|No| H["Try another applicable rule"]
    G --> I["Generate main.o"]
    H --> J["Report missing rule if none works"]
```

# 🗁 Implicit Pattern Rules

GNU Make has built-in implicit rules for common file transformations.

Examples include:

* C source files to object files.
* C++ source files to object files.
* Lex files to C source files.
* Yacc files to C source files.

For example, GNU Make may already know how to compile a C source file into an object file.

You can inspect built-in rules with:

```bash
make -p
```

To disable built-in implicit rules:

```bash
make -r
```

To disable built-in variables as well:

```bash
make -R
```

These options are useful when you want to understand exactly which rules your Makefile defines and controls.

# 🗁 User-Defined Pattern Rules

You can define custom pattern rules for project-specific workflows.

Example:

```makefile
%.min.js: %.js
 terser $< -o $@
```

If the project contains:

```text
app.js
```

Run:

```bash
make app.min.js
```

GNU Make can execute:

```bash
terser app.js -o app.min.js
```

Another example for converting Markdown files into HTML:

```makefile
%.html: %.md
 pandoc $< -o $@
```

Run:

```bash
make README.html
```

This converts `README.md` into `README.html`, assuming Pandoc is installed.

# 🗁 Pattern Rule Specificity

When multiple pattern rules can build a target, GNU Make uses its implicit rule selection algorithm.

The algorithm considers factors including whether prerequisites exist and the relative specificity of matching patterns.

Example:

```makefile
%.o: %.c
 gcc -O2 -c $< -o $@

build/%.o: src/%.c
 gcc -O0 -g -c $< -o $@
```

For `build/main.o`, the second rule is the more directly applicable rule.

Avoid defining overlapping rules unless their intended selection behavior is clear.

# 🗁 Static Pattern Rules vs Implicit Pattern Rules

Both rule types use `%`, but they serve different purposes.

**Implicit pattern rule:**

```makefile
%.o: %.c
 gcc -c $< -o $@
```

It can apply to any matching target requested by Make.

**Static pattern rule:**

```makefile
OBJECTS := main.o math.o utils.o

$(OBJECTS): %.o: %.c
 gcc -c $< -o $@
```

It applies only to the explicitly listed target set.

| Feature | Implicit pattern rule | Static pattern rule |
|---|---|---|
| Target selection | Any matching target | Explicit target list |
| Syntax | `%.o: %.c` | `targets: %.o: %.c` |
| Reusability | Broad | Restricted to listed targets |
| Typical use | General build transformations | Controlled file groups |

# 🗁 Pattern-Specific Variables

GNU Make allows variables to be assigned to targets matching a pattern.

Example:

```makefile
debug/%.o: CFLAGS = -O0 -g
release/%.o: CFLAGS = -O2

debug/%.o: src/%.c
 gcc $(CFLAGS) -c $< -o $@

release/%.o: src/%.c
 gcc $(CFLAGS) -c $< -o $@
```

This allows different compilation settings for debug and release object files.

Pattern-specific variable assignments are useful when a project has multiple build configurations.

# 🗁 Pattern Rules and Automatic Variables

Pattern rules are commonly used with automatic variables.

| Variable | Meaning |
|---|---|
| `$@` | Current target |
| `$<` | First prerequisite |
| `$^` | All unique prerequisites |
| `$+` | All prerequisites, including duplicates |
| `$?` | Prerequisites newer than the target |
| `$*` | Matched stem |

Example:

```makefile
%.o: %.c config.h
 gcc -c $< -o $@
```

For `main.o`:

* `$@` becomes `main.o`.
* `$<` becomes `main.c`.
* `$^` becomes `main.c config.h`.
* `$*` becomes `main`.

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
 $(CC) $(OBJECTS) -o $@

build/%.o: src/%.c include/config.h
 mkdir -p $(dir $@)
 $(CC) $(CFLAGS) -c $< -o $@

clean:
 rm -rf build
```

Build:

```bash
make
```

Clean:

```bash
make clean
```

The pattern rule compiles every matching source file into the corresponding object file.

# 🗁 Practical Web Project Example

A frontend project may use pattern rules to transform source files.

```makefile
SOURCES := $(wildcard src/*.scss)
OUTPUTS := $(patsubst src/%.scss,dist/%.css,$(SOURCES))

.PHONY: all clean

all: $(OUTPUTS)

dist/%.css: src/%.scss
 mkdir -p dist
 sass $< $@

clean:
 rm -rf dist
```

Run:

```bash
make
```

Make processes the SCSS files and generates corresponding CSS files.

For example:

```text
src/main.scss
```

becomes:

```text
dist/main.css
```

# 🗁 Debugging Pattern Rules

Use the following commands to inspect pattern-rule behavior.

**Show the commands without executing them:**

```bash
make -n main.o
```

**Show detailed implicit-rule search information:**

```bash
make --debug=i main.o
```

**Display the Make database:**

```bash
make -p
```

**Disable built-in implicit rules:**

```bash
make -r main.o
```

**Trace target execution:**

```bash
make --trace main.o
```

These commands help identify which rule Make selects and why a target cannot be generated.

# 🗁 Common Pattern Rule Mistakes

**Incorrect prerequisite pattern**

Incorrect:

```makefile
%.o: source.c
 gcc -c $< -o $@
```

This always refers to `source.c`, rather than a matching source file.

Correct:

```makefile
%.o: %.c
 gcc -c $< -o $@
```

**Forgetting to create the output directory**

Incorrect:

```makefile
build/%.o: src/%.c
 gcc -c $< -o $@
```

If `build/` does not exist, the compiler cannot create the object file.

Correct:

```makefile
build/%.o: src/%.c
 mkdir -p $(dir $@)
 gcc -c $< -o $@
```

**Using an incorrect directory mapping**

A target pattern and prerequisite pattern must correspond to the intended stem.

Check the source and output paths carefully.

**Assuming every generated file is tracked**

A recipe may generate several files, but a traditional pattern rule does not automatically tell Make about every additional output.

Use grouped targets when multiple outputs are produced together.

**Creating overlapping pattern rules**

Several rules may match the same target.

Review the implicit-rule search output and simplify the rules when possible.

# 🗁 Best Practices

* Use pattern rules for repeated file transformations.
* Keep target and prerequisite patterns consistent.
* Use automatic variables instead of hardcoded filenames.
* Create output directories before generating files.
* Avoid unnecessary overlapping pattern rules.
* Use static pattern rules when the target list is known.
* Use grouped targets for outputs generated by one operation.
* Declare generated files as actual targets.
* Use `make --debug=i` when investigating implicit-rule selection.
* Keep compilation flags in variables.
* Test pattern rules with a small example before applying them to a large project.

# 🗁 Practical Exercises

1. Create a pattern rule that compiles `.c` files into `.o` files.
2. Compile three source files using one pattern rule.
3. Create a pattern rule that converts `.scss` files into `.css` files.
4. Generate HTML files from Markdown files.
5. Create an output directory automatically using `$(dir $@)`.
6. Use `$(wildcard)` to collect source files.
7. Use `$(patsubst)` to generate object filenames.
8. Create separate debug and release pattern rules.
9. Create a static pattern rule for a predefined list of object files.
10. Define grouped targets for a source generator that produces two files.
11. Inspect implicit-rule selection using `make --debug=i`.
12. Disable built-in implicit rules and test your custom rules.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `%.o: %.c` | Compile matching C files into object files. |
| `build/%.o: src/%.c` | Map source files to build outputs. |
| `%.html: %.md` | Convert Markdown into HTML. |
| `targets: %.o: %.c` | Static pattern rule. |
| `targets &: prerequisite` | Grouped targets. |
| `$@` | Current target. |
| `$<` | First prerequisite. |
| `$^` | All unique prerequisites. |
| `$*` | Matched stem. |
| `$(dir $@)` | Target directory. |
| `$(wildcard pattern)` | Find matching files. |
| `$(patsubst pattern,replacement,text)` | Transform matching text. |
| `make --debug=i` | Inspect implicit-rule search. |
| `make -r` | Disable built-in implicit rules. |

# 🗁 Conclusion

Pattern rules reduce repetition and make GNU Makefiles easier to scale.

They are particularly useful for compilation, code generation, asset processing, and file conversion.

By combining pattern rules with automatic variables, directory functions, and explicit dependencies, you can build reusable automation for projects of almost any size.
