# Manual técnico — Proyecto Conectividad XXI
**Curso:** Redes de Computadoras 2 · **Universidad:** Universidad de San Carlos de Guatemala, Facultad de Ingeniería  
**Estudiante:** Emily Flor de Maria Cordon Ruiz · **Carné:** 20111530 · **Período:** Segundo semestre de 2026  
**Simulador:** Cisco Packet Tracer 8.2 o posterior · **Archivo:** `Proyecto2_20111530.pkt`


## 1. Introducción y objetivos
Se diseñó/adaptó una infraestructura de tres proveedores nacionales (FibraNet GT, AndinaCom y MoonLink) interconectados mediante BGP. Cada proveedor conserva un protocolo y estructura acordes con sus requerimientos: árbol con OSPF, jerárquica con OSPF y redundancia HSRP, y hub-and-spoke con EIGRP y servicio Wi-Fi. Los servicios corporativos se distribuyen mediante DHCP centralizado y servidor DNS/HTTP. El proyecto contempla controles por ACL extendidas.

**Objetivo general:** disponer de comunicación inter-ISP verificable, asignación dinámica de IP, acceso a servicios compartidos, continuidad ante falla del gateway y segmentación según la política del enunciado.

## 2. Arquitectura y justificación
### 2.1 FibraNet GT — topología en árbol
Se aprecia una estructura que ramifica desde `FGT-CORE` hacia distribución/acceso y dos departamentos (`FGT-ADMIN` y `FGT-CLIENTES`). La estructura facilita administración por ramas, crecimiento controlado y aislamiento de fallas en la periferia. Se usa OSPF para divulgar rutas internas. `FGT-WEB-DNS` hospeda DNS y HTTP/HTTPS.

![Topología de FibraNet](capturas/fibraNET.png)

### 2.2 AndinaCom — topología jerárquica
Se mantienen capas de núcleo y distribución, enlaces redundantes, gateways virtuales por HSRP y dos LAN departamentales. Esto permite continuidad frente a fallos de una interfaz/gateway, segmentación y mantenimiento sin reemplazar toda la infraestructura. OSPF maneja la distribución de rutas internas; `AND-DHCP-SRV` administra los pools de toda la topología.

![Topología de AndinaCom](capturas/andinacom.png)

### 2.3 MoonLink — topología hub-and-spoke
`ML-CENTRAL` conecta a los nodos spoke de Soporte y Seguridad, expansión y el segmento Wi-Fi. Centraliza el intercambio de rutas y favorece el control operativo; su limitación es la dependencia del hub, por lo que debe monitorearse. Se usa EIGRP AS 100 (según rótulo de la topología), sujeto a validación en la CLI.

![Topología de MoonLink](capturas/moonlink.png)

### 2.4 Interconexión nacional
Se utiliza **eBGP** entre sistemas autónomos: FibraNet **65001**, AndinaCom **65002** y MoonLink **65003**. La interconexión forma un triángulo de tres enlaces /30 y ofrece rutas directas entre operadores. Los enlaces interiores EtherChannel no se modificaron durante el cambio de carné; su modo y cantidad deben verificarse con CLI.

![Topología global](capturas/general.png)

## 3. Plan de direccionamiento
**Nota de diseño:** La terminación de carné **30** se aplica en la interconexión como `192.168.30.x`; los bloques de LAN derivados del enunciado corresponden a `172.16.10.0/24`, `172.16.20.0/24` y `172.16.32.0/24`. La red de interconexión se subdivide en enlaces **/30**, no debe usarse literalmente `192.168.30.0/16` en cada enlace.

| ISP | Segmento | Subred | Gateway / HSRP |
|---|---|---|---|
| FibraNet | Administración | 172.16.10.0/25 | 172.16.10.1 |
| FibraNet | Atención al Cliente | 172.16.10.128/25 | 172.16.10.129 |
| AndinaCom | Ventas (VLAN 10) | 172.16.20.0/26 | 172.16.20.1 (virtual) |
| AndinaCom | Facturación (VLAN 20) | 172.16.20.64/26 | 172.16.20.65 (virtual) |
| MoonLink | Soporte | 172.16.32.0/26 | 172.16.32.1 |
| MoonLink | Seguridad | 172.16.32.64/26 | 172.16.32.65 |

