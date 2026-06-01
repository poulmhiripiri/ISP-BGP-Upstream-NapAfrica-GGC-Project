# Lessons Learned

## 1. Peering Can Significantly Reduce Transit Cost

A large percentage of ISP customer traffic is CDN-related. Connecting to an Internet Exchange Point can reduce the amount of traffic carried over expensive upstream transit links.

## 2. BGP Policy Control Is Critical

BGP peering must be controlled using prefix lists, route maps, AS-path filtering and local preference. Without proper controls, there is a risk of route leaks or poor traffic paths.

## 3. CDN Localisation Improves Customer Experience

Hosting Google Global Cache locally improved access to Google services, especially YouTube. Popular content could be served locally, reducing latency and improving customer experience.

## 4. Monitoring Is Essential

Before-and-after monitoring is important to prove project impact. Interface graphs, BGP prefix counts, latency tests and cache traffic statistics all help demonstrate value.

## 5. Technical Projects Can Create Commercial Value

The Google Global Cache deployment was not only a technical improvement. It also created an opportunity to provide cache-based services to other local ISPs.
