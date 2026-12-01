# Proyecto RIPv2

Archivo de Packet Tracer de esta parte: `laboratorio_8-RIP.pkt`.

Configuración común a los seis routers: RIP versión 2, `no auto-summary`, redes `10.0.0.0` y `172.16.0.0` (R4 solo `10.0.0.0`).

## Vecinos RIP observados con `show ip protocols`

| Router | Vecinos (gateway) |
|---|---|
| R1 | 10.1.1.2, 10.1.1.6, 10.1.1.18 |
| R2 | 10.1.1.1, 10.1.1.10, 10.1.1.22 |
| R3 | 10.1.1.5, 10.1.1.9, 10.1.1.14 |
| R4 | 10.1.1.13, 10.1.1.26, 10.1.1.30 |
| R5 | 10.1.1.17, 10.1.1.25, 10.1.1.34 |
| R6 | 10.1.1.21, 10.1.1.29, 10.1.1.33 |

Captura de R1:

![R1 RIP](../img/r1-show-ip-protocols-rip.png)
