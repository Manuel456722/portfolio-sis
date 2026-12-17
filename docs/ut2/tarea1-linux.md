# Tarea 1. Instalar GNU/Linux y actualizar

## 1.1 Creación e instalación de `SI-UT2-Linux`

### Requisitos de la actividad y cómo los he cumplido

| Requisito | Mi configuración | Captura |
|---|---|---|
| Nombre de la MV `SI-UT2-Linux` | `SI-UT2-LINUX` | 1 |
| Disco dinámico de 45 GB | VDI de 45 GB sin reservar completamente | 4 |
| 2500 MB de RAM | 2500 MB | 3 |
| 128 MB de memoria de vídeo | 128 MB | 10 |
| Audio deshabilitado | Desactivado | 5 |
| Dirección MAC refrescada | MAC nueva generada | 11 |
| ISO basada en Debian, Arch o Red Hat | Lubuntu 24.04 LTS (derivada de Ubuntu, familia Debian) | 1 |
| Usuario `admin` | Usuario `admin` | 8 |
| Instalación mínima | *Minimal Installation* | 6 |
| No actualizar durante la instalación | Sin descargar actualizaciones | *(pendiente)* |
| Particionado "Borrar disco" | *Erase disk* sobre el disco de la MV | 7 |

### Paso 1. Crear la máquina virtual

En VirtualBox: **Nueva** → nombre, carpeta e imagen ISO de Lubuntu descargada del FTP (carpeta `SI`). Dejo sin marcar la instalación desatendida, porque en GNU/Linux no evita las preguntas del instalador.

![Nombre de la máquina virtual, carpeta e imagen ISO](../img/ut2/01-mv-nombre-so.png)

![Opciones de instalación desatendida sin usar](../img/ut2/02-instalacion-desatendida.png)

### Paso 2. Hardware y disco

2500 MB de RAM y disco VDI **dinámico** de 45 GB (el fichero solo ocupa lo que se va usando).

![Memoria y CPU](../img/ut2/03-hardware-virtual.png)

![Disco virtual VDI dinámico de 45 GB](../img/ut2/04-disco-virtual.png)

### Paso 3. Ajustes antes de arrancar

En **Configuración** de la MV:

| Apartado | Ajuste |
|---|---|
| Pantalla | Memoria de vídeo a **128 MB** |
| Audio | Desmarcar *Habilitar audio* |
| Red → Adaptador 1 | NAT y pulsar el botón de **refrescar la dirección MAC** |

![Audio deshabilitado y red](../img/ut2/05-audio-red.png)

![Memoria de vídeo a 128 MB](../img/ut2/10-video-128mb.png)

![Dirección MAC refrescada](../img/ut2/11-mac-refrescada.png)

### Paso 4. Instalador de Lubuntu

Arranco la MV desde la ISO y abro el instalador (Calamares):

1. **Modo de instalación:** *Minimal Installation*.

   ![Instalación mínima](../img/ut2/06-modo-instalacion.png)

2. **Particiones:** *Erase disk* sobre `/dev/sda` (45 GB), con *Swap to file* y `ext4`.

   ![Particionado con Borrar disco](../img/ut2/07-particiones.png)

3. **Usuario:** `admin`.

   ![Usuario admin](../img/ut2/08-usuarios.png)

4. **Resumen e instalación:** reviso el resumen, instalo, reinicio y retiro la ISO.

> [!WARNING]
> *Borrar disco* elimina todo el disco seleccionado. Aquí solo afecta al disco virtual de la MV, nunca al del equipo anfitrión.

### Paso 5. Escritorio y documento con mi nombre

Dentro de la MV creo un documento de texto con mi nombre en el escritorio:

```bash
echo "Manuel Arellano Román - 1º DAM-B" > "$(xdg-user-dir DESKTOP)/manuel-arellano.txt"
```

<!-- CAPTURA: escritorio de Lubuntu con el fichero manuel-arellano.txt
![Escritorio de Lubuntu](../img/ut2/12-escritorio.png)
-->

### Incidencia: VirtualBox detectó mal la distribución

Al elegir la ISO de Lubuntu, VirtualBox propuso *Arch Linux (64-bit)* (captura 1). Como Lubuntu deriva de Ubuntu, lo corregí a **Linux / Ubuntu (64-bit)** para que VirtualBox aplique los ajustes adecuados:

![Sistema operativo corregido a Ubuntu (64-bit)](../img/ut2/09-correccion-so.png)

## 1.2 Actualización en Lubuntu

Primero actualizo las **aplicaciones** y después el **sistema** a su última versión, en modo texto:

```bash
# 1. Aplicaciones
sudo apt update          # descarga la lista de paquetes de los repositorios
sudo apt upgrade -y      # actualiza los programas instalados
sudo snap refresh        # actualiza las aplicaciones snap (Firefox en Lubuntu)

# 2. Sistema
sudo apt full-upgrade -y # actualiza también el kernel y cambia dependencias si hace falta
sudo do-release-upgrade  # pasa a la siguiente versión de Lubuntu, si está disponible
```

| Comando | Qué hace |
|---|---|
| `apt update` | Solo refresca el índice; no instala nada |
| `apt upgrade` | Actualiza paquetes sin eliminar ninguno |
| `apt full-upgrade` | Actualiza todo, aunque tenga que añadir o quitar paquetes |
| `do-release-upgrade` | Cambia de versión de la distribución (p. ej. de 24.04 a 26.04 LTS) |

Como pide la actividad, no espero a que termine: hago una captura del proceso y lo detengo con **`Ctrl + C`**.

<!-- CAPTURA: proceso de actualización en la terminal antes de pulsar Ctrl + C
![Actualización de Lubuntu en curso](../img/ut2/13-actualizacion.png)
-->

> [!CAUTION]
> Cortar una actualización a medias puede dejar paquetes sin configurar. Antes de hacerlo tomo una **instantánea** de la MV; si algo queda mal, se arregla con `sudo dpkg --configure -a && sudo apt -f install` o restaurando la instantánea.

## 1.3 Caso práctico: actualizar EndeavourOS en modo texto

EndeavourOS se basa en **Arch Linux**, así que usa `pacman` (y `yay` para el repositorio de la comunidad, AUR). Es *rolling release*: no hay saltos de versión, se actualiza todo de forma continua.

```bash
# 1. Si hace tiempo que no se actualiza, primero los anillos de claves
sudo pacman -Sy archlinux-keyring endeavouros-keyring && sudo pacman -Su

# 2. Actualizar todo el sistema (repositorios de Arch y de EndeavourOS)
sudo pacman -Syu

# 3. Actualizar también los paquetes del AUR
yay -Syu
```

| Parte del comando | Significado |
|---|---|
| `-S` | Sincronizar con los repositorios |
| `-y` | Descargar la base de datos de paquetes actualizada |
| `-u` | Actualizar los paquetes instalados |
| `yay` | Ayudante que hace lo mismo que `pacman` e incluye el AUR |

> [!TIP]
> EndeavourOS trae su propio comando, `eos-update`, que hace la actualización completa con `pacman` y, con la opción `--aur`, también la del AUR: `eos-update --aur`.
