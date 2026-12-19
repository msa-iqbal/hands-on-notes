# Ansible Handlers

Ansible handlers are special tasks that execute only when notified by another task.

They are commonly used for operations that should happen only after a configuration change, such as restarting services, reloading configurations, or restarting applications.

For example, when Ansible updates an Nginx configuration file, it may need to reload Nginx to apply the changes.

Instead of restarting Nginx unconditionally on every playbook execution, a handler can restart it only when the configuration task reports a change.

Handlers help make automation more efficient, predictable, and idempotent.

# 🗁 What Are Ansible Handlers?

A handler is a special task defined under the `handlers` section of a play.

Unlike ordinary tasks, handlers do not execute immediately when Ansible encounters their definitions.

They execute when another task triggers them using the `notify` keyword.

Example:

```yaml
---
- name: Configure Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Update Nginx Configuration
      ansible.builtin.copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
        mode: "0644"
      notify: Restart Nginx

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

In this example:

1. Ansible copies the configuration file.
2. If the file changes, the task reports `changed`.
3. The task notifies the `Restart Nginx` handler.
4. Ansible executes the handler at the appropriate handler execution point.

If the configuration file is already correct, the task normally reports `ok`, and the handler is not triggered.

# 🗁 Tasks vs Handlers

Tasks and handlers both execute Ansible modules, but they have different execution behavior.

| Feature | Tasks | Handlers |
|---|---|---|
| Definition | Under `tasks` | Under `handlers` |
| Execution | Normally executes in declared order | Executes when notified |
| Trigger | Reached during normal task execution | Triggered by a notification |
| Repeated notifications | Executes as an ordinary task | Normally runs once per handler flush |
| Primary purpose | Perform automation operations | React to reported changes |
| Execution timing | During normal task processing | At handler flush points |

Handlers are particularly useful for operations that should happen only after a related change.

# 🗁 Defining a Handler

Handlers are defined using the `handlers` keyword at the play level.

Example:

```yaml
---
- name: Manage Application Service
  hosts: webservers

  tasks:
    - name: Update Application Configuration
      ansible.builtin.copy:
        src: files/app.conf
        dest: /etc/app.conf
      become: true
      notify: Restart Application

  handlers:
    - name: Restart Application
      ansible.builtin.service:
        name: application
        state: restarted
      become: true
```

The handler name must match the corresponding notification name unless another handler selection mechanism is used.

# 🗁 Using the Notify Keyword

The `notify` keyword connects a task to one or more handlers.

Example:

```yaml
tasks:
  - name: Update Nginx Configuration
    ansible.builtin.template:
      src: templates/nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Restart Nginx
```

Handler:

```yaml
handlers:
  - name: Restart Nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

The notification is triggered only when the task reports a change.

If the task fails, it does not normally notify the handler.

# 🗁 Handler Execution Order

Handlers do not execute immediately after the task that notifies them.

By default, notified handlers execute after the play's ordinary tasks have completed, at the handler flush point.

Example:

```yaml
---
- name: Configure Web Server
  hosts: webservers

  tasks:
    - name: First Task
      ansible.builtin.debug:
        msg: "Task 1"

    - name: Update Nginx Configuration
      ansible.builtin.copy:
        src: files/nginx.conf
        dest: /tmp/nginx.conf
      notify: Restart Nginx

    - name: Third Task
      ansible.builtin.debug:
        msg: "Task 3"

  handlers:
    - name: Restart Nginx
      ansible.builtin.debug:
        msg: "Restarting Nginx"
```

Execution flow:

```mermaid
flowchart TD
    A["Start Play"] --> B["Execute First Task"]
    B --> C["Update Configuration"]
    C --> D{"Configuration Changed?"}
    D -->|Yes| E["Notify Handler"]
    D -->|No| F["Continue Tasks"]
    E --> F
    F --> G["Execute Third Task"]
    G --> H["Reach Handler Flush Point"]
    H --> I["Execute Restart Handler"]
    I --> J["Finish Play"]
```

This allows multiple configuration tasks to complete before services are restarted.

# 🗁 Multiple Notifications

A single task can notify multiple handlers.

Example:

```yaml
tasks:
  - name: Update Application Configuration
    ansible.builtin.copy:
      src: files/application.conf
      dest: /etc/application.conf
    notify:
      - Restart Application
      - Reload Monitoring Agent
```

Handlers:

```yaml
handlers:
  - name: Restart Application
    ansible.builtin.service:
      name: application
      state: restarted

  - name: Reload Monitoring Agent
    ansible.builtin.service:
      name: monitoring-agent
      state: reloaded
```

When the task reports a change, both handlers are notified.

