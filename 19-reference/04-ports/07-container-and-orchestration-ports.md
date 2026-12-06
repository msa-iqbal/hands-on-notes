# Container and Orchestration Ports

Container platforms and orchestration systems use network ports to enable communication between container runtimes, management APIs, cluster nodes, control planes, service endpoints, and monitoring components.

Understanding these ports is essential when configuring firewalls, deploying containerized applications, troubleshooting cluster connectivity, and securing infrastructure.

This reference covers commonly used ports for Docker, Kubernetes, container registries, container networking, and supporting orchestration technologies.

# 🗁 Container and Orchestration Ports Overview

| Platform / Service | Port | Transport | Purpose |
|---|---:|---|---|
| Docker Engine API | 2375 | TCP | Unencrypted remote Docker API |
| Docker Engine API TLS | 2376 | TCP | TLS-protected remote Docker API |
| Docker Swarm Management | 2377 | TCP | Swarm cluster management |
| Docker Swarm Communication | 7946 | TCP/UDP | Node discovery and communication |
| Docker Swarm Overlay Network | 4789 | UDP | VXLAN overlay network traffic |
| Kubernetes API Server | 6443 | TCP | Kubernetes API access |
| Kubernetes etcd Client | 2379 | TCP | etcd client communication |
| Kubernetes etcd Peer | 2380 | TCP | etcd peer communication |
| Kubernetes Kubelet API | 10250 | TCP | Kubelet API |
| Kubernetes Scheduler | 10259 | TCP | Scheduler secure health and metrics endpoint |
| Kubernetes Controller Manager | 10257 | TCP | Controller Manager secure health and metrics endpoint |
| Kubernetes NodePort | 30000–32767 | TCP/UDP | Default Kubernetes NodePort range |
| Kube-proxy Health | 10256 | TCP | Kube-proxy health endpoint |
| CoreDNS | 53 | TCP/UDP | Cluster DNS |
| Kubernetes Metrics Server | 10250 | TCP | Metrics collection through kubelet API |
| Prometheus | 9090 | TCP | Metrics collection and querying |
| Grafana | 3000 | TCP | Monitoring dashboards |
| Harbor Registry | 80 / 443 | TCP | Container registry HTTP/HTTPS access |
| Container Registry | 5000 | TCP | Common private registry port |
| Containerd gRPC | 1338 | TCP / Unix socket | Containerd API when configured on TCP |
| CRI-O API | 50051 | TCP / Unix socket | CRI-O API when configured on TCP |
| CNI Plugin Communication | Varies | TCP/UDP | Container networking, depending on plugin |

Port assignments may vary by distribution, cluster configuration, container runtime, CNI plugin, and deployment method. Some components communicate through Unix domain sockets rather than network ports.

# 🗁 Docker Engine Ports

Docker uses network ports for remote API access and communication between Docker Swarm nodes.

| Port | Transport | Purpose |
|---:|---|---|
| 2375 | TCP | Docker Engine API without TLS |
| 2376 | TCP | Docker Engine API with TLS |
| 2377 | TCP | Docker Swarm management |
| 7946 | TCP/UDP | Swarm node discovery and communication |
| 4789 | UDP | Swarm overlay network traffic |

# 🗁 Docker Engine API

Docker Engine exposes an API that allows clients to manage containers, images, networks, volumes, and other Docker resources.

| Port | Transport | Description |
|---:|---|---|
| 2375 | TCP | Unencrypted Docker API |
| 2376 | TCP | TLS-protected Docker API |

**Important security distinction:**

* Port 2375 commonly represents an unencrypted Docker API endpoint.
* Port 2376 commonly represents a TLS-protected Docker API endpoint.
* Docker installations normally use a local Unix socket instead of exposing the API over TCP.
* Exposing the Docker API without strong access controls can provide extensive control over the host.

**Check Docker daemon configuration:**

```bash
# Check Docker service status
sudo systemctl status docker

# Inspect Docker daemon command-line arguments
ps aux | grep '[d]ockerd'

# Inspect Docker daemon configuration
sudo cat /etc/docker/daemon.json

# Check whether Docker listens on TCP ports
sudo ss -tlnp | grep -E ':2375|:2376'
```

**Example secure remote API configuration:**

A TLS-enabled Docker daemon can be configured to listen on a protected TCP endpoint.

Example configuration structure:

```json
{
  "hosts": [
    "unix:///var/run/docker.sock",
    "tcp://192.0.2.10:2376"
  ],
  "tls": true,
  "tlsverify": true,
  "tlscacert": "/etc/docker/certs/ca.pem",
  "tlscert": "/etc/docker/certs/server-cert.pem",
  "tlskey": "/etc/docker/certs/server-key.pem"
}
```

The certificates must be correctly issued and configured. If the Docker service already specifies `-H` or `--host` through its systemd configuration, check for conflicts before changing `daemon.json`.

**Security recommendations:**

* Prefer the local Unix socket for local administration.
* Use TLS mutual authentication for remote Docker API access.
* Restrict remote access to trusted management networks.
* Never expose an unrestricted Docker API endpoint to the public internet.
* Protect Docker client certificates and private keys.

# 🗁 Docker Swarm Ports

Docker Swarm provides native clustering and service orchestration for Docker Engine.

| Port | Transport | Purpose |
|---:|---|---|
| 2377 | TCP | Cluster management and control-plane communication |
| 7946 | TCP | Node communication and discovery |
| 7946 | UDP | Node communication and discovery |
| 4789 | UDP | Overlay network data traffic |

**Port descriptions:**

* `2377/TCP`: Used by manager nodes for cluster management.
* `7946/TCP`: Used for communication between Swarm nodes.
* `7946/UDP`: Used for node discovery and related communication.
* `4789/UDP`: Used for VXLAN-based overlay network traffic.

**Swarm firewall requirements:**

| Source | Destination | Port | Transport |
|---|---|---:|---|
| Swarm nodes | Manager nodes | 2377 | TCP |
| Swarm nodes | Swarm nodes | 7946 | TCP/UDP |
| Swarm nodes | Swarm nodes | 4789 | UDP |

**Example commands:**

```bash
# Initialize a Swarm cluster
docker swarm init

# Display Swarm node information
docker info

# List cluster nodes
docker node ls

# Join a worker node using a join token
docker swarm join \
  --token <worker-token> \
  192.0.2.10:2377

# Check running services
docker service ls
```

Restrict Swarm communication ports to the cluster's trusted node network.

# 🗁 Kubernetes Ports

Kubernetes uses several ports for communication between control-plane components, worker nodes, API clients, and cluster services.

# 🗁 Kubernetes Control Plane Ports

| Port | Transport | Component | Purpose |
|---:|---|---|---|
| 6443 | TCP | kube-apiserver | Kubernetes API |
| 2379 | TCP | etcd | etcd client requests |
| 2380 | TCP | etcd | etcd peer communication |
| 10257 | TCP | kube-controller-manager | Secure health and metrics endpoint |
| 10259 | TCP | kube-scheduler | Secure health and metrics endpoint |

**Port descriptions:**

* `6443/TCP`: Main Kubernetes API server port in common kubeadm configurations.
* `2379/TCP`: etcd client communication.
* `2380/TCP`: etcd peer-to-peer communication.
* `10257/TCP`: Secure kube-controller-manager endpoint.
* `10259/TCP`: Secure kube-scheduler endpoint.

Control-plane component ports are often bound to localhost or configured addresses. Their exposure depends on the Kubernetes distribution and security configuration.

# 🗁 Kubernetes Worker Node Ports

| Port | Transport | Component | Purpose |
|---:|---|---|---|
| 10250 | TCP | kubelet | Kubelet API |
| 10256 | TCP | kube-proxy | Health endpoint |
| 30000–32767 | TCP/UDP | NodePort Services | External service access |

**Port descriptions:**

* `10250/TCP`: Kubelet API, used by Kubernetes components and authorized clients.
* `10256/TCP`: Common kube-proxy health endpoint.
* `30000–32767`: Default NodePort allocation range in common Kubernetes configurations.

The NodePort range is configurable through the API server's `--service-node-port-range` setting.

# 🗁 Kubernetes API Server

The Kubernetes API server is the central interface through which users, controllers, and cluster components interact with the cluster.

| Port | Transport | Purpose |
|---:|---|---|
| 6443 | TCP | Secure Kubernetes API endpoint |

**Check API server connectivity:**

```bash
# Display cluster information
kubectl cluster-info

# Display API server endpoint
kubectl config view --minify

# Check Kubernetes API health
kubectl get --raw='/readyz'

# Check API server version
kubectl version
```

