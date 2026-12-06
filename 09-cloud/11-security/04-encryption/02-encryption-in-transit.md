# Encryption in Transit

Encryption in transit protects data while it moves between systems, applications, services, and networks.

Whenever information travels across a network, it may be exposed to threats such as:

* Network eavesdropping.
* Man-in-the-middle attacks.
* Session hijacking.
* Credential interception.
* Data manipulation.
* Unauthorized traffic inspection.

Encryption in transit protects communication by encrypting data before transmission and decrypting it at the authorized destination.

Common technologies include:

* Transport Layer Security (TLS).
* Hypertext Transfer Protocol Secure (HTTPS).
* Secure Shell (SSH).
* Internet Protocol Security (IPsec).
* Virtual Private Networks (VPNs).
* Mutual TLS (mTLS).

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What encryption in transit means.
* Why network communication requires encryption.
* How TLS protects network connections.
* The relationship between HTTPS and TLS.
* How certificates and certificate authorities work.
* Symmetric and asymmetric cryptography in secure communication.
* TLS versions and cipher suites.
* Mutual TLS authentication.
* SSH and IPsec encryption.
* Encryption between cloud services.
* Cloud load balancer and API encryption.
* How to configure and verify encrypted connections.
* Common encryption failures and troubleshooting techniques.

# 🗁 What Is Encryption in Transit?

Encryption in transit protects information while it is being transmitted over a network.

The sender encrypts data before transmission. The receiver decrypts it after establishing an authorized secure connection.

```mermaid
flowchart LR
    A[Client Application]
    B[Encryption]
    C[Encrypted Network Traffic]
    D[Decryption]
    E[Server Application]

    A --> B
    B --> C
    C --> D
    D --> E
```

Example:

A browser connects to an online banking application using HTTPS.

The browser and server establish a TLS connection. Application data is then protected while traveling between them.

Without encryption, network traffic may expose sensitive information to unauthorized observers.

# 🗁 Why Encryption in Transit Matters

**Protect credentials**

Passwords, access tokens, session identifiers, and authentication information must not be transmitted as readable plaintext.

**Protect personal information**

Customer details, financial records, and confidential business information require protection during transmission.

**Prevent traffic manipulation**

Authenticated encryption helps detect unauthorized modifications to transmitted data.

**Protect API communication**

Applications frequently exchange sensitive information through REST APIs, GraphQL APIs, and internal service interfaces.

**Secure remote administration**

SSH and VPN technologies protect administrative access to servers and private networks.

**Support compliance**

Encryption in transit is an important control in many security frameworks and regulatory requirements.

# 🗁 Data in Transit Examples

| Communication | Example | Common Protection |
|---|---|---|
| Browser to web server | Website access | HTTPS |
| Application to API | REST API request | HTTPS |
| Application to database | PostgreSQL connection | TLS |
| Server to server | Internal service communication | TLS or mTLS |
| Administrator to server | Remote terminal | SSH |
| Office to cloud network | Private network connection | IPsec VPN |
| Microservice to microservice | Service-to-service request | TLS or mTLS |
| Cloud service to cloud service | Managed service communication | Service-supported TLS |

The appropriate protocol depends on the communication type, application requirements, and supported infrastructure.

# 🗁 Encryption in Transit Architecture

A typical secure communication architecture includes:

* Client application.
* Server or service endpoint.
* TLS protocol.
* Server certificate.
* Certificate authority.
* Session encryption keys.

```mermaid
flowchart TD
    Client[Client Application]
    DNS[DNS Resolution]
    Server[Server Endpoint]
    Certificate[Server Certificate]
    CA[Trusted Certificate Authority]
    TLS[TLS Handshake]
    Session[Secure Session]
    Data[Encrypted Application Data]

    Client --> DNS
    DNS --> Server
    Server --> Certificate
    Certificate --> CA
    Client --> TLS
    TLS --> Session
    Session --> Data
```

Certificate validation and secure session establishment are essential parts of the process.

# 🗁 Transport Layer Security (TLS)

TLS is a cryptographic protocol that protects communication between two endpoints.

It provides:

* Confidentiality.
* Integrity.
* Server authentication.
* Optional client authentication.

TLS is widely used by web applications, APIs, email systems, databases, and cloud services.

Modern deployments should use TLS 1.2 or TLS 1.3, subject to the compatibility and security requirements of the environment.

