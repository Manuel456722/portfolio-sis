# Tarea 2. Instalar Windows

## 2.1 Creación e instalación de `SI-UT2-Windows`

### Requisitos de la actividad y cómo los he cumplido

| Requisito | Mi configuración | Captura |
|---|---|---|
| Nombre de la MV `SI-UT2-Windows` | `SI-UT2 WINDOWS` | 1 |
| Windows 10 (Tiny10) o Windows 11 Pro | Tiny10 x64 23H2 (Windows 10 de 64 bits) | 1 |
| Disco dinámico de 75 GB | VDI de 75 GB sin reservar completamente | 3 |
| 2500 MB de RAM | 2500 MB | 2 |
| 128 MB de memoria de vídeo | 128 MB | 4 |
| Audio deshabilitado | Desactivado | 5 |
| Dirección MAC refrescada | MAC nueva generada | 6 |
| Usuario `admin` | Usuario `admin` | *(pendiente)* |
| Comprobar que funciona | Escritorio de Windows | *(pendiente)* |

### Paso 1. Crear la máquina virtual

En VirtualBox: **Nueva** → nombre, carpeta `C:\VIRTUALBOX\VM` e imagen `tiny10 x64 23h2.iso`. VirtualBox la reconoce como **Windows 10 (64-bit)**. Dejo **sin marcar** la instalación desatendida para hacer la instalación a mano.

![Nombre de la MV e ISO de Tiny10](../img/ut2/win-01-nueva-mv.png)

> [!NOTE]
> Tiny10 es una versión reducida y **no oficial** de Windows 10. La actividad la permite porque consume menos recursos en una MV de prácticas, pero no se debe usar en un entorno profesional: ahí solo valen ISO oficiales de Microsoft.

### Paso 2. Hardware virtual

| Parámetro | Valor |
|---|---|
| Memoria base | 2500 MB |
| CPU | 1 |
| EFI | Desactivado (Windows 10 arranca sin problema en modo BIOS) |

![Memoria, CPU y EFI](../img/ut2/win-02-hardware.png)

### Paso 3. Disco duro virtual

Disco nuevo **VDI de 75 GB** sin *Reservar completamente*, es decir, **dinámico**.

![Disco virtual VDI dinámico de 75 GB](../img/ut2/win-03-disco.png)

### Paso 4. Ajustes antes de arrancar

| Apartado | Ajuste |
|---|---|
| Pantalla | Memoria de vídeo a **128 MB** |
| Audio | Desmarcar *Habilitar audio* |
| Red → Adaptador 1 | NAT y botón de **refrescar la dirección MAC** |

![Memoria de vídeo a 128 MB](../img/ut2/win-04-video-128mb.png)

![Audio deshabilitado y red en NAT](../img/ut2/win-05-audio-red.png)

![Dirección MAC refrescada](../img/ut2/win-06-mac-refrescada.png)

### Paso 5. Instalación de Windows

Arranco la MV desde la ISO y sigo el asistente de instalación:

1. **Idioma y teclado:** formato de hora y moneda *Spanish (Spain)* y teclado *Spanish*.

   ![Idioma y teclado](../img/ut2/win-07-idioma.png)

2. **Licencia:** acepto los términos de licencia.

   ![Términos de licencia](../img/ut2/win-08-licencia.png)

3. **Disco:** selecciono *Drive 0 Unallocated Space* (75 GB) y pulso **Next**; el instalador crea solo las particiones que necesita.

   ![Disco de 75 GB sin particionar](../img/ut2/win-09-disco-instalacion.png)

4. **Instalación:** Windows copia los archivos y se reinicia varias veces.

   ![Instalando Windows](../img/ut2/win-10-instalando.png)

5. **Usuario:** al terminar, creo el usuario local `admin`.

<!-- CAPTURA: creación del usuario admin
![Usuario admin](../img/ut2/win-11-usuario.png)
-->

> [!WARNING]
> Si se elige un disco que ya tiene particiones, el instalador puede borrar datos. En la MV el disco es nuevo (*Unallocated Space*), así que no hay riesgo.

### Paso 6. Comprobación

Entro con el usuario `admin`, compruebo la versión con `winver` y creo en el escritorio un documento de texto con mi nombre:

```powershell
"Manuel Arellano Román - 1º DAM-B" | Out-File "$env:USERPROFILE\Desktop\manuel-arellano.txt"
winver
```

<!-- CAPTURA: escritorio de Windows dentro de la ventana de VirtualBox, con el fichero manuel-arellano.txt
![Escritorio de Windows](../img/ut2/win-12-escritorio.png)
-->

## 2.2 Recurso de red: FTP del profesor

### En el equipo anfitrión

1. Abro el **Explorador de archivos** → **Este equipo**.
2. Clic derecho en un hueco vacío → **Agregar una ubicación de red** → **Siguiente** → *Elegir una ubicación de red personalizada*.
3. Escribo la dirección del servidor: `ftp://<dirección-del-FTP>/`.
4. Inicio sesión anónima o con el usuario que indique el profesor, le pongo un nombre y **Finalizar**. El FTP aparece en *Este equipo* como una carpeta más.

<!-- CAPTURA: FTP del profesor añadido en Este equipo del anfitrión
![FTP del profesor en el anfitrión](../img/ut2/win-13-ftp-anfitrion.png)
-->

### ¿Se puede añadir también desde dentro de la máquina virtual?

**Sí.** La MV tiene la red en modo **NAT**: VirtualBox hace de router y deja salir a la MV hacia la red del aula y hacia Internet usando la conexión del anfitrión. Como el FTP del profesor es un servidor al que se conecta el cliente, la conexión sale desde la MV y funciona igual que desde el anfitrión; se añade con los mismos pasos.

| Modo de red de la MV | ¿Llega al FTP del profesor? | Motivo |
|---|:---:|---|
| **NAT** (el mío) | ✅ | Las conexiones salientes pasan por el anfitrión |
| Adaptador puente | ✅ | La MV es un equipo más de la red del aula |
| Red interna | ❌ | Solo ve a otras MVs de la misma red interna |
| Solo anfitrión | ❌ | Solo ve al equipo anfitrión |

> [!TIP]
> Si desde la MV el FTP conecta pero no muestra los archivos, hay que usar **FTP pasivo**, que es el que mejor funciona detrás de NAT: en Windows está en *Opciones de Internet → Opciones avanzadas → Usar FTP pasivo*.