**Test the API endpoint:**

```bash
# Test TCP connectivity
nc -vz 192.0.2.10 6443

# Inspect the HTTPS endpoint
curl -k https://192.0.2.10:6443/version
```

The `-k` option disables certificate verification and should be used only for temporary diagnostics. Normal clients should validate the API server certificate.

# 🗁 etcd Ports

etcd is a distributed key-value store used by Kubernetes to maintain cluster state.

| Port | Transport | Purpose |
|---:|---|---|
| 2379 | TCP | Client communication |
| 2380 | TCP | Peer communication |

**Port descriptions:**

* `2379/TCP`: Used by Kubernetes API servers and authorized etcd clients.
* `2380/TCP`: Used for communication between etcd cluster members.

**Important considerations:**

* etcd stores sensitive cluster information.
* Client access should be restricted to authorized control-plane components.
* Peer communication should be restricted to trusted etcd members.
* TLS authentication should be enabled for production deployments.
* etcd ports should not be publicly accessible.

# 🗁 Kubelet Port

The kubelet is an agent that runs on each Kubernetes node and manages the lifecycle of Pods assigned to that node.

| Port | Transport | Purpose |
|---:|---|---|
| 10250 | TCP | Kubelet HTTPS API |

**Common operations involving the kubelet API:**

* Retrieving node and container statistics.
* Executing commands in containers through Kubernetes APIs.
* Retrieving container logs.
* Supporting metrics collection.
* Managing Pod-related operations.

**Check the listening port:**

```bash
# Check kubelet service status
sudo systemctl status kubelet

# Check TCP port 10250
sudo ss -tlnp | grep ':10250'

# Inspect kubelet logs
sudo journalctl -u kubelet -n 50 --no-pager
```

Access to the kubelet API must be authenticated and authorized. Avoid exposing it to untrusted networks.

# 🗁 Kubernetes NodePort

NodePort exposes a Kubernetes Service through a port on each eligible node.

| Setting | Default |
|---|---|
| Service type | NodePort |
| Default port range | 30000–32767 |
| Transport | TCP or UDP, depending on the Service |
| Access method | Node IP and allocated NodePort |

**Example Service:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: 8080
      nodePort: 30080
      protocol: TCP
```

Apply the configuration:

```bash
kubectl apply -f service.yaml
```

Check the Service:

```bash
kubectl get service web-service
kubectl describe service web-service
```

Access the application using:

```text
http://<NODE-IP>:30080
```

NodePort exposure depends on node networking, kube-proxy or the configured replacement, firewall rules, and cluster topology.

# 🗁 Kubernetes DNS Ports

Kubernetes commonly uses CoreDNS to provide service discovery and DNS resolution inside the cluster.

| Port | Transport | Purpose |
|---:|---|---|
| 53 | UDP | DNS queries |
| 53 | TCP | DNS queries and responses requiring TCP |

**Common DNS operations:**

* Resolving Service names.
* Resolving namespace-qualified Service names.
* Supporting internal application discovery.
* Forwarding external DNS queries according to configuration.

**Example DNS test from a Pod:**

```bash
# Start a temporary DNS utility container
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  -- sleep 3600

# Test Kubernetes service resolution
kubectl exec dns-test -- nslookup kubernetes.default

# Test a service in a specific namespace
kubectl exec dns-test -- nslookup web-service.default.svc.cluster.local

