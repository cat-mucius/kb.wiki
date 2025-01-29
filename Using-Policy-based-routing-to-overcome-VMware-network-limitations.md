### The problem

Let's say, we want to run a firewall as a 3rd-party virtual machine in a VMware environment (maybe a vCloud Director-based cloud, maybe just on our own ESXi servers) and attach a large number of virtual networks to it. So our firewall (say, FortiGate) would segregate and inspect traffic exchanged between these networks.

One problem with that: every virtual machine is limited by VMware [to 10 network interfaces only](https://configmax.broadcom.com/guest?vmwareproduct=vSphere&release=vSphere%208.0&categories=3-8,1-0,4-0,5-10,5-9,6-0,7-0,8-0,9-0,10-0,11-0,2-0,70-58,71-0), and our firewall is no exception to this.

### The solution I came up with:
- attach up to 9 networks to your firewall. Let's call them "downlink networks".
- use a 10th NIC to attach a network, which will host router VMs, each of which can be attached up to 9 additional networks. Let's call it "firewall uplink network".
- configure these routers to deliver any traffic leaving any of their networks to our firewall for inspection.

![Overcoming_VMware_10_NICs_limitation_-_One_extended_network drawio](https://github.com/user-attachments/assets/84d2dcc2-9eaf-40ea-ba75-759acf17ab98)

This means that our firewall will see traffic from any of these additional networks as arriving to the same port. Which in turn means we won't be able to use ports or "security zones" (that work as "wrappers" for ports) in firewall policies regulating trafffic between these networks. However, we still can rely on source & destination IP addresses.

But what happens if a host in network A attached to a router VM wants to talk to host in network B attached to the same router? How can we make this router to forward their traffic to the firewall rather than pass it between these networks directly?

Regular destination-based IP routing cannot help us out here. But [policy-based routing](https://en.wikipedia.org/wiki/Policy-based_routing) can.

What we need to implement is the following logic:
- if a packet comes from one of regular networks attached to a router, forward it to the firewall;
- if a packet comes from the firewall uplink network, forward it to its destination normally.


### Proof-of-concept

Let's say, we have such a router VM based on Linux (RHEL 8 in my case). It has three NICs:
- `ens192` connects it to a firewall via uplink network `192.168.10.0/24`; its IP `192.168.10.1` serves as a "next hop" for static routes on the firewall covering ranges of the networks interconnected by the router.
- `ens224` connects it to hosts in network `192.168.11.0/24`; its IP `192.168.11.1` serves as a "default gateway" for these hosts.
- `ens256` connects it to hosts in network `192.168.12.0/24`; its IP `192.168.12.1` serves as a "default gateway" for these hosts.

The router is configured with firewall's address `192.168.10.254` as its "default gateway".

![Overcoming_VMware_10_NICs_limitation_-_Three_networks_proof-of-concept drawio](https://github.com/user-attachments/assets/577fd8c6-3f1d-4f7d-b719-64bc8f6d960a)


First, turn our Linux VM into a router by [turning on IP forwarding](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/load_balancer_administration/s1-lvs-forwarding-vsa) in the `/etc/sysctl.conf` file:
```
net.ipv4.ip_forward = 1
```

Besides, disable the Linux firewall, if running - we don't want any stateful logic here, our router should handle packets without any assumptions about past or future packets:
```
# systemctl stop firewalld
# systemctl disable firewalld
Removed /etc/systemd/system/multi-user.target.wants/firewalld.service.
Removed /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.
```

Reboot the machine, make sure it indeed works a normal router exchanging traffic between networks attached to it.

Now, let's implement our custom, policy-based, routing logic.
We'll do it this way:

- Packet coming from the uplink network will be forwarded according to normal routing table of our Linux VM named `main`; this table contains entries for all regular networks attached to the router:
```
192.168.11.0/24 - directly connected
192.168.12.0/24 - directly connected
```
- Packet coming from any of the regular networks, rather, will be served according to a custom routing table, named `To_Outside_via_FortiGate`, which will contain a single entry, telling the router to send any traffic to the firewall:
```
0.0.0.0/0 - via 192.168.10.254
```

![Overcoming_VMware_10_NICs_limitation_-_Two_routing_tables drawio](https://github.com/user-attachments/assets/856ecf3d-61f1-4169-8195-546e461d258f)


#### Adding custom routing table

Add an entry for this table to the `/etc/iproute2/rt_tables` file (the number `100` is arbitrary):
```
100 To_Outside_via_FortiGate
```
Reboot the VM, just in case.

<br>

#### Setting IP routes:

Now, we use [NetworkManager](https://networkmanager.dev) to add the entry to this custom table, saying that the firewall should be reached from the `ens192` interface.
Note the `+` sign. It means we are not replacing the regular "default gateway" entry in the `main` routing table, but only adding another one in another table.
```
# nmcli connection modify ens192 ipv4.routes "0.0.0.0/0 192.168.10.254"
# nmcli connection modify ens192 +ipv4.routes "0.0.0.0/0 192.168.10.254 table=100"

# nmcli connection show ens192 | grep ipv4.routes
ipv4.routes:                            { ip = 0.0.0.0/0, nh = 192.168.10.254 }; { ip = 0.0.0.0/0, nh = 192.168.10.254 table=100 }
# nmcli connection show ens224 | grep ipv4.routes
ipv4.routes: 
# nmcli connection show ens256 | grep ipv4.routes
ipv4.routes:                            --
```

Result:
```
# ip route show table main
default via 192.168.10.254 dev ens192 proto static metric 100
192.168.10.0/24 dev ens192 proto kernel scope link src 192.168.10.1 metric 100
192.168.11.0/24 dev ens224 proto kernel scope link src 192.168.11.1 metric 101
192.168.12.0/24 dev ens256 proto kernel scope link src 192.168.12.1 metric 102

# ip route show table To_Outside_via_FortiGate
default via 192.168.10.254 dev ens192 proto static metric 100
192.168.10.254 dev ens192 proto static scope link metric 100
```

#### Setting IP rules:

Now all's left is to make packets arriving to interfaces of regular networks to be handled by our custom `To_Outside_via_FortiGate` table:
```
nmcli connection modify ens224 ipv4.routing-rules "priority 11 from 192.168.11.0/24 iif ens224 lookup 100"
nmcli connection modify ens256 ipv4.routing-rules "priority 12 from 192.168.12.0/24 iif ens256 lookup 100"
```

Result:
```
# ip rule list
0:      from all lookup local
11:     from 192.168.11.0/24 iif ens224 lookup To_Outside_via_FortiGate
12:     from 192.168.12.0/24 iif ens256 lookup To_Outside_via_FortiGate
32766:  from all lookup main
32767:  from all lookup default
```

Reboot the VM.

#### Setting routes on the firewall

Of course, we should tell our firewall which networks reside behind each such router. We can just use static routing (or we can run some dynamic protocol between our firewall and the routers).
On FortiGate, we can set up a single entry for each router by grouping the network ranges:
```
config firewall address
    edit Network_11
        set subnet 192.168.11.0/24
        set allow-routing enable
    next
    edit Network_12
        set subnet 192.168.12.0/24
        set allow-routing enable
    next
end
config firewall addrgrp
    edit Networks_behind_router_001
        set member Network_11 Network_12
        set allow-routing enable
    next
end
config router static
    edit 0
        set dstaddr Networks_behind_router_001
        set gateway 192.168.10.1
        set device port10
    next
end
```


#### Verification

Use `tcpdump` on the router VM or `diagnose sniffer packet` on the FortiGate to verify that the traffic between hosts in different networks indeed flows via our firewall.

<br>

### Resiliency to failures

Of course, there's a problem with our configuration - each router VM represents a single point of failure for its networks. If it's down, all its networks are disconnected from the world and from each other.

To avoid that, we can set up a pair of routers for each set of networks, when this pair runs VRRP protocol (using `keepalived` daemon, as explained in https://www.redhat.com/en/blog/ha-cluster-linux). Hosts in the networks, as well as the firewall, should use VRRP floaitng addresses passing between the routers instead of routers' static IP addresses. We can even achieve some distribution of load by assigning VRRP addresses of different networks to different routers. If a router keeping particular VRRP addresses will fail, then the other router will assign them to itself and the traffic will continue flowing.

Note that since we have a single uplink interface towards our firewall, any traffic incoming from the firewall will be handled by the same router.
However, we can distribute traffic coming from downlink networks between the routers, by making these routers to hold VRRP "master" role for different sets of downlinks.

If possible, we should set up anti-affinity rules to verify that members of each such pair run on different physical hosts.


#### Sample setup:

`Router01`:
```
192.168.10.11 - interface ens192, uplink to firewall
192.168.11.11 - interface ens224, 1st downlink
192.168.12.11 - interface ens256, 2nd downlink
```

`Router02`:
```
192.168.10.12 - interface ens192, uplink to firewall
192.168.11.12 - interface ens224, 1st downlink
192.168.12.12 - interface ens256, 2nd downlink
```

VRRP floating addresses:
```
192.168.10.1 - used by the firewall to deliver traffic towards downlink networks behind our routers
192.168.11.1 - used by 1st downlink hosts as "default gateway"
192.168.12.1 - used by 2nd downlink hosts as "default gateway"
```
<br>

This is how we can configure this with [keepalived](https://www.keepalived.org) daemon, [following this example](https://www.redhat.com/en/blog/keepalived-basics):

The `/etc/keepalived/keepalived.conf` file on `Router01`:
```
vrrp_instance ens192 {
        state MASTER
        interface ens192
        virtual_router_id 10
        priority 200
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass <long_password>
        }
        virtual_ipaddress {
              192.168.10.1/24
        }
}
vrrp_instance ens224 {
        state MASTER
        interface ens224
        virtual_router_id 11
        priority 200
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass <long_password>
        }
        virtual_ipaddress {
              192.168.11.1/24
        }
}
vrrp_instance ens256 {
        state MASTER
        interface ens256
        virtual_router_id 12
        priority 100
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass <long_password>
        }
        virtual_ipaddress {
              192.168.12.1/24
        }
}
```
<br>

The `/etc/keepalived/keepalived.conf` file on `Router02` - the same, just the `priority` values are opposite:
```
vrrp_instance ens192 {
        state MASTER
        interface ens192
        virtual_router_id 10
        priority 100
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass <long_password>
        }
        virtual_ipaddress {
              192.168.10.1/24
        }
}
vrrp_instance ens224 {
        state MASTER
        interface ens224
        virtual_router_id 11
        priority 100
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass <long_password>
        }
        virtual_ipaddress {
              192.168.11.1/24
        }
}
vrrp_instance ens256 {
        state MASTER
        interface ens256
        virtual_router_id 12
        priority 200
        advert_int 1
        authentication {
              auth_type PASS
              auth_pass <long_password>
        }
        virtual_ipaddress {
              192.168.12.1/24
        }
}
```

Note the the configurations are identical - but on `Router01` is the preferred master for the uplink and the 1st downlink, and `Router02` is the preferred master for the 2nd downlink (because of the `priority` values). This means the traffic won't flow symmetrically:

![Overcoming_VMware_10_NICs_limitation_-_Resiliency drawio](https://github.com/user-attachments/assets/a635da8e-2c03-4403-9253-ad8fa684c6ca)

We can see it also by checking which router keeps the floating IPs:
```
[root@Router01 /]# ip -brief address show
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens192           UP             192.168.10.241/24 192.168.10.1/24 fe80::250:56ff:fe01:37f5/64
ens224           UP             192.168.11.241/24 192.168.11.1/24 fe80::250:56ff:fe01:37f7/64
ens256           UP             192.168.12.241/24 fe80::250:56ff:fe01:37f6/64

[root@Router02 vladimir]# ip -brief address show
lo               UNKNOWN        127.0.0.1/8 ::1/128
ens192           UP             192.168.10.242/24 fe80::250:56ff:fe01:3811/64
ens224           UP             192.168.11.242/24 fe80::d0af:5280:39cb:1e53/64
ens256           UP             192.168.12.242/24 192.168.202.254/24 fe80::1cc7:4877:fa3e:4a5b/64
```

If we want simplicity and symmetry, then we should assign the master role to one of the routers, by giving it largest `priority` values on all interfaces.

In case of a failure, failover happens very fast.
In cse of a router returning to action, failback occurs automatically - holder of the highest `priority` wins.

That's it, mischied managed. :-)