The handlers execute in the order in which they are defined, not necessarily the order in which they were listed in the notification.

# 🗁 Multiple Tasks Notifying One Handler

Multiple tasks can notify the same handler.

Example:

```yaml
tasks:
  - name: Update Nginx Main Configuration
    ansible.builtin.copy:
      src: files/nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: Restart Nginx

  - name: Update Nginx Virtual Host
    ansible.builtin.copy:
      src: files/site.conf
      dest: /etc/nginx/conf.d/site.conf
    notify: Restart Nginx

handlers:
  - name: Restart Nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

Even if both tasks report changes, the handler normally executes only once during that handler flush.

This prevents unnecessary repeated service restarts.

# 🗁 Handler Deduplication

Ansible deduplicates handler notifications.

Consider:

```yaml
tasks:
  - name: Update Configuration A
    ansible.builtin.copy:
      src: files/config-a.conf
      dest: /etc/config-a.conf
    notify: Restart Application

  - name: Update Configuration B
    ansible.builtin.copy:
      src: files/config-b.conf
      dest: /etc/config-b.conf
    notify: Restart Application

handlers:
  - name: Restart Application
    ansible.builtin.service:
      name: application
      state: restarted
```

If both files change, the same handler is normally executed once at the next flush point.

This is particularly useful when multiple configuration files affect the same service.

# 🗁 Handler Names and Listen Topics

Ansible supports `listen` to allow handlers to subscribe to notification topics.

This separates notification names from individual handler names.

Example:

```yaml
tasks:
  - name: Update Application Configuration
    ansible.builtin.copy:
      src: files/app.conf
      dest: /etc/app.conf
    notify: application configuration changed

handlers:
  - name: Restart Application
    ansible.builtin.service:
      name: application
      state: restarted
    listen: application configuration changed

  - name: Reload Monitoring
    ansible.builtin.service:
      name: monitoring-agent
      state: reloaded
    listen: application configuration changed
```

The notification topic is:

```yaml
notify: application configuration changed
```

Both handlers listen to that topic.

This approach is useful when several operations should respond to the same event.

# 🗁 Flushing Handlers

The `ansible.builtin.meta` module supports the `flush_handlers` action.

It forces pending notified handlers to execute immediately instead of waiting for the normal handler flush point.

Example:

```yaml
---
- name: Configure Web Server
  hosts: webservers
  become: true

  tasks:
    - name: Update Nginx Configuration
      ansible.builtin.copy:
        src: files/nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: Restart Nginx

    - name: Execute Pending Handlers
      ansible.builtin.meta: flush_handlers

    - name: Verify Nginx Service
      ansible.builtin.command:
        cmd: systemctl is-active nginx
      changed_when: false

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

The handler executes before the verification task.

This is useful when subsequent tasks depend on changes being applied immediately.

# 🗁 Handlers and Failed Tasks

By default, a host that encounters a failed task may not execute its previously notified handlers later in the play.

This can leave a system with modified configuration files that have not yet been applied to a running service.

The `force_handlers` setting allows notified handlers to run even when a later task fails, provided the host remains reachable and handler execution is otherwise possible.

Example:

```yaml
---
- name: Configure Application
  hosts: webservers
  become: true
  force_handlers: true

  tasks:
    - name: Update Application Configuration
      ansible.builtin.copy:
        src: files/app.conf
        dest: /etc/application.conf
      notify: Restart Application

    - name: Execute Validation
      ansible.builtin.command:
        cmd: /usr/local/bin/validate-application
      changed_when: false

  handlers:
    - name: Restart Application
      ansible.builtin.service:
        name: application
        state: restarted
```

If the validation task fails after the configuration changes, the notified handler can still execute.

Use this behavior carefully because restarting a service after a failed validation may not always be desirable.

# 🗁 Handlers with Templates

Handlers are commonly used with the template module.

Example project structure:

```text
ansible-handler-lab/
├── inventory/
│   └── hosts.ini
├── templates/
│   └── nginx.conf.j2
└── site.yml
```

Template:

`templates/nginx.conf.j2`

```nginx
server {
    listen {{ nginx_port }};
    server_name {{ server_name }};

    root {{ document_root }};

    location / {
        index index.html;
    }
}
```

Playbook:

```yaml
---
- name: Configure Nginx
  hosts: webservers
  become: true

  vars:
    nginx_port: 80
    server_name: example.com
    document_root: /var/www/html

  tasks:
    - name: Generate Nginx Configuration
      ansible.builtin.template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/conf.d/application.conf
        owner: root
        group: root
        mode: "0644"
      notify: Reload Nginx

  handlers:
    - name: Reload Nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

When the rendered configuration differs from the existing file, Ansible updates it and notifies the handler.

If the rendered content is unchanged, the handler is not triggered.

# 🗁 Handlers and Service Management

Handlers are frequently used for service operations.

Common examples include:

**Restart a service**

```yaml
handlers:
  - name: Restart Nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

