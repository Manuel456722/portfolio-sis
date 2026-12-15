# 2.3 Comparativa de sistemas operativos y licencias

Elegir sistema operativo depende del hardware, del uso que se le va a dar, del coste de la licencia y del tiempo de soporte.

## 1. Licencias de los sistemas operativos

| Modelo | Variante | Condiciones | Ejemplos |
|---|---|---|---|
| Propietario | OEM | Viene con el equipo y queda ligada a esa placa base | Windows 11 Home/Pro OEM |
| Propietario | Retail | Se compra aparte y se puede pasar a otro equipo (activa en uno solo a la vez) | Windows 11 Retail |
| Propietario | Volumen | Contratos de empresa o educación con activación centralizada | Windows Enterprise / Education |
| Propietario | Por núcleos + CAL | Se paga por núcleos del servidor y por cada usuario o dispositivo conectado | Windows Server |
| Libre copyleft | GPL | Código abierto, sin coste por núcleo ni usuario; se puede contratar soporte | Ubuntu, Debian, RHEL |
| Libre permisivo | BSD | Permite obras derivadas cerradas citando la autoría | FreeBSD, OpenBSD (base de macOS, pfSense) |

> [!CAUTION]
> Las ISO modificadas por terceros (como Tiny10 o Tiny11) no son oficiales: incumplen la licencia de Microsoft y no garantizan integridad ni parches. Nunca deben usarse en un entorno profesional.

## 2. Comparativa general

| | Windows | macOS | GNU/Linux | BSD |
|---|---|---|---|---|
| Hardware | PC x86-64 y ARM64 (Windows 11 exige UEFI, Secure Boot y TPM 2.0) | Solo Apple | Desde IoT y PC antiguos hasta supercomputadores | Servidores, NAS y equipos de red |
| Licencia | Propietaria | Propietaria (incluida con el Mac) | Libre (GPLv2), gratis | Libre permisiva |
| Núcleo | Híbrido NT | Híbrido XNU | Monolítico modular | Monolítico |
| Sistemas de archivos | NTFS, ReFS | APFS | ext4, Btrfs, XFS | OpenZFS, UFS2 |
| Paquetes | winget, MSI/EXE, Microsoft Store | App Store, Homebrew | APT, DNF, Pacman, Flatpak, Snap | pkg y Ports |
| Ideal para | Ofimática corporativa, videojuegos | Diseño, audio, vídeo | Servidores, nube, desarrollo, equipos modestos | Cortafuegos, NAS |

### Requisitos mínimos oficiales

| Sistema | CPU | RAM | Disco |
|---|---|---|---|
| Windows 11 | 64 bits, 1 GHz, 2 núcleos | 4 GB | 64 GB |
| Ubuntu Desktop LTS | Dual-core 2 GHz | 4 GB (1–2 GB en escritorios ligeros como Lubuntu) | 25 GB |
| Ubuntu Server / Debian | 64 bits, 1 GHz | 1 GB | 2,5–5 GB (sin entorno gráfico) |

Los mínimos solo garantizan que arranca: para trabajar hay que planificar sobre los **recomendados**.

## 3. Familias de GNU/Linux

| Familia | Paquetes | Modelo de versiones | Ejemplos |
|---|---|---|---|
| Debian | `.deb` / `apt` | Versiones fijas (Ubuntu LTS cada 2 años con 5 de soporte) | Debian 13, Ubuntu, Linux Mint, **Lubuntu** |
| Red Hat | `.rpm` / `dnf` | Vanguardia (Fedora) y soporte empresarial (RHEL) | Fedora, RHEL, AlmaLinux, Rocky |
| Arch | `pacman` | *Rolling release*: se actualiza siempre sin reinstalar | Arch, EndeavourOS, CachyOS |

## 4. Entornos de escritorio

En Linux el escritorio es independiente del sistema, así que se puede elegir:

| Tipo | Ejemplos | Uso |
|---|---|---|
| Completos | GNOME (Ubuntu, Fedora), KDE Plasma | Equipos con recursos de sobra |
| Clásicos | Cinnamon, MATE (Linux Mint) | Usuarios que vienen de Windows |
| Ligeros | XFCE, **LXQt** (Lubuntu) | Máquinas virtuales y equipos antiguos |
| Mosaico | i3, Sway, Hyprland, Niri | Manejo con teclado, sin ventanas solapadas |
| Sin escritorio | Servidores *headless* | Ahorrar RAM/CPU y reducir riesgos |

> [!TIP]
> Por eso elegí **Lubuntu** para la práctica: su escritorio LXQt consume poco y va fluido en una MV con 2500 MB de RAM.

## 5. Identificar el sistema en Linux

```bash
cat /etc/os-release     # distribución y versión
lsb_release -a          # lo mismo en distribuciones Debian/Ubuntu
echo $XDG_CURRENT_DESKTOP   # entorno de escritorio en uso
```
