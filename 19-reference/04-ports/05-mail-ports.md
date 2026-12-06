# Mail Ports

Mail ports are network communication endpoints used by email systems to send, receive, retrieve, and synchronize electronic messages.

Email infrastructure typically involves several protocols:

* **SMTP (Simple Mail Transfer Protocol):** Sends email between clients and mail servers and transfers messages between mail servers.
* **POP3 (Post Office Protocol version 3):** Downloads messages from a mailbox to an email client.
* **IMAP (Internet Message Access Protocol):** Accesses and synchronizes messages stored on a mail server.
* **SMTPS:** Commonly refers to SMTP protected by TLS, either through implicit TLS or SMTP submission with STARTTLS.
* **IMAPS:** IMAP protected by implicit TLS.
* **POP3S:** POP3 protected by implicit TLS.

Understanding mail ports is essential for:

* Configuring email clients such as Outlook, Thunderbird, and mobile mail applications.
* Setting up SMTP servers and email gateways.
* Troubleshooting email delivery problems.
* Configuring firewalls and network security policies.
* Deploying mail services.
* Securing email communication with TLS.
* Diagnosing DNS and mail-routing problems.

# 🗁 Common Mail Ports

| Service / Protocol | Default Port | Transport | Description |
|---|---:|---|---|
| SMTP | 25 | TCP | Server-to-server email transfer |
| SMTP Submission | 587 | TCP | Authenticated email submission with STARTTLS |
| SMTPS | 465 | TCP | Email submission with implicit TLS |
| POP3 | 110 | TCP | Mail retrieval |
| POP3S | 995 | TCP | POP3 with implicit TLS |
| IMAP | 143 | TCP | Mailbox access and synchronization |
| IMAPS | 993 | TCP | IMAP with implicit TLS |
| ManageSieve | 4190 | TCP | Remote management of server-side mail filtering rules |
| LMTP | 24 | TCP | Local Mail Transfer Protocol |
| NNTP | 119 | TCP | Network News Transfer Protocol, not email |
| NNTPS | 563 | TCP | NNTP over TLS |
| DNS | 53 | TCP / UDP | Mail-related DNS lookups, including MX records |
| MTA-STS Policy | 443 | TCP | HTTPS retrieval of SMTP TLS policy |
| DANE / DNSSEC | 53 | TCP / UDP | DNS-based authentication of named mail-service TLS endpoints |

The table includes supporting services used by email infrastructure. DNS, HTTPS, and NNTP are not themselves SMTP, POP3, or IMAP protocols.

# 🗁 SMTP — Port 25

SMTP (Simple Mail Transfer Protocol) is the primary protocol used to transfer email between mail servers.

**Default port:** `25`

**Protocol:** TCP

SMTP port `25` is primarily used for server-to-server mail transfer.

When one mail server needs to deliver a message to another mail server, it generally connects to the recipient domain's MX host using TCP port `25`.

**Example SMTP connection test:**

```bash
nc -zv mail.example.com 25
```

**Connect to an SMTP server:**

```bash
telnet mail.example.com 25
```

A server may return a greeting similar to:

```text
220 mail.example.com ESMTP
```

**Example SMTP conversation:**

```text
EHLO client.example.com
MAIL FROM:<sender@example.com>
RCPT TO:<recipient@example.com>
DATA
Subject: Test Message

Hello, this is a test email.
.
QUIT
```

The exact server response and accepted commands depend on the SMTP implementation and its configuration.

SMTP port `25` is generally not intended for ordinary authenticated email-client submission. Many internet service providers and cloud networks restrict outbound TCP port `25` to reduce spam.

# 🗁 SMTP Submission — Port 587

Port `587` is the standard message submission port for email clients and applications.

It is commonly used by:

* Desktop email clients.
* Mobile email applications.
* Web applications sending email through an SMTP provider.
* Automated notification systems.
* Business applications.

**Default port:** `587`

**Protocol:** TCP

**Security:** Typically SMTP with STARTTLS.

STARTTLS upgrades an existing SMTP connection to an encrypted TLS connection.

**Example configuration:**

| Setting | Value |
|---|---|
| SMTP Server | `smtp.example.com` |
| Port | `587` |
| Encryption | STARTTLS |
| Authentication | Required in most submission configurations |
| Username | Email account or configured SMTP username |
| Password | Account password or application-specific credential |

**Test connectivity:**

```bash
nc -zv smtp.example.com 587
```

