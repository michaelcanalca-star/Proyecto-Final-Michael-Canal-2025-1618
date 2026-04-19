# Proyecto Final Michael Canal 2025-1618

## Introducción

En este proyecto final se realizó la configuración completa de una infraestructura de red empresarial en Cisco Packet Tracer, aplicando conocimientos fundamentales de redes, switching, routing, seguridad y conectividad inalámbrica.

La idea principal fue construir una red funcional, organizada y segura, capaz de ofrecer conectividad entre múltiples segmentos de usuarios, administración centralizada y alta disponibilidad.

Durante el desarrollo se configuraron routers, switches, servidor, controlador inalámbrico (WLC), puntos de acceso y clientes finales.

---

## Objetivos del proyecto

- Implementar comunicación entre múltiples redes.
- Segmentar usuarios mediante VLANs.
- Configurar redundancia de gateway con HSRP.
- Implementar EtherChannel con LACP.
- Configurar DHCP centralizado.
- Habilitar acceso remoto seguro por SSH.
- Implementar red inalámbrica administrada por WLC.
- Aplicar pruebas reales de funcionamiento.

---

## Equipos utilizados

### Routers

- R1-C
- R2-C
- R3-C
- R4

### Switches

- SW1
- SW2
- SW3

### Servidores y equipos especiales

- DNS-WEB-DHCP
- WLC
- AP-BIBLIOTECA
- AP-LOBBY

### Clientes

- Duarte
- Sánchez
- Mella-Admin
- Duarte-W
- Mella-W
- Sanchez-W

---

## Tecnologías aplicadas

- VLAN
- Trunking
- Inter-VLAN Routing
- HSRP
- EtherChannel (LACP)
- Spanning Tree Protocol
- DHCP
- DNS
- HTTP
- SSH
- WLAN
- WPA2-Personal
- Wireless LAN Controller

---

## Desarrollo realizado

Primero se trabajó la identidad de cada dispositivo, colocando nombres, usuarios administrativos, cifrado de contraseñas y acceso remoto por SSH.

Luego se configuró el direccionamiento IP completo de routers y enlaces entre redes.

Después se trabajó la parte de switching, creando VLANs para separar usuarios estudiantes, académicos y administración, además de trunks entre switches y routers.

También se implementó EtherChannel para unir enlaces físicos y mejorar disponibilidad.

Se configuró HSRP entre R1-C y R4 para que la red tenga gateway virtual y respaldo automático.

Posteriormente se creó DHCP centralizado en R2-C para entregar IP automáticas a los clientes.

En la parte inalámbrica se configuró el WLC, los Access Points y los perfiles WiFi solicitados en la práctica.

---

## Validaciones realizadas

Se realizaron pruebas reales de:

- Ping entre redes.
- Ping hacia servidor.
- Entrega DHCP.
- Acceso SSH.
- Estado HSRP.
- EtherChannel activo.
- Clientes WiFi conectados correctamente.

---

## Conclusión personal

En este proyecto puse en práctica muchos conocimientos importantes de redes. Aprendí bastante sobre cómo se organiza una infraestructura real y cómo se integran varias tecnologías al mismo tiempo.

También entendí que no solo se trata de poner comandos, sino de seguir un orden lógico, validar cada paso y resolver errores cuando aparecen.

Fue una experiencia muy completa y considero que este proyecto demuestra una red funcional, segura y bien estructurada.

---

## Autor

Michael Canal  
Matrícula: 2025-1618
