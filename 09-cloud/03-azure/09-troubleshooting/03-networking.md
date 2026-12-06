# Azure Networking Troubleshooting

Azure networking connects virtual machines, applications, databases, storage services, and on-premises infrastructure through virtual networks and network services.

Networking failures can affect application availability, communication between resources, internet access, private connectivity, and hybrid cloud environments.

Common Azure networking problems include:

* Virtual machine connectivity failures.
* Incorrect subnet configuration.
* Network Security Group (NSG) restrictions.
* Incorrect route table configuration.
* DNS resolution failures.
* Load balancer health probe failures.
* Application Gateway connectivity issues.
* VPN and hybrid connectivity failures.
* Private endpoint connectivity problems.
* Network latency and packet loss.

This guide provides a systematic approach to identifying and resolving Azure networking problems.

# 🗁 Azure Networking Troubleshooting Architecture

A typical communication path between an application and an Azure resource involves DNS, routing, security controls, and the destination service.

```mermaid
flowchart TD
    A["Client or Application"] --> B["DNS Resolution"]
    B --> C["Source Network Interface"]
    C --> D["Subnet"]
    D --> E["Network Security Group"]
    E --> F["Route Table"]
    F --> G["Azure Network Infrastructure"]
    G --> H["Destination Network"]
    H --> I["Destination Network Security Group"]
    I --> J["Destination Resource"]

    B --> K["DNS Failure"]
    E --> L["Security Rule Denial"]
    F --> M["Incorrect Route"]
    G --> N["Connectivity or Platform Issue"]
    J --> O["Destination Service Failure"]
```

The actual packet path depends on the network architecture, including peering, gateways, private endpoints, firewalls, and load balancers.

# 🗁 Initial Troubleshooting Checklist

Before modifying network configuration, collect:

* Source IP address.
* Destination IP address or hostname.
* Source and destination ports.
* Transport protocol.
* Source and destination subnets.
* Network Security Group associations.
* Effective routes.
* DNS resolution results.
* Connection error and timestamp.
* Recent infrastructure changes.

Determine whether the problem affects:

* One virtual machine.
* One subnet.
* One virtual network.
* Multiple peered networks.
* An entire region.
* Internet connectivity.
* Private connectivity.
* A specific application port.

This helps narrow down the affected network layer.

# 🗁 Inspect Virtual Network Configuration

List virtual networks:

```bash
az network vnet list \
  --resource-group rg-network \
  --output table
```

Inspect a specific virtual network:

```bash
az network vnet show \
  --resource-group rg-network \
  --name vnet-production \
  --output json
```

Inspect virtual network address spaces:

```bash
az network vnet show \
  --resource-group rg-network \
  --name vnet-production \
  --query "addressSpace.addressPrefixes" \
  --output json
```

Verify:

* Address spaces do not overlap with connected networks.
* Subnets have valid address prefixes.
* Required subnet delegations are configured.
* Virtual network peerings are healthy.
* DNS settings are correct.
* Required gateway or private endpoint configurations exist.

# 🗁 Subnet Troubleshooting

List subnets:

```bash
az network vnet subnet list \
  --resource-group rg-network \
  --vnet-name vnet-production \
  --output table
```

Inspect a subnet:

```bash
az network vnet subnet show \
  --resource-group rg-network \
  --vnet-name vnet-production \
  --name subnet-app \
  --output json
```

Investigate:

* Incorrect address prefixes.
* Address exhaustion.
* Incorrect NSG association.
* Incorrect route table association.
* Service endpoint configuration.
* Subnet delegation.
* Private endpoint network policies.
* Resource-specific subnet requirements.

Azure reserves five IP addresses in each subnet. Consider this when diagnosing address exhaustion, particularly in small subnets.

# 🗁 Network Security Group Troubleshooting

A Network Security Group controls inbound and outbound network traffic using security rules.

Inspect NSGs:

```bash
az network nsg list \
  --resource-group rg-network \
  --output table
```

Inspect an NSG:

```bash
az network nsg show \
  --resource-group rg-network \
  --name nsg-app \
  --output json
```

List security rules:

```bash
az network nsg rule list \
  --resource-group rg-network \
  --nsg-name nsg-app \
  --output table
```

Check:

* Inbound security rules.
* Outbound security rules.
* Rule priorities.
* Source and destination address prefixes.
* Source and destination ports.
* Protocol.
* Allow or deny action.
* NSG associations at subnet and NIC levels.