# Remove the test Pod
kubectl delete pod dns-test
```

Both TCP and UDP DNS traffic may be required, depending on query size, response behavior, and resolver configuration.

# 🗁 Kubernetes Networking Ports

Kubernetes networking depends on the selected Container Network Interface (CNI) plugin.

Different CNI implementations use different protocols and ports.

| CNI / Networking Technology | Port | Transport | Purpose |
|---|---:|---|---|
| Flannel VXLAN | 8472 | UDP | VXLAN overlay networking |
| Flannel WireGuard | Configurable | UDP | Encrypted overlay networking |
| Calico BGP | 179 | TCP | BGP route exchange |
| Calico VXLAN | 4789 | UDP | VXLAN overlay networking |
| Calico Typha | 5473 | TCP | Datastore updates and distribution |
| Cilium VXLAN | 8472 | UDP | VXLAN encapsulation |
| Cilium Geneve | 6081 | UDP | Geneve encapsulation |
| Cilium Health | 4240 | TCP | Health endpoint, when enabled |
| Cilium Hubble | 4244 | TCP | Hubble server, when enabled |
| WireGuard | Configurable | UDP | Encrypted network tunnels |

These are common defaults or implementation-specific ports, not universal Kubernetes requirements.

**Important networking considerations:**

* Check the CNI plugin documentation before opening ports.
* Allow required traffic between the relevant cluster nodes.
* Do not open every CNI port if the cluster uses only one networking mode.
* Restrict BGP and management traffic to trusted infrastructure.
* Consider whether network policies and host firewalls permit the required traffic.

# 🗁 Container Registry Ports

A container registry stores and distributes container images.

| Registry / Service | Port | Transport | Purpose |
|---|---:|---|---|
| Docker Registry | 5000 | TCP | Common registry HTTP endpoint |
| Harbor | 80 | TCP | HTTP access |
| Harbor | 443 | TCP | HTTPS access |
| Container Registry | 5000 | TCP | Common configurable registry endpoint |
| Registry behind HTTPS proxy | 443 | TCP | Secure registry access |

Registry ports depend on the deployment and reverse-proxy configuration.

**Docker Registry example:**

```bash
# Pull an image from Docker Hub
docker pull nginx:latest

# Tag an image for a private registry
docker tag nginx:latest 192.0.2.10:5000/nginx:latest

# Push the image
docker push 192.0.2.10:5000/nginx:latest

# Pull from the private registry
docker pull 192.0.2.10:5000/nginx:latest
```

For production, configure registry authentication and HTTPS. Docker's insecure registry option should be limited to controlled development environments.

**Test registry connectivity:**

```bash
# Test registry TCP connectivity
nc -vz 192.0.2.10 5000

# Check registry API endpoint
curl -i http://192.0.2.10:5000/v2/

# Check an HTTPS registry
curl -i https://example.com/v2/
```

A registry may return an HTTP `401 Unauthorized` response when authentication is required. This can indicate that the endpoint is reachable even though the request is unauthenticated.

# 🗁 Container Runtime Ports and Sockets

Container runtimes expose APIs for managing containers and interacting with Kubernetes through the Container Runtime Interface (CRI).

Many runtime APIs use Unix domain sockets rather than TCP ports.

| Runtime | Common Socket Path | Network Port |
|---|---|---|
| Docker Engine | `/var/run/docker.sock` | 2375 / 2376 if TCP API is enabled |
| containerd | `/run/containerd/containerd.sock` | Configurable |
| CRI-O | `/var/run/crio/crio.sock` | Configurable |
| cri-dockerd | `/run/cri-dockerd.sock` | Configurable |

**containerd:**

```bash
# Check containerd service
sudo systemctl status containerd

# Inspect containerd socket
sudo ss -xl | grep containerd

# List containers through containerd
sudo ctr containers list
```

**CRI-O:**

```bash
# Check CRI-O service
sudo systemctl status crio

# Inspect CRI-O socket
sudo ss -xl | grep crio
```

**Inspect CRI runtime information:**

```bash
# Display Kubernetes node runtime information
kubectl get nodes -o wide

