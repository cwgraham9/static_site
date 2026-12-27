# Networking Basics: Layers, Frames and Packets

[Back to all posts](/)

A network moves data between devices. That job is split into layers, and each layer solves one problem and relies on the layer below it. Once you can place a protocol in its layer, the rest of networking gets much easier to reason about.

## The layers

You will hear about the seven-layer OSI model and the TCP/IP model. For everyday work, this five-layer view covers most of what you need:

![The five layers with example protocols for each](/images/layers.svg)

Engineers still use OSI numbers in conversation. "Layer 2" means switching and MAC addresses, "layer 3" means routing and IP addresses, and "layer 7" means the application.

## Encapsulation

When you load a web page, your computer wraps the data as it passes down the layers:

1. The application creates an HTTP request
2. TCP adds a header with port numbers, making a **segment**
3. IP adds a header with source and destination IP addresses, making a **packet**
4. Ethernet adds a header with MAC addresses and a checksum trailer, making a **frame**
5. The network card sends the frame as electrical, optical or radio signals

The receiver unwraps each layer in reverse order.

## MAC addresses and IP addresses

Every frame on an Ethernet network carries both, and they do different jobs.

- A **MAC address** is 48 bits, such as `00:1a:2b:3c:4d:5e`, and identifies an interface on the local network
- An **IP address**, such as `192.168.10.20`, identifies a host across networks

As a packet crosses several routers, its source and destination IP addresses normally stay the same (NAT is the common exception). The Ethernet header is replaced at every router, because each hop is a new local delivery.

## TCP and UDP

- **TCP** sets up a connection, retransmits lost data and delivers it in order. SSH and traditional HTTPS use it.
- **UDP** sends datagrams with no delivery guarantee and little overhead. DNS queries, voice and QUIC use it.

Both use port numbers so that one host can run many services: 22 for SSH, 53 for DNS, 443 for HTTPS.

## The devices

- A **switch** forwards frames within a network using MAC addresses
- A **router** forwards packets between networks using IP addresses
- A **firewall** permits or denies traffic according to policy

## Key takeaways

- Layers divide the work, and each one adds its own header
- MAC addresses deliver locally, while IP addresses deliver end to end
- Switches work at layer 2 and routers work at layer 3

**Next:** [IP Addressing and Subnetting](/blog/ip-subnetting)
