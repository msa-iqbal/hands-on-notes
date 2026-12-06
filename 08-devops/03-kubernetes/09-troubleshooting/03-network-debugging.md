# Kubernetes Network Debugging

Kubernetes networking enables communication between Pods, Services, Nodes, and external systems. A properly configured network allows applications to communicate reliably regardless of where their Pods are scheduled.

Network debugging involves identifying connectivity failures, DNS problems, routing issues, CNI plugin errors, NetworkPolicy restrictions, and problems with external access.

This document covers Kubernetes network architecture, diagnostic commands, Pod-to-Pod communication, Service connectivity, DNS troubleshooting, network policies, and practical debugging workflows.

# 🗁 Understanding Kubernetes Networking

Kubernetes networking follows several fundamental principles:

* Every Pod receives its own IP address.
* Containers within the same Pod share a network namespace and can communicate through localhost.
* Pods can communicate with other Pods without requiring network address translation between their Pod IPs.
* Nodes can communicate with Pods through the cluster networking implementation.
* Services provide stable virtual endpoints for accessing groups of Pods.
* Network plugins implement Pod networking and may provide additional networking capabilities.

The exact implementation depends on the cluster's Container Network Interface (CNI) plugin and networking architecture.

# 🗁 Kubernetes Network Architecture

A typical Kubernetes cluster contains multiple networking layers.

```mermaid id="m7v2q1"
flowchart TD
    A["External Client"] --> B["Ingress or LoadBalancer"]
    B --> C["Kubernetes Service"]
    C --> D["Service Dataplane"]
    D --> E["Pod Network"]
    E --> F["Pod A"]
    E --> G["Pod B"]
    E --> H["Pod C"]
    F --> I["Application"]
    G --> J["Application"]
    H --> K["Application"]
    L["CoreDNS"] --> E
    M["CNI Plugin"] --> E
```

Important networking components:

| Component | Responsibility |
|---|---|
| Pod network | Provides connectivity between Pods |
| CNI plugin | Configures container networking |
| Service | Provides stable virtual network endpoints |
| Service dataplane | Routes traffic to Service backends |
| CoreDNS | Resolves Kubernetes DNS names |
| NetworkPolicy | Controls permitted Pod traffic |
| Ingress controller | Manages HTTP and HTTPS access |
| Load balancer | Exposes applications externally |

# 🗁 Understanding the CNI Plugin

The Container Network Interface (CNI) is a specification and plugin ecosystem used to configure container networking.

Kubernetes relies on a container runtime and networking implementation to establish Pod connectivity.

Common CNI implementations include:

* <Entity value="Calico" category="software" disambig="Kubernetes networking and network security plugin"/>.
* <Entity value="Cilium" category="software" disambig="eBPF-based Kubernetes networking and security platform"/>.
* <Entity value="Flannel" category="software" disambig="Kubernetes network fabric"/>.
* <Entity value="Weave Net" category="software" disambig="Container networking plugin"/>.
* <Entity value="Antrea" category="software" disambig="Kubernetes networking and security solution"/>.

CNI implementations may provide:

* Pod IP allocation.
* Virtual network interfaces.
* Pod-to-Pod routing.
* Overlay networking.
* NetworkPolicy enforcement.
* Network observability.
* Advanced routing and encryption.

A CNI failure can prevent Pods from starting or communicating with other workloads.

# 🗁 Identifying the Network Plugin

Inspect the cluster's nodes:

```bash
kubectl get nodes -o wide
```

Inspect networking-related Pods:

```bash
kubectl get pods -n kube-system
```

Search for common networking components:

```bash
kubectl get pods -n kube-system | grep -E \
  'calico|cilium|flannel|weave|antrea'
```

Inspect DaemonSets:

```bash
kubectl get daemonsets -n kube-system
```

Inspect the kubelet configuration and container runtime logs when investigating node-level CNI failures.

The networking plugin may be installed in a different namespace or managed externally, so the absence of a familiar name does not prove that no CNI is installed.

# 🗁 Listing Pod IP Addresses

Pod IP addresses are useful when diagnosing direct connectivity.

List Pods with their IP addresses:

```bash
kubectl get pods -o wide
```

List Pods across namespaces:

```bash
kubectl get pods -A -o wide
```

Display only Pod names and IP addresses:

```bash
kubectl get pods \
  -o custom-columns=NAME:.metadata.name,IP:.status.podIP,NODE:.spec.nodeName
```

