# Security Terms

A comprehensive glossary of cybersecurity, information security, application security, infrastructure security, identity management, cryptography, vulnerability management, threat detection, and security operations terminology.

This reference explains commonly used security concepts, standards, technologies, and practices across software development, system administration, networking, cloud computing, and enterprise IT.

# 🗁 Core Security Concepts

### 🖆 Cybersecurity

The practice of protecting systems, networks, applications, devices, and data from digital attacks, unauthorized access, damage, and disruption.

### 🖆 Information Security (InfoSec)

The discipline of protecting information and information systems against unauthorized access, disclosure, alteration, destruction, or disruption.

### 🖆 Computer Security

The protection of computer systems, operating systems, hardware, software, and stored information against threats and unauthorized activities.

### 🖆 Network Security

The protection of network infrastructure, communication channels, network devices, and transmitted data against unauthorized access and attacks.

### 🖆 Application Security (AppSec)

The practices and technologies used to identify, prevent, and mitigate security vulnerabilities throughout an application's development and operational lifecycle.

### 🖆 Infrastructure Security

The protection of servers, operating systems, storage systems, networks, virtualization platforms, and supporting infrastructure.

### 🖆 Data Security

The protection of data throughout its lifecycle, including creation, storage, processing, transmission, sharing, archival, and deletion.

### 🖆 Operational Security (OPSEC)

The process of identifying sensitive information and reducing the possibility that an attacker can obtain or exploit it.

### 🖆 Physical Security

The protection of facilities, equipment, devices, and physical infrastructure against theft, unauthorized access, sabotage, and environmental threats.

### 🖆 Endpoint Security

The protection of endpoint devices such as desktops, laptops, mobile devices, and servers against malicious activity and unauthorized access.

### 🖆 Security Posture

The overall security condition of an organization, system, or environment, considering its controls, vulnerabilities, configurations, and ability to respond to threats.

### 🖆 Security Control

A safeguard or countermeasure designed to reduce security risks.

Security controls may be:

* Administrative: policies, procedures, training, and governance.
* Technical: encryption, firewalls, authentication, and access controls.
* Physical: locks, surveillance, access barriers, and security guards.

### 🖆 Security Policy

A formal statement defining an organization's security requirements, responsibilities, acceptable behavior, and protection objectives.

### 🖆 Security Baseline

A minimum set of approved security configurations and controls that systems must satisfy.

### 🖆 Defense in Depth

A security strategy that uses multiple independent layers of protection so that failure of one control does not expose the entire system.

### 🖆 Least Privilege

The principle of granting users, applications, and processes only the permissions necessary to perform their assigned tasks.

### 🖆 Need to Know

The principle that access to sensitive information should be granted only when required for a legitimate responsibility.

### 🖆 Zero Trust

A security model that does not automatically trust users, devices, or network locations. Access decisions are based on continuous verification, identity, device posture, context, and policy.

### 🖆 Security by Design

The practice of incorporating security requirements and controls into system architecture and development from the beginning.

### 🖆 Secure by Default

A design principle in which systems start with restrictive, secure configurations rather than permissive settings.

### 🖆 Fail Securely

A design principle requiring systems to preserve security when an operation fails. For example, an authorization service failure should not automatically grant access.

### 🖆 Attack Surface

The collection of exposed interfaces, services, endpoints, accounts, components, and other potential entry points an attacker could target.

### 🖆 Attack Vector

A method or pathway used to exploit a vulnerability or gain unauthorized access.

### 🖆 Security Boundary

A logical or physical separation between components, trust levels, or environments with different security requirements.

### 🖆 Trust Boundary

A boundary across which data, identity, or control passes between components that do not share the same level of trust.

### 🖆 Threat Model

A structured analysis of a system that identifies assets, threat actors, attack surfaces, potential attacks, and appropriate security mitigations.

### 🖆 Security Architecture

The design of security controls, trust boundaries, identity systems, infrastructure protections, and security processes within a system or organization.

### 🖆 Security Hardening

The process of reducing vulnerabilities by removing unnecessary services, disabling unused features, applying secure configurations, and limiting permissions.

### 🖆 Security Hygiene

Routine security practices such as updating software, using strong authentication, reviewing permissions, maintaining backups, and monitoring systems.

# 🗁 CIA Triad and Security Principles

### 🖆 CIA Triad

A foundational information security model consisting of confidentiality, integrity, and availability.

### 🖆 Confidentiality

Ensuring that information is accessible only to authorized users, systems, or processes.

Common controls include:

* Encryption.
* Access control.
* Authentication.
* Data classification.
* Network segmentation.

### 🖆 Integrity

Ensuring that information remains accurate, complete, and protected against unauthorized modification or destruction.

Common controls include:

* Cryptographic hashes.
* Digital signatures.
* Access restrictions.
* Audit logs.
* Version control.

### 🖆 Availability

Ensuring that authorized users can access systems, services, and information when required.

Common controls include:

* Redundancy.
* Backups.
* Failover.
* Disaster recovery.
* DDoS protection.
* Capacity planning.

### 🖆 Authenticity

The assurance that an identity, message, or data source is genuine and can be verified.

### 🖆 Accountability

The ability to associate actions performed within a system with the responsible user, process, or entity.

### 🖆 Non-Repudiation

The assurance that an entity cannot credibly deny an action or transaction that can be supported by appropriate evidence, such as a valid digital signature and audit trail.

### 🖆 Privacy

The protection and appropriate handling of personal information, including how it is collected, processed, stored, shared, and deleted.

### 🖆 Data Minimization

The practice of collecting and retaining only the information necessary for a defined purpose.

### 🖆 Data Classification

The process of categorizing information according to sensitivity, business value, regulatory requirements, and protection needs.

### 🖆 Data Loss

The accidental or unauthorized destruction, deletion, corruption, or disappearance of information.

### 🖆 Data Leakage

The unintended exposure or transfer of sensitive information to unauthorized individuals, systems, or destinations.

### 🖆 Data Exfiltration

The unauthorized transfer of information from a system or network to an external destination.

### 🖆 Data at Rest

Information stored on disks, databases, object storage, backups, or other persistent storage systems.

### 🖆 Data in Transit

Information moving between systems, networks, applications, or devices.

### 🖆 Data in Use

Information currently being processed in memory, CPU registers, or active application contexts.

# 🗁 Threats, Attacks, and Threat Actors

### 🖆 Security Threat

A potential event, actor, or circumstance that could exploit a vulnerability and negatively affect an asset.

### 🖆 Threat Actor

An individual, group, organization, or automated entity capable of conducting malicious activities.

Examples include:

* Cybercriminals.
* Nation-state groups.
* Malicious insiders.
* Hacktivists.
* Industrial espionage groups.
* Opportunistic attackers.

### 🖆 Threat Intelligence

Information about threats, threat actors, attack techniques, indicators of compromise, and vulnerabilities that helps organizations make security decisions.

### 🖆 Threat Hunting

The proactive investigation of systems, networks, and security telemetry to discover suspicious activity that automated detection may have missed.

### 🖆 Advanced Persistent Threat (APT)

A prolonged and targeted cyberattack in which an attacker attempts to maintain access to an environment while avoiding detection.

### 🖆 Insider Threat

A security risk originating from someone with legitimate access to an organization's systems or information.

Insider threats may be malicious, negligent, or accidental.

### 🖆 External Threat

A threat originating outside an organization's authorized environment.

### 🖆 Malicious Insider

An authorized user who intentionally abuses legitimate access to compromise systems, steal information, or disrupt operations.

### 🖆 Social Engineering

The manipulation of individuals into revealing information, granting access, or performing actions that compromise security.

### 🖆 Phishing

A social engineering attack that uses deceptive messages, websites, or communications to steal credentials, financial information, or other sensitive data.

### 🖆 Spear Phishing

A targeted phishing attack customized for a particular individual or organization.

### 🖆 Whaling

A phishing attack specifically targeting senior executives or other high-value individuals.

### 🖆 Smishing

A phishing attack conducted through SMS or text messages.

### 🖆 Vishing

A phishing attack conducted through voice calls or telephone-based communication.

### 🖆 Business Email Compromise (BEC)

An attack in which criminals impersonate or compromise business email accounts to manipulate financial transactions, obtain sensitive information, or redirect payments.

### 🖆 Malware

Malicious software designed to damage systems, steal information, disrupt operations, or provide unauthorized access.

### 🖆 Virus

Malware that attaches itself to legitimate files or programs and spreads when the infected host executes.

### 🖆 Worm

Self-propagating malware that spreads across systems or networks without requiring a host file.

### 🖆 Trojan Horse

Malware disguised as legitimate software or content to persuade users to execute it.

### 🖆 Ransomware

Malware that encrypts or otherwise makes data unavailable and demands payment or another concession.

Some ransomware operations also steal information and threaten to publish it.

### 🖆 Spyware

Software that secretly monitors user activity or collects information without appropriate authorization.

### 🖆 Adware

Software that displays unwanted advertisements. Some adware also tracks users or introduces additional security risks.

### 🖆 Rootkit

Malicious software designed to hide its presence and maintain privileged access to a compromised system.

### 🖆 Keylogger

A tool or program that records keystrokes, potentially capturing passwords and other sensitive information.

### 🖆 Botnet

A collection of compromised devices controlled by an attacker or command infrastructure.

### 🖆 Logic Bomb

Malicious code that activates when a specific condition or event occurs.

### 🖆 Backdoor

A hidden or undocumented method of bypassing normal authentication or security controls to access a system.

### 🖆 Remote Access Trojan (RAT)

Malware that gives an attacker remote control over a compromised device.

### 🖆 Fileless Malware

Malicious activity that primarily uses legitimate system tools, scripts, memory, or other components rather than relying on traditional executable files.

### 🖆 Cryptojacking

The unauthorized use of computing resources to mine cryptocurrency.

### 🖆 Rooting

Gaining root-level privileges on an operating system. In security discussions, rooting may describe legitimate administration or unauthorized privilege escalation, depending on context.

### 🖆 Brute-Force Attack

An attack that systematically attempts many possible passwords, keys, or combinations until a valid one is found.

### 🖆 Dictionary Attack

A password attack that tests likely passwords and common word combinations rather than every possible character sequence.

### 🖆 Credential Stuffing

An attack that uses previously exposed username and password combinations against other services, exploiting password reuse.

### 🖆 Password Spraying

An attack that tests a small set of common passwords against many accounts to reduce the likelihood of triggering account-specific lockout controls.

### 🖆 Account Takeover (ATO)

Unauthorized control of a legitimate user account, commonly through stolen credentials, phishing, session theft, or authentication weaknesses.

### 🖆 Man-in-the-Middle (MITM) Attack

An attack in which an adversary intercepts or manipulates communication between two parties.

### 🖆 Man-in-the-Browser Attack

An attack in which malicious software within a browser manipulates transactions or captures information during legitimate browsing sessions.

### 🖆 Replay Attack

An attack that captures valid communication or authentication data and retransmits it to impersonate a legitimate request.

### 🖆 Session Hijacking

The unauthorized takeover of an authenticated user session.

### 🖆 Session Fixation

An attack in which an attacker causes a victim to authenticate using a session identifier known to the attacker.

### 🖆 Spoofing

The falsification of an identity, address, source, or other identifying information to impersonate a trusted entity.

### 🖆 IP Spoofing

The falsification of the source IP address in network packets.

### 🖆 DNS Spoofing

The manipulation of DNS responses to direct users or systems to unintended destinations.

### 🖆 ARP Spoofing

The sending of forged Address Resolution Protocol messages to associate an attacker's MAC address with another device's IP address.

### 🖆 Email Spoofing

The falsification of email sender information to make a message appear to originate from another address or domain.

### 🖆 Denial of Service (DoS)

An attack that makes a service or resource unavailable to legitimate users.

### 🖆 Distributed Denial of Service (DDoS)

A denial-of-service attack conducted using multiple systems or sources to overwhelm a target.

### 🖆 Amplification Attack

An attack that exploits protocols or services to generate a larger volume of traffic toward a victim than the attacker directly sends.

### 🖆 Reflection Attack

