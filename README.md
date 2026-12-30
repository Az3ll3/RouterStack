# RouteStack

`Enterprise Routing` `Service Provider Networking` `BGP Path Engineering` `MPLS L3VPN` `OSPF` `EIGRP` `Route Redistribution` `Traffic Engineering` `IPv4 & IPv6` `IP Services` `Network Troubleshooting` `Cisco IOS` `EVE-NG`


| Lab | What I did |
|---|---|
| [**MPLS L3VPN**](MPLS) | LDP, VRFs and MP-BGP, CE to CE across a provider core |
| [**BGP Next-Hop & Blackholing**](BGP/L01-bgp-next-hop-and-blackholing) | Broke the return path, then fixed it |
| [**BGP Dual-Homing**](BGP/L02-%20BGP-Best-Path-Selection-dual-homed) | Controlled best-path selection between two providers |
| [**BGP MED**](BGP/L03-BGP-Path-Control-with-MED) | Influenced path choice with route-maps |
| [**BGP AS_PATH**](BGP/L04-BGP-Path-Control-via-AS_Path) | Steered prefixes with AS_PATH prepending |
| [**Redistribution**](Redistribution) | Joined OSPF and EIGRP domains |
| [**EIGRP Multi-AS**](EIGRP) | Route-maps, redistribution, summarization |
| [**Multi-Area OSPF**](OSPF) | DR/BDR, stub, NSSA, virtual link |
| [**DHCPv4 Relay**](DHCPv4) | Served remote clients from a central server |
| [**Stateful DHCPv6**](IPV6/Stateful-DHCPv6) | IPv6 addressing through a relay |
| [**SLAAC**](IPV6/SLAAC) | Stateless IPv6 addressing |

## Structure
 
```text
RouterStack/
├── BGP/              L01 to L04
├── MPLS/
├── OSPF/
├── EIGRP/
├── Redistribution/
├── DHCPv4/
└── IPV6/             SLAAC, Stateful-DHCPv6
```
 
Each project: **topology → configs → proof.**
 
## Author
 
Designed, built and documented by **Wajiha Arif** ([@Az3ll3](https://github.com/Az3ll3)).