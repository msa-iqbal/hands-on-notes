# Docker Image Pull Failure

A Docker image pull failure occurs when Docker cannot download an image from a container registry.

Docker retrieves images from registries such as Docker Hub, GitHub Container Registry (GHCR), Amazon Elastic Container Registry (ECR), and private registry servers.

The `docker pull` command downloads the requested image and its required layers to the local Docker image store.

Common symptoms include:

* `docker pull` returns an error.
* Docker cannot find the requested image or tag.
* Registry authentication fails.
* Docker reports access denied.
* Image downloads stop or time out.
* DNS resolution fails.
* TLS certificate verification fails.
* Docker reports rate-limit errors.
* A registry returns an unavailable or unexpected response.
* The image does not support the requested platform.

Image pull failures can originate from incorrect image references, registry permissions, network connectivity, DNS, proxy configuration, TLS certificates, rate limits, or registry availability.

# 🗁 Understand the Docker Image Pull Process

Docker uses an image reference to locate and download an image from a registry.

A typical image reference follows this structure:

```text
[REGISTRY_HOST/]NAMESPACE/IMAGE_NAME[:TAG][@DIGEST]
```

Examples:

```text
nginx:latest
```

```text
docker.io/library/nginx:latest
```

```text
ghcr.io/owner/my-app:v1.0.0
```

```text
registry.example.com/team/backend:production
```

The default registry is Docker Hub when no registry hostname is specified.

The image pull process:

```mermaid
flowchart TD
    A["docker pull IMAGE"] --> B["Parse Image Reference"]
    B --> C["Connect to Registry"]
    C --> D["Resolve Image Manifest"]
    D --> E{"Image Accessible?"}
    E -->|No| F["Return Registry or Access Error"]
    E -->|Yes| G["Check Required Image Layers"]
    G --> H["Download Missing Layers"]
    H --> I["Verify Layer Integrity"]
    I --> J["Store Image Locally"]
    J --> K["Image Pull Completed"]
```

# 🗁 Verify Docker Engine Availability

First, confirm that Docker is installed and the Docker Engine is accessible.

Check Docker version:

```bash
docker --version
```

Check Docker information:

```bash
docker info
```

Check Docker service status on Linux systems using systemd:

```bash
sudo systemctl status docker
```

Start Docker if it is stopped:

```bash
sudo systemctl start docker
```

Enable Docker at system startup:

```bash
sudo systemctl enable docker
```

Check whether the Docker daemon responds:

```bash
docker version
```

If Docker commands cannot communicate with the daemon, troubleshoot the Docker Engine before investigating registry-specific problems.

# 🗁 Verify the Image Reference

An incorrect image name or tag is one of the most common causes of pull failures.

Example:

```bash
docker pull nginx:latest
```

An incorrect image reference may produce:

```text
pull access denied
repository does not exist or may require authorization
```

Verify:

* Registry hostname.
* Namespace or organization.
* Repository name.
* Image tag.
* Image digest, if specified.
* Registry capitalization and spelling.

For Docker Hub official images:

```bash
docker pull nginx:latest
```

For a namespaced Docker Hub image:

```bash
docker pull username/my-app:v1.0.0
```

For GitHub Container Registry:

```bash
docker pull ghcr.io/owner/my-app:v1.0.0
```

For a private registry:

```bash
docker pull registry.example.com/team/my-app:v1.0.0
```

Avoid assuming that an image exists simply because its repository or project exists. Verify that the required image and tag have actually been published.

# 🗁 Fix Image Not Found Errors

Common error:

```text
manifest unknown
```

or:

```text
manifest for nginx:invalid-tag not found
```

Possible causes:

* The requested tag does not exist.
* The repository name is incorrect.
* The image has been deleted.
* The registry does not contain the requested version.
* The image reference points to the wrong namespace.

Correct the image reference:

```bash
docker pull nginx:latest
```

Inspect local images:

```bash
docker images
```