| Enlace eBGP | Extremo A | Extremo B | Red / máscara |
|---|---|---|---|
| FibraNet–AndinaCom | FGT-CORE Gi1/1/1: 192.168.30.1 | AND-CORE-PRI Gi1/1/1: 192.168.30.2 | 192.168.30.0/30 |
| AndinaCom–MoonLink | AND-CORE-PRI Gi1/1/2: 192.168.30.5 | ML-CENTRAL Gi1/1/1: 192.168.30.6 | 192.168.30.4/30 |
| MoonLink–FibraNet | ML-CENTRAL Gi1/1/2: 192.168.30.9 | FGT-CORE Gi1/1/2: 192.168.30.10 | 192.168.30.8/30 |

Otros enlaces internos identificados: `FGT-CORE Po1 = 10.10.0.1/30`, `Po2 = 10.10.0.5/30`; `AND-CORE-PRI Po2 = 172.16.20.161`; `ML-CENTRAL Po1 = 172.16.32.129`, `Po2 = 172.16.32.133`. Para la tabla completa de direcciones de todos los dispositivos, incorporar `show ip interface brief` en las capturas/configuraciones anexas.

![Interfaces de interconexión](capturas/direccionamiento_bgp.png)

## 4. Configuraciones principales
### 4.1 BGP
Se sustituyeron vecinos y direcciones de `192.168.10.x` por `192.168.30.x`, conservando los sistemas autónomos.

```text
FGT-CORE:      router bgp 65001; neighbors 192.168.30.2 (AS 65002), 192.168.30.9 (AS 65003); anuncia 172.16.10.0/24
AND-CORE-PRI:  router bgp 65002; neighbors 192.168.30.1 (AS 65001), 192.168.30.6 (AS 65003); anuncia 172.16.20.0/24
ML-CENTRAL:    router bgp 65003; neighbors 192.168.30.5 (AS 65002), 192.168.30.10 (AS 65001); anuncia 172.16.32.0/24
```

**Evidencia aportada:** los seis vecinos reportaron mensajes recibidos/enviados y `State/PfxRcd=4`. `FGT-CORE` instaló rutas BGP a `172.16.20.0/24` y `172.16.32.0/24`; `ML-CENTRAL` instaló rutas a `172.16.10.0/24` y `172.16.20.0/24`.

![BGP FibraNet](capturas/bgp_fgt.png)

![BGP AndinaCom](capturas/bgp_and.png)

![BGP MoonLink](capturas/bgp_moon.png)

### 4.2 OSPF y EIGRP
Configuración confirmada en FGT-CORE: `router ospf 1`, `router-id 1.1.1.1`, `network 10.10.0.0 0.0.0.255 area 0`, `default-information originate`. La tabla de rutas mostró prefijos OSPF internos. El PDF exige OSPF en FibraNet y AndinaCom, y EIGRP en MoonLink. Las configuraciones completas de los otros routers y la vecindad deberán capturarse desde CLI.

![OSPF FibraNet](capturas/ospf_fgt.png)

![OSPF AndinaCom](capturas/ospf_and.png)

![EIGRP MoonLink](capturas/eigrp_moon.png)

### 4.3 LACP / EtherChannel
Se conservaron enlaces agrupados visualizados como pares de enlaces negros discontinuos. En `FGT-CORE`, los puertos Gi1/0/1–2 pertenecen al `channel-group 1 mode active` (LACP); Gi1/0/3 pertenece al grupo 2. Verificar los demás puertos y los dos enlaces requeridos por ISP con `show etherchannel summary` y `show running-config`.

![EtherChannel](capturas/etherchannel.png)

### 4.4 DHCP centralizado
`AND-DHCP-SRV` administra **ADMIN, ATENCION, VENTAS, FACTURACION, SOPORTE y SEGURIDAD**, con la siguiente asignación:

| Pool | Inicio | Máscara | Máximo | Gateway |
|---|---|---|---|---|
| ADMIN | 172.16.10.20 | 255.255.255.128 | 100 | 172.16.10.1 |
| ATENCION | 172.16.10.140 | 255.255.255.128 | 100 | 172.16.10.129 |
| VENTAS | 172.16.20.11 | 255.255.255.192 | 50 | 172.16.20.1 |
| FACTURACION | 172.16.20.75 | 255.255.255.192 | 50 | 172.16.20.65 |
| SOPORTE | 172.16.32.11 | 255.255.255.192 | 50 | 172.16.32.1 |
| SEGURIDAD | 172.16.32.75 | 255.255.255.192 | 50 | 172.16.32.65 |

