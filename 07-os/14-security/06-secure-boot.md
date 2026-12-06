# Secure Boot

Secure Boot is a firmware security mechanism that verifies the digital signatures of boot components before allowing them to execute.

It helps prevent unauthorized or modified bootloaders, operating system kernels, and other early boot components from running during system startup.

Secure Boot is commonly implemented through UEFI firmware and uses public-key cryptography to establish trust in the boot process.

# 🗁 Secure Boot Fundamentals

### 🖆 What Is Secure Boot?

Secure Boot is a UEFI security feature that checks whether boot software is trusted before executing it.

During startup, firmware validates the digital signatures of selected boot components against trusted certificates or cryptographic keys stored in firmware databases.

If a component fails verification, firmware can prevent it from executing according to the platform's Secure Boot policy.

### 🖆 Why Secure Boot Is Important

Secure Boot helps protect the system against:

* Unauthorized bootloaders.
* Bootkit malware.
* Modified boot components.
* Unauthorized operating system loaders.
* Certain pre-boot attacks.
* Malicious changes to the startup process.

It establishes an initial trust boundary before the operating system kernel starts.

### 🖆 Secure Boot Architecture

```mermaid
flowchart TD
    A["Power On"] --> B["UEFI Firmware"]
    B --> C["Verify Bootloader Signature"]
    C --> D{"Trusted Signature?"}
    D -->|Yes| E["Execute Bootloader"]
    D -->|No| F["Reject or Block Boot Component"]
    E --> G["Verify Next Boot Component"]
    G --> H["Load Operating System"]
```

The firmware establishes trust in the first boot component. Subsequent components must also satisfy the configured verification policy.

# 🗁 UEFI Secure Boot Architecture

### 🖆 UEFI Firmware

UEFI stands for Unified Extensible Firmware Interface.

It initializes platform hardware and provides the firmware environment used to locate and execute operating system bootloaders.

Secure Boot operates as part of the UEFI boot process.

### 🖆 Secure Boot Keys and Databases

UEFI Secure Boot uses several important key databases.

| Database | Full Name | Purpose |
|---|---|---|
| PK | Platform Key | Establishes platform ownership |
| KEK | Key Exchange Key | Authorizes updates to signature databases |
| db | Authorized Signature Database | Contains trusted signatures and certificates |
| dbx | Forbidden Signature Database | Contains revoked signatures and prohibited components |

### 🖆 Platform Key (PK)

The Platform Key establishes the platform's trust ownership.

It controls important Secure Boot policy changes.

Common characteristics:

* Establishes the platform's owner.
* Controls authorization of KEK updates.
* Supports transitions between firmware security states.
* Is generally protected by firmware configuration.

### 🖆 Key Exchange Key (KEK)

The Key Exchange Key database contains keys authorized to update Secure Boot signature databases.

It supports controlled updates to trusted and revoked boot component information.

### 🖆 Authorized Signature Database (db)

The `db` database contains trusted certificates, public keys, and other authorized signature information.

Firmware uses this database to determine whether boot components are trusted.

### 🖆 Forbidden Signature Database (dbx)

The `dbx` database contains revoked certificates, signatures, or other prohibited boot component identifiers.

A component may have a mathematically valid signature but still be rejected because its signature or certificate appears in the revocation database.

### 🖆 Secure Boot Key Hierarchy

```mermaid
flowchart TD
    A["Platform Key (PK)"] --> B["Key Exchange Keys (KEK)"]
    B --> C["Authorized Database (db)"]
    B --> D["Forbidden Database (dbx)"]
    C --> E["Trusted Boot Components"]
    D --> F["Revoked or Forbidden Components"]
```

The hierarchy establishes controlled authorization for Secure Boot configuration and signature database updates.

# 🗁 Secure Boot Boot Process

### 🖆 Firmware Initialization

When the computer starts, UEFI firmware performs hardware initialization and prepares the boot environment.

It identifies available boot devices and selects a configured boot entry.

### 🖆 Bootloader Verification

Before executing a bootloader, firmware checks its digital signature against the authorized database.

It also checks whether the component is prohibited by the revocation database.

### 🖆 Bootloader Execution

If verification succeeds, firmware executes the trusted bootloader.

The bootloader continues the startup process and may verify additional components according to the platform's boot policy.

