# Kubernetes Network Policies

Kubernetes NetworkPolicies control network communication between Pods and other network endpoints.

They provide a mechanism for restricting incoming and outgoing traffic within a Kubernetes cluster.

NetworkPolicies help implement network segmentation, reduce unauthorized communication, and limit the impact of compromised workloads.

# 🗁 What Is a NetworkPolicy?

A NetworkPolicy is a Kubernetes resource that defines which network connections are allowed for selected Pods.

By default, Kubernetes networking generally allows Pods to communicate with one another without NetworkPolicy restrictions.

NetworkPolicies introduce traffic restrictions based on:

* Pod labels.
* Namespace labels.
* IP address ranges.
* Ingress traffic.
* Egress traffic.
* Network protocol.
* Port numbers.

For example, a three-tier application may contain:

* Frontend Pods.
* Backend Pods.
* Database Pods.

A suitable NetworkPolicy can allow frontend Pods to communicate with backend Pods while preventing direct access to database Pods.

# 🗁 Why NetworkPolicies Are Important

NetworkPolicies improve cluster security by controlling communication between workloads.

Important benefits include:

* Restricting unauthorized Pod-to-Pod communication.
* Separating application tiers.
* Limiting access to sensitive services.
* Controlling ingress and egress traffic.
* Supporting zero-trust networking strategies.
* Reducing lateral movement after workload compromise.
* Enforcing namespace-level network segmentation.

NetworkPolicies are particularly important in multi-tenant clusters and production environments.

# 🗁 NetworkPolicy Architecture

```mermaid
flowchart TD
    A["Frontend Pods"] -->|"Allowed"| B["Backend Pods"]
    B -->|"Allowed"| C["Database Pods"]
    A -.->|"Blocked"| C
    D["External Network"] -->|"Restricted"| A
```

A NetworkPolicy selects Pods and defines permitted traffic for those Pods.

A selected Pod can have multiple applicable NetworkPolicies. Their allowed rules are combined additively.

# 🗁 NetworkPolicy API Structure

NetworkPolicies use the `networking.k8s.io/v1` API group.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: example-policy
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend

      ports:
        - protocol: TCP
          port: 8080
```

Important fields:

| Field | Purpose |
|---|---|
| `podSelector` | Selects Pods affected by the policy |
| `policyTypes` | Defines whether ingress and/or egress traffic is controlled |
| `ingress` | Defines allowed incoming traffic |
| `egress` | Defines allowed outgoing traffic |
| `from` | Defines permitted incoming traffic sources |
| `to` | Defines permitted outgoing traffic destinations |
| `ports` | Restricts traffic by protocol and port |

# 🗁 Understanding podSelector

The `podSelector` field identifies which Pods the policy protects.

Example:

```yaml
podSelector:
  matchLabels:
    app: backend
```

This selects Pods with the label:

```yaml
labels:
  app: backend
```

An empty selector selects all Pods in the NetworkPolicy's namespace.

Example:

```yaml
podSelector: {}
```

A NetworkPolicy is namespaced. Its `podSelector` cannot directly select Pods in other namespaces.

# 🗁 Understanding policyTypes

The `policyTypes` field specifies which traffic directions the policy governs.

Supported values:

| Value | Purpose |
|---|---|
| `Ingress` | Controls incoming traffic |
| `Egress` | Controls outgoing traffic |

Example:

```yaml
policyTypes:
  - Ingress
```

This policy applies ingress isolation to selected Pods.

Example:

```yaml
policyTypes:
  - Egress
```

This policy applies egress isolation.

Example:

```yaml
policyTypes:
  - Ingress
  - Egress
```

This policy applies both types of isolation.

If `policyTypes` is omitted, Kubernetes determines default behavior based on the configured rules. For predictable behavior, explicitly specify the intended policy types.

# 🗁 Ingress Traffic

Ingress refers to network traffic entering a Pod.

A NetworkPolicy can restrict which sources may connect to selected Pods.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-frontend
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend

      ports:
        - protocol: TCP
          port: 8080
```

This allows traffic from frontend Pods to backend Pods on TCP port `8080`.

Other ingress traffic is denied for the selected Pods, provided the network plugin enforces NetworkPolicies.

# 🗁 Egress Traffic

Egress refers to network traffic leaving a Pod.

A NetworkPolicy can restrict which destinations selected Pods may contact.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-database-egress
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Egress

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database

      ports:
        - protocol: TCP
          port: 5432
```

This permits backend Pods to connect to database Pods on TCP port `5432`.

Other outgoing traffic is denied for the selected Pods, subject to the network plugin's implementation.

# 🗁 Default Deny Ingress

A default-deny ingress policy blocks incoming connections to all selected Pods unless another applicable policy allows them.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: default-deny-ingress
  namespace: production

spec:
  podSelector: {}

  policyTypes:
    - Ingress
```

