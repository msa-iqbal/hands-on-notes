# Create a Scheduled Task in Windows

Windows Task Scheduler is a built-in management tool that allows administrators and users to execute programs, scripts, and system operations automatically according to predefined schedules or system events.

Scheduled tasks are commonly used for automated backups, maintenance operations, log cleanup, monitoring scripts, application updates, and recurring administrative activities.

Windows supports task creation through Task Scheduler, Command Prompt, PowerShell, and the `schtasks` command-line utility.

This guide explains how to create, configure, execute, monitor, troubleshoot, and manage scheduled tasks.

# 🗁 Objectives

By completing this guide, you will be able to:

* Understand Windows Task Scheduler.
* Create scheduled tasks using the graphical interface.
* Create tasks using PowerShell.
* Create tasks using `schtasks`.
* Configure task triggers and execution conditions.
* Run programs and scripts automatically.
* Configure task permissions and execution accounts.
* Manage existing scheduled tasks.
* Inspect task history and execution results.
* Troubleshoot common scheduling problems.

# 🗁 Requirements

* Windows 10, Windows 11, or Windows Server.
* A standard user account for tasks that only require user-level permissions.
* Administrator privileges for tasks requiring elevated privileges or system-level configuration.
* A program, script, or command to execute.
* Appropriate permissions for the task's execution account.

# 🗁 Understand Windows Task Scheduler

Task Scheduler is a Windows component that manages automated task execution.

A scheduled task consists of several configuration elements:

| Component | Description |
|---|---|
| Task | The complete automation configuration |
| Trigger | Defines when the task starts |
| Action | Defines what the task executes |
| Conditions | Defines requirements that must be satisfied before execution |
| Settings | Controls task behavior and execution policies |
| Principal | Defines the account and security context used to run the task |

For example, a backup task might execute a PowerShell script every day at 10:00 PM.

```mermaid
flowchart TD
    A["Scheduled Task"] --> B["Trigger"]
    A --> C["Action"]
    A --> D["Conditions"]
    A --> E["Settings"]
    A --> F["Security Principal"]
    B --> G["Task Becomes Eligible"]
    D --> H["Condition Evaluation"]
    H --> I["Execute Action"]
    C --> I
    E --> I
    F --> I
    I --> J["Task Result and History"]
```

# 🗁 Understand Task Triggers

A trigger determines when Windows should start a scheduled task.

Common trigger types include:

| Trigger | Description |
|---|---|
| One time | Runs once at a specified date and time |
| Daily | Runs every specified number of days |
| Weekly | Runs on selected days of the week |
| Monthly | Runs on selected dates or days |
| At log on | Runs when a user signs in |
| At startup | Runs when Windows starts |
| On idle | Runs when the computer becomes idle |
| On an event | Runs when a specified Windows event occurs |

A task can have multiple triggers.

For example, a maintenance task can run both at system startup and every day at a scheduled time.

# 🗁 Understand Task Actions

An action specifies what Task Scheduler executes.

The most common action is **Start a program**.

Examples include:

* Run a PowerShell script.
* Execute a batch file.
* Launch an application.
* Run a command-line utility.
* Execute a maintenance script.

A scheduled task can contain multiple actions, which execute in their configured order.

# 🗁 Step 1: Open Task Scheduler

There are several ways to open Task Scheduler.

**Using the Start menu**

1. Open Start.
2. Search for `Task Scheduler`.
3. Select the application.

**Using Run**

Press `Win + R` and execute:

```text
taskschd.msc
```

**Using Command Prompt**

```cmd
taskschd.msc
```

**Using PowerShell**

```powershell
taskschd.msc
```

The Task Scheduler window contains:

* Task Scheduler Library.
* Task Scheduler Summary.
* Actions panel.
* Task status and history information.

# 🗁 Step 2: Create a Basic Scheduled Task

The Create Basic Task Wizard provides a simplified interface for common scheduling requirements.

1. Open Task Scheduler.
2. Select **Task Scheduler Library**.
3. Click **Create Basic Task** in the Actions panel.
4. Enter a task name.
5. Optionally provide a description.
6. Click **Next**.

