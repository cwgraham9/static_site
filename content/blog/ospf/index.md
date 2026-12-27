# OSPF: Routing Inside Your Network

[Back to all posts](/)

Open Shortest Path First (OSPF) is one of the most widely used interior routing protocols. It is an open standard, it reacts quickly to failures and it scales well when designed sensibly.

## Link state in one minute

OSPF routers don't simply pass along lists of routes. Within an area, each router describes its own links, and those descriptions are flooded to every other router. The process looks like this:

1. Routers discover neighbors by sending Hello packets
2. They exchange link-state advertisements (LSAs)
3. Every router in the area builds an identical database, which is a map of the area
4. Each router runs Dijkstra's shortest path algorithm on that map

## Cost

The metric is **cost**, which is based on bandwidth. The lowest total cost wins. By default, Cisco divides a reference of 100 Mbps by the link speed, with a minimum of 1. That means 100 Mbps, 1 Gbps and 10 Gbps links all cost 1. Raise the reference bandwidth, and use the same value on every router.

## Areas

Large networks are divided into areas to limit flooding and shrink the database. **Area 0** is the backbone, and all other areas connect to it. An **area border router** joins an area to the backbone and can summarize routes between them. Many networks run perfectly well with only area 0.

## Configuration

```
router ospf 1
 router-id 1.1.1.1
 auto-cost reference-bandwidth 100000
 passive-interface default
 no passive-interface GigabitEthernet0/0
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 ip ospf 1 area 0
!
interface GigabitEthernet0/0
 ip address 10.0.12.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
```

Passive interfaces are advertised but don't form neighbor relationships, which is what you want on user-facing networks.

## Designated routers

On a shared Ethernet segment, OSPF elects a **designated router** (DR) and a backup so that every router doesn't have to synchronize with every other. When only two routers share a link, setting the network type to point-to-point skips the election.

## When neighbors won't form

These must match on both sides:

- Area number and area type
- Hello and dead timers
- Subnet and mask, on Ethernet links
- Authentication settings

Router IDs must be **unique**. The state in `show ip ospf neighbor` is a useful clue:

- **Init:** you hear the neighbor, but it hasn't confirmed hearing you
- **2-Way:** normal between two routers that are neither DR nor backup
- **ExStart or Exchange:** if it stays here, suspect an MTU mismatch
- **Full:** the databases are synchronized

OSPF will matter again soon: MPLS relies on an interior protocol like this one to provide its paths.

**Previous:** [Routing Fundamentals](/blog/routing)

**Next:** [BGP](/blog/bgp)
