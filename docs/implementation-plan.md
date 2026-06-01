# Implementation Plan

## Phase 1: Assessment

- Review existing upstream transit usage
- Identify high-volume traffic destinations
- Analyse CDN traffic patterns
- Review existing BGP routing policy
- Confirm router capacity and port availability
- Confirm peering requirements for NAP Africa

## Phase 2: Peering Preparation

- Prepare BGP peer configuration templates
- Define prefix lists for ISP-owned prefixes
- Define inbound and outbound route maps
- Define local preference strategy
- Define AS-path and bogon filtering controls
- Prepare rollback plan

## Phase 3: NAP Africa Integration

- Establish physical or logical connection to NAP Africa
- Configure BGP sessions with route servers and/or direct peers
- Apply inbound and outbound route policies
- Validate received and advertised prefixes
- Confirm route selection behaviour

## Phase 4: Google Global Cache Deployment

- Host cache infrastructure inside ISP environment
- Integrate cache routing into ISP core
- Validate customer traffic flow towards local cache
- Monitor cache utilisation and service performance
- Confirm YouTube and Google service improvements

## Phase 5: Optimisation

- Compare upstream utilisation before and after implementation
- Tune BGP local preference and route policies
- Monitor CDN path selection
- Review customer experience feedback
- Document operational procedures

## Phase 6: Operational Handover

- Document BGP peer details in internal records
- Document monitoring checks
- Document failover process
- Document escalation path
- Train NOC and operations teams
