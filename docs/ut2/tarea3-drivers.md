# Tarea 3. Controladores

**Caso:** después de una actualización automática de Windows, el equipo se queda sin Internet y sospecho del controlador (driver) de la tarjeta de red.

> [!NOTE]
> En la máquina virtual la tarjeta de red es la virtual de VirtualBox (Intel PRO/1000 MT Desktop), así que las capturas muestran ese adaptador. El procedimiento es el mismo que en el equipo real con la placa MSI PRO B850-S EVO.

## 1. Identificar el hardware: la placa base

Para descargar el controlador correcto hay que saber el modelo exacto de la placa base, porque la tarjeta de red va integrada en ella.

| Utilidad | Cómo se usa | Qué muestra |
|---|---|---|
| Información del sistema (`msinfo32`) | `Win + R` → `msinfo32` | *Fabricante de la placa base* y *Producto de la placa base* |
| PowerShell | Comando de abajo | Fabricante y modelo de la placa |
| Administrador de dispositivos (`devmgmt.msc`) | *Adaptadores de red* | Modelo de la tarjeta de red y versión del driver |
| CPU-Z o HWiNFO (programas gratuitos) | Pestaña *Mainboard* | Fabricante, modelo y chipset |

```powershell
Get-CimInstance Win32_BaseBoard | Select-Object Manufacturer, Product
# Manufacturer: Micro-Star International Co., Ltd.   Product: PRO B850-S EVO (en el equipo real)

Get-NetAdapter | Select-Object Name, InterfaceDescription, Status, DriverVersion, DriverDate
```

<!-- CAPTURA: msinfo32 / Get-CimInstance con la placa base
![Identificación de la placa base](../img/ut2/t3-01-placa.png)
-->

## 2. Desinstalar el controlador de red

Como el fallo empezó tras una actualización, lo primero es probar a **revertir** el driver; si no se puede, se desinstala.

### Con el Administrador de dispositivos

1. `Win + X` → **Administrador de dispositivos** → **Adaptadores de red**.
2. Clic derecho en la tarjeta → **Propiedades** → pestaña **Controlador**.
3. Si está activo, **Revertir al controlador anterior**. Si no:
4. Clic derecho en la tarjeta → **Desinstalar el dispositivo** → marcar **Intentar quitar el controlador de este dispositivo** → **Desinstalar**.

<!-- CAPTURA: desinstalar el dispositivo de red
![Desinstalar el controlador de red](../img/ut2/t3-02-desinstalar.png)
-->

### Con la línea de comandos (PowerShell como administrador)

```powershell
pnputil /enum-drivers /class Net                      # lista los drivers de red instalados (oemNN.inf)
pnputil /delete-driver oem42.inf /uninstall /force    # cambia oem42.inf por el que corresponda
```

> [!WARNING]
> Después de desinstalar el driver el equipo se queda **sin red**. Hay que tener descargado el controlador nuevo **antes** (en un USB o desde otro equipo).

## 3. Instalar el controlador actualizado paso a paso

1. Desde otro equipo, entro en la web oficial de MSI → **Soporte** → busco **PRO B850-S EVO**.
2. Apartado **Controladores** → elijo **Windows 11 64 bits** → categoría **LAN** → descargo el controlador.
3. Lo copio a un USB y lo paso al equipo.
4. Descomprimo y ejecuto el instalador (`setup.exe`) como administrador. Si solo trae un `.inf`: Administrador de dispositivos → clic derecho en la tarjeta → **Actualizar controlador** → **Buscar controladores en mi equipo** → carpeta del driver.
5. Reinicio el equipo.
6. Compruebo que funciona:

```powershell
Get-NetAdapter | Select-Object Name, Status, DriverVersion, DriverDate
Test-NetConnection google.com
```

<!-- CAPTURA: controlador nuevo instalado y red funcionando
![Controlador actualizado y conexión comprobada](../img/ut2/t3-03-actualizado.png)
-->

> [!TIP]
> Para que Windows Update no vuelva a instalar el driver que falla: *Configuración → Sistema → Acerca de → Configuración avanzada del sistema → Hardware → Configuración de instalación de dispositivos → No*. Así se usan solo los drivers que instalo yo.

| Fuente del controlador | Fiabilidad |
|---|---|
| Web del fabricante de la placa (MSI) | ✅ La recomendada: es el driver probado para esa placa |
| Windows Update | ⚠️ Cómodo, pero puede traer una versión genérica o problemática |
| Webs de "descarga de drivers" de terceros | ❌ No usar: riesgo de malware |