Example:

| Property | Value |
|---|---|
| Name | Daily Backup |
| Description | Executes the daily backup script |
| Trigger | Daily |
| Start time | 10:00 PM |

Continue through the wizard to configure the trigger and action.

# 🗁 Step 3: Configure the Trigger

Select the required trigger.

For example, to run a backup every day:

1. Select **Daily**.
2. Click **Next**.
3. Choose the start date.
4. Set the start time.
5. Configure the recurrence interval.
6. Click **Next**.

Example configuration:

```text
Start date: 2026-12-05
Start time: 10:00 PM
Recur every: 1 day
```

The date and time are examples. Choose the schedule appropriate for your environment.

# 🗁 Step 4: Configure the Task Action

Select **Start a program**.

For example, to execute a PowerShell script:

**Program/script:**

```text
powershell.exe
```

**Add arguments:**

```text
-NoProfile -NonInteractive -File "C:\Scripts\backup.ps1"
```

**Start in:**

```text
C:\Scripts
```

The Start in field specifies the working directory. It should contain the directory path without surrounding quotation marks.

Click **Next**, review the configuration, and select **Finish**.

The basic task is now created.

# 🗁 Step 5: Create an Advanced Scheduled Task

The Create Task option provides more configuration controls than the basic wizard.

1. Open Task Scheduler.
2. Select **Task Scheduler Library**.
3. Click **Create Task**.
4. Enter a descriptive task name.
5. Add a description.
6. Configure the security options.
7. Configure triggers.
8. Configure actions.
9. Configure conditions.
10. Configure additional settings.
11. Click **OK** to save the task.

Example:

| Property | Configuration |
|---|---|
| Name | Daily Backup |
| Run whether user is logged on or not | Enabled when required |
| Run with highest privileges | Enabled only if required |
| Trigger | Daily at 10:00 PM |
| Action | Start PowerShell |
| Conditions | Configured according to system requirements |

# 🗁 Step 6: Configure Task Security Options

The General tab contains important security settings.

**Run only when user is logged on**

The task runs only when the configured user is signed in.

This is appropriate for interactive applications that require an active desktop session.

**Run whether user is logged on or not**

The task can run without an interactive user session.

Windows may request the account password when saving the task.

**Run with highest privileges**

Enables the task to run with elevated privileges when supported by the selected account and security configuration.

Use this option only when the task requires administrative permissions.

**Configure for**

Select the appropriate Windows version or compatibility target.

Choose the configuration supported by the target system.

# 🗁 Step 7: Configure Multiple Triggers

A task can contain multiple triggers.

For example, a monitoring script can run at system startup and every hour.

In the Triggers tab:

1. Click **New**.
2. Select **At startup**.
3. Configure any required delay.
4. Click **OK**.
5. Click **New** again.
6. Select **Daily**.
7. Configure the recurrence interval.
8. Open **Advanced settings** if additional scheduling controls are needed.
9. Save the triggers.

Example:

| Trigger | Configuration |
|---|---|
| Startup | Run when Windows starts |
| Daily | Repeat every day |
| Repeat interval | Every 1 hour |
| Duration | Indefinitely, while the trigger remains active |

The exact available trigger options depend on the selected trigger type.

# 🗁 Step 8: Configure Task Conditions

The Conditions tab controls whether a task is eligible to run under specific system conditions.

Common options include:

**Start the task only if the computer is idle**

Useful for maintenance operations that should not interfere with active work.

**Start the task only if the computer is on AC power**

Useful for laptops where a task should not run on battery power.

**Stop if the computer switches to battery power**

Can prevent power-intensive operations from continuing after a laptop disconnects from AC power.

**Wake the computer to run this task**

Allows Windows to wake a supported sleeping computer for task execution.

Wake behavior depends on the device's power configuration and hardware support.

**Start only if the following network connection is available**

Useful for tasks that require network access.

Configure conditions according to the task's operational requirements.

# 🗁 Step 9: Configure Task Settings

The Settings tab controls how Windows handles task execution.

