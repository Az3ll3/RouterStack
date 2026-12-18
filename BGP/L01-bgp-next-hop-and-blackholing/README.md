# L01: BGP Redistribution, Next-Hop & Blackholing
## Topology
![TOPOLOGY](/BGP/Topology.png)

---

## Core Concepts

**1. BGP and OSPF don't share routes automatically.**
R2 learns `200.100.50.100/32` from R1 via BGP, but R3 and R4 only speak OSPF, so they know nothing about it until R2 redistributes it.

**2. Routing must work in both directions.**
Even if R3 can *reach* R1's loopback, the reply packet needs a route *back*. R1 only knows its own BGP-learned routes, so it drops the reply as unroutable.

**3. iBGP doesn't change the next hop.**
When R2 passes an eBGP route to R3 over iBGP, the next hop stays `1.1.1.1` (R1's address). If R3 can't reach `1.1.1.1`, the route is valid but never becomes best.

**4. BGP blackholing.**
If a router advertises or uses an iBGP route that the IGP in the middle doesn't know about, transit routers drop the traffic. BGP synchronization prevents that by requiring the route to exist in the IGP first.

---

## Task 1: eBGP + Redistribution

**Goal:** Run eBGP between R1 and R2, redistribute BGP into OSPF, and get end-to-end ping working.

### Step 1: eBGP established
R2 learns `200.100.50.100/32` from R1 (next hop `1.1.1.1`).

![Fig 1](./img/F1-eBGP-Established,-Route-Learned-from-AS-10.png)

### Step 2: Redistribute BGP into OSPF
```
router ospf 10
 redistribute bgp 20 subnets
 default-metric 1
```
R3 now sees `200.100.50.100` as an `O E2` route.

![Fig 2](images/fig2.png)

### Step 3: Ping fails (0/5)
R3 has a path to R1, but R1 has no path back to `2.1.1.0/24`. The debug on R1 shows the reply as `unroutable`.

![Fig 3](images/fig3.png)

### Step 4: Fix with bidirectional redistribution
OSPF is redistributed into BGP on R2, so R1 learns the return route. Ping now succeeds (5/5).

![Fig 4](images/fig4.png)

### All four ways to fix the return path
1. Default route on R1 pointing to R2
2. Static route on R1 for the `2.0.0.0` network
3. Redistribute OSPF into BGP on R2 (**used here**)
4. Advertise the internal networks into BGP from R2 with `network` statements

---

## Task 2: iBGP over OSPF (Next-Hop + Blackholing)

**Goal:** Remove redistribution, run iBGP between R2 and R3 with OSPF as the underlying IGP, and fix the problems that appear.

**Prep:** Redistribution removed from both sides. A static route for `2.0.0.0` added on R1 so return traffic still works.

### Problem 1: Route received but not best
R3 has `200.100.50.100/32` marked `* i` (valid, not best). The next hop `1.1.1.1` is unreachable inside AS 20, because the R1-R2 link isn't in OSPF.

![Fig 5](images/fig5.png)

### Problem 2: Blackholing
Fixed with `no synchronization`, so the route isn't blocked waiting on the IGP.

> Note: modern IOS has synchronization disabled by default. This is safe here because R4 isn't a transit router for this traffic.

### Fix A (static): `next-hop-self`
```
router bgp 20
 neighbor 2.1.1.2 next-hop-self
```
R2 now advertises itself (`2.1.1.1`) as the next hop. R3 sees `*>i` and the ping succeeds.

![Fig 6](images/fig6.png)

### Fix B (dynamic): advertise the external link into OSPF
```
router ospf 10
 network 1.1.1.0 0.0.0.255 area 1
```
R3 can now reach `1.1.1.1` through OSPF, so the original next hop works. Route is `*>i` and ping succeeds.

![Fig 7](images/fig7.png)

---

## Key Takeaways

- Redistribution is how BGP routes enter the IGP, and return paths must exist as well.
- iBGP keeps the original next hop, so it must be reachable or rewritten.
- `next-hop-self` is the cleaner, more scalable fix. Advertising the link into the IGP works but exposes external links to your IGP.
- Synchronization exists to prevent blackholes, but it's rarely used today.