In the [Using Policy based routing to overcome VMware network limitations](https://github.com/cat-mucius/kb/wiki/Using-Policy-based-routing-to-overcome-VMware-network-limitations) article I've described how we can overcome 10-NICs limitation on VM-based firewalls (such as FortiGates) in order to filter traffic between hundreds of networks, while disallowing them to bypass the firewall - by deploying additional Linux VMs acting as PBR routers.

As alternative to [Policy-based route](https://github.com/cat-mucius/kb/wiki/Using-Policy-based-routing-to-overcome-VMware-network-limitations), we can use VRF ([Virtual Routing and Forwarding](https://alexkaouris.medium.com/vrfs-quick-intro-f0f7191779d2)) implementation in Linux to achieve similar result with more straightforward configuration.

Each VRF is a separate routing table (or, say, virtual router). We can place each (or several) additional networks in different VRFs, and make the VRFs exchange traffic via FortiGate. This way networks in different VRFs cannot communicate directly, bypassing the FortiGate, although their traffic crosses the same Linux machine.

But unlike the PBR scenario, this requires a separate network interface between the Linux router and the FortiGate. This would be a problem when we were running in NSX-V environment. But, fortunately, NSX-T supports a very useful feature - [Guest VLAN Tagging](https://blogs.vmware.com/cloud-foundation/2025/08/29/from-vlan-tag-to-segment-using-guest-vlan-tagging-in-nsx).

<img width="700" alt="image" src="https://github.com/user-attachments/assets/18e9277a-6c26-41f9-9890-2c1393784aa4" />


So what we can do with NSX-T:

- Create a dedicated network to interconnect our FortiGate (can be cluster; can be another type of firewall) and the additional Linux router VMs;
- Enable [Guest VLAN Tagging](https://blogs.vmware.com/cloud-foundation/2025/08/29/from-vlan-tag-to-segment-using-guest-vlan-tagging-in-nsx) on it;

- On the Linux routers create VLAN-tagged sub-interfaces on the NICs connected to this network;
- Join each such sub-interface to a separate VRF - together with NIC(s) to one or more customer networks connected to its router;

- On the FortiGate, create corresponding VLAN-tagged sub-interfaces on the NIC connected to this network;
- Wrap each or several such sub-interfaces by a [security zone](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/116821/zone) object, according to our network segregation needs.

In comparison to PBR, the benefit of this scheme is that each VRF (or several of them) can be translated on the FortiGate to a separate security zone - while in PBR scenario, we have no choice but treat all networks reached via particular port as a single zone.

Important notice: this is all in assumption that address ranges in different VRFs do not overlap.

<br>

## Practical example

We have a Linux router with three NICs:

- `ens192` - placed in `FortiGate_to_Routers_interlink` network, which has [Guest VLAN Tagging](https://blogs.vmware.com/cloud-foundation/2025/08/29/from-vlan-tag-to-segment-using-guest-vlan-tagging-in-nsx) enabled. FortiGate's `port1` is also joined this network.
- `ens224` - placed in `Customer_A_network_10`
- `ens256` - placed in `Customer_B_network_20`

We reuse the uplink NIC `ens192` for VLAN sub-interfaces belonging to different VRFs. Corresponding sub-interfaces of `port1` are wrapped by different security zones:
| Router uplink interface | Router VRF | FortiGate interface | FortiGate security zone |
| ------------- | ------------- | ------------- | ------------- |
| `ens192`  | `main`  | `port1`  | `Routers_zone`  |
| `ens192.10`  | `Customer_A_VRF`, with `ens224` | `Link_to_VRF_A` upon `port1` with VLAN tag `10` | `Customer_A_zone`  |
| `ens192.20`  | `Customer_B_VRF`, with `ens256` | `Link_to_VRF_B` upon `port1` with VLAN tag `20` | `Customer_B_zone`  |

<br>

### Linux router configuration

First, turn our Linux VM into a router by [turning on IP forwarding](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/load_balancer_administration/s1-lvs-forwarding-vsa) in the `/etc/sysctl.conf` file:
```
net.ipv4.ip_forward = 1
```

Create the management interface - it will also be the parent for all VLAN sub-interfaces:
```
nmcli connection add type ethernet ifname ens192 con-name ens192
nmcli connection modify ens192 ipv4.method manual ipv4.addresses 169.254.0.10/24 ipv4.gateway 169.254.0.1
```

Create `Customer_A_VRF`, then create the uplink VLAN interface, assign IP addresses to it and to the `ens224` NIC, and join them both to this VRF:
```
nmcli connection add type vrf ifname Customer_A_VRF con-name Customer_A_VRF table 10 ipv4.method disabled ipv6.method disabled

nmcli connection add type ethernet ifname ens224 con-name ens224
nmcli connection modify ens224 ipv4.method manual ipv4.addresses 192.168.10.254/24

nmcli connection add type vlan ifname ens192.10 dev ens192 id 10 con-name ens192.10
nmcli connection modify ens192.10 ipv4.method manual ipv4.addresses 169.254.10.10/24 ipv4.gateway 169.254.10.1

nmcli connection modify ens224 master Customer_A_VRF
nmcli connection modify ens192.10 master Customer_A_VRF

nmcli connection up ens224
nmcli connection up ens192.10
nmcli connection up Customer_A_VRF
```

Create `Customer_B_VRF`, then create the uplink VLAN interface, assign IP addresses to it and to the `ens224` NIC, and join them both to this VRF:
```
nmcli connection add type vrf ifname Customer_B_VRF con-name Customer_B_VRF table 20 ipv4.method disabled ipv6.method disabled

nmcli connection add type ethernet ifname ens256 con-name ens256
nmcli connection modify ens256 ipv4.method manual ipv4.addresses 192.168.20.254/24

nmcli connection add type vlan ifname ens192.20 dev ens192 id 20 con-name ens192.20
nmcli connection modify ens192.20 ipv4.method manual ipv4.addresses 169.254.20.10/24 ipv4.gateway 169.254.20.1

nmcli connection modify ens256 master Customer_B_VRF
nmcli connection modify ens192.20 master Customer_B_VRF

nmcli connection up ens256
nmcli connection up ens192.20
nmcli connection up Customer_B_VRF
```

#### Result  - three route tables

The main one - used only for managing the router:
```
$ ip route
default via 169.254.0.1 dev ens192 proto static metric 100
169.254.0.0/24 dev ens192 proto kernel scope link src 169.254.0.10 metric 100
```

Let's list our VRFs:
```
Name              Table
-----------------------
Customer_A_VRF     10
Customer_B_VRF     20
```

Route table of `Customer_A_VRF`:
```
$ ip route show vrf Customer_A_VRF
default via 169.254.10.1 dev ens192.10 proto static metric 401
169.254.10.0/24 dev ens192.10 proto kernel scope link src 169.254.10.10 metric 401
192.168.10.0/24 dev ens224 proto kernel scope link src 192.168.10.254 metric 101
```


Route table of `Customer_B_VRF`:
```
$ ip route show vrf Customer_B_VRF
default via 169.254.20.1 dev ens192.20 proto static metric 402
169.254.20.0/24 dev ens192.20 proto kernel scope link src 169.254.20.10 metric 402
192.168.20.0/24 dev ens256 proto kernel scope link src 192.168.20.254 metric 102
```

Note that each VRF has its own independent “default gateway”, which is another interface on the same FortiGate.

<br>

#### Checking with pings inside VRFs:
```
# ip vrf exec Customer_A_VRF ping 169.254.10.10
PING 169.254.10.10 (169.254.10.10) 56(84) bytes of data.
64 bytes from 169.254.10.10: icmp_seq=1 ttl=255 time=0.484 ms
64 bytes from 169.254.10.10: icmp_seq=2 ttl=255 time=0.312 ms

# ip vrf exec Customer_B_VRF ping 192.168.20.254
PING 192.168.20.254 (192.168.20.254) 56(84) bytes of data.
64 bytes from 192.168.20.254: icmp_seq=1 ttl=255 time=0.078 ms
64 bytes from 192.168.20.254: icmp_seq=2 ttl=255 time=0.063 ms
```

<br>

### FortiGate configuration

Define the interface towards the router(s):
```
config system interface
    edit port1
        set vdom root
        set ip 169.254.0.1 255.255.255.0
        set allowaccess ping
        set type physical
    next
    edit Link_to_VRF_A
        set vdom root
        set ip 169.254.10.1 255.255.255.0
        set allowaccess ping
        set interface port1
        set vlanid 10
    next
    edit Link_to_VRF_B
        set vdom root
        set ip 169.254.20.1 255.255.255.0
        set allowaccess ping
        set interface port1
        set vlanid 20
    next
end
```

Configure static routes towards the customer networks behind the router (in more advanced scenarios, we can use dynamic routing with OSPF or BGP):
```
config firewall address
    edit Customer_A_network_10
        set allow-routing enable
        set subnet 192.168.20.0 255.255.255.0
    next
    edit Customer_B_network_20
        set allow-routing enable
        set subnet 192.168.20.0 255.255.255.0
    next
end
config router static
    edit 15
        set gateway 169.254.10.10
        set device Link_to_VRF_A
        set dstaddr Customer_A_network_10
    next
    edit 16
        set gateway 169.254.20.10
        set device Link_to_VRF_B
        set dstaddr Customer_B_network_20
    next
end
```

Wrap the interfaces defined above by security zones to be referenced in firewall policies:
```
config system zone
    edit Routers_zone
        set interface port1
    next
    edit Customer_A_zone
        set interface Link_to_VRF_A
    next
    edit Customer_A_zone
        set interface Link_to_VRF_B
    next
end
```

<br>

That's it. To achieve High Availability, we can use a pair of routers with VRRP protocol, as shown [in the previous article](https://github.com/cat-mucius/kb/wiki/Using-Policy-based-routing-to-overcome-VMware-network-limitations#resiliency-to-failures).