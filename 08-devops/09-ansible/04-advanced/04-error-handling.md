# Ansible Error Handling

Ansible error handling controls how playbooks respond when tasks fail, commands return unexpected results, or managed hosts become unavailable.

Reliable automation must account for failures instead of assuming every task will succeed. Ansible provides several mechanisms for handling errors, controlling execution flow, validating results, and recovering from failures.

# 🗁 Learning Objectives

* Understand Ansible task failure behavior.
* Use `failed_when` to define custom failure conditions.
* Use `ignore_errors` when failures are acceptable.
* Control play execution with `any_errors_fatal` and `max_fail_percentage`.
* Use `block`, `rescue`, and `always` for structured error handling.
* Validate task results and implement recovery procedures.
* Understand unreachable hosts and connection failures.

# 🗁 Default Error Behavior

By default, Ansible stops executing subsequent tasks on a host when a task fails.

Consider this playbook:

```yaml
---
- name: Demonstrate default error handling
  hosts: webservers
  become: true

  tasks:
    - name: Execute a command that fails
      ansible.builtin.command: /bin/false

    - name: This task will not execute on the failed host
      ansible.builtin.debug:
        msg: "This task is skipped"
```

The first task returns a non-zero exit code, so Ansible marks it as failed.

The second task does not execute on that host.

Other hosts can continue executing their tasks unless a play-level failure policy changes that behavior.

# 🗁 Understanding Task Results

Ansible modules return structured results containing information about task execution.

Common result properties include:

| Property | Description |
|---|---|
| `changed` | Indicates whether the task modified the system |
| `failed` | Indicates whether the task failed |
| `skipped` | Indicates whether the task was skipped |
| `rc` | Command return code |
| `stdout` | Standard output |
| `stderr` | Standard error |
| `msg` | Result message |
| `unreachable` | Indicates that the host could not be reached |

You can register a task result and inspect it later.

```yaml
---
- name: Inspect command results
  hosts: all

  tasks:
    - name: Check application version
      ansible.builtin.command: application --version
      register: version_result
      changed_when: false
      failed_when: false

    - name: Display command result
      ansible.builtin.debug:
        var: version_result
```

Here:

* `register` stores the task result.
* `changed_when: false` prevents a read-only command from being reported as changed.
* `failed_when: false` prevents the command result from automatically marking the task as failed.

This is useful when you need to inspect a command result and make your own decision about whether it represents an error.

# 🗁 Custom Failure Conditions

The `failed_when` directive allows you to define when a task should be considered failed.

Example:

```yaml
---
- name: Custom failure conditions
  hosts: all

  tasks:
    - name: Check application status
      ansible.builtin.command: application status
      register: app_status
      changed_when: false
      failed_when: "'critical error' in app_status.stderr"
```

The task fails only when its standard error contains `critical error`.

You can also use return codes:

```yaml
- name: Run application health check
  ansible.builtin.command: application health
  register: health_result
  changed_when: false
  failed_when: health_result.rc not in [0, 2]
```

This accepts return codes `0` and `2` while treating other return codes as failures.

Multiple conditions can be expressed in a list:

```yaml
- name: Validate service response
  ansible.builtin.command: application health
  register: health_result
  changed_when: false
  failed_when:
    - health_result.rc != 0
    - "'unhealthy' in health_result.stdout"
```

When `failed_when` is a list, Ansible combines the conditions using logical AND. The task fails only when every listed condition evaluates to true.

To express logical OR, use one expression:

```yaml
- name: Validate service response
  ansible.builtin.command: application health
  register: health_result
  changed_when: false
  failed_when: >
    health_result.rc != 0 or
    'unhealthy' in health_result.stdout
```

# 🗁 Ignoring Task Errors

The `ignore_errors` directive allows a playbook to continue when a task fails.

```yaml
---
- name: Continue after an acceptable failure
  hosts: all

  tasks:
    - name: Check optional application configuration
      ansible.builtin.command: test -f /etc/application/optional.conf
      register: config_check
      changed_when: false
      ignore_errors: true

    - name: Continue execution
      ansible.builtin.debug:
        msg: "Continuing playbook execution"
```

The first task may fail if the optional file does not exist. Ansible ignores that task failure and proceeds.

