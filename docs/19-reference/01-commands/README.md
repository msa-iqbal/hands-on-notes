# Commands Reference

The Commands Reference provides a centralized collection of commonly used commands across operating systems, development tools, container platforms, infrastructure automation, and command-line utilities.

It is designed as a practical lookup resource for software engineers, system administrators, DevOps engineers, and developers who need quick access to command syntax, options, examples, and common workflows.

# 🗁 Purpose

This section helps you:

* Find frequently used commands without searching through multiple manuals.
* Understand command syntax, arguments, flags, and options.
* Perform common development and system administration tasks.
* Troubleshoot problems using relevant command-line utilities.
* Compare commands and workflows across different tools.
* Build practical command-line proficiency.

# 🗁 Directory Structure

```text
01-COMMANDS/
├── README.md
├── 01-linux-commands.md
├── 02-git-commands.md
├── 03-docker-commands.md
├── 04-kubernetes-commands.md
├── 05-npm-commands.md
├── 06-pnpm-commands.md
├── 07-curl-commands.md
├── 08-grep-commands.md
├── 09-sed-commands.md
├── 10-awk-commands.md
├── 11-jq-commands.md
├── 12-terraform-commands.md
└── 13-ansible-commands.md
```

# 🗁 Command Categories

### 🖆 Linux Commands

**File:** `01-linux-commands.md`

Covers essential Linux commands for system administration, file management, process control, permissions, storage, networking, and system monitoring.

Typical tools include:

* `ls`, `cd`, `pwd`, `find`, and `locate`
* `cp`, `mv`, `rm`, and `mkdir`
* `chmod`, `chown`, and `umask`
* `ps`, `top`, `kill`, and `systemctl`
* `df`, `du`, `lsblk`, and `mount`
* `ip`, `ss`, `ping`, and `traceroute`

### 🖆 Git Commands

**File:** `02-git-commands.md`

Covers Git commands for repository management, version control, branching, merging, collaboration, history inspection, and troubleshooting.

Typical commands include:

* `git init`, `git clone`, and `git status`
* `git add`, `git commit`, and `git push`
* `git pull`, `git fetch`, and `git remote`
* `git branch`, `git switch`, and `git merge`
* `git rebase`, `git cherry-pick`, and `git stash`
* `git log`, `git diff`, and `git show`

### 🖆 Docker Commands

**File:** `03-docker-commands.md`

Covers Docker commands for managing images, containers, volumes, networks, registries, and Docker Compose environments.

Typical commands include:

* `docker build`, `docker pull`, and `docker push`
* `docker run`, `docker start`, and `docker stop`
* `docker ps`, `docker logs`, and `docker exec`
* `docker images`, `docker inspect`, and `docker rm`
* `docker volume`, `docker network`, and `docker system`
* `docker compose up`, `docker compose down`, and `docker compose logs`

### 🖆 Kubernetes Commands

**File:** `04-kubernetes-commands.md`

Covers `kubectl` commands for interacting with Kubernetes clusters, managing workloads, inspecting resources, configuring environments, and troubleshooting applications.

Typical commands include:

* `kubectl get`, `kubectl describe`, and `kubectl explain`
* `kubectl create`, `kubectl apply`, and `kubectl delete`
* `kubectl logs`, `kubectl exec`, and `kubectl port-forward`
* `kubectl scale`, `kubectl rollout`, and `kubectl set`
* `kubectl config`, `kubectl cluster-info`, and `kubectl top`

### 🖆 npm Commands

**File:** `05-npm-commands.md`

Covers npm commands for managing Node.js projects, dependencies, scripts, packages, registries, and package publishing.

Typical commands include:

* `npm init` and `npm install`
* `npm uninstall` and `npm update`
* `npm run` and `npm exec`
* `npm list` and `npm outdated`
* `npm audit` and `npm cache`
* `npm publish` and `npm version`

### 🖆 pnpm Commands

**File:** `06-pnpm-commands.md`

