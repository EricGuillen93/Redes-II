[README.md — Práctica de Administración de Redes en Linux.md](https://github.com/user-attachments/files/35754500/README.md.Practica.de.Administracion.de.Redes.en.Linux.md)
# 🖧 Práctica de Administración de Redes en Linux con VirtualBox

> Infraestructura completa de red virtualizada con enrutamiento, NAT, cortafuegos y servidor web, administrada de forma remota desde Windows.

---

## 📑 Tabla de Contenidos

1. Arquitectura y Topología de Red
2. Enrutamiento y Reglas de Cortafuegos (`iptables`)
3. Despliegue de Servidor Web (Apache2) en Debian
4. Administración Remota con MobaXterm
5. Flujo de Paquetes y Verificación

## 1. 🗺️ Arquitectura y Topología de Red

Dos máquinas virtuales en VirtualBox forman la infraestructura: Ubuntu Server actúa como router y firewall entre Internet y la red interna, mientras Debian aloja el servidor web y solo tiene visibilidad hacia la LAN.

### Diagrama de red

```text
                   ┌─────────────────────────────────────────────┐
                   │           ANFITRIÓN WINDOWS                 │
                   │                                             │
                   │  MobaXterm                  Navegador       │
                   │  :2222 → SSH Ubuntu         :8080 → Web     │
                   │  :2223 → SSH Debian                        │
                   └───────────────┬─────────────────────────────┘
                                   │  VirtualBox NAT Port Forwarding
                                   │  127.0.0.1:2222 → :22
                                   │  127.0.0.1:2223 → :2223
                                   │  127.0.0.1:8080 → :80
                                   │
          ┌────────────────────────▼────────────────────────────┐
          │       VM ROUTER / FIREWALL — Ubuntu Server          │
          │                                                      │
          │  enp0s3 (NAT VirtualBox)    enp0s8 (Red Interna)    │
          │  IP: 10.0.2.15/24           IP: 192.168.100.1/24    │
          │  ← Salida a Internet        ← Gateway de la LAN     │
          │                                                      │
          │  iptables: MASQUERADE · DNAT · FORWARD              │
          │  net.ipv4.ip_forward = 1                            │
          └────────────────────────┬────────────────────────────┘
                                   │  Red Interna «red_lan»
                                   │  192.168.100.0/24
                                   │
          ┌────────────────────────▼────────────────────────────┐
          │       VM CLIENTE / SERVIDOR WEB — Debian            │
          │                                                      │
          │  enp0s3 (Red Interna)                               │
          │  IP: 192.168.100.2/24                               │
          │  GW: 192.168.100.1   DNS: 8.8.8.8 / 1.1.1.1       │
          │                                                      │
          │  Apache2  →  /var/www/html/index.html               │
          └─────────────────────────────────────────────────────┘
```

### Tabla resumen de la infraestructura

| Rol | SO | Interfaz | Modo VirtualBox | IP | Propósito |
| --- | --- | --- | --- | --- | --- |
| Router / Firewall | Ubuntu Server | `enp0s3` | NAT | `10.0.2.15/24` (dinámica) | Salida a Internet y recepción de puertos reenviados |
| Router / Firewall | Ubuntu Server | `enp0s8` | Red Interna (`red_lan`) | `192.168.100.1/24` (estática) | Gateway de la LAN interna |
| Cliente / Web Server | Debian | `enp0s3` | Red Interna (`red_lan`) | `192.168.100.2/24` (estática) | Servidor Apache2, GW: `192.168.100.1` |

> &#91;!NOTE\] La IP `10.0.2.15` la asigna automáticamente el servidor DHCP interno de VirtualBox en el modo NAT. No es configurable por el usuario y está aislada del resto de la red del anfitrión.

## 2. 🔥 Enrutamiento y Reglas de Cortafuegos (`iptables`)

### 2.1 Activación de IP Forwarding en el kernel

Por defecto, Linux descarta los paquetes que no tienen como destino la propia máquina. Para que Ubuntu actúe como router, es imprescindible activar el reenvío de paquetes IP a nivel de kernel.

Se crea un archivo de configuración modular en `/etc/sysctl.d/` —en lugar de editar `/etc/sysctl.conf` directamente— para mantener el sistema ordenado:

```bash
sudo nano /etc/sysctl.d/99-ipforward.conf
```

```text
# Habilita el reenvío de paquetes IPv4 entre interfaces
net.ipv4.ip_forward = 1
```

Se aplica sin necesidad de reiniciar:

```bash
sudo sysctl --system
```

El flag `--system` recarga todos los archivos de `/etc/sysctl.d/` y `/etc/sysctl.conf`, mostrando los parámetros aplicados. Verificación:

```bash
sysctl net.ipv4.ip_forward
# Salida esperada: net.ipv4.ip_forward = 1
```

---

### 2.2 SNAT / Masquerading — Salida a Internet del cliente Debian

Estas tres reglas implementan NAT de origen completo: permiten que Debian (`192.168.100.2`) navegue por Internet a través de Ubuntu.

**Regla 1 — MASQUERADE en la cadena POSTROUTING:**

```bash
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
```

| Parámetro | Significado |
| --- | --- |
| `-t nat` | Selecciona la tabla `nat`, encargada de la traducción de direcciones |
| `-A POSTROUTING` | Añade la regla al final de la cadena `POSTROUTING` (se aplica justo antes de que el paquete salga por la interfaz) |
| `-o enp0s3` | La regla afecta a los paquetes que salen por `enp0s3` (interfaz con salida a Internet) |
| `-j MASQUERADE` | Sustituye la IP de origen por la IP actual de `enp0s3`. A diferencia de `SNAT`, es dinámica: ideal cuando la IP puede cambiar (como en NAT de VirtualBox) |

**Regla 2 — Permitir tráfico saliente de la LAN a Internet:**

```bash
sudo iptables -A FORWARD -i enp0s8 -o enp0s3 -j ACCEPT
```

| Parámetro | Significado |
| --- | --- |
| `-A FORWARD` | Cadena `FORWARD`: gestiona los paquetes que el sistema reenvía (no originados ni destinados a él) |
| `-i enp0s8` | Paquetes que entran por la interfaz LAN |
| `-o enp0s3` | Y salen hacia Internet por `enp0s3` |
| `-j ACCEPT` | Se aceptan y reenvían |

**Regla 3 — Permitir tráfico de retorno (respuestas de Internet hacia Debian):**

```bash
sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -m state --state RELATED,ESTABLISHED -j ACCEPT
```

| Parámetro | Significado |
| --- | --- |
| `-i enp0s3` / `-o enp0s8` | Paquetes que llegan desde Internet y deben reenviarse hacia la LAN |
| `-m state` | Carga el módulo de seguimiento de estado de conexiones |
| `--state RELATED,ESTABLISHED` | Solo permite paquetes de conexiones ya establecidas o relacionadas. Bloquea conexiones nuevas no solicitadas desde Internet |

> &#91;!TIP\] Esta tercera regla es el fundamento de un firewall stateful básico: solo el tráfico de retorno asociado a conexiones iniciadas desde la LAN puede entrar. El tráfico nuevo desde Internet queda bloqueado por defecto.

---

### 2.3 DNAT / Port Forwarding — Publicación del servidor web de Debian

**Regla 1 — Redirección del destino en PREROUTING:**

```bash
sudo iptables -t nat -A PREROUTING -i enp0s3 -p tcp --dport 80 -j DNAT --to-destination 192.168.100.2:80
```

| Parámetro | Significado |
| --- | --- |
| `-A PREROUTING` | Cadena `PREROUTING`: se aplica antes de que el kernel decida el enrutamiento del paquete |
| `-p tcp --dport 80` | Protocolo TCP, puerto de destino 80 (HTTP) |
| `-j DNAT` | Destination NAT: modifica la IP de destino del paquete |
| `--to-destination 192.168.100.2:80` | Redirige el paquete hacia la IP y puerto del servidor web interno |

**Regla 2 — Autorizar el reenvío del tráfico web redirigido:**

```bash
sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -p tcp --dport 80 -d 192.168.100.2 -j ACCEPT
```

---

### 2.4 Persistencia de reglas

```bash
# Instalación
sudo apt install iptables-persistent

# Guardar las reglas actuales en disco
sudo netfilter-persistent save
```

Esto escribe las reglas en `/etc/iptables/rules.v4` (IPv4) y `/etc/iptables/rules.v6` (IPv6). El servicio `netfilter-persistent` las recarga automáticamente en cada arranque.

```bash
sudo systemctl status netfilter-persistent
sudo netfilter-persistent reload
```

> &#91;!NOTE\] Si se añaden nuevas reglas después de guardar, hay que ejecutar `sudo netfilter-persistent save` de nuevo para que los cambios sobrevivan al siguiente reinicio.

## 3. 🌐 Despliegue de Servidor Web (Apache2) en Debian

### Instalación de Apache2

```bash
# En la VM Debian (192.168.100.2)
sudo apt update && sudo apt install apache2 -y

# Verificar que el servicio está activo y escuchando
sudo systemctl status apache2
sudo ss -tlnp | grep ':80'
```

### Panel web interactivo

Se desplegó un panel web personalizado en `/var/www/html/index.html` construido con **HTML5, CSS3 y JavaScript**, con las siguientes funcionalidades:

- **Prueba de latencia HTTP en tiempo real:** mide el tiempo de respuesta del propio servidor mediante peticiones `fetch()` y lo muestra dinámicamente en la interfaz.
- **Selector de tema oscuro / claro:** permite alternar la apariencia del panel con un botón, guardando la preferencia en `localStorage`.

```bash
# Desplegar o editar el panel en Debian
sudo nano /var/www/html/index.html
```

El panel es accesible desde dos rutas distintas, lo que permite verificar que tanto el enrutamiento interno como el DNAT externo funcionan correctamente:

| Acceso | URL | Ruta del paquete |
| --- | --- | --- |
| Desde la LAN interna (Ubuntu) | `http://192.168.100.2` | Ubuntu → `red_lan` → Debian |
| Desde el anfitrión Windows | `http://127.0.0.1:8080` | VirtualBox NAT → Ubuntu (`enp0s3:80`) → DNAT → Debian (`:80`) |

> &#91;!TIP\] Para verificar el acceso desde Ubuntu Server: `curl -I http://192.168.100.2` Si Apache está activo, la respuesta incluirá `HTTP/1.1 200 OK` y la cabecera `Server: Apache/2.x.x (Debian)`.

## 4. 🔐 Administración Remota con MobaXterm

En entornos con restricciones de red en Windows (sin permisos de administrador, sin acceso a instaladores), se utilizó **MobaXterm** en su versión portable junto con el **Port Forwarding de VirtualBox** para establecer túneles SSH sin privilegios especiales.

### 4.1 Acceso SSH a Ubuntu Server

Se crea una regla de reenvío de puertos en la configuración NAT de la VM Ubuntu en VirtualBox:

```text
Protocolo: TCP
IP anfitrión: 127.0.0.1    Puerto anfitrión: 2222
IP invitado:  (vacío)      Puerto invitado:  22
```

Conexión desde MobaXterm:

```text
Host: 127.0.0.1
Port: 2222
Usuario: <tu_usuario_ubuntu>
```

Flujo: `Anfitrión:2222` → VirtualBox NAT → `Ubuntu:22`

---

### 4.2 Acceso SSH a Debian (doble salto)

Debian no tiene interfaz NAT directa con el anfitrión; solo está en la red interna. La solución encadena dos reenvíos: VirtualBox NAT hacia Ubuntu, y luego una regla DNAT en Ubuntu hacia Debian.

**Paso 1 — Regla de Port Forwarding en VirtualBox (VM Ubuntu):**

```text
Protocolo: TCP
IP anfitrión: 127.0.0.1    Puerto anfitrión: 2223
IP invitado:  (vacío)      Puerto invitado:  2223
```

**Paso 2 — Regla DNAT en iptables de Ubuntu:**

```bash
sudo iptables -t nat -A PREROUTING -i enp0s3 -p tcp --dport 2223 -j DNAT --to-destination 192.168.100.2:22
sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -p tcp --dport 22 -d 192.168.100.2 -j ACCEPT
sudo netfilter-persistent save
```

Conexión desde MobaXterm:

```text
Host: 127.0.0.1
Port: 2223
Usuario: <tu_usuario_debian>
```

Flujo: `Anfitrión:2223` → VirtualBox NAT → `Ubuntu:2223` → iptables DNAT → `Debian:22`

---

### 4.3 Acceso al panel web desde el navegador de Windows

**Regla de Port Forwarding en VirtualBox (VM Ubuntu):**

```text
Protocolo: TCP
IP anfitrión: 127.0.0.1    Puerto anfitrión: 8080
IP invitado:  (vacío)      Puerto invitado:  80
```

Con la regla DNAT del apartado 2.3 ya activa, se accede desde el navegador del anfitrión en:

```text
http://127.0.0.1:8080
```

Flujo: `Anfitrión:8080` → VirtualBox NAT → `Ubuntu enp0s3:80` → iptables DNAT → `Debian:80`

### Resumen de puertos y reenvíos

| Puerto anfitrión | Protocolo | Destino final | Propósito |
| --- | --- | --- | --- |
| `2222` | TCP | Ubuntu `:22` | SSH a Ubuntu Server |
| `2223` | TCP | Debian `:22` (vía DNAT) | SSH a Debian Cliente |
| `8080` | TCP | Debian `:80` (vía DNAT) | Panel web Apache2 |

> &#91;!NOTE\] Todos los reenvíos escuchan en `127.0.0.1` (loopback del anfitrión), por lo que solo son accesibles desde el mismo equipo Windows. Esto añade una capa de seguridad ya que los servicios no quedan expuestos en la red local del anfitrión.

## 5. 📦 Flujo de Paquetes y Verificación

### Escenario 1 — Debian hace `ping google.com` (SNAT / Masquerading)

```text
[1] Debian genera un paquete ICMP
    SRC: 192.168.100.2  →  DST: 8.8.8.8
    Interfaz de salida: enp0s3 (hacia gateway 192.168.100.1)

[2] El paquete llega a Ubuntu por enp0s8
    Kernel: IP Forwarding activo → pasa a la cadena FORWARD
    Regla: -i enp0s8 -o enp0s3 -j ACCEPT  ✓ Se reenvía

[3] Antes de salir por enp0s3, pasa por POSTROUTING
    Regla: -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
    SRC reescrito: 192.168.100.2  →  10.0.2.15
    El paquete sale hacia Internet con la IP de Ubuntu

[4] Google responde al paquete
    DST: 10.0.2.15 (IP de Ubuntu / VirtualBox NAT)

[5] VirtualBox NAT recibe la respuesta y la entrega a Ubuntu
    iptables connection tracking reconoce la conexión
    Regla: -i enp0s3 -o enp0s8 --state ESTABLISHED -j ACCEPT
    DST restaurado: 10.0.2.15  →  192.168.100.2

[6] Ubuntu reenvía la respuesta a Debian por enp0s8
    Debian recibe la respuesta de ping ✓
```

---

### Escenario 2 — Usuario abre `http://127.0.0.1:8080` en Windows (NAT + DNAT encadenados)

```text
[1] Navegador en Windows genera una petición HTTP
    SRC: 127.0.0.1:XXXX  →  DST: 127.0.0.1:8080

[2] VirtualBox NAT intercepta el paquete
    Regla: Puerto anfitrión 8080 → Puerto invitado 80 (VM Ubuntu)
    DST reescrito: 127.0.0.1:8080  →  10.0.2.15:80

[3] El paquete llega a Ubuntu por enp0s3, destino puerto 80
    Pasa por la cadena PREROUTING de iptables
    Regla DNAT: -i enp0s3 -p tcp --dport 80 → --to-destination 192.168.100.2:80
    DST reescrito: 10.0.2.15:80  →  192.168.100.2:80

[4] Kernel enruta el paquete (IP Forwarding activo)
    Cadena FORWARD:
    Regla: -i enp0s3 -o enp0s8 -p tcp --dport 80 -d 192.168.100.2 -j ACCEPT  ✓

[5] Ubuntu reenvía el paquete a Debian por enp0s8
    Debian recibe la petición HTTP en Apache2 puerto 80
    Apache genera la respuesta (200 OK + HTML del panel)

[6] La respuesta viaja de vuelta:
    Debian → Ubuntu (enp0s8) → iptables POSTROUTING (MASQUERADE) →
    VirtualBox NAT → Navegador de Windows

[7] El navegador renderiza el panel web ✓
```

---

### 🔍 Comandos de verificación

**Verificar interfaces y direcciones IP:**

```bash
ip a
# Muestra todas las interfaces con sus IPs, máscaras y estado (UP/DOWN)
```

**Verificar tabla de enrutamiento:**

```bash
ip route
# En Ubuntu debe aparecer:
# default via 10.0.2.2  (gateway de VirtualBox)
# 192.168.100.0/24 dev enp0s8
```

**Verificar reglas NAT en iptables:**

```bash
sudo iptables -t nat -L -n -v
# -t nat  → tabla NAT
# -L      → listar todas las cadenas
# -n      → IPs y puertos en formato numérico (sin resolver DNS)
# -v      → verbose: muestra contadores de paquetes y bytes
```

**Verificar reglas de la cadena FORWARD:**

```bash
sudo iptables -L FORWARD -n -v
```

**Comprobar acceso HTTP desde Ubuntu hacia Debian:**

```bash
curl -I http://192.168.100.2
# -I → solo descarga las cabeceras HTTP
# Respuesta esperada: HTTP/1.1 200 OK
```

**Comprobar conectividad y resolución DNS desde Debian:**

```bash
ping -c 4 google.com
# -c 4 → envía solo 4 paquetes ICMP
# Si responde correctamente: IP Forwarding + MASQUERADE funcionan
```

**Ver reglas guardadas por iptables-persistent:**

```bash
cat /etc/iptables/rules.v4
```

---

## 🛠️ Tecnologías y herramientas utilizadas

| Herramienta | Versión / Tipo | Función |
| --- | --- | --- |
| VirtualBox | ≥ 7.x | Hipervisor tipo 2, gestión de VMs y NAT |
| Ubuntu Server | 22.04 LTS | Router / Firewall con iptables y Netplan |
| Debian | 12 (Bookworm) | Cliente y servidor web con NetworkManager |
| Apache2 | 2.4.x | Servidor HTTP en Debian |
| iptables | Kernel nativo | Cortafuegos, SNAT, DNAT, FORWARD |
| iptables-persistent | apt | Persistencia de reglas entre reinicios |
| MobaXterm | Portable | Cliente SSH sin instalación en Windows |
| Netplan | YAML | Configuración de red estática en Ubuntu |
| nmcli | CLI | Configuración de red estática en Debian |

---

*Práctica realizada como laboratorio de administración de sistemas y redes en entorno virtualizado.*
