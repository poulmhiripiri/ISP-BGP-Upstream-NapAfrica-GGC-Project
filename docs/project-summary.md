# Project Summary

## Project Name

ISP BGP Peering, NAP Africa IXP Integration and Google Global Cache Deployment

## Summary

This project demonstrates production ISP core network engineering experience. It focuses on reducing upstream bandwidth usage and improving customer internet performance through BGP peering, Internet Exchange Point integration and local CDN caching.

The business constraint was geographic as well as commercial. Zimbabwe had no public cloud region from AWS, Microsoft Azure or Google Cloud, while the African public-region footprint of these providers was concentrated in South Africa. Without effective regional peering or an in-network cache, cloud, CDN, software-update and other high-volume traffic often had to traverse paid international IP-transit paths. This increased cost, latency and exposure to upstream congestion.

The ISP connected to NAP Africa and optimised BGP policy so that CDN and regional traffic could be exchanged locally or regionally instead of being forwarded through expensive international upstream transit links.

The project also included Google Global Cache deployment inside the ISP network. This improved YouTube and other Google service performance by allowing popular content to be served locally.

NAPAfrica Johannesburg and GGC addressed different parts of the problem. NAPAfrica provided more efficient regional BGP paths to participating networks and content providers, while GGC served eligible popular Google content from within the ISP network. International transit remained necessary for other destinations, cache misses and resilient fallback.

## Business Impact

- Reduced upstream bandwidth utilisation by approximately 60%
- Improved customer experience for video and CDN services
- Reduced latency to popular platforms
- Reduced international transit dependency
- Enabled commercial service delivery to other local ISPs

## Technical Impact

- Improved BGP routing policy
- Implemented traffic engineering controls
- Improved route preference for local and regional paths
- Strengthened prefix filtering and route security
- Improved monitoring of peering and transit paths
