# Mutual Redistribution between OSPF and EIGRP

## Skills

`OSPF` `EIGRP` `Mutual Redistribution` `Seed Metrics` `Administrative Distance` `External Routes (O E2 / D EX)` `Null0 Static Routes` `Route Table Analysis`

---

## Topology
![TOPOLOGY](./NETWORK-DIAGRAM.png)

---

## Core Concepts

**1. Routing protocols don't share routes by default.**
OSPF and EIGRP keep separate databases. Only the router running both can pass routes between them.

**2. Redistribution is one-way.**
Each direction is configured separately. Doing only one gives the other side no return path.

**3. EIGRP needs a seed metric.**
Routes from OSPF enter EIGRP with an infinite metric unless one is set, so they are never advertised. The five values are bandwidth, delay, reliability, load and MTU.

**4. OSPF has its own defaults.**
Redistributed routes arrive as `E2` with metric 20. Here it is set to 1. The `subnets` keyword ensures subnetted routes are included, which older IOS skips without it.

**5. External routes are marked differently.**
OSPF shows them as `O E2`. EIGRP shows them as `D EX` with an AD of 170, against 90 for internal routes.

---

## Task 1: Baseline (Before Redistribution)

each domain only knows its own routes

## 1. Boundary router

R1 runs both protocols, so it already has `O` and `D` routes. The `192.1.x.0/26` networks are simulated with static routes to `Null0`.

![Fig 1](./img/F1-routes-on-OSPFEIGRPR1-before-redistribution.png)

### 2. EIGRP side
EIGRP-R2 has no OSPF routes.

![Fig 2](./img/F2-routes-on-EIGRPR2-before-redistribution.png)

### 3. OSPF side
OSPF-R2 and OSPF-R3 have no EIGRP routes.

![Fig 3](./img/F3-routes-on-OSPFR2-before-redistribution.png)

![Fig 4](./img/F4-routes-on-OSPFR3-before-redistribution.png)

---

## Task 2: Mutual Redistribution

**Goal:** Exchange routes in both directions on R1.

### 1. Redistribute both ways
EIGRP into OSPF with metric 1, and OSPF into EIGRP with seed metric `10000 100 255 1 1500`.

![Fig 5](./img/F5-redistribution.png)

### 2. Check the running config

![Fig 6](./img/F6-sh-run.png)

---

## Task 3: Verification

**Goal:** Confirm both domains learned each other's routes and can talk.

### 1. OSPF learns EIGRP routes
OSPF-R3 now shows the EIGRP networks as `O E2 [110/1]`.

![Fig 7](./img/F7-routes-at-OSPFR3-after-redistribution.png)

### 2. EIGRP learns OSPF routes
EIGRP-R2 now shows the OSPF networks as `D EX [170/307200]`.

![Fig 8](./img/F8-routes-at-EIGRPR2-after-redistribution.png)

### Step 3: End-to-end ping
Loopbacks are reachable across both domains (5/5).

![Fig 9](./img/F9-end-to-end-ping.png)

---

## Key Takeaways

- Mutual redistribution needs both directions, or replies have no way back.
- Always set a seed metric when redistributing into EIGRP.
- `E2` metrics stay fixed across the OSPF domain, while `E1` adds the internal path cost.
- A static route to `Null0` covered by an EIGRP `network` statement is advertised as an internal route.
- One boundary router is simple but is a single point of failure. Adding a second one risks routing loops, so use route tags and filtering.