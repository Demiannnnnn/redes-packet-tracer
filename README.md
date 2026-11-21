# Red Multi-Sitio — Cisco Packet Tracer

Diseño e implementación de una red empresarial de 6 sitios con segmentación por VLANs, enrutamiento dinámico dual-stack (IPv4/IPv6), telefonía VoIP y políticas de seguridad mediante ACLs.

## Características principales

- **Enrutamiento dinámico:** OSPF (IPv4 e IPv6, área 25) entre 6 routers interconectados mediante enlaces seriales punto a punto y Frame Relay.
- **Dual stack IPv4/IPv6:** implementado en todas las zonas, con DHCP y DNS operando en ambos protocolos.
- **Segmentación por VLANs:** separación lógica por función (Administración, Servidores, VoIP, Usuarios, Desarrollo, Wireless y Sucursal) en cada sitio.
- **Telefonía IP (VoIP):** Cisco CallManager Express (`telephony-service`) con plan de numeración por sede y `dial-peer` configurados entre sitios.
- **Red inalámbrica:** integración de Access Point y Wireless Router con dispositivos móviles y laptops.
- **Políticas de seguridad (ACLs):** restricción de acceso administrativo (SSH/HTTPS) y aislamiento de tráfico wireless (solo acceso a servidores y DHCP) en IPv4 e IPv6.
- **Servicios de red:** DHCP (IPv4/IPv6), DNS (`www.a.com`) y servidor web configurados y validados con pruebas de conectividad.

## Estructura de zonas y VLANs

| Zona | VLANs | Redes IPv4 | Redes IPv6 | Función | Prefijo VoIP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Rosa** | 10, 30, 60 | `192.168.11.0/24`, `192.168.10.0/24`, `192.168.12.0/24` | `1234:5678:2F5A:1C9B:4B5A:C:10::/112`, `...:60::/112` | Admin + VoIP + Wireless | `2...` |
| **Celeste** | 40, 60 | `17.15.36.0/25`, `17.15.36.128/25` | `1234:5678:2F5A:1C9B:4B5A:16:10::/112`, `...:30::/112` | Usuarios + Wireless | — |
| **Morada** | 30, 70 | `192.168.40.0/24`, `192.168.41.0/24` | `1234:5678:2F5A:1C9B:4B5A:1:10::/112` | VoIP + Sucursal | `3...` |
| **Naranja** | 30, 50 | `192.168.30.0/24`, `192.168.31.0/24` | `1234:5678:2F5A:1C9B:4B5A:9:10::/112` | VoIP + Desarrollo | `1...` |
| **Amarilla** | 10, 20, 30 | `192.168.22.0/24`, `192.168.21.0/24`, `192.168.20.0/24` | `1234:5678:2F5A:1C9B:4B5A:12:30::/112`, `...:10::/112` | Admin + Servidores + VoIP | `4...` |
| **Azul** | 40 | `172.15.37.0/24` | `1234:5678:2F5A:1C9B:4B5A:15:10::/112` | Usuarios | — |

## Contenido del repositorio

- [`Proyecto Unidad 2 Packet Tracer (2) (1).pkt`](Proyecto%20Unidad%202%20Packet%20Tracer%20%282%29%20%281%29.pkt): topología completa simulada en Cisco Packet Tracer.
- [`Documento_redes-1.pdf`](Documento_redes-1.pdf): manual técnico con justificación de diseño, diagramas, tablas de direccionamiento, configuraciones de routers y switches, y pruebas de validación.

## Documentación técnica

El diseño completo —justificación de decisiones (OSPF vs. RIP, dual stack), esquema de direccionamiento por zona, configuraciones completas (`running-config`) de cada router y switch en los anexos, y pruebas de validación (conectividad ICMP IPv4/IPv6, llamadas VoIP y resolución DNS)— está detallado en [`Documento_redes-1.pdf`](Documento_redes-1.pdf).

## Cómo abrir el proyecto

1. Instalar **Cisco Packet Tracer** (versión 8.x o compatible).
2. Abrir el archivo [`Proyecto Unidad 2 Packet Tracer (2) (1).pkt`](Proyecto%20Unidad%202%20Packet%20Tracer%20%282%29%20%281%29.pkt) incluido en este repositorio.

