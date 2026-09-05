# Proyecto 1 - Chapin Red

## Redes de Computadoras 2

**Universidad de San Carlos de Guatemala**  
**Facultad de Ingeniería**  
**Escuela de Ingeniería en Ciencias y Sistemas**

### Datos del estudiante

- **Nombre:** Emily Cordon Ruiz
- **Carné:** 202111530
- **Proyecto:** Proyecto 1 - Chapin Red
- **Curso:** Redes de Computadoras 2
- **Herramienta:** Cisco Packet Tracer

---

# 1. Introducción

El presente proyecto consiste en el diseño e implementación de una red corporativa multi-edificio para la organización **Chapin Red**, utilizando Cisco Packet Tracer.

La infraestructura fue desarrollada utilizando una arquitectura jerárquica de red, segmentación mediante VLANs, enlaces redundantes con EtherChannel, protocolo VTP, Spanning Tree Protocol, direccionamiento mediante VLSM y FLSM, servidores DHCP y enrutamiento dinámico mediante OSPF.

La red permite la comunicación entre diferentes edificios por medio de una red MAN conformada por switches multicapa Cisco 3650.

---

# 2. Objetivos

## Objetivo general

Diseñar e implementar una red empresarial multi-edificio que permita segmentación, redundancia, asignación dinámica de direcciones IP y comunicación mediante enrutamiento dinámico.

## Objetivos específicos

- Implementar VLANs para separar lógicamente los diferentes grupos de usuarios.
- Utilizar VTP para distribuir las VLANs entre los switches.
- Implementar enlaces redundantes utilizando LACP y PAgP.
- Configurar STP para prevenir ciclos en la red.
- Aplicar subnetting VLSM para las VLANs.
- Utilizar subredes /30 en los enlaces punto a punto.
- Implementar OSPF como protocolo de enrutamiento dinámico.
- Configurar servidores DHCP para la asignación automática de direcciones.
- Utilizar DHCP Relay mediante `ip helper-address`.
- Verificar la comunicación entre los diferentes edificios.
- Implementar políticas de seguridad mediante ACLs.

---

# 3. Topología

La red está formada por múltiples switches de acceso, distribución y switches multicapa Cisco 3650.

La infraestructura se divide principalmente en:

- Edificio izquierdo.
- Edificio derecho.
- Red MAN.
- Edificio/segmento administrativo.
- Servidores DHCP.

## Topología general

![Topología general](Capturas/TopologiaCompleta.png)

## Edificio Derecho

![Topología general](Capturas/LadoDer.jpg)

## Edificio Izquierdo

![Topología general](Capturas/LadoIzq.jpg)

---

# 4. Direccionamiento IP

De acuerdo con el carné **202111530**, se utilizaron las siguientes redes base:

| Uso | Red |
|---|---|
| VLANs | 192.188.30.0/24 |
| Enlaces de enrutamiento | 10.4.30.0/24 |

---

# 5. VLANs

Se implementaron cinco VLANs.

| VLAN | Nombre | Red | Máscara | Gateway |
|---:|---|---|---|---|
| 10 | VLAN_Naranja_EdificioIZQ_202111530 | 192.188.30.0/29 | 255.255.255.248 | 192.188.30.1 |
| 20 | VLAN_Verde_EdificioIZQ_202111530 | 192.188.30.8/29 | 255.255.255.248 | 192.188.30.9 |
| 30 | VLAN_Naranja_EdificioDER_202111530 | 192.188.30.16/29 | 255.255.255.248 | 192.188.30.17 |
| 40 | VLAN_Verde_EdificioDER_202111530 | 192.188.30.24/29 | 255.255.255.248 | 192.188.30.25 |
| 99 | VLAN_ADMIN_202111530 | 192.188.30.32/30 | 255.255.255.252 | 192.188.30.33 |

## Distribución de dispositivos

### Edificio izquierdo

| Dispositivo | VLAN |
|---|---:|
| PC1 | 10 - Naranja |
| Laptop0 | 10 - Naranja |
| PC2 | 20 - Verde |
| Laptop1 | 20 - Verde |

### Edificio derecho

| Dispositivo | VLAN |
|---|---:|
| PC3 | 30 - Naranja |
| PC4 | 30 - Naranja |
| Laptop2 | 40 - Verde |
| Laptop3 | 40 - Verde |

### Administración

| Dispositivo | VLAN |
|---|---:|
| PC0 | 99 - ADMIN |

---

# 6. VTP

Se utilizó VTP para distribuir la información de las VLANs.

Configuración utilizada:

```text
Dominio VTP: CHAPINRED
Contraseña: 202111530
```

