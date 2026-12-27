# Putting a Website on the Internet

[Back to all posts](/)

You have a website running on a server at home. It loads on your laptop, but nobody else in the world can see it. This post shows what stands in the way and how a visitor's request finds its way to your server.

It helps to read [NAT](/blog/nat) first. You don't need the MPLS posts.

## Why visitors are blocked

Your router shares one public address among all your devices, and it keeps notes on the connections they start. A visitor sends a request to your public address, but nobody inside started that conversation, so the router has no note about this one. It doesn't know which device should get the request, and drops it.

**Port forwarding** is a permanent note that tells the router what to do:

![Without a rule the router drops a visitor's request, and with a port forwarding rule it reaches the web server](/images/nat-forward.svg)

The rule says: "Anything arriving on port 443 goes to the web server at 192.168.10.50." Port 443 is for HTTPS, and port 80 is for plain HTTP.

## The whole journey

People type a name, not an IP address. The Domain Name System (DNS) turns the name into your public address, like a phone book.

![A visitor looks up the site name in DNS, connects to the public address, and the router forwards the request to the web server](/images/website-journey.svg)

1. The visitor asks DNS for `www.example.com`
2. DNS answers with your public address, `203.0.113.10`
3. The visitor's browser connects to that address on port 443
4. Your router forwards the connection to the web server, and the page travels back the same way

## Checklist for exposing a website

1. **Run the web server** and check that it works from inside your network
2. **Give the server a fixed private address** so the forwarding rule keeps pointing to the right place
3. **Forward port 443** on the router, plus port 80 if you want to redirect visitors to HTTPS
4. **Allow the traffic** in the router's firewall and the server's own firewall
5. **Create a DNS record** pointing your name to your public address
6. **Install a TLS certificate** so browsers trust the site, which Let's Encrypt provides for free
7. **Test from outside,** for example on a phone with Wi-Fi turned off

## Configuration

This Cisco IOS rule forwards port 443 to the web server. It builds on the configuration in the NAT post, which sets the inside and outside interfaces.

```
ip nat inside source static tcp 192.168.10.50 443 interface GigabitEthernet0/0 443
```

On a home router, look for a page called "Port forwarding" or "Virtual server".

## Stay safe

Once a port is open, automated scanners will find it, often quickly.

- Open only the ports you need, and never expose your router's admin page
- Keep the server and its software updated
- Put the server on its own [VLAN](/blog/vlans), so a break-in doesn't reach your other devices
- Don't treat NAT as your security, because that is the firewall's job

For anything important, add more layers. [Exposing a Website Safely](/blog/dmz) shows how businesses do it with a firewall, a DMZ and a proxy.

## Do you need to open a port at all?

- **Web hosting or a cloud server** keeps visitors out of your home network entirely, and is the simplest choice for most sites
- **A tunnel service** has your server connect outward to a provider, which passes visitors back through that connection
- **A reverse proxy** receives all the visitors and hands them to the right server, which helps when several sites share one address

## When it doesn't work

- **It works inside but not outside:** check the forwarding rule, both firewalls and whether your internet provider blocks the port
- **It works outside but not inside:** your router may not support NAT loopback, also called hairpin NAT
- **It stopped working one day:** your public address may have changed, and dynamic DNS can keep the name up to date
- **The router's internet address differs from the one websites see:** your provider may be using **carrier-grade NAT**, often with addresses in `100.64.0.0/10`, and port forwarding on your router alone won't work

## With IPv6

The server can have its own public IPv6 address, so there is no port to forward. Allow the traffic through the firewall and point a DNS AAAA record at the server.

## Key takeaways

- DNS turns your site's name into your public address
- A port forwarding rule sends visitors to the right server
- The firewall has to allow them in, and only on the ports you need

**Previous:** [MPLS Layer 3 VPNs](/blog/mpls-l3vpn)

**Next:** [Exposing a Website Safely](/blog/dmz)
