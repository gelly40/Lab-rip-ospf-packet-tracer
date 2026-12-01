# OSPFv2 project

Packet Tracer file for this part: `laboratorio_8-OSPF.pkt`.

Configuration common to all routers: process `ospf 1`, area 0, router IDs 1.1.1.1 to 6.6.6.6.

## Advertised networks (`show ip protocols`)

| Router | LAN | /30 links |
|---|---|---|
| R1 | 172.16.84.0/24 | 10.1.1.0, 10.1.1.4, 10.1.1.16 |
| R2 | 172.16.85.0/24 | 10.1.1.0, 10.1.1.8, 10.1.1.20 |
| R3 | — | 10.1.1.4, 10.1.1.8, 10.1.1.12 |
| R4 | — | 10.1.1.12, 10.1.1.24, 10.1.1.28 |
| R5 | 172.16.86.0/24 | 10.1.1.16, 10.1.1.24, 10.1.1.32 |
| R6 | 172.16.87.0/24 | 10.1.1.20, 10.1.1.28, 10.1.1.32 |

R1 screenshot:

![R1 OSPF](../img/r1-show-ip-protocols-ospf.png)