**Inspect the STARTTLS configuration:**

```bash
openssl s_client \
  -starttls smtp \
  -connect smtp.example.com:587 \
  -crlf
```

**Example application configuration:**

```text
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=sender@example.com
SMTP_PASSWORD=application-password
```

In many application libraries, `SMTP_SECURE=false` means the connection starts without implicit TLS and is upgraded using STARTTLS. TLS should still be required before transmitting credentials or message content.

# 🗁 SMTPS — Port 465

Port `465` is commonly used for SMTP submission with implicit TLS.

Unlike STARTTLS on port `587`, implicit TLS establishes encryption immediately when the connection begins.

**Default port:** `465`

**Protocol:** TCP

**Security:** Implicit TLS.

**Example configuration:**

| Setting | Value |
|---|---|
| SMTP Server | `smtp.example.com` |
| Port | `465` |
| Encryption | SSL/TLS |
| Authentication | Required in most submission configurations |
| Username | Email account or configured SMTP username |
| Password | Account password or application-specific credential |

**Test connectivity:**

```bash
nc -zv smtp.example.com 465
```

**Inspect the TLS certificate:**

```bash
openssl s_client \
  -connect smtp.example.com:465 \
  -servername smtp.example.com
```

**Example application configuration:**

```text
SMTP_HOST=smtp.example.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=sender@example.com
SMTP_PASSWORD=application-password
```

Port `465` is registered for message submission with implicit TLS. It is not simply an alternative name for every historical form of SMTP over SSL.

# 🗁 POP3 — Port 110

POP3 (Post Office Protocol version 3) allows email clients to retrieve messages from a mail server.

It is generally designed around downloading messages to a client.

**Default port:** `110`

**Protocol:** TCP

POP3 clients can retrieve messages and, depending on server and client settings, delete messages from the server after downloading them.

**Example configuration:**

| Setting | Value |
|---|---|
| Incoming Server | `pop.example.com` |
| Port | `110` |
| Encryption | STARTTLS, if supported and required |
| Authentication | Username and password |

**Test connectivity:**

```bash
nc -zv pop.example.com 110
```

**Connect to a POP3 server:**

```bash
telnet pop.example.com 110
```

**Example POP3 commands:**

```text
USER username
PASS password
STAT
LIST
RETR 1
QUIT
```

These commands illustrate the POP3 protocol. Credentials and message data sent through an unencrypted connection can be exposed to network observers.

Use POP3S or an appropriately configured STARTTLS connection for secure mail retrieval.

# 🗁 POP3S — Port 995

POP3S provides POP3 communication over implicit TLS.

**Default port:** `995`

**Protocol:** TCP

Encryption is established immediately when the client connects.

**Example configuration:**

| Setting | Value |
|---|---|
| Incoming Server | `pop.example.com` |
| Port | `995` |
| Encryption | SSL/TLS |
| Authentication | Username and password |

**Test connectivity:**

```bash
nc -zv pop.example.com 995
```

**Inspect the TLS certificate:**

```bash
openssl s_client \
  -connect pop.example.com:995 \
  -servername pop.example.com
```

POP3S protects the connection between the email client and the mail server. It does not by itself guarantee that messages remain synchronized across multiple devices.

# 🗁 IMAP — Port 143

IMAP (Internet Message Access Protocol) allows email clients to access and manage messages stored on a mail server.

Unlike traditional POP3 workflows, IMAP is designed to keep messages on the server and synchronize mailbox state across clients.

Common IMAP features include:

* Accessing multiple folders.
* Synchronizing message status.
* Managing read and unread states.
* Searching server-side mailboxes.
* Accessing messages from multiple devices.
* Managing message flags and folders.

**Default port:** `143`

**Protocol:** TCP

**Example configuration:**

| Setting | Value |
|---|---|
| Incoming Server | `imap.example.com` |
| Port | `143` |
| Encryption | STARTTLS, if supported and required |
| Authentication | Username and password |

**Test connectivity:**

```bash
nc -zv imap.example.com 143
```

**Inspect STARTTLS support:**

```bash
openssl s_client \
  -starttls imap \
  -connect imap.example.com:143 \
  -crlf
```

**Example IMAP commands:**

```text
a001 LOGIN username password
a002 LIST "" "*"
a003 SELECT INBOX
a004 FETCH 1 BODY[]
a005 LOGOUT
```