Inspect an image reference using Docker Hub's registry API when the repository is public:

```bash
curl -I https://hub.docker.com/v2/repositories/library/nginx/
```

For private registries, use the registry's supported catalog, tag-listing interface, or management API.

Prefer explicit version tags for production deployments rather than relying on `latest`.

Example:

```bash
docker pull nginx:1.27
```

Use a version that is actually available in the selected repository.

# 🗁 Fix Docker Hub Authentication Failures

Private Docker Hub repositories require authentication.

Typical errors:

```text
unauthorized: authentication required
```

```text
pull access denied
```

Authenticate:

```bash
docker login
```

Docker prompts for credentials or supports an interactive authentication flow.

Pull the image again:

```bash
docker pull username/private-app:v1.0.0
```

Log out when necessary:

```bash
docker logout
```

For automation, prefer Docker Hub access tokens or an approved credential-management mechanism instead of storing account passwords in scripts.

Check the authentication configuration:

```bash
cat ~/.docker/config.json
```

This file can contain sensitive authentication-related information. Do not publish or share its contents.

# 🗁 Fix Private Registry Authentication

Private registries require valid credentials and appropriate repository permissions.

Example registry:

```text
registry.example.com
```

Authenticate:

```bash
docker login registry.example.com
```

Pull an image:

```bash
docker pull registry.example.com/team/backend:v1.0.0
```

If authentication fails, verify:

* Registry hostname is correct.
* Username or service identity is valid.
* Password or access token has not expired.
* The account has permission to pull the repository.
* The repository exists.
* The registry supports the authentication method being used.

Check the authentication session:

```bash
docker login registry.example.com
```

If existing credentials are incorrect, log out and authenticate again:

```bash
docker logout registry.example.com
```

```bash
docker login registry.example.com
```

Do not use credentials intended for one registry hostname against another registry endpoint.

# 🗁 Fix GitHub Container Registry Authentication

GitHub Container Registry uses the `ghcr.io` hostname.

Private packages may require authentication with an appropriate GitHub personal access token or another supported credential mechanism.

Authenticate:

```bash
echo "$GHCR_TOKEN" | docker login ghcr.io \
  -u USERNAME \
  --password-stdin
```

Pull an image:

```bash
docker pull ghcr.io/owner/my-app:v1.0.0
```

Required permissions depend on the package visibility and organization configuration.

Verify:

* The package exists.
* The package owner is correct.
* The token is valid.
* The token has the required package-read permission.
* Organization policies permit access.
* The GitHub user or service identity has access to the package.

For automation, use appropriately scoped credentials and a secure secret-management system.

Avoid placing tokens directly in shell history or source-controlled files.

# 🗁 Fix Docker Registry Rate Limits

Docker Hub applies usage limits and policies to image pulls.

A typical rate-limit response may contain:

```text
429 Too Many Requests
```

Another possible message is:

```text
You have reached your unauthenticated pull rate limit
```

Possible causes:

* Repeated unauthenticated image pulls.
* Shared CI/CD infrastructure.
* Large numbers of short-lived build environments.
* Multiple systems using the same public network address.
* Automated jobs repeatedly downloading unchanged images.

Authenticate:

```bash
docker login
```

Pull the required image again:

```bash
docker pull nginx:latest
```

Additional improvements:

* Reuse locally cached images.
* Avoid unnecessary image pulls in deployment scripts.
* Use controlled CI/CD authentication.
* Configure an approved registry mirror or pull-through cache.
* Avoid repeatedly pulling images during every application restart.
* Monitor registry usage and applicable account limits.

Inspect locally available images:

```bash
docker images
```

A cached image can be used without downloading it again when the local reference is suitable.

# 🗁 Fix DNS Resolution Failures

Docker must resolve the registry hostname before connecting to it.

Common error:

```text
dial tcp: lookup registry-1.docker.io:
temporary failure in name resolution
```

Check DNS resolution:

```bash
getent hosts registry-1.docker.io
```

Use `nslookup` if installed:

```bash
nslookup registry-1.docker.io
```

Check general connectivity:

```bash
ping -c 4 1.1.1.1
```

Check HTTPS connectivity:

```bash
curl -I https://registry-1.docker.io/v2/
```

An HTTP `401 Unauthorized` response from the registry endpoint can indicate that DNS and basic HTTPS connectivity are working. The registry requires authentication for certain operations, and the response is not necessarily a network failure.

Inspect resolver configuration:

```bash
cat /etc/resolv.conf
```

If DNS resolution fails, investigate:

* Host DNS configuration.
* Network interface configuration.
* Firewall restrictions.
* VPN configuration.
* Corporate DNS forwarding.
* Docker daemon DNS configuration.
* DNS access from the selected BuildKit or container environment.

If the host resolves registry names but Docker operations still fail, inspect the Docker daemon's network and DNS configuration.

# 🗁 Fix Network Connectivity Problems

An image pull requires access to the registry and potentially related authentication and content-delivery endpoints.

Check the default route:

```bash
ip route
```

Check interface status:

```bash
ip -br address
```

Test registry connectivity:

```bash
curl -I https://registry-1.docker.io/v2/
```

Check the Docker daemon logs on Linux systems using systemd:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Potential network causes:

* No internet connectivity.
* Incorrect default gateway.
* Firewall restrictions.
* VPN routing conflicts.
* Proxy misconfiguration.
* DNS failures.
* TLS inspection by corporate security appliances.
* Registry endpoint restrictions.

For corporate environments, confirm that the required registry and authentication endpoints are permitted by the network firewall.

Do not assume that allowing only one registry hostname is sufficient. Registry authentication and layer delivery may involve additional endpoints.

# 🗁 Fix Connection Timeout Errors

Common error:

```text
net/http: request canceled while waiting for connection
```

or:

```text
context deadline exceeded
```

Possible causes:

* Slow or unstable internet connection.
* Registry overload.
* Network packet loss.
* Firewall inspection delays.
* Proxy connection problems.
* VPN routing problems.
* Temporary registry unavailability.

Check connectivity:

```bash
curl -v https://registry-1.docker.io/v2/
```

Inspect network routes:

```bash
ip route
```

Check whether the registry endpoint is reachable:

```bash
getent hosts registry-1.docker.io
```

For a temporary registry outage, retry after connectivity or service availability is restored.

Avoid continuously retrying with aggressive loops because this can increase network load and trigger rate limits.

# 🗁 Fix TLS Certificate Errors

A registry pull may fail when Docker cannot verify the registry's TLS certificate.

Common errors:

```text
x509: certificate signed by unknown authority
```

```text
certificate has expired or is not yet valid
```

Possible causes:

* Missing CA certificate.
* Expired registry certificate.
* Incorrect system clock.
* Corporate TLS inspection.
* Incorrect certificate chain.
* Missing private registry CA configuration.

Check system time:

```bash
date
```

Check the registry certificate:

```bash
openssl s_client \
  -connect registry.example.com:443 \
  -servername registry.example.com
```

For a private registry using a trusted internal CA, configure the CA certificate for Docker.

On Linux, Docker supports registry-specific CA directories:

```text
/etc/docker/certs.d/registry.example.com/ca.crt
```

Create the directory:

```bash
sudo mkdir -p /etc/docker/certs.d/registry.example.com
```

Copy the approved CA certificate:

```bash
sudo cp company-ca.crt \
  /etc/docker/certs.d/registry.example.com/ca.crt
```

Restart Docker if required by the environment:

```bash
sudo systemctl restart docker
```

Retry the pull:

```bash
docker pull registry.example.com/team/backend:v1.0.0
```

Use the actual registry hostname and port where applicable.

Never permanently disable TLS certificate verification as a workaround.

# 🗁 Fix Proxy Configuration

Docker may need an HTTP or HTTPS proxy to access external registries.

