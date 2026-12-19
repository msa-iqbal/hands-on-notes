# Executable File Extensions

Executable file extensions identify files that contain programs, scripts, compiled binaries, installers, or other instructions that a computer can execute.

Different operating systems use different executable formats and execution mechanisms. Windows commonly uses PE executables, Linux primarily uses ELF binaries, and macOS uses Mach-O binaries.

Understanding executable file extensions helps developers identify program types, manage software installations, troubleshoot execution problems, and recognize potentially dangerous files.

# 🗁 Common Executable File Extensions

| Extension | Platform / Technology | Description |
|---|---|---|
| `.exe` | Windows | Executable application |
| `.com` | DOS / Windows | Legacy executable program |
| `.bat` | Windows | Batch script |
| `.cmd` | Windows | Windows command script |
| `.msi` | Windows | Windows Installer package |
| `.msp` | Windows | Windows Installer patch |
| `.scr` | Windows | Screen saver executable |
| `.dll` | Windows | Dynamic-link library |
| `.sys` | Windows | System driver or kernel component |
| `.ocx` | Windows | ActiveX control |
| `.cpl` | Windows | Control Panel extension |
| `.app` | macOS | Application bundle directory |
| `.dmg` | macOS | Disk image commonly used for software distribution |
| `.pkg` | macOS | Installer package |
| `.command` | macOS | Shell command script |
| `.sh` | Linux / Unix / macOS | Shell script |
| `.run` | Linux | Common installer or executable script filename |
| `.bin` | Linux / Unix | Generic binary file |
| `.elf` | Linux / Unix | Executable and Linkable Format file |
| `.so` | Linux / Unix | Shared object library |
| `.AppImage` | Linux | Portable application distribution format |
| `.deb` | Debian / Ubuntu | Debian binary package |
| `.rpm` | Fedora / RHEL | RPM software package |
| `.jar` | Java | Java archive that may be executable |
| `.class` | Java | Compiled Java bytecode |
| `.py` | Python | Python source script |
| `.pyc` | Python | Compiled Python bytecode |
| `.js` | JavaScript | JavaScript source file |
| `.mjs` | JavaScript | ECMAScript module |
| `.cjs` | JavaScript | CommonJS module |
| `.ps1` | PowerShell | PowerShell script |
| `.psm1` | PowerShell | PowerShell module |
| `.psd1` | PowerShell | PowerShell data or module manifest |
| `.vbs` | Windows Script Host | VBScript file |
| `.wsf` | Windows Script Host | Windows Script File |
| `.hta` | Windows | HTML Application |
| `.wasm` | WebAssembly | WebAssembly binary module |
| `.hex` | Embedded Systems | Intel HEX or similar firmware representation |
| `.uf2` | Embedded Systems | USB Flashing Format firmware file |
| `.srec` | Embedded Systems | Motorola S-record firmware representation |
| `.dfu` | Embedded Systems | Device Firmware Upgrade image |

# 🗁 Windows Executable File Extensions

Windows supports several executable and script formats.

### 🖆 Native Executables

| Extension | Description |
|---|---|
| `.exe` | Standard Windows executable |
| `.com` | Legacy DOS executable format |
| `.scr` | Screen saver executable |
| `.dll` | Dynamic-link library |
| `.sys` | System driver |
| `.ocx` | ActiveX control |
| `.cpl` | Control Panel extension |

Example:

```text
windows-application/
├── application.exe
├── application.dll
├── graphics.dll
├── drivers/
│   └── device.sys
└── plugins/
    └── extension.ocx
```

### 🖆 Windows Scripts

| Extension | Description |
|---|---|
| `.bat` | Batch script |
| `.cmd` | Command script |
| `.ps1` | PowerShell script |
| `.vbs` | VBScript |
| `.wsf` | Windows Script File |
| `.hta` | HTML Application |

Example batch script:

```batch
@echo off

echo Starting application...

mkdir logs

echo Application started successfully.

pause
```

Save the script as:

```text
start-application.bat
```

Example PowerShell script:

```powershell
$LogDirectory = "C:\Application\Logs"

if (-not (Test-Path $LogDirectory)) {
    New-Item -ItemType Directory -Path $LogDirectory
}

Write-Output "Application setup completed."
```

