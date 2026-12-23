# EIGRP

## Skills

`EIGRP` `Multiple Autonomous Systems` `Route Redistribution` `Route Maps` `Route Tagging` `Manual Summarization` `Null0 Discard Route` `External Routes (D EX)` `End-to-End Verification`

---

## Topology
![TOPOLOGY](./NETWORK-DIAGRAM.png)

R2 is the boundary router, running EIGRP AS 10 towards R1 and AS 20 towards R3.

---

## Core Concepts

**1. Different AS numbers mean different EIGRP processes.**
They don't form neighbors or share routes with each other, even though the protocol is the same.

**2. The boundary router knows everything, but not next to it ones**
R2 learns both domains as internal routes. Passing them across needs redistribution in each direction.

**3. No seed metric is needed between EIGRP processes.**
The original EIGRP metric values are carried over.

**4. Redistributed routes become external.**
They show as `D EX` with an AD of 170, against 90 for internal routes.

**5. Route maps can tag what they redistribute.**
A tag records where a route came from, so it can be matched later.

**6. Summarization shrinks routing tables.**
One summary replaces several routes, and the summarizing router installs a `Null0` route to prevent loops.

---

## Task 1: Redistribution with Route Tags

**Goal:** Exchange routes between AS 10 and AS 20, tagging each with its source AS.

R2 redistributes both ways. Routes from AS 20 are tagged `20`, and routes from AS 10 are tagged `10`.

![Fig 1](./img/F4-route-maps-and-redistribution.png)

---

## Task 2: Manual Summarization

**Goal:** Advertise R3's four networks (`192.1.17.0` to `192.1.20.0`) as one route.

R3 advertises `192.1.16.0/21` out of `e0/1`.

![Fig 2](./img/F6-address-summary.png)

---

## Task 3: Verification

**Goal:** Confirm that both systems learned each other's routes and can talk.

### 1. R1 (AS 10)
AS 20 routes appear as `D EX`, and the four networks arrive as a single `/21`.

![Fig 3](./img/F1-RT-at-R1.png)

### 2. R2 (boundary)
Both domains are internal (`D`) here.

![Fig 4](./img/F2-RT-at-R2.png)

### 3. R3 (AS 20)
AS 10 routes appear as `D EX`. The summary points to `Null0`, next to the four specific routes.

![Fig 5](./img/F3-RT-at-R3.png)

### 4. End-to-end ping
R1 and R3 reach each other's loopbacks (5/5).

![Fig 6](./img/F5-end-to-end-ping.png)

---

## Result

Two separate EIGRP systems now exchange routes through `R2`. R1 and R3 reach each other with 100% ping success, redistributed routes are tagged by source AS, and R3's four networks are advertised as a single `/21`.