# Windows Task Scheduler

Windows Task Scheduler is a built-in Windows management component that automatically executes programs, scripts, and system tasks according to predefined schedules or system events.

It is commonly used for system maintenance, backups, monitoring, automation, and administrative operations.

# 🗁 Task Scheduler Architecture

Task Scheduler uses tasks, triggers, actions, conditions, and settings to determine when and how an operation should execute.

```text
Task Scheduler
      |
      v
Scheduled Task
      |
      +---- Triggers
      |       |
      |       +---- Time-Based
      |       +---- Event-Based
      |       +---- Logon / Startup
      |
      +---- Conditions
      |
      +---- Actions
      |       |
      |       +---- Start Program
      |       +---- Run Script
      |       +---- Send Email (legacy)
      |
      +---- Settings
              |
              +---- Execution Limits
              +---- Retry Behavior
              +---- Multiple Instances
```

# 🗁 Task Scheduler Components

### 🖆 Task

A task is a configured operation that Windows executes automatically.

Examples:

* Run a backup script every day.
* Start an application when a user logs in.
* Perform maintenance at system startup.
* Execute a cleanup script weekly.

### 🖆 Trigger

A trigger defines when a task should start.

Common trigger types:

| Trigger | Description |
|---|---|
| One Time | Executes once at a specified time |
| Daily | Executes every day |
| Weekly | Executes on selected days |
| Monthly | Executes on selected dates or days |
| At Startup | Executes when Windows starts |
| At Logon | Executes when a user logs in |
| On an Event | Executes when a specified event occurs |
| On Idle | Executes when the computer becomes idle |

### 🖆 Action

An action defines what the task performs.

Common actions:

| Action | Description |
|---|---|
| Start a Program | Executes an application or script |
| Send an Email | Legacy action that is deprecated and unavailable for new tasks on modern Windows versions |
| Display a Message | Legacy action that is deprecated and unavailable for new tasks on modern Windows versions |

The most commonly used action is **Start a Program**.

### 🖆 Conditions

Conditions determine whether a task is allowed to execute.

Examples:

* Start only when the computer is idle.
* Start only when connected to AC power.
* Start only when a network connection is available.
* Stop when the computer switches to battery power.

### 🖆 Settings

Settings control task execution behavior.

Examples:

* Allow task execution on demand.
* Run task as soon as possible after a missed schedule.
* Restart after failure.
* Stop a task if it runs longer than a specified duration.
* Configure behavior when another instance is already running.

# 🗁 Open Task Scheduler

### 🖆 Using Run

Press:

```text
Win + R
```

Enter:

```text
taskschd.msc
```

### 🖆 Using PowerShell

```powershell
Start-Process taskschd.msc
```

### 🖆 Using Command Prompt

```cmd
control schedtasks
```

# 🗁 Task Scheduler Interface

The Task Scheduler console contains several important sections.

| Section | Purpose |
|---|---|
| Task Scheduler Library | Stores scheduled tasks |
| Task Scheduler Summary | Displays task activity and status |
| Active Tasks | Shows currently active scheduled tasks |
| Task History | Displays recorded task execution events |
| Actions Pane | Provides task management operations |

### 🖆 Task Scheduler Library

The Task Scheduler Library contains registered scheduled tasks.

Many Windows components and applications create their own task folders.

Example:

```text
Task Scheduler Library
|
+-- Microsoft
|   |
|   +-- Windows
|       |
|       +-- UpdateOrchestrator
|       +-- Windows Defender
|       +-- DiskCleanup
|
+-- Custom Tasks
```

# 🗁 Create a Scheduled Task

### 🖆 Using Task Scheduler GUI

1. Open Task Scheduler.
2. Select **Task Scheduler Library**.
3. Select **Create Basic Task**.
4. Enter a task name and description.
5. Select a trigger.
6. Configure the trigger schedule.
7. Select an action.
8. Configure the program or script.
9. Review the configuration.
10. Finish the wizard.

### 🖆 Create an Advanced Task

Select **Create Task** instead of **Create Basic Task** to configure:

* Security options.
* Multiple triggers.
* Multiple actions.
* Conditions.
* Advanced execution settings.

# 🗁 Scheduled Task Management with PowerShell

PowerShell provides the `ScheduledTasks` module for managing scheduled tasks.

### 🖆 Get-ScheduledTask

Display all registered tasks:

```powershell
Get-ScheduledTask
```

Display tasks from a specific folder:

```powershell
Get-ScheduledTask -TaskPath "\Microsoft\Windows\"
```

Find a task by name:

```powershell
Get-ScheduledTask -TaskName "MyBackupTask"
```

### 🖆 Get-ScheduledTaskInfo

Retrieve task execution information:

```powershell
Get-ScheduledTaskInfo -TaskName "MyBackupTask"
```

Important properties include:

| Property | Description |
|---|---|
| LastRunTime | Most recent execution time |
| LastTaskResult | Result code from the last execution |
| NextRunTime | Next scheduled execution |
| NumberOfMissedRuns | Number of missed executions |
| TaskName | Registered task name |

# 🗁 Create Scheduled Tasks with PowerShell

### 🖆 Define an Action

An action specifies the program or script to execute.

```powershell
$Action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument '-NoProfile -File "C:\Scripts\backup.ps1"'
```

### 🖆 Define a Daily Trigger

```powershell
$Trigger = New-ScheduledTaskTrigger `
    -Daily `
    -At "10:00AM"
```

### 🖆 Define a Weekly Trigger

```powershell
$Trigger = New-ScheduledTaskTrigger `
    -Weekly `
    -DaysOfWeek Monday, Friday `
    -At "09:00AM"