Important options include:

| Setting | Purpose |
|---|---|
| Allow task to be run on demand | Allows manual execution |
| Run task as soon as possible after a scheduled start is missed | Executes missed tasks when possible |
| If the task fails, restart every | Configures retry behavior |
| Stop the task if it runs longer than | Prevents indefinite execution |
| If the running task does not end when requested, force it to stop | Controls termination behavior |
| If the task is already running | Defines behavior for overlapping executions |

For a backup task, a reasonable example might be:

```text
Allow task to be run on demand: Enabled
Run as soon as possible after a missed start: Enabled
If task fails, restart every: 10 minutes
Attempt restart up to: 3 times
Stop task if running longer than: 2 hours
If already running: Do not start a new instance
```

Choose values according to the expected execution time and operational requirements.

# 🗁 Step 10: Create a Scheduled Task Using PowerShell

PowerShell provides the ScheduledTasks module for managing scheduled tasks.

Create a simple daily task that launches a PowerShell script.

Define the action:

```powershell
$Action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument '-NoProfile -NonInteractive -File "C:\Scripts\backup.ps1"'
```

Define the daily trigger:

```powershell
$Trigger = New-ScheduledTaskTrigger `
    -Daily `
    -At "10:00PM"
```

Define task settings:

```powershell
$Settings = New-ScheduledTaskSettingsSet `
    -StartWhenAvailable `
    -ExecutionTimeLimit (New-TimeSpan -Hours 2) `
    -MultipleInstances IgnoreNew
```

Register the task:

```powershell
Register-ScheduledTask `
    -TaskName "Daily Backup" `
    -Description "Runs the daily backup script." `
    -Action $Action `
    -Trigger $Trigger `
    -Settings $Settings `
    -User "$env:USERDOMAIN\$env:USERNAME"
```

The task is registered under the current user's account.

Depending on the account and task configuration, Windows may require additional authentication or permissions.

# 🗁 Step 11: Create a Task That Runs at Startup

To run a script when Windows starts:

Define the action:

```powershell
$Action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument '-NoProfile -NonInteractive -File "C:\Scripts\startup.ps1"'
```

Define the startup trigger:

```powershell
$Trigger = New-ScheduledTaskTrigger -AtStartup
```

Configure a delay:

```powershell
$Trigger.Delay = "PT30S"
```

Register the task:

```powershell
Register-ScheduledTask `
    -TaskName "Startup Maintenance" `
    -Action $Action `
    -Trigger $Trigger `
    -Description "Runs a maintenance script after Windows startup."
```

The delay uses a duration format. `PT30S` represents 30 seconds.

For tasks that require network connectivity, consider an appropriate delay and retry strategy rather than assuming network services are immediately available.

# 🗁 Step 12: Create a Task That Runs at User Logon

To execute a script when a user signs in:

```powershell
$Action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument '-NoProfile -File "C:\Scripts\user-logon.ps1"'

$Trigger = New-ScheduledTaskTrigger -AtLogOn

Register-ScheduledTask `
    -TaskName "User Logon Script" `
    -Action $Action `
    -Trigger $Trigger `
    -Description "Runs a script when a user logs on."
```

To target a specific user:

```powershell
$Trigger = New-ScheduledTaskTrigger `
    -AtLogOn `
    -User "DOMAIN\username"
```

Replace the example domain and username with the intended account.

# 🗁 Step 13: Create a Scheduled Task Using schtasks

Windows includes the `schtasks` command-line utility.

Basic syntax:

```cmd
schtasks /create /tn "TaskName" /tr "Command" /sc Schedule
```

Create a daily task:

```cmd
schtasks /create /tn "Daily Backup" /tr "powershell.exe -NoProfile -File C:\Scripts\backup.ps1" /sc daily /st 22:00
```

Create a task that runs weekly:

```cmd
schtasks /create /tn "Weekly Cleanup" /tr "powershell.exe -NoProfile -File C:\Scripts\cleanup.ps1" /sc weekly /d SUN /st 23:00
```

Create a task that runs at system startup:

```cmd
schtasks /create /tn "Startup Maintenance" /tr "powershell.exe -NoProfile -File C:\Scripts\startup.ps1" /sc onstart
```

Create a task that runs at user logon:

```cmd
schtasks /create /tn "Logon Script" /tr "powershell.exe -NoProfile -File C:\Scripts\logon.ps1" /sc onlogon
```

The exact account and privilege behavior depend on the task options and execution context.

# 🗁 Step 14: Configure Task Execution Under a Specific Account

Tasks can run under different Windows accounts.

Using PowerShell:

```powershell
$Action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument '-NoProfile -File "C:\Scripts\maintenance.ps1"'

