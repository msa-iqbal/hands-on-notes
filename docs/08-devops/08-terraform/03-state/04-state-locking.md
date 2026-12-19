# Terraform State Locking

Terraform state locking is a mechanism that prevents multiple Terraform operations from modifying the same state simultaneously.

When several developers or automation systems manage shared infrastructure, concurrent operations can create state conflicts, inconsistent resource tracking, or unexpected infrastructure changes.

State locking coordinates these operations by allowing only one state-modifying operation to hold the lock at a time.

# 🗁 What Is State Locking?

State locking temporarily reserves a Terraform state while an operation that requires exclusive access is running.

For example, suppose two developers execute `terraform apply` against the same remote state simultaneously.

Without locking:

* Both operations may read the same initial state.
* Both may attempt infrastructure modifications.
* Their state updates may conflict.
* The resulting state may become inconsistent with actual infrastructure.

With locking, Terraform coordinates access:

```mermaid
flowchart TD
    A[Developer A] --> C[Terraform Backend]
    B[Developer B] --> C
    C --> D{State Lock Available?}
    D -->|Yes| E[Acquire Lock]
    D -->|No| F[Wait for Lock]
    E --> G[Execute Terraform Operation]
    G --> H[Update State]
    H --> I[Release Lock]
    I --> F
    F --> D
```

Only one operation can hold the state lock at a time.

# 🗁 Why State Locking Is Important

State locking provides several important protections.

**Prevent concurrent state modifications**

It prevents supported Terraform operations from simultaneously writing to the same state.

**Protect state consistency**

It reduces the risk of conflicting state updates.

**Coordinate team workflows**

Multiple developers and CI/CD pipelines can safely coordinate access to shared infrastructure state.

**Reduce infrastructure management conflicts**

It prevents overlapping Terraform state-modifying operations from proceeding without coordination.

**Improve operational reliability**

It provides a controlled mechanism for managing shared infrastructure.

State locking does not prevent someone from manually modifying infrastructure through a cloud console or another tool. It coordinates Terraform operations that use the same locking mechanism.

# 🗁 How State Locking Works

A typical locking workflow follows these steps:

1. Terraform starts an operation that requires state access.
2. Terraform requests a lock from the backend.
3. The backend checks whether another operation holds the lock.
4. If the lock is available, Terraform acquires it.
5. Terraform performs the requested operation.
6. Terraform updates state when necessary.
7. Terraform releases the lock.

If another operation already holds the lock, Terraform waits or eventually reports a locking error.

```mermaid
sequenceDiagram
    participant A as Terraform Process A
    participant B as Backend
    participant C as Terraform Process B

    A->>B: Request state lock
    B-->>A: Lock acquired
    C->>B: Request state lock
    B-->>C: Lock unavailable
    A->>B: Update state
    A->>B: Release lock
    B-->>C: Lock available
    C->>B: Acquire state lock
```

The exact locking implementation depends on the configured backend.

# 🗁 Which Terraform Operations Use Locking?

Terraform automatically attempts to acquire a state lock for operations that require state modification when the configured backend supports locking.

Common examples include:

| Operation | Locking behavior |
|---|---|
| `terraform apply` | Acquires a lock when supported. |
| `terraform destroy` | Acquires a lock when supported. |
| `terraform import` | Uses locking where supported by the operation and backend. |
| `terraform state mv` | Uses locking where supported. |
| `terraform state rm` | Uses locking where supported. |
| `terraform state push` | Uses locking where supported. |
| `terraform plan` | May acquire a lock depending on the operation and options. |
| `terraform show` | Does not normally require a state-modifying lock. |

Locking behavior is backend-dependent, and not every backend supports it.

# 🗁 State Locking with Amazon S3

The S3 backend supports state locking through an S3 lock file in current Terraform versions.

Example:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "production/application/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

When locking is enabled, Terraform uses an associated lock object.

Conceptually:

```text
company-terraform-state/
└── production/
    └── application/
        ├── terraform.tfstate
        └── terraform.tfstate.tflock
```

The `.tflock` object represents the lock associated with the state.

The S3 backend requires appropriate permissions for both state and lock objects.

Typical permissions include:

