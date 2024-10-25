Some time ago I've built a setup following these requirements:
- Traffic between Azure VNETs should be inspected and limited by 3rd-party firewall;
- The same applies to traffic between VNETs and remote networks reachable via IPsec tunnels;
- All network elements should be highly available and deployed across Availability Zones.

This is what I came with:


![Routing_with_VPN_Gateway_and_NVA_-_UDR-based_routing drawio](https://github.com/user-attachments/assets/c539d4a8-8789-471a-ab50-696fe95a190b)

Outbound direction - from Spokes to remote networks:
- Hosts in the Spoke VNETs deliver packets to their default gateway (lowest IP in their subnets) - passing it to Azure SDN;
- The SDN applies a UDR (User-defined route) in the Route Table(s) attached to their subnets, which tells to deliver the packets to the firewall (or, more specifically, to Azure Load Balancer fronting the firewall instances);
- the firewall instance delivers the allowed packets back to SDN - to lowest IP of its subnet;
- This time SDN applies a UDR defined in a Route Table attached to firewall's subnet - telling it to forward outbound traffic to `0.0.0.0/0` via the VPN Gateway

Inbound direction - from remote networks to Spokes:
- Traffic from remote networks towards VNETs is accepted by VPN Gateway instances;
- Which forward it to Azure SDN;
- Which applies the UDR in the Route Table attached to `GatewaySubnet` in which the VPN Gateway instances are deployed; this UDR tells the SDN to deliver packets destined to `192.168.0.0/18` to the firewall (or, more specifically, to Azure Load Balancer fronting the firewall instances);
- The firewall inspects the traffic and delivers the allowed ones back to SDN (by forwarding them to lowest IP of the subnet it's deployed in, let's say `192.168.1.1`);
- The SDN delivers the traffic to its destination (be it VM, App Service, etc.).