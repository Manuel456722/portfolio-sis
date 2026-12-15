# 2.5 Planificación, medios e instalación de un SO

Una instalación bien hecha empieza antes de arrancar el instalador: hay que planificar, conseguir la imagen correcta y comprobar que no está dañada.

```text
1. Planificar ──► 2. Obtener la ISO ──► 3. Preparar el medio ──► 4. Instalar y particionar ──► 5. Puesta en marcha
 (HCL, recursos,     (web oficial +       (USB o ISO en la MV,     (asistente, usuarios)         (red, drivers,
  copia previa)       SHA-256)             UEFI/GPT)                                              actualizaciones)
```

## 1. Planificación

| Punto | Qué compruebo |
|---|---|
| Compatibilidad | Notas de la versión y lista de hardware compatible (HCL) |
| Recursos | CPU, RAM y disco por encima de los recomendados, con margen |
| Copia de seguridad | Antes de tocar particiones en un equipo real |
| Arranque | UEFI + GPT; en arranque dual, **primero Windows y después Linux**, para que GRUB detecte a Windows |
| Red | Nombre del equipo y si usa DHCP (clientes) o IP fija (servidores) |

## 2. Imagen ISO y verificación

La ISO es la copia exacta del medio de instalación; muchas distribuciones Linux traen además un modo *Live* para probar sin instalar. Siempre se descarga de la web oficial y se comprueba su **hash SHA-256** (MD5 y SHA-1 ya no son seguros).

```bash
# Linux: calcular el hash o comprobarlo contra el fichero oficial SHA256SUMS
sha256sum lubuntu-24.04-desktop-amd64.iso
sha256sum -c SHA256SUMS 2>&1 | grep OK
```

```powershell
# Windows (PowerShell)
Get-FileHash -Algorithm SHA256 .\lubuntu-24.04-desktop-amd64.iso
```

> [!IMPORTANT]
> Si el hash calculado no coincide **exactamente** con el oficial, la ISO está dañada o manipulada: hay que borrarla y descargarla de nuevo.

## 3. Medio de instalación

En una máquina virtual basta con montar la ISO en la unidad óptica virtual. En un equipo físico se graba en un USB y se arranca desde el menú de arranque del firmware (F12, F8, Esc, F2 o Supr).

| Herramienta | Sistema | Licencia | Ventaja |
|---|---|---|---|
| Ventoy | Windows y Linux | GPLv3+ | Un solo USB con varias ISO y menú para elegir |
| Rufus | Windows | GPLv3 | Permite elegir GPT (UEFI) o MBR (BIOS) |
| balenaEtcher | Windows, Linux, macOS | Apache 2.0 | Tres pasos y verifica lo escrito |
| `dd` | Linux y BSD | Incluido en el sistema | No hace falta instalar nada |

```bash
# Grabar la ISO en un USB con dd (sustituye sdX por el USB: comprueba antes con lsblk)
sudo dd if=lubuntu-24.04-desktop-amd64.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

> [!CAUTION]
> `dd` escribe sin preguntar: si te equivocas de dispositivo en `of=`, borras ese disco entero.

## 4. Instalación de GNU/Linux con asistente gráfico

Ubuntu, Lubuntu o CachyOS arrancan en modo *Live* y guían la instalación (Lubuntu usa el instalador **Calamares**):

- **Perfil de software:** mínimo (solo escritorio y utilidades, ideal para MVs) o completo (con ofimática y multimedia).
- **Particiones:** automático (*Borrar disco* o *Instalar junto a otro sistema*) o manual.

Particionado manual recomendado en UEFI/GPT:

| Punto de montaje | Tamaño | Sistema de archivos |
|---|---|---|
| `/boot/efi` | 512 MB – 1 GB | FAT32 |
| `/` | 20–30 GB mínimo | ext4 (o Btrfs para instantáneas) |
| swap | Fichero `/swapfile` automático, o partición si se quiere hibernar | — |
| `/home` (opcional) | El resto del disco | ext4 |

Separar `/home` permite reinstalar el sistema sin perder los datos del usuario.

## 5. Puesta en marcha

Tras retirar la ISO y arrancar desde el disco: comprobar la red, actualizar e instalar los controladores que falten. En Linux casi todos los drivers vienen en el kernel; los propietarios (NVIDIA, algunos Wi-Fi) se instalan desde los repositorios.

```bash
sudo apt update && sudo apt full-upgrade -y
ubuntu-drivers devices      # en Ubuntu/Lubuntu: drivers propietarios recomendados
```

Mi instalación completa está documentada en [Instalación de Lubuntu en VirtualBox](ut2/instalacion-lubuntu.md).