An attack that sends requests with a spoofed victim address to third-party systems, causing their responses to be directed toward the victim.

### 🖆 Distributed Reflection Denial of Service (DRDoS)

A DDoS attack that combines reflection and amplification through multiple third-party systems.

### 🖆 Eavesdropping

The unauthorized interception or monitoring of communications.

### 🖆 Packet Sniffing

The capture and inspection of network packets. It can support legitimate troubleshooting and security monitoring, but can also be abused to obtain sensitive information.

### 🖆 Traffic Analysis

The examination of communication patterns, timing, volume, and endpoints to infer information even when message contents are encrypted.

### 🖆 Session Replay

The recording and later reproduction of application interactions or session activity. In security testing, the term can also describe replaying captured HTTP requests.

### 🖆 Supply Chain Attack

An attack that compromises a trusted supplier, dependency, software package, build process, update channel, or service provider to reach downstream targets.

### 🖆 Watering Hole Attack

An attack that compromises a website or resource frequently visited by a targeted group.

### 🖆 Drive-By Download

An unwanted or malicious download triggered by visiting a compromised or deceptive website, sometimes without an explicit user action.

### 🖆 Malvertising

The use of malicious or compromised online advertisements to distribute malware or redirect users to harmful destinations.

### 🖆 Clickjacking

An attack that tricks a user into clicking an unintended interface element, often by overlaying or disguising controls.

### 🖆 Typosquatting

The registration or use of domain names that resemble legitimate domains through spelling variations or typographical errors.

### 🖆 Domain Hijacking

Unauthorized control of a domain name, commonly through compromised registrar accounts or DNS management credentials.

### 🖆 DNS Tunneling

The use of DNS queries and responses to carry data or establish covert communication channels.

### 🖆 Cryptographic Attack

An attempt to defeat cryptographic protection by exploiting weaknesses in algorithms, keys, implementations, protocols, or operational practices.

### 🖆 Downgrade Attack

An attack that forces communicating systems to use a weaker protocol version or security configuration.

### 🖆 Padding Oracle Attack

A cryptographic attack that exploits error behavior related to message padding to recover information about encrypted data.

### 🖆 Side-Channel Attack

An attack that uses indirect information such as timing, power consumption, electromagnetic emissions, or cache behavior to infer secret data.

### 🖆 Timing Attack

A side-channel attack that analyzes differences in execution time to infer sensitive information.

### 🖆 Cache Attack

An attack that exploits CPU or application cache behavior to infer information or bypass isolation.

### 🖆 Race Condition

A flaw in which the outcome of an operation depends on the timing or ordering of concurrent actions. Race conditions can create security vulnerabilities when checks and operations are not properly synchronized.

### 🖆 Time-of-Check to Time-of-Use (TOCTOU)

A race-condition vulnerability in which a resource changes between the time it is checked and the time it is used.

# 🗁 Vulnerabilities and Exploitation

### 🖆 Vulnerability

A weakness in software, hardware, configuration, architecture, or operational processes that can be exploited or otherwise negatively affect security.

### 🖆 Exploit

A technique, program, or sequence of actions that takes advantage of a vulnerability.

### 🖆 Exploitation

The process of using a vulnerability to perform an unauthorized action or achieve an unintended result.

### 🖆 Zero-Day Vulnerability

A vulnerability for which affected vendors or defenders have had no meaningful opportunity to develop or deploy a fix before exploitation becomes possible or occurs.

### 🖆 Zero-Day Exploit

An exploit targeting a vulnerability before an effective vendor fix is available or deployed.

### 🖆 N-Day Vulnerability

A vulnerability that has been publicly disclosed or otherwise known for some time, often with a patch available.

### 🖆 Common Vulnerabilities and Exposures (CVE)

A standardized identifier system for publicly disclosed cybersecurity vulnerabilities.

Example:

```text
CVE-2021-44228
```

A CVE identifier refers to a specific vulnerability record. It does not by itself describe the vulnerability's severity or whether a particular system is affected.

### 🖆 Common Vulnerability Scoring System (CVSS)

A standardized framework for assessing the technical severity of vulnerabilities.

CVSS scores range from 0.0 to 10.0.

| Severity | CVSS Score |
|---|---:|
| None | 0.0 |
| Low | 0.1–3.9 |
| Medium | 4.0–6.9 |
| High | 7.0–8.9 |
| Critical | 9.0–10.0 |

CVSS severity is not the same as organizational risk. Business context, exploitability, exposure, and available mitigations also matter.

### 🖆 Common Weakness Enumeration (CWE)

A community-developed classification system for software and hardware weakness types.

Examples include:

* CWE-79: Cross-Site Scripting.
* CWE-89: SQL Injection.
* CWE-125: Out-of-Bounds Read.
* CWE-287: Improper Authentication.

### 🖆 Common Attack Pattern Enumeration and Classification (CAPEC)

A catalog of common attack patterns that describes how attackers exploit weaknesses in systems and applications.

### 🖆 Exploitability

The degree to which a vulnerability can practically be exploited under particular conditions.

### 🖆 Vulnerability Assessment

The process of identifying, analyzing, prioritizing, and reporting security weaknesses.

### 🖆 Vulnerability Management

The continuous process of discovering, evaluating, prioritizing, remediating, and tracking vulnerabilities.

### 🖆 Vulnerability Scanning

The automated or semi-automated examination of systems and applications for known vulnerabilities and insecure configurations.

### 🖆 Patch Management

The process of acquiring, testing, approving, deploying, and verifying software updates and security fixes.

### 🖆 Security Misconfiguration

An insecure system or application configuration that exposes functionality, information, or access beyond intended requirements.

### 🖆 Misconfiguration Management

The process of identifying and correcting insecure configuration settings across infrastructure, applications, cloud resources, and endpoints.

### 🖆 Privilege Escalation

The exploitation of a weakness to obtain permissions beyond those originally assigned.

Two common forms are:

* Vertical privilege escalation: gaining higher-level permissions.
* Horizontal privilege escalation: accessing another user's resources at a similar privilege level.

### 🖆 Arbitrary Code Execution (ACE)

The ability to execute attacker-controlled code in a target environment.

### 🖆 Remote Code Execution (RCE)

The ability to execute arbitrary code on a remote system.

### 🖆 Local Code Execution

The ability to execute code on a system through local access or an already established execution context.

### 🖆 Command Injection

A vulnerability that allows untrusted input to influence operating-system commands executed by an application.

### 🖆 SQL Injection (SQLi)

A vulnerability in which untrusted input changes the structure or behavior of an SQL query.

Common defenses include parameterized queries, prepared statements, and appropriate database permissions.

### 🖆 NoSQL Injection

An injection vulnerability affecting NoSQL database queries or operations when untrusted input is incorporated unsafely.

### 🖆 Cross-Site Scripting (XSS)

A vulnerability that allows attacker-controlled script content to execute in another user's browser in the context of a trusted website.

Common categories include:

* Stored XSS.
* Reflected XSS.
* DOM-based XSS.

### 🖆 Cross-Site Request Forgery (CSRF)

An attack that tricks an authenticated user's browser into submitting an unwanted request to a website where the user is already authenticated.

### 🖆 Server-Side Request Forgery (SSRF)

A vulnerability that allows an attacker to cause a server-side application to make requests to unintended destinations.

### 🖆 XML External Entity (XXE)

An XML-processing vulnerability that occurs when unsafe external entity handling allows access to unintended files or network resources.

### 🖆 Directory Traversal

A vulnerability that allows access to files outside an intended directory, often through manipulated path input.

### 🖆 Path Traversal

A broader term for manipulating file paths to access resources outside the permitted location.

### 🖆 Local File Inclusion (LFI)

A vulnerability that allows an application to include or load unintended local files.

### 🖆 Remote File Inclusion (RFI)

A vulnerability that allows an application to include or load files from remote locations.

### 🖆 Insecure Direct Object Reference (IDOR)

An access-control vulnerability in which an application exposes an object identifier without adequately verifying whether the requesting user is authorized to access that object.

### 🖆 Broken Access Control

A weakness in authorization enforcement that allows users to access resources or perform actions beyond their permissions.

### 🖆 Broken Authentication

A weakness in authentication mechanisms that enables unauthorized users to impersonate legitimate users or compromise accounts.

### 🖆 Insecure Deserialization

A vulnerability that occurs when untrusted serialized data is processed without adequate validation, potentially causing code execution, data manipulation, or other security problems.

### 🖆 Memory Corruption

A class of vulnerabilities involving unintended modification or access to memory.

Examples include buffer overflows, use-after-free, and out-of-bounds access.

### 🖆 Buffer Overflow

A vulnerability in which a program writes more data into a memory buffer than it can hold, potentially corrupting adjacent memory.

### 🖆 Stack Overflow

An error caused by excessive stack usage, often due to uncontrolled recursion or large stack allocations. In some contexts, the term also refers to a stack-based buffer overflow.

### 🖆 Heap Overflow

A memory corruption vulnerability involving writing beyond an allocated heap memory region.

### 🖆 Use-After-Free (UAF)

A memory safety vulnerability in which a program accesses memory after it has been released.

### 🖆 Integer Overflow

An arithmetic condition in which a numeric value exceeds the representable range of its data type, potentially producing unexpected behavior.

### 🖆 Out-of-Bounds Access

An attempt to read or write memory outside the permitted boundaries of an object or data structure.

### 🖆 Insecure Randomness

The use of predictable or insufficiently random values for security-sensitive operations such as session identifiers, tokens, or cryptographic keys.

### 🖆 Hardcoded Credentials

Passwords, API keys, tokens, or other secrets embedded directly in source code, configuration files, or application binaries.

### 🖆 Secrets Exposure

The accidental or unauthorized disclosure of sensitive credentials, tokens, private keys, or other authentication material.

### 🖆 Information Disclosure

A vulnerability or incident that exposes sensitive information to unauthorized parties.

### 🖆 Security Through Obscurity

An approach that relies primarily on hiding implementation details rather than applying robust security controls. Obscurity may provide limited supplementary value but should not replace proper protection.

# 🗁 Identity and Access Management

### 🖆 Identity and Access Management (IAM)

The discipline and technology used to manage digital identities, authenticate users, and control access to resources.

### 🖆 Digital Identity

A collection of attributes and identifiers representing a user, device, application, service, or other entity within a digital environment.

### 🖆 Identity Provider (IdP)

A system that authenticates identities and provides identity information or authentication assertions to other applications.

Examples include enterprise identity platforms and federated login providers.

### 🖆 Service Provider (SP)

An application or service that relies on an identity provider to authenticate users in a federated identity arrangement.

### 🖆 Authentication (AuthN)

The process of verifying the identity of a user, device, service, or other entity.

### 🖆 Authorization (AuthZ)

The process of determining which resources and operations an authenticated entity is permitted to access.

### 🖆 Accounting

The recording and tracking of user or system activity, including resource usage, access events, and administrative actions.

### 🖆 AAA

A security framework consisting of:

* Authentication.
* Authorization.
* Accounting.

### 🖆 Principal

An identity that can request access to a resource, such as a user, application, service account, or machine identity.

### 🖆 Subject

The entity requesting access in an authorization decision.

### 🖆 Resource

An asset or service that requires protection, such as a file, database, API, server, or cloud object.

### 🖆 Permission

An individual authorization that allows or denies a particular operation on a resource.

### 🖆 Role

A named collection of permissions associated with a job function or responsibility.

### 🖆 Role-Based Access Control (RBAC)

An access-control model in which permissions are assigned to roles and users receive permissions through role membership.

### 🖆 Attribute-Based Access Control (ABAC)

An access-control model that evaluates attributes of the subject, resource, action, and environment to make authorization decisions.

### 🖆 Discretionary Access Control (DAC)

An access-control model in which resource owners can determine who receives access to their resources.

### 🖆 Mandatory Access Control (MAC)

An access-control model in which access decisions are enforced according to centrally defined security labels and policies.

### 🖆 Access Control List (ACL)

A list of permissions specifying which identities or groups can perform particular operations on a resource.

### 🖆 Access Matrix