# Display detailed node information
kubectl describe node <NODE-NAME>
```

Do not assume that container runtime APIs are listening on TCP ports. Check the actual runtime configuration and socket paths.

# 🗁 Monitoring and Observability Ports

Containerized environments commonly use monitoring and observability services.

| Service | Port | Transport | Purpose |
|---|---:|---|---|
| Prometheus | 9090 | TCP | Metrics collection and querying |
| Grafana | 3000 | TCP | Monitoring dashboards |
| Alertmanager | 9093 | TCP | Alert management |
| Alertmanager Cluster | 9094 | TCP/UDP | Cluster communication |
| Node Exporter | 9100 | TCP | Host metrics |
| Kube State Metrics | 8080 | TCP | Kubernetes object metrics |
| cAdvisor | 8080 | TCP | Container resource metrics, depending on deployment |
| Metrics Server | 10250 | TCP | Kubelet API access for resource metrics |
| Jaeger UI / Query | 16686 | TCP | Trace query interface |
| OpenTelemetry OTLP gRPC | 4317 | TCP | Telemetry ingestion |
| OpenTelemetry OTLP HTTP | 4318 | TCP | Telemetry ingestion |

Monitoring port assignments depend on deployment configuration and may overlap with application ports.

**Security recommendations:**

* Restrict monitoring dashboards to authorized users.
* Protect Prometheus and Grafana endpoints.
* Avoid exposing internal metrics endpoints publicly.
* Use authentication and TLS where appropriate.
* Limit access to node and container metrics.

# 🗁 Firewall Configuration Examples

Firewall rules should be based on the actual cluster architecture and required communication paths.

The following examples use UFW on Linux.

**Allow Kubernetes API access from a management network:**

```bash
sudo ufw allow from 192.0.2.0/24 to any port 6443 proto tcp
```

**Allow etcd client communication from authorized control-plane hosts:**

```bash
sudo ufw allow from 192.0.2.10 to any port 2379 proto tcp
```

**Allow etcd peer communication between cluster members:**

```bash
sudo ufw allow from 192.0.2.0/24 to any port 2380 proto tcp
```

**Allow kubelet communication from authorized control-plane hosts:**

```bash
sudo ufw allow from 192.0.2.10 to any port 10250 proto tcp
```

**Allow NodePort traffic from a trusted network:**

```bash
sudo ufw allow from 192.0.2.0/24 to any port 30000:32767 proto tcp
```

If NodePort Services use UDP, configure the corresponding UDP rule separately.

**Allow Docker Swarm management:**

```bash
sudo ufw allow from 192.0.2.0/24 to any port 2377 proto tcp
```

**Allow Swarm node communication:**

```bash
sudo ufw allow from 192.0.2.0/24 to any port 7946 proto tcp
sudo ufw allow from 192.0.2.0/24 to any port 7946 proto udp
```

**Allow Swarm overlay networking:**

```bash
sudo ufw allow from 192.0.2.0/24 to any port 4789 proto udp
```

**Allow private registry access:**

```bash
sudo ufw allow from 192.0.2.0/24 to any port 5000 proto tcp
```

These examples assume the source subnet represents trusted infrastructure. Adapt them to the actual management, control-plane, worker-node, and application networks.

# 🗁 Checking Container and Kubernetes Ports

**Check listening TCP and UDP ports:**

```bash
sudo ss -tulnp
```

**Check Docker-related ports:**

```bash
sudo ss -tulnp | grep -E ':(2375|2376|2377|4789|7946)\b'
```

**Check Kubernetes-related ports:**

```bash
sudo ss -tulnp | grep -E ':(6443|2379|2380|10250|10256|10257|10259|30000)\b'
```

**Check registry connectivity:**

```bash
nc -vz 192.0.2.10 5000
```

**Scan selected TCP ports:**

```bash
nmap -sT -p 2375,2376,2377,6443,10250,3000,5000,9090 \
  192.0.2.10
```

**Scan selected UDP ports:**

```bash
sudo nmap -sU -p 4789,7946,8472,53 192.0.2.10
```

UDP scans can produce open, closed, or open|filtered results. An inconclusive result does not necessarily mean the service is unavailable.

# 🗁 Kubernetes Network Troubleshooting

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| Cannot connect to API server | Port 6443 blocked or API server unavailable | Check API endpoint, firewall, and control-plane health |
| Worker cannot join cluster | API connectivity or bootstrap configuration problem | Check TCP 6443 and kubelet logs |
| Node becomes NotReady | Kubelet, runtime, or CNI issue | Inspect kubelet and runtime status |
| Pods cannot resolve DNS | CoreDNS or network policy problem | Check CoreDNS Pods and DNS traffic |
| Pods cannot communicate across nodes | CNI overlay or routing problem | Check CNI configuration and required node ports |
| NodePort service inaccessible | NodePort firewall or Service configuration issue | Check Service, endpoints, and node firewall |
| Metrics unavailable | Kubelet API or metrics-server issue | Inspect metrics-server logs and kubelet access |
| etcd cluster unhealthy | Peer communication or certificate issue | Check ports 2379/2380 and etcd logs |
| Container image pull fails | Registry connectivity or authentication problem | Check registry endpoint, TLS, and credentials |
| Docker Swarm overlay unavailable | UDP 4789 blocked or node communication issue | Check overlay networking and Swarm firewall rules |

**Useful Kubernetes commands:**

```bash
# Check node status
kubectl get nodes -o wide

# Check all Pods
kubectl get pods -A -o wide

# Check Services
kubectl get services -A

# Check endpoints
kubectl get endpoints -A

