# Multi-branch network design

**CE 463 Introduction to Computer Communication Networks · Spring 2025 · American University of the Middle East (AUM), Kuwait**

## The problem

Connect a central office, a remote branch and an ISP into one routed network with efficient addressing.

## The idea

Subnet the given address spaces with VLSM, configure three routers with RIPv1 and static default routes in Cisco Packet Tracer, and verify every path.

## How it works

**Addressing**
- ISP LAN `198.150.202.128/27` → two `/28` subnets (`.128/28`, `.144/28`)
- ISP–C link `198.150.200.64/28`
- C LAN and C–Branch link carved from `192.168.1.0/24` (C LAN sized for 50 hosts)
- Branch LAN `10.10.2.0/23` → two subnets

**Routers**
- **C router:** the hub, linking the branch and the ISP
- **Branch router:** serial link to C; forwards non-local traffic to C
- **ISP router:** serial link to C; external connectivity

Each router was cleared and reloaded, given a basic configuration, and had its serial and Ethernet interfaces configured. Routes were set with RIPv1 plus static default routes.

## Software and tools

Cisco Packet Tracer.

## How to run it

Open `packet-tracer/network.pkt` (or `network-v2.pkt`) in Cisco Packet Tracer.

## Results

All routers and PCs reach each other (verified with `ping` and `traceroute`). Problems found and fixed along the way: wrong DCE/DTE cable assignment on a serial link, and missing RIP `network` statements.

## Figures

**Topology with the address plan**

![Topology with the address plan](images/topology-addressing.jpg)

**Topology in Packet Tracer**

![Topology in Packet Tracer](images/packet-tracer-topology.jpg)

**Design and verification flowchart**

![Design and verification flowchart](images/flowchart.jpg)

**Serial links between the C, Branch and ISP routers**

![Serial links between the C, Branch and ISP routers](images/router-links.jpg)

**Ping tests from router C**

![Ping tests from router C](images/router-c-ping.jpg)

**Ping test from PC1**

![Ping test from PC1](images/pc1-ping.jpg)

**Ping test from PC2**

![Ping test from PC2](images/pc2-ping.jpg)

## Team

- Lolwah Alenezi
- Farah Alhayek
- Nourah AlSubaiei

Instructor: Prof. Wael Aly

## What's in this repo

| Path | What it is |
|---|---|
| `packet-tracer/*.pkt` | Packet Tracer topologies |
| `docs/slides.pptx` | Subnetting, addressing table, topology, configuration, verification |
| `images/` | Photos, plots, diagrams and screenshots |

## License

Reports, slides and figures are under [CC BY 4.0](LICENSE).

Student ID numbers have been removed from the published reports, slides and figures.

---
Part of [Farah AlHayek's portfolio](https://hayooka.github.io/#coursework).
