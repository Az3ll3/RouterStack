# L0X: BGP Path Control with MED

## Skills
`BGP` `MED` `Route-Maps` `ACLs` `Dual-Homing` `Path Selection` `EVE-NG`

![Network topology](/BGP/NETWORK-DIAGRAM.png)

## Core Concepts

1. **MED (Multi-Exit Discriminator)** tells a neighboring AS which entry point to prefer into your AS. **Lower is better.**
2. **Set outbound, affects inbound.** R1 (AS 10) sets MED on its advertisements, which influences how AS 20 sends traffic back to R1.
3. **Policy-based routing decisions.** BGP lets us apply policy with route-maps: ACLs *match* prefixes, route-maps *set* the MED.
4. **Where MED sits in best-path selection:**
   1. Highest Weight (Cisco, local to the router)
   2. Highest Local Preference
   3. Locally originated route
   4. Shortest AS_Path
   5. Lowest Origin (IGP < EGP < Incomplete)
   6. **Lowest MED**
   7. eBGP over iBGP
   8. Lowest IGP metric to the next hop
   9. Further tie-breakers (route age, router ID, neighbor address)
5. **Scope.** By default, MED is only compared between paths received from the same neighboring AS.
6. **Built-in backup:** both ISPs still receive all four prefixes. If one link fails, its two prefixes move to the other.

## Tasks

### Task 1: Check the baseline
**Goal:** See how R3 reaches AS 10 before any policy.

- All MEDs are 0, so later tie-breakers pick 1.1.1.1 (via R2) for all four prefixes.

![R3 before MED](./img/F2-R3-before-MED.png)

### Task 2: Apply MED on R1
**Goal:** Bring traffic for 192.1.17.0 and 192.1.18.0 in through PTCL, and for 192.1.19.0 and 192.1.20.0 through WATEEN.

- ACL 17 matches .17 and .18. ACL 19 matches .19 and .20.
- Create route-maps `AB` (to R2) and `AD` (to R4).
- Apply each one outbound, then run `clear ip bgp * soft out`.

![Route-maps on R1](./img/F1-route-maps.png)

### Task 3: Verify
**Goal:** Confirm R3 picks the intended paths.

- .17 and .18 use next hop 4.1.1.2, so traffic flows R3 → R4 → R1.
- .19 and .20 use next hop 1.1.1.1, so traffic flows R3 → R2 → R1.

![R3 after MED](./img/F2-R3-after-MED.png)

## Result
 
MED split the inbound traffic across both ISPs, as confirmed on R3:
 
| Prefix | Best next hop on R3 | MED | Traffic path |
|---|---|---|---|
| 192.1.17.0 | 4.1.1.2 | 5 | R3 → R4-PTCL → R1-HBL |
| 192.1.18.0 | 4.1.1.2 | 5 | R3 → R4-PTCL → R1-HBL |
| 192.1.19.0 | 1.1.1.1 | 5 | R3 → R2-WATEEN → R1-HBL |
| 192.1.20.0 | 1.1.1.1 | 5 | R3 → R2-WATEEN → R1-HBL |
 
Before MED, all four prefixes used R2-WATEEN. After MED, each ISP link carries two.
 