A conceptual model that represents which subjects can perform which operations on which objects.

### 🖆 Privileged Access Management (PAM)

The management, monitoring, and protection of accounts and sessions with elevated permissions.

### 🖆 Privileged Account

An account with administrative or elevated permissions over systems, applications, infrastructure, or sensitive data.

### 🖆 Service Account

A non-human identity used by an application, service, scheduled task, or automated process.

### 🖆 Machine Identity

An identity assigned to a non-human entity such as a server, workload, device, container, or automated service.

### 🖆 Managed Identity

An identity provided and managed by a platform or cloud service to allow workloads to authenticate to supported resources without embedding long-lived credentials.

The implementation and capabilities vary by provider.

### 🖆 Identity Federation

A trust arrangement that allows identities authenticated by one organization or identity provider to access resources in another security domain.

### 🖆 Single Sign-On (SSO)

An authentication arrangement that allows users to access multiple related applications through one authentication session or trusted identity provider.

### 🖆 Multi-Factor Authentication (MFA)

An authentication method requiring two or more distinct factor categories.

Common factor categories:

* Something you know: password or PIN.
* Something you have: security key or authenticator device.
* Something you are: fingerprint or facial characteristic.

### 🖆 Two-Factor Authentication (2FA)

An authentication method requiring two distinct authentication factors.

### 🖆 Passwordless Authentication

Authentication that does not require a conventional reusable password, often using passkeys, security keys, certificates, or other cryptographic methods.

### 🖆 Passkey

A FIDO-based credential that uses public-key cryptography for phishing-resistant authentication.

A passkey generally involves a private key protected by the user's device or credential manager and a corresponding public key registered with the service.

### 🖆 FIDO

An industry initiative and set of standards for strong authentication, including FIDO2 and related technologies.

### 🖆 FIDO2

A set of authentication standards that includes WebAuthn and CTAP, enabling passwordless and multi-factor authentication using public-key cryptography.

### 🖆 WebAuthn

A W3C web authentication standard that enables websites to register and authenticate users using public-key credentials.

### 🖆 Universal 2nd Factor (U2F)

An earlier FIDO authentication protocol that enables users to authenticate using physical security keys.

### 🖆 Security Key

A physical authentication device, often using FIDO standards, that provides cryptographic proof of possession.

### 🖆 Authenticator App

An application that generates or manages authentication credentials, such as time-based one-time passwords.

### 🖆 One-Time Password (OTP)

A temporary authentication code intended for one-time use or a limited validity period.

### 🖆 Time-Based One-Time Password (TOTP)

An OTP generated using a shared secret and the current time.

### 🖆 HMAC-Based One-Time Password (HOTP)

An OTP generated using a shared secret and an event counter.

### 🖆 Recovery Code

A backup authentication code used to regain access when a primary authentication method is unavailable.

### 🖆 Session

A period of interaction between an authenticated user or client and an application or service.

### 🖆 Session Identifier

A value used to associate requests with a particular application session.

### 🖆 Session Token

A credential or token representing an authenticated session or authorization context.

### 🖆 Session Timeout

A policy that terminates or requires reauthentication after a period of inactivity or elapsed time.

### 🖆 Account Lockout

A control that temporarily or permanently restricts account access after specified failed authentication attempts or other conditions.

### 🖆 Just-in-Time (JIT) Access

A model in which elevated permissions are granted only when needed and for a limited period.

### 🖆 Just Enough Administration (JEA)

A security approach that provides administrators with only the specific administrative capabilities required for a task.

### 🖆 Privilege Separation

The practice of dividing a system into components with different privilege levels to reduce the impact of compromise.

### 🖆 Segregation of Duties (SoD)

A control that divides sensitive responsibilities among multiple people or roles to reduce fraud, errors, and misuse.

# 🗁 Cryptography and Encryption

### 🖆 Cryptography

The science and practice of protecting information using mathematical techniques, including encryption, hashing, digital signatures, and key exchange.

### 🖆 Encryption

The transformation of readable information into ciphertext using a cryptographic algorithm and key.

### 🖆 Decryption

The process of converting ciphertext back into its original readable form using the appropriate cryptographic key.

### 🖆 Plaintext

Data in its original readable or unencrypted form.

### 🖆 Ciphertext

Data transformed by encryption so that it cannot be understood without the appropriate decryption capability.

### 🖆 Cipher

A cryptographic algorithm used to encrypt or decrypt information.

### 🖆 Cryptographic Key

A value used by a cryptographic algorithm to perform operations such as encryption, decryption, signing, or verification.

### 🖆 Symmetric Encryption

An encryption method in which the same secret key, or closely related secret key material, is used for encryption and decryption.

Examples:

* AES.
* ChaCha20.

### 🖆 Asymmetric Encryption

A cryptographic approach using a mathematically related public and private key pair.

It is commonly used for key establishment, digital signatures, and authentication.

### 🖆 Public Key

The publicly distributable part of an asymmetric key pair.

### 🖆 Private Key

The secret part of an asymmetric key pair that must be protected from unauthorized access.

### 🖆 Key Pair

A related public key and private key used in asymmetric cryptography.

### 🖆 Advanced Encryption Standard (AES)

A widely used symmetric block cipher standardized by NIST.

AES supports key sizes of 128, 192, and 256 bits.

### 🖆 ChaCha20

A stream cipher designed for efficient software implementation and used in modern cryptographic protocols.

### 🖆 RSA

An asymmetric cryptographic algorithm based on the mathematical difficulty of integer factorization.

RSA can be used for encryption and digital signatures, with appropriate padding schemes.

### 🖆 Elliptic Curve Cryptography (ECC)

A family of public-key cryptographic techniques based on elliptic-curve mathematics.

### 🖆 Elliptic Curve Diffie-Hellman (ECDH)

A key agreement mechanism that allows parties to establish shared secret material using elliptic-curve cryptography.

### 🖆 Diffie-Hellman (DH)

A key agreement method that allows two parties to establish shared secret material over an insecure communication channel.

### 🖆 Key Exchange

A process through which communicating parties establish or exchange cryptographic key material.

### 🖆 Hybrid Encryption

A method combining asymmetric cryptography for key establishment or protection with symmetric encryption for efficient data encryption.

### 🖆 Block Cipher

A symmetric encryption algorithm that processes data in fixed-size blocks.

### 🖆 Stream Cipher

A symmetric encryption algorithm that generates a keystream and combines it with plaintext data.

### 🖆 Cipher Mode

A method defining how a block cipher processes data beyond a single block.

Examples include:

* CBC.
* CTR.
* GCM.
* XTS.

### 🖆 Authenticated Encryption

Encryption that also provides integrity and authenticity protection for encrypted data.

### 🖆 Authenticated Encryption with Associated Data (AEAD)

An encryption construction that protects plaintext confidentiality and integrity while also authenticating additional associated data that remains unencrypted.

AES-GCM and ChaCha20-Poly1305 are common AEAD constructions.

### 🖆 Initialization Vector (IV)

A value used by certain cryptographic modes to initialize an encryption operation.

An IV is generally not a secret key, but its uniqueness or unpredictability requirements depend on the algorithm and mode.

### 🖆 Nonce

A value intended to be used only once within a defined cryptographic context.

Some algorithms require nonce uniqueness under a given key.

### 🖆 Salt

A random or unique value added to input before a cryptographic operation, commonly used in password hashing to prevent identical passwords from producing identical stored hashes.

### 🖆 Hash Function

A function that maps input data of arbitrary length to a fixed-size output.

### 🖆 Cryptographic Hash

A hash function designed to provide properties such as preimage resistance, second-preimage resistance, and collision resistance.

### 🖆 SHA-256

A member of the SHA-2 family that produces a 256-bit hash value.

### 🖆 SHA-3

A family of cryptographic hash functions standardized by NIST and based on the Keccak construction.

### 🖆 MD5

An older 128-bit hash function that is unsuitable for security-sensitive collision-resistant applications.

### 🖆 SHA-1

An older 160-bit hash function with known collision weaknesses and unsuitable for modern collision-resistant security applications.

### 🖆 Password Hashing

The process of transforming passwords into stored verification values using a password-hashing algorithm.

### 🖆 Password-Based Key Derivation Function (PBKDF)

A cryptographic function that derives key material from a password, typically using a salt and configurable computational cost.

### 🖆 Argon2

A memory-hard password-hashing function designed to resist large-scale password cracking.

### 🖆 bcrypt

A password-hashing algorithm based on the Blowfish cipher and designed with a configurable computational cost.

### 🖆 scrypt

A memory-hard password-based key derivation function designed to make large-scale parallel password cracking more expensive.

### 🖆 Key Derivation Function (KDF)

A function that derives cryptographic key material from existing secret material.

### 🖆 HMAC

A keyed-hash message authentication construction used to verify message integrity and authenticity.

### 🖆 Message Authentication Code (MAC)

A cryptographic value used to verify the integrity and authenticity of a message using a shared secret.

### 🖆 Digital Signature

A cryptographic mechanism that allows a signer to authenticate a message or document and provide evidence that it has not been modified after signing.

### 🖆 Digital Certificate

An electronic document that binds an identity or subject to a public key and is digitally signed by a certificate authority or another trusted issuer.

### 🖆 Public Key Infrastructure (PKI)

A framework of policies, roles, processes, cryptographic keys, certificates, and trusted authorities used to manage public-key identities and trust.

### 🖆 Certificate Authority (CA)

An entity that issues and signs digital certificates according to defined validation and issuance policies.

### 🖆 Registration Authority (RA)

An entity that verifies certificate applicants or requests on behalf of a certificate authority.

### 🖆 Root Certificate

A certificate associated with a trust anchor, commonly a root CA, that is trusted by a system or application.

### 🖆 Intermediate Certificate

A certificate issued by a higher-level CA and used to issue other certificates.

### 🖆 Certificate Chain

A sequence of certificates linking an end-entity certificate to a trusted root certificate.

### 🖆 Certificate Signing Request (CSR)

A request containing a public key and identifying information that is submitted to a CA when requesting a certificate.

### 🖆 X.509

A standard defining the format and structure of public-key certificates and certificate revocation information.

### 🖆 Certificate Revocation

The process of invalidating a certificate before its scheduled expiration.

### 🖆 Certificate Revocation List (CRL)

A signed list of certificates that a certificate authority has revoked.

### 🖆 Online Certificate Status Protocol (OCSP)

A protocol used to obtain information about the revocation status of a digital certificate.

### 🖆 Certificate Pinning

A technique that restricts an application to trusting specific certificates or public keys rather than relying exclusively on the general system trust store.

### 🖆 Key Management

The lifecycle management of cryptographic keys, including generation, distribution, storage, rotation, backup, revocation, and destruction.

### 🖆 Key Rotation

The process of replacing cryptographic keys periodically or when required by a security event or policy.

### 🖆 Key Escrow

An arrangement in which cryptographic keys or recovery mechanisms are held by an authorized third party or organization under defined controls.

### 🖆 Hardware Security Module (HSM)

A specialized hardware device that securely generates, stores, and uses cryptographic keys and performs cryptographic operations.

### 🖆 Trusted Platform Module (TPM)

A hardware-based security component that provides protected cryptographic functions and can support device identity, secure boot measurements, and key protection.

### 🖆 Secure Enclave

An isolated hardware-backed execution or storage environment designed to protect sensitive operations and information.

### 🖆 Envelope Encryption

A method in which data is encrypted using a data encryption key, and that key is separately protected using another key, often a key-encryption key.

### 🖆 Data Encryption Key (DEK)

A cryptographic key used directly to encrypt or decrypt data.

### 🖆 Key Encryption Key (KEK)

A cryptographic key used to encrypt or protect other cryptographic keys.

### 🖆 Perfect Forward Secrecy (PFS)

A property of a communication protocol in which compromise of a long-term private key does not automatically reveal previously established session keys.

### 🖆 Quantum-Resistant Cryptography

Cryptographic algorithms designed to resist attacks from both classical and sufficiently capable quantum computers.

### 🖆 Post-Quantum Cryptography (PQC)

Cryptographic techniques intended to remain secure against attacks by quantum computers.

