# Kubernetes Ingress

Ingress is a Kubernetes API resource that manages external HTTP and HTTPS access to Services inside a cluster.

It provides a centralized way to route incoming web traffic to different applications based on hostnames, URL paths, and other routing rules supported by the Ingress controller.

Instead of creating a separate external LoadBalancer Service for every application, multiple applications can share an Ingress entry point.

Ingress is commonly used for:

* Hosting multiple applications behind one external IP address.
* Routing requests using domain names.
* Routing requests using URL paths.
* Terminating HTTPS connections.
* Managing external HTTP and HTTPS traffic.

# 🗁 What Is Ingress?

An Ingress defines rules for routing incoming HTTP and HTTPS traffic to Kubernetes Services.

For example, consider an application environment containing:

* `frontend-service`
* `api-service`
* `admin-service`

An Ingress resource can route traffic based on URL paths:

| Request Path | Destination Service |
|---|---|
| `/` | `frontend-service` |
| `/api` | `api-service` |
| `/admin` | `admin-service` |

```mermaid id="1jw2kq"
flowchart TD
    A["External Client"] --> B["Ingress Controller"]
    B -->|"Path: /"| C["Frontend Service"]
    B -->|"Path: /api"| D["API Service"]
    B -->|"Path: /admin"| E["Admin Service"]
    C --> F["Frontend Pods"]
    D --> G["API Pods"]
    E --> H["Admin Pods"]
```

The Ingress resource defines the desired routing rules, while the Ingress controller implements them.

# 🗁 Ingress vs Ingress Controller

Ingress and Ingress Controller are different Kubernetes concepts.

**Ingress**

An Ingress is an API resource containing routing rules.

It defines:

* Hostnames.
* URL paths.
* Backend Services.
* TLS configuration.

**Ingress Controller**

An Ingress controller watches Ingress resources and configures the actual traffic-handling infrastructure.

It may provide:

* Reverse proxy functionality.
* HTTP routing.
* HTTPS termination.
* TLS certificate handling.
* Load balancing.
* Request filtering.
* Access logging.

Creating an Ingress resource alone does not make an application externally accessible. A compatible Ingress controller must be installed and running.

# 🗁 Popular Ingress Controllers

Several Ingress controller implementations are available.

| Controller | Description |
|---|---|
| NGINX Ingress Controller | Uses NGINX for HTTP and HTTPS traffic handling |
| Traefik | Provides dynamic routing and reverse proxy functionality |
| HAProxy Ingress | Uses HAProxy for load balancing and routing |
| Kong Ingress Controller | Provides API gateway and ingress capabilities |
| Contour | Uses Envoy as its data plane |
| AWS Load Balancer Controller | Integrates Kubernetes ingress resources with AWS load-balancing infrastructure |

The community-maintained `ingress-nginx` project was retired in March 2026. Existing installations require a migration or maintenance strategy. NGINX-based alternatives and other actively maintained controllers should be evaluated before selecting an implementation.

# 🗁 Ingress Architecture

A typical Ingress architecture contains several networking components.

```mermaid id="2m2j9k"
flowchart TD
    A["External Client"] --> B["DNS"]
    B --> C["External Load Balancer"]
    C --> D["Ingress Controller"]
    D --> E["Ingress Rules"]
    E --> F["Frontend Service"]
    E --> G["API Service"]
    F --> H["Frontend Pods"]
    G --> I["API Pods"]
```

The request flow is:

1. A client accesses an application domain.
2. DNS resolves the domain to the external ingress endpoint.
3. The external load balancer forwards traffic to the Ingress controller.
4. The controller evaluates the configured routing rules.
5. Traffic is forwarded to the selected Kubernetes Service.
6. The Service routes traffic to an eligible backend Pod.

Depending on the controller and deployment architecture, the external load balancer may be replaced by a NodePort, host networking, or another network entry point.

# 🗁 Installing an Ingress Controller

An Ingress controller must be installed before Ingress resources can be processed.

The installation process depends on the selected implementation.

For example, a controller may be installed using:

* Helm charts.
* Kubernetes manifests.
* A cloud-provider integration.
* A managed Kubernetes add-on.

For a Helm-based installation, the general workflow is:

```bash
helm repo add ingress-controller REPOSITORY_URL

helm repo update
```

Install the controller using its documented chart:

```bash
helm install ingress-controller \
  ingress-controller/CHART_NAME \
  --namespace ingress-system \
  --create-namespace
```

`REPOSITORY_URL` and `CHART_NAME` must be replaced with the actual repository and chart provided by the selected controller.