IMAP uses tagged commands and server responses. Actual command syntax and authentication behavior depend on the negotiated capabilities.

Use IMAPS or STARTTLS to protect credentials and mailbox traffic.

# 🗁 IMAPS — Port 993

IMAPS provides IMAP over implicit TLS.

**Default port:** `993`

**Protocol:** TCP

TLS encryption is established immediately when the client connects.

**Example configuration:**

| Setting | Value |
|---|---|
| Incoming Server | `imap.example.com` |
| Port | `993` |
| Encryption | SSL/TLS |
| Authentication | Username and password |

**Test connectivity:**

```bash
nc -zv imap.example.com 993
```

**Inspect the TLS certificate:**

```bash
openssl s_client \
  -connect imap.example.com:993 \
  -servername imap.example.com
```

IMAPS is widely used by modern email clients for secure mailbox synchronization.

# 🗁 ManageSieve — Port 4190

ManageSieve is a protocol used to remotely manage server-side email filtering rules written in the Sieve language.

Sieve rules can perform tasks such as:

* Moving messages into folders.
* Filtering messages based on sender or subject.
* Rejecting or discarding selected messages.
* Redirecting messages.
* Applying mailbox organization rules.

**Default port:** `4190`

**Protocol:** TCP

**Test connectivity:**

```bash
nc -zv mail.example.com 4190
```

ManageSieve is commonly supported by mail-server platforms that provide Sieve filtering.

The protocol can use TLS according to the server's configuration and supported security mechanisms.

# 🗁 LMTP — Port 24

LMTP (Local Mail Transfer Protocol) is designed for transferring messages to local mail delivery systems.

It is related to SMTP but has different delivery-response behavior, making it useful for mail delivery architectures.

**Default port:** `24`

**Protocol:** TCP

LMTP is commonly used between:

* Mail transfer agents.
* Local delivery agents.
* Mailbox storage systems.
* IMAP server delivery components.

**Test connectivity:**

```bash
nc -zv mail-storage.example.com 24
```

LMTP is generally an internal mail infrastructure protocol rather than an ordinary end-user email-client protocol.

# 🗁 DNS and Mail Routing — Port 53

DNS (Domain Name System) plays a central role in email delivery.

Mail servers use DNS to discover the destination mail servers responsible for a recipient's domain.

**Default port:** `53`

**Protocols:** UDP and TCP

Important mail-related DNS records include:

| DNS Record | Purpose |
|---|---|
| MX | Identifies mail servers responsible for a domain |
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| PTR | Provides reverse DNS information |
| TXT | Stores SPF, domain verification, and other text policies |
| SPF | Published as a TXT record to authorize sending hosts |
| DKIM | Public-key information is published in DNS TXT records |
| DMARC | Published as a TXT record to define domain authentication policy |
| TLSA | Publishes DANE certificate association information |

SPF, DKIM, and DMARC are email authentication mechanisms implemented using DNS records; they are not separate DNS record types.

**Look up MX records:**

```bash
dig example.com MX
```

**Look up SPF records:**

```bash
dig example.com TXT
```

**Look up DMARC records:**

```bash
dig _dmarc.example.com TXT
```

**Look up a DKIM selector:**

```bash
dig selector1._domainkey.example.com TXT
```

Replace `selector1` with the selector configured by the email provider.

**Look up reverse DNS:**

```bash
dig -x 192.0.2.10
```

**Query using nslookup:**

```bash
nslookup -type=mx example.com
```

DNS resolution is essential for reliable email delivery. Incorrect MX records, missing DNS records, or inconsistent reverse DNS can cause delivery problems.

# 🗁 Email Authentication and Security

Email authentication helps receiving mail systems evaluate whether messages are authorized and whether their content has been altered.

Three widely used mechanisms are SPF, DKIM, and DMARC.

| Mechanism | Full Name | Purpose |
|---|---|---|
| SPF | Sender Policy Framework | Defines authorized sending hosts |
| DKIM | DomainKeys Identified Mail | Uses cryptographic signatures to verify message integrity and domain association |
| DMARC | Domain-based Message Authentication, Reporting, and Conformance | Defines policy and reporting for SPF and DKIM alignment |

**SPF example:**

```text
example.com. TXT "v=spf1 ip4:192.0.2.10 include:mailprovider.example -all"
```

**DMARC example:**

```text
_dmarc.example.com. TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com"
```

**DKIM example:**

