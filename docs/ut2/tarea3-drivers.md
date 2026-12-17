# Tarea 3. Controladores

**Caso:** después de una actualización automática de Windows, el equipo se queda sin Internet y sospecho del controlador (driver) de la tarjeta de red. La placa base es una **MSI PRO B850-S EVO**.

Las capturas están hechas en el PC del aula (`A230PC14`), cuya tarjeta de red es una **Intel Ethernet Connection (7) I219-V**.

## 1. Identificar el hardware

Para descargar el controlador correcto hay que conocer el modelo exacto de la placa base, porque la tarjeta de red va integrada en ella.

| Utilidad | Cómo se usa | Qué muestra |
|---|---|---|
| Administrador de dispositivos | `Win + X` → *Administrador de dispositivos* | Modelo de la tarjeta de red y su controlador |
| Información del sistema | `Win + R` → `msinfo32` | *Fabricante* y *Producto de la placa base* |
| PowerShell | `Get-CimInstance Win32_BaseBoard` | Fabricante y modelo de la placa |
| CPU-Z o HWiNFO | Pestaña *Mainboard* | Fabricante, modelo y chipset |

```powershell
Get-CimInstance Win32_BaseBoard | Select-Object Manufacturer, Product
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status, DriverVersion, DriverDate
```

En el **Administrador de dispositivos** despliego **Adaptadores de red** y localizo la tarjeta física, la *Intel(R) Ethernet Connection (7) I219-V*. El resto son adaptadores virtuales: el de VirtualBox y los *WAN Miniport* de Windows.

![Administrador de dispositivos](../img/ut2/t3-01-administrador.png)

![Adaptadores de red](../img/ut2/t3-02-adaptadores-red.png)

## 2. Revisar y desinstalar el controlador de red

1. Clic derecho sobre la tarjeta. El menú permite actualizar, deshabilitar o desinstalar el dispositivo.

   ![Menú contextual de la tarjeta de red](../img/ut2/t3-03-menu.png)

2. En **Propiedades → Controlador** veo el controlador instalado: proveedor **Microsoft**, fecha **24/06/2021** y versión **12.19.1.32**. El botón **Revertir al controlador anterior** está desactivado porque no hay una versión previa guardada, así que la solución es desinstalarlo.

   ![Propiedades del controlador](../img/ut2/t3-04-propiedades.png)

3. **Desinstalar el dispositivo** → confirmo con **Desinstalar**.

   ![Confirmar la desinstalación](../img/ut2/t3-05-desinstalar.png)

También se puede hacer desde PowerShell como administrador:

```powershell
pnputil /enum-drivers /class Net                      # lista los drivers de red instalados (oemNN.inf)
pnputil /delete-driver oem42.inf /uninstall /force    # cambia oem42.inf por el que corresponda
```

> [!WARNING]
> Al desinstalar el controlador el equipo se queda **sin red**. Hay que tener descargado el controlador nuevo **antes**, en un USB o desde otro equipo.

## 3. Descargar e instalar el controlador actualizado

1. En la web de MSI → **Soporte** → busco la placa. En la captura aparece la variante **PRO B850-S EVO WIFI**; hay que comprobar que el modelo coincide exactamente con el de `msinfo32`.

   ![Página de soporte de MSI](../img/ut2/t3-06-msi-soporte.png)

2. **Drivers & Downloads → Driver** → sistema **Win11 64** → pestaña **LAN Drivers**. Cada descarga muestra su versión, fecha y su **hash SHA-256**.

   ![Controladores de red de la placa en la web de MSI](../img/ut2/t3-07-msi-lan.png)

3. Antes de instalar, compruebo que el fichero descargado no está dañado comparando su hash con el de la web:

   ```powershell
   Get-FileHash -Algorithm SHA256 .\Descargas\<fichero-descargado>.zip
   ```

4. Descomprimo el paquete y ejecuto el instalador de MSI (**MSI SetupDrv**), indicando la carpeta del controlador en *Driver Path*.

   ![Instalador de controladores de MSI](../img/ut2/t3-08-msi-setupdrv.png)

> [!NOTE]
> El instalador muestra **"No suitable drivers"** porque el PC del aula no tiene esa placa MSI ni su chip de red, así que no encuentra ningún dispositivo compatible. En el equipo con la MSI PRO B850-S EVO aparecería la tarjeta en *Device Name* y se activaría el botón **Install**. Después se reinicia y se comprueba la red con `Get-NetAdapter` y `Test-NetConnection google.com`.

## 4. ¿De dónde sacar los controladores?

| Fuente del controlador | Fiabilidad |
|---|---|
| Web del fabricante de la placa (MSI) | ✅ La recomendada: es el driver probado para esa placa, con su hash para verificarlo |
| Windows Update | ⚠️ Cómodo, pero puede instalar una versión genérica o problemática, como en este caso |
| Webs de "descarga de drivers" de terceros | ❌ No usar: riesgo de malware |

> [!TIP]
> Para que Windows Update no vuelva a instalar el driver que falla: *Configuración avanzada del sistema → Hardware → Configuración de instalación de dispositivos → No*.