This selects every Pod in the `production` namespace and isolates it for ingress traffic.

Additional NetworkPolicies must explicitly allow required connections.

# 🗁 Default Deny Egress

A default-deny egress policy blocks outgoing connections from selected Pods unless another applicable policy allows them.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: default-deny-egress
  namespace: production

spec:
  podSelector: {}

  policyTypes:
    - Egress
```

This isolates all Pods in the namespace for egress traffic.

Be careful when applying default-deny egress policies because applications may need access to:

* DNS services.
* Databases.
* External APIs.
* Monitoring systems.
* Message brokers.
* Other application services.

# 🗁 Default Deny Both Directions

A single policy can isolate all Pods for both ingress and egress traffic.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: default-deny-all
  namespace: production

spec:
  podSelector: {}

  policyTypes:
    - Ingress
    - Egress
```

This establishes a restrictive network baseline.

Create additional allow policies for legitimate application communication.

# 🗁 Allowing Traffic from Specific Pods

Use `podSelector` inside `from` or `to` to identify Pods in the same namespace as the NetworkPolicy.

Example:

```yaml
ingress:
  - from:
      - podSelector:
          matchLabels:
            app: frontend
```

This allows traffic from Pods labeled `app=frontend`.

When a Pod selector is used alone inside a peer entry, it selects matching Pods within the NetworkPolicy's namespace.

# 🗁 Allowing Traffic from Specific Namespaces

The `namespaceSelector` field identifies source or destination namespaces using their labels.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-monitoring-namespace
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring

      ports:
        - protocol: TCP
          port: 8080
```

This allows traffic from Pods in the `monitoring` namespace to selected backend Pods on TCP port `8080`.

Kubernetes automatically assigns the `kubernetes.io/metadata.name` label to namespaces.

# 🗁 Combining Pod and Namespace Selectors

A NetworkPolicy can combine `namespaceSelector` and `podSelector` in one peer entry.

Example:

```yaml
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: monitoring

        podSelector:
          matchLabels:
            app: prometheus
```

This allows traffic only from Pods labeled `app=prometheus` within the `monitoring` namespace.

The two selectors in the same peer entry are combined using logical AND.

# 🗁 OR Versus AND Selector Behavior

The structure of NetworkPolicy peer entries determines how selectors are combined.

**AND behavior**

Selectors inside the same peer entry must both match.

```yaml
from:
  - namespaceSelector:
      matchLabels:
        environment: production

    podSelector:
      matchLabels:
        app: frontend
```

This selects frontend Pods in namespaces labeled `environment=production`.

**OR behavior**

Separate peer entries are combined using OR.

```yaml
from:
  - namespaceSelector:
      matchLabels:
        environment: production

  - podSelector:
      matchLabels:
        app: frontend
```

This allows traffic from:

* Pods in production-labeled namespaces.
* Matching frontend Pods in the policy's own namespace.

Understanding this distinction prevents unintended access.

# 🗁 IP Block Rules

The `ipBlock` field allows or denies traffic based on IP address ranges expressed in CIDR notation.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-office-network
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: web

  policyTypes:
    - Ingress

  ingress:
    - from:
        - ipBlock:
            cidr: 192.168.10.0/24

      ports:
        - protocol: TCP
          port: 8080
```

This allows matching traffic from the specified IP range.

IP block behavior can depend on the network topology, NAT, and how the network plugin evaluates source and destination addresses.

# 🗁 IP Block Except

The `except` field excludes specific CIDR ranges from an allowed IP block.

Example:

```yaml
ingress:
  - from:
      - ipBlock:
          cidr: 10.0.0.0/8

          except:
            - 10.10.0.0/16
```

This allows traffic from the larger range except the specified subnet.

CIDR exclusions must be valid subranges of the parent CIDR.

# 🗁 Restricting Network Protocols and Ports

NetworkPolicies can restrict traffic using protocol and port definitions.

Supported protocols include:

* TCP.
* UDP.
* SCTP, where supported by the network implementation.

Example:

```yaml
ingress:
  - ports:
      - protocol: TCP
        port: 8080

      - protocol: TCP
        port: 8443

      - protocol: UDP
        port: 5353
```

If `protocol` is omitted, TCP is the default.

Ports can also be specified by name when the target Pod declares a matching named container port.

Example:

```yaml
ports:
  - protocol: TCP
    port: http
```

NetworkPolicy port rules refer to the destination port of the traffic.

# 🗁 Allowing DNS Traffic

