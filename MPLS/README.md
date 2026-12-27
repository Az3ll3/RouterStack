# MPLS L3VPN

## Skills
`MPLS` `LDP` `L3VPN` `VRF` `MP-BGP VPNv4` `eBGP PE-CE` `OSPF` `PHP` `CEF / LIB / LFIB` `EVE-NG`

## Topology
![Topology](NETWORK-DESIGN.png)

| Role | Routers | Job |
|---|---|---|
| CE | R1 (AS 65001), R7 (AS 65007) | Customer edge, plain IP and eBGP |
| PE | R2, R6 (AS 65000) | VRF, MP-BGP, label push and pop |
| P | R3, R4, R5 | Label switching only |

## Core Concepts
1. **MPLS** forwards on short labels instead of looking up the destination IP at every hop.
2. **LDP** hands out the transport labels between provider routers.
3. **PHP**: the second-to-last router pops the transport label, saving the egress PE a lookup.
4. **VRF** gives a customer a private routing table on the PE.
5. **RD** keeps customer prefixes unique; **RT** controls which VRF imports them.
6. **MP-BGP VPNv4** carries customer routes and VPN labels between the PEs.
7. **Two-label stack**: the top label reaches the remote PE, the bottom one identifies the customer route. P routers never learn customer routes.

## Tasks

### Task 1: Core routing and LDP
**Goal:** Build a label-switched path between R2 and R6.
- Run OSPF area 0 across R2 to R6.
- Enable LDP on the core links, with Loopback0 as router ID.

![LDP neighbors on R4](img/F1-LDP-Neighbors-R4.png)

### Task 2: Verify label switching
**Goal:** Follow `55.5.5.5/32` from R2 to R6.
- Trace it from R2, then check the push, swap and pop.
- The label is 25 on every hop. Labels are local to each router, so the matching number is coincidence.

![Traceroute with labels](img/F2-Traceroute-Labels-R2.png)
![Label push on R2](img/F5-CEF-Label-Push-R2.png)
![Label swap on R3](img/F3-LFIB-Label-Swap-R3.png)
![PHP on R5](img/F4-PHP-Pop-Label-R5.png)

### Task 3: Customer VRF
**Goal:** Isolate customer routes on the PEs.
- Create VRF `CUST` with RD and RT `65000:1` on R2 and R6.
- Move e0/0 into the VRF and re-add its IP address.

![VRF on R2](img/F6-VRF-Config-R2.png)
![VRF on R6](img/F7-VRF-Config-R6.png)
![VRF verification](img/F8-VRF-Verify-R2.png)

### Task 4: PE-CE eBGP and MP-BGP
**Goal:** Carry customer routes across the provider network.
- Run eBGP between each CE and its PE inside the VRF.
- Peer R2 and R6 loopbacks in the VPNv4 address family with extended communities.

![BGP sessions and VRF routes](img/F9-MPBGP-Routes-R2.png)

### Task 5: End-to-end test
**Goal:** Reach the R7 LAN from the R1 LAN.
- Ping and trace `172.16.7.1` from `172.16.1.1`.
- The core shows labels 25 (transport) and 27 (VPN). After PHP, only 27 remains.

![CE to CE ping and traceroute](img/F10-CE-to-CE-Ping-Trace-R1.png)

## Key Takeaways
- A successful ping alone doesn't prove MPLS. Labels in the traceroute do.
- CEs don't run MPLS or know about VRFs.
- `vrf forwarding` removes the interface IP, so it has to be added again.
- P routers carry customer traffic without holding a single customer route.