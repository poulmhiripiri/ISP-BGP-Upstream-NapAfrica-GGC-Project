# Validation Checks

## BGP Session Validation

```text
show ip bgp summary
show ip bgp neighbors <peer-ip>
show ip bgp neighbors <peer-ip> received-routes
show ip bgp neighbors <peer-ip> advertised-routes
```

## Routing Table Validation

```text
show ip route bgp
show ip bgp <prefix>
show ip bgp regexp <asn-regex>
show ip bgp community
```

## Policy Validation

```text
show route-map
show ip prefix-list
show ip as-path-access-list
```

## Traffic Path Testing

```text
traceroute <youtube-destination>
traceroute <google-service>
ping <cdn-destination>
```

## Performance Validation

Checks performed:

- Compare latency before and after IXP peering
- Compare upstream utilisation before and after NAP Africa integration
- Confirm CDN traffic prefers IXP or local cache path
- Confirm YouTube traffic is served locally where applicable
- Confirm failover to upstream transit
- Confirm only authorised prefixes are advertised
