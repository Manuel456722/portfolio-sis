# Instalación de Lubuntu 24.04 LTS en VirtualBox

- **Autor:** Manuel Arellano Román | **Fecha:** [fecha de la instalación]
- **Objetivo:** instalar Lubuntu 24.04 LTS (escritorio ligero LXQt basado en Ubuntu) en una máquina virtual para practicar la instalación de un sistema GNU/Linux.
- **Entorno:** Oracle VirtualBox sobre Windows — 1 vCPU, 2500 MB de RAM, firmware BIOS (EFI desactivado), disco VDI de 45 GB.
- **Medio ISO:** `lubuntu-24.04-desktop-amd64.iso` — `SHA-256: [pendiente de comprobar]`

## 1. Resumen de la configuración

| Recurso | Configuración aplicada |
|---|---|
| Máquina virtual | `SI-UT2-LINUX`, guardada en `C:\VIRTUALBOX\VM` |
| CPU y memoria | 1 vCPU, 2500 MB de RAM |
| Firmware | BIOS (casilla *Use EFI* desmarcada) |
| Disco | VDI de 45 GB con reserva dinámica (crece según se usa) |
| Tabla y particiones | Disco completo (*Erase disk*): una partición `ext4` de 45 GB para `/` y memoria de intercambio en fichero (*Swap to file*). Gestor de arranque GRUB en el MBR de `/dev/sda` |
| Red | Adaptador 1 en **NAT** (Intel PRO/1000 MT Desktop), IP por DHCP |
| Audio | Deshabilitado (no se necesita en la práctica) |
| Software | Instalación **mínima** (solo el escritorio) |
| Usuario y equipo | Usuario `admin` (administrador, grupo `sudo`), nombre de equipo `admin-virtualbox` |

> [!WARNING]
> En esta documentación no se escribe ninguna contraseña. Solo se indica el usuario y su rol.

## 2. Procedimiento

### Paso 1. Crear la máquina virtual

En VirtualBox: **Nueva** → nombre de la MV, carpeta donde se guarda y la imagen ISO de Lubuntu.

![Nombre de la máquina virtual, carpeta e imagen ISO](../img/ut2/01-mv-nombre-so.png)

### Paso 2. Desactivar la instalación desatendida

Dejo **sin marcar** *Proceed with Unattended Installation* para hacer la instalación a mano y ver cada pantalla del instalador. Por eso los datos de esta sección (usuario `vboxuser`, *Host Name*…) no se usan.

![Opciones de instalación desatendida sin usar](../img/ut2/02-instalacion-desatendida.png)

### Paso 3. Hardware virtual

| Parámetro | Valor | Motivo |
|---|---|---|
| Memoria base | 2500 MB | Suficiente para un escritorio ligero como LXQt |
| CPU | 1 | Lubuntu funciona con 1 núcleo; con 2 la instalación va más rápida |
| EFI | Desactivado | Arranque en modo BIOS |

![Memoria, CPU y EFI](../img/ut2/03-hardware-virtual.png)

### Paso 4. Disco duro virtual

Creo un disco nuevo **VDI de 45 GB** sin *Reservar completamente*, así el fichero `.vdi` ocupa solo lo que se va usando.

![Disco virtual VDI de 45 GB](../img/ut2/04-disco-virtual.png)

### Paso 5. Ajustes antes de arrancar

En **Configuración** de la MV: desactivo el audio y dejo la red en **NAT**, que da salida a Internet a través del equipo anfitrión sin exponer la MV a la red local.

![Audio deshabilitado y red en NAT](../img/ut2/05-audio-red.png)

### Paso 6. Instalador de Lubuntu: modo de instalación

Arranco la MV desde la ISO y abro el instalador (Calamares). Tras *Welcome*, *Location* y *Keyboard*, elijo **Minimal Installation**: solo el escritorio, sin ofimática ni multimedia, para ahorrar tiempo y espacio en una MV de prácticas.

![Instalación mínima](../img/ut2/06-modo-instalacion.png)

### Paso 7. Particiones

Elijo **Erase disk** sobre el disco de 45 GB (`/dev/sda`), con **Swap to file** y sistema de archivos **ext4**. El instalador crea una sola partición y coloca el gestor de arranque en el MBR del disco.

![Particionado automático con ext4 y swap en fichero](../img/ut2/07-particiones.png)

> [!NOTE]
> *Erase disk* borra todo el disco seleccionado. En una MV no hay riesgo porque el disco es nuevo, pero en un equipo real hay que hacer copia de seguridad antes.

### Paso 8. Usuario y nombre del equipo

Creo el usuario `admin` y el equipo `admin-virtualbox`, con inicio de sesión automático.

![Usuario, nombre del equipo e inicio de sesión automático](../img/ut2/08-usuarios.png)

> [!CAUTION]
> El inicio de sesión automático es cómodo en una MV de prácticas, pero en un equipo real hay que desactivarlo: cualquiera que lo encienda entraría sin contraseña.

### Paso 9. Resumen, instalación y primer arranque

En *Summary* reviso los cambios, pulso **Install** y, al terminar (*Finish*), reinicio la máquina y retiro la ISO de la unidad óptica virtual para arrancar desde el disco.

<!-- CAPTURA: pantalla Finish y escritorio de Lubuntu tras arrancar sin la ISO
![Lubuntu arrancado desde el disco](../img/ut2/09-primer-arranque.png)
-->

### Paso 10. Puesta en marcha

Primera actualización del sistema:

```bash
sudo apt update && sudo apt full-upgrade -y
```

Comprobación del sistema instalado:

```bash
hostnamectl          # nombre del equipo, versión de Lubuntu y kernel
lsblk -f             # discos, particiones y sistemas de archivos
sudo parted -l       # tipo de tabla de particiones (msdos = MBR, gpt = GPT)
df -h /              # espacio usado y libre en la raíz
swapon --show        # memoria de intercambio (fichero /swapfile)
ip a                 # dirección IP asignada por la red NAT
ping -c 3 ubuntu.com # conexión a Internet y resolución DNS
```

<!-- CAPTURA: salida de los comandos de comprobación
![Comprobación del sistema](../img/ut2/10-comprobacion.png)
-->

## 3. Actualización y recuperación

| Mecanismo | Qué protege | Cómo se usa |
|---|---|---|
| Instantáneas de VirtualBox | Estado completo de la MV | *Máquina → Tomar instantánea* antes de cambios; *Restaurar* si algo falla |
| `apt` | Sistema y aplicaciones | `sudo apt update && sudo apt full-upgrade` |
| Menú de GRUB | Arranque | *Opciones avanzadas* → kernel anterior o *recovery mode* |

Durante la instalación tomé instantáneas en varios pasos (*Installation mode*, *Partitions*, *Users*), como se ve en el título de las ventanas, para poder volver atrás sin repetir toda la instalación.

## 4. Incidencias

- **VirtualBox identificó mal la distribución.** Al elegir la ISO de Lubuntu, propuso *Arch Linux (64-bit)*. Lo correcto es **Ubuntu (64-bit)**, porque Lubuntu es un derivado de Ubuntu. Solución: *Configuración → General → Básico → Versión: Ubuntu (64-bit)*.

## 5. Verificación final

- [ ] La ISO se ha comprobado con su SHA-256 oficial.
- [ ] El sistema arranca desde el disco con la ISO retirada.
- [ ] Red e Internet funcionan (`ip a`, `ping`).
- [ ] Sistema actualizado con `apt`.
- [ ] Guest Additions instaladas (pantalla ajustable y portapapeles compartido).
- [x] Instantáneas creadas durante la instalación.