* `s3:GetObject`
* `s3:PutObject`
* `s3:DeleteObject`

The exact permissions should be scoped to the relevant state and lock object paths.

For state objects, Terraform generally needs read and write access. Lock objects require read, write, and deletion permissions for lock acquisition and release.

S3 backend configurations may also use DynamoDB-based locking in older setups. DynamoDB locking is deprecated in current Terraform documentation, so new S3 configurations should generally use `use_lockfile = true` when supported.

# 🗁 State Locking with Other Backends

Locking capabilities differ across backends.

| Backend | Locking mechanism |
|---|---|
| Amazon S3 | S3 lock file; legacy DynamoDB locking is also documented. |
| HCP Terraform | Managed workspace locking. |
| Azure Blob Storage | Blob lease-based locking. |
| Google Cloud Storage | Backend-supported locking using storage object coordination. |
| Local backend | Local filesystem-based locking where supported. |

Always check the capabilities and configuration requirements of the selected backend.

# 🗁 Lock Timeout

Terraform can wait for a lock to become available instead of failing immediately.

Use the `-lock-timeout` option:

```bash
terraform apply -lock-timeout=5m
```

This instructs Terraform to wait up to five minutes for the lock.

Other examples:

```bash
terraform plan -lock-timeout=2m
```

```bash
terraform destroy -lock-timeout=10m
```

The timeout accepts a duration value.

Examples:

| Value | Duration |
|---|---|
| `30s` | 30 seconds |
| `1m` | 1 minute |
| `5m` | 5 minutes |
| `1h` | 1 hour |

Lock timeout is useful when another operation is expected to finish shortly.

It does not resolve a permanently abandoned lock.

# 🗁 Disabling State Locking

Terraform provides the `-lock=false` option for certain commands.

Example:

```bash
terraform plan -lock=false
```

This disables state locking for that operation.

Another example:

```bash
terraform apply -lock=false
```

Disabling locking is generally inappropriate when multiple users or automation systems share the same state.

Potential consequences include:

* Concurrent state modifications.
* Conflicting infrastructure operations.
* Lost state updates.
* Inconsistent resource tracking.
* Difficult recovery procedures.

Use this option only when you understand the operational consequences and have a controlled reason to do so.

# 🗁 Force Unlock

Sometimes Terraform cannot release a lock because an operation terminated unexpectedly or a backend failed during lock cleanup.

Terraform provides:

```bash
terraform force-unlock LOCK_ID
```

Example:

```bash
terraform force-unlock 12345678-90ab-cdef-1234-567890abcdef
```

The `LOCK_ID` identifies the lock Terraform is being asked to release.

Terraform asks for confirmation before force-unlocking in an interactive terminal.

For automation:

```bash
terraform force-unlock -force LOCK_ID
```

The `-force` option skips the interactive confirmation.

**Important:** Force unlocking does not repair corrupted state or undo infrastructure changes.

Before using it:

1. Identify the process that acquired the lock.
2. Confirm whether the operation is still running.
3. Check the backend's lock information.
4. Determine why the lock was not released.
5. Confirm that no active Terraform operation depends on it.
6. Preserve the current state before recovery when appropriate.
7. Unlock only the intended state.

Never force-unlock a state simply because Terraform reports that it is locked.

# 🗁 Lock Information

When Terraform cannot acquire a lock, it usually displays information about the existing lock.

Example:

```text
Error acquiring the state lock

Error message: ConditionalCheckFailedException

Lock Info:
  ID:        12345678-90ab-cdef-1234-567890abcdef
  Path:      production/application/terraform.tfstate
  Operation: OperationTypeApply
  Who:       developer@workstation
  Version:   1.x
  Created:   2026-11-29 10:00:00
```

The exact output depends on the backend.

Important fields:

| Field | Meaning |
|---|---|
| `ID` | Unique identifier of the lock. |
| `Path` | State location associated with the lock. |
| `Operation` | Terraform operation holding the lock. |
| `Who` | Identity or process information associated with the lock. |
| `Version` | Terraform version reported by the locking process. |
| `Created` | Time when the lock was created. |

Use this information to identify the owner and determine whether the operation is still active.

# 🗁 Locking and CI/CD Pipelines