### 🖆 Cryptographic Agility

The ability to replace or update cryptographic algorithms, protocols, and key sizes without redesigning an entire system.

# 🗁 Secure Communication and Network Protocols

### 🖆 Transport Layer Security (TLS)

A cryptographic protocol that provides confidentiality, integrity, and authentication for communication between applications.

### 🖆 Secure Sockets Layer (SSL)

A deprecated predecessor to TLS. SSL versions should not be used for modern secure communication.

### 🖆 HTTPS

HTTP communication protected using TLS.

### 🖆 HTTP Strict Transport Security (HSTS)

A web security policy that instructs browsers to access a website using HTTPS for a defined period.

### 🖆 Certificate Transparency (CT)

A framework for publicly logging and monitoring issued TLS certificates to help detect misissuance and suspicious certificate activity.

### 🖆 STARTTLS

A protocol mechanism that upgrades an existing plaintext connection to TLS when supported by both communicating parties.

### 🖆 Secure Shell (SSH)

A protocol for secure remote login, command execution, and tunneling over an encrypted connection.

### 🖆 SSH Key Authentication

An SSH authentication method using a public and private key pair instead of a reusable account password.

### 🖆 SSH Agent

A process that manages private-key operations for SSH authentication without requiring the private key to be repeatedly unlocked.

### 🖆 VPN

A Virtual Private Network that creates a protected communication path across an underlying network.

### 🖆 IPsec

A suite of protocols that provides security services at the IP layer, including authentication, integrity, and confidentiality.

### 🖆 WireGuard

A modern VPN protocol and implementation designed around a relatively small cryptographic and protocol design.

### 🖆 OpenVPN

An open-source VPN solution that uses TLS-based mechanisms and supports multiple deployment configurations.

### 🖆 Secure File Transfer Protocol (SFTP)

A file-transfer protocol that operates over SSH and provides encrypted file operations.

SFTP is distinct from FTP over TLS.

### 🖆 FTPS

FTP secured using TLS.

### 🖆 Secure DNS

A broad term for mechanisms that protect DNS communication or provide authenticity and integrity assurances.

### 🖆 DNSSEC

DNS Security Extensions, which use digital signatures to provide data-origin authentication and integrity for DNS records.

DNSSEC does not encrypt DNS queries.

### 🖆 DNS over HTTPS (DoH)

A mechanism for sending DNS queries over HTTPS.

### 🖆 DNS over TLS (DoT)

A mechanism for sending DNS queries through a TLS-protected connection.

### 🖆 Secure Network Protocol

A communication protocol designed to provide one or more security properties such as authentication, confidentiality, integrity, or replay protection.

# 🗁 Web and Application Security

### 🖆 Secure Software Development Lifecycle (SSDLC)

A software development lifecycle that incorporates security requirements, threat modeling, secure coding, testing, deployment controls, and ongoing maintenance.

### 🖆 Secure Coding

The practice of writing software that avoids common security weaknesses and follows established defensive programming principles.

### 🖆 Input Validation

The process of checking that supplied input conforms to expected types, formats, ranges, and business rules.

### 🖆 Output Encoding

The transformation of data into a safe representation appropriate for its output context, reducing the risk of injection attacks such as XSS.

### 🖆 Parameterized Query

A database query that separates query structure from supplied parameter values, helping prevent SQL injection.

### 🖆 Prepared Statement

A database statement prepared separately from its parameter values, allowing values to be supplied without treating them as SQL syntax.

### 🖆 Content Security Policy (CSP)

A browser security policy that restricts permitted content sources and execution behavior to reduce risks such as XSS and data injection.

### 🖆 Same-Origin Policy (SOP)

A browser security mechanism that restricts how documents and scripts from one origin can interact with resources from another origin.

### 🖆 Cross-Origin Resource Sharing (CORS)

A browser-enforced mechanism that allows servers to specify which cross-origin requests may access their resources.

CORS is not an authentication or authorization system.

### 🖆 Secure Cookie

A cookie configured with security attributes to reduce exposure and unintended access.

Important attributes include:

* `Secure`: sends the cookie only over secure connections.
* `HttpOnly`: prevents access through ordinary client-side JavaScript APIs.
* `SameSite`: controls when cookies are sent with cross-site requests.

### 🖆 HttpOnly

A cookie attribute that prevents ordinary browser scripts from reading the cookie through APIs such as `document.cookie`.

### 🖆 SameSite Cookie

A cookie attribute that controls whether the browser sends a cookie with cross-site requests.

Common values include `Strict`, `Lax`, and `None`.

### 🖆 Secure Cookie Flag

A cookie attribute that restricts transmission to secure connections.

### 🖆 Subresource Integrity (SRI)

A browser mechanism that verifies externally loaded resources against a cryptographic hash specified by the page.

### 🖆 Security Headers

HTTP response headers that communicate security policies and browser behavior.

Examples include:

* `Content-Security-Policy`.
* `Strict-Transport-Security`.
* `X-Content-Type-Options`.
* `Referrer-Policy`.
* `Permissions-Policy`.

### 🖆 X-Content-Type-Options

An HTTP response header that can instruct browsers not to perform MIME-type sniffing, commonly using the value `nosniff`.

### 🖆 Referrer-Policy

An HTTP response header that controls how much referrer information browsers include when navigating or requesting resources.

### 🖆 Permissions-Policy

An HTTP response header that allows a website to control access to selected browser features and APIs.

### 🖆 Frame Ancestors

A CSP directive that specifies which parent origins may embed a page in a frame.

### 🖆 Clickjacking Protection

Controls that reduce the risk of a page being embedded or visually manipulated to trick users into unintended actions.

### 🖆 API Security

The protection of application programming interfaces through authentication, authorization, validation, rate limiting, transport security, and monitoring.

### 🖆 API Key

A credential used to identify or authorize an application or client when accessing an API.

API keys should be protected and appropriately scoped. They should not be treated as a complete substitute for user authentication or fine-grained authorization.

### 🖆 Bearer Token

A token that grants access to whoever possesses it, subject to the receiving service's validation and authorization rules.

### 🖆 JSON Web Token (JWT)

A compact token format for representing claims, commonly signed or authenticated and sometimes encrypted.

A signed JWT is not automatically encrypted; its payload may be readable by anyone who obtains it.

### 🖆 JSON Web Signature (JWS)

A format for representing digitally signed or MAC-protected content.

### 🖆 JSON Web Encryption (JWE)

A format for representing encrypted content using JSON-based structures.

### 🖆 OAuth 2.0

An authorization framework that allows applications to obtain limited access to resources on behalf of a user or themselves.

OAuth 2.0 is primarily an authorization framework, not a complete user authentication protocol.

### 🖆 OpenID Connect (OIDC)

An identity layer built on OAuth 2.0 that enables clients to verify user authentication and obtain standardized identity information.

### 🖆 Scope

A named permission or access range requested or granted within an authorization system, such as an OAuth 2.0 flow.

### 🖆 Access Token

A credential used to access a protected resource.

### 🖆 Refresh Token

A credential used to obtain new access tokens without requiring the user to repeat the complete authentication process.

### 🖆 PKCE

Proof Key for Code Exchange, an OAuth extension that protects authorization code flows against certain authorization-code interception attacks.

### 🖆 Rate Limiting

A control that restricts how frequently a client can make requests or perform operations within a defined period.

### 🖆 Request Throttling

The practice of controlling request processing rates to protect system capacity and prevent abuse.

### 🖆 CAPTCHA

A challenge-response mechanism intended to distinguish human users from automated systems.

### 🖆 Bot Detection

The identification of automated traffic through signals such as request patterns, browser characteristics, behavior, and reputation.

### 🖆 Web Application Firewall (WAF)

A security control that inspects HTTP traffic and applies rules to detect or block malicious web requests.

### 🖆 API Gateway Security

Security controls applied at an API gateway, including authentication, authorization, TLS termination, request validation, and rate limiting.

### 🖆 Software Composition Analysis (SCA)

The examination of third-party libraries, packages, and dependencies to identify known vulnerabilities, licensing issues, and outdated components.

### 🖆 Dependency Confusion

A supply-chain attack that exploits package resolution behavior to cause a build or application to download an unintended package instead of the expected internal dependency.

### 🖆 Typosquatting Package Attack

An attack in which a malicious package uses a name resembling a legitimate dependency to trick developers or automated build systems.

### 🖆 Dependency Pinning

The practice of specifying exact or controlled dependency versions to improve reproducibility and reduce unexpected dependency changes.

### 🖆 Lockfile

A file that records resolved dependency versions and related package metadata to support reproducible dependency installation.

### 🖆 Software Bill of Materials (SBOM)

A structured inventory of software components and dependencies included in a software product.

### 🖆 Artifact Signing

The cryptographic signing of software artifacts to help verify their origin and detect unauthorized modification.

### 🖆 Code Signing

The application of a digital signature to software or code to establish publisher identity and detect tampering.

### 🖆 Reproducible Build

A build process that produces equivalent output from the same source inputs and controlled build environment.

### 🖆 Build Provenance

Information describing how, where, and from which inputs a software artifact was produced.

### 🖆 Software Supply Chain Security

The protection of source code, dependencies, build infrastructure, CI/CD pipelines, artifacts, and distribution channels.

# 🗁 Endpoint, Operating System, and Infrastructure Security

### 🖆 Endpoint Detection and Response (EDR)

A security technology that monitors endpoint activity, detects suspicious behavior, and supports investigation and response.

### 🖆 Extended Detection and Response (XDR)

A security approach that correlates detection and response data across multiple security domains, such as endpoints, networks, email, and cloud workloads.

### 🖆 Antivirus (AV)

Software designed to detect, block, and remove malware using signatures, heuristics, behavior analysis, or other detection techniques.

### 🖆 Anti-Malware

Security software designed to identify and prevent malicious software, including threats that may not be classified as traditional viruses.

### 🖆 Host-Based Firewall

A firewall running on an individual endpoint or server that controls network traffic to and from that host.

### 🖆 Secure Boot

A boot process that verifies the authenticity or integrity of boot components before allowing them to execute.

### 🖆 Measured Boot

A boot process that records measurements of boot components, often using a TPM, so that system integrity can be evaluated later.

### 🖆 Full-Disk Encryption (FDE)

The encryption of an entire storage device or disk volume to protect data when the device is powered off or otherwise inaccessible.

### 🖆 File-Level Encryption

The encryption of individual files or groups of files rather than an entire storage device.

### 🖆 BitLocker

A Microsoft Windows disk-encryption technology that can use TPM-backed protection and recovery mechanisms.

### 🖆 LUKS

Linux Unified Key Setup, a standard for disk encryption management commonly used with Linux block devices.

### 🖆 FileVault

Apple's built-in full-disk encryption technology for macOS.

### 🖆 SELinux

Security-Enhanced Linux, a Linux security module that provides mandatory access-control capabilities through security policies.

### 🖆 AppArmor

A Linux security module that provides application confinement using profile-based access restrictions.

### 🖆 Linux Capabilities

A Linux mechanism that divides traditional root privileges into smaller units that can be granted independently.

### 🖆 System Hardening

The process of securing an operating system by applying patches, removing unnecessary components, limiting services, restricting privileges, and enforcing secure configurations.

### 🖆 Secure Configuration

A system configuration that follows established security requirements and minimizes unnecessary exposure.

### 🖆 CIS Benchmark

A collection of security configuration recommendations published by the Center for Internet Security for operating systems, applications, cloud platforms, and other technologies.

### 🖆 Security Configuration Management (SCM)

The practice of maintaining, evaluating, and enforcing secure configurations across IT systems.

### 🖆 Endpoint Protection Platform (EPP)

A security platform designed to prevent and detect endpoint threats, often including antivirus, exploit prevention, and device protection features.

### 🖆 Application Allowlisting

A control that permits only approved applications, scripts, or executables to run.

### 🖆 Application Denylisting

A control that blocks specified applications or executable content from running.

### 🖆 Device Control

Security policies that restrict the use of removable storage, peripheral devices, or other hardware interfaces.

### 🖆 USB Security

