# Routing Fundamentals

[Back to all posts](/)

Switches deliver traffic within a network. Routers move it between networks. Each router makes its own decision, one hop at a time, using its routing table.

## What a router does with a packet

1. Checks that the frame is addressed to it, then removes the Ethernet header
2. Looks up the destination IP address in its routing table
3. Lowers the time to live (TTL) by one, and drops the packet if it reaches zero
4. Finds the MAC address of the next hop
5. Builds a new Ethernet header and sends the frame

The TTL is why a routing loop is less destructive than a switching loop: looped packets eventually expire.

## Reading the routing table

```
R1# show ip route
C    10.0.12.0/30 is directly connected, GigabitEthernet0/0
S    10.20.0.0/16 [1/0] via 10.0.12.2
O    10.20.5.0/24 [110/20] via 10.0.13.2, GigabitEthernet0/1
S*   0.0.0.0/0 [1/0] via 203.0.113.1
```

The letter shows where the route came from: connected, static or OSPF. The brackets show administrative distance and metric.

## How the best route is chosen

**Between routes in the table, the longest prefix wins.** A packet to `10.20.5.9` matches three of the routes above: the /24, the /16 and the default route. The /24 is the most specific, so the router uses it.

**When several sources offer the same prefix,** the router first has to decide which one to install:

- **Administrative distance** ranks the sources, and lower is better
- **Metric** breaks ties between routes from the same protocol

Cisco's default administrative distances:

```
Connected       0
Static          1
External BGP    20
EIGRP           90
OSPF            110
IS-IS           115
RIP             120
Internal BGP    200
```

## Static routes

```
! Reach a remote network
ip route 10.20.0.0 255.255.0.0 10.0.12.2
!
! Default route
ip route 0.0.0.0 0.0.0.0 203.0.113.1
!
! Backup default route with a higher distance
ip route 0.0.0.0 0.0.0.0 198.51.100.1 250
```

The last example is a **floating static route**. It appears in the table only when the primary route goes away.

## Static or dynamic?

- **Static routes** are simple and predictable, and work well for small sites and default routes
- **Dynamic protocols** discover networks and route around failures automatically

Dynamic protocols fall into two groups. **Interior** protocols such as OSPF and IS-IS run inside one organization. **BGP** is the exterior protocol that connects organizations.

## Remember the return path

Routing works in each direction separately. If a ping fails, the request may be arriving perfectly well while the far router has no route back. Check the tables at both ends before changing anything.

**Previous:** [Spanning Tree](/blog/spanning-tree)

**Next:** [OSPF](/blog/ospf)