$Trigger = New-ScheduledTaskTrigger -Daily -At "11:00PM"

Register-ScheduledTask `
    -TaskName "Nightly Maintenance" `
    -Action $Action `
    -Trigger $Trigger `
    -User "DOMAIN\service-account" `
    -Password (Read-Host "Enter task account password" -AsSecureString | ConvertFrom-SecureString)
```

For production use, do not pass a converted secure string directly as the `-Password` value. The `Register-ScheduledTask -Password` parameter expects a plain-text password string.

A more direct interactive example is:

```powershell
$Password = Read-Host "Enter task account password"

Register-ScheduledTask `
    -TaskName "Nightly Maintenance" `
    -Action $Action `
    -Trigger $Trigger `
    -User "DOMAIN\service-account" `
    -Password $Password
```

This approach exposes the password as a PowerShell string in memory. Prefer Task Scheduler's credential prompt or an approved service-account and managed-service-account strategy for production deployments.

For accounts that should not require password storage, evaluate supported service-account options and the task's required logon type.

# 🗁 Step 15: Run a Scheduled Task Manually

You can execute a scheduled task without waiting for its configured trigger.

Using Task Scheduler:

1. Open Task Scheduler.
2. Locate the task.
3. Right-click it.
4. Select **Run**.

Using PowerShell:

```powershell
Start-ScheduledTask -TaskName "Daily Backup"
```

Using Command Prompt:

```cmd
schtasks /run /tn "Daily Backup"
```

Manual execution is useful for testing task configuration.

# 🗁 Step 16: View Scheduled Tasks

List scheduled tasks using PowerShell:

```powershell
Get-ScheduledTask
```

Retrieve a specific task:

```powershell
Get-ScheduledTask -TaskName "Daily Backup"
```

View task details:

```powershell
Get-ScheduledTask -TaskName "Daily Backup" |
    Format-List *
```

List tasks using Command Prompt:

```cmd
schtasks /query
```

Display detailed task information:

```cmd
schtasks /query /tn "Daily Backup" /v /fo LIST
```

Export task information:

```cmd
schtasks /query /tn "Daily Backup" /xml
```

The XML output represents the task definition and can be used to inspect its configuration.

# 🗁 Step 17: Check Task Execution History

Task Scheduler maintains execution information that helps administrators troubleshoot failures.

In Task Scheduler:

1. Open the Task Scheduler Library.
2. Select the required task.
3. Open the **History** tab.
4. Review trigger, action, and completion events.

If history is disabled:

1. Select **Task Scheduler Library**.
2. In the Actions panel, click **Enable All Tasks History**.

Using PowerShell, inspect task information:

```powershell
Get-ScheduledTaskInfo -TaskName "Daily Backup"
```

Important properties include:

* LastRunTime
* LastTaskResult
* NextRunTime
* NumberOfMissedRuns

A successful task execution commonly reports a last task result of `0`.

A task can also report success even when the program it launched encountered an application-level problem. Inspect the script's logs and output when necessary.

# 🗁 Step 18: Update an Existing Scheduled Task

You can update a task's action, trigger, or settings without deleting the entire task.

Example: Replace the action of an existing task.

```powershell
$NewAction = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument '-NoProfile -File "C:\Scripts\updated-backup.ps1"'

Set-ScheduledTask `
    -TaskName "Daily Backup" `
    -Action $NewAction