Covers pnpm commands for efficient dependency management, workspace configuration, package installation, and monorepo development.

Typical commands include:

* `pnpm init` and `pnpm install`
* `pnpm add` and `pnpm remove`
* `pnpm update` and `pnpm outdated`
* `pnpm run` and `pnpm exec`
* `pnpm -r` for recursive workspace operations
* `pnpm store` for package-store management

### 🖆 cURL Commands

**File:** `07-curl-commands.md`

Covers cURL commands for making HTTP requests, testing APIs, transferring data, handling authentication, and inspecting network responses.

Typical commands include:

* `curl` with GET, POST, PUT, PATCH, and DELETE
* Request headers and authentication
* JSON request bodies
* File uploads and downloads
* Redirect handling and response inspection
* Cookies, proxies, and TLS options

### 🖆 grep Commands

**File:** `08-grep-commands.md`

Covers `grep` and related tools for searching text, matching patterns, filtering command output, and inspecting files.

Typical commands and options include:

* `grep`, `grep -i`, and `grep -n`
* `grep -r` and `grep -R`
* `grep -v` and `grep -w`
* `grep -E` and `grep -F`
* Context options such as `-A`, `-B`, and `-C`
* Combining `grep` with pipes and other utilities

### 🖆 sed Commands

**File:** `09-sed-commands.md`

Covers `sed` for stream editing, text substitution, deletion, insertion, extraction, and automated file transformations.

Typical operations include:

* Text substitution with `s`
* Deleting lines with `d`
* Printing selected lines with `p`
* Inserting and appending text
* Address ranges and regular expressions
* In-place editing and backup handling

### 🖆 awk Commands

**File:** `10-awk-commands.md`

Covers `awk` for text processing, field extraction, pattern matching, calculations, reporting, and structured data manipulation.

Typical operations include:

* Field references such as `$1`, `$2`, and `$NF`
* Field and record separators
* `BEGIN` and `END` blocks
* Pattern-action processing
* Conditional expressions and loops
* Built-in functions and formatted output

### 🖆 jq Commands

**File:** `11-jq-commands.md`

Covers `jq` for parsing, querying, filtering, transforming, and formatting JSON data from files and command-line pipelines.

Typical operations include:

* Object and array access
* Field extraction and filtering
* `select()` and conditional expressions
* Mapping and iteration
* Object and array construction
* JSON formatting and transformation

### 🖆 Terraform Commands

**File:** `12-terraform-commands.md`

Covers Terraform CLI commands for infrastructure provisioning, configuration validation, state management, planning, and deployment workflows.

Typical commands include:

* `terraform init`
* `terraform fmt` and `terraform validate`
* `terraform plan` and `terraform apply`
* `terraform destroy`
* `terraform state` and `terraform show`
* `terraform workspace`
* `terraform output` and `terraform import`

### 🖆 Ansible Commands

**File:** `13-ansible-commands.md`

Covers Ansible commands for configuration management, automation, inventory management, playbook execution, and infrastructure administration.

Typical commands include:

* `ansible`
* `ansible-playbook`
* `ansible-inventory`
* `ansible-galaxy`
* `ansible-config`
* `ansible-doc`
* `ansible-vault`

# 🗁 How to Use This Reference

Each command document is organized to make information easy to find and apply.

A typical command entry should include:

| Element | Description |
|---|---|
| Command | Command name or executable |
| Purpose | What the command does |
| Syntax | General command structure |
| Options | Important flags and arguments |
| Examples | Practical usage scenarios |
| Output | Expected or representative output |
| Notes | Limitations and relevant behavior |
| Best Practices | Recommended usage patterns |

# 🗁 Command-Line Syntax Conventions

Examples throughout this section follow common command-line conventions.

| Notation | Meaning |
|---|---|
| `command` | Literal command or executable |
| `[option]` | Optional argument |
| `<value>` | Required value placeholder |
| `...` | Repeated arguments or omitted content |
| `|` | Pipe output into another command |
| `&&` | Run the next command if the previous command succeeds |
| `||` | Run the next command if the previous command fails |
| `>` | Redirect output and overwrite a file |
| `>>` | Append output to a file |

