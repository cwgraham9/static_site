# IP Addressing and Subnetting

[Back to all posts](/)

Before a host sends a packet, it asks one question: is the destination on my own network, or do I need a router? The subnet mask provides the answer.

## Network and host portions

An IPv4 address is 32 bits, written as four decimal numbers. The prefix length says how many of those bits identify the network. The rest identify the host.

```
Address:    192.168.10.77/26
Mask:       255.255.255.192
Network:    26 bits
Host:        6 bits
```

Six host bits give 2 to the power of 6, or 64 addresses. The first is the network address and the last is the broadcast address, which leaves 62 for hosts.

## Finding the subnet

The quick method uses the **block size**. Subtract the interesting octet of the mask from 256:

1. The mask is `255.255.255.192`, so the block size is 256 - 192 = 64
2. Subnets start at multiples of 64: 0, 64, 128 and 192
3. The host value 77 falls between 64 and 128, so the subnet is `192.168.10.64/26`

That gives us the full picture:

```
Network address:   192.168.10.64
First host:        192.168.10.65
Last host:         192.168.10.126
Broadcast:         192.168.10.127
```

## Prefixes worth memorizing

```
Prefix   Mask              Addresses   Usable hosts
/24      255.255.255.0     256         254
/25      255.255.255.128   128         126
/26      255.255.255.192   64          62
/27      255.255.255.224   32          30
/28      255.255.255.240   16          14
/29      255.255.255.248   8           6
/30      255.255.255.252   4           2
/31      255.255.255.254   2           2 (point-to-point links)
/32      255.255.255.255   1           1 (single host, loopbacks)
```

## Private address ranges

These ranges can be reused by anyone and are not routed on the public internet:

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

## The default gateway

If the destination is in the same subnet, the host delivers the frame directly. If not, it sends the frame to its **default gateway**, the router interface on its own subnet. A wrong mask or gateway often shows up as "I can reach local devices but nothing else".

## A word on IPv6

IPv6 addresses are 128 bits long, written in hexadecimal, such as `2001:db8:10::20/64`. LAN subnets are normally a /64, so you plan by counting subnets rather than hosts. There is no broadcast, and multicast takes over its jobs.

## Practice

What subnet does `10.1.1.200/28` belong to? The block size is 256 - 240 = 16, and the multiple of 16 at or below 200 is 192. The subnet is `10.1.1.192/28`, with usable hosts from .193 to .206.

**Previous:** [Networking Basics](/blog/network-basics)

**Next:** [How Switches Work](/blog/switching)