# 🗁 NSG Priority and Rule Evaluation

NSG rules use priorities from 100 through 4096.

Lower numbers have higher priority.

For example:

| Priority | Rule | Action |
|---:|---|---|
| 100 | Allow HTTPS | Allow |
| 200 | Deny HTTPS from restricted network | Deny |
| 300 | Allow SSH from administration subnet | Allow |

In this example, the rule at priority 100 is evaluated before the rule at priority 200. Therefore, the second rule does not override the first rule for matching traffic.

The effective security decision must be considered across both subnet-level and NIC-level NSGs.

NSGs are stateful. Return traffic for an established allowed connection is generally permitted without requiring a separate reverse-direction rule.

# 🗁 Default NSG Rules

Azure NSGs include default rules such as:

* `AllowVnetInBound`
* `AllowAzureLoadBalancerInBound`
* `DenyAllInBound`
* `AllowVnetOutBound`
* `AllowInternetOutBound`
* `DenyAllOutBound`

Custom rules are evaluated before default rules because their priorities are higher.

A custom deny rule can override a default allow rule when it matches the traffic.

# 🗁 Network Watcher IP Flow Verify

IP Flow Verify determines whether a packet is allowed or denied by the effective NSG rules for a virtual machine network interface.

Example:

```bash
az network watcher test-ip-flow \
  --resource-group rg-network \
  --vm vm-app-01 \
  --nic vm-app-01-nic \
  --direction Inbound \
  --protocol TCP \
  --local 10.0.1.4:443 \
  --remote 203.0.113.10:50000
```

The result identifies:

* Whether the traffic is allowed or denied.
* The matching NSG rule.
* The direction of the traffic.

Use the actual source and destination addresses and ports from the failing connection.

IP Flow Verify is particularly useful when an NSG rule appears correct but connectivity still fails.

# 🗁 Effective Security Rules

Effective security rules show the combined security rules applied to a network interface.

Retrieve effective NSG rules:

```bash
az network nic list-effective-nsg \
  --resource-group rg-compute \
  --name vm-app-01-nic \
  --output json
```

Use this information to identify:

* Rules inherited from the subnet.
* Rules associated directly with the NIC.
* Conflicting custom rules.
* Unexpected deny rules.

# 🗁 Route Table Troubleshooting

Azure route tables control how outbound traffic is forwarded from a subnet.

Inspect route tables:

```bash
az network route-table list \
  --resource-group rg-network \
  --output table
```

Inspect a route table:

```bash
az network route-table show \
  --resource-group rg-network \
  --name rt-production \
  --output json
```

List routes:

```bash
az network route-table route list \
  --resource-group rg-network \
  --route-table-name rt-production \
  --output table
```

Investigate:

* Incorrect destination prefixes.
* Incorrect next-hop types.
* Missing routes.
* Unexpected user-defined routes.
* BGP route propagation.
* Incorrect subnet associations.
* Routes pointing to unavailable virtual appliances.

# 🗁 Effective Routes

Effective routes represent the routes available to a network interface.

They can include:

* Azure system routes.
* User-defined routes.
* BGP-propagated routes, where applicable.

Inspect effective routes:

```bash
az network nic show-effective-route-table \
  --resource-group rg-compute \
  --name vm-app-01-nic \
  --output json
```

Azure generally selects the route with the longest matching address prefix.

For routes with the same prefix length, route source and priority rules determine the selected route. User-defined routes can override applicable system routes for the same prefix.

Common next-hop types include:

| Next-hop type | Purpose |
|---|---|
| VirtualNetwork | Traffic stays within the virtual network |
| Internet | Traffic is routed toward the internet |
| VirtualAppliance | Traffic is forwarded to a network virtual appliance |
| VirtualNetworkGateway | Traffic is forwarded through a virtual network gateway |
| VnetLocal | Traffic is routed within the local virtual network |
| None | Traffic is dropped |

If a VM cannot reach a destination, inspect the effective route rather than assuming that the route table configuration alone represents the actual routing decision.

# 🗁 Forced Tunneling Troubleshooting

Forced tunneling directs selected outbound traffic through an on-premises network or network virtual appliance.

Common failures include:

* Missing default route.
* Incorrect next-hop IP.
* Firewall blocking outbound traffic.
* Incorrect BGP propagation settings.
* Missing return routes.
* Incorrect VPN gateway configuration.

Inspect the effective routes and confirm that the intended next hop is selected.

For example, a default route may direct traffic to a firewall:

```text
Address prefix: 0.0.0.0/0
Next-hop type: VirtualAppliance
Next-hop address: 10.0.2.4
```

Verify that the appliance:

* Is running.
* Has forwarding enabled where required.
* Has the correct routing configuration.
* Permits the required traffic.
* Has a valid return path.

# 🗁 DNS Troubleshooting

DNS failures often appear as application connectivity failures.

The destination service may be healthy, but the client cannot resolve its hostname.

Test DNS resolution.

Linux:

```bash
nslookup api.example.com
```

```bash
dig api.example.com
```

Windows:

```powershell
Resolve-DnsName api.example.com
```

Inspect virtual network DNS settings:

```bash
az network vnet show \
  --resource-group rg-network \
  --name vnet-production \
  --query "dhcpOptions.dnsServers" \
  --output json
```

Investigate:

* Incorrect DNS server addresses.
* Missing private DNS records.
* Incorrect DNS zone links.
* DNS forwarding failures.
* Stale DNS cache.
* Incorrect custom DNS configuration.
* Split-horizon DNS problems.

# 🗁 Azure DNS Private Resolver

Azure DNS Private Resolver enables DNS resolution between Azure virtual networks and connected networks without requiring traditional DNS forwarder virtual machines.

When DNS resolution fails across hybrid environments, verify:

* Inbound endpoint availability.
* Outbound endpoint availability.
* DNS forwarding rulesets.
* Virtual network links.
* Conditional forwarding configuration.
* On-premises DNS forwarding.

For private endpoint architectures, verify that the relevant private DNS zone contains the expected records and is linked to the client virtual network.

# 🗁 Virtual Network Peering Troubleshooting

Virtual network peering allows communication between Azure virtual networks.

List peerings:

```bash
az network vnet peering list \
  --resource-group rg-network \
  --vnet-name vnet-production \
  --output table
```

Inspect a peering:

```bash
az network vnet peering show \
  --resource-group rg-network \
  --vnet-name vnet-production \
  --name peer-production-to-development \
  --output json
```

Check:

* Peering state is `Connected`.
* Remote virtual network address spaces do not overlap.
* Traffic forwarding settings are appropriate.
* Gateway transit settings are correct.
* Remote gateway usage is configured correctly.
* NSGs and route tables permit the traffic.

# 🗁 Peering and Gateway Transit

Gateway transit allows a peered virtual network to use a remote virtual network gateway.

The configuration involves two sides:

* The gateway-owning virtual network enables gateway transit.
* The consuming virtual network enables remote gateway usage.

Common mistakes include enabling only one side or using incompatible gateway configurations.

Also remember that virtual network peering is not automatically transitive.

If virtual network A peers with B, and B peers with C, that does not automatically provide direct routing between A and C.

Use an appropriate hub-and-spoke, gateway, or routing architecture when transitive connectivity is required.

# 🗁 Load Balancer Troubleshooting

Azure Load Balancer distributes network traffic across backend resources.

Common failures include:

* Backend instances are unhealthy.
* Health probes fail.
* Load-balancing rules are incorrect.
* Backend pool configuration is incomplete.
* NSG rules block probe traffic.
* Incorrect frontend or backend configuration.
* Missing outbound connectivity configuration.

Inspect load balancers:

```bash
az network lb list \
  --resource-group rg-network \
  --output table
```

Inspect a load balancer:

```bash
az network lb show \
  --resource-group rg-network \
  --name lb-production \
  --output json
```

Review:

* Frontend IP configuration.
* Backend address pools.
* Health probes.
* Load-balancing rules.
* Outbound rules.
* Associated NSGs and route tables.

# 🗁 Health Probe Troubleshooting

Health probes determine whether backend instances are available to receive traffic.

A backend may become unhealthy when:

* The probe port is incorrect.
* The application is not listening.
* The probe protocol is incorrect.
* The application responds too slowly.
* NSG rules block probe traffic.
* The health endpoint returns an unexpected response.

For an HTTP probe, verify that the configured path returns an accepted HTTP response.

Azure Load Balancer health probes originate from the Azure platform health probe service. NSG rules must allow the appropriate probe traffic.

Do not confuse Load Balancer health probes with application-level availability monitoring.

# 🗁 Application Gateway Troubleshooting

Application Gateway operates at Layer 7 and provides HTTP and HTTPS traffic management.

Common failures include:

* Backend health is unhealthy.
* Incorrect backend hostname.
* TLS certificate problems.
* Incorrect HTTP settings.
* Listener configuration errors.
* Routing rule problems.
* DNS resolution failures.
* Network security restrictions.

Inspect Application Gateways:

```bash
az network application-gateway list \
  --resource-group rg-network \
  --output table
```

Inspect backend health:

```bash
az network application-gateway show-backend-health \
  --resource-group rg-network \
  --name appgw-production \
  --output json
```

Investigate:

* Backend pool addresses.
* Backend HTTP settings.
* Probe configuration.
* Hostname override settings.
* TLS certificate trust.
* Listener configuration.
* Routing rules.
* Backend subnet and NSG configuration.

# 🗁 Application Gateway Backend Health

An unhealthy backend can result from several independent conditions.

| Symptom | Investigation |
|---|---|
| Connection timeout | Check routing, NSG, firewall, and backend availability |
| DNS resolution failure | Verify backend hostname resolution |
| HTTP 404 | Check health probe path and backend routing |
| HTTP 403 | Check backend authorization or access restrictions |
| TLS failure | Check certificate trust, hostname, and protocol configuration |
| Backend connection refused | Verify the application is listening on the configured port |

A successful connection to the backend IP does not necessarily prove that the configured HTTP hostname and TLS settings are correct.

# 🗁 VPN Gateway Troubleshooting

Azure VPN Gateway connects Azure virtual networks with on-premises networks or other VPN environments.

Common failures include:

* VPN tunnel disconnected.
* Incorrect shared key.
* Incorrect peer IP address.
* Traffic selector mismatch.
* Incorrect local or remote address prefixes.
* Routing problems.
* Firewall restrictions.
* BGP configuration issues.

List VPN connections:

```bash
az network vpn-connection list \
  --resource-group rg-network \
  --output table
```

Inspect a connection:

```bash
az network vpn-connection show \
  --resource-group rg-network \
  --name connection-onprem \
  --output json
```

Inspect gateway information:

```bash
az network vnet-gateway show \
  --resource-group rg-network \
  --name vpn-gateway \
  --output json
```

Check:

* Connection status.
* Gateway provisioning state.
* Shared key configuration.
* Peer public IP address.
* Local network gateway address prefixes.
* VPN device configuration.
* IPsec and IKE parameters.
* BGP peer status, if enabled.

# 🗁 VPN Tunnel Connectivity Testing

Use Azure VPN Gateway diagnostic capabilities and connection status information to determine whether the tunnel is established.

An established tunnel does not guarantee application connectivity.

Verify:

* Routes exist in both directions.
* Local and remote address prefixes are correct.
* Firewall rules allow the application traffic.
* BGP routes are being exchanged correctly.
* Return traffic follows the expected path.
* The destination application is listening.

A VPN tunnel can be connected while traffic is still dropped by an NSG, firewall, or incorrect route.

# 🗁 Network Watcher Troubleshooting

Azure Network Watcher provides tools for diagnosing network connectivity and traffic behavior.

Useful capabilities include:

* IP Flow Verify.
* Next Hop.
* Connection Troubleshoot.
* Packet Capture.
* Connection Monitor.
* Effective Security Rules.
* Effective Routes.

Inspect Network Watcher resources:

```bash
az network watcher list \
  --output table
```

Network Watcher tools should be selected based on the failure being investigated.

# 🗁 Next Hop

Next Hop determines the next hop Azure selects for traffic from a virtual machine.

Example:

```bash
az network watcher show-next-hop \
  --resource-group rg-compute \
  --vm vm-app-01 \
  --nic vm-app-01-nic \
  --source-ip 10.0.1.4 \
  --dest-ip 10.0.2.10 \
  --output json
```

Use the result to identify whether traffic is routed through:

* Virtual network.
* Internet.
* Virtual network gateway.
* Virtual appliance.
* No route.

This is particularly useful when troubleshooting unexpected routing behavior.

# 🗁 Connection Troubleshoot

Connection Troubleshoot helps diagnose connectivity between Azure resources and supported external endpoints.

Example:

```bash
az network watcher test-connectivity \
  --source-resource "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-compute/providers/Microsoft.Compute/virtualMachines/vm-app-01" \
  --dest-address 10.0.2.10 \
  --dest-port 443 \
  --protocol Tcp
```

The diagnostic result can help identify problems involving:

* DNS.
* Network security rules.
* Routing.
* Connection establishment.
* Destination reachability.

