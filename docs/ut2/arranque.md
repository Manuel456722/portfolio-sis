# 2.1 Elementos funcionales y arranque del sistema

Antes de instalar un sistema operativo hay que saber qué piezas tiene el equipo y cómo pasa el control del botón de encendido al escritorio.

## 1. Elementos funcionales de un sistema informático

| Subsistema | Qué incluye | Para qué sirve |
|---|---|---|
| Hardware | CPU (x86_64 o ARM64), RAM, almacenamiento (SSD, NVMe, HDD), buses y E/S (PCIe, USB, SATA) | Ejecutar instrucciones y guardar datos |
| Firmware | UEFI o BIOS heredada, Secure Boot, TPM | Inicializar el hardware y ceder el arranque al disco |
| Software | Sistema operativo, controladores (drivers) y aplicaciones | Gestionar los recursos y dar servicio al usuario |
| Componente humano | Usuarios, técnicos y documentación | Usar y mantener el sistema de forma segura y reproducible |

La arquitectura de la CPU decide qué sistemas se pueden instalar: una ISO `amd64` solo funciona en procesadores x86_64.

## 2. El proceso de arranque

```text
1. Encendido y POST ──► 2. Firmware (UEFI/BIOS) ──► 3. Gestor de arranque ──► 4. Núcleo en RAM ──► 5. Servicios y sesión
   comprueba el HW        busca el cargador          GRUB 2 / BOOTMGR          kernel + initramfs     systemd (PID 1)
```

1. **POST:** el firmware comprueba CPU, RAM, vídeo y discos.
2. **Firmware:** sigue el orden de arranque y, con Secure Boot, verifica la firma del cargador.
3. **Gestor de arranque:** muestra el menú si hay varios sistemas y carga el núcleo.
4. **Núcleo:** en Linux se carga el kernel junto a `initramfs`, que trae los módulos para montar la raíz.
5. **Servicios:** el primer proceso (`systemd`, PID 1 en la mayoría de distribuciones) arranca la red y la pantalla de inicio de sesión.

## 3. MBR frente a GPT

| Característica | MBR | GPT |
|---|---|---|
| Firmware | BIOS (o UEFI en modo Legacy/CSM) | UEFI nativo |
| Tamaño máximo de disco | 2 TiB | Sin límite práctico |
| Particiones | 4 primarias (o 3 + 1 extendida con lógicas) | 128 por defecto |
| Cargador | En el primer sector del disco (512 bytes) | Ficheros `.efi` en la partición ESP (FAT32) |
| Respaldo | No; si se corrompe la tabla se pierde el arranque | Copia de la tabla al final del disco, comprobada con CRC32 |

> [!NOTE]
> En mi instalación de Lubuntu dejé EFI desactivado, así que la MV arrancó en modo **BIOS** y el instalador puso GRUB en el **MBR** de `/dev/sda`. Para un equipo actual lo recomendado es **UEFI + GPT**.

## 4. Nombres de discos en Linux

| Tipo de disco | Disco | Particiones |
|---|---|---|
| SATA, SAS, USB | `/dev/sda`, `/dev/sdb` | `/dev/sda1`, `/dev/sda2` |
| NVMe | `/dev/nvme0n1` | `/dev/nvme0n1p1` (la `p` separa el número de partición) |
| Virtual paravirtualizado (KVM / Proxmox) | `/dev/vda` | `/dev/vda1` |

En `nvme0n1p1`: `nvme0` es la controladora, `n1` el espacio de nombres y `p1` la partición.

## 5. Gestores de arranque

| Gestor | Qué arranca | Configuración |
|---|---|---|
| Windows Boot Manager | Solo Windows | Base de datos BCD, con `bcdedit` |
| GRUB 2 | Linux, BSD y arranque dual con Windows | `/etc/default/grub`; después `sudo update-grub` (no se edita `grub.cfg` a mano) |

## 6. Comprobarlo en Linux

```bash
[ -d /sys/firmware/efi ] && echo "Arranque UEFI" || echo "Arranque BIOS"
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS   # discos, particiones y puntos de montaje
sudo parted -l                          # tabla de particiones: msdos (MBR) o gpt
systemd-analyze                         # cuánto tarda cada fase del arranque
```

> [!WARNING]
> Si cambias algo en `/etc/default/grub` (por ejemplo `GRUB_TIMEOUT`), los cambios no se aplican hasta ejecutar `sudo update-grub`.