Inspect proxy-related environment variables:

```bash
env | grep -i proxy
```

Inspect Docker information:

```bash
docker info
```

For systemd-based Linux installations, daemon proxy configuration can be managed through a systemd drop-in.

Create the configuration directory:

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
```

Create:

```text
/etc/systemd/system/docker.service.d/http-proxy.conf
```

Example:

```ini
[Service]
Environment="HTTP_PROXY=http://proxy.example.com:8080"
Environment="HTTPS_PROXY=http://proxy.example.com:8080"
Environment="NO_PROXY=localhost,127.0.0.1,.internal.example.com"
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Verify the configuration:

```bash
docker info
```

The proxy hostname, port, and bypass list must match the organization's network configuration.

Protect proxy credentials if authentication is required. Avoid placing sensitive proxy passwords in publicly readable configuration files.

# 🗁 Fix Private Registry Certificate and Port Problems

Private registries may operate on custom ports.

Example:

```text
registry.example.com:5000
```

Authenticate:

```bash
docker login registry.example.com:5000
```

Pull:

```bash
docker pull registry.example.com:5000/team/backend:v1.0.0
```

Check the registry endpoint:

```bash
curl -v https://registry.example.com:5000/v2/
```

Check DNS:

```bash
getent hosts registry.example.com
```

Check network connectivity:

```bash
nc -vz registry.example.com 5000
```

If `nc` is unavailable, use another approved TCP connectivity-testing utility.

Verify:

* The registry service is running.
* The correct port is configured.
* The firewall permits access.
* TLS certificates are valid.
* The registry hostname resolves correctly.
* Docker trusts the registry CA.

Avoid configuring insecure registries unless there is a controlled, documented requirement.

# 🗁 Fix Unsupported Platform Errors

An image may not contain a manifest for the requested CPU architecture.

Common error:

```text
no matching manifest for linux/arm64 in the manifest list entries
```

Inspect the host architecture:

```bash
uname -m
```

Inspect Docker's platform:

```bash
docker info --format '{{.OSType}}/{{.Architecture}}'
```

Inspect image metadata:

```bash
docker buildx imagetools inspect nginx:latest
```

Pull for a specific platform:

```bash
docker pull --platform linux/amd64 nginx:latest
```

A platform override is useful only when the image provides the requested architecture and the runtime environment can support it.

For multi-platform images, inspect the available platform manifests before choosing a target.

If the required platform is missing, use a compatible image or publish an image built for that architecture.

# 🗁 Fix Interrupted or Incomplete Image Downloads

A pull may fail when a network interruption occurs during layer download.

Possible errors:

```text
unexpected EOF
```

```text
connection reset by peer
```

```text
failed to copy:
read tcp: connection reset by peer
```

Potential causes:

* Unstable internet connection.
* Proxy interruption.
* Registry-side connection termination.
* Storage problems.
* Temporary network congestion.

Retry the pull:

```bash
docker pull nginx:latest
```

Check available disk space:

```bash
df -h
```

Inspect Docker storage:

```bash
docker system df
```

Inspect daemon logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

If the same layer repeatedly fails, investigate network stability, registry availability, proxy behavior, and storage health.

Do not immediately delete the entire Docker data directory. It contains image layers, container data, and other important Docker resources.

# 🗁 Fix Docker Content Trust and Image Verification Problems

Image trust and signature verification policies may prevent an image from being used or retrieved as expected.

Docker Content Trust can be enabled through environment configuration in supported Docker workflows:

```bash
export DOCKER_CONTENT_TRUST=1
```

Check its current value:

```bash
echo "$DOCKER_CONTENT_TRUST"
```

Disable it for a diagnostic comparison only when the environment's security policy permits:

```bash
export DOCKER_CONTENT_TRUST=0
```

Do not bypass image-signing or verification policies in production merely to make a pull succeed.

For modern supply-chain security workflows, use an approved image-signing and verification solution, and verify the image identity and provenance before deployment.