Older versions such as SSL and TLS 1.0 or 1.1 should not be used for new secure deployments.

# 🗁 How TLS Works

TLS uses asymmetric cryptography, digital certificates, and symmetric encryption.

A simplified connection process:

1. The client initiates a connection.
2. The server presents its certificate.
3. The client validates the certificate.
4. The endpoints negotiate supported cryptographic parameters.
5. The endpoints establish shared session keys.
6. Application data is exchanged using authenticated encryption.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant CA as Certificate Authority

    Client->>Server: ClientHello
    Server-->>Client: ServerHello and Certificate
    Client->>CA: Validate certificate chain
    CA-->>Client: Trusted chain verification
    Client->>Server: Key exchange messages
    Server-->>Client: Key exchange response
    Client->>Server: Finished
    Server-->>Client: Finished
    Note over Client,Server: Secure encrypted session
    Client->>Server: Encrypted application data
    Server-->>Client: Encrypted application response
```

This is a simplified representation. The exact handshake messages differ between TLS versions and authentication configurations.

# 🗁 TLS Handshake

The TLS handshake establishes the cryptographic parameters required for secure communication.

Its major responsibilities include:

* Protocol version negotiation.
* Cipher suite negotiation where applicable.
* Server authentication.
* Optional client authentication.
* Key agreement.
* Secure session establishment.

TLS 1.3 simplifies the handshake and removes several older cryptographic mechanisms.

# 🗁 TLS 1.2

TLS 1.2 is a widely deployed TLS version.

Its security depends on selecting secure cipher suites and appropriate configuration.

Important considerations:

* Use modern cipher suites.
* Prefer forward-secret key exchange.
* Disable weak algorithms.
* Use valid certificates.
* Configure secure renegotiation behavior.
* Avoid deprecated cryptographic options.

# 🗁 TLS 1.3

TLS 1.3 is a newer TLS protocol version designed to improve security and connection efficiency.

Important characteristics:

* Removes obsolete cryptographic algorithms.
* Supports modern key exchange mechanisms.
* Uses authenticated encryption.
* Reduces handshake round trips in common configurations.
* Requires forward-secret key establishment for standard TLS 1.3 handshakes.

TLS 1.3 also defines 0-RTT early data. Early data has replay considerations and should not be enabled for operations where replay could cause harmful effects.

# 🗁 TLS 1.2 vs TLS 1.3

| Feature | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Security | Secure with appropriate configuration | Modern security design |
| Handshake | More negotiation complexity | Simplified handshake |
| Cipher suites | More algorithm combinations | Restricted modern combinations |
| Forward secrecy | Depends on selected key exchange | Standard handshake uses ephemeral key exchange |
| 0-RTT | Not supported | Supported with replay considerations |
| Compatibility | Broad legacy support | Requires compatible endpoints |

Prefer TLS 1.3 where supported, while maintaining TLS 1.2 when required for compatibility.

# 🗁 Cryptography Used by TLS

TLS combines multiple cryptographic mechanisms.

**Asymmetric cryptography**

Used for authentication and key agreement.

**Symmetric cryptography**

Used to encrypt application data efficiently.

**Hash functions**

Used in cryptographic operations such as transcript hashing and authentication.

**Message authentication**

Authenticated encryption provides confidentiality and integrity protection for encrypted records.

Common algorithms and mechanisms include:

| Algorithm or Mechanism | Purpose |
|---|---|
| AES-GCM | Authenticated symmetric encryption |
| ChaCha20-Poly1305 | Authenticated symmetric encryption |
| ECDHE | Ephemeral key agreement |
| RSA | Certificate authentication in supported configurations |
| ECDSA | Digital signatures |
| SHA-256 | Cryptographic hashing |
| SHA-384 | Cryptographic hashing |

The exact algorithms available depend on the TLS version and endpoint configuration.

# 🗁 Symmetric Encryption in TLS

After establishing shared session keys, TLS uses symmetric authenticated encryption to protect application traffic.

Symmetric encryption is efficient for large amounts of network data.

Examples include:

* AES-128-GCM.
* AES-256-GCM.
* ChaCha20-Poly1305.

Each connection uses cryptographic traffic keys derived through the TLS key schedule.

# 🗁 Asymmetric Cryptography in TLS

Asymmetric cryptography supports authentication and secure key establishment.

The server typically presents a certificate containing its public key and identity information.

The client validates the certificate and participates in the key agreement process.

In modern TLS configurations, ephemeral key exchange helps provide forward secrecy.

Forward secrecy means that compromise of a server's long-term private key does not ordinarily reveal previously recorded sessions established with independent ephemeral session secrets.

# 🗁 Digital Certificates

A digital certificate binds an identity to a public key.

For HTTPS, a server certificate normally contains:

* Subject information.
* Subject Alternative Names (SANs).
* Public key.
* Issuer information.
* Validity period.
* Digital signature.
* Certificate extensions.

The client checks whether the certificate is valid for the hostname it is accessing.

# 🗁 Certificate Authority (CA)

A Certificate Authority is an entity that issues and signs digital certificates.

A trusted CA helps clients verify that a certificate was issued under an accepted trust chain.

Common certificate categories include:

* Publicly trusted certificates.
* Private enterprise certificates.
* Self-signed certificates.

Publicly trusted certificates are commonly used for internet-facing websites.

Private certificates are frequently used for internal applications, private APIs, and enterprise infrastructure.

Self-signed certificates may be appropriate in controlled testing environments, but production clients must establish an explicit and secure trust relationship.

# 🗁 Certificate Chain of Trust

A certificate chain connects an endpoint certificate to a trusted root certificate.

A typical chain contains:

* Root CA certificate.
* Intermediate CA certificate.
* Server certificate.

```mermaid
flowchart TD
    Root[Trusted Root CA]
    Intermediate[Intermediate CA]
    Server[Server Certificate]
    Client[Client Validates Certificate]

    Root --> Intermediate
    Intermediate --> Server
    Server --> Client
