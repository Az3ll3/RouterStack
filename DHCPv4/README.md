# L01: DHCPv4 Server & Relay Agent over OSPF

## Skills
 
`DHCPv4` `DHCP Server` `DHCP Relay` `IP Helper-Address` `DORA` `VLANs` `SVIs` `Inter-VLAN Routing` `L3 Switching` `OSPF` `End-to-End Verification`
 
---

## Topology
![TOPOLOGY](./NETWORK-DESIGN.png)

---

## Core Concepts

**1. DHCP hands out addresses in four steps (DORA).**
Discover, Offer, Request, Acknowledge. The client starts with no IP, so its Discover is a broadcast.

**2. Routers don't forward broadcasts.**
The server sits in a different network, so the Discover dies at the client's gateway.

**3. The relay agent fixes that.**
`ip helper-address` on the gateway SVI turns the broadcast into a unicast to the server.

**4. The server picks the pool using `giaddr`.**
The relay stamps its SVI address into the packet, and the server matches it to the right subnet.

**5. The server needs a route back.**
Without a route to the client subnet, the Offer never returns. OSPF handles this here.

---

## Task 1: Reachability with OSPF

**Goal:** Give every router a path to every subnet before touching DHCP.

OSPF (area 1) is running, and the remote subnets show up as `O` routes on both ends.

![Fig 1](./img/F1-OSPF.png)

---

## Task 2: DHCP Server + Relay

**Goal:** Automatically assign IP addresses to clients in VLANs 10, 20, 30, 50, 60 and 70 from one central server.

### Step 1: Configure the server
One pool per VLAN. `.1` to `.10` are excluded for gateways and static server IPs.

![Fig 2](./img/F2-SVR-configs.png)

### Step 2: Configure the relay agent
Each client SVI points to the server at `10.0.0.5`. Client02 is shown below.

![Fig 3](./img/F3-Relay-agent-configs.png)

> Note: the relay function runs on the gateway SVIs (Client01/Client02), not on the router labelled `Relay-agent`, which only routes the packets through.

### Step 3: Verify DORA
All six clients receive an IP and gateway from the correct pool, starting at `.11`.

![Fig 4](./img/F4-DHCP-DORA.png)

### Step 4: End-to-end ping
VLAN 10 reaches all other VLANs and the transit links.

![Fig 5](./img/F5-End-to-end-ping.png)

---

## Key Takeaways

- DHCP Discover is a broadcast, so a remote server needs a relay agent.
- The helper address goes on the interface facing the clients, not the one facing the server.
- Routing must work in both directions, or the lease never completes.
- Exclude gateway and static addresses before clients start pulling leases.
- A central server is easier to manage, but it is also a single point of failure.