### 🖆 Kernel Verification

The bootloader may verify the operating system kernel and related boot components before execution.

The exact verification chain depends on the bootloader, operating system, and Secure Boot implementation.

### 🖆 Operating System Startup

After the required components are verified, the operating system continues its initialization process.

```mermaid
sequenceDiagram
    participant U as UEFI Firmware
    participant B as Bootloader
    participant K as Kernel
    participant O as Operating System

    U->>U: Initialize hardware
    U->>B: Verify bootloader signature
    alt Signature trusted
        U->>B: Execute bootloader
        B->>B: Verify kernel or next component
        B->>K: Load verified kernel
        K->>O: Initialize operating system
    else Signature rejected
        U-->>U: Reject boot component
    end
```

# 🗁 Secure Boot on Linux

### 🖆 Linux Secure Boot Support

Linux supports UEFI Secure Boot through signed boot components and compatible bootloader mechanisms.

A common Linux boot chain uses:

* UEFI firmware.
* A signed shim bootloader.
* GRUB or another bootloader.
* A signed Linux kernel.

The exact chain depends on the Linux distribution and its configuration.

### 🖆 Shim Bootloader

Shim is a small bootloader commonly used by Linux distributions to support Secure Boot.

It is signed by a certificate trusted by the firmware.

Shim can verify subsequent boot components using its embedded certificates and other configured trust mechanisms.

### 🖆 GRUB Bootloader

GRUB is a commonly used Linux bootloader.

In Secure Boot environments, a signed GRUB binary can be loaded by shim after successful verification.

The bootloader may enforce additional signature checks before loading the kernel.

### 🖆 Signed Linux Kernel

A Linux kernel intended for a Secure Boot environment may need a trusted signature.

The bootloader or firmware-related verification chain checks the signature before executing the kernel.

Some Linux distributions use kernel signing and Machine Owner Keys (MOK) to support additional trusted components.

### 🖆 Machine Owner Key (MOK)

MOK allows system owners to enroll additional certificates for trusted boot components.

It is commonly used when installing third-party kernel modules or custom kernels.

The MOK mechanism is associated with shim and its verification process rather than being a replacement for the UEFI firmware's PK, KEK, db, or dbx databases.

### 🖆 Check Secure Boot Status on Linux

Using `mokutil`:

```bash
mokutil --sb-state
```

Example output:

```text
SecureBoot enabled
```

The output depends on the system's firmware configuration.

### 🖆 Inspect UEFI Variables

List Secure Boot-related firmware variables:

```bash
ls /sys/firmware/efi/efivars/
```

Inspect the Secure Boot state variable:

```bash
od -An -t u1 /sys/firmware/efi/efivars/SecureBoot-*
```

The output includes the variable attributes followed by its value. The Secure Boot state value is commonly `1` when enabled and `0` when disabled.

### 🖆 Inspect the Boot Mode

Check whether Linux was started using UEFI:

```bash
test -d /sys/firmware/efi && echo "UEFI mode" || echo "Legacy BIOS mode"
```

Secure Boot requires a compatible UEFI boot environment.

### 🖆 Inspect MOK Certificates

List enrolled Machine Owner Keys:

```bash
mokutil --list-enrolled
```

Check pending enrollment requests:

```bash
mokutil --list-new
```

### 🖆 Inspect Kernel Module Signatures

Inspect a kernel module:

```bash
modinfo -F signer module_name
```

Replace `module_name` with an installed kernel module name.

Inspect the kernel log for signature-related messages:

```bash
sudo dmesg | grep -i -E 'secure boot|signature|verification'
```

# 🗁 Secure Boot on Windows

### 🖆 Windows Secure Boot Support

Modern Windows systems support UEFI Secure Boot.

Windows uses signed boot components to establish trust during startup.

A typical boot chain includes:

* UEFI firmware.
* Windows Boot Manager.
* Windows OS loader.
* Windows kernel.

The exact validation behavior depends on the Windows version and security configuration.

### 🖆 Check Secure Boot Status

Open PowerShell:

```powershell
Confirm-SecureBootUEFI
```

Possible results:

```text
True
```

Secure Boot is enabled.

```text
False
```

Secure Boot is disabled.

The command may fail if the system was not started using UEFI or if firmware does not support the required interface.

