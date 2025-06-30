Let's say we have multiple Azure VNETs, traffic between which is forwarded and regulated by a "virtual appliance" - a FortiGate VM. For advanced security, we're interested to segregate these VNETs not just by firewall policy, but by isolating them on the FortiGate in different "virtual domains", VDOMs (acting as multiple routers/firewalls inside the same machine). Each VDOM is assigned a separate vNIC of the FortiGate, to which multiple VNETs can send traffic. Yet, we want to allow some VNETs belonging to different VDOMs to communicate with one another, and also share some access, such as access to Internet.

For instance, we might want to implement something like this:
* VNETs of `VDOM-A` should be able to send traffic to VNETs of `VDOM-B` - but not to VNETs of `VDOM-C`.
* VNETs of all VDOMs should use a shared FortiGate interface (and public IP) to access Internet.

The following is just a proof-of-concept.
<br>

### Architecture

It's a regular hub-and-spokes scheme, where `FortiGate-VNET` is a hub, with these FortiGate interfaces attached:
* `10.66.0.5/24` - in `FortiGate-Internet-subnet`
* `10.66.1.5/24` - in `FortiGate-VDOM-A-subnet`
* `10.66.2.5/24` - in `FortiGate-VDOM-B-subnet`
* `10.66.3.5/24` - in `FortiGate-VDOM-C-subnet`

and these are spokes peered with it:
* `VDOM-A-VNET01 (10.66.11.0/24)` - its subnets are associated with Route Table making it deliver traffic to `10.66.1.5`
* `VDOM-B-VNET01 (10.66.21.0/24)` - its subnets are associated with Route Table making it deliver traffic to `10.66.2.5`
* `VDOM-C-VNET01 (10.66.31.0/24)` - its subnets are associated with Route Table making it deliver traffic to `10.66.3.5`

Of course, we can also add `VDOM-A-VNET02 (10.66.12.0/24)` using the same FortiGate vNIC and so on.