Verify the installation:

```bash
kubectl get pods -n ingress-system
```

Inspect its Services:

```bash
kubectl get services -n ingress-system
```

The controller's Service must be reachable through the intended external network path.

# 🗁 Creating a Basic Ingress Resource

Create a file named `basic-ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
spec:
  ingressClassName: nginx

  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

Apply the manifest:

```bash
kubectl apply -f basic-ingress.yaml
```

Inspect the Ingress:

```bash
kubectl get ingress
```

Example output:

```text
NAME          CLASS   HOSTS         ADDRESS        PORTS
web-ingress   nginx   example.com   203.0.113.10   80
```

The example address is documentation-only. A real address depends on the controller and its infrastructure integration.

The `ingressClassName` identifies the IngressClass whose controller should process the resource.

# 🗁 Understanding Ingress Configuration

Important Ingress fields include:

| Field | Description |
|---|---|
| `apiVersion` | Kubernetes API version |
| `kind` | Resource type |
| `metadata.name` | Ingress resource name |
| `ingressClassName` | Selects an IngressClass |
| `rules` | Defines host and routing rules |
| `host` | Domain name for routing |
| `paths` | Defines URL path matching |
| `pathType` | Defines path matching behavior |
| `backend.service.name` | Destination Service |
| `backend.service.port.number` | Destination Service port |
| `tls` | Configures HTTPS-related Secret references |

The backend refers to a Kubernetes Service, not directly to an individual Pod.

# 🗁 Path-Based Routing

Ingress supports routing requests based on URL paths.

For example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: application-ingress
spec:
  ingressClassName: nginx

  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80

          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 8080

          - path: /admin
            pathType: Prefix
            backend:
              service:
                name: admin-service
                port:
                  number: 80
```

The resulting routing behavior is:

```text
https://example.com/        -> frontend-service
https://example.com/api     -> api-service
https://example.com/admin   -> admin-service
```

The actual backend behavior depends on the controller's configuration.

Ingress does not automatically remove or rewrite URL prefixes. Path rewriting requires controller-specific configuration or application-level routing.

# 🗁 Ingress Path Types

Kubernetes supports three path types.

| Path Type | Behavior |
|---|---|
| `Exact` | Matches the exact URL path |
| `Prefix` | Matches path elements using prefix matching |
| `ImplementationSpecific` | Matching behavior depends on the controller |

**Exact**

```yaml
path: /api
pathType: Exact
```

Matches:

```text
/api
```

Does not match:

```text
/api/users
/api/
```

**Prefix**

```yaml
path: /api
pathType: Prefix
```

Matches:

```text
/api
/api/
/api/users
```

Prefix matching follows URL path elements rather than arbitrary string prefixes.

For example, `/api` does not match `/apiv2`.

**ImplementationSpecific**

```yaml
path: /api
pathType: ImplementationSpecific
```

The controller determines the matching behavior.

Use `Exact` or `Prefix` when portable and predictable routing is important.

# 🗁 Host-Based Routing

Ingress can route requests to different Services based on domain names.

For example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: host-ingress
spec:
  ingressClassName: nginx

  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: shop-service
                port:
                  number: 80

    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 8080

    - host: admin.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin-service
                port:
                  number: 80
```

The routing structure is:

```mermaid id="7h9j5a"
flowchart TD
    A["External Client"] --> B["Ingress Controller"]
    B --> C{"Hostname"}
    C -->|"shop.example.com"| D["Shop Service"]
    C -->|"api.example.com"| E["API Service"]
    C -->|"admin.example.com"| F["Admin Service"]
```

This allows multiple applications to share an ingress endpoint.

# 🗁 Default Backend

A default backend handles requests that do not match the configured host and path rules.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: default-backend-ingress
spec:
  ingressClassName: nginx

  defaultBackend:
    service:
      name: fallback-service
      port:
        number: 80
```

The referenced Service must exist and have an appropriate backend endpoint.

The controller may also provide its own default behavior when no explicit default backend is configured.

# 🗁 HTTPS and TLS Configuration

Ingress supports TLS configuration for HTTPS traffic.

TLS certificates are commonly stored in Kubernetes Secrets.

Create a TLS Secret:

```bash
kubectl create secret tls example-tls \
  --cert=tls.crt \
  --key=tls.key
```

Create an Ingress using that Secret:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: secure-ingress
spec:
  ingressClassName: nginx

  tls:
    - hosts:
        - example.com
      secretName: example-tls

  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

The Secret must be in the same namespace as the Ingress resource.

The controller must support the configured TLS behavior and have access to the certificate.