The protection of systems and information against threats involving USB devices, including unauthorized storage, malicious peripherals, and data exfiltration.

### 🖆 Disk Wiping

The process of securely removing data from storage media according to an appropriate sanitization method.

### 🖆 Secure Erase

A storage-device operation or procedure intended to make previously stored data inaccessible.

### 🖆 Data Sanitization

The process of rendering data inaccessible through methods such as clearing, purging, or physical destruction.

# 🗁 Network Security Technologies

### 🖆 Firewall

A security control that monitors and filters network traffic according to defined rules.

### 🖆 Packet Filtering Firewall

A firewall that evaluates network packets using information such as source address, destination address, protocol, and port.

### 🖆 Stateful Firewall

A firewall that tracks the state of network connections and makes filtering decisions using connection context.

### 🖆 Stateless Firewall

A firewall that evaluates packets independently without maintaining connection-state information.

### 🖆 Next-Generation Firewall (NGFW)

A firewall that combines traditional traffic filtering with additional capabilities such as application awareness, intrusion prevention, and threat intelligence.

### 🖆 Web Application Firewall (WAF)

A firewall designed specifically to inspect and filter web application traffic.

### 🖆 Network Firewall

A firewall that protects network boundaries or segments by controlling traffic between network zones.

### 🖆 Intrusion Detection System (IDS)

A security system that monitors activity for signs of malicious behavior or policy violations and generates alerts.

### 🖆 Intrusion Prevention System (IPS)

A security system that detects and can actively block or prevent suspicious activity.

### 🖆 Network Intrusion Detection System (NIDS)

An IDS that monitors network traffic for suspicious patterns and known attack signatures.

### 🖆 Host Intrusion Detection System (HIDS)

An IDS that monitors activity on an individual host, such as file changes, logs, and system events.

### 🖆 Network Intrusion Prevention System (NIPS)

A network security system that detects and blocks malicious traffic.

### 🖆 Network Segmentation

The division of a network into separate logical or physical sections to limit communication and reduce the impact of compromise.

### 🖆 Microsegmentation

A security approach that applies fine-grained access policies between individual workloads, services, or application components.

### 🖆 Demilitarized Zone (DMZ)

A network segment used to isolate externally accessible services from internal trusted networks.

### 🖆 Network Access Control (NAC)

A technology or policy framework that controls network access based on identity, device state, authentication, and compliance requirements.

### 🖆 Network Access Control List (NACL)

A set of rules that allows or denies network traffic at a defined network boundary or resource.

The exact behavior and statefulness depend on the platform.

### 🖆 Proxy Server

An intermediary that forwards requests between clients and destination services.

### 🖆 Forward Proxy

A proxy that acts on behalf of clients when they access external services.

### 🖆 Reverse Proxy

A proxy that receives client requests and forwards them to backend services.

### 🖆 Secure Web Gateway (SWG)

A security service that filters and controls users' access to web resources.

### 🖆 Network Detection and Response (NDR)

A security approach that analyzes network traffic and telemetry to identify suspicious activity and support incident investigation.

### 🖆 Intrusion Detection Signature

A rule or pattern used to identify known malicious activity or suspicious behavior.

### 🖆 Threat Signature

A recognizable pattern associated with a known threat, attack, or malicious artifact.

### 🖆 Indicator of Compromise (IOC)

An observable artifact that may indicate a security compromise.

Examples include:

* Malicious IP addresses.
* Suspicious domain names.
* File hashes.
* Unexpected processes.
* Unusual registry modifications.
* Suspicious authentication events.

### 🖆 Indicator of Attack (IOA)

A behavioral signal suggesting that an attack is occurring or being attempted, rather than merely identifying a known malicious artifact.

### 🖆 Network Honeypot

A deliberately exposed decoy system designed to attract, observe, and study suspicious activity.

### 🖆 Honeynet

A collection of interconnected honeypots designed to simulate a larger environment.

### 🖆 Sinkhole

A controlled destination used to redirect malicious or unwanted traffic for analysis, containment, or disruption.

### 🖆 Zero Trust Network Access (ZTNA)

A security approach that grants access to specific applications or resources based on verified identity and context rather than assuming trust based on network location.

### 🖆 Secure Access Service Edge (SASE)

An architectural model that combines networking and cloud-delivered security capabilities into an integrated service.

### 🖆 Security Service Edge (SSE)

A security-focused set of cloud-delivered services that commonly includes secure web gateway, cloud access security broker, and zero trust network access capabilities.

# 🗁 Cloud, Container, and Virtualization Security

### 🖆 Cloud Security

The practices, technologies, and policies used to protect cloud infrastructure, applications, workloads, identities, and data.

### 🖆 Shared Responsibility Model

A model that divides security responsibilities between a cloud provider and its customer.

The exact division depends on the provider, service model, and service configuration.

### 🖆 Cloud Security Posture Management (CSPM)

A security discipline and technology category focused on identifying cloud misconfigurations, compliance issues, and risky configurations.

### 🖆 Cloud Workload Protection Platform (CWPP)

A security platform designed to protect workloads such as virtual machines, containers, and serverless functions.

### 🖆 Cloud Access Security Broker (CASB)

A security control that provides visibility and policy enforcement for the use of cloud services.

### 🖆 Cloud Security Alliance (CSA)

An organization that promotes security research, guidance, and best practices for cloud computing.

### 🖆 Cloud IAM

Identity and access management capabilities used to control access to cloud resources and services.

### 🖆 Cloud Key Management Service (KMS)

A managed service for creating, storing, controlling, and using cryptographic keys.

### 🖆 Cloud HSM

A hardware security module service provided through a cloud platform or hosted infrastructure.

### 🖆 Cloud Audit Logging

The recording of administrative actions, API calls, access events, and resource changes in a cloud environment.

### 🖆 Container Security

The protection of container images, registries, runtimes, workloads, orchestration platforms, and supporting infrastructure.

### 🖆 Container Image Scanning

The examination of container images for known vulnerabilities, exposed secrets, outdated packages, and insecure configurations.

### 🖆 Container Runtime Security

Security controls that monitor and restrict container behavior while containers are executing.

### 🖆 Container Escape

An attack or vulnerability that allows a process inside a container to access the host or resources outside its intended isolation boundary.

### 🖆 Image Provenance

Information about the origin, build process, source inputs, and authenticity of a container image or software artifact.

### 🖆 Image Signing

The cryptographic signing of container images to verify their origin and detect unauthorized modification.

### 🖆 Kubernetes Security

The protection of Kubernetes clusters, control-plane components, nodes, workloads, secrets, network communication, and API access.

### 🖆 Kubernetes RBAC

The Kubernetes authorization mechanism that controls access to API resources through roles and role bindings.

### 🖆 Kubernetes Network Policy

A Kubernetes resource used to define permitted network communication between selected pods and, depending on the implementation, external endpoints.

### 🖆 Kubernetes Pod Security

The security controls governing how pods and their containers execute, including privilege restrictions, security contexts, and admission policies.

### 🖆 Admission Controller

A Kubernetes component that intercepts API requests after authentication and authorization but before objects are persisted, allowing requests to be validated or modified.

### 🖆 Pod Security Standards

Kubernetes-defined security profiles for pod configurations: Privileged, Baseline, and Restricted.

### 🖆 Secrets Management

The controlled storage, distribution, rotation, auditing, and revocation of credentials and other sensitive values.

### 🖆 Workload Identity

An identity assigned to an application workload, allowing it to authenticate to services without relying on embedded long-lived credentials.

### 🖆 Runtime Protection

Security controls that monitor or restrict systems and applications while they are executing.

### 🖆 Virtualization Security

The protection of hypervisors, virtual machines, virtual networks, management interfaces, and virtualized workloads.

### 🖆 Hypervisor Security

The protection of the virtualization layer that manages virtual machines and their access to underlying hardware.

### 🖆 VM Isolation

The separation of virtual machines to prevent unintended access to another VM's memory, storage, or resources.

### 🖆 Serverless Security

The protection of serverless applications, functions, event triggers, identities, dependencies, and managed service configurations.

### 🖆 Immutable Infrastructure

An infrastructure approach in which deployed resources are replaced with newly built versions rather than modified in place.

# 🗁 Security Testing and Assessment

### 🖆 Security Testing

The evaluation of systems, applications, infrastructure, and processes to identify security weaknesses and verify controls.

### 🖆 Security Audit

A structured examination of security controls, policies, configurations, evidence, and operational practices against defined requirements.

### 🖆 Security Assessment

An evaluation of the security condition of an asset, system, application, or organization.

### 🖆 Penetration Testing (Pentest)

An authorized security assessment in which testers simulate attacker techniques to identify and demonstrate exploitable weaknesses within an agreed scope.

### 🖆 Red Team

A group that simulates adversary behavior to evaluate an organization's ability to prevent, detect, and respond to attacks.

### 🖆 Blue Team

A defensive security team responsible for protecting systems, monitoring threats, detecting incidents, and responding to attacks.

### 🖆 Purple Team

A collaborative approach in which offensive and defensive security teams work together to improve detection, prevention, and response capabilities.

### 🖆 White Hat Hacker

A security professional who performs authorized testing and research to improve security.

### 🖆 Black Hat Hacker

An attacker who uses hacking techniques for unauthorized or malicious purposes.

### 🖆 Gray Hat Hacker

A person who may identify or investigate security weaknesses without full authorization, often outside conventional ethical or legal boundaries.

### 🖆 Ethical Hacking

Authorized security testing that uses attacker techniques to identify weaknesses and improve defenses.

### 🖆 Vulnerability Research

The investigation of software, hardware, or system weaknesses to understand their causes, impact, and possible mitigations.

### 🖆 Responsible Disclosure

A coordinated approach to reporting vulnerabilities to affected vendors or organizations and allowing time for remediation before public disclosure.

### 🖆 Coordinated Vulnerability Disclosure (CVD)

A process in which researchers, vendors, and other stakeholders coordinate vulnerability reporting, validation, remediation, and disclosure.

### 🖆 Bug Bounty Program

A program that rewards researchers for reporting valid security vulnerabilities according to defined scope and rules.

### 🖆 Vulnerability Disclosure Program (VDP)

A formal process through which organizations receive and manage vulnerability reports.

### 🖆 Static Application Security Testing (SAST)

A testing method that analyzes source code, bytecode, or binaries without executing the application to identify potential security weaknesses.

### 🖆 Dynamic Application Security Testing (DAST)

A testing method that examines a running application by sending requests and analyzing its responses.

### 🖆 Interactive Application Security Testing (IAST)

A testing approach that combines runtime application instrumentation with analysis of application behavior during testing.

### 🖆 Runtime Application Self-Protection (RASP)

A security technology that monitors application execution and may detect or block attacks from within the application runtime.

### 🖆 Software Composition Analysis (SCA)

A method for analyzing third-party components and dependencies for vulnerabilities, licensing issues, and supply-chain risks.

### 🖆 Infrastructure as Code Security

The examination of infrastructure definitions, deployment templates, and configuration code for insecure settings and policy violations.

### 🖆 Container Security Scanning

The analysis of container images and related artifacts for known vulnerabilities, exposed secrets, and insecure configurations.

### 🖆 Fuzz Testing

A testing technique that supplies unexpected, malformed, or randomly generated inputs to discover crashes, memory errors, and other defects.

### 🖆 Mutation Testing

A testing technique that introduces controlled changes to code to evaluate whether tests detect the resulting behavior differences. In security testing, it may help assess the effectiveness of validation and security checks.

### 🖆 Security Regression Testing

Testing performed after changes to verify that previously corrected vulnerabilities have not reappeared.

### 🖆 Penetration Test Scope

The agreed boundaries defining which systems, applications, networks, accounts, and activities are permitted during a penetration test.

### 🖆 Rules of Engagement (RoE)

The formal conditions governing an authorized security assessment, including scope, timing, communication, permitted techniques, and emergency procedures.

### 🖆 Proof of Concept (PoC)

A demonstration that a vulnerability or technical weakness can produce a particular result.

### 🖆 False Positive

A security alert or finding incorrectly identified as a genuine threat or vulnerability.