State locking is particularly important in automated infrastructure deployments.

Consider two pipelines deploying the same production infrastructure.

```mermaid
flowchart TD
    A[Pipeline A] --> C[Terraform]
    B[Pipeline B] --> D[Terraform]
    C --> E[Shared Remote State]
    D --> E
    E --> F{Lock Available?}
    F -->|Yes| G[Pipeline Acquires Lock]
    F -->|No| H[Pipeline Waits or Fails]
    G --> I[Infrastructure Deployment]
    I --> J[State Update]
    J --> K[Lock Release]
    K --> H
```

Recommended CI/CD practices:

* Use one remote state per infrastructure boundary.
* Enable backend-supported locking.
* Configure appropriate lock timeouts.
* Prevent unnecessary duplicate deployment jobs.
* Avoid running multiple independent applies against the same state.
* Use pipeline concurrency controls when available.
* Ensure pipeline cancellation does not leave unmanaged operations.
* Preserve deployment logs for troubleshooting.

Backend locking and CI/CD concurrency controls complement each other. Pipeline controls coordinate jobs, while backend locking protects shared state access.

# 🗁 Common State Locking Errors

**Error: Error acquiring the state lock**

Possible causes:

* Another Terraform operation is running.
* A previous operation terminated unexpectedly.
* A backend lock was not released.
* Backend permissions are insufficient.

Resolution:

Inspect the lock information and determine whether another operation is active.

**Error: ConditionalCheckFailedException**

This can appear with legacy DynamoDB-based locking when a lock acquisition condition fails.

Resolution:

Verify the existing lock owner and wait for the operation to complete.

**Error: AccessDenied**

Possible causes:

* Missing permission to read lock metadata.
* Missing permission to create lock objects.
* Missing permission to release lock objects.

Resolution:

Review the backend identity and access policies.

**Error: Failed to unlock state**

Possible causes:

* Backend connectivity problems.
* Insufficient lock deletion permissions.
* Interrupted cleanup operations.

Resolution:

Restore backend connectivity, inspect the lock, and determine whether the original process is still active.

# 🗁 Best Practices

* Use a backend that supports reliable state locking.
* Enable locking for shared infrastructure.
* Never disable locking casually.
* Set reasonable lock timeouts for automation.
* Investigate lock ownership before force-unlocking.
* Avoid manually deleting lock objects.
* Separate state files according to infrastructure ownership and deployment boundaries.
* Coordinate CI/CD deployments using concurrency controls.
* Grant the minimum permissions required for state and lock operations.
* Document lock recovery procedures.
* Monitor long-running Terraform operations.
* Preserve state backups before advanced recovery operations.

# 🗁 Practical Example

Create an S3 backend configuration:

```hcl
terraform {
  required_version = ">= 1.10.0"

  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "development/application/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Initialize Terraform:

```bash
terraform init
```

Run a plan with a lock timeout:

```bash
terraform plan -lock-timeout=5m
```

Apply infrastructure:

```bash
terraform apply -lock-timeout=5m
```

If another operation currently holds the lock, Terraform waits for it to become available.

If a lock remains after an unexpected termination:

1. Inspect the backend.
2. Identify the lock owner.
3. Confirm that no operation is active.
4. Retrieve the lock ID.
5. Use the appropriate recovery procedure.

Example:

```bash
terraform force-unlock LOCK_ID
```

Finally, verify the state:

```bash
terraform state list
```

And review the infrastructure plan:

```bash
terraform plan
```

This exercise demonstrates backend locking, lock timeouts, and controlled lock recovery.

# 🗁 Summary

Terraform state locking coordinates access to shared infrastructure state.

Key concepts include:

* Locking prevents conflicting Terraform state modifications.
* Supported backends implement locking differently.
* S3 supports lock files through `use_lockfile = true`.
* `-lock-timeout` controls how long Terraform waits for a lock.
* `-lock=false` disables locking for supported operations.
* `terraform force-unlock` releases an existing lock after careful verification.
* CI/CD concurrency controls complement backend locking.
* Lock recovery must never interrupt an active Terraform operation.

State locking protects shared Terraform workflows. The next topic covers state management operations for moving, removing, importing, and maintaining resource tracking.
