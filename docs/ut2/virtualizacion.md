# 2.4 Virtualización y máquinas virtuales

Virtualizar permite ejecutar varios sistemas operativos aislados en un mismo equipo. Es el banco de pruebas habitual para instalar y probar sistemas sin tocar el equipo real.

## 1. Conceptos

| Término | Significado |
|---|---|
| Anfitrión (host) | El equipo físico que pone el hardware |
| Hipervisor | El software que crea las máquinas virtuales y les reparte CPU, RAM y E/S |
| Invitado (guest) | Cada máquina virtual con su propio sistema operativo |

**Ventajas:** aislamiento (un error en la MV no daña el anfitrión), instantáneas para volver atrás en segundos, aprovechar mejor un servidor potente y mover una MV completa copiando sus ficheros.

## 2. Tipos de virtualización

| Modelo | Cómo funciona | Herramientas | Uso ideal |
|---|---|---|---|
| Hipervisor tipo 1 (bare-metal) | Directamente sobre el hardware | Proxmox VE, VMware ESXi, Hyper-V, KVM | Servidores y centros de datos (el Proxmox del aula) |
| Hipervisor tipo 2 (alojado) | Como un programa más sobre el sistema del usuario | **VirtualBox**, VMware Workstation | Prácticas en el propio PC |
| Contenedores | Comparten el kernel del anfitrión, sin emular hardware | Docker, Podman, LXC | Desplegar aplicaciones y microservicios |

## 3. Requisitos y dimensionamiento

- La CPU necesita **virtualización por hardware** activada en la UEFI/BIOS: Intel VT-x o AMD-V.
- **vCPU y RAM:** entre 1 y 4 núcleos y dejar siempre al menos 4 GB libres al anfitrión.
- **Vídeo:** 128 MB de memoria de vídeo en sistemas con escritorio; desactivar lo que no se use, como el audio.
- **Disco:** reserva **dinámica** (el fichero crece según se usa, ideal para laboratorio) o **fija** (reserva todo al crearlo, menos fragmentación).

| Recurso | Valor en mi MV de Lubuntu |
|---|---|
| vCPU | 1 |
| RAM | 2500 MB |
| Disco | VDI de 45 GB, reserva dinámica |
| Audio | Desactivado |
| Red | NAT |

## 4. Modos de red

| Modo | Internet | Visible desde la LAN | Uso |
|---|:---:|:---:|---|
| **NAT** (por defecto) | ✅ | ❌ (salvo reenvío de puertos) | Navegar y descargar paquetes |
| Adaptador puente | ✅ | ✅ | Que la MV sea un equipo más de la red |
| Red interna | ❌ | ❌ | Laboratorios aislados entre MVs (DHCP, servidores) |
| Solo anfitrión | ❌ | ❌ (solo el anfitrión) | Conectar el PC con la MV por SSH sin salir a la red |

> [!WARNING]
> Al **clonar** una MV que va a usar adaptador puente o red interna hay que generar una **MAC nueva**: dos equipos con la misma MAC provocan conflictos y pérdida de conexión.

## 5. Complementos

- **Guest Additions** (VirtualBox): ajuste automático de la pantalla, portapapeles y carpetas compartidas con el anfitrión.
- **OVA / OVF:** formato estándar para exportar una MV y llevarla a otro hipervisor.

## 6. VirtualBox desde la terminal

`VBoxManage` permite hacer lo mismo que la interfaz gráfica (en Windows está en `C:\Program Files\Oracle\VirtualBox`):

```powershell
VBoxManage list vms                                         # MVs registradas
VBoxManage showvminfo "SI-UT2-LINUX"                        # configuración de una MV
VBoxManage modifyvm "SI-UT2-LINUX" --ostype Ubuntu_64       # corregir el tipo de sistema
VBoxManage snapshot "SI-UT2-LINUX" take "Antes-de-actualizar"
VBoxManage snapshot "SI-UT2-LINUX" list
VBoxManage export "SI-UT2-LINUX" -o SI-UT2-LINUX.ova        # exportar a OVA
```

Comprobar si la CPU tiene virtualización por hardware en un equipo físico con Linux (dentro de una MV suele dar 0, porque VirtualBox no pasa esa función al invitado salvo que se active la virtualización anidada):

```bash
grep -Ec '(vmx|svm)' /proc/cpuinfo   # mayor que 0: VT-x (vmx) o AMD-V (svm) disponible
```

> [!NOTE]
> `modifyvm` solo funciona con la MV **apagada**.