```

Update the trigger:

```powershell
$NewTrigger = New-ScheduledTaskTrigger `
    -Daily `
    -At "11:00PM"

Set-ScheduledTask `
    -TaskName "Daily Backup" `
    -Trigger $NewTrigger
```

Using the graphical interface:

1. Open Task Scheduler.
2. Find the task.
3. Right-click it.
4. Select **Properties**.
5. Modify the required tabs.
6. Save the changes.

# 🗁 Step 19: Disable and Enable a Scheduled Task

Disable a task temporarily:

```powershell
Disable-ScheduledTask -TaskName "Daily Backup"
```

Enable it again:

```powershell
Enable-ScheduledTask -TaskName "Daily Backup"
```

Using Command Prompt:

```cmd
schtasks /change /tn "Daily Backup" /disable
```

Enable it:

```cmd
schtasks /change /tn "Daily Backup" /enable
```

Disabling a task prevents its normal scheduled triggers from starting it. It does not necessarily terminate an instance that is already running.

# 🗁 Step 20: Delete a Scheduled Task

Delete a task using PowerShell:

```powershell
Unregister-ScheduledTask `
    -TaskName "Daily Backup" `
    -Confirm:$false
```

Delete a task using Command Prompt:

```cmd
schtasks /delete /tn "Daily Backup" /f
```

Delete a task using Task Scheduler:

1. Open Task Scheduler.
2. Locate the task.
3. Right-click it.
4. Select **Delete**.
5. Confirm the operation.

Deleting a scheduled task removes its scheduling configuration. It does not automatically delete the scripts or files that the task executed.

# 🗁 Step 21: Create a Scheduled Log Cleanup Task

A practical administrative example is deleting old log files automatically.

Create a script:

```text
C:\Scripts\cleanup-logs.ps1
```

Script:

```powershell
$LogDirectory = "C:\Application\Logs"
$RetentionDays = 30

if (-not (Test-Path -LiteralPath $LogDirectory)) {
    throw "Log directory does not exist: $LogDirectory"
}

$CutoffDate = (Get-Date).AddDays(-$RetentionDays)

$OldFiles = Get-ChildItem `
    -LiteralPath $LogDirectory `
    -File `
    -Recurse |
    Where-Object {
        $_.LastWriteTime -lt $CutoffDate
    }

foreach ($File in $OldFiles) {
    Remove-Item -LiteralPath $File.FullName -Force
}

Write-Host "Log cleanup completed."
Write-Host "Removed files: $($OldFiles.Count)"
```

Test the script manually before scheduling it.

Create the scheduled task:

```powershell
$Action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument '-NoProfile -NonInteractive -File "C:\Scripts\cleanup-logs.ps1"'

$Trigger = New-ScheduledTaskTrigger `
    -Daily `
    -At "01:00AM"

Register-ScheduledTask `
    -TaskName "Daily Log Cleanup" `
    -Action $Action `
    -Trigger $Trigger `
    -Description "Removes application log files older than 30 days."
```

The execution account must have permission to read and delete files in the configured log directory.

For production use, consider adding logging, a dry-run mode, and safeguards for the target directory.

# 🗁 Step 22: Create a Scheduled Task with Logging

Logging helps administrators identify whether an automated task ran successfully.

Example PowerShell script:

```powershell
$LogFile = "C:\Logs\backup-task.log"

$LogDirectory = Split-Path -Parent $LogFile

if (-not (Test-Path -LiteralPath $LogDirectory)) {
    New-Item `
        -Path $LogDirectory `
        -ItemType Directory `
        -Force | Out-Null
}

$Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

