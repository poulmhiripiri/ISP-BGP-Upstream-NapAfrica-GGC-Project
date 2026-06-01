# ISP BGP Peering, NAP Africa IXP Integration and Google Global Cache Deployment

## Project Overview

This repository is a sanitized technical case study based on real ISP Core Network Engineering experience. It demonstrates how an ISP can reduce upstream bandwidth usage, improve customer experience, optimise CDN traffic, and create commercial value through BGP peering, Internet Exchange Point integration, and local CDN caching.

The project covers:

- BGP peering with upstream transit providers
- NAP Africa Internet Exchange Point integration
- CDN traffic localisation
- Google Global Cache deployment
- Routing policy and traffic engineering
- Prefix filtering and route control
- ISP backbone optimisation
- Commercial enablement through local cache service delivery

> **Confidentiality note:** All configurations, IP addresses, AS numbers, provider names, customer details, router names and commercial information have been anonymised.

---

## Business Problem

The ISP had high dependency on international upstream transit providers for internet access. A significant percentage of customer traffic was destined for CDN platforms such as video streaming, search, software updates and other high-volume internet services.

This created several challenges:

- High international transit costs
- Increased latency for customers
- Upstream congestion during peak hours
- Slower access to popular CDN-hosted services
- Reduced customer experience for video streaming services
- Limited local content optimisation

---

## Project Objectives

The objectives were to:

1. Improve internet performance for end users.
2. Reduce dependency on expensive international upstream bandwidth.
3. Peer with local and regional networks through NAP Africa.
4. Optimise routing towards CDN providers already present at the exchange.
5. Deploy Google Global Cache locally within the ISP network.
6. Localise YouTube and Google service traffic.
7. Build a scalable BGP routing policy framework.
8. Enable the ISP to offer cache-based services to other local ISPs.

---

## Technologies and Protocols

- BGP
- eBGP peering
- ISP core routing
- IPv4 routing
- Route maps
- Prefix lists
- Local preference
- AS-path filtering
- BGP communities
- Internet Exchange Point peering
- CDN traffic localisation
- Google Global Cache
- Network monitoring
- Capacity planning
- Traffic engineering

---

## High-Level Architecture

```mermaid
flowchart LR
    Customers[ISP Customers] --> Access[Access and Aggregation Network]
    Access --> Core[ISP Core Network]
    Core --> Edge[ISP Edge BGP Routers]
    Edge --> Upstream1[Upstream Transit Provider 1]
    Edge --> Upstream2[Upstream Transit Provider 2]
    Edge --> IXP[NAP Africa IXP]
    Core --> GGC[Google Global Cache]
    IXP --> CDNs[CDN and Regional Peers]
    GGC --> Google[Google and YouTube Content]
```

---

## BGP Peering Design

The BGP design included:

- eBGP sessions with upstream transit providers
- eBGP sessions with NAP Africa route servers and/or direct peers
- Prefix filtering for inbound and outbound route control
- AS-path filtering to reduce route leak risk
- Local preference tuning to prefer IXP and CDN routes over international transit
- Failover to upstream transit when local peering or cache routes were unavailable
- Route validation and monitoring

---

## NAP Africa Peering Impact

By connecting to NAP Africa, the ISP was able to exchange traffic directly with networks and CDN providers already present at the exchange.

This helped to:

- Reduce international upstream bandwidth utilisation by approximately 60%
- Improve latency to CDN-hosted services
- Improve customer browsing and streaming experience
- Reduce operational bandwidth costs
- Improve routing efficiency
- Diversify traffic paths

---

## Google Global Cache Deployment

Google Global Cache was hosted inside the ISP network to localise Google-related content delivery.

The deployment improved access to:

- YouTube
- Google Search
- Google Play
- Google static content
- Other Google-hosted services

Before the cache deployment, repeated requests for popular YouTube videos consumed upstream international bandwidth. After deployment, popular content could be served locally from the ISP-hosted cache infrastructure, reducing transit usage and improving performance.

---

## Commercial Benefit

The local cache infrastructure also created a commercial opportunity. The same Google Global Cache service capability was extended as a service to other local ISPs, enabling them to benefit from improved content delivery and reduced upstream utilisation.

Benefits included:

- Improved end-user experience for partner ISPs
- Better utilisation of local ISP infrastructure
- Reduced bandwidth costs for connected networks
- Additional service revenue opportunity
- Support for local internet ecosystem development

---

## Example Sanitized BGP Configuration

See [`configs/edge-router-bgp-sanitized.txt`](configs/edge-router-bgp-sanitized.txt).

---

## Validation and Testing

The project validation included:

- BGP session state checks
- Prefix advertisement verification
- Route filtering verification
- Traceroute testing before and after peering changes
- Latency comparison to CDN services
- Traffic graph comparison before and after IXP integration
- Upstream utilisation monitoring
- YouTube performance testing
- Failover testing between IXP and upstream transit paths

Example commands:

```text
show ip bgp summary
show ip bgp neighbors
show ip route bgp
show ip bgp regexp
show ip bgp community
show route-map
show ip prefix-list
traceroute <cdn-destination>
ping <cdn-destination>
```

---

## Key Outcomes

- Reduced upstream bandwidth utilisation by approximately 60%
- Improved customer experience for CDN services
- Improved YouTube and Google service performance
- Reduced latency for locally cached and regionally peered content
- Reduced international transit dependency
- Improved ISP routing efficiency
- Created a cache-based service opportunity for other local ISPs
- Strengthened the ISP’s position in the regional internet ecosystem

---

## Skills Demonstrated

- ISP core network engineering
- BGP peering design
- Internet Exchange Point integration
- CDN traffic optimisation
- Google Global Cache deployment
- Routing policy design
- Prefix filtering
- Route-map configuration
- Traffic engineering
- Capacity planning
- Technical documentation
- Network monitoring
- Stakeholder communication

---

## Security and Confidentiality Notice

This repository contains a sanitized version of the project. The following information has been removed or anonymised:

- Real public IP addresses
- Real AS numbers
- Provider names
- Router hostnames
- Customer details
- Commercial agreements
- Internal diagrams
- Monitoring screenshots containing sensitive data
- Exact traffic graphs

This project is for educational and professional portfolio purposes only.