# 🗁 Fix Docker Credential Store Problems

Docker can store credentials using a credential helper or an authentication configuration.

Inspect the configuration without sharing its sensitive contents:

```bash
docker info
```

Check whether a credential helper is configured:

```bash
grep -E '"credsStore"|"credHelpers"' ~/.docker/config.json
```

Possible problems:

* Credential helper is not installed.
* Credential helper cannot access its backend.
* Stored credentials have expired.
* Incorrect credentials are associated with the registry.
* Docker is using a different user account.

Reauthenticate:

```bash
docker logout registry.example.com
```

```bash
docker login registry.example.com
```

If Docker runs under a different user or service account, ensure that the correct user's credentials are available.

Avoid copying another user's Docker configuration without reviewing ownership and access permissions.

# 🗁 Fix Docker Daemon Storage Problems

A pull requires enough disk space to store image layers and metadata.

Common error:

```text
no space left on device
```

Inspect filesystem usage:

```bash
df -h
```

Inspect inode availability:

```bash
df -i
```

Inspect Docker storage usage:

```bash
docker system df
```

Inspect Docker's data-root configuration:

```bash
docker info --format '{{.DockerRootDir}}'
```

Remove unused build cache:

```bash
docker builder prune
```

Remove unused images:

```bash
docker image prune
```

Remove stopped containers:

```bash
docker container prune
```

Review the resources before cleanup.

Avoid removing named volumes or deleting Docker's data directory unless a verified recovery plan exists.

# 🗁 Inspect Registry Response and Pull Logs

Verbose network inspection can help identify whether a failure occurs during DNS resolution, TLS negotiation, authentication, manifest retrieval, or layer download.

Test the registry endpoint:

```bash
curl -v https://registry-1.docker.io/v2/
```

For a private registry:

```bash
curl -v https://registry.example.com/v2/
```

Check Docker daemon logs:

```bash
sudo journalctl -u docker -f
```

In another terminal, retry the image pull:

```bash
docker pull nginx:latest
```

Observe the logs for:

* Connection failures.
* DNS errors.
* TLS verification errors.
* Authentication failures.
* Storage errors.
* Registry response codes.

Stop following the logs with `Ctrl+C` after collecting the relevant information.

Avoid sharing unredacted diagnostic output if it contains internal hostnames, tokens, or other sensitive information.

# 🗁 Diagnose Docker Image Pull Failures

```mermaid
flowchart TD
    A["Docker Image Pull Fails"] --> B["Verify Docker Engine"]
    B --> C["Check Image Reference"]
    C --> D{"Image Reference Valid?"}
    D -->|No| E["Correct Registry, Repository or Tag"]
    D -->|Yes| F["Test Registry Connectivity"]
    F --> G{"Registry Reachable?"}
    G -->|No| H["Check DNS, Routing, Firewall and Proxy"]
    G -->|Yes| I["Check Authentication"]
    I --> J{"Access Authorized?"}
    J -->|No| K["Authenticate and Verify Permissions"]
    J -->|Yes| L["Check Registry Response"]
    L --> M{"Pull Failure Type"}
    M -->|Rate Limit| N["Authenticate or Reduce Pull Frequency"]
    M -->|TLS| O["Verify Certificate and System Clock"]
    M -->|Platform| P["Check Available Architectures"]
    M -->|Storage| Q["Check Disk and Inodes"]
    M -->|Interrupted Download| R["Check Network and Registry Stability"]
    E --> S["Retry Pull"]
    H --> S
    K --> S
    N --> S
    O --> S
    P --> S
    Q --> S
    R --> S
    S --> T{"Pull Successful?"}
    T -->|Yes| U["Inspect Local Image"]
    T -->|No| F
```

# 🗁 Common Docker Image Pull Errors

