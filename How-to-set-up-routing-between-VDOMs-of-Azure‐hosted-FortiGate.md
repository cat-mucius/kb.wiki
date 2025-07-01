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

#### iBGP

It seems most logical for me in this case to use iBGP (internal BGP), when the "hub" `root` VDOM works as [route reflector](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Configuring-BGP-route-reflector/ta-p/191503), "reflecting" (re-advertising, forwarding) routes between "spoke" VDOMs. This way we can use a single ASN for all VDOMs, while avoiding need to set up full-mesh of BGP peerings, which would require full-mesh of inter-VDOM links.

Another motivation is that BGP is the most versatile of routing protocols, supported (unlike OSPF and the rest) by cloud providers - Azure, AWS, GCP. In this case, we're running in Azure, so in addition to iBGP peerings we can set eBGP (external BGP) peerings with, for instance, VPN Gateway or with Route Server and use these peerings to inject routes into Azure SDN (see https://github.com/cat-mucius/kb/wiki/Dynamic-routing-with-Azure-VPN-Gateway-and-with-traffic-inspection-by-custom-firewall).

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

In `root` VDOM, the policy can be the same, just interfaces will change:
```
        set srcintf A-to-root-S0
        set dstintf B-to-root-S0
```