**DNS entregado por DHCP:** `172.16.10.10`, después de la actualización. **Prueba confirmada:** `PC-A4` recibió `172.16.20.77 /26`, gateway `172.16.20.65` y DNS `172.16.10.10`. Debe repetirse una prueba representativa en cada departamento para confirmar alcance total.


### 4.5 DNS, HTTP y HTTPS
El servidor `FGT-WEB-DNS` utiliza IP `172.16.10.10` y registro **A** `www.proyecto2_20111530.com → 172.16.10.10`. La página `index.html` fue personalizada con nombre, carné, curso y proyecto. La consulta al dominio anterior mostró la causa de un fallo DNS inicial; al corregir el registro se confirmó por el usuario que el sitio ya funciona. Se observó HTTP y HTTPS encendidos, pero **no existe prueba adjunta de navegación HTTPS**, por lo que debe documentarse aparte si es requerido.


### 4.6 HSRP — redundancia de capa 3
La salida `show standby brief` confirmó:

| Grupo | VLAN | IP virtual | AND-DIST-PRI | AND-DIST-SEC |
|---|---|---|---|---|
| 10 | 10 Ventas | 172.16.20.1 | Active, prioridad 110, preempt | Standby, prioridad 100, preempt |
| 20 | 20 Facturación | 172.16.20.65 | Active, prioridad 110, preempt | Standby, prioridad 100, preempt |

**Prueba de conmutación reportada por el estudiante:** se apagó temporalmente `interface Vlan10` del equipo primario y el secundario asumió la función; luego se restauró `no shutdown`. Adjuntar las tres evidencias (antes, durante y después) y el ping al gateway virtual.


### 4.7 ACL extendidas — políticas de comunicación
**Reglas exigidas por el PDF** (no equivalen a evidencia de aplicación):

| Origen | Destino | ICMP | HTTP | HTTPS | Observación |
|---|---|---|---|---|---|
| Seguridad | Otros departamentos | Permitir | Permitir | Permitir | Seguridad inicia; retorno permitido |
| Otros departamentos | Seguridad | Denegar nuevas solicitudes | Denegar | Denegar | Excepción para respuestas necesarias |
| Soporte | Otros departamentos | Permitir | Permitir | Permitir | Bidireccional |
| Administración | Otros departamentos | Permitir | Permitir | Permitir | Bidireccional |
| Atención | Ventas | Permitir | Permitir | No especificado | Bidireccional |
| Atención | Facturación | Denegar | Denegar | Denegar | Ambos sentidos |
| Facturación | Ventas | Permitir | Permitir | No especificado | Bidireccional |
| Facturación | Atención | Denegar | Denegar | Denegar | Ambos sentidos |
| Ventas | Facturación y Atención | Permitir | Permitir | No especificado | Bidireccional |

**Pendiente de evidencia:** No se recibieron las salidas `show access-lists` ni `show running-config | include access-group`, por lo que no es posible especificar honestamente nombres, entradas, interfaces, dirección `in/out` o contadores de ACL existentes. La justificación final **debe** documentarse por interfaz después de ejecutar los comandos y rellenar la tabla:

| Dispositivo | ACL / reglas | Interfaz | Dirección | Motivo / prueba |
|---|---|---|---|---|
| FGT-CLIENTES | POR COMPLETAR | POR COMPLETAR | in/out | Restringir Atención ↔ Facturación |
| AND-DIST-PRI / SEC | POR COMPLETAR | POR COMPLETAR | in/out | Controlar Ventas / Facturación |
| ML-SEGURIDAD | POR COMPLETAR | POR COMPLETAR | in/out | Bloquear tráfico iniciado hacia Seguridad |
| Otros puntos de filtrado | POR COMPLETAR | POR COMPLETAR | in/out | Servicios y excepciones |

> Para tráfico **iniciado desde Seguridad**, una ACL extendida estática no es inherentemente stateful: hay que permitir respuestas de retorno (por ejemplo ICMP echo-reply y respuestas TCP establecidas, según soporte IOS/PT). Verificar ambos sentidos para no declarar cumplido un comportamiento que no se haya demostrado.