### 🖆 False Negative

A genuine threat or vulnerability that a detection or testing process fails to identify.

### 🖆 True Positive

A correctly identified security event or vulnerability.

### 🖆 True Negative

A correctly classified benign condition that does not trigger an incorrect security alert.

# 🗁 Security Operations and Incident Response

### 🖆 Security Operations Center (SOC)

A centralized team or function responsible for monitoring, detecting, investigating, and coordinating responses to security threats.

### 🖆 Security Information and Event Management (SIEM)

A platform that collects, normalizes, correlates, and analyzes security events and logs from multiple sources.

### 🖆 Security Orchestration, Automation and Response (SOAR)

A technology category that automates security workflows, coordinates tools, and supports incident response activities.

### 🖆 Security Event

An observable occurrence relevant to the security of a system, network, application, or organization.

### 🖆 Security Incident

An event or series of events that compromises or threatens the confidentiality, integrity, or availability of information or systems.

### 🖆 Incident Response (IR)

The structured process of preparing for, detecting, analyzing, containing, eradicating, and recovering from security incidents.

### 🖆 Incident Response Plan (IRP)

A documented plan defining roles, procedures, communication channels, escalation paths, and actions for responding to security incidents.

### 🖆 Incident Response Team (IRT)

A group responsible for coordinating and executing security incident response activities.

### 🖆 Computer Security Incident Response Team (CSIRT)

A specialized team that coordinates the handling of computer security incidents and provides related security support.

### 🖆 Computer Emergency Response Team (CERT)

A term used for organizations or teams that coordinate responses to computer security incidents and provide security guidance.

### 🖆 Incident Triage

The initial assessment of a reported security event to determine its validity, severity, urgency, and required response.

### 🖆 Incident Classification

The categorization of security incidents according to type, impact, affected assets, or other defined criteria.

### 🖆 Incident Severity

A measure of how serious an incident is based on factors such as operational impact, affected data, scope, and business consequences.

### 🖆 Incident Containment

Actions taken to limit the spread, impact, or continued activity of a security incident.

### 🖆 Incident Eradication

The removal of malicious artifacts, unauthorized access mechanisms, and underlying causes from affected systems.

### 🖆 Incident Recovery

The process of restoring affected systems and services to a secure and operational state.

### 🖆 Post-Incident Review

An examination of an incident after response activities to identify causes, lessons learned, and improvement actions.

### 🖆 Root Cause Analysis (RCA)

A structured investigation to identify the underlying reasons an incident or failure occurred.

### 🖆 Digital Forensics

The collection, preservation, examination, and analysis of digital evidence.

### 🖆 Digital Evidence

Information stored or transmitted in digital form that may be relevant to an investigation.

### 🖆 Chain of Custody

A documented record of how evidence is collected, transferred, accessed, stored, and preserved.

### 🖆 Forensic Image

A bit-for-bit copy of a storage device or defined data source created for forensic examination.

### 🖆 Memory Forensics

The analysis of volatile memory to identify processes, connections, injected code, credentials, and other artifacts.

### 🖆 Disk Forensics

The examination of storage media and file systems to identify relevant artifacts and evidence.

### 🖆 Log Analysis

The examination of system, application, network, and security logs to identify events, patterns, anomalies, and potential incidents.

### 🖆 Security Telemetry

Data collected from endpoints, networks, applications, cloud services, and other systems to support security monitoring and investigation.

### 🖆 Event Correlation

The process of connecting related events from multiple sources to identify patterns or potential incidents.

### 🖆 Alert Fatigue

A condition in which excessive or low-quality alerts reduce the ability of security personnel to identify and respond effectively to important events.

### 🖆 Security Playbook

A documented set of procedures for handling a specific security event or operational scenario.

### 🖆 Runbook

A step-by-step operational procedure used to perform a recurring task or respond to a defined situation.

### 🖆 Mean Time to Detect (MTTD)

The average time required to identify a security incident or other operational problem.

### 🖆 Mean Time to Respond (MTTR)

A metric describing the average time required to respond to an incident. The exact definition of the endpoint may vary between organizations.

### 🖆 Mean Time to Contain (MTTC)

The average time required to limit the impact or spread of a security incident.

### 🖆 Mean Time to Recover (MTTR)

A metric describing the average time required to restore a service or system after disruption. Because MTTR has multiple interpretations, reports should define the exact meaning being measured.

### 🖆 Threat Intelligence Platform (TIP)

A platform used to collect, organize, analyze, enrich, and distribute threat intelligence.

### 🖆 Threat Intelligence Feed

A source of structured or unstructured threat information, such as malicious IP addresses, domains, file hashes, and attack indicators.

### 🖆 MITRE ATT&CK

A knowledge base describing adversary tactics, techniques, and procedures based on observed real-world behavior.

### 🖆 Tactic

An attacker's high-level objective within the MITRE ATT&CK framework.

### 🖆 Technique

A method used by an adversary to achieve a particular objective.

### 🖆 Sub-Technique

A more specific variation or implementation of an ATT&CK technique.

### 🖆 Procedure

A documented example of how an adversary has implemented a technique or sub-technique.

### 🖆 Cyber Kill Chain

A model describing stages commonly associated with a cyberattack, from reconnaissance through actions on objectives.

### 🖆 Diamond Model of Intrusion Analysis

An analytical model that examines relationships between an adversary, infrastructure, capability, and victim during an intrusion.

# 🗁 Security Governance, Risk, and Compliance

### 🖆 Governance, Risk, and Compliance (GRC)

A coordinated approach to managing organizational governance, security and business risks, and compliance obligations.

### 🖆 Security Governance

The policies, structures, responsibilities, and oversight mechanisms used to direct and evaluate an organization's security program.

### 🖆 Security Risk

The possibility that a threat will exploit a vulnerability and cause harm to an asset or organization.

### 🖆 Risk Assessment

The process of identifying, analyzing, and evaluating risks to determine their significance and appropriate treatment.

### 🖆 Risk Analysis

The examination of risk likelihood, impact, causes, and existing controls.

### 🖆 Risk Evaluation

The comparison of analyzed risks against established risk criteria to determine whether further action is required.

### 🖆 Risk Treatment

The selection and implementation of measures to modify risk.

Common approaches include:

* Risk avoidance.
* Risk reduction.
* Risk sharing or transfer.
* Risk acceptance.

### 🖆 Risk Appetite

The amount and type of risk an organization is willing to accept while pursuing its objectives.

### 🖆 Risk Tolerance

The acceptable variation around a defined risk objective or threshold.

### 🖆 Inherent Risk

The level of risk before considering the effect of existing controls.

### 🖆 Residual Risk

The risk remaining after existing controls and mitigation measures have been considered.

### 🖆 Risk Register

A document or system that records identified risks, their owners, assessments, treatment plans, and status.

### 🖆 Risk Owner

The individual or role accountable for managing a particular risk.

### 🖆 Control Owner

The individual or team responsible for implementing and maintaining a security control.

### 🖆 Compliance

The state of meeting applicable laws, regulations, contractual requirements, standards, and internal policies.

### 🖆 Regulatory Compliance

Adherence to applicable legal and regulatory obligations.

### 🖆 Security Audit

An independent or structured evaluation of security controls, evidence, and practices against defined criteria.

### 🖆 Internal Audit

An organization's independent assurance activity that evaluates governance, risk management, and internal controls.

### 🖆 External Audit

An audit performed by an independent external party.

### 🖆 Security Awareness Training

Education intended to help users recognize threats and follow appropriate security practices.

### 🖆 Acceptable Use Policy (AUP)

A policy defining permitted and prohibited uses of organizational systems, networks, devices, and services.

### 🖆 Bring Your Own Device (BYOD)

A policy or practice allowing employees to use personally owned devices for work-related activities.

### 🖆 Mobile Device Management (MDM)

A technology and policy framework for managing and securing mobile devices.

### 🖆 Mobile Application Management (MAM)

A security and management approach focused on controlling enterprise applications and their data on mobile devices.

### 🖆 Data Protection Policy

A policy defining how an organization collects, processes, stores, shares, retains, and deletes information.

### 🖆 Data Retention

The practice of keeping information for a defined period based on operational, legal, regulatory, or contractual requirements.

### 🖆 Data Retention Policy

A documented set of rules defining how long information should be retained and how it should be disposed of.

### 🖆 Data Processing Agreement (DPA)

A legal agreement defining responsibilities and requirements when one party processes personal data on behalf of another.

### 🖆 Data Protection Impact Assessment (DPIA)

A structured assessment of privacy risks associated with a proposed or existing data-processing activity.

### 🖆 Privacy Impact Assessment (PIA)

An assessment of how a system, project, or process may affect individual privacy.

### 🖆 Personal Data

Information relating to an identified or identifiable individual, according to the applicable legal definition.

### 🖆 Personally Identifiable Information (PII)

Information that can identify an individual directly or indirectly, depending on context and applicable definitions.

### 🖆 Sensitive Personal Data

Personal information that receives additional protection under applicable laws or policies, such as certain health, financial, biometric, or other sensitive categories.

### 🖆 Data Controller

An entity that determines the purposes and means of processing personal data under applicable privacy frameworks.

### 🖆 Data Processor

An entity that processes personal data on behalf of a data controller under applicable privacy frameworks.

### 🖆 Data Subject

An individual to whom personal data relates.

### 🖆 General Data Protection Regulation (GDPR)

A European Union regulation governing the processing and protection of personal data of individuals within its scope.

### 🖆 California Consumer Privacy Act (CCPA)

A California privacy law providing qualifying consumers with rights concerning certain personal information collected by covered businesses.

### 🖆 Payment Card Industry Data Security Standard (PCI DSS)

A security standard for entities that store, process, or transmit payment card account data, or that can affect the security of the cardholder data environment.

### 🖆 ISO/IEC 27001

An international standard specifying requirements for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS).

### 🖆 ISO/IEC 27002

An international standard providing guidance on information security controls.

### 🖆 Information Security Management System (ISMS)

A systematic framework of policies, processes, responsibilities, and controls for managing information security risks.

### 🖆 NIST Cybersecurity Framework (NIST CSF)

A framework developed by NIST to help organizations manage cybersecurity risk through structured outcomes and guidance.

### 🖆 NIST Special Publication (NIST SP)

A series of technical and security publications produced by the National Institute of Standards and Technology.

### 🖆 NIST SP 800-53

A catalog of security and privacy controls for information systems and organizations.

### 🖆 NIST SP 800-61

A NIST publication providing guidance on computer security incident handling.

### 🖆 NIST SP 800-63

A NIST publication series covering digital identity guidelines.

### 🖆 SOC 2

An attestation framework based on the AICPA Trust Services Criteria that evaluates controls relevant to security, availability, processing integrity, confidentiality, and privacy.

### 🖆 Trust Services Criteria

Criteria used in SOC 2 examinations to evaluate controls across defined trust service categories.

### 🖆 COBIT

A framework for enterprise IT governance and management that includes risk and control practices.

### 🖆 CIS Controls

A prioritized set of cybersecurity safeguards published by the Center for Internet Security.

### 🖆 OWASP

The Open Worldwide Application Security Project, an organization that develops resources and guidance for improving application security.

### 🖆 OWASP Top 10

A widely used awareness document describing major categories of web application security risks.

### 🖆 Security Framework

A structured collection of principles, controls, processes, and guidance used to organize a security program.

# 🗁 Business Continuity and Disaster Recovery

### 🖆 Business Continuity

The ability of an organization to continue delivering essential products and services during and after disruptive events.

### 🖆 Business Continuity Management (BCM)

The management discipline for identifying threats to critical business activities and preparing the organization to maintain operations during disruption.

### 🖆 Business Continuity Plan (BCP)

A documented plan describing how an organization will maintain or restore essential business operations during a disruption.

### 🖆 Disaster Recovery (DR)

The processes and technologies used to restore IT systems, data, and services after a major disruption.

### 🖆 Disaster Recovery Plan (DRP)

A documented plan defining the procedures, responsibilities, resources, and priorities for recovering IT services after a disaster.

### 🖆 Business Impact Analysis (BIA)

