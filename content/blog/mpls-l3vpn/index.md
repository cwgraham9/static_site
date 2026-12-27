# MPLS Layer 3 VPNs

[Back to all posts](/)

A provider has hundreds of customers sharing one core network. Many of them use the same private addresses, and none of them should see each other's traffic. MPLS layer 3 VPNs solve this by combining almost everything covered in this series.

## The roles

![Customer routers connect to provider edge routers, which are joined by a core of provider routers](/images/l3vpn.svg)

- **CE (customer edge):** the customer's router, which needs no knowledge of MPLS
- **PE (provider edge):** connects customers and holds their routes
- **P (provider):** a core router that switches labels and knows nothing about customers

## Three ideas to keep straight

**VRF.** A VRF is a separate routing table on the PE. Each customer connection is placed in one, so two customers can both use `10.0.0.0/8` without conflict.

**Route distinguisher (RD).** Before a customer route enters BGP, the PE puts a 64-bit RD in front of it. `10.1.0.0/16` becomes `64500:1:10.1.0.0/16`, a unique VPNv4 route. The RD only makes routes **unique**.

**Route target (RT).** This is a BGP extended community attached to the route. PEs export routes with an RT and import the RTs they want. The RT controls **which VRFs receive the route**.

## Control plane: sharing the routes

1. CE1 advertises its routes to PE1 using BGP, OSPF or static routing
2. PE1 stores them in the customer's VRF
3. PE1 adds the RD, the RT and a VPN label, then advertises them to PE2 with multiprotocol BGP
4. PE2 imports routes with a matching RT into its own VRF
5. PE2 advertises them to CE2

## Data plane: moving the packets

When a packet arrives from a customer, the ingress PE pushes **two labels**:

- The **outer transport label** takes the packet to the egress PE, and is swapped along the way
- The **inner VPN label** tells the egress PE which VRF or customer interface to use

Core routers look only at the outer label. They carry no customer routes, which is what lets the design scale.

## Configuration on a PE

```
vrf definition CUSTOMER-A
 rd 64500:1
 address-family ipv4
  route-target export 64500:1
  route-target import 64500:1
!
interface GigabitEthernet0/1
 description Link to CE1
 vrf forwarding CUSTOMER-A
 ip address 172.16.1.1 255.255.255.252
!
router bgp 64500
 neighbor 4.4.4.4 remote-as 64500
 neighbor 4.4.4.4 update-source Loopback0
 !
 address-family vpnv4
  neighbor 4.4.4.4 activate
  neighbor 4.4.4.4 send-community extended
 !
 address-family ipv4 vrf CUSTOMER-A
  neighbor 172.16.1.2 remote-as 64510
  neighbor 172.16.1.2 activate
```

Apply `vrf forwarding` before the IP address. On IOS, moving an interface into a VRF removes the address it already had.

## Troubleshooting in order

1. Is the customer route in the local VRF? Use `show ip route vrf CUSTOMER-A`
2. Is it in VPNv4 BGP on both PEs? Use `show bgp vpnv4 unicast all`
3. Do the export and import route targets match?
4. Is there an unbroken LSP between the PE loopbacks? Use `show mpls forwarding-table`
5. Does the far CE have a route back?

If the routes are present but traffic fails, look closely at step 4. BGP can be healthy while the label path is broken.

Two sites using the **same** AS number will also reject each other's routes, because of BGP loop prevention. The provider can fix that with `as-override`.

## Is it private?

An MPLS VPN keeps customers **separate**, but it doesn't encrypt anything. If the data is sensitive, add encryption such as IPsec on top.

## Where to go next

You have gone from a single frame on a cable to a multi-customer provider network. Good topics to explore from here are segment routing, EVPN with VXLAN, and MPLS traffic engineering.

**Previous:** [MPLS](/blog/mpls)

**Next:** [Putting a Website on the Internet](/blog/website-online)