Default-deny egress policies can prevent applications from resolving DNS names.

To allow DNS queries, create an egress policy that permits communication with the cluster DNS service.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-dns
  namespace: production

spec:
  podSelector: {}

  policyTypes:
    - Egress

  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system

          podSelector:
            matchLabels:
              k8s-app: kube-dns

      ports:
        - protocol: UDP
          port: 53

        - protocol: TCP
          port: 53
```

This example assumes the cluster DNS Pods use the `k8s-app=kube-dns` label in the `kube-system` namespace.

Verify the actual DNS labels before applying the policy:

```bash
kubectl get pods -n kube-system --show-labels
```

Some cluster installations use different DNS labels, namespaces, or DNS architectures.

# 🗁 Frontend-to-Backend NetworkPolicy

Consider a three-tier application:

```text
Frontend
   |
   v
Backend
   |
   v
Database
```

The frontend communicates with the backend on port `8080`.

The backend communicates with the database on port `5432`.

A frontend-to-backend policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-frontend-to-backend
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend

      ports:
        - protocol: TCP
          port: 8080
```

A backend-to-database policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-backend-to-database
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: database

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: backend

      ports:
        - protocol: TCP
          port: 5432
```

These policies restrict incoming connections to the selected backend and database Pods.

For a complete restrictive design, also define appropriate egress policies and account for DNS and other required infrastructure traffic.

# 🗁 NetworkPolicy with Multiple Rules

A NetworkPolicy can contain multiple ingress and egress rules.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: backend-network-policy
  namespace: production

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress
    - Egress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend

      ports:
        - protocol: TCP
          port: 8080

    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring

      ports:
        - protocol: TCP
          port: 9090

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database

      ports:
        - protocol: TCP
          port: 5432
```

This allows:

* Frontend Pods to reach backend Pods on TCP `8080`.
* Monitoring namespace Pods to reach backend Pods on TCP `9090`.
* Backend Pods to reach database Pods on TCP `5432`.

# 🗁 NetworkPolicy Enforcement

Kubernetes defines the NetworkPolicy API, but actual traffic enforcement is performed by the cluster networking implementation.

The Container Network Interface (CNI) implementation must support NetworkPolicy enforcement.

Examples of networking solutions with NetworkPolicy support include:

* Cilium.
* Calico.
* Antrea.
* Kube-router.

If the networking implementation does not support NetworkPolicies, creating a NetworkPolicy resource may have no effect on actual traffic.

Inspect installed NetworkPolicies:

```bash
kubectl get networkpolicies -A
```

Inspect cluster networking components:

```bash
kubectl get pods -n kube-system
```

The presence of a NetworkPolicy resource alone does not prove that traffic is being filtered.

# 🗁 NetworkPolicy and Services

NetworkPolicies apply to traffic involving selected Pods, not directly to Kubernetes Service objects.

For example, a policy allowing traffic to backend Pods on TCP port `8080` can also control traffic reaching those Pods through a Service.

The policy must match the actual traffic and port behavior enforced by the networking implementation.

Important considerations:

* Services provide stable network endpoints.
* NetworkPolicies control permitted traffic to or from selected Pods.
* Service ports and target ports may differ.
* Policies normally evaluate traffic using the destination port seen by the Pod.
* Load balancer and NodePort traffic may involve NAT and implementation-specific behavior.

# 🗁 NetworkPolicy Limitations

Standard Kubernetes NetworkPolicy has several important limitations.

It does not provide a universal mechanism for:

* HTTP path-based access control.
* Domain-name-based destination filtering.
* TLS certificate inspection.
* Application-layer authorization.
* Arbitrary hostname matching.
* Explicit deny rules that override allowed rules.
* Direct selection of Service resources.
* Universal host-network traffic filtering.

For these requirements, use additional networking, firewall, service mesh, or application security mechanisms.

# 🗁 NetworkPolicy and Zero-Trust Networking

Zero-trust networking assumes that workloads should not automatically trust other workloads simply because they operate inside the same cluster.

A zero-trust-oriented approach commonly includes:

1. Denying unnecessary traffic by default.
2. Allowing only explicitly required communication.
3. Separating workloads by namespace and application role.
4. Restricting access to sensitive services.
5. Monitoring network activity.
6. Reviewing policy changes regularly.
7. Combining network restrictions with identity-based authorization.

NetworkPolicies provide network-level segmentation, but they do not replace application authentication, authorization, or encryption.

# 🗁 Managing NetworkPolicies with kubectl

List NetworkPolicies:

```bash
kubectl get networkpolicies -A
```

List policies in a namespace:

```bash
kubectl get networkpolicies -n production
```

Describe a policy:

```bash
kubectl describe networkpolicy allow-frontend \
  -n production
```

View a policy as YAML:

```bash
kubectl get networkpolicy allow-frontend \
  -n production -o yaml
```

Create a policy:

```bash
kubectl apply -f network-policy.yaml
```

Delete a policy:

```bash
kubectl delete networkpolicy allow-frontend \
  -n production
```

Check Pod labels:

```bash
kubectl get pods -n production --show-labels
```

Inspect namespace labels:

```bash
kubectl get namespaces --show-labels
```

# 🗁 Testing NetworkPolicies

NetworkPolicies should be tested using actual network connections.

A temporary test Pod can be created:

```bash
kubectl run network-test \
  --image=busybox:1.36 \
  --restart=Never \
  -n production \
  -- sleep 3600
```

Test connectivity:

```bash
kubectl exec -n production network-test -- \
  nc -vz backend-service 8080
```

Test DNS resolution:

```bash
kubectl exec -n production network-test -- \
  nslookup backend-service
```

For more complete testing, use a dedicated diagnostic image containing tools such as:

* `curl`
* `wget`
* `nc`
* `nslookup`
* `dig`
* `tcpdump`

Test both expected allowed connections and expected blocked connections.

Remove the temporary Pod:

```bash
kubectl delete pod network-test -n production
```

# 🗁 NetworkPolicy Troubleshooting

**1. Verify the NetworkPolicy exists**

```bash
kubectl get networkpolicies -n production
```

**2. Inspect the policy**

```bash
kubectl describe networkpolicy POLICY_NAME \
  -n production
```

**3. Verify selected Pod labels**

```bash
kubectl get pods -n production --show-labels
```

A label mismatch can cause the policy to select no Pods or the wrong Pods.

**4. Verify namespace labels**

```bash
kubectl get namespaces --show-labels
```

**5. Check the CNI implementation**

Confirm that the cluster networking implementation supports and enforces NetworkPolicies.

**6. Check DNS connectivity**

Verify that egress policies allow the cluster DNS service.

**7. Check ports and protocols**

Confirm that the policy specifies the correct destination port and protocol.

**8. Inspect overlapping policies**

Multiple applicable policies combine their allowed traffic. A separate restrictive policy does not override traffic already permitted by another applicable policy.

**9. Check NAT and external traffic behavior**

Traffic passing through Services, load balancers, or external gateways may have implementation-specific source and destination addresses.

**10. Test connectivity from the correct namespace**

A policy may allow traffic from one namespace while blocking traffic from another.

# 🗁 Common NetworkPolicy Mistakes

| Mistake | Result |
|---|---|
| Incorrect `podSelector` | Policy selects the wrong Pods |
| Incorrect namespace labels | Expected traffic is not allowed |
| Missing DNS egress rule | Applications cannot resolve hostnames |
| Wrong destination port | Connections fail |
| Missing egress policy rule | Outgoing traffic is blocked |
| Incorrect selector combination | Policy allows unintended sources or blocks intended sources |
| CNI lacks NetworkPolicy support | Policy is not enforced |
| Assuming deny rules override allow rules | Previously allowed traffic remains allowed |
| Forgetting monitoring traffic | Monitoring systems cannot scrape targets |
| Ignoring NAT behavior | Source-based rules behave unexpectedly |

# 🗁 NetworkPolicy Best Practices

* Start with a default-deny strategy where practical.
* Explicitly allow required application communication.
* Separate frontend, backend, and database workloads.
* Use labels consistently.
* Prefer namespace labels for environment segmentation.
* Restrict access to databases and sensitive services.
* Allow DNS traffic when egress isolation is enabled.
* Define both ingress and egress policies where required.
* Verify CNI NetworkPolicy support.
* Test policies before applying them to production workloads.
* Review policy combinations to avoid unintended access.
* Keep NetworkPolicy manifests under version control.
* Monitor network connectivity failures.
* Combine network policies with RBAC and application-level authorization.
* Document required communication paths between application components.

# 🗁 Key Takeaways

* NetworkPolicies control network traffic involving selected Pods.
* Ingress controls incoming traffic.
* Egress controls outgoing traffic.
* `podSelector` identifies protected Pods.
* `namespaceSelector` identifies namespaces.
* `ipBlock` supports CIDR-based traffic rules.
* Policy rules can restrict protocols and ports.
* Default-deny policies establish restrictive network boundaries.
* Multiple applicable policies combine their allowed traffic additively.
* NetworkPolicy enforcement requires a compatible networking implementation.
* DNS and other infrastructure dependencies must be considered when restricting egress.
* NetworkPolicies provide network segmentation but do not replace application-level security.