```

The client validates signatures, validity periods, hostname identity, and relevant certificate constraints.

# 🗁 HTTPS

HTTPS is HTTP communication protected by TLS.

It protects the communication channel between a client and an HTTPS server.

Example:

```text
http://example.com
https://example.com
```

HTTPS should be used for websites, web applications, and APIs that transmit sensitive or authenticated information.

HTTPS protects traffic in transit but does not automatically make an application secure.

Applications still require:

* Secure authentication.
* Authorization.
* Input validation.
* Secure session management.
* Protection against application vulnerabilities.
* Appropriate security headers.

# 🗁 HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Transport protection | No built-in TLS protection | TLS-protected |
| Confidentiality | No | Yes |
| Integrity protection | No TLS-based protection | Yes |
| Server authentication | Not provided by HTTP itself | Certificate-based |
| Typical port | 80 | 443 |

HTTPS is the standard choice for modern web applications.

# 🗁 Certificate Validation

A client should validate a server certificate before trusting the connection.

Important checks include:

**Hostname validation**

The requested hostname must match a valid Subject Alternative Name.

**Certificate validity**

The current date must fall within the certificate validity period.

**Certificate chain validation**

The certificate must chain to a trusted CA.

**Signature validation**

The certificate signatures must be valid.

**Revocation checking**

Certificate revocation mechanisms may be used according to the client's trust and operational policy.

**Key usage and constraints**

Certificate extensions must permit the intended use.

A connection should fail securely when required certificate validation cannot be completed.

# 🗁 Certificate Lifecycle

Certificates require ongoing management.

The lifecycle includes:

1. Generate a private key.
2. Create a certificate signing request.
3. Submit the request to a CA.
4. Receive the signed certificate.
5. Install the certificate.
6. Configure the server.
7. Monitor expiration.
8. Renew the certificate.
9. Replace or revoke compromised certificates when necessary.

```mermaid
flowchart TD
    A[Generate Private Key]
    B[Create CSR]
    C[Submit to CA]
    D[Receive Certificate]
    E[Install Certificate]
    F[Monitor Expiration]
    G[Renew or Replace]
    H[Revoke if Compromised]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
