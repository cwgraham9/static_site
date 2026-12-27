# MPLS: Forwarding with Labels

[Back to all posts](/)

In ordinary IP routing, every router looks up the destination address of every packet. Multiprotocol Label Switching (MPLS) does that classification once, at the edge. After that, the core forwards on a short label.

Speed was an early selling point, but modern hardware routes IP at line rate too. MPLS remains popular for what it enables: **VPNs, traffic engineering and a core that doesn't need customer routes**.

## The label

The MPLS header is 32 bits and sits between the layer 2 and layer 3 headers, which is why MPLS is often called "layer 2.5".

```
Label            20 bits   The forwarding value
Traffic class     3 bits   Quality of service
Bottom of stack   1 bit    Set on the last label
TTL               8 bits   Loop protection
```

Labels can be **stacked**. The outer label moves the packet across the core, and inner labels can identify a service such as a VPN.

## Following a packet

![A packet gets a label at PE1, a new label at P1, and loses the label at P2 before reaching PE2](/images/mpls-path.svg)

1. **Push:** the ingress provider edge router (PE1) adds label 100
2. **Swap:** provider router P1 replaces label 100 with 200
3. **Pop:** provider router P2 removes the label
4. **Deliver:** the egress router (PE2) receives a plain IP packet and routes it

The whole route is a **label switched path** (LSP). It runs in one direction only, so return traffic uses a separate LSP. Labels are normally significant only to the router that assigned them, which is why the value changes along the way.

Removing the label one hop early is called **penultimate hop popping**. It saves the egress router from doing two lookups. PE2 requests it by advertising the special implicit null label, value 3.

## Where labels come from

- **LDP** assigns labels to prefixes and follows the paths chosen by your interior protocol
- **RSVP-TE** signals paths that can follow explicit routes and reserve bandwidth
- **Segment routing** distributes label information in OSPF or IS-IS itself, so no separate label protocol is needed
- **BGP** distributes labels for services such as VPNs

## Configuration with LDP

Start with a working interior protocol, such as the OSPF setup from part 7. Then enable MPLS on the core links:

```
mpls label protocol ldp
mpls ldp router-id Loopback0 force
!
interface GigabitEthernet0/0
 description Core link to P1
 ip address 10.0.12.1 255.255.255.252
 mpls ip
```

## Checking your work

```
show mpls interfaces
show mpls ldp neighbor
show mpls forwarding-table
traceroute mpls ipv4 4.4.4.4/32
```

## Common problems

- **LDP neighbors don't come up:** each router needs a route to the other's LDP transport address, usually its loopback
- **Large packets fail but small ones work:** each label adds 4 bytes, so raise the MTU on core links
- **The LSP breaks partway:** a core interface is missing `mpls ip`, so the packet continues without a label
- **Loopback prefixes don't match:** OSPF advertises loopbacks as a /32 by default, so configure them with a /32 mask

**Previous:** [BGP](/blog/bgp)

**Next:** [MPLS Layer 3 VPNs](/blog/mpls-l3vpn)