```

### 🖆 Define a Startup Trigger

```powershell
$Trigger = New-ScheduledTaskTrigger -AtStartup
```

### 🖆 Define a Logon Trigger

```powershell
$Trigger = New-ScheduledTaskTrigger -AtLogOn
```

### 🖆 Register a Scheduled Task

Register the task using the defined action and trigger:

```powershell
Register-ScheduledTask `
    -TaskName "MyBackupTask" `
    -Action $Action `
    -Trigger $Trigger `
    -Description "Runs the daily backup script"
```

### 🖆 Register a Task with a Specific User

```powershell
Register-ScheduledTask `
    -TaskName "MyBackupTask" `
    -Action $Action `
    -Trigger $Trigger `
    -User "DOMAIN\Administrator" `
    -Password "YourPassword"
```

This registration method stores credentials for the task. Use an appropriate managed service account or another supported credential-management approach in production environments.

# 🗁 Task Execution Management

### 🖆 Start a Scheduled Task

```powershell
Start-ScheduledTask -TaskName "MyBackupTask"
```

### 🖆 Stop a Running Task

```powershell
Stop-ScheduledTask -TaskName "MyBackupTask"
```

### 🖆 Enable a Task

```powershell
Enable-ScheduledTask -TaskName "MyBackupTask"
```

### 🖆 Disable a Task

```powershell
Disable-ScheduledTask -TaskName "MyBackupTask"
```

### 🖆 Unregister a Task

Remove a scheduled task:

```powershell
Unregister-ScheduledTask `
    -TaskName "MyBackupTask" `
    -Confirm:$false
```

# 🗁 Task Management with schtasks.exe

`schtasks.exe` is the Windows command-line utility for creating, querying, running, modifying, and deleting scheduled tasks.

### 🖆 Display Scheduled Tasks

```cmd
schtasks /query
```

Display detailed task information:

```cmd
schtasks /query /fo LIST /v
```

Display a specific task:

```cmd
schtasks /query /tn "\MyBackupTask" /fo LIST /v
```

### 🖆 Create a Scheduled Task

Create a daily task that runs at 10:00 AM:

```cmd
schtasks /create /tn "MyBackupTask" /tr "powershell.exe -File C:\Scripts\backup.ps1" /sc daily /st 10:00
```

### 🖆 Run a Task

```cmd
schtasks /run /tn "MyBackupTask"
```

### 🖆 End a Running Task

```cmd
schtasks /end /tn "MyBackupTask"
```

### 🖆 Enable a Task

```cmd
schtasks /change /tn "MyBackupTask" /enable
```

### 🖆 Disable a Task

```cmd
schtasks /change /tn "MyBackupTask" /disable
```

### 🖆 Delete a Task

```cmd
schtasks /delete /tn "MyBackupTask" /f
```

# 🗁 Task History and Troubleshooting

Task Scheduler records execution information in Windows Event Logs.

### 🖆 Enable Task History

1. Open Task Scheduler.
2. Select **Task Scheduler Library**.
3. Select **Enable All Tasks History** in the Actions pane.

### 🖆 Task Scheduler Event Log

The Task Scheduler operational log is located at:

```text
Microsoft-Windows-TaskScheduler/Operational
```

Retrieve recent events:

```powershell
Get-WinEvent `
    -LogName "Microsoft-Windows-TaskScheduler/Operational" `
    -MaxEvents 30
```

### 🖆 Inspect Task Information

```powershell
Get-ScheduledTaskInfo -TaskName "MyBackupTask" |
    Format-List *
```

### 🖆 Common Task Result Codes

| Result Code | Meaning |
|---|---|
| 0x0 | The operation completed successfully |
| 0x1 | Incorrect function or general execution failure |
| 0x2 | File not found |
| 0x41301 | Task is currently running |
| 0x41303 | Task has not yet run |
| 0x80070005 | Access denied |
| 0x80070002 | File not found |

The exact cause of a failure should be determined using the task history, action configuration, and associated event records.

# 🗁 Practical Automation Examples

### 🖆 Run a Daily Backup Script

Create a scheduled task that executes a backup script every day.

```powershell
$Action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument '-NoProfile -File "C:\Scripts\backup.ps1"'

$Trigger = New-ScheduledTaskTrigger `
    -Daily `
    -At "11:00PM"

Register-ScheduledTask `
    -TaskName "DailyBackup" `
    -Action $Action `
    -Trigger $Trigger `
    -Description "Daily system backup"
```

### 🖆 Run a Cleanup Script at Startup

```powershell
$Action = New-ScheduledTaskAction `
    -Execute "PowerShell.exe" `
    -Argument '-NoProfile -File "C:\Scripts\cleanup.ps1"'

$Trigger = New-ScheduledTaskTrigger -AtStartup

Register-ScheduledTask `
    -TaskName "StartupCleanup" `
    -Action $Action `
    -Trigger $Trigger
```

### 🖆 Generate a Scheduled Task Report

```powershell
Get-ScheduledTask |
    Select-Object TaskName, TaskPath, State |
    Export-Csv "C:\Reports\ScheduledTasks.csv" -NoTypeInformation
```

### 🖆 Find Disabled Tasks

```powershell
Get-ScheduledTask |
    Where-Object State -EQ "Disabled" |
    Select-Object TaskName, TaskPath, State
```

# 🗁 Best Practices

* Use descriptive task names and descriptions.
* Run tasks with the minimum required privileges.
* Use absolute paths for executable files and scripts.
* Verify that scripts work manually before scheduling them.
* Configure appropriate retry and failure-handling settings.
* Review task history when troubleshooting failures.
* Avoid modifying built-in Windows tasks without understanding their purpose.
* Monitor important automation tasks regularly.
* Store credentials securely and avoid hardcoding passwords in scripts.
