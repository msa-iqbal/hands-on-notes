# Ansible Loops

Ansible loops allow tasks to execute repeatedly over a collection of items without duplicating the same task definition.

They are useful when managing multiple packages, users, directories, services, files, firewall rules, or configuration entries.

Instead of writing separate tasks for every item, you can define one task and provide a list of values.

For example, installing several packages can be accomplished with one task:

```yaml
---
- name: Install Required Packages
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - git
    - curl
    - unzip
```

Ansible executes the task once for each item in the list.

# 🗁 Understanding Loops

A loop repeats a task for each element in an iterable collection.

The `loop` keyword is the recommended approach for most modern Ansible looping operations.

Basic syntax:

```yaml
---
- name: Task Description
  module_name:
    parameter: "{{ item }}"
  loop:
    - value1
    - value2
    - value3
```

The `item` variable represents the current element during each iteration.

For example:

```yaml
---
- name: Display Application Names
  ansible.builtin.debug:
    msg: "Application: {{ item }}"
  loop:
    - frontend
    - backend
    - worker
```

Expected output:

```text
Application: frontend
Application: backend
Application: worker
```

# 🗁 The `loop` Keyword

The `loop` keyword accepts a list of values.

Example:

```yaml
---
- name: Create Application Directories
  ansible.builtin.file:
    path: "/opt/{{ item }}"
    state: directory
    mode: "0755"
  loop:
    - frontend
    - backend
    - worker
```

This creates:

```text
/opt/frontend
/opt/backend
/opt/worker
```

The task is executed separately for each list element.

# 🗁 Looping Through Variables

Loop data does not need to be written directly inside a task.

It can be defined in playbook variables, inventory files, or other supported variable sources.

Example:

```yaml
---
- name: Configure Application Servers
  hosts: appservers

  vars:
    applications:
      - frontend
      - backend
      - worker

  tasks:
    - name: Create Application Directories
      ansible.builtin.file:
        path: "/opt/{{ item }}"
        state: directory
        mode: "0755"
      loop: "{{ applications }}"
```

Separating loop data from task definitions makes automation easier to maintain.

# 🗁 Looping Through Dictionaries

Ansible can iterate over a list of dictionaries.

Example:

```yaml
---
- name: Create Application Users
  hosts: all
  become: true

  vars:
    application_users:
      - name: frontend
        uid: 2001
        shell: /bin/bash

      - name: backend
        uid: 2002
        shell: /bin/bash

      - name: worker
        uid: 2003
        shell: /usr/sbin/nologin

  tasks:
    - name: Create Users
      ansible.builtin.user:
        name: "{{ item.name }}"
        uid: "{{ item.uid }}"
        shell: "{{ item.shell }}"
        state: present
      loop: "{{ application_users }}"
```

Each iteration processes one dictionary.

The current dictionary is accessed through `item`, while its properties are accessed through dot notation.

# 🗁 Using Custom Loop Variables

By default, Ansible uses `item` as the loop variable.

You can replace it with a descriptive name using `loop_control.loop_var`.

Example:

```yaml
---
- name: Configure Services
  ansible.builtin.debug:
    msg: "Service: {{ service_name }}"
  loop:
    - nginx
    - redis
    - postgresql
  loop_control:
    loop_var: service_name
```

Custom loop variables improve readability, particularly in complex tasks.

They also help prevent variable collisions when nested task structures use different loops.

# 🗁 Looping Through Multiple Attributes

A list of dictionaries can represent resources with multiple configuration properties.

Example:

```yaml
---
- name: Configure Firewall Rules
  hosts: servers
  become: true

  vars:
    firewall_rules:
      - port: "22"
        protocol: tcp
        comment: SSH

      - port: "80"
        protocol: tcp
        comment: HTTP

      - port: "443"
        protocol: tcp
        comment: HTTPS

  tasks:
    - name: Allow Firewall Ports
      ansible.builtin.debug:
        msg: >-
          Allow {{ item.protocol }} port {{ item.port }}
          for {{ item.comment }}
      loop: "{{ firewall_rules }}"
```