Save the script as:

```text
setup.ps1
```

### 🖆 Windows Installer Files

| Extension | Description |
|---|---|
| `.msi` | Windows Installer database package |
| `.msp` | Windows Installer patch |
| `.mst` | Windows Installer transform |
| `.msix` | Modern Windows application package |
| `.appx` | Windows application package |
| `.appxbundle` | Bundle containing Windows application packages |
| `.msixbundle` | Bundle containing MSIX packages |

**Important:** An installer package is not necessarily a directly executable program. Windows Installer, App Installer, or the corresponding deployment mechanism processes these packages.

# 🗁 Linux Executable File Extensions

Linux does not require a specific filename extension for executable files. Execution depends on file permissions, file format, interpreter directives, and system configuration.

| Extension | Description |
|---|---|
| `.sh` | Shell script |
| `.bash` | Bash script |
| `.zsh` | Zsh script |
| `.py` | Python script |
| `.pl` | Perl script |
| `.rb` | Ruby script |
| `.run` | Common installer filename |
| `.bin` | Generic binary executable filename |
| `.elf` | ELF executable or object file |
| `.so` | Shared library |
| `.AppImage` | Portable Linux application |
| `.deb` | Debian software package |
| `.rpm` | RPM software package |

### 🖆 ELF Executables

ELF stands for Executable and Linkable Format.

It is the standard binary format used by Linux and several Unix-like systems.

Common ELF file types include:

| ELF Type | Description |
|---|---|
| `ET_EXEC` | Traditional executable file |
| `ET_DYN` | Shared object or position-independent executable |
| `ET_REL` | Relocatable object file |
| `ET_CORE` | Core dump file |

Inspect an ELF file:

```bash
# Identify the file type
file application

# Display ELF header information
readelf -h application

# Display shared library dependencies
ldd application

# Display executable permissions
ls -l application
```

**Important:** `ldd` should not be used casually on untrusted executables because some implementations or unusual binary configurations may execute code while resolving dependencies. For untrusted files, prefer static inspection tools such as `readelf` or `objdump`.

### 🖆 Linux Executable Permissions

Linux uses permission bits to determine whether a file can be executed by a user.

```bash
# Add executable permission
chmod +x application.sh

# Execute a shell script
./application.sh

# Execute a binary
./application

# Remove executable permission
chmod -x application.sh

# Display file permissions
ls -l application
```

Example permissions:

```text
-rwxr-xr-x
```

Meaning:

| Permission | Owner | Group | Others |
|---|---|---|---|
| Read | Yes | Yes | Yes |
| Write | Yes | No | No |
| Execute | Yes | Yes | Yes |

# 🗁 macOS Executable File Extensions

macOS uses Mach-O as its native executable and object-file format.

| Extension | Description |
|---|---|
| `.app` | Application bundle |
| `.dylib` | Dynamic library |
| `.bundle` | Loadable bundle |
| `.command` | Shell command script |
| `.sh` | Shell script |
| `.pkg` | Installer package |
| `.dmg` | Disk image |
| `.framework` | Framework bundle |
| `.kext` | Legacy kernel extension bundle |

Example application structure:

```text
MyApplication.app/
└── Contents/
    ├── Info.plist
    ├── MacOS/
    │   └── MyApplication
    ├── Resources/
    │   ├── icon.icns
    │   └── configuration.json
    └── Frameworks/
        └── Library.dylib
```

An `.app` file is generally a directory bundle presented by Finder as a single application.

Useful macOS commands:

```bash
# Identify file format
file /Applications/MyApplication.app/Contents/MacOS/MyApplication

# Display Mach-O information
otool -hv /Applications/MyApplication.app/Contents/MacOS/MyApplication

# Inspect dynamic library dependencies
otool -L /Applications/MyApplication.app/Contents/MacOS/MyApplication

# Inspect executable permissions
ls -l /Applications/MyApplication.app/Contents/MacOS/
```

# 🗁 Java Executable and Bytecode Files

Java applications typically run on the Java Virtual Machine (JVM).

