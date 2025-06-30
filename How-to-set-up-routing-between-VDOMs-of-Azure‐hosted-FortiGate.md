Let's say we have multiple Azure VNETs, traffic between which is forwarded and regulated by a "virtual appliance" - a FortiGate VM. For advanced security, we're interested to segregate these VNETs not just by firewall policy, but by isolating them on the FortiGate in different "virtual domains", VDOMs (acting as multiple routers/firewalls inside the same machine). Each VDOM is assigned a separate vNIC of the FortiGate, to which multiple VNETs can send traffic. Yet, we want to allow some VNETs belonging to different VDOMs to communicate with one another, and also share some access, such as access to Internet.

For instance, we might want to implement something like this:
* VNETs of `VDOM-A` should be able to send traffic to VNETs of `VDOM-B` - but not to VNETs of `VDOM-C`.
* VNETs of all VDOMs should use a shared FortiGate interface (and public IP) to access Internet.

The following is just a proof-of-concept.
<br>

### Architecture

It's a regular hub-and-spokes scheme, where `FortiGate-VNET` is a hub, with these FortiGate interfaces attached:
* `port1: 10.66.0.5/24` - in `FortiGate-Internet-subnet`
* `port2: 10.66.1.5/24` - in `FortiGate-VDOM-A-subnet`
* `port3: 10.66.2.5/24` - in `FortiGate-VDOM-B-subnet`
* `port4: 10.66.3.5/24` - in `FortiGate-VDOM-C-subnet`

and these are spokes peered with it:
* `VDOM-A-VNET01 (10.66.11.0/24)` - its subnets are associated with Route Table making it deliver traffic to `10.66.1.5`
* `VDOM-B-VNET01 (10.66.21.0/24)` - its subnets are associated with Route Table making it deliver traffic to `10.66.2.5`
* `VDOM-C-VNET01 (10.66.31.0/24)` - its subnets are associated with Route Table making it deliver traffic to `10.66.3.5`

Of course, we can also add `VDOM-A-VNET02 (10.66.12.0/24)` using the same FortiGate vNIC and so on.

<br>

### Configuration of VDOMs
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
The `-S0` interfaces will be added to the "hub" (the `root` VDOM); the `-S1` ones - to the "spoke" (the other VDOMs):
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