## Edificio izquierdo

- MS7: VTP Server.
- MS9: VTP Client.
- MS8: VTP Client.
- SW1: VTP Client.
- SW2: VTP Client.

Ejemplo de configuración del servidor:

```bash
configure terminal
vtp domain CHAPINRED
vtp password 202111530
vtp mode server
end
```

Ejemplo de cliente:

```bash
configure terminal
vtp domain CHAPINRED
vtp password 202111530
vtp mode client
end
```

Comando utilizado para verificar:

```bash
show vtp status
```

---

# 7. EtherChannel - LACP

En el edificio izquierdo se implementaron cinco EtherChannel utilizando **LACP**.

| Port-Channel | Conexión | Cantidad de enlaces |
|---|---|---:|
| Po1 | MS9 ↔ MS7 | 3 |
| Po2 | MS9 ↔ MS8 | 3 |
| Po3 | MS8 ↔ MS7 | 3 |
| Po4 | MS9 ↔ SW1 | 2 |
| Po5 | MS8 ↔ SW2 | 2 |

Ejemplo de configuración:

```bash
interface range fa0/1-3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport nonegotiate
channel-group 1 mode active
exit

interface port-channel 1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport nonegotiate
```

Para comprobar los grupos se utilizó:

```bash
show etherchannel summary
```

Un EtherChannel funcionando correctamente presenta indicadores similares a:

```text
Po1(SU)
Fa0/1(P)
Fa0/2(P)
Fa0/3(P)
```

Donde:

- `S`: Port-Channel de capa 2.
- `U`: se encuentra en uso.
- `P`: interfaz correctamente agrupada al Port-Channel.

---

# 8. EtherChannel - PAgP

En el edificio derecho se implementaron tres EtherChannel utilizando **PAgP**.

| Port-Channel | Conexión | Cantidad de enlaces |
|---|---|---:|
| Po6 | MS2 ↔ MS3 | 3 |
| Po7 | MS3 ↔ MS4 | 3 |
| Po8 | MS4 ↔ MS5 | 2 |

Ejemplo:

```bash
interface range fa0/1-3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport nonegotiate
channel-group 7 mode desirable
exit
```

Verificación:

```bash
show etherchannel summary
```

---

# 9. Spanning Tree Protocol

Se configuró STP para evitar bucles de capa 2.

## Edificio izquierdo

MS7 fue configurado como Root Bridge principal:

```bash
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root primary
```

MS9 fue configurado como secundario:

```bash
spanning-tree vlan 10 root secondary
spanning-tree vlan 20 root secondary
```

## Edificio derecho

MS2 fue configurado como Root Bridge principal:

```bash
spanning-tree vlan 30 root primary
spanning-tree vlan 40 root primary
```

MS3 fue configurado como secundario:

```bash
spanning-tree vlan 30 root secondary
spanning-tree vlan 40 root secondary
```

Verificación:

```bash
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 40
```

---

# 10. Red MAN

Para interconectar los switches multicapa se utilizaron enlaces punto a punto con máscara `/30`.

| Enlace | Red | Dispositivo A | Dispositivo B |
|---|---|---|---|
| MS1 ↔ MS7 | 10.4.30.0/30 | MS1: 10.4.30.1 | MS7: 10.4.30.2 |
| MS1 ↔ MS2 | 10.4.30.4/30 | MS1: 10.4.30.5 | MS2: 10.4.30.6 |
| MS7 ↔ MS2 | 10.4.30.8/30 | MS7: 10.4.30.9 | MS2: 10.4.30.10 |
| MS7 ↔ MS6 | 10.4.30.12/30 | MS7: 10.4.30.13 | MS6: 10.4.30.14 |
| MS6 ↔ MS2 | 10.4.30.16/30 | MS6: 10.4.30.17 | MS2: 10.4.30.18 |

Ejemplo de configuración de un enlace de capa 3:

```bash
interface gigabitEthernet1/1/1
no switchport
ip address 10.4.30.1 255.255.255.252
no shutdown
```

También se habilitó el enrutamiento:

```bash
ip routing
```

---

# 11. Enrutamiento dinámico OSPF

Debido a que el último dígito del carné **202111530 es par**, se utilizó el protocolo **OSPF**.

Se configuró:

```text
Process ID: 1
Área: 0
```

Ejemplo en MS1:

```bash
router ospf 1
network 10.4.30.0 0.0.0.3 area 0
network 10.4.30.4 0.0.0.3 area 0
```

Ejemplo en MS7:

