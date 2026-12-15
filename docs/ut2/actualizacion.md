# 2.6 Gestión de software, actualización y recuperación

Un sistema seguro se mantiene al día con software de fuentes verificadas y tiene preparado un plan para volver atrás si algo falla.

## 1. Paquetes y actualización en GNU/Linux

En Linux el sistema y las aplicaciones se actualizan juntos desde **repositorios firmados**. Ubuntu los divide en Main, Restricted, Universe y Multiverse; Debian en main, contrib, non-free-firmware y non-free.

| Operación | Debian / Ubuntu / Lubuntu (APT) | Fedora / RHEL (DNF) | Arch / CachyOS (Pacman) |
|---|---|---|---|
| Actualizar todo | `sudo apt update && sudo apt full-upgrade` | `sudo dnf upgrade --refresh` | `sudo pacman -Syu` |
| Buscar | `apt search <término>` | `dnf search <término>` | `pacman -Ss <término>` |
| Ver información | `apt show <paquete>` | `dnf info <paquete>` | `pacman -Si <paquete>` |
| Instalar | `sudo apt install <paquete>` | `sudo dnf install <paquete>` | `sudo pacman -S <paquete>` |
| Desinstalar con su configuración | `sudo apt purge <paquete> && sudo apt autoremove` | `sudo dnf remove <paquete>` | `sudo pacman -Rns <paquete>` |

### Paquetes universales

| Formato | Cómo funciona |
|---|---|
| Flatpak (Flathub) | Aplicaciones aisladas (*sandbox*) que funcionan en cualquier distribución |
| Snap | Paquetes de Canonical, incluidos de serie en Ubuntu |
| AppImage | Un único fichero portable: se le da permiso de ejecución y se abre |

```bash
# Actualizar el sistema y añadir una aplicación con Flatpak
sudo apt update && sudo apt upgrade -y
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.obsproject.Studio
flatpak update -y

# AppImage
chmod +x aplicacion.AppImage && ./aplicacion.AppImage
```

> [!NOTE]
> En servidores, el paquete `unattended-upgrades` instala solo los parches de seguridad. Si se actualiza el kernel, el nuevo no se usa hasta reiniciar, así que conviene hacerlo en una ventana de mantenimiento.

## 2. Copias de seguridad: regla 3-2-1

**3** copias de los datos, en **2** soportes distintos y **1** de ellas fuera del lugar de trabajo.

| Tipo | Qué protege | Herramientas en Linux |
|---|---|---|
| Copia de archivos | Documentos y datos del usuario | `rsync`, `restic`, Borg |
| Instantánea del sistema | Estado del sistema, configuración y drivers, sin tocar los documentos | **Timeshift**; instantáneas de VirtualBox o Proxmox |
| Imagen de disco | Disco completo (tabla, arranque y particiones) | Clonezilla, Rescuezilla |

> [!IMPORTANT]
> Una instantánea **no es una copia de seguridad**: se guarda en el mismo almacenamiento que la MV. Si el disco se rompe o se borra la MV, las instantáneas se pierden con ella.

```bash
# Timeshift desde la terminal
sudo timeshift --create --comments "Antes de actualizar"
sudo timeshift --list
sudo timeshift --restore
```

## 3. Recuperación en GNU/Linux

| Problema | Solución |
|---|---|
| Una actualización del kernel impide arrancar | En GRUB, *Opciones avanzadas* → arrancar el kernel anterior |
| Hace falta una consola de administrador | GRUB → *recovery mode* (`systemd.unit=rescue.target`) |
| Sistema de archivos dañado | Arrancar desde un USB Live y revisar la partición **sin montar** con `fsck` |
| GRUB borrado o roto | Desde el USB Live, montar la raíz, entrar con `chroot` y reinstalar GRUB |

```bash
# Desde un USB Live. Ejemplo para mi MV en BIOS/MBR con la raíz en /dev/sda1
sudo fsck -f /dev/sda1                     # revisar el sistema de archivos (desmontado)
sudo mount /dev/sda1 /mnt
for d in dev proc sys; do sudo mount --bind /$d /mnt/$d; done
sudo chroot /mnt
grub-install /dev/sda                      # reinstalar GRUB en el MBR del disco
update-grub
exit
```

> [!WARNING]
> Nunca ejecutes `fsck` sobre una partición montada: puede dañar aún más el sistema de archivos.

## 4. Instantáneas en VirtualBox

En la práctica es la forma más rápida de volver atrás: *Máquina → Instantáneas → Tomar*, y si algo falla, *Restaurar*. Durante la instalación de Lubuntu tomé instantáneas en varios pasos para no tener que repetirla entera.
