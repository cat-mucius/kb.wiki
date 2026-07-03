In the [Using Policy based routing to overcome VMware network limitations](https://github.com/cat-mucius/kb/wiki/Using-Policy-based-routing-to-overcome-VMware-network-limitations) article I've described how we can overcome 10-NICs limitation on VM-based firewalls (such as FortiGates) in order to filter traffic between hundreds of networks, while disallowing them to bypass the firewall - by deploying additional Linux VMs acting as PBR routers.

As alternative to [Policy-based route](https://github.com/cat-mucius/kb/wiki/Using-Policy-based-routing-to-overcome-VMware-network-limitations), we can use VRF ([Virtual Routing and Forwarding](https://alexkaouris.medium.com/vrfs-quick-intro-f0f7191779d2)) implementation in Linux to achieve similar result with more straightforward configuration.

Each VRF is a separate routing table (or, say, virtual router). We can place each (or several) additional networks in different VRFs, and make the VRFs exchange traffic via FortiGate. This way networks in different VRFs cannot communicate directly, bypassing the FortiGate, although their traffic crosses the same Linux machine.

But unlike the PBR scenario, this requires a separate network interface between the Linux router and the FortiGate. This would be a problem when we were running in NSX-V environment. But, fortunately, NSX-T supports a very useful feature - [Guest VLAN Tagging](https://blogs.vmware.com/cloud-foundation/2025/08/29/from-vlan-tag-to-segment-using-guest-vlan-tagging-in-nsx).