```bash
router ospf 1
network 10.4.30.0 0.0.0.3 area 0
network 10.4.30.8 0.0.0.3 area 0
network 10.4.30.12 0.0.0.3 area 0
```

Además se anunciaron las VLAN:

```bash
network 192.188.30.0 0.0.0.7 area 0
network 192.188.30.8 0.0.0.7 area 0
```

En MS2:

```bash
network 192.188.30.16 0.0.0.7 area 0
network 192.188.30.24 0.0.0.7 area 0
```

Y en MS6:

```bash
network 192.188.30.32 0.0.0.3 area 0
```

Para verificar los vecinos:

```bash
show ip ospf neighbor
```

Para comprobar las rutas:

```bash
show ip route
```

Las rutas aprendidas mediante OSPF aparecen identificadas con:

```text
O
```

Ejemplo:

```text
O 192.188.30.0/29
O 192.188.30.8/29
O 192.188.30.16/29
O 192.188.30.24/29
O 192.188.30.32/30
```

---

# 12. Gateways de las VLANs

Las interfaces virtuales SVI fueron configuradas en los switches multicapa.

## MS7

```bash
interface vlan 10
ip address 192.188.30.1 255.255.255.248
no shutdown

interface vlan 20
ip address 192.188.30.9 255.255.255.248
no shutdown
```

## MS2

```bash
interface vlan 30
ip address 192.188.30.17 255.255.255.248
no shutdown

interface vlan 40
ip address 192.188.30.25 255.255.255.248
no shutdown
```

## MS6

```bash
interface vlan 99
ip address 192.188.30.33 255.255.255.252
no shutdown
```

PC0 está conectado en:

```text
MS6 Gi1/0/1 → VLAN 99
```

Configuración:

```bash
interface gigabitEthernet1/0/1
switchport mode access
switchport access vlan 99
spanning-tree portfast
```

---

# 13. Servidores DHCP

Se configuraron dos servidores DHCP.

## DHCP1

Servidor utilizado para el edificio izquierdo.

```text
IP:              10.4.30.22
Máscara:         255.255.255.252
Default Gateway: 10.4.30.21
```

Conexión:

```text
DHCP1 ↔ MS1
Red: 10.4.30.20/30

MS1:   10.4.30.21
DHCP1: 10.4.30.22
```

Pools configurados:

### VLAN 10

```text
Gateway:     192.188.30.1
Inicio:      192.188.30.2
Máscara:     255.255.255.248
```

### VLAN 20

```text
Gateway:     192.188.30.9
Inicio:      192.188.30.10
Máscara:     255.255.255.248
```

### VLAN 99

```text
Gateway:     192.188.30.33
Inicio:      192.188.30.34
Máscara:     255.255.255.252
```

---

## DHCP2

Servidor utilizado para el edificio derecho.

```text
IP:              10.4.30.26
Máscara:         255.255.255.252
Default Gateway: 10.4.30.25
```

Conexión:

```text
DHCP2 ↔ MS1
Red: 10.4.30.24/30

MS1:   10.4.30.25
DHCP2: 10.4.30.26
```

Pools:

### VLAN 30

```text
Gateway:     192.188.30.17
Inicio:      192.188.30.18
Máscara:     255.255.255.248
```

### VLAN 40

```text
Gateway:     192.188.30.25
Inicio:      192.188.30.26
Máscara:     255.255.255.248
```

---

# 14. DHCP Relay

Debido a que los servidores DHCP se encuentran en otra subred, se configuró DHCP Relay utilizando `ip helper-address`.

## MS7

```bash
interface vlan 10
ip helper-address 10.4.30.22

interface vlan 20
ip helper-address 10.4.30.22
```

## MS2

```bash
interface vlan 30
ip helper-address 10.4.30.26

interface vlan 40
ip helper-address 10.4.30.26
```

## MS6

```bash
interface vlan 99
ip helper-address 10.4.30.22
```

Todos los equipos finales fueron configurados para obtener su dirección mediante DHCP.

---

# 15. Pruebas de conectividad

Antes de aplicar las restricciones de seguridad se verificó la comunicación entre las diferentes VLANs.

Se realizaron, entre otras, las siguientes pruebas:

| Origen | Destino | Resultado |
|---|---|---|
| PC1 - VLAN 10 | PC3 - VLAN 30 | Exitoso |
| PC2 - VLAN 20 | Laptop2 - VLAN 40 | Exitoso |
| PC1 - VLAN 10 | PC2 - VLAN 20 | Exitoso |
| PC3 - VLAN 30 | Laptop3 - VLAN 40 | Exitoso |
| PC1 - VLAN 10 | PC0 - VLAN 99 | Exitoso |
| PC0 - VLAN 99 | PC1 - VLAN 10 | Exitoso |

