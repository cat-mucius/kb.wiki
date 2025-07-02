Let's say we have multiple Azure VNETs, traffic between which is forwarded and regulated by a "virtual appliance" - a FortiGate VM. For advanced security, we're interested to segregate these VNETs not just by firewall policy, but by isolating them on the FortiGate in different "virtual domains", VDOMs (acting as multiple routers/firewalls inside the same machine). Each VDOM is assigned a separate vNIC of the FortiGate, to which multiple VNETs can send traffic. Yet, we want to allow some VNETs belonging to different VDOMs to communicate with one another, and also share some access, such as access to Internet.

For instance, we might want to implement something like this:
* VNETs of `VDOM-A` should be able to send traffic to VNETs of `VDOM-B` - but not to VNETs of `VDOM-C`.
* VNETs of all VDOMs should use a shared FortiGate interface (and public IP) to access Internet.

The following is just a proof-of-concept.

(VDOMs can be either work on Layer3 ("NAT") or Layer2 ("transparent", virtual switch). Here we use only "NAT" VDOMs. This doesn't mean that any actual address translation will occur).

***

### Architecture

It's a regular hub-and-spokes scheme, where `FortiGate-VNET (10.66.0.0/22)` is a hub, with these FortiGate interfaces attached:
* `port1: 10.66.0.5/24` - in `FortiGate-Internet-subnet`
* `port2: 10.66.1.5/24` - in `FortiGate-VDOM-A-subnet`
* `port3: 10.66.2.5/24` - in `FortiGate-VDOM-B-subnet`
* `port4: 10.66.3.5/24` - in `FortiGate-VDOM-C-subnet`

and these are spokes peered with it:
* `VDOM-A-VNET01 (10.66.11.0/24)` - its subnets are associated with Route Table making it deliver traffic to `10.66.1.5`
* `VDOM-B-VNET01 (10.66.21.0/24)` - its subnets are associated with Route Table making it deliver traffic to `10.66.2.5`
* `VDOM-C-VNET01 (10.66.31.0/24)` - its subnets are associated with Route Table making it deliver traffic to `10.66.3.5`

Of course, we can also add `VDOM-A-VNET02 (10.66.12.0/24)` using the same FortiGate vNIC and so on.

It's important to enable the "[IP Forwarding](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface?tabs=azure-portal#view-network-interface-settings)" flag for each FortiGate vNIC.

***

### Creation of VDOMs
Our FortiOS is:
```
# get system status
Version: FortiGate-VM64-AZURE v7.6.3,build3510,250415 (GA.F)
First GA patch build date: 240724
```

So commands to switch it to multi-VDOM mode and to define the VDOMs are:
```
config system global
    set vdom-mode multi-vdom
end
config vdom
    edit root
    next
    edit VDOM-A
    next
    edit VDOM-B
    next
    edit VDOM-C
    next
end
```

Moving interfaces to VDOMs:
```
config global
    config system interface
        edit port1
            set vdom root
        next
        edit port2
            set vdom VDOM-A
        next
        edit port3
            set vdom VDOM-B
        next
        edit port4
            set vdom VDOM-C
        next
    end
end
```
The `root` one will be used for FortiGate management and for shared Internet access.

The VDOMs will be [interconnected by internal links](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Create-VDOM-link-interfaces-on-FortiGate-VM-via/ta-p/340136), also reproducing the hub-and-spokes model, where `root` is the hub and other VDOMs are spokes.
(But it's not necessary, nothing prevents us connecting `VDOM-A` to `VDOM-B` directly.)

For each inter-VDOM link, two logical interfaces will be created - if the link is called `xxxxx`, then their names will be `xxxxx0` & `xxxxx1`.
This is why I appended `-S` to the link names, so the interface names will end with `-S0` (side 0) and `-S1` (side 1).
The `-S0` interfaces will be added to the "hub" (the `root` VDOM); the `-S1` ones - to the "spoke" (the other VDOMs).

Inter-VDOM links can be of two types: `ppp` or `ethernet`. Both types can interconnect only two VDOMs (only two logical interfaces are created).
The difference between the two:
* Interfaces of `ppp` link can either be configured with IP addresses or not; we can specify them in static routes without specifying the `gateway` (next hop address); interfaces of `ethernet` link must have IP addresses.
* But `ethernet` interfaces can forward multicast traffic or interconnect Layer2 ("transparent" VDOMs).


```
config global
    config system vdom-link
        edit A-to-root-S
        next
        edit B-to-root-S
        next
        edit C-to-root-S
        next
    end
    config system interface
        edit A-to-root-S0
            set vdom root
            set type vdom-link
        next
        edit A-to-root-S1
            set vdom VDOM-A
            set type vdom-link
        next
        edit B-to-root-S0
            set vdom root
            set type vdom-link
        next
        edit B-to-root-S1
            set vdom VDOM-B
            set type vdom-link
        next
        edit C-to-root-S0
            set vdom root
            set type vdom-link
        next
        edit C-to-root-S1
            set vdom VDOM-C
            set type vdom-link
        next
    end
end
```

***

### Static routing between VDOMs

Here we use `ppp` links, so we don't have to assign IP addresses to their ends.
```
config vdom
    edit root
        config router static
            edit 1
                set gateway 10.66.0.1
                set device port1
            next
            edit 2
                set dst 10.66.1.0 255.255.255.0
                set device A-to-root-S0
            next
            edit 3
                set dst 10.66.2.0 255.255.255.0
                set device B-to-root-S0
            next
            edit 4
                set dst 10.66.3.0 255.255.255.0
                set device C-to-root-S0
            next
            edit 5
                set dst 10.66.11.0 255.255.255.0
                set device A-to-root-S0
            next
            edit 6
                set dst 10.66.21.0 255.255.255.0
                set device B-to-root-S0
            next
            edit 7
                set dst 10.66.31.0 255.255.255.0
                set device C-to-root-S0
            next
        end
    next
    edit VDOM-A
        config router static
            edit 1
                set device A-to-root-S1
            next
            edit 2
                set dst 10.66.11.0 255.255.255.0
                set gateway 10.66.1.1
                set device port2
            next
        end
    next
    edit VDOM-B
        config router static
            edit 1
                set device B-to-root-S1
            next
            edit 2
                set dst 10.66.21.0 255.255.255.0
                set gateway 10.66.2.1
                set device port3
            next
        end
    next
    edit VDOM-C
        config router static
            edit 1
                set device C-to-root-S1
            next
            edit 2
                set dst 10.66.31.0 255.255.255.0
                set gateway 10.66.3.1
                set device port4
            next
        end
    next
end
```

Note: the `.1` addresses (`10.60.0.1` etc., the lowest IP in each VNET's range) belongs to Azure SDN - it's the logical "router" that Azure VMs use to send traffic to other VNETs.

***

### Dynamic routing between VDOMs
To use dynamic routing, first of all we need to define IP addresses on the ends of inter-VDOM links (a narrow `/30` subnet per link).
We can use the link-local [APIPA](https://en.wikipedia.org/wiki/Link-local_address#IPv4) (`169.254.0.0/16`) range:
```
A-to-root-S0, 169.254.1.1/30 <=====> 169.254.1.2/30, A-to-root-S1
B-to-root-S0, 169.254.2.1/30 <=====> 169.254.2.2/30, B-to-root-S1
C-to-root-S0, 169.254.3.1/30 <=====> 169.254.3.2/30, C-to-root-S1
```

Configuration:
```
config system interfaces
    edit A-to-root-S0
        set vdom root
        set ip 169.254.1.1 255.255.255.252
        set type vdom-link
    next
    edit A-to-root-S1
        set vdom VDOM-A
        set ip 169.254.1.2 255.255.255.252
        set allowaccess ping
        set type vdom-link
    next
    edit B-to-root-S0
        set vdom root
        set ip 169.254.2.1 255.255.255.252
        set allowaccess ping
        set type vdom-link
    next
    edit B-to-root-S1
        set vdom VDOM-B
        set ip 169.254.2.2 255.255.255.252
        set allowaccess ping
        set type vdom-link
    next
    edit C-to-root-S0
        set vdom root
        set ip 169.254.3.1 255.255.255.252
        set allowaccess ping
        set type vdom-link
    next
    edit C-to-root-S1
        set vdom VDOM-C
        set ip 169.254.3.2 255.255.255.252
        set allowaccess ping
        set type vdom-link
    next
end
```

Now we reduce static routes to bare minimum. `root` VDOM only has the default route:
```
config router static
    edit 1
        set gateway 10.66.0.1
        set device port1
    next
end
```

Others have static routes to VNETs corresponding to each VDOM - all the rest will be learned dynamically.

`VDOM-A`:
```
config router static
    edit 1
        set dst 10.66.11.0 255.255.255.0
        set gateway 10.66.1.1
        set device port2
    next
end
```

`VDOM-B`:
```
config router static
    edit 1
        set dst 10.66.21.0 255.255.255.0
        set gateway 10.66.2.1
        set device port3
    next
end
```

`VDOM-C`:
```
config router static
    edit 1
        set dst 10.66.31.0 255.255.255.0
        set gateway 10.66.3.1
        set device port4
    next
end
```

Now let's set the dynamic routing protocol.

<br>

#### iBGP

It seems most logical for me in this case to use iBGP (internal BGP), when the "hub" `root` VDOM works as [route reflector](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Configuring-BGP-route-reflector/ta-p/191503), "reflecting" (re-advertising, forwarding) routes between "spoke" VDOMs. This way we can use a single ASN for all VDOMs, while avoiding need to set up full-mesh of BGP peerings, which would require full-mesh of inter-VDOM links.

Another motivation is that BGP is the most versatile of routing protocols, supported (unlike OSPF and the rest) by cloud providers - Azure, AWS, GCP. In this case, we're running in Azure, so in addition to iBGP peerings we can set eBGP (external BGP) peerings with, for instance, [VPN Gateway](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways) or with [Route Server](https://learn.microsoft.com/en-us/azure/route-server/overview) and use these peerings to inject routes into Azure SDN.

You can find an example here - https://github.com/cat-mucius/kb/wiki/Dynamic-routing-with-Azure-VPN-Gateway-and-with-traffic-inspection-by-custom-firewall.

Configuration of route-reflector in the `root` VDOM:
```
config router bgp
    set as 65000
    config neighbor
        edit 169.254.1.2
            set next-hop-self enable
            set next-hop-self-rr enable
            set remote-as 65000
            set route-reflector-client enable
        next
        edit 169.254.2.2
            set next-hop-self enable
            set next-hop-self-rr enable
            set remote-as 65000
            set route-reflector-client enable
        next
        edit 169.254.3.2
            set next-hop-self enable
            set next-hop-self-rr enable
            set remote-as 65000
            set route-reflector-client enable
        next
    end
    config redistribute "connected"
        set status enable
    end
    config redistribute "static"
        set status enable
    end
end
```
Note the `next-hop-self` & `next-hop-self-rr` flags. These are required to set up IP addresses of the `root` side of inter-VDOM links as "next hops" for routes advertised to spokes. By default, iBGP doesn't modify "next hops" of routes it advertises, so without these flags, the spokes won't know how to reach these "next hops", so they simply will ignore these routes and not add them to their routing tables. See more [here](https://community.fortinet.com/t5/FortiGate/Technical-Tip-How-to-modify-BGP-next-hop-for-route-reflector/ta-p/190639).

iBGP settings of the spokes:
```
config vdom
    edit VDOM-A
        config router bgp
            set as 65000
            config neighbor
                edit 169.254.1.1
                    set next-hop-self enable
                    set remote-as 65000
                next
            end
            config redistribute connected
                set status enable
            end
            config redistribute static
                set status enable
            end
        end
    next
    edit VDOM-B
        config router bgp
            set as 65000
            config neighbor
                edit 169.254.2.1
                    set next-hop-self enable
                    set remote-as 65000
                next
            end
            config redistribute connected
                set status enable
            end
            config redistribute static
                set status enable
            end
        end
    next
    edit VDOM-C
        config router bgp
            set as 65000
            config neighbor
                edit 169.254.3.1
                    set next-hop-self enable
                    set remote-as 65000
                next
            end
            config redistribute connected
                set status enable
            end
            config redistribute static
                set status enable
            end
        end
    next
end
```

<br>

**Results:**

In `root` VDOM:
```
FortiGate (root) # get router info routing-table all
Routing table for VRF=0
S*      0.0.0.0/0 [10/0] via 10.66.0.1, port1, [1/0]
C       10.66.0.0/24 is directly connected, port1
B       10.66.1.0/24 [200/0] via 169.254.1.2 (recursive is directly connected, A-to-root-S0), 04:17:20, [1/0]
B       10.66.2.0/24 [200/0] via 169.254.2.2 (recursive is directly connected, B-to-root-S0), 04:17:23, [1/0]
B       10.66.3.0/24 [200/0] via 169.254.3.2 (recursive is directly connected, C-to-root-S0), 04:17:21, [1/0]
B       10.66.11.0/24 [200/0] via 169.254.1.2 (recursive is directly connected, A-to-root-S0), 04:17:20, [1/0]
B       10.66.21.0/24 [200/0] via 169.254.2.2 (recursive is directly connected, B-to-root-S0), 04:17:23, [1/0]
B       10.66.31.0/24 [200/0] via 169.254.3.2 (recursive is directly connected, C-to-root-S0), 04:17:21, [1/0]
C       169.254.1.0/30 is directly connected, A-to-root-S0
C       169.254.2.0/30 is directly connected, B-to-root-S0
C       169.254.3.0/30 is directly connected, C-to-root-S0
```

In spokes:
```
FortiGate (VDOM-A) # get router info routing-table all
Routing table for VRF=0
B*      0.0.0.0/0 [200/0] via 169.254.1.1 (recursive is directly connected, A-to-root-S1), 04:18:05, [1/0]
B       10.66.0.0/24 [200/0] via 169.254.1.1 (recursive is directly connected, A-to-root-S1), 04:18:05, [1/0]
C       10.66.1.0/24 is directly connected, port2
B       10.66.2.0/24 [200/0] via 169.254.1.1 (recursive is directly connected, A-to-root-S1), 04:18:05, [1/0]
B       10.66.3.0/24 [200/0] via 169.254.1.1 (recursive is directly connected, A-to-root-S1), 04:18:05, [1/0]
S       10.66.11.0/24 [10/0] via 10.66.1.1, port2, [1/0]
B       10.66.21.0/24 [200/0] via 169.254.1.1 (recursive is directly connected, A-to-root-S1), 04:18:05, [1/0]
B       10.66.31.0/24 [200/0] via 169.254.1.1 (recursive is directly connected, A-to-root-S1), 04:18:05, [1/0]
C       169.254.1.0/30 is directly connected, A-to-root-S1
B       169.254.2.0/30 [200/0] via 169.254.1.1 (recursive is directly connected, A-to-root-S1), 04:18:05, [1/0]
B       169.254.3.0/30 [200/0] via 169.254.1.1 (recursive is directly connected, A-to-root-S1), 04:18:05, [1/0]
```

Of course, here we advertise all routes to each VDOM just for demonstration. In real life, we would probably want to limit, which routes are known to each VDOM about other VDOMs and also probably to define [ranges of public addresses](https://phoenixnap.com/kb/public-vs-private-ip-address) explicitly instead of `0.0.0.0/0` to spokes - to create isolation on routing level in addition to isolation by firewall policies. We can achieve that with [access-lists](https://docs.fortinet.com/document/fortigate/7.6.3/administration-guide/170065/route-filtering-with-a-distribution-list) or [route-maps](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Create-an-Access-list-on-a-Route-Map-that-would/ta-p/191035).

<br>
<br>

#### OSPF

If our FortiGate resides in environment, where routers use OSPF, it makes sense to utilize the same protocol between its VDOMs as well.

Couple of notes:
- For OSPF, we must define `router-id` for each participating VDOM. In this case, I used addresses assigned to vNICs - `port1`, `port2` etc.
- The meaning of `network` section is totally different from the one in BGP. In BGP it means prefixes to advertise - they must already present in the local routing table. In OSPF these prefixes mark which interfaces should be used for OSPF multicasts. Here addresses on our inter-VDOM links are all from the link-local range `169.254.0.0/16`, so I defined this range in this section.
- The `set default-information-originate always` means that the default route (`0.0.0.0/0`) should be advertised to neighbors - doesn't happen by default.

On the `root` VDOM:
```
config router ospf
    set default-information-originate always
    set router-id 10.66.0.5
    config area
        edit 0.0.0.0
        next
    end
    config network
        edit 1
            set prefix 169.254.0.0 255.255.0.0
        next
    end
    config redistribute "connected"
        set status enable
    end
    config redistribute "static"
        set status enable
    end
end
```
On the spoke VDOMs configuration is the same, just the `router-id` is different and the `default-information-originate` parameter isn't set.

<br>

**Results:**

On the `root` VDOM:
```
FortiGate (root) # get router info routing-table all
Routing table for VRF=0
S*      0.0.0.0/0 [10/0] via 10.66.0.1, port1, [1/0]
C       10.66.0.0/24 is directly connected, port1
O E2    10.66.1.0/24 [110/10] via 169.254.1.2, A-to-root-S0, 05:24:12, [1/0]
O E2    10.66.2.0/24 [110/10] via 169.254.2.2, B-to-root-S0, 05:24:12, [1/0]
O E2    10.66.3.0/24 [110/10] via 169.254.3.2, C-to-root-S0, 05:24:02, [1/0]
O E2    10.66.11.0/24 [110/10] via 169.254.1.2, A-to-root-S0, 05:24:12, [1/0]
O E2    10.66.21.0/24 [110/10] via 169.254.2.2, B-to-root-S0, 05:24:12, [1/0]
O E2    10.66.31.0/24 [110/10] via 169.254.3.2, C-to-root-S0, 05:24:02, [1/0]
C       169.254.1.0/30 is directly connected, A-to-root-S0
C       169.254.2.0/30 is directly connected, B-to-root-S0
C       169.254.3.0/30 is directly connected, C-to-root-S0
```

On a spoke VDOM:
```
FortiGate (VDOM-C) # get router info routing-table all
Routing table for VRF=0
O*E2    0.0.0.0/0 [110/10] via 169.254.3.1, C-to-root-S1, 05:13:20, [1/0]
O E2    10.66.0.0/24 [110/10] via 169.254.3.1, C-to-root-S1, 05:25:02, [1/0]
O E2    10.66.1.0/24 [110/10] via 169.254.3.1, C-to-root-S1, 05:25:02, [1/0]
O E2    10.66.2.0/24 [110/10] via 169.254.3.1, C-to-root-S1, 05:25:02, [1/0]
C       10.66.3.0/24 is directly connected, port4
O E2    10.66.11.0/24 [110/10] via 169.254.3.1, C-to-root-S1, 05:25:02, [1/0]
O E2    10.66.21.0/24 [110/10] via 169.254.3.1, C-to-root-S1, 05:25:02, [1/0]
S       10.66.31.0/24 [10/0] via 10.66.3.1, port4, [1/0]
O       169.254.1.0/30 [110/200] via 169.254.3.1, C-to-root-S1, 05:25:03, [1/0]
O       169.254.2.0/30 [110/200] via 169.254.3.1, C-to-root-S1, 05:25:03, [1/0]
C       169.254.3.0/30 is directly connected, C-to-root-S1
```

***

### Firewall rules

Since traffic between "spoke" VDOMs passes through the "hub" `root` VDOM, firewall policies must be set in every VDOM along the way.
For example, policy allowing traffic from `VDOM-A-VNET01` to `VDOM-B-VNET01` will look like this in `VDOM-A`:
```
config firewall address
    edit VDOM-A-VNET01
        set subnet 10.66.11.0 255.255.255.0
    next
    edit VDOM-B-VNET01
        set subnet 10.66.12.0 255.255.255.0
    next
    edit VDOM-C-VNET01
        set subnet 10.66.13.0 255.255.255.0
    next
end
config firewall addrgrp
    edit Spoke_VNETs
        set member VDOM-A-VNET01 VDOM-B-VNET01 VDOM-C-VNET01
    next
end
config firewall policy
    edit 1
        set name From_VDOM-A_to_VDOM-B
        set srcintf port2
        set dstintf A-to-root-S1
        set action accept
        set srcaddr VDOM-A-VNET01
        set dstaddr VDOM-B-VNET01
        set schedule always
        set service ALL
    next
end
```

In `root` VDOM, the policy can be the same, just interfaces will change. For better flexibility, we can also wrap them in "security zones":
```
config system zone
    edit Internet_zone
        set interface port1
    next
    edit Spokes_zone
        set interface A-to-root-S0 B-to-root-S0 C-to-root-S0
    next
end
config firewall policy
    edit 1
        set name From_A_to_B
        set srcintf Spokes_zone
        set dstintf Spokes_zone
        set action accept
        set srcaddr VDOM-A-VNET01
        set dstaddr VDOM-B-VNET01
        set schedule always
        set service ALL
    next
    edit 2
        set name Spokes_to_Internet
        set srcintf Spokes_zone
        set dstintf Internet_zone
        set action accept
        set srcaddr Spoke_VNETs
        set dstaddr all
        set schedule always
        set service HTTP HTTPS
        set nat enable
    next
end
```

***

### Bottom line

Coupling VDOMs with classical Azure hub-and-spokes model allows us to create very scalable, flexible and secure networking setups. We can segregate environments not just by firewall rules, but also by limiting distribution of routes. We can reduce firewall rulebase by distributing it between VDOMs - all production rules in `prod` VDOM, all rules for tests in the `staging` VDOM and so on, while delegating management of these rules to different teams of administrators. And we can define routes and rules that would be shared between all of the environments.

The biggest problem of the outlined setup is that the FortiGate itself becomes a single-point-of-failure and also, maybe, a performance bottleneck. So this also requires a high availability / load balancing solution, which might depend on the environment (physical, virtualized, type of cloud, etc.) where it lives.