An assessment that identifies critical business functions and evaluates the consequences of their disruption.

### 🖆 Recovery Time Objective (RTO)

The target maximum duration for restoring a system, service, or business process after disruption.

### 🖆 Recovery Point Objective (RPO)

The target maximum amount of data loss measured in time that an organization is willing to accept.

### 🖆 Maximum Tolerable Period of Disruption (MTPD)

The maximum period a business activity can remain disrupted before the resulting impact becomes unacceptable.

### 🖆 Maximum Tolerable Downtime (MTD)

A term often used for the maximum acceptable period of service interruption. Its exact relationship to MTPD depends on organizational definitions.

### 🖆 High Availability (HA)

An architectural approach that reduces service interruption through redundancy, failover, and fault-tolerant design.

### 🖆 Fault Tolerance

The ability of a system to continue operating when one or more components fail.

### 🖆 Redundancy

The provision of additional components, systems, or resources to maintain operation when primary components fail.

### 🖆 Failover

The process of switching operations from a failed or unavailable component to a standby or alternative component.

### 🖆 Failback

The process of returning operations from a backup or secondary environment to the original or preferred environment.

### 🖆 Backup

A separate copy of data or system information used for recovery after data loss, corruption, or disruption.

### 🖆 Backup Strategy

A defined approach to selecting backup methods, frequency, retention, storage locations, and recovery procedures.

### 🖆 Full Backup

A backup containing all selected data within the defined backup scope.

### 🖆 Incremental Backup

A backup containing changes made since the most recent backup of any type, according to the backup system's design.

### 🖆 Differential Backup

A backup containing changes made since the last full backup.

### 🖆 Immutable Backup

A backup protected against modification or deletion for a defined retention period through technical or administrative controls.

### 🖆 Offline Backup

A backup stored separately from active systems and not continuously accessible through normal network connections.

### 🖆 Air-Gapped Backup

A backup isolated from production networks through physical or logical separation.

### 🖆 Backup Verification

The process of checking that backup data is complete, readable, and suitable for recovery.

### 🖆 Restore Test

A test that verifies whether backed-up data or systems can be successfully restored.

### 🖆 Disaster Recovery Site

A separate location or environment prepared to host critical systems and services if the primary site becomes unavailable.

### 🖆 Hot Site

A disaster recovery location with systems and infrastructure ready for rapid operational use.

### 🖆 Warm Site

A recovery location with infrastructure and some resources prepared, but requiring additional setup or synchronization before full operation.

### 🖆 Cold Site

A recovery location with basic facilities that requires significant equipment installation and configuration before operations can resume.

### 🖆 Business Resilience

The ability of an organization to anticipate, withstand, adapt to, and recover from disruptions.

# 🗁 Security Metrics and Risk Indicators

### 🖆 Key Risk Indicator (KRI)

A metric used to monitor exposure to a particular risk and identify changes that may require action.

### 🖆 Key Performance Indicator (KPI)

A metric used to measure the performance or effectiveness of an activity or process.

### 🖆 Key Security Indicator (KSI)

A measure used to evaluate a security condition, control, or capability.

### 🖆 Mean Time to Patch

The average time required to deploy a relevant security patch after it becomes available or after a vulnerability is identified, according to the organization's defined measurement.

### 🖆 Patch Compliance Rate

The percentage of systems or software components that meet the organization's patching requirements.

### 🖆 Vulnerability Remediation Rate

The proportion of identified vulnerabilities that have been successfully corrected within a defined period.

### 🖆 Security Incident Rate

The number or frequency of security incidents within a defined period.

### 🖆 Phishing Simulation Rate

A measurement of user responses during authorized phishing simulation exercises, such as click rates or credential-submission rates.

### 🖆 Security Awareness Completion Rate

The percentage of users who complete required security awareness training.

### 🖆 Mean Time Between Failures (MTBF)

The average operating time between system failures. It is an availability and reliability metric that can also support security resilience planning.

### 🖆 Security Coverage

The proportion of assets, users, systems, or activities monitored or protected by specified security controls.

### 🖆 Vulnerability Exposure Window

The period during which a vulnerability remains present and potentially exploitable before effective remediation or mitigation.

### 🖆 Attack Surface Reduction

The reduction of exposed services, interfaces, permissions, and components that could be targeted by attackers.

### 🖆 Risk Score

A value used to represent assessed risk based on defined factors such as likelihood, impact, and control effectiveness.

### 🖆 Security Maturity

The level of development and consistency of an organization's security processes, governance, technologies, and capabilities.

# 🗁 Common Security Acronyms

| Acronym | Full Form | Description |
|---|---|---|
| AAA | Authentication, Authorization, Accounting | Identity and access management framework |
| ACL | Access Control List | Resource permission list |
| APT | Advanced Persistent Threat | Long-term targeted cyber threat |
| API | Application Programming Interface | Interface between software components |
| ATO | Account Takeover | Unauthorized account control |
| AV | Antivirus | Malware detection and prevention |
| BCP | Business Continuity Plan | Plan for maintaining business operations |
| BEC | Business Email Compromise | Email-based business fraud |
| BIA | Business Impact Analysis | Analysis of disruption consequences |
| BYOD | Bring Your Own Device | Use of personal devices for work |
| CA | Certificate Authority | Certificate issuer |
| CASB | Cloud Access Security Broker | Cloud service security control |
| CAPTCHA | Completely Automated Public Turing Test to Tell Computers and Humans Apart | Human-verification challenge |
| CCPA | California Consumer Privacy Act | California privacy law |
| CERT | Computer Emergency Response Team | Cyber incident response organization |
| CIS | Center for Internet Security | Cybersecurity guidance organization |
| CISO | Chief Information Security Officer | Executive responsible for information security |
| CSPM | Cloud Security Posture Management | Cloud configuration security |
| CSIRT | Computer Security Incident Response Team | Incident response team |
| CSP | Cloud Service Provider | Provider of cloud services |
| CSR | Certificate Signing Request | Request for a digital certificate |
| CVD | Coordinated Vulnerability Disclosure | Coordinated vulnerability reporting |
| CVE | Common Vulnerabilities and Exposures | Vulnerability identifier system |
| CVSS | Common Vulnerability Scoring System | Vulnerability severity scoring |
| CWE | Common Weakness Enumeration | Software and hardware weakness classification |
| DAST | Dynamic Application Security Testing | Testing of running applications |
| DDoS | Distributed Denial of Service | Distributed availability attack |
| DEK | Data Encryption Key | Key used to encrypt data |
| DHCP | Dynamic Host Configuration Protocol | Network configuration protocol |
| DMZ | Demilitarized Zone | Isolated network segment |
| DNS | Domain Name System | Name resolution system |
| DNSSEC | Domain Name System Security Extensions | DNS authenticity and integrity |
| DoH | DNS over HTTPS | DNS over HTTPS transport |
| DoS | Denial of Service | Service availability attack |
| DoT | DNS over TLS | DNS over TLS transport |
| DPA | Data Processing Agreement | Personal data processing agreement |
| DPIA | Data Protection Impact Assessment | Privacy risk assessment |
| DR | Disaster Recovery | Restoration after disruption |
| DRP | Disaster Recovery Plan | Disaster recovery procedures |
| EDR | Endpoint Detection and Response | Endpoint threat detection |
| ECC | Elliptic Curve Cryptography | Public-key cryptography family |
| FDE | Full-Disk Encryption | Encryption of an entire disk |
| FIDO | Fast Identity Online | Strong authentication standards initiative |
| FIPS | Federal Information Processing Standards | US federal information technology standards |
| GDPR | General Data Protection Regulation | EU data protection regulation |
| GRC | Governance, Risk, and Compliance | Organizational control framework |
| HIDS | Host-Based Intrusion Detection System | Host activity monitoring |
| HMAC | Hash-Based Message Authentication Code | Keyed message authentication |
| HSM | Hardware Security Module | Secure cryptographic hardware |
| HTTP | Hypertext Transfer Protocol | Web communication protocol |
| HTTPS | Hypertext Transfer Protocol Secure | HTTP protected by TLS |
| IAM | Identity and Access Management | Identity and permission management |
| IDS | Intrusion Detection System | Threat detection system |
| IAST | Interactive Application Security Testing | Runtime-assisted application testing |
| IDOR | Insecure Direct Object Reference | Object authorization vulnerability |
| IoC | Indicator of Compromise | Evidence of possible compromise |
| IoA | Indicator of Attack | Evidence of attack behavior |
| IPS | Intrusion Prevention System | Threat detection and blocking |
| IPsec | Internet Protocol Security | IP-layer security protocol suite |
| IR | Incident Response | Security incident handling |
| IRP | Incident Response Plan | Incident handling procedures |
| ISMS | Information Security Management System | Information security management framework |
| ISO | International Organization for Standardization | International standards organization |
| JEA | Just Enough Administration | Restricted administrative access |
| JIT | Just-in-Time Access | Temporary access granting |
| JWT | JSON Web Token | Compact claims representation |
| KEK | Key Encryption Key | Key used to protect other keys |
| KMS | Key Management Service | Cryptographic key management |
| KRI | Key Risk Indicator | Risk monitoring metric |
| MFA | Multi-Factor Authentication | Multiple authentication factors |
| MITM | Man-in-the-Middle | Communication interception attack |
| MDM | Mobile Device Management | Mobile device administration |
| MTBF | Mean Time Between Failures | Reliability metric |
| MTD | Maximum Tolerable Downtime | Maximum acceptable disruption |
| MTTD | Mean Time to Detect | Average detection time |
| MTTR | Mean Time to Respond or Recover | Response or recovery time metric |
| MTTC | Mean Time to Contain | Average containment time |
| NAC | Network Access Control | Network access enforcement |
| NACL | Network Access Control List | Network traffic rules |
| NDR | Network Detection and Response | Network threat detection |
| NGFW | Next-Generation Firewall | Advanced firewall |
| NIDS | Network Intrusion Detection System | Network threat detection |
| NIPS | Network Intrusion Prevention System | Network threat prevention |
| NIST | National Institute of Standards and Technology | Standards and cybersecurity guidance |
| NIST CSF | NIST Cybersecurity Framework | Cybersecurity risk framework |
| OAuth | Open Authorization | Authorization framework |
| OCSP | Online Certificate Status Protocol | Certificate status checking |
| OIDC | OpenID Connect | Identity layer on OAuth 2.0 |
| OTP | One-Time Password | Temporary authentication code |
| PAM | Privileged Access Management | Elevated account protection |
| PBKDF | Password-Based Key Derivation Function | Password-based key derivation |
| PCI DSS | Payment Card Industry Data Security Standard | Payment card security standard |
| PKI | Public Key Infrastructure | Certificate and public-key trust system |
| PKCE | Proof Key for Code Exchange | OAuth authorization code protection |
| PFS | Perfect Forward Secrecy | Protection of previous session keys |
| PII | Personally Identifiable Information | Information identifying an individual |
| PoC | Proof of Concept | Demonstration of a technical finding |
| RASP | Runtime Application Self-Protection | Runtime application security |
| RAT | Remote Access Trojan | Malware enabling remote control |
| RBAC | Role-Based Access Control | Role-based permission model |
| RCA | Root Cause Analysis | Investigation of underlying causes |
| RCE | Remote Code Execution | Remote execution vulnerability |
| RDP | Remote Desktop Protocol | Remote desktop access protocol |
| RFI | Remote File Inclusion | Remote file inclusion vulnerability |
| RPO | Recovery Point Objective | Acceptable data-loss interval |
| RTO | Recovery Time Objective | Target service recovery time |
| SASE | Secure Access Service Edge | Integrated networking and security architecture |
| SAST | Static Application Security Testing | Source or binary security analysis |
| SCA | Software Composition Analysis | Dependency security analysis |
| SCM | Security Configuration Management | Secure configuration management |
| SDLC | Software Development Lifecycle | Software development process |
| SIEM | Security Information and Event Management | Security log analysis platform |
| SLA | Service Level Agreement | Service performance agreement |
| SOAR | Security Orchestration, Automation and Response | Security workflow automation |
| SOC | Security Operations Center | Security monitoring team |
| SOP | Same-Origin Policy | Browser origin security model |
| SP | Service Provider | Service relying on an identity provider |
| SRI | Subresource Integrity | External resource integrity verification |
| SSH | Secure Shell | Secure remote access protocol |
| SSO | Single Sign-On | Shared authentication experience |
| SSL | Secure Sockets Layer | Deprecated predecessor to TLS |
| SSRF | Server-Side Request Forgery | Server-side request manipulation |
| TLS | Transport Layer Security | Secure communication protocol |
| TOTP | Time-Based One-Time Password | Time-dependent authentication code |
| TPM | Trusted Platform Module | Hardware-backed security component |
| UAF | Use-After-Free | Memory safety vulnerability |
| U2F | Universal 2nd Factor | FIDO hardware authentication protocol |
| VDP | Vulnerability Disclosure Program | Vulnerability reporting process |
| VPN | Virtual Private Network | Protected network connection |
| WAF | Web Application Firewall | Web traffic security filter |
| WebAuthn | Web Authentication | Web public-key authentication standard |
| XDR | Extended Detection and Response | Cross-domain threat detection |
| XSS | Cross-Site Scripting | Browser script injection vulnerability |
| XXE | XML External Entity | XML parser vulnerability |
| ZTNA | Zero Trust Network Access | Identity-based application access |
| ZT | Zero Trust | Continuous verification security model |

