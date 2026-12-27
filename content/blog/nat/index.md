# NAT: Sharing One Public Address

[Back to all posts](/)

Your laptop probably has an address like `192.168.10.20`. So do millions of others. That address can't be used on the internet, yet you can still load any website. Network Address Translation (NAT) makes that work.

## Private inside, public outside

Think of an apartment building. The building has one street address that the whole city can use. Inside, each home has its own apartment number, which means nothing without the street address.

- The **public IP address** is the street address, and it is unique on the internet
- The **private IP address** is the apartment number, and other buildings can reuse it
- The **router** is the front desk, passing mail between the two

## Going out: how you reach a website

![A laptop sends a request through a router, which replaces the private source address with its public address](/images/nat-outbound.svg)

1. Your laptop sends a request from its private address, `192.168.10.20`
2. The router replaces that with its public address, `203.0.113.10`, and writes down the change
3. The website replies to the public address
4. The router checks its notes and passes the reply to your laptop

The website only ever sees the public address.

## Many devices, one address

What if a laptop, a phone and a TV are all online at once? The router tells them apart by **port number**. Each connection gets its own port on the public side.

![Three devices share one public address, each with a different public port](/images/nat-ports.svg)

This is called **port address translation** (PAT), or NAT overload. It is what home routers do, and most people simply call it NAT.

## Three kinds of NAT

- **Static NAT** permanently pairs one private address with one public address
- **Dynamic NAT** lends out addresses from a pool of public ones
- **PAT** shares one public address among many devices using ports, and is by far the most common

## Configuration

This Cisco IOS example lets everyone on the inside network share the router's public address:

```
interface GigabitEthernet0/0
 description Internet
 ip nat outside
!
interface GigabitEthernet0/1
 description Inside network
 ip nat inside
!
access-list 1 permit 192.168.10.0 0.0.0.255
!
ip nat inside source list 1 interface GigabitEthernet0/0 overload
```

Use `show ip nat translations` to see the router's notes. If the list is empty, check that the inside and outside interfaces are the right way round and that the access list matches your network.

## Carrier-grade NAT

Public IPv4 addresses are scarce, so some internet providers run NAT as well. Your router then gets a shared address, often in `100.64.0.0/10`, and your traffic is translated twice. Browsing works as usual, but hosting something at home gets harder.

## What about IPv6?

IPv6 has enough addresses for every device to have a public one, so it normally doesn't need NAT. A firewall still decides what is allowed in.

## NAT is not a firewall

NAT does stop most unexpected inbound traffic, because the router has no note telling it where to send it. That is a side effect, not a security policy, so use a firewall as well.

It also means that nobody outside can reach a server on your network until you allow it. [Putting a Website on the Internet](/blog/website-online) shows how to do that.

## Key takeaways

- NAT lets many private devices share one public address
- Port numbers keep their connections apart
- Replies get back in because the router remembers the outbound connection

**Previous:** [BGP](/blog/bgp)

**Next:** [MPLS](/blog/mpls)
