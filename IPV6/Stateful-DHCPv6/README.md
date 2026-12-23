# Stateful DHCPv6 with Relay Agent

## Skills

`IPv6` `Stateful DHCPv6` `DHCPv6 Relay` `RIPng` `Link-Local Addressing` `IPv6 Unicast Routing` `End-to-End Verification`

---

## Topology
![TOPOLOGY](./NETWORK-DESIGN.png)

---

## Core Concepts

**1. Stateful DHCPv6 assigns and tracks addresses.**
The server hands out the address and keeps a binding for it. With SLAAC, the host builds its own.

**2. The exchange is four messages.**
Solicit, Advertise, Request, Reply.

**3. IPv6 has no broadcast.**
The client sends its Solicit to the multicast address `FF02::1:2`, which stays on the local link.

**4. A relay agent carries it to a remote server.**
It wraps the client's message in a Relay-Forward and records the client's link, so the server can pick the matching pool.

**5. DHCPv6 gives no default gateway.**
Hosts learn their gateway from Router Advertisements. In this lab, RIPng provides the routes.

---

## Task 1: Baseline Connectivity

**Goal:** Enable IPv6 and RIPng on all three routers.

![Fig 1](./img/F1-baseline-configs.png)

---

## Task 2: DHCPv6 Relay, Server and Client

**Goal:** Assign the client an address from a server on a different link.

### 1. Relay agent
`e0/0`, facing the client, relays requests to `2001::1` through `e0/1`.

![Fig 2](./img/F2-Configs-at-Relay-agent.png)

### 2. Server pool
Pool `PAK` hands out addresses from `2002::/113` and is applied to `e0/1`.

![Fig 3](./img/F3-DHCPv6-SRV-POOL.png)

### 3. Client
`ipv6 address dhcp` on `e0/0` pulls `2002::66F3`.

![Fig 4](./img/F4-DHCPv6-client.png)

---

## Task 3: Verification

**Goal:** Confirm reachability in both directions.

The client reaches the relay and server, and the server reaches the leased address (5/5).

![Fig 5](./img/F5-end-to-end-ping.png)

---

## Result

The client received `2002::66F3` from a server one hop away, with no manual addressing on the client, and is reachable end to end.