# 🗁 TLS Traffic Flow

A common TLS termination architecture looks like this:

```mermaid id="5w2w8b"
flowchart TD
    A["HTTPS Client"] -->|"Encrypted HTTPS"| B["Ingress Controller"]
    B --> C["TLS Certificate"]
    B -->|"HTTP or HTTPS"| D["Kubernetes Service"]
    D --> E["Backend Pod"]
```

In this architecture, TLS is terminated at the Ingress controller.

Traffic between the controller and backend may use HTTP or HTTPS depending on the security requirements and controller configuration.

For end-to-end encryption, configure the controller and backend to use HTTPS appropriately.

# 🗁 TLS Certificate Management

Managing certificates manually can become difficult when hosting multiple domains.

Cert-manager is a popular Kubernetes certificate management tool.

It can automate:

* Certificate issuance.
* Certificate renewal.
* Certificate lifecycle management.
* Integration with certificate authorities.
* ACME challenges.

A typical architecture is:

```mermaid id="f1y6t2"
flowchart TD
    A["Ingress Resource"] --> B["Cert-Manager"]
    B --> C["Certificate Resource"]
    C --> D["Certificate Authority"]
    D --> E["TLS Certificate"]
    E --> F["Kubernetes TLS Secret"]
    F --> A
```

The exact configuration depends on the selected certificate issuer and Ingress controller.

# 🗁 IngressClass

IngressClass identifies which Ingress controller should process an Ingress resource.

Inspect available classes:

```bash
kubectl get ingressclass
```

Example:

```text
NAME    CONTROLLER
nginx   example.com/ingress-nginx
```

Inspect a class:

```bash
kubectl describe ingressclass nginx
```

Example IngressClass manifest:

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: nginx
spec:
  controller: example.com/ingress-nginx
```

The controller identifier must match the implementation's documented controller name.

An Ingress resource can select the class using:

```yaml
spec:
  ingressClassName: nginx
```

If no class is specified, behavior depends on whether a default IngressClass exists and on the controller's configuration.

# 🗁 Ingress Annotations

Many Ingress controllers support annotations for implementation-specific behavior.

Common use cases include:

* Request body size limits.
* Redirects.
* URL rewriting.
* Authentication.
* Rate limiting.
* Proxy timeouts.
* Backend protocol configuration.
* Security headers.

Example of a controller-specific annotation:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: application-ingress
  annotations:
    example.com/request-timeout: "60"
spec:
  ingressClassName: nginx
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

The annotation is illustrative. Actual annotation names and values must follow the selected controller's documentation.

Annotations are not universally portable across Ingress implementations.

# 🗁 Ingress and LoadBalancer Services

Ingress and LoadBalancer Services are commonly used together.

A LoadBalancer Service can expose the Ingress controller externally, while the Ingress resource defines routing rules for application traffic.

Example:

```mermaid id="8o2q2g"
flowchart TD
    A["Internet"] --> B["External Load Balancer"]
    B --> C["Ingress Controller Service"]
    C --> D["Ingress Controller Pods"]
    D --> E["Application Ingress Rules"]
    E --> F["Frontend Service"]
    E --> G["API Service"]
    F --> H["Frontend Pods"]
    G --> I["API Pods"]
```

This architecture allows multiple HTTP applications to share one external load-balancing entry point.

It can reduce the number of individual LoadBalancer Services required.

# 🗁 Ingress vs NodePort

| Feature | Ingress | NodePort |
|---|---|---|
| Primary purpose | HTTP/HTTPS routing | Expose a Service through node ports |
| Host-based routing | Supported by controller | Not inherent |
| Path-based routing | Supported by controller | Not inherent |
| TLS termination | Commonly supported | Not inherent |
| External entry point | Controller endpoint | Node IP and port |
| Requires controller | Yes | No separate Ingress controller |
| Typical use | Web application routing | Basic external Service access |

# 🗁 Ingress vs Gateway API

Gateway API is a newer Kubernetes networking API designed to provide more expressive traffic management than the traditional Ingress API.

| Feature | Ingress | Gateway API |
|---|---|---|
| API model | Ingress resource | Gateway, GatewayClass, HTTPRoute, and other resources |
| HTTP routing | Yes | Yes |
| Host-based routing | Yes | Yes |
| Path-based routing | Yes | Yes |
| Role separation | Limited | More explicit |
| Protocol support | Primarily HTTP/HTTPS | HTTP, HTTPS, TCP, TLS, UDP, and other supported route types |
| Extensibility | Often controller-specific | Standardized route and policy model |
| Traffic management | Basic | More expressive |

Ingress remains useful for many applications, while Gateway API is a strong choice for more advanced traffic-management requirements.

# 🗁 Inspecting Ingress Resources

List all Ingress resources:

```bash
kubectl get ingress --all-namespaces
```

Inspect a specific resource:

```bash
kubectl describe ingress web-ingress
```

Display its YAML configuration:

```bash
kubectl get ingress web-ingress -o yaml
```

Inspect IngressClass resources:

```bash
kubectl get ingressclass
```

Inspect controller Pods:

```bash
kubectl get pods -A
```

Inspect controller logs:

```bash
kubectl logs -n ingress-system CONTROLLER_POD
```

Replace the namespace and Pod name with the actual controller deployment details.

# 🗁 Testing Ingress Routing

After configuring DNS and the external entry point, test the application:

```bash
curl -I http://example.com
```

Test a specific path:

```bash
curl http://example.com/api
```

Test HTTPS:

```bash
curl -I https://example.com
```

If DNS is not configured yet, test the Ingress endpoint using a custom Host header:

```bash
curl -H "Host: example.com" \
  http://INGRESS_IP/