| Extension | Description |
|---|---|
| `.java` | Java source code |
| `.class` | Compiled Java bytecode |
| `.jar` | Java Archive |
| `.war` | Web Application Archive |
| `.ear` | Enterprise Application Archive |
| `.jmod` | Java module package |
| `.jimage` | Java runtime image file |

### 🖆 Java Compilation Workflow

```mermaid
flowchart TD
    A["Java Source File (.java)"] --> B["Java Compiler (javac)"]
    B --> C["Bytecode File (.class)"]
    C --> D["Java Virtual Machine"]
    D --> E["Program Execution"]
```

Example:

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

Save as:

```text
HelloWorld.java
```

Compile and execute:

```bash
# Compile Java source
javac HelloWorld.java

# Execute compiled bytecode
java HelloWorld
```

Create an executable JAR:

```bash
# Create a JAR with an entry point
jar --create \
    --file application.jar \
    --main-class HelloWorld \
    HelloWorld.class

# Execute the JAR
java -jar application.jar
```

**Important:** A `.jar` file is an archive that may contain executable Java bytecode. It requires a suitable Java runtime and an appropriate entry point to run using `java -jar`.

# 🗁 Python Executable and Bytecode Files

Python programs are commonly distributed as source scripts or packaged applications.

| Extension | Description |
|---|---|
| `.py` | Python source code |
| `.pyc` | Compiled Python bytecode |
| `.pyo` | Historical optimized bytecode extension |
| `.pyw` | Windows Python script without a console window |
| `.pyd` | Windows Python extension module |
| `.whl` | Python wheel distribution package |
| `.exe` | Packaged Windows Python application |

Example:

```python
def main():
    print("Hello from Python")

if __name__ == "__main__":
    main()
```

Save as:

```text
application.py
```

Execute:

```bash
python application.py
```

Compile Python bytecode:

```bash
python -m py_compile application.py
```

Python bytecode is generally stored in a `__pycache__` directory:

```text
project/
├── application.py
└── __pycache__/
    └── application.cpython-*.pyc
```

**Important:**

* `.pyc` files are implementation-specific bytecode, not standalone native executables.
* `.pyd` files are native extension modules for Python on Windows.
* `.whl` files are installable distribution archives, not directly executable applications.
* Tools such as PyInstaller can package Python applications into platform-specific executables.

# 🗁 JavaScript and Node.js Executable Files

JavaScript source files are executed by compatible JavaScript runtimes and environments.

| Extension | Description |
|---|---|
| `.js` | JavaScript source file |
| `.mjs` | ECMAScript module |
| `.cjs` | CommonJS module |
| `.node` | Native Node.js addon |
| `.wasm` | WebAssembly module |

Example:

```javascript
console.log("Hello from Node.js");
```

Save as:

```text
application.js
```

Execute:

```bash
node application.js
```

Node.js module examples:

```text
project/
├── package.json
├── index.js
├── app.mjs
├── legacy.cjs
└── native-addon.node
```

**Important:** `.js`, `.mjs`, and `.cjs` are source-code formats. Their execution depends on the runtime and module system. A `.node` file is a native addon loaded by Node.js rather than a typical standalone executable.

# 🗁 Shell and Command Script Extensions

Shell scripts automate commands and system administration tasks.

| Extension | Environment | Description |
|---|---|---|
| `.sh` | POSIX-compatible shells | Shell script |
| `.bash` | Bash | Bash-specific script |
| `.zsh` | Zsh | Zsh-specific script |
| `.fish` | Fish | Fish shell script |
| `.bat` | Windows | Batch script |
| `.cmd` | Windows | Command script |
| `.ps1` | PowerShell | PowerShell script |
| `.command` | macOS | Command script commonly launched through Finder |

Example Bash script:

```bash
#!/usr/bin/env bash

set -euo pipefail

echo "Starting system maintenance..."

mkdir -p logs

date >> logs/maintenance.log

echo "Maintenance completed."
```

Save as:

```text
maintenance.sh
```

Execute:

```bash
chmod +x maintenance.sh
./maintenance.sh
```

The first line is called a shebang. It identifies the interpreter used when the script is executed directly by a compatible system.

# 🗁 WebAssembly Executable Files

