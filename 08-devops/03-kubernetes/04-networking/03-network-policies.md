# Kubernetes Network Policies

Kubernetes NetworkPolicy is an API resource used to control network communication between Pods and external network endpoints.

It allows administrators to define which traffic is permitted to enter or leave selected Pods.

By default, Kubernetes networking generally allows Pods to communicate with one another without network-level restrictions. NetworkPolicies introduce rules that restrict this communication and help implement network segmentation.

NetworkPolicies are particularly important for securing microservices, isolating application components, and reducing unnecessary network access.

# 🗁 What Is a NetworkPolicy?

A NetworkPolicy defines network traffic rules for a group of Pods selected through labels.

It can control:

* **Ingress:** Incoming traffic to selected Pods.
* **Egress:** Outgoing traffic from selected Pods.
* **Pod selectors:** Identify which Pods are affected.
* **Namespace selectors:** Identify Pods in specific namespaces.
* **IP blocks:** Define permitted or restricted IP address ranges.
* **Ports and protocols:** Restrict traffic to specific network ports and protocols.

For example, a backend application may accept connections only from frontend Pods.

```mermaid id="8j2q3f"
flowchart TD
    A["Frontend Pods"] -->|"TCP 8080: Allowed"| B["Backend Pods"]
    C["External Untrusted Pod"] -->|"TCP 8080: Blocked"| B
    D["Database Pods"] -->|"TCP 5432: Allowed"| E["Database"]
```

The policy determines which network connections are permitted. The actual enforcement is performed by a compatible networking implementation.

# 🗁 NetworkPolicy Architecture

A NetworkPolicy contains several important components.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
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

The configuration means:

* Select Pods labeled `app: backend`.
* Apply ingress isolation to those Pods.
* Allow incoming TCP traffic on port `8080`.
* Allow that traffic from Pods labeled `app: frontend` in the same namespace.

Other incoming connections are denied for the selected Pods once ingress isolation is enabled, unless another applicable NetworkPolicy permits them.

# 🗁 NetworkPolicy Requirements

NetworkPolicy enforcement requires a networking implementation that supports the Kubernetes NetworkPolicy API.

Examples include:

* Calico.
* Cilium.
* Antrea.
* Other compatible CNI implementations.

A cluster may accept NetworkPolicy resources even when its network plugin does not enforce them.

In that situation, creating a policy does not necessarily restrict traffic.

Always verify the capabilities of the installed networking implementation.

# 🗁 NetworkPolicy Default Behavior

By default, Pods are not isolated for ingress or egress traffic by NetworkPolicies.

This means:

* Pods can generally receive traffic from other network sources.
* Pods can generally send traffic to other network destinations.
* Existing NetworkPolicies can introduce isolation for selected Pods.

NetworkPolicy isolation is directional.

A Pod can be isolated for ingress without being isolated for egress, or isolated for both.

For a connection to succeed, the applicable ingress and egress policies must permit the relevant traffic.

# 🗁 Creating an Ingress NetworkPolicy

An ingress policy controls incoming traffic to selected Pods.

Suppose an application contains:

* Frontend Pods.
* Backend Pods.
* Database Pods.

The backend should accept traffic only from frontend Pods on TCP port `8080`.

Create `backend-ingress-policy.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-ingress-policy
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

Apply the policy:

```bash
kubectl apply -f backend-ingress-policy.yaml
```

Inspect the policy:

```bash
kubectl get networkpolicies
```

Describe it:

```bash
kubectl describe networkpolicy backend-ingress-policy
```

The policy permits matching frontend Pods to access backend Pods on TCP port `8080`.

# 🗁 Understanding Ingress Rules

The following configuration contains an ingress rule:

```yaml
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

| Field | Description |
|---|---|
| `ingress` | Defines incoming traffic rules |
| `from` | Defines permitted traffic sources |
| `podSelector` | Selects source Pods |
| `namespaceSelector` | Selects source namespaces |
| `ipBlock` | Defines permitted source IP ranges |
| `ports` | Defines destination ports and protocols |

If multiple ingress rules exist, traffic matching any applicable rule is allowed.

# 🗁 Creating an Egress NetworkPolicy

An egress policy controls outgoing traffic from selected Pods.

For example, a backend application should communicate only with database Pods on TCP port `5432`.

