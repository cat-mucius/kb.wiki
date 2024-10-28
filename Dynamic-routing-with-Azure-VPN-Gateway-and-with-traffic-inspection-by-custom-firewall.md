## The problematic setup

Some time ago I've built a setup following these requirements:
- Traffic between Azure VNETs should be inspected and limited by 3rd-party firewall;
- The same applies to traffic between VNETs and remote networks reachable via IPsec tunnels;
- All network elements should be highly available and deployed across Availability Zones.

This is what I came up with:


![Routing_with_VPN_Gateway_and_NVA_-_UDR-based_routing drawio](https://github.com/user-attachments/assets/0af4e5fa-014c-46f4-90ad-ff971bb4cf42)


**Outbound direction - from Spokes to remote networks:**
1. Hosts in the Spoke VNETs deliver packets to their default gateway (lowest IP in their subnets) - passing it to Azure SDN;
2. The SDN applies a UDR (User-defined route) in the Route Table(s) attached to their subnets, which tells to deliver the packets to the firewall (or, more specifically, to Azure Load Balancer fronting the firewall instances);
3. the firewall instance has a static route inside its own routing table, telling it to forward traffic for `0.0.0.0/0` to the lowest IP of its subnet - in other words, to deliver them back to the SDN;
4. The `Firewalls-VNET` and `VPN-Gateways-VNET` are peered with the `UseRemoteGateways` (for `Firewalls-VNET`) and `AllowGatewayTransit` (for `VPN-Gateways-VNET`) flags - so every route learned by the VPN Gateway (either dynamically by BGP or statically by IP ranges defined for `Local Network Gateway` objects representing its IPsec peers) will be injected into subnets of `Firewalls-VNET`. Hence SDN will distribute packets destined to these peers between the VPN Gateway instances.
5. Which will send them by IPsec tunnels to the corresponding remote networks.

<br>

**Inbound direction - from remote networks to Spokes:**
1. Traffic from remote networks towards VNETs is accepted by VPN Gateway instances;
2. Which forward it to Azure SDN;
3. Which applies the UDR in the Route Table attached to `GatewaySubnet` in which the VPN Gateway instances are deployed; this UDR tells the SDN to deliver packets destined to `192.168.0.0/18` to the firewall (or, more specifically, to Azure Load Balancer fronting the firewall instances);
4. The firewall inspects the traffic and delivers the allowed ones back to SDN (by forwarding them to lowest IP of the subnet it's deployed in, let's say `192.168.1.1`);
5. The SDN delivers the traffic to its destination (be it VM, App Service, etc.).

----

**Notes:**
<br>

**You might ask:** why do you need the VPN Gateway in the first place? don't your firewalls know IPsec? Sure they know; but the thing with firewalls is that they are stateful and require traffic symmetry. There is no guarantee that packets sent into tunnel towards a remote network by firewall instance A will be replied by packets arriving also to instance A - they might as well end up at B, which won't know what to do with them and will drop them.
This can be solved by workarounds like SNAT, but they are pretty ugly.

How this problem is solved in this setup then?

First, due to VPN Gateway - its instances are stateless, so we don't care on which one will the reply packets end up at. I found it's generally very useful for High Availability setups to front a layer of stateful firewalls by a layer of stateless routers.

Second, due to the Azure LB. Both Spoke VNETs and the VPN Gateway instances forward packets to the same LB frontend IP address. To select a backend server (a firewall), the LB will apply a calculation taking in account the source & destination IP - but not their order. Hence, packet in one direction (`src=192.168.11.101,dst=10.10.10.22`) will be forwarded to the same firewall as a packet in the opposite direction (`src=10.10.10.22,dst=192.168.11.101`), so the firewall would be able to correlate them and inspect the traffic properly.


<br>

**Another question that might come to mind is:** why not place the firewalls and the VPN Gateway in the same "Hub" VNET? Why separate them?
The answer is that if we do that, then the routing table of `GatewaySubnet` will be automatically populated with prefixes of each Spoke VNET:
```
- 192.168.11.0/24 - to Spoke-VNET-11
- 192.168.12.0/24 - to Spoke-VNET-12
  ...
- 192.168.NN.0/24 - to Spoke-VNET-NN
```
and so on. This will happen even without the `UseRemoteGateways` & `AllowGatewayTransit` flags - just due to the peerings between the Hub and the Spokes.

So inbound traffic will simply skip our firewall - as we remember, the narrowest route always wins, so our generic UDR for `192.168.0.0/18` just won't apply.
To get around this, we'll need to set up a separate overriding UDR in the Route Table attached to `GatewaySubnet` for every Spoke:
```
- 192.168.11.0/24 - to firewalls' LB
- 192.168.12.0/24 - to firewalls' LB
  ...
- 192.168.NN.0/24 - to firewalls' LB
```
According to [documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#azure-resource-manager-virtual-networking-limits), `virtual network peerings per virtual network = 500`, while `user-defined routes per route table = 400`, so you can see the problem.

Of course, partically it can be solved by automation - the same script can add a new Spoke and the UDR for it; but still I preferred to keep things simple and just placed the VPN Gateway in a VNET not peered with the Spokes. As you remember, VNET peering isn't transitive, so this VNET doesn't know any Spokes' address ranges - so I can keep my generic `192.168.0.0/18` UDR.

----

This setup works. Actually, it's pretty cool. :-)
So why did I call it problematic? Can you figure out what's its Achilles' heel? :-)
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
**Ok, here's the issue:** if any of remote BGP peers will advertise a prefix overlapping with our Spokes' ranges - be it narrow such as `192.168.13.100/32`, `192.168.13.0/24` or wider - then inbound traffic just **won't be delivered to corresponding VNETs**. If a range covering all our VNETs will be advertised by any of the remotes - then **BOOM**, all our VNETs will be unreachable!

To understand why, we need to dive into how Azure routing works deeper.

Just like with Amazon Transit Gateway we have routing tables of the Gateway itself - separate from routing tables of subnets in the VPCs the Gateway is attached to - the same thing we have in Azure. But much less flexible.

Each VPN Gateway instance is actually a virtual machine that keeps its own routing table, separate from the SDN routing table of its `GatewaySubnet`. Unlike AWS Transit Gateway, it has only one such table and our abilities to control it are limited. The Gateway's table is populated from 4 sources:

1. From VNET peerings (which are not transitive, so only ranges of directly peered VNETS make into the table);
2. From [Azure Route Server](https://learn.microsoft.com/en-us/azure/route-server/overview), which is a BGP reflector by nature - it can readvertise to the Gateway routes it learned from some 3rd-party NVA (Network Virtual Appliance, such as, say, FortiGate). But this comes with limitations: the Route Server and the Gateway must be placed in the same VNET, the NVA must be placed in the same VNET or in the directly peered one, the Gateway must be configured with ASN `65515` (which is the non-modifiable ASN of the Route Server itself, which means the Gateway and the Route Server establish an iBGP peering).
3. By eBGP from its VPN peers.
4. From address ranges defined for `Local Network Gateway` objects representing its IPsec peers. In other words, these are static routes that we can define, pointing to these peers.

But we **cannot** add static routes towards the SDN, the VNETs into Gateway's internal routing table. Alas.
When we add a UDR into Route Table associated with `GatewaySubnet`, it has no effect on the Gateway's internal table. The UDR applies to packets only **after** they are delivered by the Gateway to the SDN, but it cannot **cause** the Gateway to deliver them.

As you can see in the scheme above, **neither** of these 4 options apply to Spokes ranges. Why the hell then did I wrote above that VPN Gateway forwards inbound traffic for the Spokes to the SDN?

As I understand, it does it only as a last resort. If the Gateway's instance receives a packet whose destination just cannot be found in its internal routing table, it will forward it to the SDN - most probably, by sending the packet to the lowest IP of `GatewaySubnet`.


But what happen if suddenly it will learn such destination? Let's say, one of its remote peers advertises `192.168.0.0/16`. This range is wider than the overall range of our VNETs (`192.168.0.0/18`), so the narrowest one must win, right? Yeah, but the thing is, our Gateway was no idea about these narrower subnets, so it will happily forward VNETs-bound traffic to this peer.

![Routing_with_VPN_Gateway_and_NVA_-_UDR-based_routing_-_problem_demo drawio](https://github.com/user-attachments/assets/e99140b5-0568-4c57-9e00-e8379bece646)


----

# Solutions

## Avoid unpleasant route advertisements

Make sure you control your BGP routing in a way so that a route overlapping with your Spokes' address space will be never advertised. There's no way to apply route filtering to VPN Gateway (although there is for [Virtual WAN](https://learn.microsoft.com/en-us/azure/virtual-wan/route-maps-about)), but maybe you can apply it to your remote sites.

Or, to be on a safe side, just disable BGP and stay with static routes defined on the `Local Network Gateway` objects.


## Use single Hub VNET with overriding UDRs for each Spoke:

Here we place both VPN Gateway and the firewalls with their LB in the same VNET and configure peerings between this VNET and all Spokes (with `AllowTransitGateway` flag set for the Hub and with `UseRemoteGateways` flag set for the Spokes).

While the fact of a peering updates the SDN-level routing tables of both its sides with the IP range of the other side - these flags also update the internal routing table of the VPN Gateway itself with the ranges of all peered VNETs. Now our Gateway is aware of them, so learning a wider range from remote BGP peers doesn't constitute a problem.

The downside is that now we have to override each Spoke's range by UDR in the `GatewaySubnet` Route Table - otherwise its inbound traffic will bypass our firewalls, while the outbound traffic won't, so communication will fail.

This can be prone to errors or require automation. Besides, one VNET can be assigned multiple IP ranges, so the `user-defined routes per route table = 400` limit can be sensitive for large deployments.


![Routing_with_VPN_Gateway_and_NVA_-_Solution_-_UDR_based drawio](https://github.com/user-attachments/assets/174ea462-0442-44d7-b1f4-1e6fb24bc0cc)


## Use BGP and Azure Route Server:

As said above, VPN Gateway is able to learn routes by BGP only in two ways:
- by iBGP - from Azure Route Server,
- by eBGP - from its IPsec VPN peers.

Route Server is also able to learn ranges of VNETs peered with the VNET it's placed into. So let's just place it in the Hub VNET and peer it with VPN Gateway, right? Nope. For this, VPN Gateway must also reside in the Hub VNET - and then we're meeting a problem of `GatewaySubnet` getting Spokes' ranges injected in its routing table and inbound traffic bypassing the firewalls again.
Besides, this would also require the Gateway to have the same ASN as the Route Server - `65515` - and this is just not our case.

But! Our firewalls can speak BGP - and IPsec as well! So we can peer them with Route Server on one hand, and with the VPN Gateway - on another! Nothing prevents us establishing IPsec tunnels internally between the firewalls and the Gateway's instances, when the Gateway resides in a separate VNET - to avoid Spokes' ranges injection into `GatewaySubnet` In fact, we have even two ways of setting these tunnels:
- by attaching public IPs to our firewalls - then tunnels can be established with public IPs of VPN Gateway instances (which always exist);
- or even simpler - we can peer `Firewalls-VNET` with `VPN-Gateways-VNET` and enable the "[Gateway Private IPs = Enabled](https://learn.microsoft.com/en-us/azure/vpn-gateway/site-to-site-vpn-private-peering)" option of the VPN Gateway. This would allocate two dedicated private IPs from `GatewaySubnet` - one per instance - for such connections.

So:
- Azure Route Server is deployed in `Firewalls-VNET`;
- Full-mesh BGP peering is established between its instances and the firewall instances (4 peerings at minimum, if two firewalls are in use);
- Full-mesh BGP-over-IPsec peerings are established between the firewalls instances and both VPN Gateway instances (4 peerings at minimum, if two firewalls are in use);

Now, when a new Spoke VNET is peered with `Firewalls-VNET`, its ranges are advertised to the rest of the network in the following way:
- Its ranges are learned by the Route Server instances;
- Which are advertised to firewalls;
- Which in turn advertise them to VPN Gateway instances;
- Which in turne advertise them to remote BGP peers.

At the same time, ranges from remote networks are learned by Azure networks in this way:
- VPN Gateway instances learn them from its remote BGP peers;
- And advertise them to firewalls;
- Which advertise them to the Route Server instances;
- Due to the `UseRemoteGateways` flag enabled on the Spoke, prefixes learned by Route Server are injected into the routing tables of the Spoke's subnets.

But with what "next hop" are they injected with? Not with Route Server IPs - it doesn't actually forward traffic, it's just a BGP route reflector.
It sets IPs of its BGP peers as "next hops" while redistributing prefixes learned from these peers. If several peers advertise the same prefix with the same ASN path, then all of them will be configured as "next hops" for routes injected into VNETs, and SDN will distribute outbound traffic between them. If some of them advertise them with longer ASN paths than other peers - then their routes just [won't be injected](https://learn.microsoft.com/en-us/azure/route-server/route-server-faq#if-azure-route-server-receives-the-same-route-from-more-than-one-nva-how-does-it-handle-them).

But wait! What about the traffic symmetry? What about the LB?
Unfortunately, I haven't found any way to ensure the symmetry while keeping the active-active firewall setup. I don't know how to set the "next hop" of the SDN-injected routes to an LB's address, but even if some trick on the firewalls would allow that - it would be useless, because the inbound traffic would flow directly to firewall instances, not to an LB. So nothing would guarantee that if SDN selects firewall instance A for outbound traffic, then VPN Gateway would also select the same firewall instance A for the returning traffic (or vice versa).

So to my dismay, I had to abandon load-balancing traffic between firewalls, switching to an active-standby scheme.

It's done by utilizing a century-old trick of [BGP path prepending](https://networklessons.com/bgp/how-to-configure-bgp-as-path-prepending). The firewall we designate as Active advertises routes to its neighbors - both to VPN Gateway instances as well as to Route Server instances - while prepending its ASN once to their path. The Standby firewall, however, prepends it twice - thus marking itself as less preferable both to VPN Gateway and to the SDN. As a result, prefixes injected into Spoke VNETs will have only IP of the Active firewall as their "next hop".

In case the Standby firewall fails or restores, nothing chanes for the traffic.
In case the Active firewall fails, it stops advertising, its routes are cleared from routing tables of the VPN Gateway and of the SDN and replaced by routes advertised by the Standby. So failover occurs and traffic now flows via the Standby (which is now actually Active).
If the former Active firewall returns to action, then a failback occurs - it now advertises the shorter ASN pathes, so both VPN Gateway and the SDN now prefer it. The former Standby firewall becomes Standby again.

As you see, this scheme is very dynamic, but we have to pay the price of:
- giving up on the distribution of traffic between firewalls, which might affect your network performance (depending on its load);
- paying for another Azure components, which is the Route Server.

Another unpleasant detail is that despite the fact that Route Server advertises all Spokes' prefixes to the firewalls, it doesn't inject into a Spoke prefixes of other peered Spokes (thus upkeeping the non-transitivity property). But we can get around that by advertising a range from our firewalls covering all our Spokes (for instance, `192.168.0.0/18`).

![Routing_with_VPN_Gateway_and_NVA_-_Solution_-_BGP_based drawio](https://github.com/user-attachments/assets/91ceccdf-167c-443d-b794-8b3dd156eb34)


As a bottom line, we have to choose between a simpler, but more limited and/or requiring more manual work setup that allows load-balancing of traffic - and more complex, but also more dynamic setup, which, unfortunately, requires all traffic flowing via one firewall only at each moment. If you have any idea how to combine best features of both - please mail me to [cat@mucius.net](mailto:cat@mucius.net).



***

***

## Firewalls configuration - in case of FortiGates

I've built a proof-of-concept for my BGP-based scheme using one-legged FortiGate VMs as a firewalls.
Here's their configuration, step by step. I show the settings on the 1st FortiGate - their are similar for both FortiGates in all details, except the Route Map - see below.

### The Active FortiGate:

Configuration of a NIC (might also be left with `set mode dhcp` - we reserve the static IP on SDN level, in Azure network card IP configuration):
```
config system interface
    edit port1
        set vdom root
        set ip 192.168.1.11 255.255.255.0
        set allowaccess ping https ssh http
        set type physical
    next
end
```

Setting the SDN (the lowest IP of `Firewalls-subnet = 192.168.1.0/27`) as a default gateway:
```
config router static
    edit 1
        set gateway 192.168.1.1
        set device port1
    next
end
```

Besides, let's set most concrete and specific `/32` routes for important addresses we need to communicate with - the Route Server instances and the VPN Gateway instances - to avoid them being overriden accidentally by other routes:
```
config firewall address
    edit "VPN-Gate-1-IPsec"
        set allow-routing enable
        set subnet 192.168.0.6 255.255.255.255
    next
    edit "VPN-Gate-2-IPsec"
        set allow-routing enable
        set subnet 192.168.0.7 255.255.255.255
    next
    edit "VPN-Gate-1-BGP"
        set allow-routing enable
        set subnet 192.168.0.4 255.255.255.255
    next
    edit "VPN-Gate-2-BGP"
        set allow-routing enable
        set subnet 192.168.0.5 255.255.255.255
    next
    edit "ASR-1-BGP"
        set allow-routing enable
        set subnet 192.168.1.36 255.255.255.255
    next
    edit "ASR-2-BGP"
        set allow-routing enable
        set subnet 192.168.1.37 255.255.255.255
    next
end
config firewall addrgrp
    edit "VPN-Gate-IPsec"
        set allow-routing enable
        set member "VPN-Gate-1-IPsec" "VPN-Gate-2-IPsec"
    next
    edit "VPN-Gate-BGP"
        set allow-routing enable
        set member "VPN-Gate-1-BGP" "VPN-Gate-2-BGP"
    next
    edit "ASR-BGP"
        set allow-routing enable
        set member "ASR-1-BGP" "ASR-2-BGP"
    next
end
config router static
    edit 1
        set gateway 192.168.1.1
        set device "port1"
    next
    edit 2
        set gateway 192.168.1.1
        set device "port1"
        set dstaddr "ASR-BGP"
    next
    edit 3
        set gateway 192.168.1.1
        set device "port1"
        set dstaddr "VPN-Gate-IPsec"
    next
end
```
Static route for `VPN-Gate-BGP` will be configured later, when we'll have a logical interface representing the IPsec tunnels.
 
Now we should peer `Firewalls-VNET` with `VPN-Gateways-VNET` (without the `UseRemoteGateways` & `AllowGatewayTransit` flags - we can't use them with Route Server on one side and with VPN Gateway on another).

After this we can set up the IPsec tunnels.
Note that the Gateway's private IPs used for the tunnels (`192.168.0.6` & `192.168.0.7`) are different from IPs used for BGP peerings (`192.168.0.4` & `192.168.0.5`):
```
config vpn ipsec phase1-interface
    edit VPN-Gate-1
        set interface port1
        set ike-version 2
        set keylife 28800
        set peertype any
        set net-device disable
        set aggregate-member enable
        set proposal aes256-sha256
        set dhgrp 2
        set remote-gw 192.168.0.6
        set psksecret <pre-shared-key>
    next
    edit VPN-Gate-2
        set interface port1
        set ike-version 2
        set keylife 28800
        set peertype any
        set net-device disable
        set aggregate-member enable
        set proposal aes256-sha256
        set dhgrp 2
        set remote-gw 192.168.0.7
        set psksecret <pre-shared-key>
    next
end
config vpn ipsec phase2-interface
    edit VPN-Gate-1
        set phase1name VPN-Gate-1
        set proposal aes256-sha256
        set dhgrp 2
        set keylifeseconds 27000
    next
    edit VPN-Gate-2
        set phase1name VPN-Gate-2
        set proposal aes256-sha256
        set dhgrp 2
        set keylifeseconds 27000
    next
end
```

We set up two tunnels, but unite them into a one "[IPsec aggregate](https://docs.fortinet.com/document/fortigate/6.2.16/cookbook/779544/ipsec-aggregate-for-redundancy-and-traffic-load-balancing)":
```
config system ipsec-aggregate
    edit VPN-Gate
        set member VPN-Gate-1 VPN-Gate-2
    next
end
```

This will bring a new logical interface inside the FortiGate, named after the aggregate. All's left is just to configure an IP for it:
```
config system interface
    edit VPN-Gate
        set vdom root
        set ip 169.254.255.10 255.255.255.255
        set allowaccess ping
        set type tunnel
    next
end
```

It will be configured as `BGP peer IP address` in the `Local Network Gateway` object representing the Fortigate for our VPN Gateway - both its instances will establish BGP connections to this address:

![image](https://github.com/user-attachments/assets/19bb742a-0812-46c3-91d4-eedd5e44642a)

But the tunnels won't go up until they are referenced by FortiGate's policy. So we need to do this. For better flexibility, we'll wrap logical interfaces by security zones:
```
config system zone
    edit Azure_zone
        set interface port1
    next
    edit Remote_zone
        set interface VPN-Gate
    next
end
```

Now we can use the zones in the policy:
```
config firewall policy
    edit 1
        set srcintf Azure_zone Remote_zone
        set dstintf Remote_zone Azure_zone
        set action accept
        set srcaddr all
        set dstaddr all
        set schedule always
        set service ALL
    next
end
```

At this stage, the IPsec tunnels are supposed to be up, but our FortiGate doesn't know that the BGP peering addresses of the VPN Gateway should be reachable by them. We need to tell it by setting up a static route towards the `VPN-Gate-BGP` address group configured above:
```
config router static
    edit 4
        set device VPN-Gate
        set dstaddr VPN-Gate-BGP
    next
end
```

Cool. Now we can establish BGP peerings - both to Route Server and to VPN Gateway, to both instances of each:
```
config router bgp
    set as 65000
    set router-id 192.168.1.11
    set ebgp-multipath enable
    config neighbor
        edit 192.168.1.36
            set ebgp-enforce-multihop enable
            set description Azure-Route-Server-1
            set remote-as 65515
        next
        edit 192.168.1.37
            set ebgp-enforce-multihop enable
            set description Azure-Route-Server-2
            set remote-as 65515
        next
        edit 192.168.0.4
            set ebgp-enforce-multihop enable
            set description Azure-VPN-Gateway-1
            set remote-as 65500
        next
        edit 192.168.0.5
            set ebgp-enforce-multihop enable
            set description Azure-VPN-Gateway-2
            set remote-as 65500
        next
    end
end
```

Now we can verify that the peerings are established by commands like:
```
# get router info bgp neighbor 192.168.1.36 routes
# get router info bgp neighbor 192.168.1.36 advertised-routes
```

As said above, the Route Server doesn't advertise range of one Spoke to others, so we need to advertise a route covering them all. It will be learned by the Route Server and injected into all Spokes. But before it can be advertised by BGP, it must exist in the FortiGate's routing table, so we'll add it statically:
```
config firewall address
    edit Spoke-VNETs-range
        set allow-routing enable
        set subnet 192.168.0.0 255.255.192.0
    next
end
config router static
    edit 5
        set device port1
        set gateway 192.168.1.1
        set dstaddr Spoke-VNETs-range
    next
end
```

Now it can be advertised by BGP:
```
config router bgp
    config network
        edit 1
            set prefix 192.168.0.0 255.255.192.0
        next
    end
end
```


### The Standby FortiGate:

The Standby configuration is similar, with one difference - we need to make advertised ASN path artificially longer. We can do it by applying a Route Map:
```
config router route-map
    edit Extend-AS-Path
        set comments "Artificially make advertised AS Path longer in order to mark this FortiGate as less preferable"
        config rule
            edit 1
                set set-aspath 65000
            next
        end
    next
end
```

Now we can apply it to all BGP peerings:
```
config router bgp
    set as 65000
    set router-id 192.168.1.12
    set ebgp-multipath enable
    config neighbor
        edit 192.168.1.36
            set ebgp-enforce-multihop enable
            set description Azure-Route-Server-1
            set remote-as 65515
            set route-map-out Extend-AS-Path
        next
        edit 192.168.1.37
            set ebgp-enforce-multihop enable
            set description Azure-Route-Server-2
            set remote-as 65515
            set route-map-out Extend-AS-Path
        next
        edit 192.168.0.4
            set ebgp-enforce-multihop enable
            set description Azure-VPN-Gateway-1
            set remote-as 65500
            set route-map-out Extend-AS-Path
        next
        edit 192.168.0.5
            set ebgp-enforce-multihop enable
            set description Azure-VPN-Gateway-2
            set remote-as 65500
            set route-map-out Extend-AS-Path
        next
    end
    config network
        edit 1
            set prefix 192.168.0.0 255.255.0.0
        next
    end
end
```

That's it, folks. :-)