# Guía para Agentes (`AGENTS.md`)

## Propósito del proyecto
Diseño, implementación y documentación de una red empresarial multi-sitio (6 zonas diferenciadas por color y función) simulada en **Cisco Packet Tracer**. Incluye segmentación por VLANs, enrutamiento dinámico OSPF en dual-stack (IPv4/IPv6), telefonía IP (VoIP con Cisco CallManager Express), servicios DHCP/DNS/Web y políticas de seguridad mediante listas de control de acceso (ACLs).

## Stack tecnológico
- **Simulación de red:** Cisco Packet Tracer (`.pkt`), Cisco IOS 12.2 (Switches Catalyst 2960) y 12.4 (Routers 2811).
- **Protocolos y servicios:** OSPF (IPv4 e IPv6, área 25), IEEE 802.1Q (VLANs y Router-on-a-Stick), Frame Relay, DHCPv4/DHCPv6, DNS, HTTP, VoIP (SCCP / `telephony-service` / `dial-peer`), ACLs extendidas IPv4 e IPv6.
- **Documentación:** Markdown (`README.md`) y PDF generado desde LaTeX (`Documento_redes-1.pdf`).

## Estructura del repositorio
```text
.
├── AGENTS.md                                      # Guía de contexto y reglas para agentes
├── README.md                                      # Descripción general y resumen de zonas/VLANs
├── Documento_redes-1.pdf                          # Manual técnico con diseño, pruebas y running-configs
├── Proyecto Unidad 2 Packet Tracer (2) (1).pkt    # Archivo de simulación de Cisco Packet Tracer
└── .gitignore                                     # Reglas de exclusión de archivos temporales y secretos
```

## Instalación, ejecución, pruebas y linting
Este repositorio contiene entregables de simulación (`.pkt`) y documentación técnica (`.pdf`), por lo que no utiliza un sistema de compilación o gestor de paquetes de software tradicional.

- **Instalación y ejecución:**
  Abrir `Proyecto Unidad 2 Packet Tracer (2) (1).pkt` directamente en la aplicación de escritorio **Cisco Packet Tracer** (v8.x o superior).
- **Verificación de estado del repositorio (comandos verificados):**
  ```bash
  git status
  git log --oneline -n 5
  ```
- **Pruebas de red (dentro de Cisco Packet Tracer CLI / Simulation Mode):**
  - Verificar conectividad ICMP entre VLANs y zonas: `ping <ip-destino>` / `ping ipv6 <ipv6-destino>`
  - Verificar vecinos y rutas OSPF: `show ip ospf neighbor`, `show ip route`, `show ipv6 ospf neighbor`, `show ipv6 route`
  - Verificar telefonía VoIP: `show ephone`, `show dial-peer voice summary`
  - Verificar políticas de seguridad: `show access-lists`, `show ipv6 access-list`
- **Linting:**
  No hay linter automatizado configurado en el repositorio. Revisar que los archivos `.md` mantengan sintaxis Markdown válida.

## Convenciones de código y documentación
- **Configuraciones Cisco IOS (en anexos y documentación):**
  - Mantener nombres de pools DHCP y ACLs descriptivos en `MAYUSCULAS_CON_GUIONES_BAJOS` (ej. `ADMINISTRACION_POOL`, `WIRELESS_IPV6`, `SSH_HTTPS_ADMIN_IPV6`).
  - Mantener consistencia entre el número de subinterfaz (`FastEthernet0/0.<vlan>`) y el tag `encapsulation dot1Q <vlan>`.
- **Entregables binarios:**
  - Los archivos `.pkt` y `.pdf` de documentación son entregables intencionales del proyecto y deben conservarse en el control de versiones.
- **Mensajes de commit:**
  - Usar Conventional Commits en inglés (`chore:`, `docs:`, `fix:`, `refactor:`).

## Reglas de seguridad
- **Secretos y credenciales:** cualquier credencial real, token o clave externa debe inyectarse únicamente mediante variables de entorno y documentarse en `.env.example` con el placeholder `CHANGE_ME`.
- **Archivos sensibles:** nunca versionar archivos `.env`, `*.pem`, `*.key`, `credentials*.json` ni `token*.txt`.

## Flujo de trabajo Git
- Trabajar siempre en ramas con prefijo `dev/*`.
- Las ramas `dev/*` deben integrarse hacia `develop-AGENTS`, **nunca** directamente a `main` ni a `develop`.
- No reescribir historia publicada ni forzar cambios destructivos.