The same pattern can be used with firewall modules, cloud resources, application settings, and service definitions.

# 🗁 Looping with `dict2items`

The `dict2items` filter converts a dictionary into a list of dictionaries containing `key` and `value` properties.

Example:

```yaml
---
- name: Configure Application Settings
  hosts: all

  vars:
    application_settings:
      environment: production
      debug: false
      port: 3000

  tasks:
    - name: Display Application Settings
      ansible.builtin.debug:
        msg: "{{ item.key }} = {{ item.value }}"
      loop: "{{ application_settings | ansible.builtin.dict2items }}"
```

The resulting collection has this structure:

```yaml
- key: environment
  value: production

- key: debug
  value: false

- key: port
  value: 3000
```

This is useful when the number of dictionary entries is not fixed.

# 🗁 Converting Items with `items2dict`

The `items2dict` filter performs the reverse operation.

It converts a list of dictionaries containing `key` and `value` properties into a dictionary.

Example:

```yaml
---
- name: Convert Configuration Data
  hosts: localhost
  connection: local

  vars:
    settings_list:
      - key: environment
        value: production

      - key: port
        value: 3000

  tasks:
    - name: Display Converted Dictionary
      ansible.builtin.debug:
        var: settings_list | ansible.builtin.items2dict
```

This is useful when transforming data structures between different configuration formats.

# 🗁 Looping with `range`

The `range` function generates a sequence of integers.

Example:

```yaml
---
- name: Generate Numbered Directories
  hosts: localhost
  connection: local

  tasks:
    - name: Create Directories
      ansible.builtin.file:
        path: "/tmp/application-{{ item }}"
        state: directory
        mode: "0755"
      loop: "{{ range(1, 6) | list }}"
```

This creates:

```text
/tmp/application-1
/tmp/application-2
/tmp/application-3
/tmp/application-4
/tmp/application-5
```

The second argument of `range` is exclusive.

Therefore, `range(1, 6)` produces integers from 1 through 5.

# 🗁 Looping Through File Lists

Loops can manage multiple files using the file module.

Example:

```yaml
---
- name: Create Application Files
  hosts: appservers

  vars:
    application_files:
      - /opt/app/config
      - /opt/app/logs
      - /opt/app/uploads
      - /opt/app/backups

  tasks:
    - name: Create Application Directories
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        owner: appuser
        group: appgroup
        mode: "0755"
      loop: "{{ application_files }}"
```

This is useful for creating consistent directory structures across multiple servers.

# 🗁 Looping Through Packages

Package installation is a common use case for loops.

Example:

```yaml
---
- name: Install Server Packages
  hosts: all
  become: true

  vars:
    required_packages:
      - nginx
      - git
      - curl
      - vim
      - unzip

  tasks:
    - name: Install Required Packages
      ansible.builtin.package:
        name: "{{ item }}"
        state: present
      loop: "{{ required_packages }}"
```

For package managers that support installing several packages in one operation, passing the complete list directly to the module may be more efficient:

```yaml
---
- name: Install Required Packages
  ansible.builtin.package:
    name:
      - nginx
      - git
      - curl
      - vim
      - unzip
    state: present
```

Use a loop when individual package processing is necessary.

# 🗁 Looping Through Services

You can manage multiple services using a loop.

Example:

```yaml
---
- name: Start Required Services
  hosts: all
  become: true

  vars:
    services:
      - nginx
      - redis
      - cron

  tasks:
    - name: Ensure Services Are Running
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop: "{{ services }}"
```

Ansible ensures that every specified service is running and enabled at startup.

# 🗁 Looping Through Users

A list of user definitions can be managed through a single task.

Example:

```yaml
---
- name: Manage System Users
  hosts: all
  become: true

  vars:
    users:
      - name: developer
        groups: developers
        shell: /bin/bash

      - name: administrator
        groups: sudo
        shell: /bin/bash

      - name: deploy
        groups: deployment
        shell: /usr/sbin/nologin

  tasks:
    - name: Create System Users
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.groups }}"
        shell: "{{ item.shell }}"
        append: true
        state: present
      loop: "{{ users }}"
```

For production systems, ensure the referenced groups exist and that user credentials are managed separately and securely.

# 🗁 Looping Through URLs

Loops can download multiple files using `ansible.builtin.get_url`.

Example:

```yaml
---
- name: Download Application Dependencies
  hosts: appservers
  become: true

  vars:
    download_files:
      - url: https://example.com/application.tar.gz
        destination: /opt/application.tar.gz

      - url: https://example.com/agent.tar.gz
        destination: /opt/agent.tar.gz

  tasks:
    - name: Download Required Files
      ansible.builtin.get_url:
        url: "{{ item.url }}"
        dest: "{{ item.destination }}"
        mode: "0644"
      loop: "{{ download_files }}"
```

For production use, verify downloaded artifacts with trusted checksums or signatures.

# 🗁 Using `loop_control`

The `loop_control` keyword provides additional control over loop execution.

It supports:

* Custom loop variable names.
* Custom iteration labels.
* Pausing between iterations.
* Limiting the number of displayed loop results.
* Accessing iteration indexes.

Example:

```yaml
---
- name: Process Applications
  ansible.builtin.debug:
    msg: "Deploying {{ item }}"
  loop:
    - frontend
    - backend
    - worker
  loop_control:
    label: "{{ item }}"
    pause: 2
```

The `pause` option introduces a delay between iterations.

This can be useful when interacting with external systems that impose request limits or require spacing between operations.

# 🗁 Using Loop Indexes

Ansible exposes loop indexes through `loop_control.index_var`.

Example:

```yaml
---
- name: Process Application List
  ansible.builtin.debug:
    msg: "Index {{ application_index }}: {{ item }}"
  loop:
    - frontend
    - backend
    - worker
  loop_control:
    index_var: application_index
```

The index starts at zero.

You can also access the current iteration number using `ansible_loop.index` when extended loop information is enabled.

Example:

```yaml
---
- name: Display Iteration Information
  ansible.builtin.debug:
    msg: "Iteration {{ ansible_loop.index }} of {{ ansible_loop.length }}"
  loop:
    - frontend
    - backend
    - worker
  loop_control:
    extended: true
```

This is useful for progress messages and debugging.

# 🗁 Controlling Extended Loop Output

Extended loop information can contain references to the complete loop list.

For large collections, this can increase memory usage or produce unnecessarily large callback output.

Use:

```yaml
---
- name: Process Large Dataset
  ansible.builtin.debug:
    msg: "{{ item }}"
  loop: "{{ large_dataset }}"
  loop_control:
    extended: true
    extended_allitems: false
```

The `extended_allitems` setting avoids including the full list in each iteration's extended metadata.

# 🗁 Using `until` with Loops

The `until` keyword retries a task until a specified condition becomes true.

It can be combined with a loop so that each item is retried independently.

Example:

```yaml
---
- name: Check Application Endpoints
  ansible.builtin.uri:
    url: "{{ item }}"
    method: GET
    status_code: 200
  register: endpoint_results
  until: endpoint_results.status == 200
  retries: 5
  delay: 3
  loop:
    - https://frontend.example.com/health
    - https://backend.example.com/health
```

Each endpoint is checked independently.

Ansible retries an unsuccessful check according to the configured retry count and delay.

Use this approach for services that may need time to become available.

# 🗁 Using `register` with Loops

The `register` keyword captures the results of task execution.

When used with a loop, Ansible stores individual iteration results in a `results` list.

Example:

```yaml
---
- name: Check Application Services
  hosts: appservers

  tasks:
    - name: Check Services
      ansible.builtin.command:
        argv:
          - systemctl
          - is-active
          - "{{ item }}"
      register: service_status
      changed_when: false
      failed_when: false
      loop:
        - nginx
        - redis
        - cron
```

The registered result contains a structure similar to:

```yaml
service_status:
  changed: false
  results:
    - item: nginx
      rc: 0
      stdout: active

    - item: redis
      rc: 0
      stdout: active

    - item: cron
      rc: 0
      stdout: active
```

The actual result contains additional metadata, including task status and execution details.

# 🗁 Processing Registered Loop Results

You can iterate over registered results in a later task.

Example:

```yaml
---
- name: Display Service Results
  ansible.builtin.debug:
    msg: "{{ item.item }}: {{ item.stdout }}"
  loop: "{{ service_status.results }}"
```

Here:

* `item.item` refers to the original loop value.
* `item.stdout` contains the command output.

This pattern is useful when collecting information first and processing it afterward.

# 🗁 Looping with `when`

The `when` keyword can conditionally skip individual loop iterations.

Example:

```yaml
---
- name: Install Optional Packages
  ansible.builtin.package:
    name: "{{ item.name }}"
    state: present
  loop:
    - name: nginx
      enabled: true

    - name: redis
      enabled: false

    - name: git
      enabled: true
  when: item.enabled
```

Only entries with `enabled: true` are processed.

This is useful for optional components and environment-specific automation.

# 🗁 Filtering Loop Data

Jinja2 filters can transform a collection before Ansible iterates over it.

Example:

```yaml
---
- name: Process Enabled Applications
  hosts: localhost
  connection: local

  vars:
    applications:
      - name: frontend
        enabled: true

      - name: backend
        enabled: false

      - name: worker
        enabled: true

  tasks:
    - name: Display Enabled Applications
      ansible.builtin.debug:
        msg: "{{ item.name }}"
      loop: "{{ applications | selectattr('enabled', 'equalto', true) | list }}"
```

The `selectattr` filter selects dictionaries whose `enabled` property equals `true`.

The resulting list contains only the frontend and worker applications.

# 🗁 Nested Loops with `product`

The `product` filter generates combinations of values from multiple collections.

Example:

```yaml
---
- name: Generate Environment and Application Combinations
  hosts: localhost
  connection: local

  vars:
    environments:
      - development
      - production

    applications:
      - frontend
      - backend

  tasks:
    - name: Display Deployment Combinations
      ansible.builtin.debug:
        msg: "{{ item.0 }} - {{ item.1 }}"
      loop: "{{ environments | product(applications) | list }}"
```

Expected combinations:

```text
development - frontend
development - backend
production - frontend
production - backend
```

The `product` filter is useful when generating combinations of environments, regions, applications, or other resources.

# 🗁 Using `subelements`

The `subelements` filter is useful when a parent object contains a nested list.

Example:

```yaml
---
- name: Configure Application Permissions
  hosts: localhost
  connection: local

  vars:
    applications:
      - name: frontend
        permissions:
          - read
          - write

      - name: backend
        permissions:
          - read
          - execute

  tasks:
    - name: Display Application Permissions
      ansible.builtin.debug:
        msg: "{{ item.0.name }} requires {{ item.1 }}"
      loop: "{{ applications | subelements('permissions') }}"
```

The filter creates pairs containing the parent dictionary and each nested permission.

This avoids manually implementing nested iteration logic.

# 🗁 Nested Loops with `include_tasks`

Ansible supports task reuse through dynamic task inclusion.

You can use `include_tasks` inside a loop to process more complex task sequences for each item.

Example structure:

```text
ansible-project/
├── playbook.yml
└── tasks/
    └── configure-application.yml
```

Main playbook:

```yaml
---
- name: Configure Multiple Applications
  hosts: appservers

  vars:
    applications:
      - name: frontend
        port: 3000

      - name: backend
        port: 4000

  tasks:
    - name: Configure Each Application
      ansible.builtin.include_tasks: tasks/configure-application.yml
      loop: "{{ applications }}"
      loop_control:
        loop_var: application
```