# Check cluster events
kubectl get events -A --sort-by=.metadata.creationTimestamp

# Inspect a specific Pod
kubectl describe pod <POD-NAME> -n <NAMESPACE>

# Check CoreDNS Pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Check metrics-server
kubectl get deployment metrics-server -n kube-system

# Check resource metrics
kubectl top nodes
kubectl top pods -A
```

# 🗁 Container Networking Concepts

Understanding container networking helps explain why opening a port on the host does not always make an application reachable.

**Common Docker network drivers:**

| Network Driver | Description |
|---|---|
| Bridge | Provides isolated container networking on a Docker host |
| Host | Shares the host network namespace |
| Overlay | Connects containers across multiple Docker hosts |
| Macvlan | Assigns containers addresses on a physical network |
| None | Disables normal container networking |

**Common Kubernetes networking concepts:**

| Concept | Description |
|---|---|
| Pod IP | IP address assigned to a Pod |
| ClusterIP | Internal virtual IP for a Kubernetes Service |
| NodePort | Exposes a Service through a port on cluster nodes |
| LoadBalancer | Exposes a Service through an external load balancer |
| Ingress | Routes HTTP/HTTPS traffic to cluster Services |
| NetworkPolicy | Controls permitted Pod network traffic |
| CNI | Provides container network configuration and connectivity |

**Example Docker port mapping:**

```bash
# Publish container port 80 on host port 8080
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx
```

The application can then be accessed through the Docker host's port 8080, subject to host networking and firewall configuration.

**Example Kubernetes Service port mapping:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
```

In this example:

* `port` is the Service port.
* `targetPort` is the destination port on the selected Pods.
* `ClusterIP` makes the Service reachable inside the cluster.

# 🗁 Security Best Practices

Container and orchestration infrastructure often has access to sensitive workloads, credentials, and cluster-level resources.

Apply the following practices:

* Do not expose Docker API port 2375 to untrusted networks.
* Use TLS for remote Docker API access.
* Restrict Kubernetes API access to authorized networks and identities.
* Protect etcd client and peer communication with TLS.
* Limit kubelet API access to authorized components.
* Restrict NodePort access to required source networks.
* Avoid exposing container registries without authentication.
* Use HTTPS for registry and WebDAV-style management interfaces.
* Restrict Docker Swarm management and overlay ports to cluster nodes.
* Apply Kubernetes NetworkPolicies where supported by the CNI.
* Keep container runtimes and orchestration components updated.
* Monitor unexpected listening ports and unauthorized network connections.
* Prefer private networking or VPN access for administrative endpoints.

# 🗁 Quick Reference Commands

```bash
# Inspect listening ports
sudo ss -tulnp

# Check Docker Engine API
sudo ss -tlnp | grep -E ':2375|:2376'

# Check Docker Swarm ports
sudo ss -tulnp | grep -E ':2377|:4789|:7946'

# Check Kubernetes API server
nc -vz 192.0.2.10 6443

# Check etcd client port
nc -vz 192.0.2.10 2379

# Check etcd peer port
nc -vz 192.0.2.10 2380

# Check kubelet API
nc -vz 192.0.2.10 10250

# Check private registry
curl -i http://192.0.2.10:5000/v2/

# Check Kubernetes nodes
kubectl get nodes -o wide

# Check Kubernetes Services
kubectl get services -A

# Check Kubernetes Pods
kubectl get pods -A

# Check Docker containers
docker ps

# Check Docker networks
docker network ls
```

# 🗁 Key Takeaways

* Docker Engine commonly uses ports 2375 and 2376 for optional remote API access.
* Docker Swarm uses TCP 2377, TCP/UDP 7946, and UDP 4789.
* Kubernetes API server commonly listens on TCP 6443.
* etcd uses TCP 2379 for client communication and TCP 2380 for peer communication.
* Kubelet commonly exposes its HTTPS API on TCP 10250.
* Kubernetes NodePort defaults to the range 30000–32767.
* Kubernetes DNS uses TCP and UDP port 53.
* CNI networking ports depend on the selected networking implementation.
* Container registries commonly use TCP 5000 or HTTPS port 443.
* Container runtime APIs frequently use Unix sockets rather than TCP ports.
* Monitoring and observability ports depend on the installed tools and configuration.
* Firewall rules should reflect actual communication paths between management systems, control-plane nodes, worker nodes, and external clients.
