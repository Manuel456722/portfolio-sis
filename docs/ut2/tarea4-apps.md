# Tarea 4. Línea de comandos GNU/Linux: instalación de aplicaciones

Todo se hace en la MV `SI-UT2-Linux` con Lubuntu 24.04, que pertenece a la familia Debian y por tanto usa `apt`.

| Paso | Aplicación | Método |
|---|---|---|
| 1 | — | Actualizar el sistema |
| 2 | FileZilla | Tienda de aplicaciones (Discover) |
| 3 | Kazam y Visual Studio Code | `apt` |
| 4 | OBS y Spotify | Flatpak |

## Paso 1. Actualizar el sistema

```bash
sudo apt update && sudo apt full-upgrade -y
```

<!-- CAPTURA: actualización terminada
![Sistema actualizado](../img/ut2/t4-01-actualizar.png)
-->

## Paso 2. FileZilla desde la tienda

La tienda de Lubuntu es **Discover**. Con la instalación mínima puede no venir instalada; en ese caso la instalo por comandos, junto con su módulo para Flatpak:

```bash
sudo apt install -y plasma-discover plasma-discover-backend-flatpak
```

Después abro **Discover**, busco **FileZilla** y pulso **Instalar**.

<!-- CAPTURA: FileZilla en Discover / instalado
![FileZilla desde Discover](../img/ut2/t4-02-filezilla.png)
-->

## Paso 3. Kazam y Visual Studio Code con `apt`

**Kazam** está en el repositorio *universe* de Ubuntu:

```bash
sudo apt install -y kazam
```

**Visual Studio Code** no está en los repositorios de Ubuntu. Descargo el paquete `.deb` desde la web oficial (code.visualstudio.com) y lo instalo con `apt`, que resuelve las dependencias y añade el repositorio de Microsoft para las futuras actualizaciones:

```bash
cd ~/Descargas
sudo apt install -y ./code_*_amd64.deb
code --version
```

<!-- CAPTURA: Kazam y VS Code instalados
![Kazam y VS Code](../img/ut2/t4-03-apt.png)
-->

## Paso 4. OBS y Spotify con Flatpak

Primero instalo Flatpak y añado el repositorio Flathub:

```bash
sudo apt install -y flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

**OBS:** desde su web (obsproject.com → Linux → Flathub) descargo el fichero `com.obsproject.Studio.flatpakref` y lo instalo:

```bash
flatpak install -y ~/Descargas/com.obsproject.Studio.flatpakref
```

**Spotify:** desde su ficha en Flathub (flathub.org/apps/com.spotify.Client):

```bash
flatpak install -y flathub com.spotify.Client
```

Comprobación:

```bash
flatpak list --app
flatpak run com.obsproject.Studio
flatpak run com.spotify.Client
```

<!-- CAPTURA: flatpak list con OBS y Spotify
![OBS y Spotify con Flatpak](../img/ut2/t4-04-flatpak.png)
-->

> [!NOTE]
> Después de instalar Flatpak por primera vez conviene **cerrar sesión o reiniciar** para que las aplicaciones aparezcan en el menú.

> [!WARNING]
> Si Flatpak no funciona, hay que documentar el error y usar el instalador nativo: `sudo apt install obs-studio` para OBS y `sudo snap install spotify` para Spotify.

## Resumen de gestores de paquetes

| Gestor | Origen del software | Ventaja |
|---|---|---|
| Tienda (Discover) | Repositorios de la distribución y Flathub | Gráfico, sin comandos |
| `apt` | Repositorios de Ubuntu o `.deb` oficiales | Integrado con las actualizaciones del sistema |
| Flatpak | Flathub | Aplicaciones aisladas y recientes, iguales en cualquier distribución |