**Reload a service**

```yaml
handlers:
  - name: Reload Nginx
    ansible.builtin.service:
      name: nginx
      state: reloaded
```

**Restart an application**

```yaml
handlers:
  - name: Restart Application
    ansible.builtin.service:
      name: application
      state: restarted
```

Choose between restarting and reloading based on the service's capabilities and the type of configuration change.

# 🗁 Handler Execution with Loops

When a task containing a loop notifies a handler, the handler is triggered if at least one loop iteration reports a change.

Example:

```yaml
tasks:
  - name: Install Application Packages
    ansible.builtin.package:
      name: "{{ item }}"
      state: present
    become: true
    loop:
      - nginx
      - curl
      - git
    notify: Restart Application

handlers:
  - name: Restart Application
    ansible.builtin.service:
      name: application
      state: restarted
```

The handler is normally executed once at the next flush point, even if several loop iterations report changes.

# 🗁 Handler Naming Considerations

Handler names are used to identify notification targets.

Example:

```yaml
tasks:
  - name: Update Configuration
    ansible.builtin.copy:
      src: files/app.conf
      dest: /etc/app.conf
    notify: Restart Application

handlers:
  - name: Restart Application
    ansible.builtin.service:
      name: application
      state: restarted
```

Use clear and unique handler names.

Handler names can also be affected by templating and handler insertion order when roles and imported tasks are involved.

For larger projects, `listen` topics can provide a more flexible notification interface.

# 🗁 Handlers and Tags

Handlers can also have tags.

Example:

```yaml
handlers:
  - name: Restart Nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
    tags:
      - service
```

Handler execution is primarily controlled by notification.

Tag selection can affect whether a handler is eligible to execute, so test tag-based execution carefully when handlers are involved.

# 🗁 Practical Example: Application Deployment

Create a playbook that deploys an application configuration and restarts its service only when required.

Project structure:

```text
ansible-deployment/
├── inventory/
│   └── hosts.ini
├── files/
│   └── application.conf
└── site.yml
```

Configuration file:

`files/application.conf`

```ini
[application]
name=inventory-api
port=3000
environment=production
```

Playbook:

`site.yml`

```yaml
---
- name: Deploy Application Configuration
  hosts: webservers
  become: true

  tasks:
    - name: Ensure Application Directory Exists
      ansible.builtin.file:
        path: /etc/inventory-api
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Deploy Application Configuration
      ansible.builtin.copy:
        src: files/application.conf
        dest: /etc/inventory-api/application.conf
        owner: root
        group: root
        mode: "0644"
      notify:
        - Restart Inventory API
        - Reload Monitoring Agent

  handlers:
    - name: Restart Inventory API
      ansible.builtin.service:
        name: inventory-api
        state: restarted

    - name: Reload Monitoring Agent
      ansible.builtin.service:
        name: monitoring-agent
        state: reloaded
```

Execute:

```bash
ansible-playbook -i inventory/hosts.ini site.yml
```

Expected behavior:

1. Ansible creates the application directory if necessary.
2. Ansible copies the configuration file.
3. If the configuration changes, both handlers are notified.
4. Ansible executes the handlers at the handler flush point.
5. If the configuration is already correct, the handlers are not triggered.

The services must exist on the managed hosts for their corresponding handlers to succeed.

# 🗁 Handler Best Practices

* Use handlers for operations triggered by configuration changes.
* Give handlers descriptive and unique names.
* Use `notify` only when a task should trigger a follow-up operation.
* Prefer reload over restart when the service supports a safe reload.
* Use `listen` when multiple handlers respond to the same event.
* Use `flush_handlers` when later tasks depend on immediate handler execution.
* Understand the effect of task failures on pending handlers.
* Use `force_handlers` only when its behavior is appropriate.
* Avoid unnecessary service restarts.
* Test handlers when combining them with tags, roles, and imported tasks.
* Keep ordinary tasks and event-driven operations logically separated.

# 🗁 Summary

Ansible handlers provide event-driven task execution based on changes reported by ordinary tasks.

Important concepts include:

* Handler definitions.
* The `notify` keyword.
* Handler execution order.
* Multiple notifications.
* Notification deduplication.
* `listen` topics.
* Handler flushing.
* Failed task behavior.
* `force_handlers`.
* Service restarts and reloads.
* Handler integration with templates and loops.

Handlers make Ansible automation more efficient by ensuring that follow-up operations execute only when necessary.