# 🗁 Security Best Practices

### 🖆 Identity and Access Management

* Enforce MFA for privileged accounts and sensitive services.
* Use unique accounts rather than shared administrator credentials.
* Apply least privilege and role-based permissions.
* Remove access promptly when users leave or change responsibilities.
* Review privileged accounts and permissions regularly.
* Prefer short-lived credentials and workload identities where supported.
* Monitor authentication failures and unusual login patterns.

### 🖆 Password and Credential Security

* Use unique passwords for different services.
* Store passwords using a dedicated password manager.
* Use modern password-hashing algorithms such as Argon2id, bcrypt, or scrypt.
* Never store plaintext passwords.
* Avoid hardcoding credentials in source code.
* Rotate exposed credentials immediately.
* Use phishing-resistant authentication where practical.

### 🖆 Application Security

* Validate all untrusted input.
* Encode output according to its context.
* Use parameterized database queries.
* Enforce authorization on the server side.
* Protect session identifiers and authentication tokens.
* Configure secure HTTP headers.
* Keep frameworks and dependencies updated.
* Perform security testing throughout the development lifecycle.
* Maintain an inventory of software components.

### 🖆 Network Security

* Use firewalls to restrict unnecessary network access.
* Segment critical systems and sensitive environments.
* Encrypt network communication using modern protocols.
* Disable unused services and ports.
* Monitor network traffic for suspicious patterns.
* Protect remote access with strong authentication.
* Restrict administrative interfaces to trusted management paths.

### 🖆 Server and Endpoint Security

* Apply operating system and application security patches.
* Disable unnecessary services and accounts.
* Use secure configuration baselines.
* Enable host-based firewall policies.
* Deploy appropriate endpoint detection and protection.
* Encrypt sensitive storage.
* Monitor privileged operations and system changes.
* Maintain tested recovery procedures.

### 🖆 Data Protection

* Classify information according to sensitivity.
* Encrypt sensitive data at rest and in transit.
* Restrict access according to business requirements.
* Avoid storing unnecessary personal or confidential data.
* Protect encryption keys separately from encrypted data.
* Define retention and secure deletion procedures.
* Test backups and restoration processes.

### 🖆 Cloud and Container Security

* Enable strong identity and access controls.
* Avoid publicly exposing administrative services.
* Scan images and dependencies before deployment.
* Use trusted image registries and verify image provenance.
* Restrict container privileges and capabilities.
* Protect secrets using dedicated secret-management systems.
* Monitor cloud audit logs.
* Review cloud resource exposure and security posture regularly.

### 🖆 Security Monitoring and Incident Response

* Centralize relevant logs and security events.
* Synchronize system clocks for reliable event correlation.
* Define alert severity and escalation procedures.
* Maintain an incident response plan.
* Preserve evidence during investigations.
* Conduct incident response exercises.
* Review incidents and implement corrective actions.
* Continuously improve detection coverage.

### 🖆 Security Governance

* Maintain approved security policies and procedures.
* Assign clear security responsibilities.
* Conduct periodic risk assessments.
* Track vulnerabilities and remediation deadlines.
* Perform regular access reviews.
* Provide security awareness training.
* Evaluate suppliers and third-party services.
* Maintain compliance evidence where required.

# 🗁 Useful Security References

| Resource | Purpose | Website |
|---|---|---|
| NIST Cybersecurity Framework | Cybersecurity risk management guidance | <https://www.nist.gov/cyberframework> |
| NIST Computer Security Resource Center | Security publications and standards | <https://csrc.nist.gov/> |
| MITRE ATT&CK | Adversary tactics and techniques | <https://attack.mitre.org/> |
| MITRE CVE | Public vulnerability records | <https://www.cve.org/> |
| National Vulnerability Database | Vulnerability information and CVSS data | <https://nvd.nist.gov/> |
| MITRE CWE | Common software and hardware weaknesses | <https://cwe.mitre.org/> |
| OWASP | Application security resources | <https://owasp.org/> |
| OWASP Top 10 | Major web application security risks | <https://owasp.org/www-project-top-ten/> |
| OWASP Cheat Sheet Series | Practical application security guidance | <https://cheatsheetseries.owasp.org/> |
| Center for Internet Security | Security benchmarks and controls | <https://www.cisecurity.org/> |
| CIS Benchmarks | Secure configuration recommendations | <https://www.cisecurity.org/cis-benchmarks> |
| FIRST | Incident response and security standards | <https://www.first.org/> |
| CISA | Cybersecurity advisories and guidance | <https://www.cisa.gov/> |
| ENISA | European cybersecurity guidance | <https://www.enisa.europa.eu/> |
| ISO | International security standards | <https://www.iso.org/> |
| Cloud Security Alliance | Cloud security research and guidance | <https://cloudsecurityalliance.org/> |
| FIDO Alliance | Strong authentication standards | <https://fidoalliance.org/> |
| Let's Encrypt | Automated TLS certificates | <https://letsencrypt.org/> |
| OpenSSF | Open-source software supply-chain security | <https://openssf.org/> |
| SANS Institute | Security training and research | <https://www.sans.org/> |

# 🗁 Quick Reference

### 🖆 Security Concepts at a Glance

| Concept | Meaning |
|---|---|
| Threat | Potential source of harm |
| Vulnerability | Weakness that may be exploited |
| Exploit | Method of taking advantage of a weakness |
| Attack | Malicious or unauthorized action |
| Risk | Potential loss or harm from a threat exploiting a weakness |
| Control | Safeguard that reduces risk |
| Mitigation | Action that reduces the likelihood or impact of a threat |
| Authentication | Verifying identity |
| Authorization | Determining permitted actions |
| Encryption | Protecting data confidentiality |
| Hashing | Producing a fixed-size digest |
| Digital Signature | Verifying message authenticity and integrity |
| Certificate | Binding an identity to a public key |
| Firewall | Filtering network traffic |
| IDS | Detecting suspicious activity |
| IPS | Detecting and blocking suspicious activity |
| SIEM | Collecting and analyzing security events |
| SOAR | Automating security workflows |
| EDR | Detecting and responding to endpoint threats |
| Zero Trust | Verifying access instead of assuming trust |
| Least Privilege | Granting only necessary permissions |
| Defense in Depth | Applying multiple security layers |
| Incident Response | Managing security incidents |
| Disaster Recovery | Restoring systems after disruption |
| RTO | Target time for service restoration |
| RPO | Acceptable data-loss interval |
| CVE | Identifier for a disclosed vulnerability |
| CVSS | Technical vulnerability severity scoring |
| CWE | Classification of weakness types |
| SBOM | Inventory of software components |
| SAST | Static application security testing |
| DAST | Dynamic application security testing |

### 🖆 Security vs Privacy

| Aspect | Security | Privacy |
|---|---|---|
| Primary concern | Protecting systems and information | Protecting individuals and their personal information |
| Main objective | Prevent unauthorized access, alteration, disclosure, or disruption | Ensure appropriate collection, use, sharing, and retention of personal information |
| Typical controls | Encryption, authentication, firewalls, access control | Consent, data minimization, retention policies, privacy rights |
| Scope | Systems, applications, infrastructure, and information | Personal information and individual rights |
| Relationship | Provides safeguards for information | Defines appropriate handling and use of information |

Security and privacy overlap, but neither replaces the other. A system can be technically secure while processing personal information in an inappropriate or unlawful way.

### 🖆 Authentication vs Authorization

| Aspect | Authentication | Authorization |
|---|---|---|
| Purpose | Verifies identity | Determines permitted actions |
| Main question | Who are you? | What can you access? |
| Common mechanisms | Passwords, MFA, passkeys, certificates | RBAC, ABAC, ACLs, policy engines |
| Typical timing | Before access is granted | During access evaluation |
| Example | Signing in to an application | Accessing an administrator-only page |

### 🖆 Encryption vs Hashing vs Encoding

| Aspect | Encryption | Hashing | Encoding |
|---|---|---|---|
| Primary purpose | Confidentiality | Integrity verification and data fingerprinting | Data representation and compatibility |
| Reversible | Yes, with appropriate decryption capability | Not designed to be reversible | Yes, using the corresponding decoding process |
| Requires secret key | Yes, for secure encryption | Not necessarily; HMAC uses a secret key | No |
| Common examples | AES, ChaCha20 | SHA-256, SHA-3 | Base64, URL encoding |
| Password storage | Not recommended as a substitute for password hashing | Use a password-hashing function | Never use as password protection |

### 🖆 Common Security Incident Lifecycle

```mermaid
flowchart TD
    A["Preparation"] --> B["Detection and Analysis"]
    B --> C["Containment"]
    C --> D["Eradication"]
    D --> E["Recovery"]
    E --> F["Post-Incident Review"]
    F --> A
```

This is a simplified incident response lifecycle. Actual procedures vary by organization, incident type, and applicable response framework.

### 🖆 Vulnerability Management Lifecycle

```mermaid
flowchart TD
    A["Asset Discovery"] --> B["Vulnerability Scanning"]
    B --> C["Validation and Analysis"]
    C --> D["Risk Prioritization"]
    D --> E["Remediation or Mitigation"]
    E --> F["Verification"]
    F --> G["Reporting and Tracking"]
    G --> A
```

### 🖆 Defense in Depth Architecture

```mermaid
flowchart TB
    A["External Threats"] --> B["Perimeter Security"]
    B --> C["Network Security"]
    C --> D["Host and Endpoint Security"]
    D --> E["Application Security"]
    E --> F["Data Security"]

    G["Identity and Access Management"] -.-> B
    G -.-> C
    G -.-> D
    G -.-> E
    G -.-> F

    H["Monitoring and Incident Response"] -.-> B
    H -.-> C
    H -.-> D
    H -.-> E
    H -.-> F
```

### 🖆 Security Knowledge Checklist

* [ ] Understand the CIA triad and fundamental security principles.
* [ ] Distinguish threats, vulnerabilities, exploits, and risks.
* [ ] Understand common malware and attack techniques.
* [ ] Understand authentication, authorization, IAM, and MFA.
* [ ] Understand encryption, hashing, digital signatures, and PKI.
* [ ] Understand TLS, HTTPS, SSH, VPN, and secure DNS.
* [ ] Recognize common web application vulnerabilities.
* [ ] Understand firewall, IDS, IPS, and network segmentation.
* [ ] Understand endpoint, server, cloud, and container security.
* [ ] Understand vulnerability assessment and penetration testing.
* [ ] Understand SIEM, SOAR, EDR, and incident response.
* [ ] Understand security governance, risk, and compliance.
* [ ] Understand backup, disaster recovery, RTO, and RPO.
* [ ] Apply secure development and operational practices.
* [ ] Follow authoritative security standards and advisories.
