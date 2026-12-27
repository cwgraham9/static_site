# Spanning Tree: Stopping Loops

[Back to all posts](/)

Good networks have redundant links. At layer 2, though, redundancy creates loops, and a loop can take down a network in seconds.

## Why loops are so damaging

Ethernet frames have no time-to-live field. A broadcast caught in a loop circulates until something breaks it, and it is copied each time around. The results are:

- **Broadcast storms** that fill links and overload devices
- **MAC table instability,** as the same address appears on different ports
- **Duplicate frames** arriving at hosts

Spanning Tree Protocol (STP) prevents this by blocking redundant paths and bringing them back when an active path fails.

## How the tree is built

1. Switches elect a **root bridge**, the one with the lowest bridge ID (priority first, then MAC address)
2. Every other switch picks a **root port**, its lowest-cost path to the root
3. Each segment gets one **designated port**, the best way from that segment toward the root
4. Every remaining port is blocked

Classic path costs depend on link speed:

```
10 Mbps     100
100 Mbps    19
1 Gbps      4
10 Gbps     2
```

## Choose your own root

With default settings, every switch has the same priority of 32768 and the lowest MAC address wins. That could be the oldest switch in a closet. Set the root deliberately, usually on a distribution or core switch:

```
! On the primary root
spanning-tree vlan 10,20 priority 4096
!
! On the backup root
spanning-tree vlan 10,20 priority 8192
```

## Rapid Spanning Tree

Original STP (802.1D) can take 30 to 50 seconds to recover from a failure. **Rapid STP** (802.1w) uses a handshake between neighbors and usually recovers in a second or less on point-to-point links. Use it, or Multiple Spanning Tree (MST) when you have a large number of VLANs.

```
spanning-tree mode rapid-pvst
```

## Protecting the edge

```
interface GigabitEthernet1/0/1
 description User port
 spanning-tree portfast
 spanning-tree bpduguard enable
```

- **PortFast** lets a port connected to an end device start forwarding immediately
- **BPDU Guard** disables that port if a switch is plugged into it

Never enable PortFast on an ordinary link to another switch.

## Beyond blocking

A blocked link is unused bandwidth. **Link aggregation** (LACP) bundles several links so that STP sees them as one, and every member carries traffic. Many modern designs go further and route between switches, which keeps layer 2 domains small.

Check your topology with `show spanning-tree` and confirm the root is the switch you intended.

**Previous:** [VLANs and Trunking](/blog/vlans)

**Next:** [Routing Fundamentals](/blog/routing)