Create `backend-egress-policy.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-egress-policy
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

Apply it:

```bash
kubectl apply -f backend-egress-policy.yaml
```

This policy isolates the selected backend Pods for egress and permits outgoing TCP connections to matching database Pods on port `5432`.

Other egress traffic is denied unless another applicable policy permits it.

# 🗁 Understanding Egress Rules

Important fields include:

| Field | Description |
|---|---|
| `egress` | Defines outgoing traffic rules |
| `to` | Defines permitted destinations |
| `podSelector` | Selects destination Pods |
| `namespaceSelector` | Selects destination namespaces |
| `ipBlock` | Defines destination IP ranges |
| `ports` | Defines destination ports and protocols |

Egress policies are especially useful for restricting unnecessary outbound connections and controlling access to external systems.

# 🗁 Combining Ingress and Egress Policies

A single NetworkPolicy can control both incoming and outgoing traffic.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-network-policy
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

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database
      ports:
        - protocol: TCP
          port: 5432
```

The policy establishes two restrictions:

* Frontend Pods can access backend Pods on TCP port `8080`.
* Backend Pods can access database Pods on TCP port `5432`.

Because ingress and egress isolation are independent, both directions must be permitted by the applicable policies for a connection to work.

# 🗁 Pod Selectors

Pod selectors identify workloads using labels.

Example:

```yaml
podSelector:
  matchLabels:
    app: backend
```

This selects Pods containing:

```yaml
labels:
  app: backend
```

Multiple label requirements can be combined:

```yaml
podSelector:
  matchLabels:
    app: backend
    environment: production
```

Both labels must match.

An empty selector selects all Pods in the NetworkPolicy's namespace:

```yaml
podSelector: {}
```

# 🗁 Namespace Selectors

A namespace selector identifies namespaces using labels.

Suppose a namespace has these labels:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: frontend
  labels:
    environment: production
```

A NetworkPolicy can allow traffic from Pods in namespaces labeled `environment: production`.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-production-namespaces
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
              environment: production
```

This permits traffic from all Pods in matching namespaces, subject to the configured ingress ports and other applicable policies.

# 🗁 Combining Pod and Namespace Selectors

Pod and namespace selectors can be combined to select Pods in a particular namespace.

Example:

```yaml
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            environment: production

        podSelector:
          matchLabels:
            app: frontend
```

This permits traffic from frontend Pods in namespaces labeled `environment: production`.

An important distinction exists between these two configurations:

```yaml
from:
  - namespaceSelector:
      matchLabels:
        environment: production
    podSelector:
      matchLabels:
        app: frontend
```

This selects Pods satisfying both selectors.

By contrast:

```yaml
from:
  - namespaceSelector:
      matchLabels:
        environment: production

  - podSelector:
      matchLabels:
        app: frontend
```

The two list entries are separate alternatives. This permits traffic from either matching namespaces or matching Pods in the policy's own namespace.

Understanding this distinction is essential when designing secure NetworkPolicies.

# 🗁 IP Blocks

NetworkPolicies can use `ipBlock` to allow or exclude IP address ranges.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-specific-network
spec:
  podSelector:
    matchLabels:
      app: backend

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

This allows incoming TCP traffic on port `8080` from the specified IP range.

The `except` field can exclude subranges:

```yaml
ipBlock:
  cidr: 192.168.0.0/16
  except:
    - 192.168.10.0/24
```

This permits addresses within `192.168.0.0/16`, excluding `192.168.10.0/24`.

IP-based policy behavior can be affected by NAT, routing, and the networking implementation. Verify which source addresses are visible to the policy enforcement point.

# 🗁 Port and Protocol Restrictions

NetworkPolicies support restrictions based on destination ports and protocols.

Supported protocols include:

* TCP.
* UDP.
* SCTP, where supported by the networking implementation.

Example:

```yaml
ports:
  - protocol: TCP
    port: 8080

  - protocol: UDP
    port: 5353
```

A port can also be referenced by name when the relevant Pod container port is named.

Example:

```yaml
ports:
  - protocol: TCP
    port: http
```

Named ports are useful when container ports are configured consistently through Kubernetes workload definitions.

# 🗁 Default Deny Ingress Policy

A default-deny ingress policy blocks incoming traffic to all Pods in the selected namespace.

Create:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}

  policyTypes:
    - Ingress
