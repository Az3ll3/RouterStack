# IPv6 Address Autoconfiguration with SLAAC

## Skills

`IPv6` `SLAAC` `Neighbor Discovery` `Router Solicitation / Advertisement` `EUI-64` `Link-Local Addressing` `IPv6 Unicast Routing`

---

## Topology
![TOPOLOGY](./NETWORK-DESIGN.png)

`R2` advertises the prefix. `R4` and a VPCS host (labelled `Win11`) autoconfigure from it through `SW`.

---

## Core Concepts

**1. SLAAC needs no DHCP server.**
The host builds its own address, and nothing keeps track of who got what.

**2. Hosts ask, routers answer.**
The host sends a Router Solicitation (RS), and the router replies with a Router Advertisement (RA).

**3. The router sends a prefix, not an address.**
The host combines the `/64` prefix from the RA with an interface ID it generates itself.

**4. EUI-64 builds the interface ID from the MAC.**
`FFFE` is inserted in the middle of the MAC and the seventh bit is flipped. Many operating systems use random IDs instead.

**5. The gateway comes from the RA.**
Hosts use the router's link-local address as their default gateway.

---

## Task 1: Advertising Router

**Goal:** Make R2 send Router Advertisements for `2001::/64`.

IPv6 unicast routing is enabled and `e0/0` gets `2001::1/64`.

![Fig 1](./img/F1-IPv6-SLAAC.png)

---

## Task 2: Autoconfiguration

**Goal:** Get global addresses on both clients without typing them.

### 1. Router client
`R4` uses `ipv6 address autoconfig` and builds `2001::A8BB:CCFF:FE00:4000`.

![Fig 2](./img/F2-IPv6-assignmnet-via-SLAAC-R2.png)

### 2. Host client
The host picks up a `2001::/64` address and learns R2 as its router.

![Fig 3](./img/F3-IPv6-assignment-on-Win-via-SLAAC.png)

---

## Result

Both clients built their own global addresses from the prefix R2 advertised, with no DHCP server and no manual addressing.