Inspect a specific Pod:

```bash
kubectl get pod web-app \
  -o jsonpath='{.status.podIP}'
```

Inspect the Pod's assigned node:

```bash
kubectl get pod web-app \
  -o jsonpath='{.spec.nodeName}'
```

These details help determine whether a connectivity problem is isolated to a Pod, node, or broader network path.

# 🗁 Testing Pod-to-Pod Connectivity

Pods should be able to communicate across the cluster according to the networking implementation and any applicable network policies.

Get the destination Pod IP:

```bash
kubectl get pod api-server -o wide
```

Open a debugging shell:

```bash
kubectl run network-debug \
  --image=nicolaka/netshoot \
  --restart=Never \
  --rm -it \
  -- bash
```

From the debugging Pod, test connectivity:

```bash
ping 10.244.1.15
```

Test a TCP port:

```bash
nc -vz 10.244.1.15 8080
```

Test HTTP:

```bash
curl -v http://10.244.1.15:8080
```

Interpret the results carefully:

| Result | Possible Meaning |
|---|---|
| Successful connection | Network path and application port are reachable |
| Connection refused | Destination is reachable but no process accepts the connection, or a device actively rejects it |
| Connection timeout | Traffic may be dropped, routed incorrectly, or blocked |
| DNS failure | Name resolution problem rather than necessarily an IP routing problem |
| No route to host | Routing or network configuration problem |

A successful ping does not guarantee that an application port is reachable.

# 🗁 Testing Container-to-Container Communication

Containers inside the same Pod share a network namespace.

They can communicate through localhost.

For example, if one container listens on port `8080`, another container in the same Pod can connect using:

```bash
curl http://localhost:8080
```

Inspect the Pod's containers:

```bash
kubectl get pod web-app \
  -o jsonpath='{.spec.containers[*].name}'
```

Inspect a particular container:

```bash
kubectl exec web-app \
  -c application \
  -- sh
```

Container-to-container communication within a Pod does not require a Kubernetes Service.

However, containers must coordinate their port usage because they share the same network namespace.

# 🗁 Testing Node-to-Pod Connectivity

A worker node communicates with Pods through the cluster's networking implementation.

Identify the node hosting a Pod:

```bash
kubectl get pod web-app -o wide
```

Inspect node addresses:

```bash
kubectl get nodes -o wide
```

Inspect the node:

```bash
kubectl describe node worker-01
```

From an authorized node shell, inspect routing:

```bash
ip route
```

Inspect network interfaces:

```bash
ip addr
```

Inspect listening sockets:

```bash
ss -lntup
```

The exact routing and interface layout depends on the CNI plugin. Avoid assuming that every cluster uses the same Pod CIDR, bridge, or routing model.

# 🗁 Understanding Pod CIDR and Service CIDR

Kubernetes commonly uses separate IP address ranges for Pods and Services.

| Network Range | Purpose |
|---|---|
| Pod CIDR | Allocates IP addresses to Pods |
| Service CIDR | Allocates virtual IP addresses to Services |
| Node network | Provides addresses for worker and control-plane nodes |

Inspect node Pod CIDRs:

```bash
kubectl get nodes \
  -o custom-columns=NAME:.metadata.name,POD-CIDR:.spec.podCIDR
```

Inspect cluster configuration through the control-plane and networking implementation.

Service CIDR information is commonly defined during cluster initialization and may not be directly exposed through a standard Kubernetes API resource.

Overlapping address ranges can cause routing conflicts when Pod, Service, and external networks use incompatible IP ranges.

# 🗁 Debugging DNS Resolution

Kubernetes provides DNS-based discovery for Services and Pods.

Common DNS names include:

```text
SERVICE.NAMESPACE.svc.cluster.local
```

Example:

```text
api-service.production.svc.cluster.local
```

Test DNS resolution from a debugging Pod:

```bash
nslookup kubernetes.default
```

Resolve a Service:

```bash
nslookup api-service.production.svc.cluster.local
```

Test DNS using `dig`:

```bash
dig api-service.production.svc.cluster.local
```

Inspect the DNS configuration:

```bash
kubectl exec web-app -- cat /etc/resolv.conf
```

Check:

* Nameserver address.
* Search domains.
* DNS options.
* Service name.
* Namespace.
* CoreDNS availability.

# 🗁 Debugging CoreDNS Connectivity

CoreDNS handles DNS queries from Pods.

Inspect CoreDNS Pods:

```bash
kubectl get pods -n kube-system \
  -l k8s-app=kube-dns
```

Inspect the DNS Service:

```bash
kubectl get service kube-dns \
  -n kube-system
```

Inspect its EndpointSlices:

```bash
kubectl get endpointslices \
  -n kube-system \
  -l kubernetes.io/service-name=kube-dns
```

Inspect CoreDNS logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns
```

Inspect its configuration:

```bash
kubectl get configmap coredns \
  -n kube-system \
  -o yaml
```

Potential problems include:

* CoreDNS Pods are unavailable.
* DNS Service has no eligible endpoints.
* NetworkPolicies block DNS traffic.
* CoreDNS configuration is incorrect.
* Upstream DNS servers are unreachable.
* Node-level networking problems prevent DNS connectivity.

# 🗁 Understanding DNS Protocols

DNS primarily uses UDP port `53` for ordinary queries and can use TCP port `53` when required.

DNS troubleshooting should consider both protocols.

Test UDP DNS:

```bash
dig @10.96.0.10 kubernetes.default
```

Test TCP DNS:

```bash
dig +tcp @10.96.0.10 kubernetes.default
```

Replace the example address with the actual cluster DNS Service IP.

If UDP works but TCP fails, investigate network filtering and routing rules affecting TCP port `53`.

# 🗁 Debugging NetworkPolicy

NetworkPolicies define rules controlling ingress and egress traffic for selected Pods.

List policies:

```bash
kubectl get networkpolicies -A
```

Inspect a policy:

```bash
kubectl describe networkpolicy web-policy \
  -n production
```

Inspect the YAML:

```bash
kubectl get networkpolicy web-policy \
  -n production \
  -o yaml
```

Important fields:

| Field | Purpose |
|---|---|
| `podSelector` | Selects target Pods |
| `policyTypes` | Defines ingress and egress isolation |
| `ingress` | Controls incoming traffic |
| `egress` | Controls outgoing traffic |
| `from` | Defines permitted traffic sources |
| `to` | Defines permitted traffic destinations |
| `ports` | Defines permitted ports and protocols |

NetworkPolicies are additive: traffic is allowed when it matches an applicable allow rule, subject to the isolation rules applying to the selected Pod.

A policy has no effect unless the cluster's networking implementation supports and enforces NetworkPolicy.

# 🗁 Debugging Ingress Networking

Ingress provides HTTP and HTTPS routing from outside the cluster to Services.

Inspect Ingress resources:

```bash
kubectl get ingress -A
```

Inspect a specific Ingress:

```bash
kubectl describe ingress web-ingress
```

Inspect its configuration:

```bash
kubectl get ingress web-ingress -o yaml
```

Inspect the Ingress controller:

```bash
kubectl get pods -A | grep ingress
```

Inspect controller logs:

```bash
kubectl logs -n ingress-nginx \
  deployment/ingress-nginx-controller
```

Common problems include:

* Incorrect hostname.
* Incorrect Ingress path.
* Incorrect backend Service.
* Incorrect Service port.
* Missing Ingress controller.
* TLS certificate problems.
* DNS pointing to the wrong external address.

An Ingress resource alone does not implement routing. A compatible Ingress controller must process it.

# 🗁 Debugging External Connectivity

Applications may be unreachable from outside the cluster even when internal communication works.

Inspect the external exposure mechanism:

```bash
kubectl get services -A
```

Inspect LoadBalancer Services:

```bash
kubectl get services \
  --all-namespaces \
  --field-selector spec.type=LoadBalancer