```

Apply it:

```bash
kubectl apply -f default-deny-ingress.yaml
```

The empty Pod selector selects every Pod in the policy's namespace.

Because ingress isolation is enabled and no ingress rules are defined, incoming connections are denied unless another applicable policy allows them.

This is a common foundation for zero-trust network segmentation.

# 🗁 Default Deny Egress Policy

A default-deny egress policy blocks outgoing traffic from all Pods in the namespace.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
spec:
  podSelector: {}

  policyTypes:
    - Egress
```

This isolates all selected Pods for egress.

If applications need DNS, database connectivity, or external API access, additional policies must explicitly permit those connections.

# 🗁 Default Deny Ingress and Egress

A namespace can be isolated in both directions.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}

  policyTypes:
    - Ingress
    - Egress
```

This policy denies ingress and egress traffic to all selected Pods unless other applicable policies allow it.

A default-deny strategy should be introduced carefully because it can interrupt DNS resolution, monitoring, application dependencies, and other required network communication.

# 🗁 Allowing DNS Traffic

When egress is restricted, Pods may lose access to cluster DNS.

Kubernetes applications commonly need DNS resolution to discover Services.

A typical DNS egress policy permits UDP and TCP traffic on port `53` to the cluster DNS Pods.

Example for a CoreDNS deployment labeled `k8s-app: kube-dns` in the `kube-system` namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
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

The namespace label shown is automatically applied by Kubernetes to namespaces.

The CoreDNS Pod labels must match the actual cluster deployment.

Some networking implementations perform DNS interception or use node-local DNS caching. In those environments, the policy may need to allow traffic to a different DNS endpoint.

# 🗁 NetworkPolicy Rule Evaluation

Kubernetes NetworkPolicies use additive allow rules.

This means:

* A connection is permitted if it matches at least one applicable policy rule.
* Multiple policies selecting the same Pod combine their allowed traffic.
* A policy does not explicitly override another policy by having a higher priority.
* Traffic not allowed by any applicable policy is denied when the Pod is isolated in that direction.

For a connection between two isolated Pods:

* The source Pod's egress policies must allow the outgoing connection.
* The destination Pod's ingress policies must allow the incoming connection.

```mermaid id="9m5l1p"
flowchart TD
    A["Source Pod"] --> B{"Egress Allowed?"}
    B -->|"No"| C["Connection Blocked"]
    B -->|"Yes"| D{"Destination Ingress Allowed?"}
    D -->|"No"| C
    D -->|"Yes"| E["Connection Permitted"]
```

NetworkPolicy rules are not a traditional ordered firewall rule list. There is no first-match or explicit deny-priority mechanism in the standard API.

# 🗁 Practical Microservices NetworkPolicy Example

Consider a three-tier application:

```text
Frontend
    |
    v
Backend API
    |
    v
Database
```

The desired communication rules are:

| Source | Destination | Port | Permission |
|---|---|---|---|
| Frontend | Backend | TCP 8080 | Allow |
| Backend | Database | TCP 5432 | Allow |
| Frontend | Database | TCP 5432 | Deny |
| External Pod | Backend | TCP 8080 | Deny |

Start by creating default-deny ingress policies for the backend and database.

**Backend ingress policy**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-ingress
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

**Database ingress policy**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-ingress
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

Apply the policies:

```bash
kubectl apply -f backend-ingress.yaml
kubectl apply -f database-ingress.yaml
```

The frontend can communicate with the backend, and the backend can communicate with the database.

However, the frontend cannot directly connect to the database because the database ingress policy does not permit it.

For stronger isolation, also configure egress policies for the frontend and backend workloads.

# 🗁 NetworkPolicy with Multiple Namespaces

NetworkPolicies can support communication between application tiers deployed in separate namespaces.

For example:

```text
frontend namespace
    |
    v
backend namespace
    |
    v
database namespace
```

The backend policy can permit traffic from a specific frontend namespace:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-namespace
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: api

  policyTypes:
    - Ingress

  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: frontend

          podSelector:
            matchLabels:
              app: frontend

      ports:
        - protocol: TCP
          port: 8080
```

This permits matching frontend Pods in the `frontend` namespace to access API Pods in the `backend` namespace on TCP port `8080`.

# 🗁 Managing NetworkPolicies

List policies in the current namespace:

```bash
kubectl get networkpolicies
```

List policies across all namespaces:

```bash
kubectl get networkpolicies -A
```

Inspect a specific policy:

```bash
kubectl describe networkpolicy backend-ingress-policy
```

Display its YAML:

```bash
kubectl get networkpolicy backend-ingress-policy -o yaml
```