```

For HTTPS testing with an explicit hostname and IP:

```bash
curl --resolve example.com:443:INGRESS_IP \
  https://example.com/
```

The `--resolve` option allows testing without changing public DNS records.

# 🗁 Ingress Troubleshooting

When an application cannot be reached through Ingress, investigate the complete traffic path.

**1. Check Ingress resources**

```bash
kubectl get ingress -A
```

Confirm that the expected resource exists.

**2. Inspect Ingress rules**

```bash
kubectl describe ingress web-ingress
```

Verify hostnames, paths, backend Service names, and ports.

**3. Check IngressClass**

```bash
kubectl get ingressclass
```

Confirm that the correct controller is selected.

**4. Verify the Ingress controller**

```bash
kubectl get pods -n ingress-system
```

Ensure controller Pods are running and ready.

**5. Check controller Service**

```bash
kubectl get services -n ingress-system
```

Verify that the controller has an accessible network entry point.

**6. Verify backend Services**

```bash
kubectl get services
```

Confirm that the referenced Services exist in the correct namespace.

**7. Verify backend endpoints**

```bash
kubectl get endpointslices
```

Check whether backend Pods are available.

**8. Check DNS**

```bash
nslookup example.com
```

Confirm that the domain resolves to the expected ingress endpoint.

**9. Check TLS configuration**

```bash
kubectl describe secret example-tls
```

Verify that the TLS Secret exists in the correct namespace and contains the required certificate data.

**10. Inspect controller logs**

```bash
kubectl logs -n ingress-system CONTROLLER_POD
```

Look for configuration errors, rejected rules, backend connection failures, and certificate problems.

# 🗁 Common Ingress Problems

| Problem | Possible Cause |
|---|---|
| Ingress has no address | Controller or external infrastructure is not configured |
| Domain does not resolve | Incorrect DNS record |
| HTTP 404 | Host or path rule does not match |
| HTTP 502 | Backend Service or application is unavailable |
| HTTP 503 | No healthy backend endpoints |
| HTTPS certificate error | Incorrect TLS Secret or certificate |
| Ingress rules are ignored | Incorrect IngressClass or controller configuration |
| Backend returns unexpected paths | URL rewriting or application routing mismatch |
| External connection fails | Load balancer, firewall, or network configuration |

# 🗁 Ingress Security Best Practices

* Use HTTPS for externally accessible applications.
* Store TLS certificates in Kubernetes Secrets or an appropriate certificate-management system.
* Restrict controller exposure to the intended network interfaces.
* Apply authentication and authorization where required.
* Configure request size and timeout limits.
* Use rate limiting when supported.
* Keep the Ingress controller updated.
* Monitor controller logs and traffic.
* Avoid exposing administrative endpoints publicly.
* Apply NetworkPolicies to restrict unnecessary communication.
* Validate controller-specific annotations before deploying them.
* Use a maintained Ingress implementation or evaluate Gateway API for new architectures.

# 🗁 Key Takeaways

* Ingress manages external HTTP and HTTPS routing into a Kubernetes cluster.
* An Ingress resource defines routing rules.
* An Ingress controller implements those rules.
* Host-based and path-based routing allow multiple applications to share an entry point.
* TLS configuration enables HTTPS termination.
* IngressClass identifies the controller responsible for processing Ingress resources.
* Ingress commonly works with a LoadBalancer Service.
* Gateway API provides a more expressive alternative for advanced Kubernetes traffic management.