### 🖆 Inspect Secure Boot Configuration

Open PowerShell as an administrator:

```powershell
Get-SecureBootUEFI
```

Inspect a specific Secure Boot variable:

```powershell
Get-SecureBootUEFI -Name PK
```

Other variable names include:

```powershell
Get-SecureBootUEFI -Name KEK
Get-SecureBootUEFI -Name db
Get-SecureBootUEFI -Name dbx
```

These commands retrieve firmware variable information when supported.

# 🗁 Secure Boot and Measured Boot

### 🖆 What Is Measured Boot?

Measured Boot records measurements of boot components using cryptographic hashes.

These measurements can be stored in Trusted Platform Module Platform Configuration Registers (PCRs).

Measured Boot helps establish evidence about the components involved in system startup.

### 🖆 Secure Boot vs Measured Boot

| Feature | Secure Boot | Measured Boot |
|---|---|---|
| Main purpose | Verify boot component trust | Record boot component measurements |
| Mechanism | Digital signature verification | Cryptographic hashing |
| Decision | Can reject unauthorized components | Records measurements for later evaluation |
| TPM requirement | Not inherently required | Commonly uses a TPM |
| Main benefit | Prevent unauthorized boot execution | Support boot integrity assessment |

The two technologies complement each other.

### 🖆 Trusted Platform Module

A TPM provides hardware-backed security functionality.

Secure Boot does not inherently require a TPM, but TPM functionality can strengthen platform integrity and support measured boot.

Common TPM uses include:

* Protecting cryptographic keys.
* Recording boot measurements.
* Supporting disk encryption.
* Supporting device identity.
* Enabling platform attestation.

Inspect TPM devices on Linux:

```bash
ls -l /dev/tpm*
```

Inspect TPM information:

```bash
sudo tpm2_getcap properties-fixed
```

This requires the TPM 2.0 tools and an accessible TPM.

# 🗁 Secure Boot Security Benefits

### 🖆 Bootkit Protection

A bootkit is malware designed to compromise the boot process or execute before the operating system.

Secure Boot helps prevent unauthorized boot components from executing when they are not trusted by the configured verification policy.

### 🖆 Bootloader Integrity

Secure Boot verifies trusted bootloader signatures before execution.

This helps prevent unauthorized replacement or modification of signed boot components.

### 🖆 Kernel Integrity

When kernel verification is part of the boot chain, Secure Boot can prevent unauthorized kernels from being loaded.

### 🖆 Firmware-Level Trust

Secure Boot establishes an initial trust decision in firmware before the operating system starts.

This is important because operating system security tools cannot reliably protect a system if its initial boot environment is already compromised.

# 🗁 Secure Boot Limitations

### 🖆 Trusted but Vulnerable Components

A digitally signed component may still contain vulnerabilities.

Secure Boot verifies trust according to signature and revocation policies. It does not prove that a component is free from security defects.

### 🖆 Compromised Signing Keys

If an authorized signing key is compromised, an attacker may be able to sign malicious boot components.

Revocation mechanisms such as dbx help address compromised or vulnerable signing authorities and components.

### 🖆 Incomplete Boot Chain

Secure Boot protection depends on every relevant boot stage enforcing the intended verification policy.

An insecure or incorrectly configured bootloader can weaken the overall trust chain.

### 🖆 Firmware Vulnerabilities

Secure Boot cannot eliminate vulnerabilities in firmware itself.

Firmware updates and platform security maintenance remain important.

### 🖆 Secure Boot Does Not Encrypt Data

Secure Boot verifies boot component authenticity.

It does not encrypt files, protect all data at rest, or replace full-disk encryption.

# 🗁 Secure Boot Configuration

### 🖆 Enable Secure Boot in UEFI

A typical configuration process is:

1. Restart the computer.
2. Enter UEFI firmware setup.
3. Locate the Secure Boot settings.
4. Select an appropriate Secure Boot mode.
5. Ensure trusted platform keys are enrolled.
6. Enable Secure Boot.
7. Save changes and restart.
8. Verify the status inside the operating system.

Firmware menus differ between hardware manufacturers.

### 🖆 Secure Boot Modes

Common firmware configurations include:

| Mode | Description |
|---|---|
| Standard | Uses platform-provided Secure Boot keys and policies |
| Custom | Allows management of Secure Boot keys and databases |
| Setup Mode | Platform Key is not enrolled |
| User Mode | Platform Key is enrolled and normal Secure Boot policy is active |

Some firmware interfaces use different terminology.

### 🖆 Key Enrollment

Secure Boot keys may be provisioned by the hardware manufacturer, operating system vendor, or platform administrator.

Key enrollment should follow a controlled process.

Important considerations include:

* Trusting only authorized certificates.
* Protecting the Platform Key.
* Restricting KEK updates.
* Maintaining current revocation information.
* Preserving recovery procedures.

# 🗁 Troubleshooting Secure Boot

### 🖆 Secure Boot Is Disabled

Check the firmware setup.

Possible causes include:

* Secure Boot disabled in UEFI.
* Platform Key not enrolled.
* System started in Legacy BIOS mode.
* Firmware configuration reset.
* Unsupported boot configuration.

### 🖆 Bootloader Signature Rejected

Possible causes include:

* Unsigned bootloader.
* Invalid digital signature.
* Revoked certificate.
* Missing trusted certificate.
* Outdated firmware signature databases.
* Incompatible bootloader configuration.

### 🖆 Linux Kernel Module Rejected

A kernel module may be rejected when its signature is not trusted by the configured kernel verification policy.

Inspect kernel messages:

```bash
sudo dmesg | grep -i -E 'module verification|signature|key'
```

Inspect the module signer:

```bash
modinfo -F signer module_name
```

Check enrolled MOK certificates:

```bash
mokutil --list-enrolled
```

### 🖆 Firmware Key Problems

Incorrect key enrollment or removal can prevent expected boot components from loading.

Maintain recovery access and understand the platform's firmware key-management process before changing Secure Boot databases.

# 🗁 Practical Exercises

### 🖆 Exercise: Check Secure Boot on Linux

Check whether the system uses UEFI:

```bash
test -d /sys/firmware/efi && echo "UEFI detected"
```

Check Secure Boot status:

```bash
mokutil --sb-state
```

Inspect firmware variables:

```bash
ls /sys/firmware/efi/efivars/
```

Record the results.

### 🖆 Exercise: Inspect Secure Boot on Windows

Open PowerShell:

```powershell
Confirm-SecureBootUEFI
```

Inspect the Platform Key:

```powershell
Get-SecureBootUEFI -Name PK
```

Inspect the authorized database:

```powershell
Get-SecureBootUEFI -Name db
```

Record the results.

### 🖆 Exercise: Inspect TPM Availability

On Linux:

```bash
ls -l /dev/tpm*
```

If TPM 2.0 tools are installed, inspect fixed properties:

```bash
sudo tpm2_getcap properties-fixed
```

Determine whether the system has an accessible TPM.

### 🖆 Exercise: Investigate Boot Integrity

On Linux, inspect boot-related kernel messages:

```bash
sudo dmesg | grep -i -E 'secure boot|efi|verification'
```

Inspect kernel module signature information:

```bash
modinfo -F signer module_name
```

Compare the results with the Secure Boot state.

# 🗁 Summary

Secure Boot is a UEFI firmware security feature that verifies boot components before allowing them to execute.

Important components include:

* Platform Key (PK).
* Key Exchange Key (KEK).
* Authorized Signature Database (db).
* Forbidden Signature Database (dbx).
* Shim.
* GRUB.
* Signed Linux kernels.
* Machine Owner Keys.
* Trusted Platform Module.

Secure Boot helps protect the boot process against unauthorized modifications and boot-level malware.

It complements measured boot, TPM-based security, disk encryption, and operating system access controls.

# 🗁 Further Learning

* [UEFI Specifications](https://uefi.org/specifications)
* [Microsoft Secure Boot Documentation](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-secure-boot)
* [Linux Kernel EFI Documentation](https://docs.kernel.org/firmware-guide/efi/index.html)
* [Shim Project](https://github.com/rhboot/shim)
* [MOK Utility Documentation](https://manpages.ubuntu.com/manpages/noble/man1/mokutil.1.html)
* [Trusted Computing Group](https://trustedcomputinggroup.org/)
* [TPM 2.0 Tools](https://github.com/tpm2-software/tpm2-tools)
