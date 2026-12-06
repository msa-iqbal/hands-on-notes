# Java Environment

Java is a high-level, class-based, object-oriented programming language designed to be portable across different operating systems and hardware architectures.

Java applications run on the Java Virtual Machine (JVM), which executes compiled Java bytecode. The Java Development Kit (JDK) provides the compiler, runtime tools, debugging utilities, and other components required for Java development.

Understanding the Java environment is essential for configuring the JDK, managing Java versions, setting environment variables, compiling applications, managing dependencies, and building reliable Java projects.

# 🗁 Java Environment Overview

A typical Java development environment consists of:

| Component | Description |
|---|---|
| JDK | Java Development Kit |
| JRE | Java Runtime Environment concept and runtime components |
| JVM | Java Virtual Machine |
| `javac` | Java compiler |
| `java` | Java application launcher |
| `jshell` | Interactive Java shell |
| `jar` | Java archive utility |
| `javadoc` | API documentation generator |
| `jdb` | Java debugger |
| Maven | Java build and dependency management tool |
| Gradle | Build automation tool |
| `JAVA_HOME` | Common environment variable identifying the JDK installation |
| `CLASSPATH` | Class and resource search path |
| `module-info.java` | Java module declaration |
| `pom.xml` | Maven project configuration |
| `build.gradle` | Gradle project configuration |

# 🗁 Understanding JDK, JRE, and JVM

These three terms describe different parts of the Java platform.

### 🖆 Java Development Kit (JDK)

The JDK provides tools required to develop, compile, debug, and run Java applications.

Common components include:

* Java compiler (`javac`).
* Java launcher (`java`).
* Java debugger (`jdb`).
* Java archive tool (`jar`).
* Documentation generator (`javadoc`).
* Java runtime components.
* Other development utilities.

### 🖆 Java Runtime Environment (JRE)

The JRE traditionally refers to the runtime components required to execute Java applications, including the JVM and supporting libraries.

Modern Java distributions commonly provide a JDK without requiring a separate JRE installation. Custom runtime images can also be created using tools such as `jlink`.

### 🖆 Java Virtual Machine (JVM)

The JVM executes Java bytecode and provides runtime services such as:

* Class loading.
* Bytecode verification.
* Memory management.
* Garbage collection.
* Runtime execution.
* Just-in-time compilation.
* Thread management.

### 🖆 Java Execution Architecture

```mermaid
flowchart TD
    A["Java Source Code (.java)"] --> B["Java Compiler (javac)"]
    B --> C["Java Bytecode (.class)"]
    C --> D["Java Virtual Machine (JVM)"]
    D --> E["Machine Instructions"]
    F["JDK"] --> B
    F --> D
    D --> G["Java Runtime Libraries"]
```

Java bytecode allows the same compiled application to run on compatible JVM implementations across different operating systems.

# 🗁 Checking Java Installation

Check whether Java is installed:

```bash
java --version
```

Display the Java compiler version:

```bash
javac --version
```

Check the Java executable location on Linux and macOS:

```bash
which java
which javac
```

On Windows PowerShell:

```powershell
Get-Command java
Get-Command javac
```

Display the resolved Java executable path:

```bash
java -XshowSettings:properties -version
```

Inspect the Java installation directory:

```bash
java -XshowSettings:properties -version 2>&1 | grep "java.home"
```

On Windows PowerShell:

```powershell
java -XshowSettings:properties -version 2>&1 |
    Select-String "java.home"
```

Display the Java runtime version:

```bash
java -version
```

Display detailed Java runtime properties:

```bash
jshell
```

Inside JShell:

```java
System.getProperty("java.version");
System.getProperty("java.home");
System.getProperty("os.name");
System.getProperty("os.arch");
```

Exit JShell:

```java
/exit
```

# 🗁 Installing Java JDK

Java can be installed using official distributions, operating-system package managers, or version managers.

Common JDK distributions include:

| Distribution | Provider | Description |
|---|---|---|
| Oracle JDK | Oracle | Oracle's Java Development Kit |
| OpenJDK | OpenJDK community | Open-source Java platform implementation |
| Eclipse Temurin | Eclipse Adoptium | OpenJDK-based distribution |
| Amazon Corretto | Amazon | OpenJDK distribution maintained by Amazon |
| Azul Zulu | Azul | OpenJDK-based distribution |
| Microsoft Build of OpenJDK | Microsoft | OpenJDK distribution maintained by Microsoft |

Official resources:

* OpenJDK: <https://openjdk.org/>
* Oracle Java: <https://www.oracle.com/java/>
* Eclipse Temurin: <https://adoptium.net/>
* Amazon Corretto: <https://aws.amazon.com/corretto/>
* Azul Zulu: <https://www.azul.com/downloads/>
* Microsoft OpenJDK: <https://learn.microsoft.com/java/openjdk/>

### 🖆 Linux Installation

On Debian and Ubuntu:

```bash
sudo apt update
sudo apt install openjdk-21-jdk
```

Check the installation:

```bash
java --version
javac --version
```

List available Java alternatives:

```bash
update-java-alternatives --list
```

Select the default Java installation:

```bash
sudo update-alternatives --config java
```

Select the compiler:

```bash
sudo update-alternatives --config javac
```

Package names and available Java versions depend on the Linux distribution and its configured repositories.

### 🖆 macOS Installation

Using Homebrew:

```bash
brew install openjdk@21
```

Check the installation:

```bash
java --version
javac --version
```

Inspect installed JDKs:

```bash
/usr/libexec/java_home -V
```

Display the selected JDK home:

```bash
/usr/libexec/java_home
```

Set the Java 21 home for the current shell session:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
```

### 🖆 Windows Installation

Using Windows Package Manager:

```powershell
winget install EclipseAdoptium.Temurin.21.JDK
```

Check the installation:

```powershell
java --version
javac --version
```

Display the Java executable location:

```powershell
where.exe java
where.exe javac
```

Multiple JDK distributions and versions can coexist on the same Windows machine.

# 🗁 Java Version Management

Different projects may require different Java versions. Version management tools make it easier to switch between installed JDKs.

Common tools include:

| Tool | Platform | Description |
|---|---|---|
| SDKMAN! | Linux and macOS | Manages multiple SDK versions |
| jEnv | Linux and macOS | Java version management |
| Jabba | Cross-platform | Java version manager |
| asdf | Cross-platform | Multi-language version management |
| mise | Cross-platform | Runtime and tool version management |

### 🖆 Using SDKMAN

Official documentation:

<https://sdkman.io/>

Install SDKMAN! according to its official instructions.

Display the SDKMAN! version:

```bash
sdk version
```

List available Java distributions:

```bash
sdk list java
```

Install a specific Java version:

```bash
sdk install java 21.0.5-tem
```

The identifier is an example; available identifiers change as distributions are released.

Display installed Java versions:

```bash
sdk list java | grep installed
```

Switch to a Java version:

```bash
sdk use java 21.0.5-tem
```

Set the default Java version:

```bash
sdk default java 21.0.5-tem
```

Display the active Java version:

```bash
sdk current java
```

Remove an installed version:

```bash
sdk uninstall java 21.0.5-tem
```

### 🖆 Using jEnv

Official documentation:

<https://www.jenv.be/>

Initialize jEnv according to its installation instructions.

Add a JDK installation:

```bash
jenv add /path/to/jdk
```

List available versions:

```bash
jenv versions
```

Set the global Java version:

```bash
jenv global 21
```

Set a project-specific version:

```bash
jenv local 21
```

Display the active version:

```bash
jenv version
```

jEnv selects among existing JDK installations; it does not normally install JDK distributions itself.

# 🗁 JAVA_HOME Configuration

`JAVA_HOME` identifies the Java Development Kit installation directory.

Check the variable on Linux and macOS:

```bash
echo "$JAVA_HOME"
```

Check it on Windows PowerShell:

```powershell
$env:JAVA_HOME
```

### 🖆 Configure JAVA_HOME on Linux

Find the Java executable:

```bash
readlink -f "$(which java)"
```

A typical JDK installation may be located under:

```text
/usr/lib/jvm/
```

Set JAVA_HOME temporarily:

```bash
export JAVA_HOME="/usr/lib/jvm/java-21-openjdk-amd64"
```

Add Java binaries to PATH:

```bash
export PATH="$JAVA_HOME/bin:$PATH"
```

For persistent configuration, add these lines to the appropriate shell configuration file, such as `~/.bashrc` or `~/.zshrc`.

### 🖆 Configure JAVA_HOME on macOS

Use the macOS Java installation utility:

```bash
/usr/libexec/java_home -V
```

Set JAVA_HOME:

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
```

Update PATH:

```bash
export PATH="$JAVA_HOME/bin:$PATH"
```

For persistent configuration, add the commands to the appropriate login-shell configuration file, commonly `~/.zprofile`.

