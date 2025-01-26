### The problem

Let's say, we want to run a firewall as a virtual machine in a VMware environment (maybe a vCloud Director-based cloud, maybe just on our own ESXi servers) and attach a large number of virtual networks to it. So our firewall (say, FortiGate) would segregate and inspect traffic exchanged between these networks.

One problem with that: every virtual machine is limited by VMware [to 10 network interfaces only](https://configmax.broadcom.com/guest?vmwareproduct=vSphere&release=vSphere%208.0&categories=3-8,1-0,4-0,5-10,5-9,6-0,7-0,8-0,9-0,10-0,11-0,2-0,70-58,71-0), and our firewall is no exception to this.

### The solution I came up with:
- attach up to 9 networks to your firewall.
- use a 10th NIC to attach a network, which will host router VMs, each of which can be attached up to 9 additional networks. Let's call it "firewall uplink network".
- configure these routers to deliver any traffic leaving any of their networks to our firewall for inspection.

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

![Overcoming_VMware_10_NICs_limitation_-_Three_networks_proof-of-concept drawio](https://github.com/user-attachments/assets/492044b1-61e5-44b4-b063-f0a6a8a16fc6)

First, turn our Linux VM into a router by [turning on IP forwarding](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/load_balancer_administration/s1-lvs-forwarding-vsa) in the `/etc/sysctl.conf` file:
```
net.ipv4.ip_forward = 1
```
Reboot the machine, make sure it indeed works a normal router exchanging traffic between networks attached to it.

Now, let's implement our custom, policy-based, routing logic.
We'll do it this way:

- Packet coming from the uplink network will be forwarded according to normal routing table of our Linux VM; this table contains entries for all regular networks attached to the router:
```
192.168.11.0/24 - directly connected
192.168.12.0/24 - directly connected
```
- Packet coming from any of the regular networks, rather, will be served according to a custom routing table, named `To_Outside_via_FortiGate`, which will contain a single entry, telling the router to send any traffic to the firewall:
```
0.0.0.0/0 - via 192.168.10.254
```

First, add an entry for this table to the `/etc/iproute2/rt_tables` file (the number `100` is arbitrary):
```
100 To_Outside_via_FortiGate
```
Reboot the VM, just in case.

Now, we use [NetworkManager](https://networkmanager.dev) to add the entry to this custom table, saying that the firewall should be reached from the `ens192` interface.
Note the `+` sign. It means we are not replacing the regular "default gateway" entry in the main routing table, but only adding another one in another table.
```
# nmcli connection modify ens192 ipv4.routes "0.0.0.0/0 192.168.250.254"
# nmcli connection modify ens192 +ipv4.routes "0.0.0.0/0 192.168.250.254 table=200"
# nmcli connection show ens192 | grep ipv4.routes
ipv4.routes:                            { ip = 0.0.0.0/0, nh = 192.168.250.254 }; { ip = 0.0.0.0/0, nh = 192.168.250.254 table=200 }
```
Result:
```
# ip route show table To_Outside_via_FortiGate
default via 192.168.250.254 dev ens192 proto static metric 100
192.168.250.254 dev ens192 proto static scope link metric 100
```



```
nmcli connection modify ens224 ipv4.routing-rules "priority 201 from 192.168.201.0/24 iif ens224 lookup 200"
nmcli connection modify ens256 ipv4.routing-rules "priority 202 from 192.168.202.0/24 iif ens256 lookup 200"
```

Routes assigned to interfaces:
```
[root@localhost /]# nmcli connection show ens192 | grep ipv4.routes
ipv4.routes:                            { ip = 0.0.0.0/0, nh = 192.168.250.254 }; { ip = 0.0.0.0/0, nh = 192.168.250.254 table=200 }
[root@localhost /]# nmcli connection show ens256 | grep ipv4.routes
ipv4.routes:                            --
[root@localhost /]# nmcli connection show ens224 | grep ipv4.routes
ipv4.routes:            
```

The `To_Outside_via_FortiGate` route table:
```
[root@localhost /]# ip route show table 200
default via 192.168.250.254 dev ens192 proto static metric 100
192.168.250.254 dev ens192 proto static scope link metric 100

```

Routing rules assigned to interfaces:
```
[root@localhost /]# nmcli connection show ens192 | grep ipv4.routing-rules
ipv4.routing-rules:   
[root@localhost /]# nmcli connection show ens224 | grep ipv4.routing-rules
ipv4.routing-rules:                     priority 201 from 192.168.201.0/24 iif ens224 table 200
[root@localhost /]# nmcli connection show ens256 | grep ipv4.routing-rules
ipv4.routing-rules:                     priority 202 from 192.168.202.0/24 iif ens256 table 200

[root@localhost /]# ip rule list
0:      from all lookup local
201:    from 192.168.201.0/24 iif ens224 lookup To_Outside_via_FortiGate
202:    from 192.168.202.0/24 iif ens256 lookup To_Outside_via_FortiGate
32766:  from all lookup main
32767:  from all lookup default
```