| Error | Possible cause |
|---|---|
| `manifest unknown` | Requested image tag or manifest does not exist |
| `pull access denied` | Private repository or insufficient permission |
| `unauthorized: authentication required` | Missing or invalid credentials |
| `429 Too Many Requests` | Registry rate limit |
| `no matching manifest` | Unsupported image architecture |
| `x509: certificate signed by unknown authority` | Missing or untrusted CA certificate |
| `Temporary failure in name resolution` | DNS resolution failure |
| `connection refused` | Registry endpoint or port unavailable |
| `i/o timeout` | Network or registry response timeout |
| `unexpected EOF` | Interrupted download |
| `no space left on device` | Insufficient storage or inodes |
| `server misbehaving` | DNS resolver or upstream DNS problem |

Always inspect the complete error output because similar messages can have different underlying causes.

# 🗁 Verify the Pulled Image

After a successful pull, verify that the image is present locally.

List images:

```bash
docker images
```

Inspect the image:

```bash
docker image inspect nginx:latest
```

Inspect its identifier:

```bash
docker image inspect \
  --format '{{.Id}}' nginx:latest
```

Inspect the operating system and architecture:

```bash
docker image inspect \
  --format '{{.Os}}/{{.Architecture}}' nginx:latest
```

Review image history:

```bash
docker history nginx:latest
```

Start a test container:

```bash
docker run --rm nginx:latest
```

For a web server, test it with a port mapping:

```bash
docker run -d \
  --name nginx-test \
  -p 8080:80 \
  nginx:latest
```

Check the container:

```bash
docker ps
```

Test the application:

```bash
curl -I http://localhost:8080
```

Remove the test container:

```bash
docker rm -f nginx-test
```

A successful image pull confirms that the image was downloaded, but it does not guarantee that the application inside the image will run correctly.

# 🗁 Best Practices

* Use correct registry, namespace, repository, and tag references.
* Prefer explicit image versions for production.
* Authenticate before pulling private images.
* Use short-lived or appropriately scoped access tokens.
* Avoid exposing registry credentials in scripts or logs.
* Monitor registry rate limits.
* Use local image caching where appropriate.
* Configure corporate proxy settings correctly.
* Maintain trusted CA certificates.
* Verify image architecture compatibility.
* Monitor Docker storage capacity.
* Use approved registry mirrors for large deployments.
* Verify image identity and provenance.
* Avoid disabling TLS verification.
* Do not delete Docker storage directories to resolve ordinary pull failures.
* Document private registry endpoints and authentication procedures.

# 🗁 Verification Checklist

After resolving an image pull failure, verify:

* [ ] Docker Engine is running.
* [ ] Registry hostname is correct.
* [ ] Repository and namespace are correct.
* [ ] Image tag or digest exists.
* [ ] Registry is reachable.
* [ ] DNS resolution works.
* [ ] Firewall and proxy rules permit access.
* [ ] Authentication succeeds.
* [ ] Repository permissions are correct.
* [ ] Registry rate limits are not blocking requests.
* [ ] TLS certificates are valid and trusted.
* [ ] Requested platform is supported.
* [ ] Sufficient disk space and inodes are available.
* [ ] The image pull completes successfully.
* [ ] The image appears in `docker images`.
* [ ] Image metadata is correct.
* [ ] A test container starts successfully.
* [ ] Application behavior is verified.

# 🗁 Summary

Docker image pull failures occur when Docker cannot locate, authenticate, connect to, or download an image from a registry.

The most effective troubleshooting sequence is:

1. Verify Docker Engine availability.
2. Check the complete image reference.
3. Confirm that the repository and tag exist.
4. Test registry connectivity and DNS.
5. Authenticate and verify repository permissions.
6. Investigate rate limits, TLS, proxy, and platform compatibility.
7. Check local storage capacity.
8. Retry the pull.
9. Inspect the downloaded image.
10. Start a test container and verify its behavior.

Identifying the failing stage is more effective than repeatedly retrying the same pull command without addressing the underlying registry, authentication, or network problem.