Esto permitió comprobar el funcionamiento de:

- VLANs.
- Troncales.
- Gateways.
- Enrutamiento inter-VLAN.
- OSPF.
- Red MAN.
- DHCP.


![Pruebas de conectividad](Capturas/PruebaPing.png)

---

# 16. Prueba de tolerancia a fallos

Los enlaces EtherChannel permiten conservar conectividad aunque uno de sus enlaces físicos deje de estar disponible.

Para comprobarlo se puede realizar un ping entre dos dispositivos y desconectar temporalmente uno de los puertos pertenecientes a un Port-Channel LACP.

Ejemplo:

```text
Po1 = MS9 ↔ MS7
```

Posteriormente se utiliza:

```bash
show etherchannel summary
```

para verificar que el Port-Channel permanezca activo utilizando los enlaces restantes.


![Prueba EtherChannel](Capturas/EtherChannel.png)

---

# 17. ACL - Control de acceso

Las políticas requeridas para la red son:

- VLAN Naranja debe comunicarse únicamente con VLAN Naranja.
- VLAN Verde debe comunicarse únicamente con VLAN Verde.
- VLAN Naranja no debe comunicarse con VLAN Verde.
- VLAN Verde no debe comunicarse con VLAN Naranja.
- Las VLAN de usuarios no deben iniciar comunicación hacia VLAN ADMIN.
- VLAN ADMIN debe tener acceso hacia las demás VLANs.

## Estado

La configuración de ACL se encuentra pendiente de implementación/validación debido al comportamiento de las ACL sobre las interfaces SVI de los switches multicapa utilizados en Cisco Packet Tracer.

La conectividad general de la red fue validada correctamente antes de aplicar las políticas de filtrado.

---

# 18. Comandos principales de verificación

Durante la implementación se utilizaron los siguientes comandos:

```bash
show vlan brief
show vtp status
show interfaces trunk
show etherchannel summary
show spanning-tree
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree vlan 30
show spanning-tree vlan 40
show cdp neighbors
show interfaces status
show ip interface brief
show ip ospf neighbor
show ip route
show running-config
show access-lists
ping
```

---

# 19. Resultados

La infraestructura implementada permite:

- Separación lógica de los usuarios mediante VLANs.
- Propagación de VLANs mediante VTP.
- Redundancia mediante EtherChannel.
- Uso de LACP en el edificio izquierdo.
- Uso de PAgP en el edificio derecho.
- Prevención de ciclos mediante STP.
- Comunicación entre edificios mediante una red MAN.
- Enrutamiento dinámico mediante OSPF.
- Enrutamiento entre VLANs.
- Asignación automática de direcciones mediante DHCP.
- Uso de DHCP Relay entre diferentes subredes.
- Comunicación entre los dispositivos de los diferentes edificios.

---

# 20. Conclusiones

1. La utilización de VLANs permitió dividir la red en diferentes dominios lógicos, mejorando su organización y facilitando la administración de los dispositivos.

2. VTP facilitó la propagación y administración de las VLANs entre los diferentes switches pertenecientes a un mismo dominio.

3. Los protocolos LACP y PAgP permitieron agrupar múltiples enlaces físicos en enlaces lógicos, proporcionando redundancia y mayor disponibilidad.

4. STP permitió prevenir posibles ciclos producidos por la existencia de múltiples caminos entre los switches.

5. El uso de OSPF permitió que los switches multicapa aprendieran dinámicamente las diferentes redes existentes en la infraestructura.

6. DHCP junto con `ip helper-address` permitió asignar direcciones IP automáticamente a dispositivos ubicados en subredes diferentes a los servidores DHCP.

7. El proyecto permitió integrar conocimientos de capa 2 y capa 3 mediante VLANs, EtherChannel, STP, VTP, subnetting, DHCP y enrutamiento dinámico.

---

# 21. Estructura del repositorio

```text
REDES2_1S2026_202111530/
│
├── README.md
│
└── Proyecto1/
    ├── Proyecto1_202111530.pkt
    │
    └── Capturas/
        ├── TopologiaGeneral.png
        ├── VTP.png
        ├── EtherChannelLACP.png
        ├── EtherChannelPAgP.png
        ├── STP.png
        ├── OSPF.png
        ├── DHCP.png
        ├── Ping.png
        └── ToleranciaFallos.png
```

---

# 22. Herramientas utilizadas

- Cisco Packet Tracer.
- Git.
- GitHub.
- Markdown.

---

**Carné:** 202111530  
**Proyecto 1 - Redes de Computadoras 2**