```

Automated certificate issuance and renewal reduce manual errors and expiration incidents.

# 🗁 Certificate Formats

| Format | Description |
|---|---|
| PEM | Base64-encoded certificate or key material |
| DER | Binary certificate encoding |
| CRT | Common certificate file extension |
| CER | Common certificate file extension |
| KEY | Private or public key file |
| CSR | Certificate Signing Request |
| PFX/P12 | PKCS#12 certificate and private key container |

The file extension alone does not guarantee the encoding. Inspect the file format before using it.

# 🗁 Private Key Protection

A certificate's private key must remain confidential.

Recommended practices:

* Store private keys in approved secure storage.
* Restrict file permissions.
* Use managed key services or HSMs where appropriate.
* Avoid committing private keys to source control.
* Avoid sending private keys through email or chat.
* Monitor key access.
* Replace compromised keys and certificates.
* Use separate keys for different environments when appropriate.

A certificate may be public, but its associated private key must be protected.

# 🗁 Mutual TLS (mTLS)

Mutual TLS authenticates both the client and server using certificates.

In normal server-authenticated TLS, the server presents a certificate and the client validates it.

With mTLS, the client also presents a certificate that the server validates.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant CA as Trusted CA

    Client->>Server: Initiate TLS connection
    Server-->>Client: Server certificate
    Client->>CA: Validate server certificate
    CA-->>Client: Validation result
    Server-->>Client: Request client certificate
    Client->>Server: Client certificate
    Server->>CA: Validate client certificate
    CA-->>Server: Validation result
    Note over Client,Server: Mutual authentication completed
    Client->>Server: Encrypted request
    Server-->>Client: Encrypted response
```

mTLS is commonly used for:

* Service-to-service communication.
* Internal APIs.
* Financial integrations.
* Zero Trust architectures.
* Workload identity verification.
* High-security enterprise environments.

mTLS does not replace application authorization. A valid client certificate identifies an authenticated endpoint, but the application must still determine which operations that identity is allowed to perform.

# 🗁 TLS Termination

TLS termination occurs when an endpoint decrypts incoming TLS traffic.

Common termination points include:

* Cloud load balancers.
* Reverse proxies.
* API gateways.
* Web servers.
* Application gateways.

Example architecture:

```mermaid
flowchart LR
    Client[Client]
    Internet[Internet]
    LB[HTTPS Load Balancer]
    App[Application Server]
    DB[(Database)]

    Client --> Internet
    Internet -->|HTTPS| LB
    LB -->|HTTP or HTTPS| App
    App -->|TLS| DB
```

If the load balancer forwards HTTP traffic to the backend, that internal connection is not encrypted.

Use HTTPS or another appropriate secure transport between the load balancer and backend when the network or data sensitivity requires it.

# 🗁 End-to-End Encryption

End-to-end encryption protects information so that only the intended communicating endpoints can decrypt it.

This differs from a common reverse-proxy architecture where a load balancer terminates TLS and can access plaintext.

For application-level end-to-end encryption, data may be encrypted before reaching an intermediary and decrypted only by the intended recipient.

This is useful when intermediaries should not have access to plaintext application data.

The design must account for:

* Key distribution.
* Endpoint identity.
* Key recovery.
* Metadata exposure.
* Authentication.
* Logging requirements.
* Operational troubleshooting.

# 🗁 SSH Encryption

Secure Shell (SSH) provides encrypted remote access and secure communication.

Common use cases include:

* Remote server administration.
* Secure file transfer.
* Git operations.
* Port forwarding.
* Automated infrastructure management.

Example:

```bash
ssh username@server.example.com
```

SSH uses host authentication and negotiated cryptographic algorithms to protect sessions.

Recommended practices:

* Prefer public-key authentication.
* Protect private keys with suitable permissions and passphrases.
* Verify host keys.
* Disable unnecessary authentication methods.
* Restrict administrative access.
* Keep SSH software updated.
* Monitor authentication logs.

# 🗁 Secure File Transfer

SFTP is a file transfer protocol that operates over SSH.

Example:

```bash
sftp username@server.example.com
```

Upload a file:

```bash
put report.txt
```

Download a file:

```bash
get report.txt
```

SFTP is different from FTP over TLS (FTPS). They use different protocols and connection mechanisms.

Avoid sending sensitive files through unencrypted FTP.

# 🗁 IPsec

Internet Protocol Security (IPsec) is a suite of protocols used to protect IP communication.

It is frequently used for site-to-site VPNs and secure network tunnels.

IPsec can provide:

* Confidentiality.
* Integrity.
* Peer authentication.
* Anti-replay protection.

Common IPsec components include:

* Internet Key Exchange (IKE).
* Encapsulating Security Payload (ESP).
* Authentication and encryption algorithms.
* Security Associations.

