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

The ISP operated in Zimbabwe, where none of the three largest hyperscale cloud providers—Amazon Web Services (AWS), Microsoft Azure and Google Cloud—had a public cloud region. Although these providers have extensive global infrastructure, their African public-cloud region footprint was concentrated in South Africa. Consequently, much of the content and many cloud-hosted services requested by Zimbabwean users had to be reached across national borders and, where no closer peering or cache path existed, through paid international IP-transit links.

This traffic included video and search content, cloud-hosted applications, software and operating-system updates, mobile application downloads, security signatures, web assets and other high-volume CDN-delivered objects. AWS, Azure and Google are important parts of this ecosystem, but the project does **not** rely on an unverified claim that they carry a fixed percentage such as 80% of all Internet content. Internet traffic composition changes over time and varies by ISP, market and measurement method.

The underlying issue was therefore not simply “insufficient bandwidth.” It was a combination of:

- No AWS, Azure or Google Cloud public region in Zimbabwe
- Long geographic and network paths to external content sources
- Limited local interconnection with major content and CDN networks
- Dependence on paid upstream transit for traffic that could potentially be exchanged regionally
- Repeated retrieval of popular Google and YouTube objects over upstream links
- Higher latency and greater exposure to international-link congestion or failure

![Global hyperscaler region-country coverage, highlighting Zimbabwe and South Africa](diagrams/hyperscaler-global-coverage.svg)

> **Map scope:** The map is a portfolio-level comparison of countries with generally available public cloud regions for AWS, Azure and Google Cloud. It is not a map of every CDN point of presence, edge node or private data centre. Provider footprints change, so the official live infrastructure pages linked in [Sources and scope](#sources-and-scope) remain authoritative.

This created several challenges:

- High international transit costs
- Increased latency for customers
- Upstream congestion during peak hours
- Slower access to popular CDN-hosted services
- Reduced customer experience for video streaming services
- Limited local content optimisation

## Why NAPAfrica Johannesburg and GGC Were Selected

For a Zimbabwean ISP, Johannesburg was a practical regional interconnection hub because of its relative proximity, established cross-border connectivity and concentration of carriers, cloud networks, CDNs and content providers. NAPAfrica operates neutral IXPs in Johannesburg, Cape Town and Durban; this project used the Johannesburg peering location.

The solution used two complementary mechanisms:

1. **NAPAfrica Johannesburg peering:** BGP peering provided regional paths to participating networks and content providers, allowing eligible traffic to avoid more expensive or less efficient international-transit routes.
2. **Google Global Cache (GGC):** Google cache servers hosted within the ISP network served eligible popular Google and YouTube content locally. Cache misses and non-cacheable traffic still followed the appropriate upstream or peering path.

```mermaid
flowchart LR
    Users[Zimbabwe ISP users] --> Core[ISP core]
    Core --> GGC[Local GGC cache]
    Core --> JNB[NAPAfrica Johannesburg]
    Core --> Transit[International IP transit]
    GGC -->|Eligible cached Google content| Users
    JNB --> Peers[Regional peers and CDNs]
    Transit --> Internet[Global Internet]
```

This design did not eliminate upstream transit. Instead, it created a routing hierarchy in which locally cached content was served inside the network, suitable regional traffic was exchanged at NAPAfrica, and international transit remained available for all other destinations and as a resilient fallback path.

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

---

## Sources and Scope

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/)
- [Microsoft Azure Global Infrastructure](https://azure.microsoft.com/en-us/explore/global-infrastructure/geographies)
- [Google Cloud Locations](https://cloud.google.com/about/locations)
- [NAPAfrica](https://www.napafrica.net/)

Cloud-region availability and provider terminology should be checked against these live sources. A public cloud **region** is different from an edge location, CDN cache, network point of presence or on-premises/private-cloud deployment.
