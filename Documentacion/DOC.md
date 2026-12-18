# Proyecto intermodular — Grupo Sevilla



<div align="center">
  <img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/logo-redes-comunicaciones-sevilla.png" alt="Redes y comunicaciones Sevilla" width="470" />
</div>

<div align="center">

**Grupo Sevilla SL**

</div>

**Curso:** 2026–2027  
**Ciclo:** 2.º ASIX  
**Fecha del documento:** 18 de diciembre de 2026  
**Repositorio:** [Grupo-Sevilla](https://github.com/AliChan-ai/Grupo-Sevilla)

---

## Índice

1. [Fase 1 · Práctica 1: Organización del grupo de trabajo](#fase-1--práctica-1-organización-del-grupo-de-trabajo)
   1. [Roles del grupo](#1-roles-del-grupo)
   2. [Herramientas y técnicas](#2-herramientas-y-técnicas)
   3. [Repositorio de documentación](#3-repositorio-de-documentación)
   4. [Bitácora](#4-bitácora)
2. [Fase 1 · Práctica 2: Instalación y configuración de Proxmox y VLANs](#fase-1--práctica-2-instalación-y-configuración-de-proxmox-y-vlans)
   1. [Instalar y poner en funcionamiento Proxmox](#1-instalar-y-poner-en-funcionamiento-proxmox)
   2. [Direcciones IP y redes VLAN](#2-direcciones-ip-y-redes-vlan)
   3. [Conexión al Cisco 3560 mediante consola](#3-conexión-al-cisco-3560-mediante-consola)
   4. [Configuración de VLANs en el Cisco 3560](#4-configuración-de-vlans-en-el-cisco-3560)
   5. [Interfaces VLAN (SVI)](#5-interfaces-vlan-svi)
   6. [Configuración de los puertos del switch](#6-configuración-de-los-puertos-del-switch)
3. [Práctica 3: Despliegue de los equipos del laboratorio](#práctica-3-despliegue-de-los-equipos-del-laboratorio)
   1. [Esquema de conexión en la VLAN 310](#1-esquema-de-conexión-en-la-vlan-310)
   2. [Requisitos de los equipos](#2-requisitos-de-los-equipos)
   3. [Tarea 1: Diseño del particionado](#3-tarea-1-diseño-del-particionado)
   4. [Tarea 2: Instalación del servidor](#4-tarea-2-instalación-del-servidor)
   5. [Tarea 3: Verificación después de la instalación](#5-tarea-3-verificación-después-de-la-instalación)
   6. [Instalación de los clientes Linux Mint](#6-instalación-de-los-clientes-linux-mint)
4. [Práctica 4: Despliegue de servicios con Windows Server](#práctica-4-despliegue-de-servicios-con-windows-server)
   1. [Tarea 1: Planificación de la infraestructura](#1-tarea-1-planificación-de-la-infraestructura)
   2. [Tarea 2: Instalación de Windows Server 2025](#2-tarea-2-instalación-de-windows-server-2025)
   3. [Tarea 3: Configuración del almacenamiento](#3-tarea-3-configuración-del-almacenamiento)
   4. [Tarea 4: Configuración TCP/IP del servidor](#4-tarea-4-configuración-tcpip-del-servidor)
   5. [Tarea 5: Servicio DHCP en Windows Server](#5-tarea-5-servicio-dhcp-en-windows-server)
   6. [Tarea 6: DHCP no autorizado y DHCP Snooping](#6-tarea-6-dhcp-no-autorizado-y-dhcp-snooping)
5. [Práctica 5: Conectividad a Internet de la infraestructura](#práctica-5-conectividad-a-internet-de-la-infraestructura)
   1. [Tarea 1: Análisis de la red actual](#1-tarea-1-análisis-de-la-red-actual)
   2. [Tarea 2: Enrutamiento hacia Internet](#2-tarea-2-enrutamiento-hacia-internet)
   3. [Tarea 3: Configuración del servidor DHCP](#3-tarea-3-configuración-del-servidor-dhcp)
   4. [Tarea 4: Verificación de la conectividad](#4-tarea-4-verificación-de-la-conectividad)
6. [Fase 2 · Práctica 6: Despliegue del servicio DNS y réplica de zonas](#fase-2--práctica-6-despliegue-del-servicio-dns-y-réplica-de-zonas)
   1. [Esquema DNS y direccionamiento](#1-esquema-dns-y-direccionamiento)
   2. [Tarea 1: Instalación del primario y delegación de la zona](#2-tarea-1-instalación-del-primario-y-delegación-de-la-zona)
   3. [Tarea 2: Publicación de los registros de la sede](#3-tarea-2-publicación-de-los-registros-de-la-sede)
   4. [Tarea 3: Transferencia al secundario común y verificación](#4-tarea-3-transferencia-al-secundario-común-y-verificación)
   5. [Incidencias de la práctica 6](#5-incidencias-de-la-práctica-6)
7. [Incidencias y soluciones](#incidencias-y-soluciones)
8. [Tareas pendientes](#tareas-pendientes)

---

# Fase 1 · Práctica 1: Organización del grupo de trabajo

Antes de empezar el proyecto, organizamos el grupo de trabajo: repartimos los roles, elegimos las herramientas, creamos el repositorio de documentación con su bitácora y publicamos el enlace de acceso.

## 1. Roles del grupo

El grupo tiene seis integrantes repartidos en tres roles. Cada rol lo ocupan **dos personas**: así, como pide el enunciado, siempre hay un suplente si el titular no está en clase, y además nos apoyamos entre nosotros. El reparto lo acordamos entre todos en la primera sesión.

| Rol | Integrantes | Funciones |
|---|---|---|
| **Jefe de proyecto** | Yeray Mico · Sharaf El Mahfoudi | Coordinar el grupo y la sede, coordinar las exposiciones y justificar las decisiones del grupo |
| **Secretario** | Hamza Souiad · Ali Slatna | Redactar las actas, coordinar la documentación de cada integrante, mantener la bitácora semanal y hacer las entregas |
| **Responsable técnico** | Jhoel Fuentes · Raul Llorca | Gestionar las herramientas de trabajo y llevar el inventario del hardware y el software cedido por el centro |

## 2. Herramientas y técnicas

| Necesidad | Herramienta |
|---|---|
| Repositorio de documentación | GitHub |
| Documentación y bitácora | Markdown |
| Gestión del proyecto y reparto de tareas | [Trello](https://trello.com/b/ZamItCqc/grupo-sevilla) |
| Diagramas | *Pendiente de completar* |
| Comunicación del grupo | *Pendiente de completar* |

## 3. Repositorio de documentación

Enlace de acceso: **https://github.com/AliChan-ai/Grupo-Sevilla**

| Elemento | Ubicación |
|---|---|
| Documento del proyecto | `Documentacion/` |
| Recursos a entregar (imágenes, configuraciones, scripts) | `Recursos/` |
| Panel de gestión del proyecto | [Tablero de Trello](https://trello.com/b/ZamItCqc/grupo-sevilla) |
| Bitácora | `Bitacora/` |

En cada entrega, el secretario hace un commit con el nombre de la práctica (por ejemplo, `Fase 1 Práctica 2`) y sube a Aules el enlace a ese commit.

## 4. Bitácora

Llevamos dos registros en Markdown, en **orden cronológico inverso** (primero la entrada más reciente):

- **Registro diario** (`Bitacora/Diario/`): un fichero por integrante. Cada uno añade una entrada al terminar cada sesión, con el objetivo del día, lo que ha hecho, lo que ha conseguido y lo que no ha conseguido y por qué.
- **Registro semanal** (`Bitacora/Semanal.md`): el secretario resume al final de cada semana el objetivo del grupo, lo conseguido y lo que no se ha conseguido y por qué.

---

# Fase 1 · Práctica 2: Instalación y configuración de Proxmox y VLANs

Tenemos que preparar el servidor de la sede para poder virtualizar varios servidores y clientes. Para ello, utilizaremos Proxmox.

## 1. Instalar y poner en funcionamiento Proxmox

Primero, vamos a instalar Proxmox VE en nuestro servidor para poder crear y gestionar máquinas virtuales.

### Pasos para arrancar desde un USB

1. Conectamos el USB que contiene el instalador de Proxmox al servidor.
2. Encendemos o reiniciamos el servidor y entramos en la BIOS/UEFI pulsando la tecla correspondiente (normalmente F2, F12, DEL o ESC).
3. Entramos en el menú **Boot** y seleccionamos el USB como dispositivo de arranque. Elegimos la entrada que empieza por **UEFI:** para que la instalación se haga en modo UEFI.
4. Guardamos los cambios y reiniciamos el servidor si es necesario.
5. Cuando arranque desde el USB, aparecerá el menú de instalación de Proxmox.
6. Seleccionamos **Install Proxmox VE** para comenzar con la instalación.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-01-menu-arranque-uefi-usb.jpg" alt="Menú de arranque con la entrada UEFI del USB" width="480" /></p>

Una vez iniciado el instalador de Proxmox, aparecerá el acuerdo de licencia (EULA). Lo leeremos y aceptaremos para poder continuar con la instalación.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-02-proxmox-instalador-eula.jpg" alt="Instalador de Proxmox: acuerdo de licencia" width="520" /></p>

A continuación, el instalador nos pedirá configurar la cuenta de administrador. Tendremos que introducir un correo electrónico y crear una contraseña segura que utilizaremos para acceder a Proxmox. Es importante guardar estos datos para poder iniciar sesión más adelante.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-03-proxmox-instalador-password-email.jpg" alt="Configuración de la cuenta de administrador de Proxmox" width="500" /></p>

Después, configuraremos la dirección IP del servidor para que tenga conectividad con los otros ordenadores de la red. También indicaremos la máscara de red, la puerta de enlace y el servidor DNS para asegurarnos de que la conexión funcione correctamente.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-04-proxmox-instalador-red.jpg" alt="Configuración de red durante la instalación de Proxmox" width="520" /></p>

Por último, revisaremos el resumen de la configuración para comprobar que todos los datos sean correctos. Si todo está bien, pulsaremos **Install** para comenzar la instalación de Proxmox. Esperaremos a que termine y, una vez finalizada, reiniciaremos el servidor para empezar a utilizarlo.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-05-proxmox-instalador-resumen.jpg" alt="Resumen de la instalación de Proxmox" width="520" /></p>

> **Nota:** en el resumen del instalador aparecen como IP `10.3.10.0/24` y como puerta de enlace `10.3.10.0`, que es la dirección de red y no una dirección válida para un equipo. Después lo corregimos en `/etc/network/interfaces`: el puente `vmbr0` quedó con la IP `10.3.10.2/24` y la puerta de enlace `10.3.10.1` (ver Práctica 4, Tarea 4).

## 2. Direcciones IP y redes VLAN

Según el diagrama, nuestra sede utiliza la red `10.3.0.0/16` y tiene las siguientes VLAN:

| VLAN | Departamento | Red | Puerta de enlace (switch) |
|---:|---|---|---|
| 310 | Servidores | `10.3.10.0/24` | `10.3.10.1` |
| 320 | RRHH | `10.3.20.0/24` | `10.3.20.1` |
| 330 | Dirección | `10.3.30.0/24` | `10.3.30.1` |
| 399 | Gestión | `10.3.99.0/24` | `10.3.99.1` |

## 3. Conexión al Cisco 3560 mediante consola

Primero, tendremos que instalar PuTTY en nuestro ordenador cliente. Este programa nos permitirá conectarnos al switch Cisco 3560 mediante una conexión por consola y ejecutar los comandos necesarios para configurarlo.

```bash
sudo apt install putty
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-06-instalacion-putty-apt.jpg" alt="Instalación de PuTTY con apt" width="520" /></p>

Una vez instalado PuTTY, conectaremos el cable de consola entre el ordenador y el switch. Después, abriremos el programa, seleccionaremos el tipo de conexión **Serial** e indicaremos el puerto correspondiente. En el primer intento usamos el puerto serie integrado `/dev/ttyS0`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-07-putty-serial-ttys0.jpg" alt="Configuración de la conexión Serial en PuTTY con /dev/ttyS0" width="500" /></p>

Antes de conectar el switch Cisco 3560 al ordenador, identificaremos dónde se encuentra el puerto serial o de consola. El cable de consola se conecta mediante un adaptador **USB–serie**, así que buscamos en los mensajes del sistema qué nombre le ha dado:

```bash
sudo dmesg | grep tty
```

La salida muestra que el adaptador **FTDI USB Serial Device** se ha conectado como **`ttyUSB0`**, así que ese es el puerto que tenemos que usar en PuTTY, y no `ttyS0`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-08-dmesg-adaptador-usb-serie-ttyusb0.jpg" alt="Comprobación del puerto serie con dmesg: el adaptador aparece como ttyUSB0" width="520" /></p>

## 4. Configuración de VLANs en el Cisco 3560

Primero, entraremos en el modo de configuración del switch utilizando el comando:

```text
conf t
```

Luego, crearemos las VLAN necesarias y asignaremos un nombre a cada una para identificar los diferentes departamentos de la sede de Sevilla.

```text
vlan 310
 name SERVIDOR-Sevilla
exit
vlan 320
 name RRHH-Sevilla
exit
vlan 330
 name DIRECCION-Sevilla
exit
vlan 399
 name GESTION-Sevilla
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-10-switch-creacion-vlans.jpg" alt="Comandos para crear y nombrar las VLAN" width="520" /></p>

A continuación, veremos las VLAN y las interfaces del switch Cisco 3560 con `show vlan brief`. Esta información nos permitirá identificar los puertos que utilizaremos para conectar el servidor Proxmox y los futuros equipos, y así poder asignar cada puerto a la VLAN correspondiente. Las cuatro VLAN aparecen en estado **active**; como el switch es compartido en el laboratorio, también salen las VLAN de otros grupos.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-11-switch-show-vlan-brief.jpg" alt="Listado de VLANs y estado de los puertos" width="520" /></p>

En esta imagen podemos ver la configuración de PuTTY que utilizamos para conectarnos al switch Cisco 3560 mediante el puerto serial. Seleccionamos el tipo de conexión **Serial**, indicamos el puerto `/dev/ttyUSB0` y establecemos una velocidad de **9600 baudios**. Guardamos la configuración como la sesión **SEVILLA** para no tener que escribirla cada vez.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-09-putty-serial-ttyusb0-sesion-sevilla.jpg" alt="Parámetros de conexión de PuTTY" width="500" /></p>

Una vez configurados estos parámetros, pulsamos **Open** para acceder a la consola del switch. Desde allí, continuamos con la configuración de las VLAN que habíamos creado anteriormente y añadimos las que todavía faltaban.

Una vez conectados al switch Cisco 3560 mediante PuTTY, configuramos las VLAN necesarias para la sede de Sevilla. Para ello, entramos en el modo de configuración global con el comando `conf t` y creamos cada VLAN con su número, nombre y red IP correspondiente:

- **VLAN 310 — Servidores:** `10.3.10.0/24`
- **VLAN 320 — RRHH:** `10.3.20.0/24`
- **VLAN 330 — Dirección:** `10.3.30.0/24`
- **VLAN 399 — Gestión:** `10.3.99.0/24`

> **Nota:** las redes indicadas documentan el esquema IP de cada VLAN. La creación de una VLAN en el switch no configura por sí sola una dirección IP ni el enrutamiento de esa red. Por eso, en el siguiente apartado configuramos una interfaz VLAN para cada una.

## 5. Interfaces VLAN (SVI)

Para que el switch tenga una dirección IP en cada red y actúe como puerta de enlace de cada departamento, creamos una **interfaz VLAN (SVI)** por VLAN, le asignamos su IP y la activamos con `no shutdown`:

```text
interface vlan 310
 ip address 10.3.10.1 255.255.255.0
 no shutdown
exit
interface vlan 320
 ip address 10.3.20.1 255.255.255.0
 no shutdown
exit
interface vlan 330
 ip address 10.3.30.1 255.255.255.0
 no shutdown
exit
interface vlan 399
 ip address 10.3.99.1 255.255.255.0
 no shutdown
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-12-switch-svi-direcciones-ip.jpg" alt="Configuración de las interfaces VLAN con su dirección IP" width="560" /></p>

> **Nota:** en una primera sesión pusimos `10.3.99.2` en la VLAN 399. Después la cambiamos a `10.3.99.1` para que todas las VLAN sigan el mismo criterio (la `.1` es la puerta de enlace).

## 6. Configuración de los puertos del switch

**Puerto Gi0/22 (servidor Proxmox) en modo trunk.** El puerto del servidor Proxmox lo configuramos como **trunk 802.1Q**, con la VLAN 310 como nativa y las cuatro VLAN permitidas. Así Proxmox sigue estando en la VLAN 310, y además las máquinas virtuales pueden conectarse a cualquiera de las otras VLAN.

```text
interface gi0/22
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 310
 switchport trunk allowed vlan 310,320,330,399
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-13-switch-gi0-22-modo-trunk.jpg" alt="Puerto Gi0/22 configurado como trunk" width="560" /></p>
<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-14-switch-gi0-22-vlan-nativa-permitidas.jpg" alt="Puerto Gi0/22 con la VLAN nativa 310 y las VLAN permitidas" width="560" /></p>

**Puertos Gi0/23 (VLAN 310) y Gi0/25 (VLAN 320) en modo access.** El ordenador cliente se conecta a Gi0/23, en la VLAN 310. Gi0/25 queda en la VLAN 320 (RRHH). En los dos activamos **PortFast** para que el puerto pase a funcionar en cuanto se conecta el equipo, sin esperar a Spanning Tree.

```text
interface gi0/23
 switchport mode access
 switchport access vlan 310
 spanning-tree portfast
exit
interface gi0/25
 switchport mode access
 switchport access vlan 320
 spanning-tree portfast
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-15-switch-gi0-23-access-vlan-310.jpg" alt="Puerto Gi0/23 en modo access en la VLAN 310" width="560" /></p>
<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p2-16-switch-gi0-25-access-vlan-320.jpg" alt="Puerto Gi0/25 en modo access en la VLAN 320" width="560" /></p>

---

# Práctica 3: Despliegue de los equipos del laboratorio

Esta fase corresponde a la **Práctica 3: Despliegue de equipos del laboratorio**. Con Proxmox instalado y las VLAN configuradas en el switch, desplegamos los equipos del laboratorio del grupo:

1. Un **servidor virtualizado** con Ubuntu Server LTS, instalado en modo UEFI y con el sistema, el arranque, los datos de los usuarios y la swap en discos separados.
2. Un **cliente Linux virtualizado** con Linux Mint.
3. Un **cliente Linux físico** con Linux Mint, instalado en el equipo asignado al grupo.

### ¿Por qué separamos el sistema en varios discos?

Siguiendo las recomendaciones de LPIC-1 (objetivo 102.1), instalar Linux en un único disco o en una única partición raíz (`/`) es una mala práctica en un servidor de producción. Separar el árbol de directorios en discos y particiones independientes aporta:

- **Aislamiento de fallos:** si `/home` o `/var` se llenan, la raíz (`/`) sigue funcionando y el sistema no se bloquea por falta de espacio.
- **Rendimiento y tolerancia a fallos:** cada directorio puede estar en un disco de tecnología distinta o en RAID (por ejemplo, el sistema en SSD y los datos de usuarios en discos de mayor capacidad).
- **Seguridad:** cada partición se puede montar en `/etc/fstab` con opciones restrictivas como `noexec`, `nosuid` o `nodev`.
- **Actualizaciones independientes:** se puede reinstalar o migrar el sistema en `/` sin tocar los datos de los usuarios en `/home`.

## 1. Esquema de conexión en la VLAN 310

Antes de entrar en Proxmox, planificamos en la pizarra cómo se conectan los equipos dentro de la VLAN 310 (Servidores, red `10.3.10.0/24`):

| Equipo | Puerto del 3560 | Modo | Dirección IP |
|---|---|---|---|
| Switch Cisco 3560 (interfaz de la VLAN 310) | — | — | `10.3.10.1` |
| Servidor Proxmox | `0/22` | Trunk 802.1Q, VLAN nativa 310 | `10.3.10.2/24` |
| Ordenador cliente (host PC) | `0/23` | Access, VLAN 310 | `10.3.10.3/24` |

En la pizarra planificamos los dos puertos en modo **access** dentro de la VLAN 310. Al final, el puerto de Proxmox (`0/22`) lo configuramos como **trunk** con VLAN nativa 310 (ver Práctica 2, apartado 6): el servidor Proxmox y el ordenador cliente siguen en la misma red y pueden comunicarse. Dentro de Proxmox se alojarán las máquinas virtuales de los servidores (S1, S2…).

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-01-esquema-vlan310-pizarra.jpg" alt="Esquema en la pizarra de la VLAN 310 con el switch 3560, Proxmox y el PC cliente" width="560" /></p>

## 2. Requisitos de los equipos

| Equipo | Sistema operativo | Firmware | Almacenamiento |
|---|---|---|---|
| Servidor (virtual, en Proxmox) | Ubuntu Server LTS (24.04.1) | UEFI obligatorio | 4 discos independientes |
| Cliente virtual (en Proxmox) | Linux Mint | UEFI o BIOS | 1 disco, particionado estándar |
| Cliente físico (equipo del grupo) | Linux Mint | UEFI o BIOS | 1 disco, particionado estándar |

## 3. Tarea 1: Diseño del particionado

Antes de iniciar el instalador, diseñamos el particionado del servidor. En Proxmox los discos de la máquina se conectan al controlador VirtIO SCSI, así que dentro de Ubuntu aparecen como `/dev/sda`, `/dev/sdb`, `/dev/sdc` y `/dev/sdd`.

| Disco | Disco en Proxmox | Dispositivo en Ubuntu | Tamaño del disco | Partición | Tamaño | Sistema de ficheros | Punto de montaje | Uso |
|---|---|---|---|---|---|---|---|---|
| Disco 1 | `scsi0` | `/dev/sda` | 1,5 GB | `/dev/sda1` | 538 MB | vfat (FAT32) | `/boot/efi` | Partición de sistema EFI, al principio del disco |
| Disco 1 | `scsi0` | `/dev/sda` | 1,5 GB | `/dev/sda2` | Resto (986 MB) | ext4 | `/boot` | Núcleo Linux e initramfs |
| Disco 2 | `scsi1` | `/dev/sdb` | 10 GB | `/dev/sdb1` | 10 GB (todo el disco) | swap | — | Memoria de intercambio |
| Disco 3 | `scsi2` | `/dev/sdc` | 20 GB | `/dev/sdc1` | 20 GB (todo el disco) | ext4 | `/` | Sistema base |
| Disco 4 | `scsi3` | `/dev/sdd` | 30 GB | `/dev/sdd1` | 30 GB (todo el disco) | ext4 | `/home` | Datos de los usuarios |

> Los nombres `/dev/sdX` siguen el orden de los discos en Proxmox; se confirman con `lsblk` en la Tarea 3.

**Justificación del diseño:**

- **`/boot/efi` en vfat:** el firmware UEFI solo sabe leer particiones FAT, por eso la partición EFI tiene que ser FAT32 y estar al principio del disco 1.
- **`/boot` en ext4:** solo guarda el núcleo y el initramfs, que son ficheros estáticos. Tenerlo aparte asegura que el sistema pueda arrancar aunque haya problemas en `/`.
- **`/` y `/home` en ext4:** ext4 es el sistema de ficheros por defecto de Ubuntu, es estable y tiene journaling. Cada uno ocupa su disco entero, así que los datos de los usuarios quedan aislados del sistema.
- **swap en un disco propio:** la memoria de intercambio no compite por espacio ni por accesos con el sistema ni con los datos.

> **Nota sobre el disco 1:** la práctica pide un disco de 1 GB con la partición EFI (mínimo recomendado de 512 MB) y `/boot` (1 GB). Las dos juntas no caben en 1 GB, así que creamos el disco 1 con **1,5 GB**: 538 MB para la partición EFI y el resto (986 MB, prácticamente 1 GB) para `/boot`.

Los clientes Linux Mint se instalan con el **particionado estándar** que propone el instalador, en un único disco.

## 4. Tarea 2: Instalación del servidor

### 4.1. Acceso a la interfaz web de Proxmox

Desde el ordenador cliente abrimos el navegador y accedemos a la interfaz web de Proxmox escribiendo la IP del servidor y el puerto `8006`:

```text
https://10.3.10.2:8006
```

El navegador mostrará un aviso de certificado, porque Proxmox utiliza un certificado autofirmado. Lo aceptamos para continuar. En la pantalla de inicio de sesión introducimos el usuario `root`, la contraseña que definimos durante la instalación y el dominio **Linux PAM standard authentication**, y pulsamos **Login**.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-02-proxmox-login.jpg" alt="Pantalla de inicio de sesión de Proxmox" width="420" /></p>

Una vez dentro, vemos el panel **Datacenter** con nuestro nodo `gruposevilla` y sus almacenamientos: `local` (ISO, plantillas y copias de seguridad) y `local-lvm` (discos de las máquinas virtuales).

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-03-proxmox-panel-datacenter.jpg" alt="Panel Datacenter de Proxmox con el nodo gruposevilla" width="520" /></p>

### 4.2. Subir la imagen ISO de Ubuntu Server

Para instalar un sistema operativo en una máquina virtual necesitamos su imagen ISO dentro de Proxmox. Para ello, seleccionamos el almacenamiento **local (gruposevilla)**, entramos en **ISO Images** y pulsamos **Upload**. Elegimos el archivo `ubuntu-24.04.1-live-server-amd64.iso` desde el ordenador y pulsamos **Upload**.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-04-proxmox-subir-iso-ubuntu.jpg" alt="Ventana para subir la ISO de Ubuntu Server a Proxmox" width="420" /></p>

Cuando termina la subida, la ISO aparece en la lista de **ISO Images** del almacenamiento `local`, con un tamaño de 2,77 GB.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-05-proxmox-iso-ubuntu-subida.jpg" alt="ISO de Ubuntu 24.04.1 subida al almacenamiento local" width="520" /></p>

### 4.3. Crear la máquina virtual

Pulsamos el botón **Create VM**, en la parte superior derecha, para abrir el asistente de creación de máquinas virtuales. Lo recorremos pestaña a pestaña.

**General.** Indicamos el nodo `gruposevilla`, el identificador de la máquina (**VM ID** `100`) y su nombre, `Ubuntuserver`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-06-crear-vm-general.jpg" alt="Asistente Create VM: pestaña General" width="520" /></p>

**OS.** Marcamos **Use CD/DVD disc image file (iso)**, seleccionamos el almacenamiento `local` y la ISO `ubuntu-24.04.1-live-server-amd64.iso`. Como sistema invitado dejamos **Linux** con la versión **6.x – 2.6 Kernel**.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-07-crear-vm-os.jpg" alt="Asistente Create VM: pestaña OS" width="520" /></p>

**System.** Dejamos la tarjeta gráfica y el tipo de máquina por defecto y el controlador SCSI **VirtIO SCSI single**. Como BIOS elegimos **OVMF (UEFI)**, marcamos **Add EFI Disk** y guardamos el disco EFI en `local-lvm`. Con esto la máquina arranca en **modo UEFI**, como exige la práctica. El disco EFI de Proxmox solo guarda las variables del firmware y no es uno de los cuatro discos del diseño.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-08-crear-vm-system-uefi.jpg" alt="Asistente Create VM: pestaña System" width="520" /></p>

**Disks.** En el asistente se creó un primer disco, `scsi0`, en el almacenamiento `local-lvm` con un tamaño de **32 GB** y sin caché. Este disco no cumple el diseño de la Tarea 1, así que después lo sustituimos por los cuatro discos de la práctica (apartado 4.5).

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-09-crear-vm-disks-inicial.jpg" alt="Asistente Create VM: pestaña Disks" width="520" /></p>

**CPU y Memory.** Asignamos 1 socket con 1 núcleo (tipo de CPU `x86-64-v2-AES`) y **2048 MB** de memoria RAM. Estos valores se pueden ver en el resumen final.

**Network.** Conectamos la tarjeta de red al puente `vmbr0`, que es la interfaz de red del servidor Proxmox, con el modelo **VirtIO (paravirtualized)** y el cortafuegos activado. Así, la máquina virtual sale a la red por el mismo puerto que el servidor.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-10-crear-vm-network.jpg" alt="Asistente Create VM: pestaña Network" width="520" /></p>

**Confirm.** Revisamos el resumen de la configuración y pulsamos **Finish** para crear la máquina:

| Parámetro | Valor |
|---|---|
| `vmid` / `name` | `100` / `Ubuntuserver` |
| `nodename` | `gruposevilla` |
| `sockets` / `cores` / `cpu` | `1` / `1` / `x86-64-v2-AES` |
| `memory` | `2048` MB |
| `ostype` | `l26` (Linux) |
| `ide2` | `local:iso/ubuntu-24.04.1-live-server-amd64.iso,media=cdrom` |
| `scsi0` | `local-lvm:32,iothread=on` |
| `scsihw` | `virtio-scsi-single` |
| `efidisk0` | `local-lvm:1,efitype=4m,pre-enrolled-keys=1` |
| `net0` | `virtio,bridge=vmbr0,firewall=1` |

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-11-crear-vm-confirm.jpg" alt="Asistente Create VM: resumen de la configuración" width="520" /></p>

### 4.4. Comprobación de la máquina virtual

Al volver al panel **Datacenter**, la nueva máquina virtual aparece en la lista de recursos como **100 (Ubuntuserver)**, dentro del nodo `gruposevilla`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-12-vm-100-creada.jpg" alt="Panel Datacenter con la máquina virtual 100 (Ubuntuserver) creada" width="520" /></p>

### 4.5. Añadir los cuatro discos del diseño

Con la máquina apagada, seleccionamos **100 (Ubuntuserver) → Hardware** y ajustamos los discos al diseño de la Tarea 1:

1. Seleccionamos el disco de 32 GB (`scsi0`), pulsamos **Detach** y después **Remove** para eliminarlo.
2. Pulsamos **Add → Hard Disk** y creamos los cuatro discos en `local-lvm`, con el bus **SCSI**:

| Disco | Bus/Device | Tamaño |
|---|---|---|
| Disco 1 — arranque y EFI | `scsi0` | 1,5 GB |
| Disco 2 — swap | `scsi1` | 10 GB |
| Disco 3 — sistema base | `scsi2` | 20 GB |
| Disco 4 — datos de usuarios | `scsi3` | 30 GB |

3. En **Options → Boot Order** comprobamos que la máquina arranca primero desde el CD (`ide2`) para iniciar el instalador.

Todos los discos usan el controlador **VirtIO SCSI single**, el almacenamiento `local-lvm` y la caché por defecto (**No cache**).

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-13-proxmox-cuatro-discos-scsi0-scsi3.jpg" alt="Discos scsi0 (1,5 GB), scsi1 (10 GB), scsi2 (20 GB) y scsi3 (30 GB)" width="700" /></p>

### 4.6. Instalación de Ubuntu Server con particionado manual

1. Iniciamos la máquina (**Start**) y abrimos la **Console**. La máquina arranca en modo UEFI desde la ISO de Ubuntu Server.
2. Seguimos el instalador (idioma, teclado, red) hasta llegar a **Guided storage configuration**.
3. Elegimos **Custom storage layout**, que es el particionado manual. No usamos el particionado automático.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-14-instalador-custom-storage-layout.jpg" alt="Opción Custom storage layout en el instalador" width="520" /></p>

4. Creamos las particiones en cada disco tal como las diseñamos en la Tarea 1:
   - En `scsi0` (1,5 GB): marcamos el disco como **Use as Boot Device**, lo que crea la partición EFI (`/boot/efi`, fat32), y en el espacio libre que queda añadimos una partición ext4 montada en `/boot`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-15-particion-boot-scsi0.jpg" alt="Creación de la partición /boot en ext4 en el disco scsi0" width="480" /></p>

   - En `scsi1` (10 GB): una partición que ocupa todo el disco, con formato **swap**.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-16-particion-swap-scsi1.jpg" alt="Creación de la partición swap en el disco scsi1" width="480" /></p>

   - En `scsi2` (20 GB): una partición ext4 que ocupa todo el disco, montada en `/`.
   - En `scsi3` (30 GB): una partición ext4 que ocupa todo el disco, montada en `/home`.

5. Revisamos el resumen. En **Dispositivos utilizados** se ve que cada punto de montaje está en su propio disco: `/boot/efi` (fat32) y `/boot` (ext4) en `scsi0`, la swap en `scsi1`, `/` en `scsi2` y `/home` en `scsi3`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-17-resumen-particionado.jpg" alt="Resumen final del particionado manual con los cuatro discos" width="560" /></p>

6. Confirmamos y completamos la instalación. En **Profile configuration** indicamos el nombre `Sevilla`, el nombre del servidor `sevilla` y el usuario `grupo-s`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-18-perfil-usuario.jpg" alt="Configuración del perfil de usuario en el instalador" width="520" /></p>

7. Al terminar, quitamos la ISO de la máquina (**Hardware → CD/DVD Drive → Do not use any media**) y reiniciamos. El sistema arranca solo desde el disco y podemos iniciar sesión con `grupo-s`. En el mensaje de bienvenida ya se ve que `/home` tiene su propio espacio (29,36 GB).

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-19-login-tras-reinicio.jpg" alt="Inicio de sesión en Ubuntu Server tras reiniciar" width="520" /></p>

## 5. Tarea 3: Verificación después de la instalación

Una vez que el sistema arranca, entramos en la terminal y ejecutamos las siguientes comprobaciones.

**1. El sistema ha arrancado en modo UEFI.** Si existe el directorio `/sys/firmware/efi`, el sistema se ha iniciado en modo UEFI:

```bash
ls /sys/firmware/efi
[ -d /sys/firmware/efi ] && echo "Arranque en modo UEFI" || echo "Arranque en modo BIOS"
```

En la salida de `df -h` (punto 2) ya aparece montado el sistema de ficheros `efivarfs` en `/sys/firmware/efi/efivars`. Este sistema de ficheros solo existe cuando el equipo ha arrancado en modo UEFI, así que es una prueba de que el servidor arranca en UEFI.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-21-df-h-efivarfs.jpg" alt="Salida de lsblk -f y df -h en el servidor, con efivarfs montado en /sys/firmware/efi/efivars" width="560" /></p>

> **Pendiente:** captura de `ls /sys/firmware/efi` para tener también la comprobación directa del directorio.

**2. Cada punto de montaje está en su disco.** Con `lsblk` vemos qué partición y qué disco físico corresponden a `/`, `/home`, `/boot`, `/boot/efi` y la swap. Con `df -h` vemos el tamaño y el espacio usado de cada punto de montaje:

```bash
lsblk -f
df -h
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-20-lsblk-f.jpg" alt="Salida de lsblk -f en el servidor con los cuatro discos y sus puntos de montaje" width="680" /></p>

La salida de `lsblk -f` confirma que cada punto de montaje está en su propio disco, tal como lo diseñamos en la Tarea 1:

| Disco | Partición | Sistema de ficheros | UUID | Punto de montaje | Tamaño (`df -h`) |
|---|---|---|---|---|---|
| `sda` | `sda1` | vfat (FAT32) | `1045-05B4` | `/boot/efi` | 537 MB |
| `sda` | `sda2` | ext4 | `f0da3466-75a6-4f46-a4b1-5f574c23c612` | `/boot` | 953 MB |
| `sdb` | `sdb1` | swap | `8dcca519-fcfa-46b3-abcd-4a4495525766` | `[SWAP]` | 10 GB |
| `sdc` | `sdc1` | ext4 | `fc93c48c-fed6-4172-a2d4-862199f5b299` | `/` | 20 GB |
| `sdd` | `sdd1` | ext4 | `faa07fe5-54ab-45ec-b050-407ee3add9d1` | `/home` | 30 GB |

También comprobamos que la swap del disco 2 está activa con `free -h` y `swapon --show`: el sistema dispone de 9 GiB de swap en la partición `/dev/sdb1`.

```bash
free -h
swapon --show
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-22-free-swapon.jpg" alt="Salida de free -h y swapon --show con la swap en /dev/sdb1" width="560" /></p>

> **Nota:** en `lsblk` aparece todavía `sr0` con la ISO de Ubuntu Server. Hay que quitarla de la máquina (**Hardware → CD/DVD Drive → Do not use any media**) para que no quede ningún medio de instalación conectado.

**3. Montaje automático por UUID.** El fichero `/etc/fstab` tiene que montar todos los puntos críticos al arrancar, identificando cada partición por su UUID:

```bash
cat /etc/fstab
sudo blkid
```

Con `blkid` podemos comparar los UUID de `/etc/fstab` con los de cada partición.

> **Pendiente:** captura del resultado.

## 6. Instalación de los clientes Linux Mint

### 6.1. Cliente virtualizado

1. Subimos la ISO de Linux Mint al almacenamiento `local` de Proxmox, igual que hicimos con la de Ubuntu Server (apartado 4.2). La imagen `linuxmint-22.3-cinnamon-64bit.iso` (3,09 GB) aparece en **ISO Images** junto a la de Ubuntu Server.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-23-iso-linux-mint-proxmox.jpg" alt="ISO de Linux Mint 22.3 subida al almacenamiento local de Proxmox" width="520" /></p>

2. Creamos una nueva máquina virtual con **Create VM** (VM 102). En la pestaña **OS** seleccionamos la ISO de Linux Mint y como sistema invitado **Linux 6.x – 2.6 Kernel**.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-24-crear-vm-mint-os.jpg" alt="Asistente Create VM: pestaña OS con la ISO de Linux Mint" width="480" /></p>

3. En la pestaña **System** elegimos BIOS **OVMF (UEFI)** con disco EFI en `local-lvm` y el controlador **VirtIO SCSI single**. Después le asignamos un único disco y la tarjeta de red en el puente `vmbr0`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-25-crear-vm-mint-system-uefi.jpg" alt="Asistente Create VM: pestaña System con OVMF (UEFI)" width="420" /></p>

4. Arrancamos la máquina desde la ISO. Se inicia la sesión en vivo de **Linux Mint 22.3 Cinnamon**, y desde el icono del escritorio lanzamos el instalador.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-26-mint-sesion-live.jpg" alt="Escritorio de la sesión en vivo de Linux Mint 22.3" width="440" /></p>

5. Instalamos Linux Mint con la opción de particionado estándar del instalador (**Borrar disco e instalar Linux Mint**), que usa el único disco de la máquina.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-27-mint-instalando.jpg" alt="Instalador de Linux Mint copiando archivos" width="440" /></p>

6. Al terminar, quitamos la ISO y reiniciamos. La máquina arranca desde el disco y muestra la pantalla de inicio de sesión del usuario `sevilla`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p3-28-mint-login.jpg" alt="Pantalla de inicio de sesión de Linux Mint ya instalado" width="440" /></p>

> **Pendiente:** captura de los pasos del instalador donde se elige el particionado estándar.

### 6.2. Cliente físico

1. Arrancamos el equipo físico del grupo desde un USB con Linux Mint (igual que en la Práctica 2, apartado 1).
2. Instalamos Linux Mint en el único disco del equipo con el particionado estándar.
3. Conectamos el equipo a un puerto de la VLAN 310 del switch (por ejemplo, `0/23`, con la IP `10.3.10.3/24`) para que llegue al servidor y a la interfaz de Proxmox.

> **Pendiente:** capturas de la instalación y de la conectividad con el servidor.

---

# Práctica 4: Despliegue de servicios con Windows Server

Esta fase corresponde a la **Práctica 4: Despliegue de servicios con Windows Server**. La dirección de la empresa quiere centralizar la autenticación de los usuarios, la administración de los equipos, los recursos compartidos y las copias de seguridad. Para ello desplegamos un servidor **Windows Server 2025** en Proxmox que, además, asignará automáticamente la configuración IP a los clientes mediante **DHCP**. Para proteger la red frente a servidores DHCP no autorizados, activaremos **DHCP Snooping** en el switch Cisco 3560.

## 1. Tarea 1: Planificación de la infraestructura

### 1.1. Características de la máquina virtual

| Componente | Configuración requerida |
|---|---|
| Sistema operativo | Windows Server 2025 |
| Firmware | UEFI (OVMF) |
| Disco 0 | 60 GB (sistema operativo) |
| Disco 1 | 50 GB (datos) |
| Disco 2 | 50 GB (datos) |
| Disco 3 | 20 GB (copias de seguridad) |
| Memoria RAM | 8 GB mínimo |
| Procesadores | 2 vCPU |
| Adaptador de red | Puente `vmbr0` (red del laboratorio) |
| Nombre del servidor | `WS2025-ASIX333` (según el nombre que aparece en Proxmox) |

Antes de instalar comprobamos que la máquina utiliza UEFI y que tiene conectados los cuatro discos virtuales. En Proxmox seleccionamos **OVMF (UEFI)** y el almacenamiento `local-lvm` para el disco EFI.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-01-vm-system-ovmf-uefi.jpg" alt="Configuración del sistema de la máquina virtual con firmware OVMF (UEFI)" width="560" /></p>

**Aquí lo que hemos hecho es seleccionar OVMF (UEFI) como firmware de la máquina virtual y añadir el disco EFI en Proxmox.** De esta forma, la máquina queda preparada para iniciar Windows Server utilizando UEFI.

En la pestaña **Disks** añadimos los cuatro discos virtuales mediante el controlador **VirtIO SCSI single**. Los tamaños configurados son 60 GB, 50 GB, 50 GB y 20 GB.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-02-vm-cuatro-discos-60-50-50-20.jpg" alt="Configuración de los discos scsi0 a scsi3 de 60, 50, 50 y 20 GB en Proxmox" width="700" /></p>

**Aquí lo que hemos hecho es configurar los cuatro discos virtuales** (de izquierda a derecha y de arriba abajo):

- **`scsi0`**, de 60 GB, que se utilizará para instalar el sistema operativo.
- **`scsi1`**, de 50 GB, para almacenar datos.
- **`scsi2`**, de otros 50 GB, destinado a los datos departamentales.
- **`scsi3`**, de 20 GB, que utilizaremos para guardar las copias de seguridad.

Antes de crear la máquina revisamos el resumen. En él se ven los 8192 MB de memoria, los cuatro discos (60, 50, 50 y 20 GB), el disco EFI, la ISO de Windows Server y la red en `vmbr0`. La máquina tiene el identificador **103**.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-03-vm-confirm-resumen.jpg" alt="Resumen de la VM 103 con 8192 MB de RAM y los cuatro discos" width="560" /></p>

### 1.2. Esquema de discos y volúmenes

| Disco | Tamaño | Volumen | Etiqueta | Finalidad |
|---|---|---|---|---|
| Disco 0 | 60 GB | `C:` | Sistema | Sistema operativo |
| Disco 1 | 50 GB | `E:` | datos_departamentales | Datos departamentales |
| Disco 2 | 50 GB | `D:` | Recursos_Compartidos | Recursos compartidos corporativos |
| Disco 3 | 20 GB | `F:` | copias_de_seguridad | Copias de seguridad |

Separamos el sistema, los datos y las copias en discos distintos para que un problema en uno no afecte a los demás y para que las copias de seguridad no estén en el mismo disco que los datos que protegen.

### 1.3. Esquema de red

El servidor se conecta a la VLAN 310 (Servidores, `10.3.10.0/24`), igual que el resto de equipos del laboratorio.

| Equipo | Dirección IP | Configuración |
|---|---|---|
| Switch Cisco 3560 (puerta de enlace) | `10.3.10.1` | Estática |
| Servidor Proxmox | `10.3.10.2/24` | Estática |
| Cliente físico | `10.3.10.3/24` | Dirección fija o reserva DHCP |
| Servidor Windows Server 2025 | `10.3.10.100/24` | Estática |
| Clientes | `10.3.10.100` – `10.3.10.200` | Ámbito DHCP configurado |

> **Atención:** la IP del servidor (`10.3.10.100`) está dentro del rango del ámbito DHCP. Hay que excluirla del ámbito (o empezar el rango en `10.3.10.101`) para que el servidor DHCP no la entregue a un cliente.

### 1.4. Nombre del servidor y del dominio

- **Servidor:** `WS2025-ASIX333`, que es el nombre que aparece en la consola de Proxmox.
- **Dominio:** `sevilla.local` (propuesta inicial). En el ámbito DHCP se configuró `sevilla.com`, así que hay que unificar el nombre del dominio.

## 2. Tarea 2: Instalación de Windows Server 2025

1. Creamos la máquina en Proxmox con BIOS **OVMF (UEFI)**, disco EFI y los cuatro discos de la tabla anterior.
2. Arrancamos desde la ISO y llegamos a la pantalla de selección del disco donde se instalará Windows Server 2025. En esa pantalla aparecen los cuatro discos virtuales con capacidades de 20 GB, 60 GB, 50 GB y 50 GB. Seleccionamos el disco de **60 GB** para instalar el sistema operativo.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-04-seleccion-disco-60gb.jpg" alt="Selección del disco de 60 GB para instalar Windows Server 2025" width="560" /></p>

**Aquí lo que hemos hecho es seleccionar el disco virtual de 60 GB para instalar Windows Server.** En la pantalla se ven también los otros tres discos, que se reservarán para los datos y las copias de seguridad.

3. Una vez finalizada la instalación, Windows solicita establecer la contraseña de la cuenta **Administrador**.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-05-password-administrador.jpg" alt="Configuración de la contraseña de la cuenta Administrador de Windows Server" width="560" /></p>

**Aquí lo que hemos hecho es establecer la contraseña de la cuenta Administrador para poder iniciar sesión en Windows Server una vez terminada la instalación.**

## 3. Tarea 3: Configuración del almacenamiento

En **Administración de discos** (`diskmgmt.msc`) inicializamos los discos secundarios y creamos volúmenes simples. Los formateamos en **NTFS**, dejamos el tamaño de unidad de asignación predeterminado y asignamos las letras y etiquetas correspondientes.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-06b-formatear-volumen-ntfs.jpg" alt="Asistente para formatear un volumen en NTFS" width="560" /></p>

**Aquí lo que hemos hecho es seleccionar el sistema de archivos NTFS para formatear el volumen y dejar el tamaño de unidad de asignación predeterminado.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-06-volumen-copias-seguridad.jpg" alt="Configuración de la etiqueta copias_de_seguridad para el volumen de copias" width="560" /></p>

**Aquí lo que hemos hecho es asignar la etiqueta `copias_de_seguridad` al volumen destinado a guardar las copias. También mantenemos el formato NTFS y el formato rápido.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-07-volumen-recursos-compartidos.jpg" alt="Configuración de la etiqueta Recursos_Compartidos para el volumen compartido" width="560" /></p>

**Aquí lo que hemos hecho es asignar la etiqueta `Recursos_Compartidos` al volumen que utilizaremos para los recursos compartidos corporativos.**

Una vez creados y formateados los volúmenes, comprobamos su estado desde **Administración de discos**. En la captura se observan los tres discos secundarios en línea y con formato NTFS:

- `D:` — `Recursos_Compartidos`, aproximadamente 50 GB (Disco 2).
- `E:` — `datos_departamentales`, aproximadamente 50 GB (Disco 1).
- `F:` — `copias_de_seguridad`, aproximadamente 20 GB (Disco 3).

En el Disco 0 se ven la partición de sistema **EFI** (200 MB), `C:` (59 GB) y una partición de **recuperación** (802 MB). Esto demuestra que Windows se instaló en modo **UEFI** con tabla de particiones **GPT**.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-08-administracion-discos-final.jpg" alt="Administración de discos con los volúmenes C, D, E y F en NTFS" width="680" /></p>

**Aquí lo que hemos hecho es comprobar que los tres volúmenes están creados, aparecen en línea y utilizan NTFS. También podemos ver que cada uno tiene la letra y la etiqueta que le hemos asignado.**

## 4. Tarea 4: Configuración TCP/IP del servidor

Configuramos una dirección IP estática en el adaptador Ethernet de Windows Server. En la captura aparece la dirección `10.3.10.100` con máscara `255.255.255.0`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-09-ipv4-estatica.jpg" alt="Propiedades IPv4 del adaptador Ethernet de Windows Server con IP estática" width="460" /></p>

**Aquí lo que hemos hecho es entrar en las propiedades IPv4 del adaptador Ethernet y seleccionar la configuración manual. En la captura se ve la dirección IP `10.3.10.100` y la máscara `255.255.255.0`. Los campos de puerta de enlace y DNS aparecen sin completar en esta imagen.**

Después comprobamos la configuración desde la consola de Windows y realizamos una prueba de conectividad con la dirección `10.3.10.1`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-10-ipconfig-ping-gateway.jpg" alt="Comprobación de la configuración de red y ping desde el equipo Windows" width="560" /></p>

**Aquí lo que hemos hecho es consultar la configuración de red desde la consola de Windows y ejecutar un `ping` hacia `10.3.10.1`. Se enviaron 4 paquetes y se recibieron los 4 (0 % de pérdida), así que hay conectividad con esa dirección de la red.**

En la misma sesión revisamos la red del servidor Proxmox en el fichero `/etc/network/interfaces`. El puente `vmbr0` tiene la IP `10.3.10.2/24` y la puerta de enlace `10.3.10.1`, y usa la tarjeta física `enp1s0f0`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-11-proxmox-interfaces-vmbr0.jpg" alt="Fichero /etc/network/interfaces de Proxmox con vmbr0 en 10.3.10.2/24" width="420" /></p>

## 5. Tarea 5: Servicio DHCP en Windows Server

Una vez instalado el rol **Servidor DHCP**, abrimos la consola DHCP desde **Administrador del servidor → Herramientas → DHCP**.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-12-consola-dhcp.jpg" alt="Consola de administración DHCP abierta en Windows Server" width="560" /></p>

**Aquí lo que hemos hecho es abrir la consola de administración DHCP para gestionar el servicio y crear el ámbito que utilizarán los equipos clientes.**

### 5.1. Creación del ámbito

En el asistente para crear un ámbito indicamos un nombre y un rango de direcciones IP. En la captura se ve el rango desde `10.3.10.100` hasta `10.3.10.200`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-13-ambito-intervalo-ip.jpg" alt="Asistente DHCP para definir el intervalo de direcciones IP del ámbito" width="560" /></p>

**Aquí lo que hemos hecho es introducir el intervalo de direcciones que podrá entregar el servidor DHCP a los clientes.**

### 5.2. Configuración de DNS y dominio

En el asistente configuramos el nombre de dominio y el servidor DNS que recibirán los clientes. La captura muestra el dominio `sevilla.com` y el servidor DNS `10.3.10.100`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-14-ambito-dominio-dns.jpg" alt="Asistente DHCP con el dominio sevilla.com y el servidor DNS 10.3.10.100" width="560" /></p>

**Aquí lo que hemos hecho es indicar el nombre de dominio que se entregará a los clientes y añadir la dirección IP del servidor DNS.**

### 5.3. Comprobación del ámbito

Después de completar el asistente, volvemos a la consola DHCP. En ella aparece el ámbito identificado como `10.3.10.0` y con el nombre `Sevilla`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-15-ambito-creado.jpg" alt="Consola DHCP con el ámbito 10.3.10.0 Sevilla" width="560" /></p>

**Aquí lo que hemos hecho es comprobar que el ámbito `Sevilla` aparece creado dentro de IPv4 en la consola de administración DHCP.**

## 6. Tarea 6: DHCP no autorizado y DHCP Snooping

### 6.1. Conexión al switch Cisco 3560

Para administrar el switch Cisco 3560, conectamos el equipo del laboratorio mediante el cable de consola y abrimos una sesión con PuTTY. Durante la conexión aparecen mensajes del sistema que indican cambios en el estado de varias interfaces GigabitEthernet y de algunas interfaces VLAN.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-17-consola-switch-putty.jpg" alt="Conexión de consola al switch Cisco 3560 mediante PuTTY y mensajes de estado de las interfaces" width="620" /></p>

**Aquí lo que hemos hecho es acceder al switch Cisco 3560 mediante PuTTY utilizando la conexión de consola. En la terminal aparecen mensajes que informan de cambios en el estado de diferentes puertos del switch mientras conectamos los equipos del laboratorio.**

### 6.2. Preparación del servidor Ubuntu

Para simular un servidor DHCP no autorizado utilizamos un equipo físico con Ubuntu Server. Durante la instalación configuramos el perfil del equipo y completamos la puesta en marcha del sistema.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-18-ubuntu-perfil-instalacion.jpg" alt="Configuración del perfil del servidor Ubuntu utilizado para la práctica" width="560" /></p>

**Aquí lo que hemos hecho es completar la configuración del perfil de Ubuntu Server, indicando el nombre del usuario y del equipo que utilizaremos para administrar el servidor.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-18b-ubuntu-bienvenida.jpg" alt="Pantalla de bienvenida de Ubuntu 24.04.5 LTS" width="560" /></p>

**Aquí lo que hemos hecho es comprobar que Ubuntu ha terminado de arrancar y que podemos acceder al sistema para continuar con la configuración del servicio DHCP.**

### 6.3. Instalación y comprobación del servicio DHCP en Ubuntu

Instalamos el servicio `isc-dhcp-server` y comprobamos su estado con:

```bash
sudo apt install isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-19-isc-dhcp-server-status.jpg" alt="Estado del servicio isc-dhcp-server en ejecución en Ubuntu" width="560" /></p>

**Aquí lo que hemos hecho es consultar el estado del servicio `isc-dhcp-server`. En la salida aparece como `active (running)`, por lo que el servicio está iniciado en Ubuntu.**

### 6.4. Configuración del ámbito DHCP no autorizado

Editamos el archivo de configuración del servicio:

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

```conf
subnet 10.3.10.0 netmask 255.255.255.0 {
        range 10.3.10.201 10.3.10.230;
        option routers 10.3.10.254;
        option subnet-mask 255.255.255.0;
        option broadcast-address 10.3.10.255;
}
```

En la captura se observa un ámbito de pruebas para la red `10.3.10.0/24`, con un rango de direcciones diferente al que utiliza el servidor Windows y una puerta de enlace incorrecta para simular el servidor DHCP fraudulento.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-20-dhcpd-conf-ambito-fraudulento.jpg" alt="Configuración del ámbito DHCP fraudulento en dhcpd.conf" width="520" /></p>

**Aquí lo que hemos hecho es editar `dhcpd.conf` y definir el ámbito de pruebas para la red `10.3.10.0/24`. El servidor Ubuntu ofrece direcciones entre `10.3.10.201` y `10.3.10.230` y anuncia como puerta de enlace `10.3.10.254`, con el objetivo de simular una configuración DHCP incorrecta.**

### 6.5. Configuración del switch para la práctica

Antes de activar DHCP Snooping volvemos a configurar en el Cisco 3560 las interfaces VLAN y los puertos que intervienen en la práctica. Así nos aseguramos de que las respuestas del Windows Server entran por un único puerto y de que sabemos a qué puerto está conectado cada equipo.

**Esquema de los puertos del switch.** La última columna indica cómo quedará cada puerto cuando activemos DHCP Snooping (todavía no está aplicado, ver apartado 6.7):

| Puerto | Modo | VLAN | Equipo conectado | DHCP Snooping (previsto) |
|---|---|---|---|---|
| `Gi0/22` | Trunk 802.1Q (nativa 310) | 310, 320, 330, 399 | Servidor Proxmox (Windows Server 2025, VM 103) | **Trusted** |
| `Gi0/23` | Access | 310 | Cliente físico | Untrusted |
| `Gi0/25` – `Gi0/26` | Access | 320 | Equipos de RRHH | Untrusted |
| `Gi0/27` – `Gi0/28` | Access | 330 | Equipos de Dirección | Untrusted |
| `Gi0/29` – `Gi0/30` | Access | 399 | Equipos de Gestión | Untrusted |

**Interfaces VLAN (SVI).** Creamos una interfaz VLAN por cada red con su puerta de enlace `.1` y la activamos con `no shutdown`:

```text
interface vlan 310
 ip address 10.3.10.1 255.255.255.0
 no shutdown
exit
interface vlan 320
 ip address 10.3.20.1 255.255.255.0
 no shutdown
exit
interface vlan 330
 ip address 10.3.30.1 255.255.255.0
 no shutdown
interface vlan 399
 ip address 10.3.99.1 255.255.255.0
 no shutdown
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-21-switch-svi-vlans.jpg" alt="Configuración de las interfaces VLAN 310, 320, 330 y 399 en el Cisco 3560" width="560" /></p>

**Aquí lo que hemos hecho es asignar a cada interfaz VLAN su dirección IP (`10.3.10.1`, `10.3.20.1`, `10.3.30.1` y `10.3.99.1`) y activarla con `no shutdown`. El primer intento con `interfaces vlan 310` da error porque el comando correcto es `interface`, en singular.**

**Puerto `Gi0/22` en modo trunk.** Es el puerto del servidor Proxmox, por donde entran las respuestas DHCP del Windows Server. En el 3560 hay que indicar primero la encapsulación `dot1q` antes de poner el puerto en modo trunk:

```text
interface gi0/22
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-22-switch-gi0-22-trunk.jpg" alt="Puerto Gi0/22 configurado como trunk 802.1Q" width="560" /></p>

**Aquí lo que hemos hecho es configurar `Gi0/22` como trunk 802.1Q. Al aplicar el modo trunk, el puerto cae y vuelve a levantarse (`changed state to down` → `changed state to up`), lo que indica que ha renegociado el enlace. Los primeros intentos dan error porque escribimos `switchport` fuera de la interfaz y `gi/22` en lugar de `gi0/22`.**

Después indicamos la VLAN nativa y limitamos las VLAN que pueden pasar por el trunk:

```text
interface gi0/22
 switchport trunk native vlan 310
 switchport trunk allowed vlan 310,320,330,399
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-23-switch-gi0-22-vlan-nativa-permitidas.jpg" alt="Puerto Gi0/22 con la VLAN nativa 310 y las VLAN permitidas" width="560" /></p>

**Aquí lo que hemos hecho es poner la VLAN 310 como nativa, para que Proxmox y el Windows Server sigan en la red `10.3.10.0/24`, y permitir en el trunk solo las cuatro VLAN de la sede.**

**Puertos `Gi0/23` y `Gi0/25` en modo access.** Son puertos de equipos finales, así que los ponemos en modo access, cada uno en su VLAN, y activamos **PortFast** para que el equipo pueda pedir IP por DHCP nada más conectarse, sin esperar a Spanning Tree:

```text
interface gi0/23
 switchport mode access
 switchport access vlan 310
 spanning-tree portfast
exit
interface gi0/25
 switchport access vlan 320
 switchport mode access
 spanning-tree portfast
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-24-switch-gi0-23-access-vlan-310.jpg" alt="Puerto Gi0/23 en modo access en la VLAN 310 con PortFast" width="560" /></p>

**Aquí lo que hemos hecho es configurar `Gi0/23` en modo access en la VLAN 310 y activar PortFast. El aviso `%Warning: portfast should only be enabled on ports connected to a single host` es informativo: PortFast solo se debe usar en puertos con un único equipo final, nunca con otro switch, porque podría provocar bucles temporales.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-25-switch-gi0-25-access-vlan-320.jpg" alt="Puerto Gi0/25 en modo access en la VLAN 320 con PortFast" width="560" /></p>

**Aquí lo que hemos hecho es configurar `Gi0/25` en modo access en la VLAN 320 con PortFast. El mensaje `Portfast has been configured ... but will only have effect when the interface is in a non-trunking mode` confirma que PortFast funciona porque el puerto está en modo access.**

**Rangos de puertos para cada departamento.** Para no configurar los puertos uno a uno, usamos `interface range` y dejamos dos puertos access por VLAN: `Gi0/25`–`Gi0/26` para RRHH, `Gi0/27`–`Gi0/28` para Dirección y `Gi0/29`–`Gi0/30` para Gestión.

```text
interface range gi0/25 - 26
 switchport mode access
 switchport access vlan 320
 spanning-tree portfast
interface range gi0/27 - 28
 switchport mode access
 switchport access vlan 330
 spanning-tree portfast
interface range gi0/29 - 30
 switchport access vlan 399
 spanning-tree portfast
end
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-26-switch-range-gi0-25-28-access.jpg" alt="Rangos Gi0/25-26 en la VLAN 320 y Gi0/27-28 en la VLAN 330" width="560" /></p>

**Aquí lo que hemos hecho es poner `Gi0/25`–`Gi0/26` en la VLAN 320 y `Gi0/27`–`Gi0/28` en la VLAN 330, los dos rangos en modo access y con PortFast. El primer intento de PortFast da error porque escribimos `portsfast` en lugar de `portfast`. El mensaje `Portfast will be configured in 2 interfaces due to the range command` confirma que el comando se aplica a los dos puertos del rango.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-27-switch-range-gi0-29-30-access-vlan-399.jpg" alt="Rango Gi0/29-30 en la VLAN 399 con PortFast" width="560" /></p>

**Aquí lo que hemos hecho es asignar `Gi0/29`–`Gi0/30` a la VLAN 399 de Gestión con PortFast y salir con `end`. El mensaje `%SYS-5-CONFIG_I: Configured from console` indica que la configuración se ha aplicado desde la consola.**

> **Nota:** en el rango `Gi0/29`–`Gi0/30` no escribimos `switchport mode access`. Aunque los puertos ya aparecen en la VLAN 399, conviene añadirlo para que queden fijos en modo access, igual que los demás, y no negocien un trunk si se conecta otro switch.

### 6.6. Comprobación de la configuración del switch

Antes de activar DHCP Snooping comprobamos que las VLAN, el trunk y las interfaces VLAN han quedado bien.

**VLAN y puertos asignados.** Con `show vlan brief` vemos cada VLAN de la sede con sus puertos:

```text
show vlan brief
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-28-switch-show-vlan-brief.jpg" alt="Salida de show vlan brief con las VLAN de Sevilla y sus puertos" width="560" /></p>

**Aquí lo que hemos hecho es comprobar que las cuatro VLAN de Sevilla están `active` y tienen sus puertos: la VLAN 310 tiene `Gi0/23`, la 320 tiene `Gi0/25` y `Gi0/26`, la 330 tiene `Gi0/27` y `Gi0/28`, y la 399 tiene `Gi0/29` y `Gi0/30`. `Gi0/22` no aparece en la lista porque es un trunk. También salen las VLAN de los otros grupos, porque el switch es compartido.**

**Trunk.** Con `show interfaces trunk` comprobamos el puerto del servidor Proxmox:

```text
show interfaces trunk
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-29-switch-show-interfaces-trunk.jpg" alt="Salida de show interfaces trunk con Gi0/22 en trunking y VLAN nativa 310" width="560" /></p>

**Aquí lo que hemos hecho es comprobar que `Gi0/22` está en estado `trunking` con encapsulación `802.1q` y VLAN nativa 310, y que por él solo pasan las VLAN 310, 320, 330 y 399. Las cuatro aparecen activas y en estado *forwarding* de Spanning Tree.**

**Interfaces VLAN.** Con `show ip interface brief` vemos la IP y el estado de cada interfaz VLAN:

```text
show ip interface brief
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p4-30-switch-show-ip-interface-brief.jpg" alt="Salida de show ip interface brief con las interfaces VLAN 310, 320, 330 y 399 en up" width="560" /></p>

**Aquí lo que hemos hecho es comprobar que `Vlan310` (`10.3.10.1`), `Vlan320` (`10.3.20.1`), `Vlan330` (`10.3.30.1`) y `Vlan399` (`10.3.99.1`) están en estado `up`/`up`. Una interfaz VLAN solo está `up` cuando su VLAN tiene algún puerto activo, así que esto también confirma que los puertos funcionan.**

> **Nota:** en `Vlan399` la columna *Method* pone `manual` en lugar de `NVRAM`. Esto quiere decir que la IP se ha cambiado y todavía no está guardada en la configuración de arranque. Hay que guardar con `copy running-config startup-config` para no perderla si se reinicia el switch.

### 6.7. Activación de DHCP Snooping en el Cisco 3560

La configuración prevista para proteger la red es la siguiente:

```text
conf t
ip dhcp snooping
ip dhcp snooping vlan 310
no ip dhcp snooping information option
interface gigabitEthernet 0/22
 ip dhcp snooping trust
end
show ip dhcp snooping
show ip dhcp snooping binding
```

El puerto `Gi0/22` es por donde entran las respuestas del Windows Server (a través de Proxmox), así que es el único **trusted**. Los puertos de acceso (`Gi0/23`, `Gi0/25` a `Gi0/30` y el puerto donde se conecte el Ubuntu Server fraudulento) quedan como **untrusted**, que es el valor por defecto al activar DHCP Snooping.

> **Pendiente:** aplicar esta configuración y añadir las capturas de `show ip dhcp snooping`, `show ip dhcp snooping binding` y las pruebas desde un cliente antes y después de activarlo.

---

# Práctica 5: Conectividad a Internet de la infraestructura

Esta fase corresponde a la **Práctica 5: Connectivitat a Internet de la infraestructura**. Ya tenemos desplegados los clientes Linux (físico y virtual), el servidor Ubuntu, el Windows Server 2025 y el servicio DHCP. Ahora la dirección de la empresa necesita que todos los equipos salgan a Internet para actualizar el sistema, instalar programas, acceder a repositorios, navegar y hacer tareas de administración remota.

Para conseguirlo tenemos que:

- Analizar la configuración de red que tenemos ahora.
- Identificar la puerta de enlace que da salida a Internet y configurar el enrutamiento hasta ella.
- Configurar el servidor DHCP para que entregue a los clientes la puerta de enlace y los DNS correctos.
- Comprobar la conectividad interna y externa de todos los equipos.
- Diagnosticar y resolver las incidencias que aparezcan.

## 1. Tarea 1: Análisis de la red actual

### 1.1. Esquema lógico de la salida a Internet

Todos los equipos de la sede están en la VLAN 310 (`10.3.10.0/24`). Su puerta de enlace es la interfaz VLAN del switch Cisco 3560 (`10.3.10.1`). El switch, a su vez, está conectado al **router del aula (`RouterInternet`)** por el puerto `Gi0/47`, que es el router que da acceso a Internet.

```text
Equipos VLAN 310 (10.3.10.0/24)
        │  puerta de enlace 10.3.10.1
        ▼
Switch Cisco 3560 (capa 3) ── SVI Vlan310 10.3.10.1
        │  Gi0/47 · 172.16.2.2
        ▼
RouterInternet ── Gi0/0 (ip nat inside)
        │  Gi0/2 (ip nat outside)
        ▼
     Internet
```

### 1.2. Direcciones de los equipos

| Equipo | Nombre | Interfaz | Dirección IP | Cómo obtiene la IP | Puerta de enlace | DNS |
|---|---|---|---|---|---|---|
| Switch Cisco 3560 (SVI VLAN 310) | — | `Vlan310` | `10.3.10.1/24` | Estática | — | — |
| Switch Cisco 3560 (enlace con el router) | — | `Gi0/47` | `172.16.2.2` | Estática | — | — |
| Servidor Proxmox | `gruposevilla` | `vmbr0` | `10.3.10.2/24` | Estática | `10.3.10.1` | — |
| Windows Server 2025 (VM 103) | `WIN-36BQGS66IHG` | Ethernet | `10.3.10.100/24` | Estática | `10.3.10.1` | `10.3.10.100` |
| Servidor Ubuntu (equipo físico) | `gruposevilla` | `eno1` | `10.3.10.69/24` | Estática (netplan) | `10.3.10.1` | `8.8.8.8`, `1.1.1.1` |
| Cliente Linux Mint virtual | `sevilla-Standard-PC-i440FX-PIIX-1996` | `ens18` | `10.3.10.101/24` | **DHCP** (Windows Server) | `10.3.10.1` | Por DHCP |
| Cliente Linux físico | `direccion-sevilla-ALDA-CE` | `enp2s0` | `10.3.10.80/24` | Estática | `10.3.10.1` | — |

### 1.3. Comprobación del enlace entre el switch y el router

Con `show ip interface brief` en el switch vemos el puerto que lo une al router.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-01-switch-gi0-47-router.jpg" alt="show ip interface brief en el Cisco 3560 con Gi0/47 en 172.16.2.2" width="560" /></p>

**Aquí lo que hemos hecho es comprobar que `GigabitEthernet0/47` tiene la IP `172.16.2.2` y está `up`. Es el enlace del switch con `RouterInternet`, así que todo el tráfico de la sede hacia Internet sale por este puerto. `Gi0/48` (`172.16.3.2`) está `down` y no lo usamos.**

### 1.4. Estado inicial del servidor Ubuntu

En el servidor Ubuntu `ifconfig` no está instalado, así que consultamos la red con `ip a` y `ip route`:

```bash
ip a
ip route
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-02-ubuntu-ip-a-eno1.jpg" alt="Salida de ip a en el servidor Ubuntu con eno1 en 10.3.10.69/24" width="620" /></p>

**Aquí lo que hemos hecho es ver que la interfaz `eno1` (nombre alternativo `enp0s25`) tiene la IP `10.3.10.69/24` y está `UP`.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-03-ubuntu-ip-route-dos-rutas.jpg" alt="ip route con dos rutas por defecto y ping fallido a 10.3.10.1" width="620" /></p>

**Aquí lo que hemos hecho es ver la tabla de rutas. Hay dos rutas por defecto con la misma métrica: una por `10.3.10.1` (la correcta) y otra por `10.2.1.254`, que es una puerta de enlace que no pertenece a nuestra red. Con esta tabla el `ping` a `10.3.10.1` falla con `Destination Host Unreachable`, y el `ping` a `10.3.10.100` también pierde el 100 % de los paquetes.**

Para saber de dónde salía la segunda ruta revisamos el fichero de netplan que genera NetworkManager:

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-04-netplan-90-nm-dos-rutas.jpg" alt="Fichero 90-NM de netplan con dos rutas 0.0.0.0/0" width="520" /></p>

**Aquí lo que hemos hecho es abrir `/etc/netplan/90-NM-10838d80-caeb-349e-ba73-08ed16d4d666.yaml`. En `routes` aparecen dos rutas `0.0.0.0/0`, una por `10.3.10.1` y otra por `10.2.1.254`. Esta segunda ruta es la que rompe la conectividad.**

### 1.5. Estado inicial del Windows Server

```bat
ipconfig /all
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-05-windows-ipconfig-sin-puerta-enlace.jpg" alt="ipconfig /all en Windows Server sin puerta de enlace" width="560" /></p>

**Aquí lo que hemos hecho es consultar la configuración del Windows Server. Tiene la IP `10.3.10.100` y la máscara `255.255.255.0`, pero el campo *Puerta de enlace predeterminada* está vacío y los servidores DNS son los valores por defecto de IPv6 (`fec0:0:0:ffff::1`, `::2`, `::3`). Sin puerta de enlace el servidor no puede salir de su red, así que no tiene Internet.**

### 1.6. Conclusiones del análisis

- Los equipos de la VLAN 310 tienen que usar `10.3.10.1` (la SVI del switch) como puerta de enlace.
- El switch tiene que saber enviar a `RouterInternet` todo lo que no sea de la sede, y el router tiene que saber volver a la red `10.3.0.0/16` y traducirla (NAT) para salir a Internet.
- El servidor Ubuntu tiene una ruta por defecto que sobra (`10.2.1.254`).
- El Windows Server no tiene puerta de enlace ni DNS válidos.

## 2. Tarea 2: Enrutamiento hacia Internet

### 2.1. Configuración de `RouterInternet`

Nos conectamos al router por consola con PuTTY (`/dev/ttyUSB0`), igual que con el switch, y entramos en modo configuración:

```text
enable
conf t
ip route 10.3.0.0 255.255.0.0 172.16.2.2
access-list 1 permit 10.3.0.0 0.0.255.255
ip nat inside source list 1 interface Gi0/2 overload
interface gi0/0
 ip nat inside
interface gi0/2
 ip nat outside
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-06-router-ruta-estatica-nat.jpg" alt="Configuración de la ruta estática, la ACL y el NAT en RouterInternet" width="620" /></p>

**Aquí lo que hemos hecho es configurar el router para que la sede salga a Internet:**

- **`ip route 10.3.0.0 255.255.0.0 172.16.2.2`:** ruta estática de vuelta. Todo el tráfico hacia nuestra red `10.3.0.0/16` se envía al switch por `172.16.2.2` (`Gi0/47`).
- **`access-list 1 permit 10.3.0.0 0.0.255.255`:** lista de acceso que selecciona las direcciones de la sede que se van a traducir. Los dos primeros intentos dan `% Invalid input` porque escribimos `access.list` y `access_list`; el comando correcto es `access-list`.
- **`ip nat inside source list 1 interface Gi0/2 overload`:** NAT con sobrecarga (PAT). Las direcciones privadas de la ACL 1 salen a Internet con la IP de `Gi0/2`.
- **`Gi0/0` como `ip nat inside`:** interfaz que da hacia nuestra red.
- **`Gi0/2` como `ip nat outside`:** interfaz que da hacia Internet. Al escribir por error `ip nat inside` en `Gi0/2` el router responde `% Interface is outside enabled`, que confirma que esa interfaz ya estaba marcada como *outside*.

### 2.2. Configuración del switch Cisco 3560

El switch hace de router entre las VLAN de la sede (interfaces SVI de la Práctica 2). Para que reenvíe hacia Internet todo lo que no conoce necesita tener activado el enrutamiento y una ruta por defecto hacia `RouterInternet` por el enlace de `Gi0/47`:

```text
conf t
ip routing
ip route 0.0.0.0 0.0.0.0 <IP de RouterInternet en el enlace 172.16.2.0>
end
show ip route
```

> **Pendiente:** captura de `show ip route` en el switch con la ruta por defecto (`S*  0.0.0.0/0`) hacia el router, y anotar aquí la IP exacta del router en ese enlace.

### 2.3. Corrección de la puerta de enlace del servidor Ubuntu

En `/etc/netplan/` hay dos ficheros: `50-cloud-init.yaml` y el que genera NetworkManager (`90-NM-...yaml`). Al dejar una ruta por defecto en cada uno, netplan se queja de que hay rutas por defecto duplicadas.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-07-netplan-apply-errores.jpg" alt="Errores de netplan apply: unknown key enp0s25 y Conflicting default route declarations" width="560" /></p>

**Aquí lo que hemos hecho es aplicar los cambios con `sudo netplan generate` y `sudo netplan apply`. Salen dos errores:**

- **`Error in network definition: unknown key 'enp0s25'`:** habíamos escrito `enp0s25` dentro de `eno1` con una sangría incorrecta. En netplan la interfaz se llama `eno1` (`enp0s25` es solo su nombre alternativo).
- **`Conflicting default route declarations for IPv4 ... first declared in eno1 but also in eno1`:** la misma interfaz tiene la ruta por defecto declarada en los dos ficheros.

Con `ls` y `grep` localizamos todas las rutas por defecto que hay en netplan:

```bash
sudo ls -l /etc/netplan/
sudo grep -R -nE 'to: default|via:|gateway4' /etc/netplan/
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-08-netplan-grep-rutas.jpg" alt="ls y grep de las rutas en /etc/netplan" width="620" /></p>

**Aquí lo que hemos hecho es comprobar que en `/etc/netplan/` hay dos ficheros y que la ruta por defecto aparece en los dos: en el `90-NM-...yaml` (líneas 14 y 16, con `10.3.10.1` y `10.2.1.254`) y en `50-cloud-init.yaml` (líneas 9 y 10, con `10.3.10.1`).**

Dejamos la configuración de red en `50-cloud-init.yaml`, con una sola ruta por defecto hacia `10.3.10.1`:

```yaml
network:
  version: 2
  ethernets:
    eno1:
      dhcp4: false
      addresses:
        - 10.3.10.69/24
      routes:
        - to: default
          via: 10.3.10.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-09-netplan-50-cloud-init-200.jpg" alt="50-cloud-init.yaml con la IP 10.3.10.200/24" width="460" /></p>

**Aquí lo que hemos hecho es preparar `50-cloud-init.yaml` con IP estática, una sola ruta por defecto y DNS públicos. En esta versión la IP era `10.3.10.200/24`, pero esa dirección está dentro del ámbito DHCP del Windows Server (`10.3.10.100`–`10.3.10.200`) y podría entregarse a otro equipo, así que la cambiamos.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-10-netplan-50-cloud-init-69.jpg" alt="50-cloud-init.yaml con la IP 10.3.10.69/24" width="460" /></p>

**Aquí lo que hemos hecho es dejar la IP `10.3.10.69/24`, que ya tenía el servidor y está fuera del ámbito DHCP. La ruta por defecto va por `10.3.10.1` y los DNS son `8.8.8.8` y `1.1.1.1`.**

Después editamos también el fichero `90-NM-...yaml` para quitar la ruta duplicada por `10.2.1.254`, y aplicamos la configuración:

```bash
sudo netplan generate
sudo netplan apply
ip route
ping -c 4 10.3.10.1
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-11-ubuntu-netplan-apply-ping-gw.jpg" alt="netplan apply sin errores, una sola ruta por defecto y ping a 10.3.10.1 correcto" width="620" /></p>

**Aquí lo que hemos hecho es aplicar netplan sin errores. Ahora `ip route` muestra una sola ruta por defecto (`default via 10.3.10.1 dev eno1`) y el `ping` a la puerta de enlace `10.3.10.1` responde con 0 % de pérdida.**

### 2.4. Puerta de enlace y DNS del Windows Server

En las propiedades IPv4 del adaptador Ethernet completamos los campos que faltaban: puerta de enlace `10.3.10.1` y servidor DNS `10.3.10.100`.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-12-windows-ipconfig-puerta-enlace-dns.jpg" alt="ipconfig /all en Windows Server con puerta de enlace 10.3.10.1 y DNS 10.3.10.100" width="620" /></p>

**Aquí lo que hemos hecho es comprobar con `ipconfig /all` que el servidor ya tiene la IP `10.3.10.100`, la máscara `255.255.255.0`, la puerta de enlace `10.3.10.1` y el servidor DNS `10.3.10.100`.**

## 3. Tarea 3: Configuración del servidor DHCP

### 3.1. Opciones del servidor DHCP

En la consola DHCP del Windows Server abrimos **IPv4 → Opciones del servidor** y configuramos la opción **006 Servidores DNS** con los DNS de la red del centro, `10.239.3.7` y `10.239.3.8`. Así los clientes que reciben la IP por DHCP pueden resolver nombres de Internet.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-13-dhcp-opcion-006-dns.jpg" alt="Opciones del servidor DHCP con la opción 006 Servidores DNS 10.239.3.7 y 10.239.3.8" width="460" /></p>

**Aquí lo que hemos hecho es marcar la opción `006 Servidores DNS` y añadir las direcciones `10.239.3.7` y `10.239.3.8`.**

Resumen de lo que entrega el servidor DHCP en la red `10.3.10.0/24`:

| Parámetro | Valor |
|---|---|
| Ámbito | `Sevilla` (`10.3.10.0/24`) |
| Rango | `10.3.10.100` – `10.3.10.200` (hay que excluir `10.3.10.100`, que es la IP del servidor) |
| Máscara | `255.255.255.0` |
| 003 Enrutador (puerta de enlace) | `10.3.10.1` |
| 006 Servidores DNS | `10.239.3.7`, `10.239.3.8` |
| 015 Nombre de dominio DNS | `sevilla.com` |

> **Nota:** las opciones del **ámbito** tienen prioridad sobre las opciones del **servidor**. En la Práctica 4 pusimos en el ámbito el DNS `10.3.10.100`; si sigue configurado, los clientes recibirán ese DNS y no los del centro. Hay que revisar **Ámbito → Opciones de ámbito** y dejar un único criterio.

### 3.2. Cliente Linux Mint virtual por DHCP

El cliente Linux Mint virtual (VM en Proxmox) recibe la configuración del Windows Server:

```bash
ip a
ip route
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-14-mint-virtual-dhcp-ip-route.jpg" alt="Cliente Mint virtual con IP 10.3.10.101 dinámica y ruta por defecto proto dhcp" width="620" /></p>

**Aquí lo que hemos hecho es comprobar que la interfaz `ens18` tiene la IP `10.3.10.101/24` marcada como `dynamic` (concedida por DHCP, con un tiempo de concesión de 3515 s) y que la ruta por defecto `default via 10.3.10.1 ... proto dhcp` también la ha recibido del servidor DHCP.**

### 3.3. Cliente Linux físico

El cliente físico (`direccion-sevilla-ALDA-CE`) tiene ahora una IP fija, `10.3.10.80/24`, con la puerta de enlace `10.3.10.1`:

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-15-cliente-fisico-ip-route.jpg" alt="Cliente físico con IP 10.3.10.80/24 y ruta por defecto por 10.3.10.1" width="620" /></p>

**Aquí lo que hemos hecho es comprobar que `enp2s0` tiene la IP `10.3.10.80/24` y que la ruta por defecto es `default via 10.3.10.1 dev enp2s0 proto static`.**

> **Pendiente:** la práctica pide que los clientes reciban la configuración por DHCP y que los servidores tengan una IP fija asignada desde el DHCP (reserva). Hay que pasar el cliente físico a DHCP y crear reservas para el servidor Ubuntu (`10.3.10.69`), aunque esté fuera del rango del ámbito.

## 4. Tarea 4: Verificación de la conectividad

### 4.1. Conectividad local

**Cliente físico → servidor Ubuntu:**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-16-cliente-fisico-ping-ubuntu.jpg" alt="Ping desde el cliente físico al servidor Ubuntu 10.3.10.69" width="620" /></p>

**Aquí lo que hemos hecho es hacer `ping` desde el cliente físico al servidor Ubuntu (`10.3.10.69`): 6 paquetes enviados, 6 recibidos y 0 % de pérdida.**

**Servidor Ubuntu → interfaces VLAN del switch:**

```bash
ping -c 4 10.3.10.1
ping -c 4 10.3.20.1
ping -c 4 10.3.30.1
ping -c 4 10.3.99.1
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-17-ubuntu-ping-svi.jpg" alt="Ping desde el servidor Ubuntu a las cuatro SVI del switch" width="520" /></p>

**Aquí lo que hemos hecho es comprobar desde el servidor Ubuntu que llegamos a las cuatro puertas de enlace de la sede (`10.3.10.1`, `10.3.20.1`, `10.3.30.1` y `10.3.99.1`) con 0 % de pérdida. Esto demuestra que el switch enruta entre las VLAN.**

**Windows Server → interfaces VLAN del switch:**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-18-windows-ping-vlan-320-399.jpg" alt="Ping desde Windows Server a 10.3.20.1 y 10.3.99.1" width="560" /></p>

**Aquí lo que hemos hecho es hacer `ping` desde el Windows Server a `10.3.20.1` (RRHH) y a `10.3.99.1` (Gestión). Todas las respuestas llegan, con 0 % de pérdida.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-19-windows-ping-vlan-330.jpg" alt="Ping desde Windows Server a 10.3.30.1" width="560" /></p>

**Aquí lo que hemos hecho es completar la prueba con `10.3.30.1` (Dirección): 4 paquetes enviados, 4 recibidos.**

### 4.2. Acceso a Internet

**Servidor Ubuntu:**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-20-ubuntu-internet-youtube.jpg" alt="Navegador del servidor Ubuntu con www.youtube.com cargado" width="560" /></p>

**Aquí lo que hemos hecho es abrir `www.youtube.com` en el navegador del servidor Ubuntu. La página carga, así que el servidor sale a Internet y resuelve nombres con los DNS configurados en netplan.**

**Windows Server:**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p5-21-windows-internet-navegador.jpg" alt="Windows Server navegando por una web externa desde la consola noVNC de Proxmox" width="560" /></p>

**Aquí lo que hemos hecho es abrir desde la consola noVNC de Proxmox (VM 103, `WS2025-ASIX333`) el navegador del Windows Server y cargar una web externa (`pccomponentes.com`). El servidor ya tiene acceso a Internet.**

### 4.3. Resumen de las pruebas

| Equipo | Puerta de enlace | Conectividad local | Internet |
|---|---|---|---|
| Servidor Ubuntu (`10.3.10.69`) | ✅ `10.3.10.1` | ✅ Ping a las 4 SVI | ✅ Navegación web |
| Windows Server (`10.3.10.100`) | ✅ `10.3.10.1` | ✅ Ping a `10.3.20.1`, `10.3.30.1`, `10.3.99.1` | ✅ Navegación web |
| Cliente Mint virtual (`10.3.10.101`) | ✅ `10.3.10.1` por DHCP | Pendiente de captura | Pendiente de captura |
| Cliente físico (`10.3.10.80`) | ✅ `10.3.10.1` | ✅ Ping a `10.3.10.69` | Pendiente de captura |

> **Pendiente:** para cerrar la práctica faltan, en todos los equipos, las capturas de `ping 8.8.8.8` (salida a Internet sin DNS), `ping www.google.com` o `nslookup www.google.com` (resolución DNS) y `traceroute`/`tracert 8.8.8.8` (camino `10.3.10.1` → `RouterInternet` → Internet). Así se distingue un problema de conectividad de uno de resolución de nombres.

---

# Fase 2 · Práctica 6: Despliegue del servicio DNS y réplica de zonas

Esta fase corresponde a la **Práctica 6: Desplegament del servei DNS i rèplica de zones**. En la Práctica 5 comprobamos la salida a Internet y la resolución de nombres. Ahora la empresa quiere que los equipos encuentren los servicios y equipos de la sede **por nombre** y que la zona siga disponible aunque se caiga el servidor principal.

Para conseguirlo:

- Instalamos **BIND 9** en el Ubuntu Server de la sede como **primario autoritativo** de la zona `sevilla.pi.com`.
- Publicamos los registros de la sede (A, CNAME y MX).
- Configuramos la transferencia de zona al **secundario común de Oviedo** (`192.168.1.100`), que guarda una copia de las zonas de las cuatro sedes.
- Comprobamos que el secundario responde con autoridad, incluso con nuestro primario parado.

El servidor Windows Server 2025 sigue dando el servicio DHCP, como en las prácticas anteriores.

## 1. Esquema DNS y direccionamiento

### 1.1. Esquema

```text
                        Zona padre: pi.com
                 (delegación: NS + registros de apoyo)
                               │
        ┌──────────────┬───────┴───────┬──────────────┐
        ▼              ▼               ▼              ▼
 valencia.pi.com  madrid.pi.com  sevilla.pi.com  bilbao.pi.com
                                       │
                 ┌─────────────────────┴─────────────────────┐
                 ▼                                           ▼
   ns1.sevilla.pi.com (PRIMARIO)        ns2.sevilla.pi.com (SECUNDARIO común)
   Ubuntu Server · BIND 9                 srv-oviedo · BIND 9
   10.3.10.60 (VLAN 310)   ── AXFR/NOTIFY ──►  192.168.1.100
                 ▲                                           ▲
                 └──────────── consultas dig / nslookup ─────┘
                               │
             Clientes de prueba (VLAN 310, 10.3.10.0/24)
             · Linux Mint virtual (VM 102)
             · Cliente físico direccion-sevilla-ALDA-CE
```

### 1.2. Direccionamiento

| Función | Equipo | Nombre DNS | Dirección IP |
|---|---|---|---|
| Primario autoritativo de `sevilla.pi.com` | Ubuntu Server (VM 101, `sevilla`) | `ns1.sevilla.pi.com` | `10.3.10.60/24` |
| Secundario común (4 zonas) | `srv-oviedo` | `ns2.sevilla.pi.com` | `192.168.1.100` |
| Cliente de pruebas 1 | Linux Mint virtual (VM 102) | — | Por DHCP (`10.3.10.0/24`) |
| Cliente de pruebas 2 | Cliente físico `direccion-sevilla-ALDA-CE` | — | `10.3.10.0/24` |
| Puerta de enlace | Switch Cisco 3560 (SVI VLAN 310) | `sw.sevilla.pi.com` | `10.3.10.1` |

| Sede | Zona propia | Primario | Secundario |
|---|---|---|---|
| Valencia | `valencia.pi.com` | `ns1.valencia.pi.com` | Oviedo (`192.168.1.100`) |
| Madrid | `madrid.pi.com` | `ns1.madrid.pi.com` (`10.2.10.10`) | Oviedo (`192.168.1.100`) |
| **Sevilla** | **`sevilla.pi.com`** | **`ns1.sevilla.pi.com` (`10.3.10.60`)** | **Oviedo (`192.168.1.100`)** |
| Bilbao | `bilbao.pi.com` | `ns1.bilbao.pi.com` | Oviedo (`192.168.1.100`) |

## 2. Tarea 1: Instalación del primario y delegación de la zona

### 2.1. Red del servidor DNS

Antes de instalar BIND dejamos la red del Ubuntu Server con una IP fija, `10.3.10.60/24`, y la puerta de enlace `10.3.10.1`. El servidor DNS tiene que tener siempre la misma IP, porque los registros NS y la configuración del secundario apuntan a ella.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-01-netplan-vm-sevilla.jpg" alt="Fichero netplan del Ubuntu Server con la IP 10.3.10.60/24 y la ruta por defecto por 10.3.10.1" width="560" /></p>

**Aquí lo que hemos hecho es editar el fichero de netplan de la VM 101 (desde la consola noVNC de Proxmox). La interfaz `enp0s18` tiene la dirección `10.3.10.60/24` y la ruta por defecto por `10.3.10.1`.**

> **Nota:** en la captura sigue `dhcp4: true`. Para un servidor DNS hay que poner `dhcp4: false`, para que no reciba además una IP del DHCP del Windows Server.

Aplicamos la configuración y comprobamos que llegamos a la puerta de enlace:

```bash
sudo netplan apply
ping 10.3.10.1
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-02-netplan-apply-ping-gateway.jpg" alt="netplan apply y ping a 10.3.10.1 con 0 % de pérdida" width="560" /></p>

**Aquí lo que hemos hecho es aplicar netplan y hacer `ping` a `10.3.10.1`: 2 paquetes enviados, 2 recibidos y 0 % de pérdida.**

### 2.2. Instalación de BIND 9

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-03-instalacion-bind9.jpg" alt="Instalación de bind9, bind9-utils y dnsutils con apt" width="560" /></p>

**Aquí lo que hemos hecho es instalar `bind9` (el servidor DNS), `bind9-utils` (herramientas como `named-checkconf` y `named-checkzone`) y `dnsutils` (`dig` y `nslookup`).**

### 2.3. Declaración de la zona en el primario

En `/etc/bind/named.conf.local` declaramos la zona `sevilla.pi.com` como **primaria**:

```conf
zone "sevilla.pi.com" {
    type primary;
    file "/etc/bind/db.sevilla.pi.com";
    allow-transfer { 192.168.1.100; };
    notify yes;
    also-notify { 192.168.1.100; };
};
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-04-named-conf-local-primario.jpg" alt="named.conf.local con la zona sevilla.pi.com de tipo primary" width="560" /></p>

**Aquí lo que hemos hecho es declarar la zona `sevilla.pi.com`:**

- **`type primary`:** este servidor tiene la copia original de la zona.
- **`file`:** fichero donde están los registros.
- **`allow-transfer { 192.168.1.100; }`:** solo el secundario de Oviedo puede pedir una copia completa de la zona (AXFR). Cualquier otro equipo recibe `Transfer failed`.
- **`notify yes` y `also-notify`:** cuando cambia la zona (y sube el número de serie), el primario avisa a Oviedo para que pida la copia nueva sin esperar al *refresh*.

### 2.4. Fichero de zona `db.sevilla.pi.com`

```dns
$TTL 3600
@   IN  SOA ns1.sevilla.pi.com. admin.sevilla.pi.com. (
        2026121101  ; Serial
        3600        ; Refresh
        900         ; Retry
        604800      ; Expire
        3600 )      ; TTL negativo

@           IN  NS      ns1.sevilla.pi.com.
@           IN  NS      ns2.sevilla.pi.com.

@           IN  MX  10  mail.sevilla.pi.com.

ns1         IN  A       10.3.10.60
ns2         IN  A       192.168.1.100

sw          IN  A       10.3.10.1
proxmox     IN  A       10.3.10.2
pc-cliente  IN  A       10.3.10.3
mail        IN  A       10.3.10.100
ws2025      IN  A       10.3.10.99

intranet    IN  CNAME   ns1.sevilla.pi.com.
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-06-zona-db-sevilla-pi-com.jpg" alt="Fichero de zona db.sevilla.pi.com con SOA, NS, MX, A y CNAME" width="560" /></p>

**Aquí lo que hemos hecho es crear el fichero de la zona:**

- **SOA:** el servidor principal es `ns1.sevilla.pi.com.` y el correo del responsable es `admin@sevilla.pi.com` (en el SOA la `@` se escribe como punto). El número de serie sigue el formato `AAAAMMDDnn` (`2026121101` = 11/12/2026, cambio 01).
- **Tiempos:** el secundario comprueba cada hora si hay cambios (*Refresh* 3600 s), reintenta cada 15 min si falla (*Retry* 900 s) y deja de responder por la zona si pasa una semana sin contactar con el primario (*Expire* 604800 s).
- **NS:** los dos servidores autoritativos, `ns1` (primario) y `ns2` (secundario de Oviedo), cada uno con su registro A.
- **MX, A y CNAME:** los registros de la sede, que se explican en la Tarea 2.

### 2.5. Comprobación de la sintaxis y arranque del servicio

```bash
sudo named-checkconf
sudo named-checkzone sevilla.pi.com /etc/bind/db.sevilla.pi.com
sudo systemctl restart named
sudo systemctl enable named
sudo systemctl status named
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-05-checkzone-restart-status-named.jpg" alt="named-checkzone con OK, reinicio y estado active (running) de named" width="560" /></p>

**Aquí lo que hemos hecho es comprobar la configuración antes de reiniciar. `named-checkconf` no muestra nada (no hay errores) y `named-checkzone` carga la zona con el serial `2026121101` y responde `OK`. Después reiniciamos `named`, lo dejamos activado al arrancar y comprobamos que está `active (running)`.**

> Los mensajes `FORMERR resolving './...'` y `network unreachable` del log son del propio BIND intentando contactar con los servidores raíz (*resolver priming*). No afectan a nuestra zona, porque el servidor responde con autoridad sin necesidad de Internet.

### 2.6. Delegación desde la zona padre `pi.com`

Para que un resolutor que no conoce nuestra zona pueda llegar a ella, la zona padre `pi.com` tiene que **delegar** `sevilla.pi.com` en nuestros servidores. Pasamos al responsable de la zona padre los registros NS y los registros A de apoyo (*glue records*), que son necesarios porque los nombres de los servidores están dentro de la propia zona delegada:

```dns
; En la zona padre pi.com (db.pi.com)
sevilla       IN  NS  ns1.sevilla.pi.com.
sevilla       IN  NS  ns2.sevilla.pi.com.
ns1.sevilla   IN  A   10.3.10.60
ns2.sevilla   IN  A   192.168.1.100
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-07-registros-delegacion-zona-padre.jpg" alt="Registros NS y A de apoyo para delegar sevilla.pi.com desde pi.com" width="560" /></p>

**Aquí lo que hemos hecho es preparar los registros de delegación. Sin los registros A de apoyo, el resolutor sabría que los servidores se llaman `ns1.sevilla.pi.com` y `ns2.sevilla.pi.com`, pero no podría averiguar su IP, porque para eso tendría que preguntar precisamente a esos servidores.**

> **Importante:** estos registros van en la zona **padre** (`pi.com`), no en nuestro `db.sevilla.pi.com`. Al principio los copiamos también en nuestro fichero de zona, y eso provocó un error de carga (ver incidencia 2).

Comprobación de la delegación:

```bash
# Consulta a la zona padre: debe devolver los NS de sevilla.pi.com (sección AUTHORITY)
dig @<IP del servidor de pi.com> sevilla.pi.com NS +norec
# Resolución completa desde un cliente a través del resolutor de pruebas
dig @<IP del resolutor> ws2025.sevilla.pi.com
```

> **Pendiente:** capturas de la consulta a la zona padre (con la sección *AUTHORITY* y los registros de apoyo en *ADDITIONAL*) y de la resolución final desde un cliente a través del resolutor. Anotar aquí la IP del servidor de `pi.com` y del resolutor de pruebas.

## 3. Tarea 2: Publicación de los registros de la sede

### 3.1. Registros de la zona

| Nombre | Tipo | Valor | Uso |
|---|---|---|---|
| `sevilla.pi.com` | NS | `ns1.sevilla.pi.com.` | Primario |
| `sevilla.pi.com` | NS | `ns2.sevilla.pi.com.` | Secundario común (Oviedo) |
| `sevilla.pi.com` | MX 10 | `mail.sevilla.pi.com.` | Servidor de correo de la zona |
| `ns1.sevilla.pi.com` | A | `10.3.10.60` | Ubuntu Server (DNS primario) |
| `ns2.sevilla.pi.com` | A | `192.168.1.100` | `srv-oviedo` (DNS secundario) |
| `sw.sevilla.pi.com` | A | `10.3.10.1` | Switch Cisco 3560 (SVI VLAN 310) |
| `proxmox.sevilla.pi.com` | A | `10.3.10.2` | Servidor Proxmox |
| `pc-cliente.sevilla.pi.com` | A | `10.3.10.3` | Ordenador cliente |
| `mail.sevilla.pi.com` | A | `10.3.10.100` | Servidor de correo |
| `ws2025.sevilla.pi.com` | A | `10.3.10.99` | Windows Server 2025 |
| `intranet.sevilla.pi.com` | CNAME | `ns1.sevilla.pi.com.` | Alias de la intranet en el DNS principal |

> **Atención:** el Windows Server 2025 tiene la IP `10.3.10.100` (Práctica 4 y 5) y el enunciado pide que el MX apunte a una IP acabada en `10.99`. En la zona están al revés: `mail` → `10.3.10.100` y `ws2025` → `10.3.10.99`. Hay que cambiarlo a `mail` → `10.3.10.99` y `ws2025` → `10.3.10.100`, subir el serial y repetir las pruebas.

### 3.2. Pruebas desde el cliente Linux Mint virtual

Instalamos `dnsutils` en el cliente (VM 102) y consultamos directamente al primario con `dig @10.3.10.60` y `nslookup <nombre> 10.3.10.60`.

**Registro A de `ws2025`:**

```bash
dig @10.3.10.60 ws2025.sevilla.pi.com A
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-08-dig-ws2025.jpg" alt="dig a ws2025.sevilla.pi.com con respuesta 10.3.10.99 y flag aa" width="560" /></p>

**Aquí lo que hemos hecho es consultar el registro A de `ws2025`. La respuesta es `NOERROR`, con `10.3.10.99`, y en *flags* aparece `aa` (*authoritative answer*): el servidor `10.3.10.60` responde con autoridad porque la zona es suya. El aviso `recursion requested but not available` es normal: el primario solo responde por su zona y no hace consultas recursivas.**

**Nombre que no existe:**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-09-dig-nombre-inexistente-nxdomain.jpg" alt="dig a promox.sevilla.pi.com con respuesta NXDOMAIN y el SOA en AUTHORITY" width="560" /></p>

**Aquí lo que hemos hecho es consultar `promox.sevilla.pi.com` (escrito mal, sin la `x` de `proxmox`). El servidor responde `NXDOMAIN` con autoridad (`aa`) y devuelve el SOA de la zona en la sección *AUTHORITY*. Esto demuestra que el servidor distingue entre un nombre de la zona y uno que no existe.**

**Alias `intranet` (CNAME):**

```bash
dig @10.3.10.60 intranet.sevilla.pi.com A
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-10-dig-intranet-cname.jpg" alt="dig a intranet.sevilla.pi.com con el CNAME a ns1.sevilla.pi.com" width="560" /></p>

**Aquí lo que hemos hecho es consultar `intranet`. La respuesta tiene dos registros: el `CNAME` que apunta a `ns1.sevilla.pi.com.` y el registro A de `ns1`, que el servidor añade solo porque también es de su zona.**

> **Nota:** en esta captura el A de `ns1` es `10.3.10.110`, que no es la IP del primario (`10.3.10.60`). En ese momento `named` todavía tenía cargada una versión anterior de la zona. Hay que repetir esta consulta con la zona final para que devuelva `10.3.10.60`.

**Registro A de `mail`, `nslookup` y registro MX:**

```bash
dig @10.3.10.60 mail.sevilla.pi.com A
nslookup ws2025.sevilla.pi.com 10.3.10.60
nslookup -type=MX sevilla.pi.com 10.3.10.60
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-11-dig-mail-nslookup-mx.jpg" alt="dig a mail.sevilla.pi.com, nslookup de ws2025 y del registro MX" width="560" /></p>

**Aquí lo que hemos hecho es comprobar el registro A de `mail` (`10.3.10.100`), repetir la consulta de `ws2025` con `nslookup` (`10.3.10.99`) y consultar el MX de la zona: `mail exchanger = 10 mail.sevilla.pi.com.`. En las tres consultas el servidor que responde es `10.3.10.60#53`.**

### 3.3. Prueba desde el cliente físico

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-12-cliente-fisico-dig-ws2025.jpg" alt="Cliente físico: dig a 10.3.10.110 sin respuesta y dig a 10.3.10.60 con respuesta" width="460" /></p>

**Aquí lo que hemos hecho es repetir la consulta desde el cliente físico (`direccion-sevilla-ALDA-CE`). La primera prueba, `dig @10.3.10.110`, falla con `host unreachable` porque esa IP no es la del primario. Con `dig @10.3.10.60` la respuesta es correcta: `ws2025.sevilla.pi.com` → `10.3.10.99`, con el flag `aa`.**

### 3.4. Tabla de verificación de registros

| Cliente | Servidor consultado | Herramienta | Nombre consultado | Tipo | Valor esperado | Valor obtenido | Resultado |
|---|---|---|---|---|---|---|---|
| Mint virtual | `10.3.10.60` | `dig` | `ws2025.sevilla.pi.com` | A | `10.3.10.99` | `10.3.10.99` (aa) | ✅ |
| Mint virtual | `10.3.10.60` | `dig` | `promox.sevilla.pi.com` | A | No existe | `NXDOMAIN` (aa) | ✅ |
| Mint virtual | `10.3.10.60` | `dig` | `intranet.sevilla.pi.com` | CNAME | `ns1.sevilla.pi.com.` → `10.3.10.60` | `ns1.sevilla.pi.com.` → `10.3.10.110` | ⚠️ Repetir |
| Mint virtual | `10.3.10.60` | `dig` | `mail.sevilla.pi.com` | A | `10.3.10.100` | `10.3.10.100` (aa) | ✅ |
| Mint virtual | `10.3.10.60` | `nslookup` | `ws2025.sevilla.pi.com` | A | `10.3.10.99` | `10.3.10.99` | ✅ |
| Mint virtual | `10.3.10.60` | `nslookup` | `sevilla.pi.com` | MX | `10 mail.sevilla.pi.com.` | `10 mail.sevilla.pi.com.` | ✅ |
| Cliente físico | `10.3.10.60` | `dig` | `ws2025.sevilla.pi.com` | A | `10.3.10.99` | `10.3.10.99` (aa) | ✅ |
| Cliente físico | `10.3.10.110` | `dig` | `ws2025.sevilla.pi.com` | A | — | `host unreachable` | ❌ IP incorrecta |

## 4. Tarea 3: Transferencia al secundario común y verificación

### 4.1. Preparación de la transferencia

**Restricción en el primario.** La transferencia solo se permite al secundario de Oviedo con `allow-transfer { 192.168.1.100; };` (apartado 2.3). Con `notify yes` y `also-notify` el primario avisa al secundario cada vez que sube el serial.

**Conectividad entre servidores.** Antes de configurar el secundario comprobamos que desde la red de la sede se llega a `192.168.1.100`. Para ello, en el switch se añadió la ruta hacia la red de Oviedo (`192.168.1.0/24`) por el enlace `172.16.3.0/30`:

```text
interface gi0/48
 description ENLACE-OVIEDO
 no switchport
 ip address 172.16.3.2 255.255.255.252
 no shutdown
exit
ip route 192.168.1.0 255.255.255.0 172.16.3.1
end
copy running-config startup-config
ping 172.16.3.1
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-13-conectividad-oviedo-ping-ruta.jpg" alt="Ping a 192.168.1.100 con 0 % de pérdida y ruta estática hacia 192.168.1.0/24 en el switch" width="560" /></p>

**Aquí lo que hemos hecho es comprobar la conectividad con el servidor de Oviedo: `ping 192.168.1.100` con 3 paquetes enviados y 3 recibidos (0 % de pérdida). En la ventana de PuTTY se ve la configuración del enlace hacia Oviedo (`172.16.3.2/30`), la ruta estática `ip route 192.168.1.0 255.255.255.0 172.16.3.1`, el guardado con `copy running-config startup-config` y el `ping 172.16.3.1` con un 100 % de éxito (5/5).**

> **Nota:** en la captura el prompt del switch es `SW-BIL-3560`. En la Práctica 5 el puerto `Gi0/48` del switch de Sevilla ya tenía la IP `172.16.3.2`. Hay que confirmar en qué switch se aplicó esta ruta y, si fue en el de otra sede, añadir la captura de nuestro switch.

**Alta de la zona en el secundario.** La persona responsable de `srv-oviedo` añadió nuestra zona en su `/etc/bind/named.conf.local` como **secundaria**, junto con las de las otras sedes:

```conf
//------------Sevilla--------------------
zone "sevilla.pi.com" {
    type secondary;
    primaries { 10.3.10.60; };
    file "/var/cache/bind/db.sevilla.pi.com";
};
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-14-oviedo-secundario-ip-incorrecta.jpg" alt="named.conf.local de srv-oviedo con la zona de Sevilla apuntando a 10.3.10.110" width="520" /></p>

**Aquí lo que hemos hecho es revisar la configuración del secundario. Al principio la zona de Sevilla tenía `primaries { 10.3.10.110; };`, que no es la IP de nuestro primario, así que el secundario no podía pedir la copia de la zona.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-15-oviedo-secundario-corregido.jpg" alt="named.conf.local de srv-oviedo con la zona de Sevilla apuntando a 10.3.10.60" width="520" /></p>

**Aquí lo que hemos hecho es corregir la IP del primario a `10.3.10.60`. El fichero se guarda en `/var/cache/bind/` porque es una copia que escribe el propio BIND (el usuario `bind` no tiene permiso de escritura en `/etc/bind/`).**

### 4.2. Comprobación de la copia y de la actualización

**Cambio en la zona.** Modificamos el fichero de zona del primario y subimos el número de serie de `2026121101` a `2026121102`, porque el secundario solo pide la zona de nuevo si el serial del primario es **mayor** que el suyo.

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-17-checkzone-errores-y-ok.jpg" alt="named-checkzone con errores de NS sin registro A y después loaded serial 2026121102 OK" width="560" /></p>

**Aquí lo que hemos hecho es validar la zona después del cambio. Los primeros intentos fallan (ver incidencia 2) y, una vez corregido, `named-checkzone` carga la zona con el serial `2026121102` y responde `OK`.**

Para que el cambio se aplique y se notifique al secundario:

```bash
sudo rndc reload sevilla.pi.com
# Serial en el primario y en el secundario
dig @10.3.10.60 sevilla.pi.com SOA +short
dig @192.168.1.100 sevilla.pi.com SOA +norec
# Valor del registro modificado en los dos servidores
dig @10.3.10.60 <registro modificado>.sevilla.pi.com +short
dig @192.168.1.100 <registro modificado>.sevilla.pi.com +short
```

> **Pendiente:** capturas del SOA consultado **directamente** al primario y al secundario **antes** del cambio (mismo serial inicial y flag `aa` en el secundario) y **después** del cambio (los dos con el serial nuevo y el valor actualizado). En el log del secundario (`journalctl -u named` en `srv-oviedo`) debería aparecer `transfer of 'sevilla.pi.com/IN' from 10.3.10.60#53: Transfer completed`.

### 4.3. Validación de las cuatro zonas en el secundario

Desde el cliente físico consultamos directamente al secundario el SOA de cada zona:

```bash
dig @192.168.1.100 valencia.pi.com SOA +short
dig @192.168.1.100 bilbao.pi.com SOA +short
dig @192.168.1.100 sevilla.pi.com SOA +short
dig @192.168.1.100 madrid.pi.com SOA +short
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-19-secundario-soa-cuatro-zonas.jpg" alt="SOA de las cuatro zonas consultado al secundario 192.168.1.100" width="620" /></p>

**Aquí lo que hemos hecho es comprobar que el secundario de Oviedo tiene las cuatro zonas: responde el SOA de `valencia.pi.com`, `bilbao.pi.com`, `sevilla.pi.com` y `madrid.pi.com`, cada una con el servidor `ns1` de su sede y su número de serie.**

**Tabla conjunta de validación:**

| Zona | Serie en el primario | Serie en el secundario | Registro comprobado y resultado |
|---|---|---|---|
| `valencia.pi.com` | *Pendiente (grupo Valencia)* | `2026121105` | *Pendiente* |
| `madrid.pi.com` | *Pendiente (grupo Madrid)* | `2026121102` | *Pendiente* |
| `sevilla.pi.com` | *Pendiente de captura* | `2026121105` | `ws2025.sevilla.pi.com` → `10.3.10.99` (aa) ✅ |
| `bilbao.pi.com` | *Pendiente (grupo Bilbao)* | `2026121102` | *Pendiente* |

> **Nota:** el último serial de Sevilla que tenemos capturado en el primario es `2026121102`, pero el secundario devuelve `2026121105`, así que la zona se volvió a cambiar después sin guardar la captura. Hay que consultar el SOA del primario y del secundario a la vez para completar la tabla.

### 4.4. Disponibilidad con el primario parado

En la ventana de pruebas acordada paramos el servicio DNS del primario:

```bash
sudo systemctl stop named
sudo systemctl status named
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-20-primario-parado.jpg" alt="systemctl status named con el servicio inactive (dead)" width="520" /></p>

**Aquí lo que hemos hecho es parar `named` en el primario. El estado es `inactive (dead)` y en el log se ve `shutting down`, `exiting` y `Stopped named.service`.**

Con el primario parado consultamos al secundario sin recursión (`+norec`), para que la respuesta salga de su copia de la zona:

```bash
dig @192.168.1.100 ws2025.sevilla.pi.com +norec
```

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-21-secundario-responde-primario-parado.jpg" alt="Con el primario parado, el secundario 192.168.1.100 responde ws2025 con flag aa" width="560" /></p>

**Aquí lo que hemos hecho es comprobar que, con el primario parado, el secundario de Oviedo sigue respondiendo por nuestra zona: `NOERROR`, flags `qr aa`, respuesta `ws2025.sevilla.pi.com` → `10.3.10.99`, los dos NS en *AUTHORITY* y sus IP en *ADDITIONAL*. El servidor que responde es `192.168.1.100#53`.**

> **Nota:** la primera consulta de la captura se hizo a `10.3.10.110`, que no es nuestro primario. Para demostrar bien que el primario está caído hay que repetirla con `dig @10.3.10.60 ws2025.sevilla.pi.com` (tiene que dar `connection refused` o `timed out`).

**Restablecimiento del servicio:**

```bash
sudo systemctl start named
sudo systemctl status named
dig @10.3.10.60 ws2025.sevilla.pi.com
```

> **Pendiente:** captura del arranque de `named` y de la consulta al primario respondiendo otra vez con `aa`.

## 5. Incidencias de la práctica 6

| Nº | Incidencia | Causa | Solución |
|---|---|---|---|
| 1 | El secundario de Oviedo no conseguía la zona de Sevilla | En su `named.conf.local` la zona tenía `primaries { 10.3.10.110; };` | Cambiarlo por la IP real del primario, `10.3.10.60` (apartado 4.1) |
| 2 | `named-checkzone`: `NS 'ns1.sevilla.pi.com' has no address records (A or AAAA)` y `zone not loaded due to errors` | Se copiaron en `db.sevilla.pi.com` los registros de la delegación (`ns1.sevilla`, `ns2.sevilla`) y después `ns1.sevilla.pi.com` **sin punto final**. Dentro de la zona, un nombre sin punto final se completa con el origen, así que quedaba `ns1.sevilla.sevilla.pi.com` y `ns1.sevilla.pi.com` no tenía registro A | En nuestro fichero de zona escribir `ns1` y `ns2` (relativos) o `ns1.sevilla.pi.com.` con punto final. Los registros `sevilla IN NS` y `ns1.sevilla IN A` van solo en la zona padre `pi.com` |
| 3 | En `named.conf.local` del primario se añadió también la zona `sevilla.pi.com` como `secondary` | Se copió el bloque que corresponde al servidor de Oviedo | Ese bloque solo va en `srv-oviedo`. En el primario la zona tiene que estar una única vez, como `primary` (si se repite, `named-checkconf` da error de zona duplicada) |
| 4 | Pruebas a `10.3.10.110` con `host unreachable` / `timed out` | La guía de la práctica usaba otra IP para el primario | Usar siempre `10.3.10.60`, que es la IP del servidor DNS |
| 5 | La consulta de `intranet` devolvía `ns1` → `10.3.10.110` | `named` tenía cargada una versión anterior de la zona | Recargar la zona con `sudo rndc reload sevilla.pi.com` y repetir la prueba |

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-16-zona-serial-02-error-nombres.jpg" alt="Fichero de zona con ns1.sevilla.pi.com sin punto final (incidencia 2)" width="480" /></p>

**Aquí se ve la incidencia 2: el serial ya es `2026121102`, pero los nombres `ns1.sevilla.pi.com` y `ns2.sevilla.pi.com` no tienen punto final, por eso BIND los convierte en `ns1.sevilla.pi.com.sevilla.pi.com`.**

<p align="center"><img src="https://raw.githubusercontent.com/AliChan-ai/Grupo-Sevilla/main/Documentacion/imagenes/p6-18-incidencia-zona-duplicada.jpg" alt="named.conf.local del primario con la zona sevilla.pi.com duplicada como secondary (incidencia 3)" width="480" /></p>

**Aquí se ve la incidencia 3: el bloque `type secondary` de abajo es la configuración del servidor de Oviedo y no debe estar en el primario.**

> **Pendiente:** captura de `cat /etc/bind/named.conf.local` y `sudo named-checkconf` en el primario con la configuración final (una sola zona `primary`) y del fichero `db.sevilla.pi.com` final.




---


<div align="center">

**Grupo Sevilla · Proyecto intermodular · 2.º ASIX · Curso 2026–2027**

</div>