### 🖆 Configure JAVA_HOME on Windows

Open PowerShell as an administrator when modifying system-wide environment variables.

Set JAVA_HOME for the current user:

```powershell
[Environment]::SetEnvironmentVariable(
    "JAVA_HOME",
    "C:\Program Files\Eclipse Adoptium\jdk-21",
    "User"
)
```

Add Java to the user PATH:

```powershell
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")

$javaBin = "%JAVA_HOME%\bin"

if ($userPath -notlike "*%JAVA_HOME%\bin*") {
    [Environment]::SetEnvironmentVariable(
        "Path",
        "$userPath;$javaBin",
        "User"
    )
}
```

Open a new terminal session to load the updated environment.

Verify:

```powershell
$env:JAVA_HOME
java --version
javac --version
```

The installation path must match the actual JDK installation directory.

# 🗁 PATH Configuration

`PATH` allows the operating system to locate Java executable commands.

The Java binary directory is normally:

```text
$JAVA_HOME/bin
```

Linux and macOS:

```bash
export PATH="$JAVA_HOME/bin:$PATH"
```

Windows PowerShell:

```powershell
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
```

Check command resolution:

Linux and macOS:

```bash
command -v java
command -v javac
```

Windows:

```powershell
where.exe java
where.exe javac
```

Display Java executables:

```bash
java -version
javac -version
```

**Important:** Avoid overwriting the existing PATH. Preserve existing directories when adding Java binaries.

# 🗁 Java Environment Variables

Java uses several environment variables to configure runtime behavior, development tools, class loading, and memory settings.

| Variable | Description |
|---|---|
| `JAVA_HOME` | JDK installation directory |
| `PATH` | Executable search directories |
| `CLASSPATH` | Default class and resource search path |
| `JDK_JAVA_OPTIONS` | Options prepended to Java launcher commands |
| `JAVA_TOOL_OPTIONS` | Options passed to JVM creation |
| `_JAVA_OPTIONS` | Implementation-specific JVM options recognized by some JVMs |
| `MAVEN_HOME` | Maven installation directory in some configurations |
| `GRADLE_USER_HOME` | Gradle user data and cache directory |

Display environment variables:

Linux and macOS:

```bash
env
```

Windows PowerShell:

```powershell
Get-ChildItem Env:
```

Display Java-related variables:

Linux and macOS:

```bash
echo "$JAVA_HOME"
echo "$CLASSPATH"
echo "$PATH"
```

Windows PowerShell:

```powershell
$env:JAVA_HOME
$env:CLASSPATH
$env:Path
```

# 🗁 CLASSPATH Configuration

`CLASSPATH` identifies locations where Java searches for classes and resources when no explicit classpath is provided.

It can contain:

* Directories containing compiled `.class` files.
* JAR files.
* Other supported classpath entries.

Display the current CLASSPATH:

```bash
echo "$CLASSPATH"
```

Set it temporarily on Linux and macOS:

```bash
export CLASSPATH=".:lib/*"
```

Set it temporarily on Windows PowerShell:

```powershell
$env:CLASSPATH = ".;lib\*"
```

Compile a Java application using an explicit classpath:

```bash
javac -cp "lib/*" src/Main.java
```

Run the application:

```bash
java -cp "lib/*:src" Main
```

On Windows, use semicolons as classpath separators:

```powershell
java -cp "lib/*;src" Main
```

For modular applications, use the module path and appropriate module options rather than relying exclusively on the traditional classpath.

**Best practice:** Prefer explicit `-cp` or `--class-path` arguments and build-tool configuration over globally setting `CLASSPATH`.

# 🗁 Java Source Compilation and Execution

Java source files use the `.java` extension.

Example `Main.java`:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

Compile the source file:

```bash
javac Main.java
```

The compiler generates:

```text
Main.class
```

Run the compiled class:

```bash
java Main
```

Output:

```text
Hello, Java!
```

### 🖆 Compile and Run in One Command

For Java versions supporting source-file mode:

```bash
java Main.java
```

This launches a source file without requiring a separate manual compilation command.

### 🖆 Compile Multiple Files

```bash
javac Main.java User.java Database.java
```

Run the main class:

```bash
java Main
```

### 🖆 Specify an Output Directory

```bash
mkdir -p out
javac -d out src/Main.java
```

Run using the output directory as the classpath:

```bash
java -cp out Main
```

### 🖆 Compile with a Specific Java Release

```bash
javac --release 21 -d out src/Main.java
```

