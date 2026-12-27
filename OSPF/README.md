# Multi-Area OSPF for a Segmented Enterprise Network

`OSPFv2` `Multi-Area Design` `DR/BDR Election` `LSA Analysis` `Stub / Totally Stubby / NSSA` `Route Redistribution` `Virtual Link` `Cisco IOS` `EVE-NG` `Troubleshooting`

An enterprise routing design built and validated in EVE-NG: a backbone, a transit site, a branch with restricted routing, and a site with no direct backbone connection.

## Topology

![Topology](NETWORK-DESIGN.png)

| Segment | Role in the design |
|---|---|
| Area 0 | Core: three routers on a shared switched segment |
| Area 1 | Transit site |
| Area 2 | Branch where routing tables are kept small |
| Area 3 | Remote site with no direct link to Area 0 |

## Core Concepts

1. **Areas** limit how far topology changes spread and keep databases smaller.
2. **DR/BDR** reduce the number of full adjacencies on a shared segment.
3. **LSA types** show who advertised a route and how far it travels.
4. **Stub and NSSA areas** filter external routes from sites that do not need them.
5. **Virtual links** connect a detached area to the backbone through a transit area.

## Tasks

### 1. Deterministic DR/BDR election
**Goal:** decide which core router leads the segment instead of leaving it to boot order.

- Set priorities: R1 = 200, R2 = 100, R3 = 0.
- Verified R1 as DR and R2 as BDR from R3.

![DR and BDR](img/F1-dr-bdr.png)

- Lowered R2 to priority 0 to confirm that two DROTHERs stay in 2WAY.

![DROTHER 2WAY](img/F2-drother-2way.png)

### 2. External routes and LSA analysis
**Goal:** bring outside prefixes into OSPF and trace how they are advertised.

- Redistributed four static test prefixes on R1, making it an ASBR.

![Redistribution](img/F3-static-redistribute.png)

- Identified LSA Types 1 to 5 in R2's database.

![LSA database](img/F4-lsdb-types-1-5.png)

### 3. Reducing branch routing tables
**Goal:** give the Area 2 router only the routes it needs.

- **Stub:** external routes are blocked and a default route is injected.

![Stub](img/F5-stub-area.png)

- **Totally stubby:** inter-area routes are removed too, leaving one default route.

![Totally stubby](img/F6-totally-stubby.png)

- **NSSA:** R1's Type 5 routes stay blocked, while an external prefix originated inside Area 2 (on R3) arrives as `O N2`.

![NSSA route](img/F7-nssa-type7.png)

- R3, which borders Area 0, still holds R1's prefixes as `O E2`.

![R3 routing table](img/F8-nssa-external-routes.png)

### 4. Connecting a detached site
**Goal:** make Area 3 reachable without new cabling.

- Built a virtual link between R2 and R4 across Area 1.

![Virtual link config](img/F9-vlink-config.png)

- Verified the link is up, the adjacency is FULL and R1 reaches 6.6.6.6 in Area 3.

![Virtual link up](img/F10-vlink-up.png)

## Key Takeaways

- Set DR priority deliberately. A change does not take over from a sitting DR until OSPF resets.
- Choose the area type by what the site needs: the fewer routes, the smaller the table.
- An empty neighbor table is often a layer 1 or 2 problem. Here, fixing the path through the switch came before any OSPF tuning.
- A virtual link is a temporary fix. In a permanent design, connect the area to the backbone directly.