Some time ago I've built a setup following these requirements:
- Traffic between Azure VNETs should be inspected and limited by 3rd-party firewall;
- The same applies to traffic between VNETs and remote networks reachable via IPsec tunnels;
- All network elements should be highly available and deployed across Availability Zones.

This is what I came with:


![Routing_with_VPN_Gateway_and_NVA_-_UDR-based_routing drawio](https://github.com/user-attachments/assets/c539d4a8-8789-471a-ab50-696fe95a190b)

Outbound direction - from Spokes to remote networks:
- Hosts in the Spoke VNETs deliver packets to their default gateway (lowest IP in their subnets) - passing it to Azure SDN;
- The SDN applies a UDR (User-defined route) in the Route Table(s) attached to their subnets, which tells to deliver the packets to the firewall (or, more specifically, to Azure Load Balancer fronting the firewall instances);
- the firewall instance has a static route inside its own routing table, telling it to forward traffic for `0.0.0.0/0` to the lowest IP of its subnet - in other words, to deliver them back to the SDN;
- The `Firewalls-VNET` and `VPN-Gateways-VNET` are peered with the `UseRemoteGateways` (for `Firewalls-VNET`) and `AllowGatewayTransit` (for `VPN-Gateways-VNET`) flags - so every route learned by the VPN Gateway (either dynamically by BGP or statically by IP ranges defined for `Local Network Gateway` objects representing its IPsec peers) will be injected into subnets of `Firewalls-VNET`. Hence SDN will distribute packets destined to these peers between the VPN Gateway instances.
- Which will send them by IPsec tunnels to the corresponding remote networks.

Inbound direction - from remote networks to Spokes:
- Traffic from remote networks towards VNETs is accepted by VPN Gateway instances;
- Which forward it to Azure SDN;
- Which applies the UDR in the Route Table attached to `GatewaySubnet` in which the VPN Gateway instances are deployed; this UDR tells the SDN to deliver packets destined to `192.168.0.0/18` to the firewall (or, more specifically, to Azure Load Balancer fronting the firewall instances);
- The firewall inspects the traffic and delivers the allowed ones back to SDN (by forwarding them to lowest IP of the subnet it's deployed in, let's say `192.168.1.1`);
- The SDN delivers the traffic to its destination (be it VM, App Service, etc.).