For example:

```bash
command [options] <argument>
```

This represents a general command structure. Replace the placeholders with actual values before execution.

# 🗁 Command Execution Considerations

Before executing commands, consider the following:

* **Operating system:** Commands and available options may differ between Linux distributions, macOS, and Windows.
* **Shell environment:** Bash, Zsh, PowerShell, and other shells have different syntax and built-in commands.
* **Permissions:** Some operations require elevated privileges or specific user permissions.
* **Working directory:** Relative paths depend on the current working directory.
* **Environment variables:** Commands may behave differently depending on configured environment variables.
* **Tool version:** Options and behavior can change between software versions.
* **Execution context:** Container, remote server, local machine, and CI/CD environments may have different constraints.

# 🗁 Combining Commands

Command-line utilities become more powerful when combined through pipelines and shell operators.

**Example: Find running processes containing a keyword**

```bash
ps aux | grep nginx
```

**Example: Find large files and sort by size**

```bash
du -ah /var/log | sort -rh | head -n 10
```

**Example: Extract a JSON property**

```bash
jq -r '.name' package.json
```

**Example: Check an HTTP endpoint**

```bash
curl -I https://example.com
```

**Example: Execute a command only when the previous command succeeds**

```bash
mkdir project && cd project
```

# 🗁 Safety and Best Practices

* Read command documentation before using unfamiliar options.
* Verify file paths and target resources before destructive operations.
* Avoid running commands copied from untrusted sources without understanding them.
* Review shell scripts before executing them.
* Use least-privilege access whenever possible.
* Prefer explicit paths when working with critical files.
* Back up important data before modifying or deleting it.
* Avoid exposing passwords, access tokens, and other secrets in command history.
* Use version-specific documentation for tools with changing command interfaces.
* Test potentially destructive commands in a safe environment first.

# 🗁 Official Documentation

Use official documentation as the authoritative source for complete command syntax, available options, version compatibility, and advanced usage.

| Tool | Official Documentation |
|---|---|
| Linux | [Linux man-pages](https://www.kernel.org/doc/man-pages/) |
| Git | [Git Documentation](https://git-scm.com/docs) |
| Docker | [Docker CLI Reference](https://docs.docker.com/reference/cli/docker/) |
| Kubernetes | [kubectl Reference](https://kubernetes.io/docs/reference/kubectl/) |
| npm | [npm CLI Documentation](https://docs.npmjs.com/cli/) |
| pnpm | [pnpm Documentation](https://pnpm.io/cli) |
| cURL | [curl Manual](https://curl.se/docs/manpage.html) |
| grep | [GNU grep Manual](https://www.gnu.org/software/grep/manual/) |
| sed | [GNU sed Manual](https://www.gnu.org/software/sed/manual/) |
| awk | [GNU awk Manual](https://www.gnu.org/software/gawk/manual/) |
| jq | [jq Manual](https://jqlang.org/manual/) |
| Terraform | [Terraform CLI Documentation](https://developer.hashicorp.com/terraform/cli) |
| Ansible | [Ansible Documentation](https://docs.ansible.com/) |

# 🗁 Maintenance Guidelines

To keep this reference accurate and useful:

* Verify commands against official documentation.
* Identify version-dependent behavior where relevant.
* Update deprecated options and commands.
* Use reproducible examples.
* Keep examples independent of personal credentials and sensitive infrastructure.
* Distinguish shell built-ins from external executables.
* Document platform-specific differences.
* Keep related commands grouped logically.
* Prefer concise explanations supported by practical examples.

# 🗁 Conclusion

The Commands Reference is a practical command-line knowledge base for everyday software development, system administration, and infrastructure engineering.

Use it as a quick lookup resource while learning tools, executing workflows, troubleshooting issues, and working across development and production environments.