```text
selector1._domainkey.example.com. TXT "v=DKIM1; k=rsa; p=PUBLIC_KEY"
```

These are illustrative records. Replace the example IP addresses, selectors, domains, and public keys with values supplied by the actual mail infrastructure provider.

# 🗁 SMTP TLS and STARTTLS

TLS protects mail communication by encrypting the connection between participating systems.

Two common TLS connection methods are:

**Implicit TLS:**

* TLS negotiation begins immediately when the connection is established.
* Commonly used by SMTP submission on port `465`.
* Commonly used by IMAP on port `993`.
* Commonly used by POP3 on port `995`.

**STARTTLS:**

* The client first establishes a protocol connection.
* The client and server negotiate a TLS upgrade.
* Commonly used by SMTP submission on port `587`.
* Commonly supported by IMAP on port `143`.
* Commonly supported by POP3 on port `110`.

| Service | STARTTLS Port | Implicit TLS Port |
|---|---:|---:|
| SMTP Submission | 587 | 465 |
| IMAP | 143 | 993 |
| POP3 | 110 | 995 |

**Inspect SMTP STARTTLS:**

```bash
openssl s_client \
  -starttls smtp \
  -connect smtp.example.com:587 \
  -servername smtp.example.com
```

**Inspect IMAP STARTTLS:**

```bash
openssl s_client \
  -starttls imap \
  -connect imap.example.com:143 \
  -servername imap.example.com
```

**Inspect POP3 STARTTLS:**

```bash
openssl s_client \
  -starttls pop3 \
  -connect pop.example.com:110 \
  -servername pop.example.com
```

**Inspect implicit TLS on SMTP submission:**

```bash
openssl s_client \
  -connect smtp.example.com:465 \
  -servername smtp.example.com
```

For production systems, require appropriate TLS protection and validate server certificates. Do not silently downgrade to plaintext communication when secure transport is required.

# 🗁 MTA-STS — HTTPS Port 443

MTA-STS (Mail Transfer Agent Strict Transport Security) allows a domain to publish a policy requiring supporting sending mail servers to use secure SMTP connections with trusted certificates.

The policy is published through HTTPS.

**HTTPS port:** `443`

**Policy hostname:**

```text
mta-sts.example.com
```

**Policy URL:**

```text
https://mta-sts.example.com/.well-known/mta-sts.txt
```

**Example policy:**

```text
version: STSv1
mode: enforce
mx: mail.example.com
max_age: 86400
```

The domain also publishes a DNS TXT record:

```text
_mta-sts.example.com. TXT "v=STSv1; id=20261206"
```

The policy helps supporting senders enforce TLS for SMTP delivery to the domain.

MTA-STS does not replace SMTP TLS certificates or ordinary mail-routing configuration.

# 🗁 DANE for SMTP — DNS Port 53

DANE (DNS-based Authentication of Named Entities) can use DNSSEC-protected TLSA records to authenticate TLS certificates or public keys used by SMTP servers.

DANE for SMTP commonly uses:

* SMTP server communication on TCP port `25`.
* DNS lookups over UDP or TCP port `53`.
* DNSSEC validation.
* TLSA records associated with the mail server hostname.

**Example TLSA lookup:**

```bash
dig _25._tcp.mail.example.com TLSA
```

DANE can help protect SMTP delivery against certain downgrade and certificate-validation attacks when correctly deployed.

It requires DNSSEC-secured DNS data and compatible sending and receiving mail systems.

# 🗁 Testing Mail Ports on Linux

Linux provides several utilities for inspecting mail services and testing connectivity.

**Check listening TCP ports:**

```bash
sudo ss -lntp
```

**Check listening UDP ports:**

```bash
sudo ss -lnup
```

**Find common mail ports:**

```bash
sudo ss -lntp | grep -E ':(25|465|587|110|143|993|995|4190)\b'
```

**Test SMTP port 25:**

```bash
nc -zv mail.example.com 25
```

**Test SMTP submission:**

```bash
nc -zv mail.example.com 587
```

**Test SMTPS:**

```bash
nc -zv mail.example.com 465
```

**Test IMAPS:**

```bash
nc -zv mail.example.com 993
```

**Test POP3S:**

```bash
nc -zv mail.example.com 995
```

**Test multiple TCP ports:**

```bash
for port in 25 465 587 110 143 993 995 4190; do
    nc -zvw3 mail.example.com "$port"
done
```

**Inspect SMTP banner:**

```bash
nc mail.example.com 25
```

