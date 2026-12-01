# Enrutamiento dinámico RIPv2 y OSPFv2 en Cisco Packet Tracer

Laboratorio de **Redes de Computadoras I** (E.A.P. Ingeniería de Telecomunicaciones, UNMSM).
Se implementa una red corporativa de 6 routers Cisco 1941 y 4 LAN, primero con **RIPv2** y luego con **OSPFv2 (área 0)**, y se verifica la conectividad en cada caso.

![Topología](img/topologia.png)

## Contenido del repositorio

```
.
├── README.md
├── docs/
│   ├── 01-enunciado-laboratorio.pdf         # enunciado y procedimiento
│   ├── 02-guion-laboratorio-packet-tracer.pdf   # desarrollo con capturas
│   └── 03-guion-capturas-rip-ospf.pdf       # análisis de paquetes RIP/OSPF
├── img/                                     # topología y capturas
├── rip/                                     # proyecto Packet Tracer con RIPv2
└── ospf/                                    # proyecto Packet Tracer con OSPFv2
```

## Herramientas

- Cisco Packet Tracer (los archivos `.pkt` se abren con él).
- Opcional: GNS3 y Wireshark para la captura de paquetes (ver `docs/03`).

## Direccionamiento

**LAN** (cada una con su router como gateway `.1`):

| LAN | Red | Router |
|---|---|---|
| LAN 1 | 172.16.84.0/24 | R1 (PC1: 172.16.84.10) |
| LAN 2 | 172.16.85.0/24 | R2 |
| LAN 3 | 172.16.86.0/24 | R5 |
| LAN 4 | 172.16.87.0/24 | R6 |

**Enlaces WAN**: la red 10.1.1.0/24 se reparte con VLSM en subredes /30.

| Enlace | Red | Extremo A | Extremo B |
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

## Configuración

### RIPv2 (carpeta `rip/`)

Ejemplo en R1; en los demás routers solo cambian las redes que tengan conectadas (en R4 basta `10.0.0.0`).

```
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 172.16.0.0
```

### OSPFv2, área 0 (carpeta `ospf/`)

Ejemplo en R1 (router ID `1.1.1.1`). Cada router usa su número como ID: R2 = `2.2.2.2`, y así hasta R6 = `6.6.6.6`.

```
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 network 172.16.84.0 0.0.0.255 area 0
 network 10.1.1.0 0.0.0.3 area 0
 network 10.1.1.4 0.0.0.3 area 0
 network 10.1.1.16 0.0.0.3 area 0
```

## Verificación

Comandos usados en cada router:

```
show running-config
show ip route
show ip protocols
traceroute <ip>
```

Solo OSPF:

```
show ip ospf interface
show ip ospf neighbor
show ip ospf database
```

Desde las PC: `ping` y `tracert` hacia las otras LAN.

## Resultados

**Sin protocolo de enrutamiento.** Solo hay rutas conectadas (`C`) y locales (`L`). Cada PC llega a su gateway y cada router a sus vecinos directos, pero el ping entre LAN distintas falla porque los routers no conocen las demás redes.

**RIPv2.** Los seis routers corren RIP versión 2 con resumen automático desactivado, y cada uno aprende de sus tres vecinos directos (distancia administrativa 120).

**OSPFv2.** Los seis routers forman un único dominio en el área 0 y ven los seis router ID (1.1.1.1 a 6.6.6.6). Aparecen rutas `O` en la tabla de rutas, y el ping entre PC1–PC2, PC2–PC3 y PC3–PC4 es exitoso. El primer paquete puede perderse mientras se completa la convergencia.

Costos OSPF observados (costo = 10⁸ / ancho de banda):

| Tipo de interfaz | Ancho de banda | Costo |
|---|---|---|
| GigabitEthernet | 100 Mbps (valor por defecto) | 1 |
| Serial | 1.544 Mbps | 64 |

Con estos costos, OSPF prefiere los caminos por Gigabit frente a los seriales cuando existen ambos.

Vecinos de R1 en OSPF, todos en estado FULL:

| Vecino | Router ID | Dirección |
|---|---|---|
| R2 | 2.2.2.2 | 10.1.1.2 |
| R3 | 3.3.3.3 | 10.1.1.6 |
| R5 | 5.5.5.5 | 10.1.1.18 |

En la captura de paquetes entre R3 y R4, el Hello de OSPF viaja con intervalo de 10 s y dead interval de 40 s, y RIPv2 envía sus actualizaciones a la dirección multicast 224.0.0.9.

## Nota sobre los dos proyectos

RIPv2 y OSPFv2 se implementan sobre la **misma topología** pero en **archivos separados**, para que cada uno muestre un solo protocolo. Si se activaran los dos en el mismo router, OSPF (distancia 110) tendría prioridad sobre RIP (120) en la tabla de rutas.