```

Inspect Ingress resources:

```bash
kubectl get ingress -A
```

Test external DNS:

```bash
nslookup example.com
```

Test an external endpoint:

```bash
curl -v https://example.com
```

Investigate:

* External DNS records.
* Firewall rules.
* Cloud security groups.
* Load-balancer health checks.
* Ingress controller configuration.
* TLS termination.
* Routing between cluster and external networks.

# 🗁 Debugging Network Connections

The `ss` command displays socket information.

Inspect listening TCP and UDP sockets:

```bash
ss -lntup
```

Inspect established TCP connections:

```bash
ss -tn state established
```

Inspect connections involving port `8080`:

```bash
ss -tnlp | grep ':8080'
```

Use `netstat` when available:

```bash
netstat -tulnp
```

These commands help identify whether an application is listening on the expected port and whether connections are established.

# 🗁 Debugging Routes

Routing determines how packets travel between network destinations.

Inspect routes:

```bash
ip route
```

Inspect a particular destination:

```bash
ip route get 10.244.1.15
```

Inspect network interfaces:

```bash
ip addr show
```

Inspect neighbor information:

```bash
ip neigh
```

Investigate:

* Missing routes.
* Incorrect next-hop addresses.
* Overlapping network ranges.
* Incorrect interface configuration.
* Node-to-node connectivity.
* CNI routing failures.

Route inspection is especially useful when Pods on different nodes cannot communicate.

# 🗁 Debugging Packet Loss

Packet loss can cause intermittent connections, timeouts, and application failures.

Test connectivity:

```bash
ping -c 10 10.244.1.15
```

Trace the network path:

```bash
traceroute 10.244.1.15
```

Use TCP traceroute when UDP or ICMP filtering interferes with ordinary tracing:

```bash
traceroute -T -p 8080 10.244.1.15
```

Inspect interface counters:

```bash
ip -s link
```

Inspect system networking statistics:

```bash
nstat
```

Potential causes include:

* Congested network links.
* Faulty network interfaces.
* Incorrect MTU.
* Routing instability.
* Firewall filtering.
* Overlay tunnel problems.
* Node resource exhaustion.

# 🗁 Debugging MTU Problems

Maximum Transmission Unit (MTU) determines the largest packet size that can be transmitted over a network interface without fragmentation at that layer.

MTU mismatches can cause:

* Large packet failures.
* Intermittent application timeouts.
* Failed TLS connections.
* Problems with overlay networking.
* Poor network performance.

Inspect interface MTU:

```bash
ip link show
```

Test packet sizes where ICMP is permitted:

```bash
ping -M do -s 1400 10.244.1.15
```

The `-M do` option requests that the packet not be fragmented on Linux.

For IPv4, the ICMP payload size must account for IP and ICMP headers when comparing the packet size with the interface MTU.

Check:

* Node interface MTU.
* CNI interface MTU.
* Overlay tunnel overhead.
* Physical network MTU.
* Cloud network constraints.

# 🗁 Debugging CNI Failures

CNI problems can prevent Kubernetes from creating Pod network interfaces.

Common symptoms include:

* Pods stuck in `ContainerCreating`.
* Sandbox creation failures.
* Network setup errors.
* Missing Pod IP addresses.
* Pod-to-Pod communication failures.

Inspect Pod events:

```bash
kubectl describe pod web-app
```

Inspect CNI-related Pods:

```bash
kubectl get pods -n kube-system
```

Inspect networking DaemonSets:

```bash
kubectl get daemonsets -n kube-system
```

Inspect node conditions:

```bash
kubectl describe node worker-01
```

Inspect container runtime and kubelet logs on the affected node using the operating system's service manager.

For example:

```bash
journalctl -u kubelet -n 100 --no-pager
```

```bash
journalctl -u containerd -n 100 --no-pager
```

Also inspect the networking plugin's logs and configuration.

# 🗁 Debugging Network Problems Across Nodes

Pod-to-Pod connectivity can fail only when the source and destination Pods are on different nodes.

Identify Pod placement:

```bash
kubectl get pods -o wide
```

Identify node addresses:

```bash
kubectl get nodes -o wide
```

Test connectivity between nodes using an authorized node shell:

```bash
ping NODE_IP
```

Inspect node routes:

```bash
ip route
```

Inspect networking plugin Pods:

```bash
kubectl get pods -n kube-system -o wide
```

Investigate:

* Node firewall rules.
* Overlay tunnel ports.
* Routing configuration.
* CNI health.
* Cloud network security rules.
* Pod CIDR allocation.
* Network interface failures.

The required firewall ports depend on the CNI implementation and its operating mode.

# 🗁 Debugging Network Performance

Network performance problems may affect application latency and throughput.

Useful diagnostic commands include:

```bash
kubectl top nodes
```

```bash
kubectl top pods -A
```

Inspect TCP socket statistics:

```bash
ss -s
```

Inspect interface counters:

```bash
ip -s link
```

Measure bandwidth between authorized endpoints using a tool such as `iperf3`.

Start a server:

```bash
iperf3 -s
```

Run a client:

```bash
iperf3 -c SERVER_IP
```

Investigate:

* Network congestion.
* Packet retransmissions.
* CPU saturation.
* Interface errors.
* MTU mismatch.
* Overlay encapsulation overhead.
* Application connection limits.

# 🗁 Debugging with tcpdump

`tcpdump` captures and analyzes network packets.

Capture traffic on an interface:

```bash
tcpdump -i eth0
```

Capture traffic on a specific port:

```bash
tcpdump -i eth0 port 8080
```

Capture DNS traffic:

```bash
tcpdump -i eth0 port 53
```

Capture traffic from a specific IP:

```bash
tcpdump -i eth0 host 10.244.1.15
```

Capture packets and save them to a file:

```bash
tcpdump -i eth0 -w network-debug.pcap
```

Read a capture file:

```bash
tcpdump -r network-debug.pcap
```

Packet captures may contain sensitive application data, so restrict access and protect captured files.

# 🗁 Debugging with Ephemeral Containers

Ephemeral containers allow temporary diagnostic tools to run in an existing Pod.

Example:

```bash
kubectl debug -it web-app \
  --image=nicolaka/netshoot \
  --target=application
