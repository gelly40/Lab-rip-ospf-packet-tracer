# Proyecto OSPFv2

Archivo de Packet Tracer de esta parte: `laboratorio_8-OSPF.pkt`.

Configuración común: proceso `ospf 1`, área 0, router ID 1.1.1.1 a 6.6.6.6.

## Redes anunciadas (`show ip protocols`)

| Router | LAN | Enlaces /30 |
|---|---|---|
| R1 | 172.16.84.0/24 | 10.1.1.0, 10.1.1.4, 10.1.1.16 |
| R2 | 172.16.85.0/24 | 10.1.1.0, 10.1.1.8, 10.1.1.20 |
| R3 | — | 10.1.1.4, 10.1.1.8, 10.1.1.12 |
| R4 | — | 10.1.1.12, 10.1.1.24, 10.1.1.28 |
| R5 | 172.16.86.0/24 | 10.1.1.16, 10.1.1.24, 10.1.1.32 |
| R6 | 172.16.87.0/24 | 10.1.1.20, 10.1.1.28, 10.1.1.32 |

Captura de R1:

![R1 OSPF](../img/r1-show-ip-protocols-ospf.png)