# 🗁 IPsec VPN Architecture

```mermaid
flowchart LR
    Office[Office Network]
    GatewayA[Office VPN Gateway]
    Internet[Public Internet]
    GatewayB[Cloud VPN Gateway]
    Cloud[Cloud Private Network]

    Office --> GatewayA
    GatewayA -->|Encrypted IPsec Tunnel| Internet
    Internet --> GatewayB
    GatewayB --> Cloud
```

IPsec VPNs are commonly used to connect on-premises networks to cloud virtual networks.

# 🗁 TLS vs IPsec vs SSH

| Technology | Primary Purpose | Common Use |
|---|---|---|
| TLS | Secure application transport | HTTPS, APIs, database connections |
| IPsec | Secure IP network communication | Site-to-site VPN |
| SSH | Secure remote access and tunneling | Server administration, SFTP |

These technologies solve different problems and may be used together.

# 🗁 Database Connection Encryption

Applications frequently communicate with databases over TCP connections.

Without transport encryption, database credentials and query results may be exposed to network observers.

Use TLS where supported by the database engine and deployment configuration.

PostgreSQL connection example:

```bash
psql "host=<database-host> \
port=5432 \
dbname=<database-name> \
user=<database-user> \
sslmode=verify-full \
sslrootcert=<ca-certificate-path>"
```

Important PostgreSQL SSL modes:

| Mode | Behavior |
|---|---|
| disable | No SSL |
| allow | Try non-SSL first |
| prefer | Try SSL first |
| require | Require SSL |
| verify-ca | Require SSL and validate the CA |
| verify-full | Validate the CA and server hostname |

For production environments, `verify-full` is generally preferable when the certificate and hostname configuration support it.

Inspect PostgreSQL server SSL settings:

```sql
SHOW ssl;
```

Inspect the current connection:

```sql
SELECT
    ssl,
    version,
    cipher
FROM pg_stat_ssl
WHERE pid = pg_backend_pid();
```

The client must also be configured to validate the server certificate correctly.

# 🗁 API Encryption

APIs should use HTTPS to protect requests and responses.

Important API security practices include:

* Require HTTPS.
* Use modern TLS versions.
* Validate certificates.
* Protect authentication tokens.
* Avoid sensitive information in URLs.
* Use appropriate authorization.
* Configure secure CORS policies.
* Monitor failed TLS and authentication connections.

Example:

```bash
curl --verbose \
  --cacert <ca-certificate-path> \
  https://api.example.com/v1/users
```

For an endpoint using a publicly trusted certificate, the system's normal CA trust store can be used without specifying `--cacert`.

Avoid using `curl -k` or `--insecure` in production because it disables certificate verification.

# 🗁 Encryption Between Microservices

Microservices communicate through internal networks, service discovery systems, and API gateways.

Internal network traffic should not automatically be trusted simply because it stays inside a private cloud network.

Possible protection approaches:

* TLS between services.
* Mutual TLS.
* Service mesh identity and certificate management.
* Workload identity.
* API authentication.
* Network segmentation.

```mermaid
flowchart TD
    Gateway[API Gateway]
    ServiceA[Order Service]
    ServiceB[Payment Service]
    ServiceC[Inventory Service]
    Identity[Workload Identity]
    CA[Certificate Authority]

    Gateway -->|TLS| ServiceA
    ServiceA -->|mTLS| ServiceB
    ServiceA -->|mTLS| ServiceC
    Identity --> ServiceA
    Identity --> ServiceB
    Identity --> ServiceC
    CA --> Identity
```

A service mesh can automate certificate issuance, rotation, and mutual authentication, depending on its configuration.

# 🗁 Cloud Encryption in Transit

Cloud providers offer encryption controls across managed services.

| Provider | Relevant Services and Features |
|---|---|
| AWS | Elastic Load Balancing, API Gateway, ACM, CloudFront, VPC VPN |
| Microsoft Azure | Application Gateway, Front Door, API Management, Key Vault certificates, VPN Gateway |
| Google Cloud | Cloud Load Balancing, Certificate Manager, API Gateway, Cloud VPN |

Service capabilities, supported TLS versions, and configuration options vary by product and region.

# 🗁 AWS Encryption in Transit

AWS provides several services for secure communication.