The diagnostic capability and available result details depend on the source resource and supported environment.

# 🗁 Packet Capture

Packet capture helps investigate network behavior at the packet level.

It is useful for diagnosing:

* TCP connection establishment failures.
* Retransmissions.
* Unexpected resets.
* DNS request failures.
* Application protocol problems.
* Packet loss.

A typical investigation workflow is:

```mermaid
flowchart TD
    A["Identify Source and Destination"] --> B["Start Packet Capture"]
    B --> C["Reproduce the Failure"]
    C --> D["Stop Packet Capture"]
    D --> E["Inspect Packet Trace"]
    E --> F{"Traffic Reaches Destination?"}
    F -->|No| G["Investigate DNS, Routing, and Security"]
    F -->|Yes| H["Investigate Application and Return Traffic"]
```

Packet captures should be scoped to the relevant interfaces, addresses, ports, and time window.

Protect packet captures because they may contain sensitive application information.

# 🗁 Private Endpoint Troubleshooting

Private endpoints provide private IP connectivity to supported Azure services.

Common problems include:

* Private endpoint connection not approved.
* Incorrect private DNS configuration.
* Incorrect DNS zone links.
* NSG restrictions.
* Route or firewall issues.
* Public endpoint access assumptions.
* Incorrect service subresource selection.

Inspect private endpoint connections on the target resource and verify their connection state.

Check the private endpoint's network interface:

```bash
az network private-endpoint show \
  --resource-group rg-network \
  --name pe-storage \
  --query "networkInterfaces" \
  --output json
```

Verify that the endpoint's private IP address is reachable from the client network.

# 🗁 Private Endpoint and DNS Testing

Resolve the target service hostname from the client environment.

For a private endpoint, verify that the DNS chain resolves to the expected private endpoint address.

Example:

```bash
nslookup mystorageaccount.blob.core.windows.net
```

Compare the resolved address with the private endpoint network interface.

If the client resolves the public endpoint instead, investigate the private DNS zone and forwarding architecture.

Do not manually replace the storage service hostname with a private IP address in application code. Preserve the service hostname so TLS validation and service routing work correctly.

# 🗁 Network Latency Troubleshooting

High network latency can degrade application performance even when connections succeed.

Investigate:

* Client and destination regions.
* Network route selection.
* VPN tunnel latency.
* Firewall inspection overhead.
* DNS lookup duration.
* Packet retransmissions.
* Application processing time.
* Cross-region traffic.
* Bandwidth constraints.

Useful diagnostic commands include:

Linux:

```bash
ping 10.0.2.10
```

```bash
traceroute 10.0.2.10
```

Windows:

```powershell
Test-NetConnection 10.0.2.10 -Port 443
```

```powershell
tracert 10.0.2.10
```

Some Azure network paths do not respond to ICMP or expose every intermediate hop. A failed ping does not automatically mean the destination service is unreachable.

Prefer TCP-based tests when diagnosing application connectivity.

# 🗁 Network Security and Flow Logs

Azure Virtual Network flow logs provide information about IP traffic flowing through supported virtual network resources.

Use flow logs to investigate:

* Traffic patterns.
* Allowed and denied flows.
* Source and destination IP addresses.
* Ports and protocols.
* Unexpected communication paths.

NSG flow logs are retired for new deployments and are scheduled for retirement on September 30, 2027. Prefer Virtual Network flow logs for new monitoring implementations.

Flow logs complement, but do not replace, NSG rule inspection and packet-level troubleshooting.

# 🗁 Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Application Cannot Connect"] --> B{"Can Resolve Hostname?"}
    B -->|No| C["Investigate DNS"]
    B -->|Yes| D{"Can Establish Network Connection?"}
    D -->|No| E["Inspect NSG, Routes, Firewall, and Peering"]
    D -->|Yes| F{"Does the Application Respond?"}
    F -->|No| G["Inspect Listener, Backend, and Health"]
    F -->|Yes| H{"Is the Response Correct?"}
    H -->|No| I["Inspect TLS, Authentication, and Application Configuration"]
    H -->|Yes| J["Connectivity Restored"]