You can inspect the registered result afterward:

```yaml
- name: Report configuration availability
  ansible.builtin.debug:
    msg: "Optional configuration is missing"
  when: config_check.rc != 0
```

**Important distinction:**

* `ignore_errors: true` handles ordinary task failures.
* It does not handle unreachable hosts, syntax errors, undefined variables, or failures that prevent a task from executing.

Use it selectively. Ignoring every failure can conceal infrastructure problems and produce misleading successful playbook runs.

# 🗁 Handling Unreachable Hosts

A host becomes unreachable when Ansible cannot establish or maintain the required connection.

Common causes include:

* SSH connection failures.
* Incorrect credentials.
* Network connectivity problems.
* Firewall restrictions.
* Hosts being powered off.
* SSH service failures.

The `ignore_unreachable` directive allows execution to continue despite an unreachable-host result.

```yaml
---
- name: Handle unreachable hosts
  hosts: all

  tasks:
    - name: Execute a connectivity check
      ansible.builtin.ping:
      ignore_unreachable: true

    - name: Display execution information
      ansible.builtin.debug:
        msg: "This task can continue after an unreachable result"
```

You can also clear a host's failed or unreachable state using `meta: clear_host_errors`.

```yaml
- name: Recover host execution state
  hosts: all

  tasks:
    - name: Clear host errors
      ansible.builtin.meta: clear_host_errors
```

Clearing the state does not repair the underlying connection problem. It only allows Ansible to attempt subsequent tasks again.

# 🗁 Block, Rescue, and Always

Ansible supports structured error handling through three directives:

| Directive | Purpose |
|---|---|
| `block` | Contains the primary tasks |
| `rescue` | Executes when a task in the block fails |
| `always` | Executes after the block and rescue processing |

Example:

```yaml
---
- name: Structured error handling
  hosts: webservers
  become: true

  tasks:
    - name: Deploy application
      block:
        - name: Stop application service
          ansible.builtin.service:
            name: nginx
            state: stopped

        - name: Deploy application configuration
          ansible.builtin.copy:
            src: files/nginx.conf
            dest: /etc/nginx/nginx.conf
            owner: root
            group: root
            mode: "0644"

        - name: Validate Nginx configuration
          ansible.builtin.command: nginx -t
          changed_when: false

        - name: Start application service
          ansible.builtin.service:
            name: nginx
            state: started

      rescue:
        - name: Report deployment failure
          ansible.builtin.debug:
            msg: "Deployment failed. Starting recovery."

        - name: Restore service availability
          ansible.builtin.service:
            name: nginx
            state: started

      always:
        - name: Record deployment completion
          ansible.builtin.debug:
            msg: "Deployment workflow finished"
```

Execution behavior:

1. Ansible executes tasks inside `block`.
2. If a block task fails, remaining tasks in that block are skipped.
3. Ansible executes `rescue`.
4. Ansible executes `always` after block and rescue processing.
5. If rescue succeeds, Ansible treats the original failure as recovered for subsequent play execution, although the failure remains visible in the statistics.

If a rescue task fails, the block is not considered successfully recovered.

**Important:** A successful rescue does not guarantee that the deployment is correct. Recovery tasks should verify the resulting system state.

# 🗁 Accessing Failure Information in Rescue

Ansible exposes information about the failed task through special variables.

| Variable | Description |
|---|---|
| `ansible_failed_task` | Information about the task that failed |
| `ansible_failed_result` | Result returned by the failed task |

Example:

```yaml
---
- name: Inspect failed task
  hosts: all

  tasks:
    - name: Execute deployment workflow
      block:
        - name: Run deployment command
          ansible.builtin.command: /bin/false

      rescue:
        - name: Display failed task name
          ansible.builtin.debug:
            var: ansible_failed_task.name

        - name: Display failure result
          ansible.builtin.debug:
            var: ansible_failed_result
```

These variables are useful for diagnostics, logging, and conditional recovery procedures.

# 🗁 Controlling Failures Across Multiple Hosts

Ansible normally continues working on other hosts even when one host encounters a task failure.

You can change this behavior with play-level directives.

**`any_errors_fatal`**

Stops the play across all hosts when a fatal task failure occurs.