**AWS Certificate Manager (ACM)**

Manages supported public and private certificates for integrated AWS services.

**Elastic Load Balancing**

Supports TLS termination and certificate configuration.

**Amazon CloudFront**

Supports HTTPS delivery between viewers and CloudFront. Origin connections can also use HTTPS when configured.

**Amazon API Gateway**

Supports HTTPS API endpoints and custom domain certificate integration.

**AWS Site-to-Site VPN**

Uses IPsec tunnels to connect networks.

Inspect a certificate:

```bash
aws acm describe-certificate \
  --certificate-arn <certificate-arn>
```

List load balancers:

```bash
aws elbv2 describe-load-balancers
```

Inspect HTTPS listeners:

```bash
aws elbv2 describe-listeners \
  --load-balancer-arn <load-balancer-arn>
```

Inspect VPN connection details:

```bash
aws ec2 describe-vpn-connections \
  --vpn-connection-ids <vpn-connection-id>
```

# 🗁 Azure Encryption in Transit

Azure provides transport security features across its services.

**Azure Application Gateway**

Supports HTTPS listeners and TLS termination.

**Azure Front Door**

Provides HTTPS delivery and certificate integration.

**Azure API Management**

Supports secure API endpoints and custom domain configurations.

**Azure VPN Gateway**

Supports site-to-site and point-to-site VPN connectivity using supported configurations.

Inspect a storage account's minimum TLS setting:

```bash
az storage account show \
  --name <storage-account-name> \
  --resource-group <resource-group> \
  --query minimumTlsVersion
```

Inspect an Application Gateway:

```bash
az network application-gateway show \
  --name <gateway-name> \
  --resource-group <resource-group>
```

Review HTTPS listener and certificate configuration in the gateway resource.

# 🗁 Google Cloud Encryption in Transit

Google Cloud provides secure transport options across its services.

**Cloud Load Balancing**

Supports HTTPS traffic handling and TLS certificate configuration.

**Certificate Manager**

Manages certificates for supported Google Cloud services.

**API Gateway**

Provides managed API endpoints using HTTPS.

**Cloud VPN**

Provides encrypted connectivity using IPsec.

Inspect a load balancer forwarding rule:

```bash
gcloud compute forwarding-rules list
```

List target HTTPS proxies:

```bash
gcloud compute target-https-proxies list
```

List certificate resources:

```bash
gcloud certificate-manager certificates list \
  --location=<location>
```

The appropriate command and resource type depend on the load balancer architecture and certificate management model.

# 🗁 TLS Configuration Best Practices

* Support TLS 1.3 where possible.
* Retain TLS 1.2 when compatibility requires it.
* Disable obsolete SSL and TLS versions.
* Use secure cipher suites.
* Use valid certificates.
* Validate certificate hostnames.
* Monitor certificate expiration.
* Automate certificate renewal.
* Protect private keys.
* Use mTLS for suitable service-to-service communication.
* Encrypt internal traffic when required by the threat model.
* Avoid insecure fallback behavior.
* Test configuration after certificate or protocol changes.

# 🗁 HTTP Strict Transport Security (HSTS)

HTTP Strict Transport Security is a browser security mechanism that instructs supported browsers to use HTTPS for a domain.

Example response header:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

Important directives:

| Directive | Purpose |
|---|---|
| max-age | Duration of the browser's HTTPS-only policy |
| includeSubDomains | Applies the policy to subdomains |
| preload | Indicates eligibility for browser preload lists when submitted and accepted |

Enable HSTS only after HTTPS is correctly deployed across the relevant domain and subdomains.

HSTS does not encrypt network traffic itself. It helps prevent browsers from using insecure HTTP connections.

# 🗁 Certificate Automation

Certificate automation reduces manual renewal work.

Common approaches include:

* ACME-based certificate issuance.
* Managed cloud certificate services.
* Kubernetes cert-manager.
* Enterprise private certificate authorities.
* Automated certificate deployment pipelines.

Example with Certbot:

```bash
sudo certbot --nginx \
  -d example.com \
  -d www.example.com
```

Test renewal configuration:

```bash
sudo certbot renew --dry-run
```

The exact installation and renewal process depends on the operating system, web server, and certificate authority.

# 🗁 Certificate Inspection with OpenSSL

