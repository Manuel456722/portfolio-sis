# 2.2 Características, funciones y arquitectura del SO

El sistema operativo es el software base que controla el hardware, reparte los recursos de forma segura y ofrece a las aplicaciones una plataforma común.

## 1. Evolución resumida

| Época | Hito |
|---|---|
| 1945–1955 | Sin sistema operativo: tarjetas perforadas y un programa cada vez |
| Años 60 | Multiprogramación y tiempo compartido en mainframes |
| 1969–1973 | Nace UNIX en Bell Labs y se reescribe en C |
| 1981–1985 | MS-DOS, proyecto GNU (1983) y primeras interfaces gráficas (Mac OS, Windows 1.0) |
| 1991–1993 | Linus Torvalds publica Linux; nacen Debian, Slackware y FreeBSD |
| 2001–2008 | Windows XP (NT), Mac OS X, iOS y Android |
| Hoy | Nube, hipervisores (KVM, Proxmox) y contenedores (Docker, Kubernetes) |

Hoy dominan dos familias: **Windows NT** y los sistemas tipo **UNIX/POSIX** (GNU/Linux, BSD, macOS, Android, iOS).

## 2. Funciones del sistema operativo

| Función | Qué hace | Ejemplo |
|---|---|---|
| Procesos | El planificador reparte la CPU entre procesos (listo, en ejecución, bloqueado) | Multitarea apropiativa |
| Memoria | Da a cada proceso su espacio aislado | Memoria virtual y *swap* en Linux |
| Almacenamiento | Convierte bloques del disco en ficheros y carpetas con permisos | ext4, Btrfs, XFS, NTFS |
| Entrada/salida | Unifica el acceso a dispositivos muy distintos | Controladores (drivers), colas e interrupciones |
| Seguridad | Autentica usuarios y controla qué pueden hacer | Permisos, auditoría |
| Interfaz | Permite al usuario manejar el sistema | Shell (bash) o escritorio gráfico |

## 3. Espacio de usuario y espacio de núcleo

- **Espacio de usuario (anillo 3):** donde corren las aplicaciones; no pueden tocar el hardware directamente.
- **Espacio de núcleo (anillo 0):** donde corre el kernel, con acceso total al hardware.
- **Llamadas al sistema (syscalls):** la puerta controlada por la que un programa pide algo al núcleo (abrir un fichero, reservar memoria…).

### Tipos de núcleo

| Tipo | Cómo funciona | Ventaja | Inconveniente | Ejemplos |
|---|---|---|---|---|
| Monolítico modular | Todo (memoria, ficheros, red, drivers) en el núcleo, con módulos que se cargan bajo demanda | Máximo rendimiento | Un driver defectuoso puede provocar un *kernel panic* | Linux, FreeBSD |
| Micronúcleo | El núcleo solo hace lo mínimo; drivers y ficheros van en espacio de usuario | Muy estable: si falla un driver, se reinicia | Más lento por el paso de mensajes | MINIX 3, QNX |
| Híbrido | Modular, pero con partes críticas dentro del núcleo | Equilibrio entre ambos | Un driver malo puede seguir colgando el sistema (BSOD) | Windows NT, macOS (XNU) |

> [!TIP]
> Linux es monolítico pero **modular**: los drivers son ficheros `.ko` que se cargan y descargan sin reiniciar.

## 4. Clasificación de los sistemas operativos

| Criterio | Tipos |
|---|---|
| Tareas | Monotarea (MS-DOS) o multitarea (Windows, Linux, macOS) |
| Usuarios | Monousuario o multiusuario (Linux admite varias sesiones a la vez, locales o por SSH) |
| Procesadores | Monoproceso o multiproceso simétrico (SMP) |
| Tiempo | Tiempo compartido (escritorio, servidor) o tiempo real (frenos ABS, robótica, QNX) |
| Rol | Escritorio, servidor, móvil, embebido/IoT o distribuido |

## 5. Verlo en Linux

```bash
uname -r              # versión del kernel
lsmod | head          # módulos del núcleo cargados
ps -eo pid,stat,comm | head   # procesos y su estado (R ejecución, S espera)
free -h               # RAM y swap
who                   # usuarios con sesión abierta
```

> [!NOTE]
> El primer proceso del sistema es `systemd` con PID 1; el resto de procesos descienden de él. Se puede ver con `ps -p 1`.
