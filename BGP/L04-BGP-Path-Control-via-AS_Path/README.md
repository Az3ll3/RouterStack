# L04: BGP Path Selection with AS_PATH Prepending

`BGP` `eBGP` `AS_PATH Prepending` `Route-Maps` `ACLs` `Traffic Engineering` `EVE-NG`

## Topology

![Topology](/BGP/L04-BGP-Path-Control-via-AS_Path/NETWORK-DESIGN.png)


R1 also originates the test prefixes 192.1.17.0, 192.1.18.0, 192.1.19.0 and 192.1.20.0.

## Core Concepts

1. **AS_PATH** lists the autonomous systems a route has passed through. With weight and local preference equal, and the route not locally originated, the shortest path wins.
2. **Prepending** adds your own AS to the path extra times, so that path looks less attractive.
3. **Route-maps** apply the prepend only to chosen prefixes, towards a chosen neighbor.
4. **Loop prevention:** an eBGP router rejects a route that already contains its own AS.
5. **Backup:** prepending lowers preference but does not remove the path.

## Tasks

### Task 1: Check the baseline

**Goal:** See how paths are chosen before any policy.

1. Run `show ip bgp` on R2, R3 and R4.
2. Note that R2 and R4 reach all four test prefixes directly through R1.
3. Note that R3 has two equal-length paths and keeps the oldest eBGP one, via R4.

![R2 before](img/F1-before-prepend-R2.png)

![R3 before](img/F2-before-prepend-R3.png)

![R4 before](img/F3-before-prepend-R4.png)

### Task 2: Apply the policy on R1

**Goal:** Steer .17/.18 through R4 and .19/.20 through R2.

1. Match the two prefix pairs with ACL 17 and ACL 19.
2. Prepend `10 10 10` with route-maps `AB` and `AD`, letting all other routes pass.
3. Apply `AB` outbound to R2 and `AD` outbound to R4, then soft clear BGP.

![R1 route-maps](img/F4-config-route-maps-R1.png)

### Task 3: Verify the result

**Goal:** Confirm the new best paths.

1. On R2, check that .17/.18 use 2.1.1.2 (path `40 30 10`).
2. On R3, check that .17/.18 use R4 and .19/.20 use R2.
3. On R4, check that .19/.20 use 3.1.1.1 (path `40 20 10`).

![R2 after](img/F5-after-prepend-R3.png)

![R3 after](img/F6-after-prepend-R4.png)

## Key Takeaways

- AS_PATH prepending influences how other autonomous systems send traffic **towards you**.
- Three prepends were needed: the direct path (4 ASes) had to be longer than the alternative (3 ASes).
- R3 sees only one path per test prefix after the change, because the other one contains AS 40.
- A route-map needs a final `permit` clause, or all unmatched routes are dropped.
- The test prefixes show origin `?` (redistributed); the loopbacks show `i` (`network` statement).