The `--release` option selects the language rules, class-file target, and documented platform APIs for the specified Java release, subject to the compiler's supported releases.

# 🗁 Java REPL with JShell

JShell is an interactive Java shell introduced in Java 9.

Check JShell:

```bash
jshell --version
```

Start JShell:

```bash
jshell
```

Execute Java statements:

```java
int a = 10;
int b = 20;

System.out.println(a + b);
```

Define a method:

```java
int square(int number) {
    return number * number;
}

square(5);
```

Import a package:

```java
import java.util.ArrayList;
```

Create a collection:

```java
var names = new ArrayList<String>();

names.add("Alice");
names.add("Bob");

System.out.println(names);
```

Display JShell commands:

```java
/help
```

Exit:

```java
/exit
```

JShell is useful for testing expressions, exploring APIs, and learning Java without creating a complete project.

# 🗁 Maven Build Tool

Apache Maven is a build automation and dependency management tool commonly used in Java projects.

Official documentation:

<https://maven.apache.org/>

Check Maven:

```bash
mvn --version
```

Create a project:

```bash
mvn archetype:generate \
    -DgroupId=com.example \
    -DartifactId=my-app \
    -DarchetypeArtifactId=maven-archetype-quickstart \
    -DinteractiveMode=false
```

Move into the project:

```bash
cd my-app
```

Compile the project:

```bash
mvn compile
```

Run tests:

```bash
mvn test
```

Package the application:

```bash
mvn package
```

Install the artifact into the local Maven repository:

```bash
mvn install
```

Clean generated build files:

```bash
mvn clean
```

Clean and package:

```bash
mvn clean package
```

Display Maven project information:

```bash
mvn help:effective-pom
```

### 🖆 Maven Project Structure

```text
my-app/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/
    │   │       └── example/
    │   │           └── App.java
    │   └── resources/
    └── test/
        ├── java/
        └── resources/
```

Important directories:

| Directory | Purpose |
|---|---|
| `src/main/java` | Application source code |
| `src/main/resources` | Application resources |
| `src/test/java` | Test source code |
| `src/test/resources` | Test resources |
| `target` | Generated build output |

### 🖆 Maven Dependencies

Example `pom.xml`:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.11.4</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

The dependency version is an example. Use a version compatible with the project and its other dependencies.

# 🗁 Gradle Build Tool

Gradle is a flexible build automation tool used for Java, Kotlin, Android, and other software projects.

Official documentation:

<https://gradle.org/>

Check Gradle:

```bash
gradle --version
```

Initialize a Java project:

```bash
gradle init --type java-application
```

Build the project:

```bash
gradle build
```

Run tests:

```bash
gradle test
```

Execute the application when the application plugin is configured:

```bash
gradle run
```

Clean generated files:

```bash
gradle clean
```

List available tasks:

```bash
gradle tasks
```

### 🖆 Gradle Wrapper

The Gradle Wrapper allows a project to use a declared Gradle version without requiring a separately installed Gradle distribution.

Initialize or generate the wrapper:

```bash
gradle wrapper
```

Run the build on Linux and macOS:

```bash
./gradlew build
```

Run the build on Windows:

```powershell
.\gradlew.bat build
```

Run tests:

```bash
./gradlew test
```

Clean the build:

```bash
./gradlew clean
```

### 🖆 Gradle Project Structure

```text
my-app/
├── gradle/
│   └── wrapper/
├── gradlew
├── gradlew.bat
├── settings.gradle
├── build.gradle
└── src/
    ├── main/
    │   ├── java/
    │   └── resources/
    └── test/
        ├── java/
        └── resources/
```

# 🗁 Java Project Configuration

A typical Java project may use the following structure:

```text
my-java-project/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
│       ├── java/
│       └── resources/
├── build/
├── .gitignore
├── .editorconfig
├── pom.xml
└── README.md
```

For a Maven project, generated files are usually placed in `target/`.

For a Gradle project, generated files are usually placed in `build/`.

Example `.gitignore`:

```gitignore
# Compiled Java files
*.class

# Build output
target/
build/
out/

# IDE files
.idea/
.vscode/
*.iml

# Logs
*.log

# Operating system files
.DS_Store
Thumbs.db
```

# 🗁 Java Modules

The Java Platform Module System was introduced in Java 9.

A module declares which packages it exposes and which other modules it requires.

Example `module-info.java`:

```java
module com.example.app {
    requires java.sql;

    exports com.example.app;
}
```

Compile a modular project:

```bash
javac -d out \
    --module-source-path src \
    -m com.example.app
```

Run a modular application:

```bash
java --module-path out \
    --module com.example.app/com.example.app.Main
```

Important module concepts:

| Keyword | Purpose |
|---|---|
| `module` | Declares a module |
| `requires` | Declares a module dependency |
| `exports` | Exposes a package to other modules |
| `opens` | Allows reflective access to a package |
| `uses` | Declares a service dependency |
| `provides` | Declares a service implementation |

Modules provide stronger encapsulation and explicit dependency relationships than the traditional classpath.

# 🗁 Java Runtime Configuration

The Java launcher supports options for configuring the JVM.

Display available options:

```bash
java --help
```

Display additional VM options:

```bash
java -X
```

Display detailed runtime information:

```bash
java -XshowSettings:all -version
```

Set the initial heap size:

```bash
java -Xms256m Main
```

Set the maximum heap size:

```bash
java -Xmx2g Main
```

Set both initial and maximum heap sizes:

```bash
java -Xms512m -Xmx2g Main
```

Enable garbage collection logging:

```bash
java -Xlog:gc Main
```

Generate a heap dump when an out-of-memory error occurs:

```bash
java -XX:+HeapDumpOnOutOfMemoryError Main
```

Write the heap dump to a specific location:

```bash
java -XX:+HeapDumpOnOutOfMemoryError \
    -XX:HeapDumpPath=./heapdump.hprof \
    Main
```

Memory and garbage collection settings should be selected according to the application's workload, container limits, and available system resources.

# 🗁 Java Diagnostics and Monitoring

Java provides several utilities for monitoring and diagnosing applications.

| Tool | Purpose |
|---|---|
| `jps` | Lists running Java processes |
| `jstack` | Displays thread stack traces |
| `jmap` | Displays heap information and creates heap dumps |
| `jstat` | Monitors JVM statistics |
| `jcmd` | Sends diagnostic commands to JVM processes |
| `jconsole` | Graphical monitoring tool |
| `jfr` | Java Flight Recorder |
| `jhsdb` | Serviceability Agent diagnostic tool |

List Java processes:

```bash
jps -l
```

Display process details:

```bash
jps -lv
```

Display thread information:

```bash
jstack <PID>
```

Display heap information:

```bash
jcmd <PID> GC.heap_info
```

Display JVM command-line arguments:

```bash
jcmd <PID> VM.command_line
```

Display runtime flags:

```bash
jcmd <PID> VM.flags
```

List supported diagnostic commands:

```bash
jcmd <PID> help
```

Some diagnostic tools require compatible JDK installations and appropriate operating-system permissions.

# 🗁 Java Security Configuration

Java applications often depend on TLS, certificates, cryptographic providers, and secure configuration.

Important security components include:

| Component | Purpose |
|---|---|
| JSSE | Java Secure Socket Extension |
| JCA | Java Cryptography Architecture |
| JCE | Java Cryptography Extension |
| `keytool` | Manages keys and certificates |
| Truststore | Stores trusted certificates |
| Keystore | Stores private keys and associated certificates |
| Security Providers | Implement cryptographic services |

Display `keytool` help:

```bash
keytool -help
```

List certificates in the default Java truststore where the default location is available:

```bash
keytool -list -cacerts
```

Create a development key pair:

```bash
keytool -genkeypair \
    -alias myapp \
    -keyalg RSA \
    -keysize 3072 \
    -keystore myapp.p12 \
    -storetype PKCS12
```

Inspect a certificate:

```bash
keytool -printcert -file certificate.crt
```

List the contents of a keystore:

```bash
keytool -list -keystore myapp.p12
```

Recommended practices:

* Use supported JDK releases.
* Keep certificates and private keys secure.
* Avoid disabling TLS certificate verification.
* Use strong cryptographic algorithms and appropriate key sizes.
* Protect keystore passwords.
* Avoid committing keystores containing private keys to source control.
* Keep dependencies updated.
* Use secure random number generation APIs.
* Review security advisories for the selected JDK distribution.

# 🗁 Java IDE Configuration

Popular Java development environments include:

| IDE | Description |
|---|---|
| IntelliJ IDEA | Java-focused development environment |
| Eclipse IDE | Open-source development environment |
| Apache NetBeans | Java and multi-language IDE |
| Visual Studio Code | Lightweight editor with Java extensions |
| Spring Tools | Tools for Spring application development |

Useful extensions and plugins:

* Language Support for Java.
* Java Debugger.
* Maven for Java.
* Gradle for Java.
* Test Runner for Java.
* Spring Boot Extension Pack.

Visual Studio Code Java resources:

<https://code.visualstudio.com/docs/languages/java>

IntelliJ IDEA:

<https://www.jetbrains.com/idea/>

Eclipse:

<https://www.eclipse.org/ide/>

# 🗁 Java Troubleshooting

### 🖆 Java Command Not Found

**Problem:** The terminal cannot locate the Java executable.

Check the command:

Linux and macOS:

```bash
command -v java
command -v javac
```

Windows:

```powershell
Get-Command java
Get-Command javac
```

Verify the JDK installation and configure JAVA_HOME and PATH.

### 🖆 JAVA_HOME Is Not Set

**Problem:** Maven, Gradle, or another development tool reports that JAVA_HOME is missing.

Check:

Linux and macOS:

```bash
echo "$JAVA_HOME"
```

Windows:

```powershell
$env:JAVA_HOME
```

Set the variable to the actual JDK installation directory, not its `bin` subdirectory.

### 🖆 Java and javac Use Different Versions

**Problem:** The Java runtime and compiler resolve to different JDK installations.

Check both versions:

```bash
java --version
javac --version
```

Inspect executable locations:

Linux and macOS:

```bash
which java
which javac
```

Windows:

```powershell
where.exe java
where.exe javac
```

Update PATH and JAVA_HOME so that both commands resolve to the intended JDK.

### 🖆 Unsupported Class File Version

**Problem:** Java reports an unsupported class file version.

**Cause:** The application was compiled with a newer Java version than the runtime supports.

Check the runtime version:

```bash
java --version
```

Check the compiler version:

```bash
javac --version
```

Compile for a compatible Java release:

```bash
javac --release 17 Main.java
```

The selected release must be supported by the installed compiler.

### 🖆 Could Not Find or Load Main Class

**Problem:** Java cannot locate the application's main class.

Check:

* The class name.
* Package declaration.
* Compiled `.class` file location.
* Classpath configuration.
* Current working directory.

For a class in the default package:

```bash
java -cp out Main
```

For a packaged class:

```bash
java -cp out com.example.Main
```

### 🖆 Maven Uses the Wrong Java Version

**Problem:** Maven runs with a different Java version than expected.

Check:

```bash
mvn --version
```

Verify JAVA_HOME:

```bash
echo "$JAVA_HOME"
```

Select the intended JDK and restart the terminal before running Maven again.

### 🖆 Gradle Uses an Unexpected JDK

**Problem:** Gradle runs with a different Java installation.

Check:

```bash
./gradlew --version
```

Inspect Gradle's Java configuration and the active environment.

Gradle may use a configured Java toolchain or a JVM selected through its own configuration, so changing PATH alone may not resolve every mismatch.

# 🗁 Best Practices

* Use a supported JDK release for development and production.
* Prefer LTS releases when long-term stability is important.
* Keep JAVA_HOME pointed to a JDK installation.
* Avoid globally defining CLASSPATH unless absolutely necessary.
* Use Maven or Gradle for dependency and build management.
* Prefer the Gradle Wrapper for reproducible Gradle builds.
* Use explicit Java release targets when maintaining compatibility.
* Use project-specific JDK configuration when working with multiple Java versions.
* Keep dependencies and plugins updated.
* Use automated tests and static analysis.
* Monitor JVM memory consumption and garbage collection behavior.
* Protect keystores and private keys.
* Avoid exposing debugging and monitoring interfaces to untrusted networks.
* Document the required JDK version and build commands.
* Keep generated build directories out of source control.

# 🗁 References

* Java Official Website: <https://www.oracle.com/java/>
* OpenJDK: <https://openjdk.org/>
* Java Documentation: <https://docs.oracle.com/en/java/>
* Java Platform Documentation: <https://docs.oracle.com/en/java/javase/>
* Java Launcher Documentation: <https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html>
* Java Compiler Documentation: <https://docs.oracle.com/en/java/javase/21/docs/specs/man/javac.html>
* SDKMAN! Documentation: <https://sdkman.io/>
* Maven Documentation: <https://maven.apache.org/guides/>
* Gradle Documentation: <https://docs.gradle.org/>
* Eclipse Temurin: <https://adoptium.net/>
* Amazon Corretto: <https://aws.amazon.com/corretto/>
* Java Security Documentation: <https://docs.oracle.com/en/java/javase/21/security/>