try {
    Add-Content `
        -Path $LogFile `
        -Value "[$Timestamp] Backup task started."

    & "C:\Scripts\backup.ps1"

    if ($LASTEXITCODE -ne 0 -and $null -ne $LASTEXITCODE) {
        throw "Backup process returned exit code $LASTEXITCODE."
    }

    $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    Add-Content `
        -Path $LogFile `
        -Value "[$Timestamp] Backup task completed successfully."
}
catch {
    $Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    Add-Content `
        -Path $LogFile `
        -Value "[$Timestamp] ERROR: $($_.Exception.Message)"

    exit 1
}
```

This example assumes that the backup script's result can be evaluated through the process exit code or PowerShell error handling. Ensure the backup script itself reports failures correctly.

Configure the scheduled task to execute the logging script.

For more reliable production logging, use structured logs and a clear exit-code contract for every script.

# 🗁 Step 23: Troubleshoot Common Scheduled Task Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Task does not start | Trigger configuration is incorrect | Verify the trigger and next run time |
| Task fails with access denied | Execution account lacks permissions | Review account privileges and file permissions |
| Script works manually but fails when scheduled | Different working directory or environment | Use absolute paths and configure the Start in directory |
| Task runs only when user is logged on | Interactive execution configuration | Review the logon type and task security settings |
| Task starts but does not finish | Script hangs or waits for input | Use non-interactive execution and time limits |
| Task misses execution | Computer was unavailable or conditions were not satisfied | Review missed-start settings and conditions |
| Network resource unavailable | Network is not ready when the task starts | Add retry logic and connectivity checks |
| Task runs multiple times | Multiple triggers or overlapping instances | Review triggers and instance policy |
| Last task result is nonzero | Action or application failed | Inspect task history and application logs |
| PowerShell script is blocked | Execution policy or security controls | Review script signing and organizational policy |

Useful diagnostic commands:

Inspect task information:

```powershell
Get-ScheduledTaskInfo -TaskName "Daily Backup"
```

Inspect task status:

```powershell
Get-ScheduledTask -TaskName "Daily Backup"
```

Inspect detailed task configuration:

```cmd
schtasks /query /tn "Daily Backup" /v /fo LIST
```

Inspect the Task Scheduler operational log:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-TaskScheduler/Operational" -MaxEvents 30 |
    Select-Object TimeCreated, Id, LevelDisplayName, Message
```

Check whether a script exists:

```powershell
Test-Path "C:\Scripts\backup.ps1"
```

Check the PowerShell executable:

```powershell
Get-Command powershell.exe
```

# 🗁 Step 24: Security Best Practices

**1. Use least-privilege accounts**

Run scheduled tasks with only the permissions required for their operations.

**2. Avoid unnecessary highest privileges**

Do not enable elevated execution unless the task genuinely requires it.

**3. Protect task scripts**

Restrict modification permissions on scripts executed by privileged scheduled tasks.

**4. Avoid hardcoded credentials**

Do not store account passwords directly in scripts or command arguments.

**5. Use absolute paths**

Specify complete paths for executables, scripts, log files, and data directories.

**6. Configure execution limits**

Set appropriate time limits and retry policies for long-running operations.

**7. Monitor task execution**

Review task history, exit codes, and application logs.

**8. Prevent overlapping execution**

Choose an appropriate multiple-instance policy for tasks that must not run concurrently.

**9. Validate task inputs**

Check paths, parameters, and required resources before performing destructive operations.

**10. Review scheduled tasks periodically**

Remove obsolete tasks and review their execution accounts and permissions.

# 🗁 Final Verification Checklist

* [ ] Identify the automation requirement.
* [ ] Prepare and manually test the script or command.
* [ ] Choose the appropriate task name and description.
* [ ] Configure the correct trigger.
* [ ] Configure the action with absolute paths.
* [ ] Specify the correct working directory.
* [ ] Select the appropriate execution account.
* [ ] Configure required permissions.
* [ ] Review conditions and execution settings.
* [ ] Save the task.
* [ ] Run the task manually.
* [ ] Verify its execution result and logs.
* [ ] Confirm the next scheduled execution.
* [ ] Document the task's purpose, schedule, and owner.

# 🗁 Conclusion

Windows Task Scheduler provides a flexible mechanism for automating recurring administrative and application operations.

The graphical interface is suitable for manual configuration, while PowerShell and `schtasks` support repeatable automation and administrative management.

Reliable scheduled tasks require correct triggers, appropriate execution permissions, explicit paths, suitable runtime settings, and effective logging.