A successful TCP connection confirms that a service accepted the connection. It does not prove that email authentication, message delivery, or TLS configuration is working correctly.

# 🗁 Testing Mail Ports on Windows

PowerShell provides built-in network testing commands.

**Test SMTP:**

```powershell
Test-NetConnection -ComputerName mail.example.com -Port 25
```

**Test SMTP submission:**

```powershell
Test-NetConnection -ComputerName mail.example.com -Port 587
```

**Test SMTPS:**

```powershell
Test-NetConnection -ComputerName mail.example.com -Port 465
```

**Test IMAPS:**

```powershell
Test-NetConnection -ComputerName mail.example.com -Port 993
```

**Test POP3S:**

```powershell
Test-NetConnection -ComputerName mail.example.com -Port 995
```

**Test multiple mail ports:**

```powershell
$ports = 25, 465, 587, 110, 143, 993, 995, 4190

foreach ($port in $ports) {
    Test-NetConnection `
        -ComputerName mail.example.com `
        -Port $port `
        -InformationLevel Quiet |
        ForEach-Object {
            [PSCustomObject]@{
                Port      = $port
                Reachable = $_
            }
        }
}
```

# 🗁 Firewall Configuration for Mail Services

Firewall policies should permit only the mail protocols required by the organization's infrastructure.

**UFW — Allow SMTP server-to-server delivery:**

```bash
sudo ufw allow 25/tcp
```

**Allow SMTP submission:**

```bash
sudo ufw allow 587/tcp
```

**Allow SMTPS:**

```bash
sudo ufw allow 465/tcp
```

**Allow IMAPS:**

```bash
sudo ufw allow 993/tcp
```

**Allow POP3S:**

```bash
sudo ufw allow 995/tcp
```

**Allow ManageSieve:**

```bash
sudo ufw allow 4190/tcp
```

**Allow DNS:**

```bash
sudo ufw allow 53
```

**Allow HTTPS for MTA-STS policy hosting:**

```bash
sudo ufw allow 443/tcp
```

**Allow SMTP only from a trusted mail relay:**

```bash
sudo ufw allow from 192.168.1.50 to any port 25 proto tcp
```

**Check firewall rules:**

```bash
sudo ufw status numbered
```

**Remove a firewall rule:**

```bash
sudo ufw delete <rule-number>
```

The correct firewall direction depends on the role of the system:

* A mail server receiving internet email generally needs inbound TCP `25`.
* A mail client sending through a submission service needs outbound TCP `587` or `465`.
* A mail server retrieving messages from another server may need outbound TCP `25`.
* A user accessing a mailbox generally needs TCP `993` for IMAPS or TCP `995` for POP3S.
* A DNS resolver needs appropriate DNS access over UDP and TCP `53`.

# 🗁 Windows Firewall Configuration

Windows Defender Firewall can control inbound and outbound mail-service traffic.

**Allow SMTP inbound:**

```powershell
New-NetFirewallRule `
  -DisplayName "Allow SMTP" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 25 `
  -Action Allow
```

**Allow SMTP submission:**

```powershell
New-NetFirewallRule `
  -DisplayName "Allow SMTP Submission" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 587 `
  -Action Allow
```

**Allow IMAPS:**

```powershell
New-NetFirewallRule `
  -DisplayName "Allow IMAPS" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 993 `
  -Action Allow
```

**Allow POP3S:**

```powershell
New-NetFirewallRule `
  -DisplayName "Allow POP3S" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 995 `
  -Action Allow
```

**Restrict SMTP access to a trusted host:**

```powershell
New-NetFirewallRule `
  -DisplayName "Allow SMTP from Trusted Relay" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 25 `
  -RemoteAddress 192.168.1.50 `
  -Action Allow
```

**List mail-related firewall rules:**

```powershell
Get-NetFirewallRule |
    Where-Object { $_.DisplayName -match "SMTP|IMAP|POP3" }
```

**Remove a firewall rule:**

```powershell
Remove-NetFirewallRule -DisplayName "Allow SMTP"
```

For a client machine, outbound connections are usually permitted by default, but organizational firewall policies may restrict them.

# 🗁 Mail Ports in Docker

Mail-server software can run inside Docker containers.

A typical mail deployment may expose multiple services:

| Service | Container Port | Typical Purpose |
|---|---:|---|
| SMTP | 25 | Server-to-server delivery |
| SMTP Submission | 587 | Authenticated client submission |
| SMTPS | 465 | Submission with implicit TLS |
| IMAP | 143 | Mailbox access |
| IMAPS | 993 | Secure mailbox access |
| POP3 | 110 | Mail retrieval |
| POP3S | 995 | Secure mail retrieval |
| ManageSieve | 4190 | Mail-filter management |

**Example Docker port publishing:**

```bash
docker run -d \
  --name mail-server \
  -p 25:25 \
  -p 587:587 \
  -p 465:465 \
  -p 993:993 \
  mailserver-image:latest
```

This example assumes that the selected image is configured to provide the corresponding services.

**Inspect published ports:**

```bash
docker ps
```

**Inspect a specific container:**

```bash
docker port mail-server
```

Publishing a port does not automatically configure SMTP, IMAP, TLS certificates, authentication, or DNS records.

# 🗁 Mail Ports in Docker Compose

Docker Compose can publish the required mail-service ports.

**Example configuration:**

```yaml
services:
  mailserver:
    image: mailserver-image:latest
    container_name: mailserver
    restart: unless-stopped
    ports:
      - "25:25"
      - "465:465"
      - "587:587"
      - "993:993"
    volumes:
      - mail_data:/var/mail
      - mail_config:/etc/mail

volumes:
  mail_data:
  mail_config:
```

This is a structural example. The image must provide the configured mail services, storage paths, authentication mechanisms, and TLS configuration.

For production deployments:

* Use maintained and trusted mail-server images.
* Store passwords and private keys securely.
* Configure persistent storage.
* Configure TLS certificates.
* Set up SPF, DKIM, and DMARC.
* Configure correct hostname and reverse DNS.
* Monitor mail queues and delivery failures.
* Restrict administrative interfaces.

# 🗁 Email Delivery Workflow

An email normally passes through multiple services before reaching the recipient's mailbox.

**Simplified email delivery:**

```mermaid
flowchart TD
    A["Email Client"] -->|"SMTP Submission: 587 or 465"| B["Outgoing Mail Server"]
    B -->|"DNS MX Lookup"| C["DNS Server"]
    C -->|"Destination Mail Server"| D["Receiving Mail Server"]
    D --> E["Mailbox Storage"]
    E -->|"IMAPS: 993 or POP3S: 995"| F["Recipient Email Client"]
```

The actual delivery process can involve multiple relays, spam filters, authentication checks, message queues, and security gateways.

# 🗁 SMTP Mail Delivery Troubleshooting

SMTP delivery failures can occur at the DNS, network, transport, authentication, or application layer.

| Symptom | Possible Cause | Investigation |
|---|---|---|
| Connection refused | SMTP service is not listening | Check SMTP service status and port |
| Connection timed out | Firewall or routing issue | Check network connectivity and firewall rules |
| Relay access denied | Relay authorization policy | Verify authenticated submission and relay permissions |
| Authentication failed | Invalid username, password, or authentication method | Check SMTP credentials and authentication configuration |
| TLS handshake failure | Certificate or TLS configuration problem | Inspect certificates and TLS negotiation |
| Mail rejected | SPF, DKIM, DMARC, reputation, or content policy | Inspect rejection response and authentication results |
| Mail queued but not delivered | Remote server unavailable or delivery deferred | Inspect mail queue and server logs |
| Reverse DNS failure | Missing or incorrect PTR record | Check the sending IP's reverse DNS |
| Sender rejected | Sender domain or address policy failure | Check sender configuration and domain reputation |
| Recipient rejected | Invalid recipient or destination policy | Verify recipient address and receiving server response |

**Inspect Postfix service status:**

```bash
sudo systemctl status postfix
```

**Inspect Postfix mail queue:**

```bash
mailq
```

**Inspect Postfix logs:**

```bash
sudo journalctl -u postfix -n 100 --no-pager
```

On some distributions, mail logs are written to:

```text
/var/log/mail.log
```

or:

```text
/var/log/maillog
```

**Follow mail logs:**

```bash
sudo tail -f /var/log/mail.log
```

Log locations vary according to the distribution and logging configuration.

# 🗁 IMAP and POP3 Troubleshooting

Mailbox retrieval problems commonly originate from incorrect server settings, authentication failures, TLS errors, or mailbox permissions.

