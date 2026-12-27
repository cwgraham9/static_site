# VLANs and Trunking

[Back to all posts](/)

A VLAN splits one physical switch into several logical ones. Devices in different VLANs cannot reach each other at layer 2, even when they are plugged into the same switch.

## Why use them

- **Smaller broadcast domains,** so hosts see less unwanted traffic
- **Separation** between groups such as staff, guests and voice
- **Flexibility,** because a user's network no longer depends on which switch they connect to

A common design is one IP subnet per VLAN.

## Access ports and trunk ports

![Two switches joined by a trunk carrying VLAN 10 and VLAN 20](/images/trunk.svg)

- An **access port** carries one VLAN and connects to an end device
- A **trunk port** carries many VLANs and connects to another switch, a router or a hypervisor

On a trunk, the switch adds a 4-byte **802.1Q tag** to each frame. The tag holds a 12-bit VLAN ID, so the receiving switch knows where the frame belongs. Usable IDs run from 1 to 4094.

## Configuration

```
vlan 10
 name STAFF
vlan 20
 name GUEST
!
interface GigabitEthernet1/0/1
 switchport mode access
 switchport access vlan 10
!
interface GigabitEthernet1/0/24
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20
```

## The native VLAN

Frames in the **native VLAN** cross an 802.1Q trunk untagged. Both ends must agree on which VLAN that is, or traffic can leak from one VLAN to another. Using an otherwise unused VLAN as the native VLAN is common practice.

## Routing between VLANs

Traffic between VLANs needs a router. You have two usual options:

- **Router on a stick:** one trunk to a router, with a subinterface for each VLAN
- **Layer 3 switch:** a switched virtual interface (SVI) for each VLAN, routed in hardware

```
ip routing
!
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```

Each SVI becomes the default gateway for its VLAN. Remember that routing between VLANs connects them again, so use access lists or a firewall if guests must stay away from staff.

## Common mistakes

- The VLAN is missing from the trunk's allowed list
- The VLAN was never created on one of the switches
- The native VLAN differs between the two ends
- `switchport trunk allowed vlan 30` was used, which **replaces** the list, instead of `switchport trunk allowed vlan add 30`

Check with `show vlan brief` and `show interfaces trunk`.

**Previous:** [How Switches Work](/blog/switching)

**Next:** [Spanning Tree](/blog/spanning-tree)
