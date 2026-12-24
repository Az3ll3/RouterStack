# L02: BGP Best Path Selection (Dual-Homed HBL)

## Skills
`BGP` `eBGP` `iBGP` `Dual-Homing` `Path Selection` `Router ID` `Weight` `Local Preference` `Origin` `Route-Maps` `OSPF`

## Topology
![TOPOLOGY](/BGP/NETWORK-DIAGRAM.png)

## Core Concepts
1. **eBGP and iBGP:** R1 peers with R2 and R4 over eBGP. R2, R3 and R4 form an iBGP full mesh, with OSPF as the IGP.
2. **Best path order (as tested here):** Weight → Local Preference → Origin → eBGP over iBGP → Router ID. BGP has other steps between these that tie or don't apply in this lab.
3. **Weight:** Cisco proprietary, higher wins, local to the router and never advertised.
4. **Local Preference:** Higher wins, shared across the AS. Default is 100.
5. **Origin:** IGP (`i`) beats EGP (`e`), which beats incomplete (`?`).
6. **Router ID:** A late tie-breaker, lower wins.

## Tasks

### 1: Build BGP peering
**Goal:** Bring up eBGP to R1 and an iBGP full mesh inside AS 20.
- Configure the neighbors on all four routers.
- Advertise the HBL prefix from R1.

![BGP configs](./img/F1-bgp-configs.png)

### 2: Check default path selection
**Goal:** See which path each router picks with no policy.
- R2 and R4 prefer their own eBGP path from R1.
- R3 picks the path via R2 because R2 has the lower router ID.

![Default paths](./img/F2-Network-coming-by-default.png)

### 3: Influence the path with Router ID
**Goal:** Make R3 prefer R4.
- Set R4's router ID to `200.100.25.100`, lower than R2's.
- R3 moves to the path via R4.

![R4 router ID change](./img/F3-modifying-router-id-at-R4.png)
![Router ID result](./img/F4-path-selection-based-on-router-id.png)

### 4: Override with Weight
**Goal:** Make R3 prefer R2 again.
- Set weight `402` on R3 for neighbor `2.1.1.1`.
- Soft clear inbound and verify.

![Weight](./img/F5-weight.png)

### 5: Set Local Preference
**Goal:** Make the whole AS exit through R2.
- Remove the weight from R3. R3 goes back to R4.
- On R2, apply local preference `200` inbound from R1.
- On R4, the iBGP path via R2 now beats its own eBGP path.

![Before local preference](./img/F6-before-local-pref.png)
![Local preference config](./img/F7-local-pref-config.png)
![Local preference result](./img/F8-local-pref-result.png)

### 6: Change Origin
**Goal:** Make R4 prefer the path via R2 using origin.
- Remove the local preference policy from R2.
- On R4, set origin `incomplete` inbound from R1.
- R4 picks the `i` path over its own `?` path.

![Origin](./img/F9-origin.png)

## Key Takeaways
- Weight only changes the decision on the router where it's set.
- Local preference changes the exit point for the whole AS.
- Origin is checked before eBGP over iBGP.
- Router ID only decides when the earlier steps tie.
- AS_Path and MED are covered in a separate lab.