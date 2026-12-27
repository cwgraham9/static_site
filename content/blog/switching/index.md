# How Switches Work

[Back to all posts](/)

A switch connects devices on the same local network. Its core job takes three actions: learn, forward and flood.

## Learning

When a frame arrives, the switch reads the **source** MAC address and records it in the MAC address table, along with the port and VLAN. Entries that go quiet are removed, after 300 seconds by default on many platforms.

## Forwarding and flooding

The switch then looks up the **destination** MAC address:

- **Known address:** send the frame out of that one port
- **Unknown address:** flood it out of every other port in the VLAN
- **Broadcast:** always flood it to the VLAN
- **Same port it arrived on:** drop it, since the destination is already on that segment

```
Switch# show mac address-table
Vlan    Mac Address       Type        Ports
----    --------------    --------    -----
  10    001a.2b3c.4d5e    DYNAMIC     Gi1/0/1
  10    001a.2b3c.9f01    DYNAMIC     Gi1/0/2
```

## ARP: finding the MAC address

Hosts usually know the IP address they want, not the MAC address. The Address Resolution Protocol fills the gap for IPv4:

1. Host A broadcasts "Who has 192.168.10.20?"
2. The switch floods the broadcast to every port in the VLAN
3. Host B replies directly to host A with its MAC address
4. Host A caches the answer and sends its frame

If the destination is on another network, the host uses ARP to find its **default gateway** instead. IPv6 uses Neighbor Discovery for the same purpose.

## Collision and broadcast domains

- Each switch port is its own **collision domain**, and full-duplex links have no collisions at all
- All ports in a VLAN share one **broadcast domain**

Too many devices in one broadcast domain means every host has to process everyone else's broadcasts. VLANs solve that, and they are the subject of the next post.

## Basic port setup

```
interface GigabitEthernet1/0/1
 description Accounting PC
 switchport mode access
 switchport access vlan 10
 no shutdown
```

## When something is wrong

- `show interfaces status` shows whether the port is up, plus its speed, duplex and VLAN
- `show mac address-table` shows whether the switch has heard from the device
- `show interfaces` shows error counters, where climbing CRC errors often point to a bad cable or optic

**Previous:** [IP Addressing and Subnetting](/blog/ip-subnetting)

**Next:** [VLANs and Trunking](/blog/vlans)