Inspect a remote HTTPS certificate:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Display certificate details:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  </dev/null 2>/dev/null \
  | openssl x509 -noout -text
```

Check certificate dates:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com \
  </dev/null 2>/dev/null \
  | openssl x509 -noout -dates
```

Verify a certificate against a CA file:

```bash
openssl verify \
  -CAfile <ca-certificate-path> \
  <server-certificate-path>
```

These commands are useful for investigating certificate chains, validity periods, and endpoint configuration.

# 🗁 Verify TLS with Curl

Inspect the connection:

```bash
curl --verbose https://example.com
```

Display negotiated TLS information:

```bash
curl --verbose \
  --output /dev/null \
  https://example.com
```

Test a specific TLS version:

```bash
curl --tlsv1.2 \
  --tls-max 1.2 \
  --verbose \
  https://example.com
```

Test TLS 1.3:

```bash
curl --tlsv1.3 \
  --verbose \
  https://example.com
```

The installed curl build and its TLS backend must support the requested protocol version.

# 🗁 Common Encryption in Transit Mistakes

**Using HTTP for sensitive traffic**

Sensitive credentials and data may be transmitted without transport encryption.

**Ignoring certificate validation**

Disabling certificate verification exposes clients to impersonation and interception risks.

**Using expired certificates**

Expired certificates cause clients to reject connections or display security errors.

**Using weak TLS configurations**

Obsolete protocols and weak cipher suites reduce connection security.

**Encrypting only external traffic**

Internal services may still transmit sensitive information without encryption.

**Incorrect TLS termination design**

A load balancer may decrypt traffic and forward plaintext to backend services without an appropriate security assessment.

**Poor private key protection**

An exposed private key can allow attackers to impersonate the server.

**Ignoring certificate renewal**

A certificate expiration can interrupt production services.

**Treating mTLS as authorization**

Successful certificate authentication does not automatically grant permission to perform every application operation.

# 🗁 Troubleshooting Encryption in Transit

| Problem | Possible Cause | Investigation |
|---|---|---|
| Certificate expired | Renewal failure | Inspect certificate validity dates |
| Hostname mismatch | Incorrect SAN configuration | Inspect certificate SAN entries |
| Unknown certificate authority | Missing CA trust | Verify certificate chain |
| TLS handshake failure | Incompatible protocols or cipher suites | Inspect client and server TLS configuration |
| Connection refused | Endpoint or network issue | Verify service and firewall rules |
| API connection fails | Invalid certificate or TLS configuration | Inspect API endpoint and client logs |
| mTLS authentication fails | Client certificate not trusted | Inspect client certificate chain and server trust configuration |
| Database TLS connection fails | Incorrect SSL mode or CA configuration | Inspect database client and server SSL settings |
| Intermittent certificate errors | Inconsistent certificates across endpoints | Inspect all load balancer or server instances |

# 🗁 Practical Lab: Configure HTTPS with Nginx

**Objective**

Configure a web server to accept HTTPS connections.

**Requirements**

* Linux server.
* Nginx.
* A domain name or test hostname.
* A valid certificate and private key.

**Example Nginx configuration**

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/ssl/certs/example.crt;
    ssl_certificate_key /etc/ssl/private/example.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Test the HTTPS endpoint:

```bash
curl --verbose https://example.com
```

**Expected Result**

The server should accept HTTPS connections with a valid certificate and supported TLS configuration.

# 🗁 Practical Lab: Verify a TLS Certificate

**Objective**

Inspect the certificate and TLS configuration of a public or test HTTPS endpoint.

**Tasks**

1. Select a test HTTPS hostname.
2. Inspect the TLS handshake using OpenSSL.
3. Identify the certificate subject and issuer.
4. Inspect the Subject Alternative Name.
5. Check the certificate validity period.
6. Verify the certificate chain.
7. Test the endpoint using curl.
8. Record the negotiated TLS version and cipher suite.

**Expected Result**

You should be able to identify the certificate, verify its hostname and validity, and confirm that the endpoint establishes an encrypted connection.

# 🗁 Practical Lab: Configure PostgreSQL TLS

**Objective**

Connect a PostgreSQL client to a database using certificate validation.

**Tasks**