```

# 🗁 Practical Troubleshooting Lab

**Scenario:** An application virtual machine cannot connect to a backend virtual machine over TCP port 8080.

The source VM is in `subnet-app`, and the backend VM is in `subnet-backend`.

Example network:

| Resource | Address |
|---|---|
| Application VM | `10.0.1.4` |
| Backend VM | `10.0.2.4` |
| Application subnet | `10.0.1.0/24` |
| Backend subnet | `10.0.2.0/24` |
| Application port | `8080` |

**Step 1: Test TCP connectivity**

From the application VM:

```bash
nc -vz 10.0.2.4 8080
```

**Step 2: Verify the backend listener**

On the backend Linux VM:

```bash
sudo ss -lntp
```

Confirm that the application listens on port 8080 and is bound to an address reachable through the network.

A service bound only to `127.0.0.1` will not accept remote connections.

**Step 3: Inspect the backend NSG**

```bash
az network nsg rule list \
  --resource-group rg-network \
  --nsg-name nsg-backend \
  --output table
```

Verify that inbound TCP port 8080 is allowed from the application subnet.

**Step 4: Inspect effective security rules**

```bash
az network nic list-effective-nsg \
  --resource-group rg-compute \
  --name vm-backend-01-nic \
  --output json
```

Check both subnet-level and NIC-level rules.

**Step 5: Inspect effective routes**

```bash
az network nic show-effective-route-table \
  --resource-group rg-compute \
  --name vm-app-01-nic \
  --output json
```

Confirm that the destination subnet has a valid route.

**Step 6: Test IP Flow Verify**

```bash
az network watcher test-ip-flow \
  --resource-group rg-network \
  --vm vm-backend-01 \
  --nic vm-backend-01-nic \
  --direction Inbound \
  --protocol TCP \
  --local 10.0.2.4:8080 \
  --remote 10.0.1.4:50000
```

**Step 7: Retest connectivity**

```bash
nc -vz 10.0.2.4 8080
```

**Expected result**

If the backend listener is healthy and the effective NSG rules permit the traffic, the TCP connection should succeed, provided the routing path and other network controls also allow it.

Document the actual root cause and corrective action.

# 🗁 Best Practices

* Design non-overlapping virtual network address spaces.
* Use subnet segmentation for workload isolation.
* Apply least-privilege NSG rules.
* Review effective routes and effective security rules.
* Use private endpoints for private service connectivity where appropriate.
* Configure private DNS consistently.
* Monitor VPN and ExpressRoute connectivity.
* Use Network Watcher for structured diagnostics.
* Monitor latency, availability, and packet loss.
* Keep routing and firewall configurations documented.
* Avoid broad inbound access rules.
* Validate return routing for hybrid connectivity.
* Test network changes in controlled environments.
* Retain diagnostic information for incident investigations.
* Review network architecture after major deployments.

# 🗁 Knowledge Check

1. What is the difference between an NSG and a route table?
2. How does NSG rule priority affect traffic evaluation?
3. What is the purpose of effective security rules?
4. What does effective route inspection reveal?
5. Why does virtual network peering not automatically provide transitive connectivity?
6. What is the purpose of a Load Balancer health probe?
7. How can an incorrect private DNS record cause connectivity failure?
8. Why can a VPN tunnel be connected while application traffic still fails?
9. What does IP Flow Verify identify?
10. Why should application connectivity be tested with TCP rather than relying exclusively on ping?

# 🗁 Summary

Azure networking troubleshooting requires understanding the interaction between DNS, virtual networks, subnets, NSGs, route tables, gateways, load balancers, private endpoints, and application services.

The most effective approach is to identify the failing communication path, test each network layer independently, inspect effective network configuration, and correlate diagnostic results.

Azure Network Watcher, effective route inspection, IP Flow Verify, packet capture, and application-level connectivity tests provide a practical foundation for diagnosing complex networking failures.

# 🗁 Official Documentation

* [Azure Virtual Network documentation](https://learn.microsoft.com/azure/virtual-network/)
* [Network Security Groups](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
* [Azure route tables](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview)
* [Azure Network Watcher](https://learn.microsoft.com/azure/network-watcher/network-watcher-overview)
* [Virtual Network Peering](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
* [Azure Load Balancer troubleshooting](https://learn.microsoft.com/troubleshoot/azure/load-balancer/)
* [Application Gateway troubleshooting](https://learn.microsoft.com/troubleshoot/azure/application-gateway/)
* [Azure VPN Gateway troubleshooting](https://learn.microsoft.com/troubleshoot/azure/vpn-gateway/)
* [Private Endpoint documentation](https://learn.microsoft.com/azure/private-link/private-endpoint-overview)
* [Virtual Network flow logs](https://learn.microsoft.com/azure/network-watcher/vnet-flow-logs-overview)
