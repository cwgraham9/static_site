# BGP: Routing Between Networks

[Back to all posts](/)

The internet is made up of tens of thousands of independent networks, and Border Gateway Protocol (BGP) is how they tell each other what they can reach. OSPF looks for the shortest path. BGP is built to follow **policy**.

## Autonomous systems

An **autonomous system** (AS) is a network under one administration, identified by an AS number. BGP comes in two forms:

- **External BGP (eBGP)** runs between different autonomous systems
- **Internal BGP (iBGP)** runs between routers in the same one

BGP peers are configured by hand and communicate over TCP port 179. Each route carries an **AS path** listing the networks it has crossed. A router that sees its own AS number in the path rejects the route, which prevents loops.

## Choosing the best path

BGP compares attributes in order and stops at the first difference. This is a shortened version of Cisco's list:

1. Highest weight (Cisco only, local to the router)
2. Highest local preference
3. Locally originated routes
4. Shortest AS path
5. Lowest origin type
6. Lowest multi-exit discriminator (MED)
7. eBGP over iBGP
8. Lowest interior cost to the next hop

Use **local preference** to choose how traffic leaves your network. Influencing how it arrives is harder, because other networks make that decision. AS path prepending, MED and more specific prefixes are the usual tools.

## Configuration

```
router bgp 64500
 neighbor 203.0.113.1 remote-as 64501
 neighbor 203.0.113.1 description ISP
 neighbor 2.2.2.2 remote-as 64500
 neighbor 2.2.2.2 update-source Loopback0
 !
 address-family ipv4
  network 198.51.100.0 mask 255.255.255.0
  neighbor 203.0.113.1 activate
  neighbor 203.0.113.1 prefix-list MY-PREFIXES out
  neighbor 2.2.2.2 activate
  neighbor 2.2.2.2 next-hop-self
!
ip prefix-list MY-PREFIXES permit 198.51.100.0/24
```

The `network` statement advertises a prefix only if that exact prefix is already in the routing table.

## Two iBGP rules that catch people out

- **Routes learned from one iBGP peer are not passed to another.** You need a full mesh of iBGP sessions, or route reflectors to avoid one.
- **The next hop isn't changed by default.** Internal routers may not know how to reach your provider's address, and `next-hop-self` fixes that.

## Filter everything

Always filter what you send and what you accept. Without an outbound filter, a customer with two providers can pass routes from one to the other and accidentally offer itself as a transit network. Mistakes like this have caused real internet outages. Maximum-prefix limits and RPKI origin validation add further protection.

## Troubleshooting

- `show ip bgp summary` lists each peer, and a number in the last column means the session is up
- **Active** does not mean working: the router is still trying to connect, so check reachability, addresses and firewalls
- `show ip bgp 198.51.100.0` shows every path for a prefix and which one is best

BGP can also carry much more than internet routes. That flexibility is what makes MPLS VPNs possible.

**Previous:** [OSPF](/blog/ospf)

**Next:** [MPLS](/blog/mpls)
