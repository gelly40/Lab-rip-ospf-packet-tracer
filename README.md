# Dynamic Routing with RIPv2 and OSPFv2 in Cisco Packet Tracer

Lab for **Computer Networks I** (Telecommunications Engineering, UNMSM).
It implements a corporate network of 6 Cisco 1941 routers and 4 LANs, first with **RIPv2** and then with **OSPFv2 (area 0)**, and verifies connectivity in each case.

![Topology](img/topologia.png)

## Repository contents

```
.
├── README.md
├── docs/
│   ├── 01-enunciado-laboratorio.pdf             # lab statement and procedure
│   ├── 02-guion-laboratorio-packet-tracer.pdf   # walkthrough with screenshots
│   └── 03-guion-capturas-rip-ospf.pdf           # RIP/OSPF packet analysis
├── img/                                         # topology and screenshots
├── rip/                                         # Packet Tracer project with RIPv2
└── ospf/                                        # Packet Tracer project with OSPFv2
```

> The documents in `docs/` are written in Spanish.

## Tools

- Cisco Packet Tracer (needed to open the `.pkt` files).
- Optional: GNS3 and Wireshark for packet capture (see `docs/03`).

## Addressing

**LANs** (each one uses its router as the gateway, address `.1`):

| LAN | Network | Router |
|---|---|---|
| LAN 1 | 172.16.84.0/24 | R1 (PC1: 172.16.84.10) |
| LAN 2 | 172.16.85.0/24 | R2 |
| LAN 3 | 172.16.86.0/24 | R5 |
| LAN 4 | 172.16.87.0/24 | R6 |

**WAN links**: the 10.1.1.0/24 network is split with VLSM into /30 subnets.

| Link | Network | Side A | Side B |
|---|---|---|---|
| R1 – R2 | 10.1.1.0/30 | R1 `.1` | R2 `.2` |
| R1 – R3 | 10.1.1.4/30 | R1 `.5` | R3 `.6` |
| R2 – R3 | 10.1.1.8/30 | R2 `.9` | R3 `.10` |
| R3 – R4 | 10.1.1.12/30 | R3 `.13` | R4 `.14` |
| R1 – R5 | 10.1.1.16/30 | R1 `.17` | R5 `.18` |
| R2 – R6 | 10.1.1.20/30 | R2 `.21` | R6 `.22` |
| R4 – R5 | 10.1.1.24/30 | R4 `.25` | R5 `.26` |
| R4 – R6 | 10.1.1.28/30 | R4 `.29` | R6 `.30` |
| R5 – R6 | 10.1.1.32/30 | R5 `.33` | R6 `.34` |

## Configuration

### RIPv2 (`rip/` folder)

Example on R1. On the other routers only the connected networks change (R4 only needs `10.0.0.0`).

```
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 172.16.0.0
```

### OSPFv2, area 0 (`ospf/` folder)

Example on R1 (router ID `1.1.1.1`). Each router uses its own number as ID: R2 = `2.2.2.2`, and so on up to R6 = `6.6.6.6`.

```
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 network 172.16.84.0 0.0.0.255 area 0
 network 10.1.1.0 0.0.0.3 area 0
 network 10.1.1.4 0.0.0.3 area 0
 network 10.1.1.16 0.0.0.3 area 0
```

## Verification

Commands used on each router:

```
show running-config
show ip route
show ip protocols
traceroute <ip>
```

OSPF only:

```
show ip ospf interface
show ip ospf neighbor
show ip ospf database
```

From the PCs: `ping` and `tracert` to the other LANs.

## Results

**No routing protocol.** Only connected (`C`) and local (`L`) routes exist. Each PC reaches its gateway and each router reaches its directly connected neighbors, but pings between different LANs fail because the routers do not know the other networks.

**RIPv2.** All six routers run RIP version 2 with automatic summarization disabled, and each one learns routes from its three directly connected neighbors (administrative distance 120).

**OSPFv2.** All six routers form a single domain in area 0 and see all six router IDs (1.1.1.1 to 6.6.6.6). `O` routes appear in the routing table, and pings between PC1–PC2, PC2–PC3 and PC3–PC4 succeed. The first packet may be lost while convergence completes.

Observed OSPF costs (cost = 10⁸ / bandwidth):

| Interface type | Bandwidth | Cost |
|---|---|---|
| GigabitEthernet | 100 Mbps (default value) | 1 |
| Serial | 1.544 Mbps | 64 |

With these costs, OSPF prefers paths over Gigabit links to serial links when both exist.

R1's OSPF neighbors, all in FULL state:

| Neighbor | Router ID | Address |
|---|---|---|
| R2 | 2.2.2.2 | 10.1.1.2 |
| R3 | 3.3.3.3 | 10.1.1.6 |
| R5 | 5.5.5.5 | 10.1.1.18 |

In the packet capture between R3 and R4, the OSPF Hello is sent every 10 s with a dead interval of 40 s, and RIPv2 sends its updates to the multicast address 224.0.0.9.

## Note on the two projects

RIPv2 and OSPFv2 are implemented on the **same topology** but in **separate files**, so that each one shows a single protocol. If both were enabled on the same router, OSPF (administrative distance 110) would take priority over RIP (120) in the routing table.