WebAssembly is a portable binary instruction format designed for execution in compatible runtimes.

| Extension | Description |
|---|---|
| `.wasm` | WebAssembly binary module |
| `.wat` | WebAssembly text representation |
| `.wast` | Historical or tool-specific WebAssembly text format |

Typical workflow:

```mermaid
flowchart TD
    A["C / C++ / Rust Source"] --> B["Compiler"]
    B --> C["WebAssembly Module (.wasm)"]
    C --> D["WebAssembly Runtime"]
    D --> E["Execution"]
```

Example JavaScript integration:

```javascript
async function loadWasm() {
    const response = await fetch("/module.wasm");

    const result = await WebAssembly.instantiateStreaming(
        response,
        {}
    );

    console.log(result.instance.exports);
}

loadWasm();
```

**Important:**

* `.wasm` contains WebAssembly bytecode.
* `.wat` contains a human-readable text representation.
* A WebAssembly module requires a compatible runtime or browser environment.
* Browser loading requires the server to provide an appropriate WebAssembly MIME type, commonly `application/wasm`.

# 🗁 Embedded Systems and Firmware Executables

Embedded systems use specialized executable and firmware file formats.

| Extension | Description |
|---|---|
| `.elf` | ELF executable or firmware image |
| `.bin` | Raw binary firmware image |
| `.hex` | Intel HEX or another hexadecimal firmware representation |
| `.uf2` | USB Flashing Format firmware file |
| `.axf` | ARM executable image or toolchain-specific output |
| `.out` | Generic executable output or toolchain-specific file |
| `.srec` | Motorola S-record firmware representation |
| `.mot` | Common Motorola S-record filename extension |
| `.dfu` | Device Firmware Upgrade package or image |

Example firmware project:

```text
firmware/
├── source/
│   ├── main.c
│   └── drivers.c
├── build/
│   ├── firmware.elf
│   ├── firmware.bin
│   ├── firmware.hex
│   └── firmware.map
└── bootloader/
    └── bootloader.bin
```

**Important:**

* `.elf` may contain executable code, symbols, and debugging information.
* `.bin` usually contains raw binary data without the metadata found in ELF.
* `.hex` commonly represents firmware addresses and data in a textual hexadecimal format.
* `.uf2` is designed for convenient firmware transfer to supported devices.
* Firmware compatibility depends on the target processor, memory layout, bootloader, and device configuration.

# 🗁 Executable File Formats

File extensions are not the same as executable file formats. A format defines the internal structure of the file, while an extension is part of its filename.

| Format | Operating System / Platform | Description |
|---|---|---|
| PE | Windows | Portable Executable format |
| ELF | Linux / Unix-like systems | Executable and Linkable Format |
| Mach-O | macOS / Apple platforms | Native executable and object format |
| COFF | Windows / Development Toolchains | Common Object File Format |
| WASM | WebAssembly | WebAssembly binary format |
| Java Class | JVM | Java bytecode format |
| .NET Assembly | .NET | Managed executable or library assembly |
| Intel HEX | Embedded Systems | Text-based firmware representation |
| Motorola S-record | Embedded Systems | Text-based firmware representation |

### 🖆 PE Format

PE stands for Portable Executable.

Common Windows PE file types include:

* `.exe`
* `.dll`
* `.sys`
* `.ocx`

PE files commonly begin with an `MZ` DOS header, which points to the PE signature.

### 🖆 ELF Format

ELF stands for Executable and Linkable Format.

It is commonly used for:

* Linux applications.
* Shared libraries.
* Object files.
* Core dumps.
* Embedded firmware.

### 🖆 Mach-O Format

Mach-O is the native executable format used by macOS and other Apple operating systems.

It supports executable files, shared libraries, object files, and universal binaries containing multiple architectures.

# 🗁 Static and Dynamic Linking

Executable programs may depend on libraries to provide functionality.

### 🖆 Static Linking

Static linking incorporates required library code into the executable during the linking process.

```mermaid
flowchart TD
    A["Application Source"] --> C["Compiler and Linker"]
    B["Static Libraries"] --> C
    C --> D["Executable"]
    D --> E["Execution"]
```

Characteristics:

* Dependencies are incorporated into the executable.
* The executable may be larger.
* Runtime dependency requirements are reduced.
* Updating a linked library generally requires rebuilding or redistributing the executable.

### 🖆 Dynamic Linking

Dynamic linking loads shared libraries at runtime or through the operating system's loader.

```mermaid
flowchart TD
    A["Application Source"] --> C["Compiler and Linker"]
    B["Shared Library References"] --> C
    C --> D["Executable"]
    D --> E["Runtime Loader"]
    F["Shared Libraries"] --> E
    E --> G["Execution"]
```

Common shared library extensions:

| Platform | Extension |
|---|---|
| Windows | `.dll` |
| Linux | `.so` |
| macOS | `.dylib` |
| macOS | `.framework` |

Dynamic linking can reduce duplicated library code across applications, but requires compatible runtime dependencies.

# 🗁 File Extensions vs Execution Permissions

An executable-looking extension does not guarantee that a file can run.

| Operating System | Execution Mechanism |
|---|---|
| Windows | Recognized executable formats, file associations, and execution mechanisms |
| Linux | Execute permissions, executable formats, interpreters, and system policy |
| macOS | Executable formats, permissions, code-signing policies, and system security controls |

Examples:

| File | Executable? | Explanation |
|---|---|---|
| `program.exe` | Usually | Windows executable if valid and compatible |
| `script.sh` | Depends | Requires suitable interpreter and execution permission for direct execution |
| `script.py` | Depends | Requires a Python interpreter or executable launcher |
| `library.dll` | Not normally standalone | Dynamic library loaded by compatible programs |
| `application.jar` | Depends | Requires a Java runtime and suitable entry point |
| `database.db` | No | Database file, not a program |
| `module.wasm` | Depends | Requires a compatible WebAssembly runtime |
| `program.bin` | Depends | Generic filename; actual content determines its purpose |

# 🗁 Identifying Executable File Types

Use operating-system tools to inspect file formats and metadata.

### 🖆 Linux

```bash
# Identify file type
file application

# Inspect ELF header
readelf -h application

# Display ELF sections
readelf -S application

# Display executable symbols
nm application

# Inspect binary headers and sections
objdump -f application

# Check executable permissions
stat application
```

### 🖆 Windows PowerShell

```powershell
# Display file information
Get-Item .\application.exe

# Display file size
(Get-Item .\application.exe).Length

# Calculate SHA-256 hash
Get-FileHash .\application.exe -Algorithm SHA256

# Display executable signature information
Get-AuthenticodeSignature .\application.exe
```

### 🖆 macOS

```bash
# Identify file type
file application

# Inspect Mach-O headers
otool -hv application

# Inspect linked libraries
otool -L application

# Display code-signing information
codesign -dv --verbose=2 application
```

# 🗁 Common Executable File Problems

### 🖆 Permission Denied

Linux may reject execution if the user does not have appropriate permissions.

```bash
chmod +x application.sh
./application.sh
```

### 🖆 Missing Interpreter

A shell script may fail when its shebang references an unavailable interpreter.

```bash
# Check available Bash executable
command -v bash

# Execute explicitly with Bash
bash application.sh
```

### 🖆 Missing Shared Libraries

A dynamically linked application may fail because required libraries are unavailable.

```bash
# Inspect ELF dependencies
readelf -d application

# Inspect shared library resolution
ldd application
```

### 🖆 Architecture Mismatch

An executable compiled for a different processor architecture may not run natively.

```bash
# Linux
uname -m
file application

# macOS
uname -m
file application
```

Windows PowerShell:

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object OSArchitecture
```

### 🖆 Windows Script Execution Policy

PowerShell execution policies may restrict script execution.

```powershell
# Display effective execution policies
Get-ExecutionPolicy -List

