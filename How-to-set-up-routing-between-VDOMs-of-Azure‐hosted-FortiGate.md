Let's say we have multiple Azure VNETs, traffic between which is forwarded and regulated by a "virtual appliance" - a FortiGate VM. For advanced security, we're interested to segregate these VNETs not just by firewall policy, but by isolating them on the FortiGate in different "virtual domains", VDOMs (acting as multiple routers/firewalls inside the same machine). Each VDOM is assigned a separate vNIC of the FortiGate, to which multiple VNETs can send traffic. Yet, we want to allow some VNETs belonging to different VDOMs to communicate with one another, and also share some access, such as access to Internet.

For instance, we might want to implement something like this:
* VNETs of `VDOM-A` should be able to send traffic to VNETs of `VDOM-B` - but not to VNETs of `VDOM-C`.
* VNETs of all VDOMs should use a shared FortiGate interface (and public IP) to access Internet.