## 5. Pruebas de validación
| Prueba | Resultado documentado | Evidencia |
|---|---|---|
| BGP tres ISP | Verificado: vecinos y rutas BGP | 06–08 |
| Ping FibraNet → 192.168.30.2 | 5/5, 100% | 24 |
| Ping FibraNet → 192.168.30.9 | 5/5, 100% | 24 |
| Ping FibraNet → 172.16.20.1 | 4/5, 80% inicial | 24 |
| Ping FibraNet → 172.16.32.1 | 5/5, 100% | 24 |
| Ping PC-A4 → servidor 172.16.10.10 | 4/4, 100% | 25 |
| PC-A4 por DHCP | IP/gateway/DNS válidos | 14 |
| DNS y HTTP por dominio actualizado | Estudiante confirma que ya funciona | 15–16 |
| HSRP conmutación | Estudiante confirma que funciona | 18–20 |
| ACL entre todos los pares | **Pendiente de salidas/pruebas documentadas** | 21–23 |
| DHCP en todas las LAN | **Pendiente de muestras adicionales** | 26 |
| Wi-Fi operativo | **Pendiente de prueba de asociación/IP/ping** | 27 |
| HTTPS | **Pendiente de prueba de navegador** | 17 |


## 5.1 Estimación presupuestaria para presentación (referencial, no cotización)
Se ilustra un escenario de compra simplificado sin afirmar que representa los conteos exactos del `.pkt` ni precios actuales del mercado:

| Concepto supuesto | Cantidad | Unitario USD | Subtotal USD |
|---|---:|---:|---:|
| Switch multicapa / equivalente L3 | 15 | 1,200 | 18,000 |
| Switch acceso / equivalente L2 | 6 | 250 | 1,500 |
| Servidor | 2 | 900 | 1,800 |
| Router y Wi-Fi (partida agrupada) | 1 | 900 | 900 |
| Fibra y transceptores (partida) | 1 | 2,500 | 2,500 |
| Instalación y puesta en marcha (partida) | 1 | 2,500 | 2,500 |
| **Total hipotético** | | | **27,200** |

**Limitaciones:** cifras inventariadas solo como supuestos académicos para explicar estructura de costos; no son cotizaciones reales, no incluyen validación de proveedores, licencias recurrentes, impuestos, garantías ni costos anuales. En una propuesta de inversión formal deben verificarse dispositivos, cantidades, capacidades y precios.

## 6. Simulación por capas en Packet Tracer
En **Simulation**, filtrar paquetes de DHCP, DNS, HTTP/HTTPS, OSPF, EIGRP y BGP según disponibilidad; utilizar `Capture/Forward` y abrir la **PDU Information** para identificar encapsulación y campos. Para DHCP explicar DORA (Discover, Offer, Request, ACK); para DNS consulta/respuesta UDP 53; para HTTP TCP 80, para HTTPS TCP 443 (las capacidades de inspección TLS pueden variar), ICMP echo/echo-reply, OSPF tipo 89, EIGRP tipo 88 y BGP sobre TCP 179. Los protocolos que aparecen en una captura dependen del evento simulado; no afirmar que todos se observan si no es así.


## 7. Análisis de tráfico con Wireshark — excluido del alcance acordado
El enunciado exige VM y archivo `captura_wireshark_20111530.pcapng`, con handshake TCP, resolución DNS, HTTP/HTTPS e ICMP, además de análisis de tres protocolos capa por capa. **No se realizó** por decisión expresa del alcance; no se adjunta una captura fabricada ni se presenta como requisito cumplido. El rubro de análisis Wireshark representa 14/100 puntos en la rúbrica y figura también entre requisitos previos de calificación. Consultar con auxiliar/docente si es posible entregar sin ello.

## 8. Conclusiones
La adaptación conserva una arquitectura de tres ISP interconectados con eBGP; las rutas compartidas y pings a redes remotas muestran comunicación entre núcleos. DHCP y acceso web se probaron desde PC-A4; el registro DNS fue corregido y el sitio funciona con el dominio del carné. HSRP presenta gateways virtuales coherentes y se reportó una conmutación satisfactoria. Antes de declarar cumplimiento total quedan por aportar pruebas ACL completas, DHCP en cada LAN, Wi-Fi, HTTPS y capturas de simulación.