```yaml
---
- name: Stop deployment when a host fails
  hosts: webservers
  any_errors_fatal: true

  tasks:
    - name: Execute deployment validation
      ansible.builtin.command: application validate
      changed_when: false
```

This is useful when continuing on other hosts could create an inconsistent deployment.

**`max_fail_percentage`**

Controls the maximum percentage of hosts allowed to fail before Ansible stops the current batch.

```yaml
---
- name: Controlled deployment
  hosts: webservers
  serial: 5
  max_fail_percentage: 40

  tasks:
    - name: Deploy application
      ansible.builtin.command: application deploy
```

With `serial: 5`, Ansible processes five hosts per batch.

If more than 40 percent of hosts in a batch fail, Ansible stops the play.

The threshold is exceeded only when the failure percentage is greater than the configured value.

For example, with five hosts and a threshold of 40 percent:

* Two failed hosts represent 40 percent and do not exceed the threshold.
* Three failed hosts represent 60 percent and exceed the threshold.

# 🗁 Preventing False Change Reports

The `changed_when` directive controls whether a task is reported as changed.

This is important when commands are used for validation, inspection, or health checks.

```yaml
---
- name: Validate application
  hosts: all

  tasks:
    - name: Check application version
      ansible.builtin.command: application --version
      register: version_result
      changed_when: false

    - name: Display application version
      ansible.builtin.debug:
        var: version_result.stdout
```

For commands that modify the system, define a meaningful condition:

```yaml
- name: Run database migration
  ansible.builtin.command: application migrate
  register: migration_result
  changed_when: "'Applied migration' in migration_result.stdout"
```

This makes Ansible's reported change status more accurate.

# 🗁 Validating Results with Assertions

The `ansible.builtin.assert` module checks whether expected conditions are true.

If a condition fails, the task fails with a useful message.

```yaml
---
- name: Validate application environment
  hosts: webservers

  tasks:
    - name: Check required variables
      ansible.builtin.assert:
        that:
          - app_port is defined
          - app_port | int > 0
          - app_port | int <= 65535
        fail_msg: "Application port configuration is invalid"
        success_msg: "Application configuration is valid"
```

You can also validate command results:

```yaml
- name: Check service response
  ansible.builtin.command: systemctl is-active nginx
  register: nginx_status
  changed_when: false
  failed_when: false

- name: Assert service availability
  ansible.builtin.assert:
    that:
      - nginx_status.rc == 0
    fail_msg: "Nginx is not running"
```

Assertions are especially useful before deployment, configuration changes, and destructive operations.

# 🗁 Retrying Failed Tasks

Ansible provides `until`, `retries`, and `delay` for retrying tasks until a condition becomes true.

```yaml
---
- name: Retry application health check
  hosts: webservers

  tasks:
    - name: Wait for application readiness
      ansible.builtin.command: application health
      register: health_result
      changed_when: false
      until: health_result.rc == 0
      retries: 10
      delay: 5
```

Explanation:

* `until` defines the success condition.
* `retries` specifies the maximum number of attempts.
* `delay` specifies the waiting period between attempts in seconds.

This example checks application readiness repeatedly, allowing temporary startup delays.

For an HTTP endpoint, use the `ansible.builtin.uri` module:

```yaml
- name: Wait for HTTP application
  ansible.builtin.uri:
    url: http://localhost:8080/health
    method: GET
    status_code: 200
  register: health_response
  until: health_response.status == 200
  retries: 12
  delay: 5
```

Retry mechanisms are useful for:

* Waiting for services to start.
* Checking database availability.
* Waiting for network services.
* Validating application deployments.
* Handling temporary infrastructure delays.

# 🗁 Failure Handling with Handlers

Handlers are normally triggered by tasks that report a change.

A handler may not execute if a later task fails on the same host.

You can use `force_handlers` to execute notified handlers even when a subsequent task fails.

