# Exposing a Website Safely: Firewall, DMZ and Proxy

[Back to all posts](/)

Port forwarding gets a website online, but it sends strangers straight to a server on your own network. If that server is broken into, the attacker is already inside. Businesses put layers in between, so one failure doesn't expose everything.

This post builds on [Putting a Website on the Internet](/blog/website-online).

## Think of an office building

- The **firewall** is the security guard, checking who may go through each door
- The **DMZ** is the reception area, where visitors are allowed but the offices are not
- The **reverse proxy** is the receptionist, who takes each request and passes it on
- The **internal network** is the locked office area, where visitors never go

## The three zones

DMZ stands for demilitarized zone. It is a separate network for anything the internet is allowed to reach.

![A firewall connects three zones: the internet, a DMZ holding the reverse proxy, and an internal network holding the web server and database](/images/dmz-zones.svg)

The web server and database are **not** in the DMZ. Only the proxy is. All traffic between zones has to pass through the firewall. Visitors get as far as the proxy (blue arrows), and the proxy then makes its own request to the web server (orange arrows).

Some companies use two firewalls, one on each side of the DMZ. One firewall with three zones is simpler and very common.

## What each layer does

**CDN and web application firewall (WAF).** Many sites add this service in front of everything. The CDN makes the site faster and absorbs floods of traffic, and the WAF filters out web attacks. Both are explained below.

**Firewall.** It allows only the connections you list, and blocks everything else. It also remembers approved connections, so replies are let through automatically.

**Reverse proxy.** Visitors connect to the proxy, never to the web server. It handles HTTPS, can limit how fast one visitor sends requests, and can share the load across several web servers. NGINX, HAProxy, Envoy and Traefik are popular choices.

## What is a CDN?

A **content delivery network** is a large group of servers spread around the world. Each one keeps copies of your images, stylesheets and other files, so visitors get them from somewhere nearby.

![Visitors in three regions each load files from a nearby CDN server, and the CDN contacts your site only when it needs a fresh copy](/images/cdn.svg)

Think of a chain of local shops supplied by one warehouse. Customers go to the shop around the corner, and the shop only calls the warehouse when it runs out.

- **Faster pages,** because the files travel a shorter distance
- **Less work for your server,** because the CDN answers many requests itself
- **Protection from floods,** because a large network can absorb denial-of-service traffic that would overwhelm one site
- **A hidden address,** because DNS points to the CDN instead of to you

Pages that are different for each person, such as a shopping cart, usually aren't stored. The CDN passes those requests on to your site.

**Examples of CDNs:**

- Cloudflare
- Akamai
- Amazon CloudFront
- Fastly
- Google Cloud CDN
- Azure Front Door
- Bunny CDN

## What is a WAF?

A **web application firewall** reads the web request itself. An ordinary firewall mostly looks at addresses and ports, so it sees "port 443, allowed". A WAF looks at what the visitor is actually asking for.

![The WAF lets a normal page request through to the website and blocks a request that contains an attack](/images/waf.svg)

A regular firewall checks the address on an envelope. A WAF opens the envelope and reads the letter. To do that with HTTPS, it has to sit where the traffic is decrypted, such as at the CDN or the proxy.

It looks for things like:

- **SQL injection,** where an attacker hides database commands in a form or web address
- **Cross-site scripting,** where an attacker tries to plant code that runs in other visitors' browsers
- **Known exploits** aimed at popular software
- **Bad bots** and people guessing passwords over and over

A WAF can block a real visitor by mistake, so start in a log-only mode, review what it would have blocked, then turn blocking on. It also doesn't replace fixing the flaws in your website.

**Examples of WAFs:**

- Cloudflare WAF
- AWS WAF
- Azure Web Application Firewall
- Google Cloud Armor
- Akamai App &amp; API Protector
- Imperva WAF
- F5 BIG-IP Advanced WAF
- ModSecurity or Coraza with the OWASP CRS (Core Rule Set), which are all free and open source

Many companies sell both as one service, which is why the two are often drawn as a single box. For a small site, that is usually the easiest way to start.

## Following a request

![A request passes from the visitor through the CDN and WAF, the firewall and the reverse proxy, then through the firewall again to the web server](/images/dmz-request.svg)

1. The visitor's browser looks up the site in DNS and connects to the CDN
2. The CDN and WAF check the request and pass it to your public address
3. The firewall allows port 443, but only to the proxy in the DMZ
4. The proxy decrypts the request, checks it and opens a **new** connection toward the web server
5. The firewall checks that connection too, and allows it only from the proxy to the web server
6. The web server builds the page, asking the database if it needs to, and the reply goes back the same way

The picture shows the firewall twice because the request passes through it twice, but it can be the same device. The visitor's connection ends before it reaches your internal network. That is the main idea.

## The firewall rules

![The internet may reach the proxy and the proxy may reach the web server, but the internet can't reach the internal network and the proxy can't reach the database](/images/dmz-rules.svg)

Written as a rule list, checked from top to bottom:

```
From            To                      Port    Action
CDN addresses   Proxy  192.168.50.10    443     Allow
Proxy           Web    192.168.60.20    8080    Allow
Admin network   Proxy  192.168.50.10    22      Allow
Any             Any                     Any     Deny and log
```

The last rule is the important one. It is called **default deny**: if you didn't list it, it doesn't happen. If you don't use a CDN, the first rule allows any address instead.

The database sits next to the web server here, so its own host firewall should accept connections only from the web server. Larger networks give databases a separate zone.

## A simple proxy configuration

This NGINX example accepts HTTPS from visitors and passes requests to the web server:

```
server {
    listen 443 ssl;
    server_name www.example.com;
    ssl_certificate     /etc/nginx/certs/example.crt;
    ssl_certificate_key /etc/nginx/certs/example.key;
    #
    location / {
        proxy_pass http://192.168.60.20:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The forwarded headers tell the web server about the original visitor, since it otherwise sees only the proxy. To keep this example short, the inner connection uses plain HTTP. Many organizations encrypt that part as well, and you should if the data is sensitive.

## What if the proxy is hacked?

This is where the design pays off. An attacker who takes over the proxy can:

- See traffic that passes through the proxy, which is serious
- Reach the web server on one port

They can't connect directly to the database, staff computers or anything else inside. Blocked attempts appear in the firewall log, giving you a chance to notice. The layers don't make a break-in impossible, but they limit the damage.

## How this looks today

The idea is decades old, but the way people build it has changed:

- **In the cloud,** a public subnet with a load balancer plays the part of the DMZ, private subnets hold the servers, and security groups act as the firewall
- **With an outbound tunnel,** a small connector calls out to a provider, so no inbound port is open at all
- **With zero trust,** being on the internal network isn't enough, and every user and service has to prove who they are

These work well together. Many sites use a CDN, a DMZ or public subnet, and zero trust access for administrators.

## Checklist

1. Put the proxy in its own DMZ network, using a separate [VLAN](/blog/vlans) and subnet
2. Start with default deny, then allow only what the site needs
3. Keep web servers and databases out of the DMZ
4. If you use a CDN, accept web traffic only from its addresses so nobody can go around it
5. Limit outbound traffic from the DMZ as well, since attackers often need it
6. Allow admin access only through a VPN or zero trust service, with multi-factor authentication
7. Patch every layer, send logs somewhere separate and review them

## Key takeaways

- The firewall decides which connections are allowed
- The DMZ keeps public-facing systems away from private ones
- The proxy meets visitors so your web server doesn't have to
- No single layer is enough, and together they contain a failure

**Previous:** [Putting a Website on the Internet](/blog/website-online)

[Back to all posts](/)
