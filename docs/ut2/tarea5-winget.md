# Tarea 5. Línea de comandos Windows: winget

`winget` es el gestor de paquetes oficial de Windows. Todo se hace en la MV `SI-UT2-Windows` desde **PowerShell** o **Terminal**; los comandos que cambian el sistema se ejecutan **como administrador**.

## Nivel básico

### 1. Buscar e identificar paquetes

```powershell
winget search VLC
winget search 7-Zip
winget search Notepad++
```

| Programa | ID en winget |
|---|---|
| VLC | `VideoLAN.VLC` |
| 7-Zip | `7zip.7zip` |
| Notepad++ | `Notepad++.Notepad++` |

<!-- CAPTURA: resultados de winget search
![winget search](../img/ut2/t5-01-search.png)
-->

### 2. Instalar 7-Zip

```powershell
winget install --id 7zip.7zip -e
```

### 3. Consultar información de VLC

```powershell
winget show --id VideoLAN.VLC -e
```

Muestra versión, editor, licencia, página web y URL del instalador.

<!-- CAPTURA: instalación de 7-Zip y winget show de VLC
![Instalar 7-Zip y ver VLC](../img/ut2/t5-02-install-show.png)
-->

## Nivel intermedio

### 4. Actualizar solo Notepad++

```powershell
winget upgrade                                   # lista lo que tiene actualización pendiente
winget upgrade --id Notepad++.Notepad++ -e       # actualiza solo Notepad++
```

### 5. Desinstalar 7-Zip

```powershell
winget uninstall --id 7zip.7zip -e
```

### 6. Exportar la lista de programas

```powershell
winget export -o apps.json
```

Genera un fichero JSON con los IDs de los programas instalados.

### 7. Importar en otra máquina

```powershell
winget import -i apps.json --accept-package-agreements --accept-source-agreements
```

Instala de golpe todos los programas de la lista: útil para preparar varios equipos iguales.

<!-- CAPTURA: upgrade, uninstall, export e import
![Nivel intermedio de winget](../img/ut2/t5-03-intermedio.png)
-->

## Nivel avanzado

### 8. Instalar una versión concreta de Node.js

```powershell
winget show --id OpenJS.NodeJS.LTS --versions     # lista las versiones disponibles
winget install --id OpenJS.NodeJS.LTS -e --version <versión-elegida>
node -v                                           # en una terminal nueva
```

### 9. Instalación silenciosa de Google Chrome

```powershell
winget install --id Google.Chrome -e --silent --accept-package-agreements --accept-source-agreements
```

| Parámetro | Para qué sirve |
|---|---|
| `--silent` | Instala sin mostrar ventanas ni pedir nada |
| `--accept-package-agreements` | Acepta la licencia del programa |
| `--accept-source-agreements` | Acepta las condiciones del origen (repositorio) |

### 10. Gestionar los orígenes

```powershell
winget source list                       # orígenes configurados: winget, msstore…
winget source remove --name msstore      # deshabilitar la Microsoft Store como origen
winget source list                       # comprobar que ya no aparece
winget source reset --force              # volver a dejar los orígenes por defecto (msstore vuelve)
```

> [!NOTE]
> `winget source` no tiene una opción `disable`/`enable`: para "deshabilitar" un origen se quita con `remove`, y `reset` lo restaura. Otra opción es `winget source edit msstore --explicit true`, que hace que solo se use si se pide con `--source msstore` (y `--explicit false` lo deja como estaba).

<!-- CAPTURA: Node.js con versión concreta, Chrome silencioso y orígenes
![Nivel avanzado de winget](../img/ut2/t5-04-avanzado.png)
-->

> [!TIP]
> Añadir `-e` (`--exact`) con `--id` evita que winget instale un paquete con un nombre parecido por error.