Delete a policy:

```bash
kubectl delete networkpolicy backend-ingress-policy
```

Inspect Pod labels:

```bash
kubectl get pods --show-labels
```

Inspect namespace labels:

```bash
kubectl get namespaces --show-labels
```

These commands are useful for verifying whether policy selectors match the intended resources.

# 🗁 Testing NetworkPolicies

Testing should verify both allowed and denied traffic.

Create temporary Pods for testing:

```bash
kubectl run frontend-test \
  --image=curlimages/curl \
  --labels=app=frontend \
  -- sleep 3600
```

```bash
kubectl run external-test \
  --image=curlimages/curl \
  --labels=app=external \
  -- sleep 3600
```

Test an allowed connection:

```bash
kubectl exec frontend-test -- \
  curl --connect-timeout 5 \
  http://backend-service:8080
```

Test a connection from an unapproved Pod:

```bash
kubectl exec external-test -- \
  curl --connect-timeout 5 \
  http://backend-service:8080
```

The first connection should be permitted when the Service routes to the selected backend and all other applicable policies allow it.

The second should be blocked by the backend ingress policy if no other applicable policy permits it.

A connection timeout alone does not prove that NetworkPolicy enforcement is working. Check the CNI implementation, backend health, DNS, and network path.

Delete the temporary Pods:

```bash
kubectl delete pod frontend-test external-test
```

# 🗁 NetworkPolicy Troubleshooting

If a NetworkPolicy blocks legitimate communication, investigate the following.

**1. Verify policy existence**

```bash
kubectl get networkpolicies -A
```

**2. Inspect policy selectors**

```bash
kubectl describe networkpolicy POLICY_NAME
```

Ensure the selected labels match the intended Pods.

**3. Verify Pod labels**

```bash
kubectl get pods --show-labels
```

**4. Verify namespace labels**

```bash
kubectl get namespaces --show-labels
```

**5. Check ingress and egress directions**

Confirm that both source and destination traffic rules permit the connection where isolation applies.

**6. Verify destination ports**

Ensure that the policy uses the correct destination port and protocol.

**7. Check DNS permissions**

If Service names do not resolve, verify that egress policies permit DNS traffic.

**8. Verify CNI support**

Confirm that the installed network plugin supports and enforces Kubernetes NetworkPolicies.

**9. Inspect CNI logs**

Review the networking implementation's logs and policy diagnostics.

**10. Test the connection**

Use tools such as `curl`, `nc`, or `nslookup` from a controlled test Pod.

# 🗁 NetworkPolicy Limitations

Kubernetes NetworkPolicy has several limitations:

* It primarily controls Layer 3 and Layer 4 traffic.
* Standard NetworkPolicy does not provide HTTP URL path filtering.
* Standard NetworkPolicy does not provide hostname-based egress policies.
* It does not define explicit ordered deny rules.
* It does not replace application authentication or authorization.
* Enforcement depends on CNI support.
* Behavior involving NAT and external traffic can vary between implementations.
* Standard NetworkPolicy does not provide a universal logging or observability interface.

Some networking platforms provide extended policy resources with additional capabilities, but those extensions are implementation-specific.

# 🗁 NetworkPolicy Best Practices

* Begin with a documented network communication model.
* Use default-deny policies for sensitive namespaces where appropriate.
* Explicitly allow required ingress and egress traffic.
* Use meaningful labels and consistent naming conventions.
* Prefer namespace and Pod selectors over broad IP ranges for internal workloads.
* Permit DNS traffic when egress isolation is enabled.
* Test policies before applying them to production workloads.
* Verify CNI enforcement rather than assuming policies are active.
* Review policies whenever application dependencies change.
* Avoid unnecessarily broad access rules.
* Monitor connectivity failures after policy changes.
* Combine NetworkPolicies with application-level authentication and authorization.

# 🗁 Key Takeaways

* NetworkPolicy controls ingress and egress traffic for selected Pods.
* NetworkPolicies use Pod selectors, namespace selectors, and IP blocks to identify traffic sources and destinations.
* Ingress and egress isolation are independent.
* Rules are additive rather than priority-based.
* Both source egress and destination ingress policies must permit a connection when both Pods are isolated.
* Default-deny policies are useful for implementing network segmentation.
* DNS access must be considered when restricting egress traffic.
* NetworkPolicy enforcement requires a compatible networking implementation.
* NetworkPolicies provide network-level controls but do not replace application security.