```

Useful tools may include:

* `curl`
* `wget`
* `ping`
* `traceroute`
* `dig`
* `nslookup`
* `tcpdump`
* `ss`
* `ip`
* `nc`

Ephemeral containers are especially useful when application images are minimal or distroless.

Their effectiveness depends on the cluster version, runtime support, and the debugging target's configuration.

# 🗁 Understanding Network Debugging Tools

| Tool | Purpose |
|---|---|
| `ping` | Tests ICMP reachability |
| `curl` | Tests HTTP and other supported protocols |
| `wget` | Retrieves network resources |
| `nc` | Tests TCP and UDP connectivity |
| `nslookup` | Performs DNS queries |
| `dig` | Provides detailed DNS diagnostics |
| `traceroute` | Investigates network paths |
| `ip` | Inspects network interfaces and routes |
| `ss` | Inspects sockets |
| `tcpdump` | Captures network packets |
| `iperf3` | Measures network throughput |
| `mtr` | Combines path tracing and packet-loss analysis |

# 🗁 Practical Lab: Debug Pod-to-Pod Connectivity

Create two Deployments:

```bash
kubectl create deployment web-app \
  --image=nginx:1.28

kubectl create deployment client-app \
  --image=busybox:1.36 \
  -- /bin/sh -c "sleep 3600"
```

Inspect Pods:

```bash
kubectl get pods -o wide
```

Get the web application Pod IP:

```bash
kubectl get pods -l app=web-app \
  -o wide
```

Open a shell inside the client:

```bash
kubectl exec -it \
  deployment/client-app \
  -- sh
```

Test connectivity:

```bash
wget -qO- http://WEB_POD_IP
```

Replace `WEB_POD_IP` with the actual address.

If connectivity succeeds, the client can reach the web application directly.

If it fails, investigate:

* Pod readiness.
* Application listening port.
* Pod IP addresses.
* NetworkPolicy restrictions.
* CNI networking.

Clean up:

```bash
kubectl delete deployment web-app client-app
```

# 🗁 Practical Lab: Debug DNS and Service Connectivity

Create a Deployment:

```bash
kubectl create deployment api-server \
  --image=nginx:1.28
```

Expose it:

```bash
kubectl expose deployment api-server \
  --name=api-service \
  --port=80
```

Create a debugging Pod:

```bash
kubectl run network-debug \
  --image=nicolaka/netshoot \
  --restart=Never \
  -- sleep 3600
```

Wait for it to become ready:

```bash
kubectl wait \
  --for=condition=Ready \
  pod/network-debug \
  --timeout=120s
```

Test DNS:

```bash
kubectl exec network-debug -- \
  nslookup api-service
```

Test HTTP:

```bash
kubectl exec network-debug -- \
  curl -v http://api-service
```

Inspect Service endpoints:

```bash
kubectl get endpoints api-service
```

Clean up:

```bash
kubectl delete pod network-debug
kubectl delete service api-service
kubectl delete deployment api-server
```

# 🗁 Practical Lab: Inspect NetworkPolicies

Create a namespace:

```bash
kubectl create namespace network-lab
```

Create a web application:

```bash
kubectl create deployment web-app \
  --image=nginx:1.28 \
  -n network-lab
```

Expose it:

```bash
kubectl expose deployment web-app \
  --port=80 \
  -n network-lab
```

Create a temporary client:

```bash
kubectl run client \
  --image=curlimages/curl \
  --restart=Never \
  --namespace network-lab \
  -- sleep 3600