1. Configure TLS on a test PostgreSQL server.
2. Obtain the appropriate CA certificate.
3. Configure the client connection.
4. Use `sslmode=verify-full`.
5. Connect using the expected hostname.
6. Inspect the connection using `pg_stat_ssl`.
7. Test an incorrect hostname.
8. Confirm that certificate validation rejects the invalid connection.

**Expected Result**

The client should establish a TLS connection only when the certificate chain and hostname validation succeed.

# 🗁 Practical Lab: Test mTLS

**Objective**

Understand certificate-based client authentication.

**Tasks**

1. Create or obtain a test CA.
2. Issue a server certificate.
3. Issue a client certificate.
4. Configure a test server to require client certificates.
5. Connect using a trusted client certificate.
6. Attempt a connection without a client certificate.
7. Attempt a connection using an untrusted certificate.
8. Document the authentication results.

**Expected Result**

The server should accept appropriately trusted client certificates and reject clients that fail the configured certificate authentication requirements.

# 🗁 Encryption in Transit Checklist

* [ ] HTTPS is enabled for web applications.
* [ ] APIs require encrypted connections.
* [ ] TLS 1.2 or TLS 1.3 is configured appropriately.
* [ ] Obsolete SSL and TLS versions are disabled.
* [ ] Certificates are valid and trusted.
* [ ] Certificate hostnames are verified.
* [ ] Private keys are protected.
* [ ] Certificate renewal is automated where appropriate.
* [ ] Internal service communication is protected according to risk.
* [ ] Database connections use TLS where supported.
* [ ] VPN connections use appropriate encryption.
* [ ] SSH access follows secure configuration practices.
* [ ] mTLS is used where mutual workload authentication is required.
* [ ] TLS termination and backend encryption are documented.
* [ ] TLS failures and certificate expiration are monitored.

# 🗁 Best Practices

* Use HTTPS for all externally accessible applications.
* Prefer TLS 1.3 where supported.
* Maintain TLS 1.2 compatibility when necessary.
* Disable obsolete protocols and weak cryptographic algorithms.
* Validate certificate chains and hostnames.
* Protect private keys using appropriate secure storage.
* Automate certificate issuance and renewal.
* Use mTLS for sensitive service-to-service communication where appropriate.
* Encrypt database connections.
* Secure internal network traffic based on the threat model.
* Use IPsec VPNs for appropriate network connectivity requirements.
* Verify TLS configuration regularly.
* Monitor certificate expiration and handshake failures.
* Avoid disabling certificate verification.
* Combine transport encryption with strong authentication and authorization.

# 🗁 Knowledge Check

**What is encryption in transit?**

Protecting information while it moves between systems by encrypting network communication.

**What is TLS?**

A cryptographic protocol that provides confidentiality, integrity, and authentication for network connections.

**What is HTTPS?**

HTTP communication protected by TLS.

**What is a digital certificate?**

A digitally signed document that binds an identity to a public key.

**What is a Certificate Authority?**

An entity that issues and signs certificates trusted by clients under an established trust model.

**What is a TLS handshake?**

The process through which endpoints negotiate connection parameters, authenticate identities, and establish session keys.

**What is forward secrecy?**

A security property that helps prevent compromise of a long-term private key from exposing previously established session keys.

**What is mutual TLS?**

A TLS configuration in which both the server and client authenticate using certificates.

**What is TLS termination?**

The point where a TLS connection is decrypted, commonly at a load balancer, reverse proxy, or application server.

**What is the difference between TLS and IPsec?**

TLS commonly protects application-layer communication, while IPsec protects IP traffic and is frequently used for VPN tunnels.

**Does HTTPS guarantee application security?**

No. HTTPS protects communication in transit but does not eliminate application vulnerabilities or replace authentication and authorization.

# 🗁 Summary

Encryption in transit protects data while it moves between clients, servers, APIs, databases, cloud services, and private networks.

Its major components include:

* TLS and HTTPS.
* Symmetric and asymmetric cryptography.
* Digital certificates and certificate authorities.
* TLS handshakes and session keys.
* Mutual TLS.
* SSH and IPsec.
* Database and API encryption.
* Cloud load balancer and service encryption.
* Certificate lifecycle management.
* TLS verification and troubleshooting.

A secure communication architecture must protect both external and relevant internal connections, validate endpoint identities, safeguard private keys, and maintain secure protocol configurations.

The central principle is to ensure that sensitive information remains confidential and protected against unauthorized modification while traveling between systems.