```yaml
---
- name: Force handler execution
  hosts: webservers
  become: true
  force_handlers: true

  tasks:
    - name: Update Nginx configuration
      ansible.builtin.copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
        mode: "0644"
      notify: Restart Nginx

    - name: Execute validation
      ansible.builtin.command: /bin/false

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

This can be useful when a notified service restart is necessary to apply a configuration change.

However, forcing handlers does not make an invalid configuration safe. Validate configuration before restarting services whenever possible.

# 🗁 Practical Deployment Recovery Pattern

A production deployment should include validation, controlled changes, and a recovery procedure.

The following example demonstrates the structure:

```yaml
---
- name: Application deployment with recovery
  hosts: webservers
  become: true

  vars:
    application_service: nginx
    application_config: /etc/nginx/nginx.conf

  tasks:
    - name: Deploy application safely
      block:
        - name: Validate required configuration file
          ansible.builtin.stat:
            path: "{{ application_config }}"
          register: config_file

        - name: Require existing configuration
          ansible.builtin.assert:
            that:
              - config_file.stat.exists
            fail_msg: "Required configuration file does not exist"

        - name: Back up current configuration
          ansible.builtin.copy:
            src: "{{ application_config }}"
            dest: "{{ application_config }}.backup"
            remote_src: true
            mode: preserve

        - name: Deploy new configuration
          ansible.builtin.template:
            src: templates/nginx.conf.j2
            dest: "{{ application_config }}"
            owner: root
            group: root
            mode: "0644"
          notify: Restart Nginx

        - name: Validate Nginx configuration
          ansible.builtin.command: nginx -t
          changed_when: false

      rescue:
        - name: Restore previous configuration
          ansible.builtin.copy:
            src: "{{ application_config }}.backup"
            dest: "{{ application_config }}"
            remote_src: true
            owner: root
            group: root
            mode: "0644"

        - name: Start application service
          ansible.builtin.service:
            name: "{{ application_service }}"
            state: started

        - name: Report recovery
          ansible.builtin.debug:
            msg: "Previous configuration restored"

      always:
        - name: Report deployment workflow status
          ansible.builtin.debug:
            msg: "Deployment workflow completed"

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

This example demonstrates a recovery structure, but a production deployment should also account for backup-file availability, backup rotation, configuration validation before activation, and restoration failures.

For stronger reliability, validate a candidate configuration in a temporary location before replacing the active configuration.

# 🗁 Error Handling Best Practices

1. Use `failed_when` when a command's exit code does not accurately represent application success.
2. Use `changed_when` for read-only commands and meaningful change detection.
3. Use `block`, `rescue`, and `always` to organize recovery procedures.
4. Use `assert` to validate assumptions before making changes.
5. Use retries for temporary failures rather than immediately abandoning a task.
6. Avoid excessive use of `ignore_errors`.
7. Keep recovery tasks idempotent.
8. Preserve backups before modifying critical configuration.
9. Log useful failure information for troubleshooting.
10. Use `any_errors_fatal` when a failure on one host must stop the deployment.
11. Use `serial` and `max_fail_percentage` to control rolling deployment failures.
12. Test recovery procedures in a non-production environment.

# 🗁 Common Mistakes

| Mistake | Better Approach |
|---|---|
| Ignoring every task failure | Ignore only expected failures |
| Treating every non-zero return code as fatal | Use `failed_when` when appropriate |
| Forgetting to inspect registered results | Validate `rc`, `stdout`, and `stderr` |
| Using retries without a success condition | Define a meaningful `until` condition |
| Assuming rescue guarantees recovery | Verify the restored system state |
| Restarting services before validation | Validate configuration first |
| Confusing unreachable hosts with failed tasks | Use `ignore_unreachable` where appropriate |
| Using `always` as a recovery mechanism | Use `rescue` for recovery and `always` for finalization |

# 🗁 Summary

Ansible error handling makes automation more reliable by providing mechanisms to detect failures, control execution, retry temporary problems, and recover from unsuccessful operations.

The most important mechanisms are:

* `failed_when` for custom failure detection.
* `ignore_errors` for acceptable task failures.
* `ignore_unreachable` for unreachable hosts.
* `block`, `rescue`, and `always` for structured recovery.
* `any_errors_fatal` and `max_fail_percentage` for controlling failures across hosts.
* `until`, `retries`, and `delay` for retrying tasks.
* `assert` for validating expected conditions.
* `force_handlers` for executing notified handlers despite subsequent task failures.

Effective error handling should make failures visible, recovery predictable, and infrastructure state consistent.
