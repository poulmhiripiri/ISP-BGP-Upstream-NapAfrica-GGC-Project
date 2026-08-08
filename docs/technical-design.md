# Technical Design

## Regional Infrastructure Context

The ISP originated customer traffic in Zimbabwe, where AWS, Microsoft Azure and Google Cloud did not operate public cloud regions. South Africa was the nearest major African concentration of public cloud regions, carrier-neutral data-centre capacity, CDNs and large peering communities. Johannesburg therefore provided a strategically useful regional interconnection point.

This distinction is important: a cloud region, a CDN edge point, an Internet Exchange Point and an in-network cache are not interchangeable. The design combined them as complementary layers rather than treating any single component as a complete replacement for upstream Internet transit.

## 1. Background

The ISP carried customer internet traffic through upstream transit providers. A significant portion of the traffic was destined for CDN platforms, especially video streaming and Google services.

Sending this traffic through upstream international transit links created high bandwidth costs and increased latency.

To solve this, the ISP implemented a peering and caching strategy.

---

## 2. Design Goals

The design goals were:

- Prefer local and regional paths where possible
- Reduce international transit utilisation
- Improve end-user performance
- Improve YouTube and Google service delivery
- Maintain routing stability
- Avoid route leaks
- Apply strict prefix filtering
- Ensure failover to upstream transit if local peering was unavailable

---

## 3. Routing Design

The edge routing design used BGP to connect to:

- Upstream transit providers
- NAP Africa Internet Exchange
- CDN peers
- Google Global Cache infrastructure
- Local ISP interconnects

BGP policies were used to influence traffic path selection.

---

## 4. Local Preference Strategy

Example policy:

```text
Google Global Cache / Local Cache: Highest preference
NAP Africa / IXP Peering: High preference
Private Peering: High preference
Upstream Transit: Lower preference
Backup Transit: Lowest acceptable preference
```

This ensured traffic used the most cost-effective and lowest-latency path where possible.

---

## 5. Prefix Filtering

Prefix filtering was applied to protect the ISP network from:

- Route leaks
- Bogon prefixes
- Default routes from unauthorised peers
- Incorrect customer advertisements
- Excessive prefix advertisements
- Unauthorised transit behaviour

---

## 6. Google Global Cache Traffic Flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as ISP Access Network
    participant Core as ISP Core Network
    participant GGC as Google Global Cache
    participant Transit as Upstream Transit

    C->>A: Request YouTube video
    A->>Core: Forward traffic into ISP core
    Core->>GGC: Prefer local Google cache route
    alt Content available locally
        GGC-->>C: Serve content locally
    else Content not available locally
        GGC->>Transit: Fetch content externally
        GGC-->>C: Serve and cache for future requests
    end
```

---

## 7. Resilience

The design allowed traffic to fail back to upstream transit providers if:

- IXP peering was unavailable
- A CDN peer was unreachable
- The cache node was unavailable
- A route was withdrawn
- Maintenance was being performed

---

## 8. Monitoring

The following areas were monitored:

- BGP session state
- Prefix count
- Interface utilisation
- Upstream bandwidth usage
- IXP port usage
- Cache traffic volume
- Latency to CDN destinations
- Packet loss
- Customer experience indicators