| Symptom | Possible Cause | Investigation |
|---|---|---|
| Cannot connect to server | Incorrect hostname or blocked port | Test DNS and TCP connectivity |
| Login rejected | Incorrect credentials or authentication policy | Verify username and authentication method |
| TLS certificate error | Expired, mismatched, or untrusted certificate | Inspect the server certificate |
| Missing messages | Incorrect folder selection or synchronization settings | Check mailbox folders and client configuration |
| Messages not synchronized | IMAP connection or synchronization issue | Inspect client and server logs |
| POP3 downloads repeatedly | Client leaves messages on server or local state is inconsistent | Review POP3 client settings |
| Connection closes unexpectedly | Server resource limits or network instability | Check server logs and connection limits |

**Inspect IMAPS certificate:**

```bash
openssl s_client \
  -connect imap.example.com:993 \
  -servername imap.example.com
```

**Inspect POP3S certificate:**

```bash
openssl s_client \
  -connect pop.example.com:995 \
  -servername pop.example.com
```

# 🗁 Mail Server Security Best Practices

Email infrastructure is a frequent target for credential theft, phishing, spam, spoofing, and unauthorized access.

1. **Use TLS:** Require encrypted connections for client submission and mailbox retrieval.
2. **Prefer authenticated submission:** Use port `587` or `465` for email clients instead of exposing client submission through port `25`.
3. **Configure SPF:** Publish an accurate sender authorization policy.
4. **Enable DKIM:** Sign outgoing messages with a managed private key.
5. **Configure DMARC:** Establish domain authentication and reporting policies.
6. **Validate TLS certificates:** Use valid certificates that match the mail server hostname.
7. **Disable insecure authentication:** Avoid transmitting credentials over unencrypted connections.
8. **Restrict SMTP relaying:** Prevent unauthorized users from sending email through the server.
9. **Apply rate limits:** Limit abusive authentication attempts and suspicious message submission.
10. **Use spam and malware filtering:** Inspect incoming and outgoing messages.
11. **Monitor mail queues:** Detect deferred messages, delivery failures, and suspicious activity.
12. **Protect administrative access:** Restrict mail-server management interfaces to authorized networks.
13. **Secure DNS configuration:** Maintain correct MX, SPF, DKIM, DMARC, and reverse DNS records.
14. **Patch mail software:** Keep MTAs, IMAP servers, POP3 services, and supporting libraries updated.
15. **Back up mail data:** Maintain tested backups of mailboxes, configuration, and encryption-related material.
16. **Protect credentials:** Use application passwords or provider-supported authentication mechanisms where appropriate.
17. **Prevent open relays:** Verify that external unauthenticated users cannot use the server to relay arbitrary email.
18. **Use multi-factor authentication:** Protect user and administrator accounts wherever supported.

# 🗁 Quick Reference

| Service | Port | Protocol | Security |
|---|---:|---|---|
| SMTP | 25 | TCP | STARTTLS when supported and required |
| SMTP Submission | 587 | TCP | STARTTLS |
| SMTPS | 465 | TCP | Implicit TLS |
| POP3 | 110 | TCP | STARTTLS when supported and required |
| POP3S | 995 | TCP | Implicit TLS |
| IMAP | 143 | TCP | STARTTLS when supported and required |
| IMAPS | 993 | TCP | Implicit TLS |
| ManageSieve | 4190 | TCP | TLS according to configuration |
| LMTP | 24 | TCP | Deployment-dependent |
| DNS | 53 | TCP / UDP | DNSSEC where configured |
| MTA-STS Policy | 443 | TCP | HTTPS |
| DANE | 53 | TCP / UDP | DNSSEC-protected TLSA records |

# 🗁 Important Notes

* SMTP port `25` is primarily used for server-to-server mail transfer.
* SMTP submission port `587` commonly uses STARTTLS.
* SMTP port `465` uses implicit TLS for message submission.
* POP3 port `110` and IMAP port `143` support STARTTLS when configured.
* POP3S port `995` and IMAPS port `993` use implicit TLS.
* POP3 is generally download-oriented, while IMAP is designed for server-side mailbox synchronization.
* SMTP, POP3, and IMAP require separate service configurations even when hosted on the same mail server.
* DNS MX records determine the destination mail servers for a domain.
* SPF, DKIM, and DMARC are essential email authentication mechanisms, but they do not replace TLS.
* A successful port test does not guarantee successful message delivery.
* Some cloud providers and ISPs restrict outbound TCP port `25`.
* Always verify the actual mail-server configuration and provider documentation before creating firewall rules.