```

Wait for the client:

```bash
kubectl wait \
  --for=condition=Ready \
  pod/client \
  -n network-lab \
  --timeout=120s
```

Test connectivity:

```bash
kubectl exec client -n network-lab -- \
  curl -m 5 -v http://web-app
```

Create a default-deny ingress policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: deny-ingress
  namespace: network-lab

spec:
  podSelector: {}

  policyTypes:
    - Ingress
```

Save it as `deny-ingress.yaml`.

Apply it:

```bash
kubectl apply -f deny-ingress.yaml
```

Test connectivity again:

```bash
kubectl exec client -n network-lab -- \
  curl -m 5 -v http://web-app
```

If the CNI enforces NetworkPolicy, the request should be blocked by the ingress policy.

Inspect the policy:

```bash
kubectl describe networkpolicy deny-ingress \
  -n network-lab
```

Clean up:

```bash
kubectl delete namespace network-lab
```

# 🗁 Kubernetes Network Debugging Checklist

Use this checklist when investigating a network failure:

* [ ] Confirm that the affected Pods are running and ready.
* [ ] Inspect Pod IP addresses.
* [ ] Verify the source and destination namespaces.
* [ ] Test direct Pod IP connectivity.
* [ ] Verify the application listening port.
* [ ] Check Service selectors and EndpointSlices.
* [ ] Test Service DNS resolution.
* [ ] Inspect CoreDNS health and logs.
* [ ] Review NetworkPolicies.
* [ ] Inspect CNI plugin health.
* [ ] Check node routes and network interfaces.
* [ ] Verify node-to-node connectivity.
* [ ] Inspect firewall and security-group rules.
* [ ] Check MTU and packet loss when appropriate.
* [ ] Inspect ingress and external load-balancer configuration.
* [ ] Verify connectivity after applying the corrective action.

# 🗁 Common Kubernetes Network Problems

| Problem | Possible Cause | Diagnostic Approach |
|---|---|---|
| Pod cannot reach another Pod | CNI, routing, or NetworkPolicy issue | Test Pod IP connectivity |
| Service is unreachable | Selector, endpoint, or port mismatch | Inspect Service and EndpointSlices |
| DNS resolution fails | CoreDNS or DNS configuration | Test with `nslookup` and inspect CoreDNS |
| Cross-node communication fails | Firewall, overlay, or routing problem | Inspect node routes and CNI logs |
| External access fails | Ingress, load balancer, firewall, or DNS issue | Inspect external exposure configuration |
| Intermittent timeouts | Packet loss or network congestion | Use `mtr`, `ping`, and `iperf3` |
| Large requests fail | MTU mismatch | Inspect interface MTU |
| Pod has no IP address | CNI or IP allocation problem | Inspect Pod events and CNI logs |
| DNS works but application fails | Wrong port or application issue | Test TCP and HTTP connectivity |
| NetworkPolicy blocks traffic | Missing ingress or egress allowance | Inspect policy selectors and rules |

# 🗁 Network Debugging Best Practices

* Understand the cluster's CNI implementation before investigating low-level networking.
* Separate DNS, routing, Service discovery, and application-layer problems.
* Test direct Pod IP connectivity before testing higher-level endpoints.
* Verify both TCP connectivity and application responses.
* Inspect EndpointSlices when Service traffic fails.
* Check CoreDNS availability and DNS configuration.
* Review NetworkPolicies and their selectors.
* Investigate node-to-node connectivity when cross-node communication fails.
* Check MTU when large packets or tunneled networking behave unexpectedly.
* Use packet captures only when simpler diagnostics are insufficient.
* Protect sensitive information contained in packet captures.
* Avoid changing production routing or firewall rules without understanding their impact.
* Document the root cause and the corrective action.

# 🗁 Key Takeaways

* Kubernetes networking connects Pods, Services, Nodes, and external systems.
* CNI plugins provide the underlying Pod networking implementation.
* Every Pod receives an IP address.
* Pod-to-Pod communication should work across the cluster according to the networking implementation and policies.
* Services provide stable endpoints for application discovery and traffic routing.
* CoreDNS resolves Kubernetes Service names.
* NetworkPolicies control permitted Pod traffic when supported by the networking implementation.
* Routing, MTU, firewall, and packet-loss problems can affect application connectivity.
* `kubectl`, `ip`, `ss`, `curl`, `dig`, `tcpdump`, and `traceroute` are useful diagnostic tools.
* Effective network debugging isolates the failing layer before applying corrective changes.