# Execute a script using the current PowerShell session policy
.\setup.ps1
```

Execution policy behavior depends on system configuration and policy precedence.

### 🖆 Corrupted Executable

A damaged or incomplete executable may fail to load.

Useful checks include:

```bash
# Linux
file application
sha256sum application
```

Windows PowerShell:

```powershell
Get-FileHash .\application.exe -Algorithm SHA256
```

Compare the calculated checksum with a trusted checksum supplied by the software publisher.

# 🗁 Executable File Security Best Practices

* **Verify the source:** Download executables from official websites, trusted package repositories, or approved software distribution systems.
* **Validate digital signatures:** Check Authenticode signatures on Windows and code signatures on macOS where applicable.
* **Verify checksums:** Compare SHA-256 hashes against trusted publisher-provided values.
* **Use least privilege:** Run applications with only the permissions they require.
* **Avoid unnecessary administrator access:** Do not execute ordinary applications with elevated privileges without a valid operational reason.
* **Inspect scripts:** Review shell, PowerShell, batch, and Python scripts before execution.
* **Maintain endpoint protection:** Keep operating-system security updates and endpoint protection tools current.
* **Restrict execution locations:** Apply suitable access controls to directories where executable files are stored.
* **Use application control:** Apply platform-supported application allowlisting or execution control where appropriate.
* **Protect software supply chains:** Verify dependencies, package integrity, build provenance, and release artifacts.
* **Monitor executable changes:** Track unexpected modifications to system binaries and application directories.
* **Handle untrusted files safely:** Use appropriate isolated environments when analyzing unknown executable files.

# 🗁 Executable File Extension Quick Reference

| Extension | Platform | File Type |
|---|---|---|
| `.exe` | Windows | Executable |
| `.com` | DOS / Windows | Executable |
| `.bat` | Windows | Batch Script |
| `.cmd` | Windows | Command Script |
| `.msi` | Windows | Installer Package |
| `.msp` | Windows | Installer Patch |
| `.msix` | Windows | Application Package |
| `.dll` | Windows | Dynamic Library |
| `.sys` | Windows | System Driver |
| `.scr` | Windows | Screen Saver Executable |
| `.ps1` | Windows / PowerShell | Script |
| `.vbs` | Windows | VBScript |
| `.app` | macOS | Application Bundle |
| `.dylib` | macOS | Dynamic Library |
| `.pkg` | macOS | Installer Package |
| `.command` | macOS | Shell Script |
| `.sh` | Linux / Unix | Shell Script |
| `.bash` | Linux / Unix | Bash Script |
| `.run` | Linux | Common Installer Filename |
| `.bin` | Multiple Platforms | Generic Binary |
| `.elf` | Linux / Embedded | Executable Format |
| `.so` | Linux / Unix | Shared Library |
| `.AppImage` | Linux | Portable Application |
| `.deb` | Debian / Ubuntu | Software Package |
| `.rpm` | Fedora / RHEL | Software Package |
| `.java` | Java | Source Code |
| `.class` | Java | Bytecode |
| `.jar` | Java | Java Archive |
| `.py` | Python | Source Code |
| `.pyc` | Python | Bytecode |
| `.pyd` | Python / Windows | Extension Module |
| `.js` | JavaScript | Source Code |
| `.mjs` | JavaScript | ECMAScript Module |
| `.cjs` | JavaScript | CommonJS Module |
| `.node` | Node.js | Native Addon |
| `.wasm` | WebAssembly | Binary Module |
| `.wat` | WebAssembly | Text Module |
| `.hex` | Embedded Systems | Firmware Representation |
| `.uf2` | Embedded Systems | Firmware Image |
| `.srec` | Embedded Systems | Firmware Representation |
| `.dfu` | Embedded Systems | Firmware Image |

# 🗁 Key Takeaways

* Executable extensions identify common program, script, installer, and library files.
* Windows commonly uses `.exe`, `.dll`, `.bat`, `.cmd`, and `.msi`.
* Linux uses ELF binaries and executable scripts; filename extensions are not required for execution.
* macOS uses Mach-O binaries and application bundles.
* Java applications commonly use `.class` and `.jar` files.
* Python applications commonly use `.py` source files and may be packaged into native executables.
* JavaScript applications execute through compatible runtimes such as Node.js or browsers.
* WebAssembly uses `.wasm` binary modules.
* Embedded systems commonly use `.elf`, `.bin`, `.hex`, and `.uf2` firmware files.
* A file extension alone does not establish the actual file format or whether a file is executable.
* Digital signatures, checksums, permissions, and trusted software sources are important parts of executable file management.