Included task file:

`tasks/configure-application.yml`

```yaml
---
- name: Display Application Configuration
  ansible.builtin.debug:
    msg: >-
      Configuring {{ application.name }}
      on port {{ application.port }}
```

The included task file can access the custom loop variable `application`.

Dynamic inclusion is particularly useful when each loop iteration needs multiple tasks.

# 🗁 Using `import_tasks` with Loops

`import_tasks` is a static import mechanism.

It is processed before task execution and does not support a loop directly on the import statement in the same way as `include_tasks`.

For runtime iteration over a task file, use:

```yaml
- name: Process Each Application
  ansible.builtin.include_tasks: tasks/configure-application.yml
  loop: "{{ applications }}"
```

Understanding the distinction between static imports and dynamic includes helps prevent common task-reuse errors.

# 🗁 The `with_items` Keyword

`with_items` is an older looping syntax.

Example:

```yaml
---
- name: Install Packages
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  with_items:
    - nginx
    - git
    - curl
```

Modern Ansible playbooks should generally use `loop` instead:

```yaml
---
- name: Install Packages
  ansible.builtin.package:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - git
    - curl
```

The `with_items` syntax remains supported for backward compatibility.

# 🗁 Common `with_*` Loop Syntaxes

Older Ansible playbooks may contain several specialized looping keywords.

| Syntax | Purpose |
|---|---|
| `with_items` | Iterate over items |
| `with_list` | Iterate over a list |
| `with_dict` | Iterate over dictionary entries |
| `with_fileglob` | Iterate over matching files |
| `with_sequence` | Generate a sequence |
| `with_together` | Combine multiple lists by position |
| `with_nested` | Generate nested combinations |
| `with_subelements` | Iterate through nested lists |
| `with_random_choice` | Select a random item |

Many of these operations can be expressed using `loop` with Jinja2 filters.

Example: file globbing with a modern loop:

```yaml
---
- name: Process Configuration Files
  ansible.builtin.debug:
    msg: "{{ item }}"
  loop: "{{ lookup('ansible.builtin.fileglob', 'files/*.conf', wantlist=true) }}"
```

The `wantlist=true` option ensures that the lookup returns a list suitable for looping.

# 🗁 Looping Through Blocks

A block groups multiple tasks and supports shared directives such as `when`, `become`, and error handling.

A block itself cannot directly receive a `loop` keyword.

Use `include_tasks` when an entire sequence of tasks must be repeated.

Example:

```yaml
---
- name: Process Applications
  hosts: appservers

  vars:
    applications:
      - frontend
      - backend

  tasks:
    - name: Process Each Application
      ansible.builtin.include_tasks: tasks/application.yml
      loop: "{{ applications }}"
      loop_control:
        loop_var: application
```

Included file:

`tasks/application.yml`

```yaml
---
- name: Create Application Directory
  ansible.builtin.file:
    path: "/opt/{{ application }}"
    state: directory
    mode: "0755"

- name: Display Application
  ansible.builtin.debug:
    msg: "Configured {{ application }}"
```

This repeats the complete task sequence for each application.

# 🗁 Loop Performance Considerations

Loops can increase execution time when a large number of items are processed.

Consider these practices:

* Prefer module operations that accept complete lists when available.
* Avoid unnecessary shell commands inside loops.
* Use `loop_control.label` to keep output readable.
* Limit repeated external API requests.
* Use `pause` when rate limiting is necessary.
* Use asynchronous execution when supported and appropriate.
* Avoid unnecessarily large registered result structures.
* Use `include_tasks` only when multiple operations are required per iteration.

For example, installing ten packages through ten individual package operations may be less efficient than passing the entire package list to a package module.

# 🗁 Common Loop Errors

**Loop expects a list**

Cause:

The variable supplied to `loop` is not an iterable list of the expected structure.

Solution:

Verify the variable type and use filters such as `dict2items` when necessary.

**Undefined item property**

Example:

```text
'dict object' has no attribute 'name'
```

Cause:

The dictionary does not contain the referenced key.

Solution:

Check the loop data structure and variable names.

**Nested loop variable collision**

Cause:

Multiple nested loops use the same default `item` variable.

Solution:

Use `loop_control.loop_var` to assign distinct variable names.

**Incorrect registered result access**

Cause:

A loop registers results in a list rather than a single result structure.

Solution:

Use `registered_variable.results` to access individual iterations.

**Unexpected task skipping**

Cause:

A `when` condition evaluates to false for some loop items.

Solution:

Inspect the condition and the current item data.

**Unexpected sequence values**

Cause:

The `range` function uses an exclusive ending value.

Solution:

Review the starting and ending arguments.

# 🗁 Complete Example: Infrastructure Resource Management

Project structure:

```text
ansible-project/
├── inventory.ini
└── site.yml
```

Inventory:

`inventory.ini`

```ini
[appservers]
app01 ansible_host=192.168.1.10
app02 ansible_host=192.168.1.11
```

Playbook:

`site.yml`

```yaml
---
- name: Configure Application Infrastructure
  hosts: appservers
  become: true

  vars:
    packages:
      - nginx
      - git
      - curl

    directories:
      - /opt/application
      - /opt/application/logs
      - /opt/application/backups

    services:
      - nginx
      - cron

    application_users:
      - name: frontend
        shell: /bin/bash

      - name: backend
        shell: /bin/bash

  tasks:
    - name: Install Required Packages
      ansible.builtin.package:
        name: "{{ packages }}"
        state: present

    - name: Create Application Directories
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        owner: root
        group: root
        mode: "0755"
      loop: "{{ directories }}"

    - name: Create Application Users
      ansible.builtin.user:
        name: "{{ item.name }}"
        shell: "{{ item.shell }}"
        state: present
      loop: "{{ application_users }}"

    - name: Ensure Services Are Running
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop: "{{ services }}"

    - name: Verify Application Directories
      ansible.builtin.stat:
        path: "{{ item }}"
      register: directory_results
      loop: "{{ directories }}"

    - name: Display Directory Status
      ansible.builtin.debug:
        msg: >-
          {{ item.item }} exists:
          {{ item.stat.exists }}
      loop: "{{ directory_results.results }}"
```

Execute:

```bash
ansible-playbook -i inventory.ini site.yml
```

This playbook demonstrates how loops and list variables simplify infrastructure management across multiple servers.

# 🗁 Loop Best Practices

* Use `loop` instead of legacy `with_*` syntax for new playbooks.
* Define complex loop data in variables.
* Use descriptive custom loop variables.
* Use dictionaries for resources with multiple attributes.
* Use `dict2items` when iterating through dictionaries.
* Use filters to select and transform collections.
* Use `include_tasks` for repeated multi-task sequences.
* Use `register` carefully when processing loop results.
* Use `loop_control.label` to improve readability.
* Avoid unnecessary iterations when a module accepts a complete list.
* Validate input data before processing it.
* Keep nested loop structures readable and maintainable.

# 🗁 Summary

Ansible loops provide an efficient way to repeat tasks over collections of values.

Important concepts include:

* The `loop` keyword.
* Looping through lists and dictionaries.
* Custom loop variables.
* `dict2items` and `items2dict`.
* The `range` function.
* `loop_control`.
* Iteration indexes and labels.
* `until` and `register`.
* Conditional and filtered loops.
* Nested iteration with `product` and `subelements`.
* Dynamic task inclusion.
* Legacy `with_*` syntax.
* Loop performance and troubleshooting.

Loops reduce duplicated automation code, improve maintainability, and make Ansible playbooks more flexible when managing multiple infrastructure resources.
