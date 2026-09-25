## 01. Descripción del diseño

### Proceso y alcance

El Challenge original monitorea la disponibilidad y escasez de agua en un único punto. Esta actividad lo extiende a una **red distribuida**: el mismo dispositivo se replica como múltiples nodos de monitoreo hídrico (nivel/caudal y variables meteorológicas) desplegados en puntos críticos de suministro y almacenamiento de la región Sabana Centro. Cada nodo publica sus lecturas hacia un broker MQTT central, que alimenta una plataforma IoT y un tablero de observación — cubriendo la conectividad de extremo a extremo que el prototipo del Challenge (restringido a "no MQTT / tablero local") deliberadamente dejaba fuera.

### Tipo de red

El diseño combina tres alcances de cobertura:

*   **PAN / campo (WSN):** Los nodos sensores (`Nodo_1`, `Nodo_2`, `Nodo_3`) forman la red inalámbrica de sensores en el punto de monitoreo, cableados a un switch de campo `Switch0` con alimentación provista por un **Power Distribution Device (PDU)**.
*   **Gateway local (LAN → WAN):** El router `Gateway` (Cisco 2811, rol de SBC/gateway IoT) concentra el tráfico del punto de monitoreo y lo enruta hacia la nube por el enlace WAN `192.168.100.0/30`.
*   **Plataforma en la nube:** `Router1` entrega el tráfico a la LAN de servidores `192.168.20.0/24`, donde vive el broker/plataforma `MQTT` y el `PC1` como tablero de observación.
*   **Nota de diseño (producción):** Para un despliegue real en múltiples puntos de Sabana Centro, cada nodo de campo debería vincularse por **LPWAN (LoRaWAN/NB-IoT)** hacia el gateway — bajo consumo, largo alcance, poco volumen de datos por lectura. El laboratorio en Packet Tracer simplifica ese enlace a Ethernet cableado para poder validar el flujo MQTT extremo a extremo con los modelos disponibles.

### Protocolo MQTT

MQTT es el protocolo elegido para el intercambio de datos porque es liviano (encabezado mínimo), funciona bien sobre enlaces de bajo ancho de banda o intermitentes, y su modelo publicador/suscriptor desacopla a los nodos sensores de quien consume los datos — ideal para una WSN de muchos puntos dispersos.

| Rol MQTT | Dispositivo | Función |
| :--- | :--- | :--- |
| **Publicador** | `Nodo_1, Nodo_2, Nodo_3` | Publican lecturas de nivel/caudal y variables meteorológicas bajo tópicos por variable y punto de monitoreo (p. ej. `sabanacentro/puntoA/nivel`, `sabanacentro/puntoA/temperatura`). |
| **Broker** | `MQTT (Server-PT)` | Recibe publicaciones y las distribuye a los suscriptores; actúa también como plataforma IoT de registro (`IoT Registration: enabled`). |
| **Suscriptor** | `PC1` | Tablero de observación / usuario final que consulta el estado de los puntos críticos vía HTTP/dashboard sobre la plataforma. |

### Diagrama del ecosistema IoT
<img width="723" height="285" alt="imagen" src="https://github.com/user-attachments/assets/e2560f1c-27f3-4682-a5c6-063bdf647384" />

*El diagrama interactivo equivalente (con colores por rol) fue generado en NetPilot a partir de la topología decodificada de `iot.pkt` y se comparte junto a esta wiki.*

**Leyenda:**
* 🔘 Host / nodo sensor
* 🟢 Switch
* 🔵 Router
* 🟣 Servidor / broker

### Direccionamiento IP

| Dispositivo | Rol | Interfaz | IP | Gateway |
| :--- | :--- | :--- | :--- | :--- |
| `Nodo_1` | Sensor nivel/caudal | `Fa0` | `192.168.10.10/24` | `192.168.10.1` |
| `Nodo_2` | Sensor meteorológico | `Fa0` | `192.168.10.11/24` | `192.168.10.1` *(ver hallazgo §2.3)* |
| `Nodo_3` | Sensor nivel/caudal | `Fa0` | `192.168.10.12/24` | `192.168.10.1` |
| `Gateway` | Router local / SBC | `Fa0/1` (LAN campo) | `192.168.10.1/24` | — |
| `Gateway` | Router local / SBC | `Fa0/0` (WAN) | `192.168.100.1/30` | — |
| `Router1` | Router borde nube | `Fa0/0` (WAN) | `192.168.100.2/30` *(ver hallazgo §2.3)* | — |
| `Router1` | Router borde nube | `Fa0/1` (LAN servidores) | `192.168.20.1/24` | — |
| `MQTT` | Broker + plataforma IoT | `Fa0` | `192.168.20.10/24` | `192.168.20.1` |
| `PC1` | Dashboard / observador | `Fa0` | `192.168.20.20/24` | `192.168.20.1` |

---

## 02. Proceso de validación en Packet Tracer

### 2.1 · Topología implementada

El proyecto se construyó en Packet Tracer con los siguientes 10 dispositivos:

| Dispositivo | Modelo | Función en el ecosistema |
| :--- | :--- | :--- |
| `Nodo_1, Nodo_2, Nodo_3` | `MCU-PT (MCU)` | Nodos sensores de campo — publicadores MQTT |
| `Power Distribution Device0` | `PDU` | Alimentación de los nodos de campo |
| `Switch0` | `Switch-PT` | Switch de campo — agrega los 3 nodos hacia el gateway |
| `Gateway` | `2811` | Router/SBC local — frontera entre la WSN y la WAN |
| `Router1` | `2811` | Router de borde en el lado de la plataforma/nube |
| `Switch1` | `Switch-PT` | Switch de servidores — agrega MQTT y PC1 |
| `MQTT` | `Server-PT` | Broker MQTT + plataforma IoT (registro habilitado, pool DHCP `serverPool`) |
| `PC1` | `PC-PT` | Tablero / usuario final |

### 2.2 · Pruebas de conectividad realizadas

1. **Enlace de campo (Nodo → Switch0 → Gateway):** Ping desde cada nodo (`192.168.10.10/11/12`) hacia la interfaz local del Gateway (`192.168.10.1`) para confirmar la conmutación L2 dentro de `192.168.10.0/24`.
2. **Enlace WAN (Gateway ↔ Router1):** Verificación del enlace punto a punto `192.168.100.0/30` entre los dos routers 2811 — ping `192.168.100.1 ↔ 192.168.100.2`.
3. **Extremo a extremo (Nodo → MQTT / PC1):** Ping desde un nodo de campo hasta `192.168.20.10` (broker) y `192.168.20.20` (dashboard) para validar el ruteo entre las dos LANs a través de ambos routers.
4. **Servicio MQTT:** Comprobación de que `MQTT` responde como servidor (IoT Registration habilitado) y que `PC1` puede alcanzar su IP para simular la suscripción/consulta del tablero.

### 2.3 · Retos encontrados y cómo se resolvieron

> ⚠️ **Hallazgo 1 — Máscara inconsistente en el enlace WAN**
> 
> La configuración capturada muestra `Gateway Fa0/0 = 192.168.100.1/30` pero `Router1 Fa0/0 = 192.168.100.2/24`. Una máscara `/24` en ese extremo hace que Router1 crea tener toda la red `192.168.100.0/24` como local, lo que puede ocultar problemas de ruteo en vez de resolverlos. **Solución aplicada:** unificar ambos extremos a `/30` (solo 2 hosts útiles: .1 y .2), como quedó reflejado en el diagrama de esta wiki.

> ⚠️ **Hallazgo 2 — Gateway por defecto incorrecto en Nodo_2**
> 
> `Nodo_2` tiene `IP 192.168.10.11/24` pero su `Default GW` capturado es `192.168.100.1` (la IP del otro lado del router, no de su propia LAN). Esto rompe el alcance hacia la plataforma para ese nodo específico. **Solución aplicada:** corregir el gateway de Nodo_2 a `192.168.10.1`, igual que Nodo_1 y Nodo_3.

> ⚠️ **Hallazgo 3 — RIP configurado sin redes anunciadas**
> 
> Router1 tiene `router rip` en su configuración pero sin sentencias `network`; el alcance entre `192.168.10.0/24` y `192.168.20.0/24` depende por completo de las rutas estáticas ya presentes (`ip route 192.168.10.0 ... 192.168.100.1` en Router1 e `ip route 192.168.20.0 ... 192.168.100.2` en Gateway). Como diseño de laboratorio funciona, pero no es tolerante a cambios de direccionamiento. **Recomendación:** completar RIP con las sentencias `network` correspondientes (o retirar el proceso RIP vacío) para que el ruteo sea dinámico y no dependa de rutas fijas.

> ℹ️ **Nota de compatibilidad con Packet Tracer**
> 
> De los 10 dispositivos del `.pkt`, 5 son directamente re-exportables sin cambios (Router1, Gateway, MQTT, PC1, PDU). Los otros 5 — `Nodo_1`, `Nodo_2`, `Nodo_3` (MCU-PT genéricos) y `Switch0`/`Switch1` (Switch-PT genérico) — usan modelos base sin submodelo explícito; para un re-empaquetado 100% fiel se mapean a modelos concretos soportados (switches → 2960-24TT; nodos MCU → el smart-thing IoT más cercano al rol de sensor hídrico/meteorológico), preservando IP, enlaces y rol funcional. No fue necesario aplicar esa sustitución para esta wiki porque el archivo ya fue construido y validado directamente en Packet Tracer.

---

## 03. Referencias de apoyo

* OASIS MQTT Version 3.1.1 / 5.0 — Especificación oficial del protocolo ([mqtt.org](https://mqtt.org)).
* Cisco Networking Academy — Documentación de Cisco Packet Tracer y simulación de redes IoT (Server-PT, MCU-PT, IoT Registration).
* Cisco — Introduction to IoT, capítulos sobre WSN, PAN/WLAN/LPWAN y arquitecturas de conectividad IoT.
* LoRa Alliance — Especificación LoRaWAN, como referencia de la capa LPWAN recomendada para el despliegue real en campo.
* RFC 2453 — RIP Version 2, para el análisis del proceso de ruteo dinámico encontrado en la configuración.