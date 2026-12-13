# Documentación del proyecto Proyecto-SysOps

Práctica de administración de sistemas sobre **Ubuntu Server** en **VirtualBox**: almacenamiento, auditoría y saneamiento, servidor web, copias de seguridad automatizadas y primer paso hacia la nube (DevOps).

---

## Índice

1. [Requisitos técnicos](#1-requisitos-técnicos)
2. [Fase 0: Equipos y preparación de la MV](#2-fase-0-equipos-y-preparación-de-la-mv)
3. [Fase 1: Almacenamiento](#3-fase-1-almacenamiento)
4. [Fase 2: Auditoría, limpieza e instalación](#4-fase-2-auditoría-limpieza-e-instalación)
5. [Fase 3: Backup automatizado](#5-fase-3-backup-automatizado)
6. [Fase 4: Hibridación cloud](#6-fase-4-hibridación-cloud)
7. [Incidencias y errores encontrados](#7-incidencias-y-errores-encontrados)
8. [Conclusiones](#8-conclusiones)

---

## 1. Requisitos técnicos

| Elemento          | Requisito                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------ |
| Hipervisor        | VirtualBox                                                                                                   |
| Sistema operativo | Ubuntu Server                                                                                                |
| Hardware virtual  | Disco principal para el SO + dos discos virtuales adicionales, limpios, para las prácticas de almacenamiento |

**Entorno real del proyecto**

| Dato            | Valor                                                |
| --------------- | ---------------------------------------------------- |
| Nombre de la MV | `Proyecto-SysOps`                                    |
| Usuario         | `usuario`                                            |
| Red             | Adaptador puente (interfaz `enp0s3`), IP `10.1.8.32` |
| Sistema         | Ubuntu 26.04 LTS                                     |
| `sda`           | 25 GB, disco del sistema (`sda2` montado en `/`)     |
| `sdb`           | 10 GB, disco para la web                             |
| `sdc`           | 5 GB, disco para backups                             |

> Nota: el enunciado pide dos discos de 5 GB; en la MV real `sdb` es de 10 GB. Conviene mencionarlo en la memoria.

---

## 2. Fase 0: Equipos y preparación de la MV

### Captura de referencia del enunciado

![Captura de referencia con requisitos técnicos, reparto del equipo y preparación de SSH](capturas/imagen-direccion-url.webp)

*La captura se conserva como referencia visual de los requisitos y pasos iniciales.*

### Reparto del equipo (3 personas)

- Persona 1: almacenamiento (Fase 1).
- Persona 2: auditoría e instalación (Fase 2).
- Persona 3: backups y nube (Fases 3 y 4).
- La memoria se revisa entre todos.

### 2.1 Instalación de SSH

```bash
sudo apt install openssh-server
sudo systemctl status ssh
sudo ufw allow ssh
sudo ufw status
```

Observaciones:

- Tras instalar, `ssh.service` aparecía como `inactive (dead)` y _disabled_ (se activa por `ssh.socket`).
- `ufw allow ssh` añadió las reglas IPv4 e IPv6. El cortafuegos estaba `inactive`, por lo que la regla queda lista para cuando se active.

### 2.2 Red de la MV

1. Comprobar la IP con `ip a` (`10.0.2.15` en modo NAT al principio).
2. En VirtualBox: _Configuración > Red > Adaptador 1 > Conectar a: Adaptador puente_ (interfaz `eno1` del anfitrión).
3. Tras el cambio, la MV obtiene `10.1.8.32` y se accede desde el anfitrión:

```bash
ssh usuario@10.1.8.32
```

### 2.3 Añadir los discos

Con la MV apagada: _Configuración > Almacenamiento_, añadir dos discos VDI en el controlador SATA, sin formatear. Se verifica con:

```bash
lsblk
```

### 2.4 Emular SSD (necesario para TRIM en VirtualBox)

Con la MV apagada, en el anfitrión:

```bash
VBoxManage storageattach "NOMBRE_MV" --storagectl "SATA" --port 1 --device 0 \
  --type hdd --medium disco1.vdi --nonrotational on --discard on
VBoxManage storageattach "NOMBRE_MV" --storagectl "SATA" --port 2 --device 0 \
  --type hdd --medium disco2.vdi --nonrotational on --discard on
```

Hay que ajustar el nombre de la MV, del controlador, los puertos y los ficheros `.vdi` a los reales.

---

## 3. Fase 1: Almacenamiento

### 3.1 Detectar, particionar (GPT) y formatear

```bash
lsblk
sudo fdisk -l
```

Comprobar que los discos nuevos **no** son `sda` (el del sistema). Después:

```bash
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 0% 100%
sudo parted /dev/sdc --script mklabel gpt mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L web /dev/sdb1
sudo mkfs.ext4 -L backups /dev/sdc1
```

**Justificación para la memoria**

- **GPT** en lugar de MBR: es el estándar actual (más de 2 TB, más particiones, copia de la tabla).
- **ext4**: sistema de ficheros estable, con _journaling_ y compatible con TRIM.

### 3.2 Montaje permanente

```bash
sudo mkdir -p /var/www/html /backups
sudo blkid /dev/sdb1 /dev/sdc1
sudo nano /etc/fstab
```

Entradas recomendadas en `/etc/fstab` (por UUID):

```fstab
UUID=<uuid-sdb1>  /var/www/html  ext4  defaults,nofail  0  2
UUID=<uuid-sdc1>  /backups       ext4  defaults,nofail  0  2
```

Probar **antes** de reiniciar para no dejar la MV sin arrancar:

```bash
sudo mount -a
findmnt --verify
df -hT
sudo reboot
```

Tras reiniciar, volver a comprobar con `df -hT`.

> Importante: montar los discos **antes** de instalar Apache, para que el `index.html` no quede oculto bajo el punto de montaje.

### 3.3 TRIM

```bash
sudo fstrim -av
sudo systemctl enable --now fstrim.timer
sudo systemctl list-timers | grep fstrim
sudo systemctl status fstrim.timer
```

Resultado: `fstrim` liberó unos 19,9 GiB en `/dev/sda2` y el temporizador `fstrim.timer` queda activo (ejecución semanal).

### 3.4 Informe de estado y simulación de logs al 100%

Informe de estado:

```bash
df -hT > informe_almacenamiento.txt
sudo du -sh /var/log/* | sort -h >> informe_almacenamiento.txt
cat informe_almacenamiento.txt
```

Simulación segura, sin llenar el disco real (se usa un `tmpfs` de 10 MB):

```bash
sudo mkdir /mnt/test
sudo mount -t tmpfs -o size=10M tmpfs /mnt/test
sudo dd if=/dev/zero of=/mnt/test/app.log bs=1M count=20
df -h /mnt/test
sudo umount /mnt/test
```

`dd` falla con _No space left on device_ y `df` muestra el 100% de uso, que es el comportamiento buscado.

### 3.5 Qué pasa si `/var/log` llega al 100%

- Los servicios no pueden escribir logs y pueden fallar o bloquearse (Apache, bases de datos, rsyslog).
- `apt` da errores al instalar o actualizar, porque también escribe en `/var`.
- Se pierde trazabilidad: no queda registro de lo que ocurre, lo que dificulta diagnosticar incidencias y auditar la seguridad.

### 3.6 Medidas preventivas

| Medida                          | Cómo funciona                                                                                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `logrotate`                     | Rota, comprime y elimina logs antiguos según reglas en `/etc/logrotate.d/`. Se ejecuta a diario.              |
| `journalctl --vacuum-size=200M` | Limita el diario de systemd a 200 MB, borrando lo más antiguo. Comando: `sudo journalctl --vacuum-size=200M`. |
| Partición separada para logs    | Si `/var/log` se llena, solo afecta a esa partición y no al sistema raíz.                                     |
| Alertas con umbral en `df`      | Un script o monitorización que avise cuando el uso supere, por ejemplo, el 80%.                               |

---

## 4. Fase 2: Auditoría, limpieza e instalación

### 4.1 Auditoría inicial

```bash
{
echo "=== PAQUETES (dpkg) ==="; dpkg -l
echo "=== SNAPS ==="; snap list 2>&1
echo "=== SERVICIOS ACTIVOS ==="; systemctl list-units --type=service --state=running
echo "=== SERVICIOS HABILITADOS ==="; systemctl list-unit-files --type=service --state=enabled
} > auditoria_inicial.txt

ls -lh
wc -l auditoria_inicial.txt
grep "===" auditoria_inicial.txt
```

Se generó `auditoria_inicial.txt` (unas 1034 líneas, 146 KB) con paquetes, snaps, servicios activos y servicios habilitados.

### 4.2 Saneamiento (mínimo 2 paquetes o servicios)

Se busca qué hay realmente instalado:

```bash
apt list --installed 2>/dev/null | grep -Ei "modemmanager|avahi|cups|bluez|telnet|multipath"
```

Candidatos habituales: `modemmanager`, `avahi-daemon`, `cups`, `bluez`, `telnet`, `multipath-tools`.

**Qué NO tocar**

- `openssh-server`: es el acceso remoto a la VM.
- `snapd`: se necesita más adelante.

Eliminación aplicada a `modemmanager`:

```bash
sudo systemctl stop modemmanager && sudo systemctl disable modemmanager
sudo apt purge -y modemmanager
sudo apt autoremove --purge -y
sudo apt clean
```

El `purge` eliminó `modemmanager` y el `autoremove` retiró 12 paquetes de dependencias huérfanas (libqmi, libmbim, usb-modeswitch, tcl, etc.), liberando unos 7 MB.

> Atención: el enunciado exige **mínimo 2** paquetes o servicios. Las capturas solo muestran la eliminación de `modemmanager` (más sus dependencias). Para cumplir el mínimo, eliminar al menos otro candidato, por ejemplo `telnet` (`sudo apt purge -y telnet inetutils-telnet`) o `multipath-tools`, y documentarlo con captura.

### 4.3 Justificación para la memoria

Estructura para cada elemento: qué es, por qué no hace falta aquí y qué riesgo evita. Se justifican solo los que realmente se eliminan.

| Paquete / servicio | Qué es                                                   | Justificación                                                                                                                                                   |
| ------------------ | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `modemmanager`     | Gestiona módems móviles 3G/4G                            | Una VM no tiene módem. Consume recursos y es un servicio con acceso al bus del sistema que no aporta nada: reducción de superficie de ataque y de consumo.      |
| `avahi-daemon`     | Descubrimiento de servicios en red local (mDNS/Zeroconf) | Anuncia el equipo y sus servicios sin que nadie lo pida; ha tenido vulnerabilidades. En un servidor con IP fija no hace falta: seguridad.                       |
| `cups`             | Servidor de impresión                                    | Un servidor sin impresoras no lo necesita. Abre el puerto 631 y ha tenido vulnerabilidades graves: seguridad y consumo.                                         |
| `bluez`            | Pila Bluetooth                                           | Una VM no tiene Bluetooth. Servicio inútil que amplía la superficie de ataque.                                                                                  |
| `telnet`           | Cliente de conexión remota sin cifrar                    | Transmite usuario y contraseña en texto plano. Se sustituye por SSH, que sí cifra: seguridad.                                                                   |
| `multipath-tools`  | Gestión de múltiples rutas a un mismo disco (SAN)        | Solo tiene sentido con almacenamiento en red redundante. En discos virtuales simples consume recursos y puede interferir con los discos: consumo y estabilidad. |

### 4.4 Stack DAW

```bash
sudo apt update
sudo apt install -y curl git apache2
sudo systemctl status apache2
curl -I http://localhost
```

- Apache 2.4.66 queda activo y habilitado. El aviso `Could not reliably determine the server's fully qualified domain name` es informativo y se evita definiendo `ServerName`.
- `node` se instala con `sudo snap install node --classic` (comando independiente de `curl`).
- Alternativa con Docker: `sudo snap install docker`.

### 4.5 Logs y rutas críticas

```bash
ls /var/log/apt/
tail -n 30 /var/log/apt/history.log
tail -n 30 /var/log/dpkg.log
ls /var/log/apache2/
```

| Ruta                       | Contenido                                                                                        |
| -------------------------- | ------------------------------------------------------------------------------------------------ |
| `/var/www/html`            | Web                                                                                              |
| `/etc/apache2/`            | Configuración de Apache                                                                          |
| `/var/log/apache2/`        | Logs (`access.log`, `error.log`, `other_vhosts_access.log`)                                      |
| `/var/snap/` y `~/snap/`   | Datos de los snaps                                                                               |
| `/var/log/apt/history.log` | Historial de instalaciones y desinstalaciones (`purge modemmanager`, `install curl git apache2`) |
| `/var/log/dpkg.log`        | Detalle de paquetes instalados/configurados                                                      |

---

## 5. Fase 3: Backup automatizado

### 5.1 Script `/usr/local/bin/backup_web.sh`

Las rutas se dejan como variables al principio para que el script sea más limpio y reutilizable.

```bash
#!/bin/bash
# backup_web.sh - Copia de seguridad diaria del directorio web
set -euo pipefail
ORIGEN="/var/www/html"          # directorio a respaldar
DESTINO="/backups"              # disco secundario de backups
FECHA=$(date +%F)               # formato 2026-12-09
ARCHIVO="backup_${FECHA}.tar.gz"
TMP="/tmp/${ARCHIVO}"
LOG="/var/log/backup_web.log"

# 1) Comprimir el directorio web
tar -czf "$TMP" -C "$(dirname "$ORIGEN")" "$(basename "$ORIGEN")"
# 2) Mover el archivo al disco de backups
mv "$TMP" "${DESTINO}/${ARCHIVO}"
# 3) Registrar el resultado
echo "$(date '+%F %T') Backup OK: ${DESTINO}/${ARCHIVO}" >> "$LOG"
```

Puesta en marcha y prueba manual:

```bash
sudo chmod +x /usr/local/bin/backup_web.sh
sudo /usr/local/bin/backup_web.sh
ls -lh /backups
```

### 5.2 Cron a las 02:00

```bash
sudo crontab -e
```

Línea añadida:

```cron
0 2 * * * /usr/local/bin/backup_web.sh >> /var/log/backup_cron.log 2>&1
```

Comprobaciones:

```bash
sudo crontab -l
systemctl is-active cron
timedatectl
grep CRON /var/log/syslog
```

Para probarlo sin esperar, se pone temporalmente la hora del minuto siguiente y se revisa el syslog; después se vuelve a `0 2`.

**Zona horaria**: la MV estaba en `Etc/UTC`, así que el cron de las 02:00 se habría ejecutado a las 03:00 hora de Madrid en invierno. Se corrigió:

```bash
sudo timedatectl set-timezone Europe/Madrid
sudo systemctl restart cron
timedatectl
```

### 5.3 Verificación de los backups

```bash
ls -lh /backups
tar -tzf /backups/backup_$(date +%F).tar.gz
sudo cat /var/log/backup_web.log
```

Se generaron `backup_2026-12-11.tar.gz` y `backup_2026-12-13.tar.gz` (3,2 KB cada uno), y el log registra cada ejecución con `Backup OK`.

### 5.4 Documento 3-2-1-1-0 (una página)

| Regla                   | Aplicación al proyecto                                                                                                                  | Estado                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **3 copias**            | Producción (`/var/www/html`, disco `sdb`), copia local `/backups` (disco `sdc`, diaria a las 02:00 con `backup_web.sh` por cron) y nube | 2 de 3 hechas; nube propuesta                            |
| **2 soportes**          | Disco local y nube; NAS o servidor aparte al escalar                                                                                    | Parcial                                                  |
| **1 offsite**           | Bucket S3/B2 en otra ubicación geográfica                                                                                               | Propuesta                                                |
| **1 offline/inmutable** | Object Lock (WORM) o USB/cinta desconectado en air-gap                                                                                  | Propuesta                                                |
| **0 errores**           | `sha256sum`, restauración de prueba y alertas del cron                                                                                  | Verificación y restauración probadas; alertas propuestas |

**Anti-ransomware (propuesto):** credenciales de backup distintas a las del servidor y con permiso solo de escritura, MFA en la cuenta de la nube y versionado para recuperar una versión anterior si la actual se cifra.

**Limitación actual:** `sdb` y `sdc` están en la misma máquina virtual, así que un fallo del anfitrión afectaría a producción y a la copia local a la vez.

> Lo no implementado (nube, offsite, inmutable) se marca como propuesta: hoy solo existen producción, copia local, cron y verificación.

Comandos de demostración:

```bash
# Verificar integridad
sha256sum /backups/backup_$(date +%F).tar.gz > /tmp/backup.sha256
sha256sum -c /tmp/backup.sha256

# Prueba de restauración
mkdir /tmp/restauracion
tar -xzf /backups/backup_$(date +%F).tar.gz -C /tmp/restauracion
diff -r /var/www/html /tmp/restauracion/html && echo "Restauración correcta"
```

---

## 6. Fase 4: Hibridación cloud

### 6.1 Ventajas y problemas

- **Ventajas**: acceso a los datos desde cualquier lugar, ampliación sencilla del almacenamiento sin discos físicos y copias redundantes por si ocurre un fallo.
- **Problemas**: descargar muchos datos puede suponer costes adicionales, requiere buena conexión a Internet y hay que cumplir la normativa de privacidad (RGPD), más aún si los datos salen de la UE.
- **Local vs nube**: las soluciones locales son mejores para recuperar grandes volúmenes porque trabajan por la red interna (LAN), más rápida y sin depender de Internet. La nube es más adecuada para conservar copias a largo plazo fuera de las instalaciones.

### 6.2 Opción B: simulación con MinIO (sin cuenta real)

Instalar y arrancar MinIO:

```bash
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio && sudo mv minio /usr/local/bin/
sudo mkdir -p /srv/minio-data
MINIO_ROOT_USER=admin MINIO_ROOT_PASSWORD='CambiaEstaClave123' \
  minio server /srv/minio-data --console-address ":9001"
```

Dejarlo corriendo en otra terminal, o como servicio systemd si debe sobrevivir a reinicios. En otra terminal:

```bash
sudo apt install -y rclone
sudo rclone config create minio s3 provider=Minio \
  access_key_id=admin secret_access_key='CambiaEstaClave123' \
  endpoint=http://127.0.0.1:9000
sudo rclone mkdir minio:bucket-daw
```

Se usa `sudo` con rclone porque cron se ejecuta como root y necesita ese mismo `rclone.conf`.

Línea que se añade al final de `backup_web.sh`, antes del log:

```bash
rclone copy "${DESTINO}/${ARCHIVO}" minio:bucket-daw
```

Comprobación:

```bash
sudo rclone ls minio:bucket-daw
```

> La contraseña `CambiaEstaClave123` es de ejemplo: debe cambiarse y no subirse a repositorios.

### 6.3 Opción A: servicio real (Backblaze B2 o AWS S3)

Usar `sudo rclone config` (modo interactivo) en lugar de MinIO, con una _application key_ limitada al bucket. La línea `rclone copy` es la misma, cambiando `minio:` por el nombre del remote.

---

## 7. Incidencias y errores encontrados

| Nº  | Incidencia                                                                  | Causa                                                                                   | Solución                                                                                                       |
| --- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| 1   | `ssh.service` en estado `inactive (dead)` tras instalar                     | El servicio se activa mediante `ssh.socket`                                             | Comprobar `ssh.socket` o ejecutar `sudo systemctl enable --now ssh`                                            |
| 2   | `ufw status` devuelve `inactive`                                            | El cortafuegos no está habilitado                                                       | Tras permitir SSH: `sudo ufw enable`                                                                           |
| 3   | `sdb` aparece con 10 GB en lugar de 5 GB                                    | Disco creado con otro tamaño                                                            | Documentarlo en la memoria o recrear el disco                                                                  |
| 4   | `failed to stop modemmanager.service: Unit modemmanager.service not loaded` | El servicio no estaba cargado                                                           | No es crítico; se continuó con `apt purge`                                                                     |
| 5   | `curl: option --classic: is unknown`                                        | Se mezclaron dos comandos en una línea (`curl ... sudo snap install node --classic`)    | Ejecutarlos por separado                                                                                       |
| 6   | `node --version` falla: `cannot parse /etc/fstab: ... PARTLABEL="primary"`  | En `/etc/fstab` se pegó la salida cruda de `blkid` en vez de entradas con formato fstab | Sustituir esas líneas por entradas `UUID=... /punto ext4 defaults,nofail 0 2` y validar con `findmnt --verify` |
| 7   | `tar: command not found` al probar el backup                                | Error al escribir el comando (comando mal tecleado)                                     | Repetir el comando correctamente                                                                               |
| 8   | Backup del día 13 con hora distinta en `ls` (10:55 / 11:55)                 | Cambio de zona horaria de UTC a Europe/Madrid                                           | Fijar la zona antes de programar el cron y reiniciar `cron`                                                    |
| 9   | Línea `rclone copy "𝐷𝐸𝑆𝑇𝐼𝑁𝑂/{ARCHIVO}"` del enunciado aparece corrupta      | Formato del PDF                                                                         | Usar `"${DESTINO}/${ARCHIVO}"`                                                                                 |

---

## 8. Conclusiones

- Se montó un servidor Ubuntu con dos discos dedicados (web y backups), particionados en GPT y formateados en ext4, con montaje persistente por UUID y TRIM semanal.
- Se auditó el sistema, se eliminaron servicios innecesarios y se instaló el stack web (Apache, curl, git).
- Se automatizó el backup diario del directorio web con un script y cron, con verificación por `sha256sum` y prueba de restauración.
- Se planteó la estrategia 3-2-1-1-0 y se preparó la extensión a la nube con MinIO y rclone.
- Mejoras pendientes: backup offsite real y copia inmutable, alertas por fallo del cron, rotación de backups antiguos, activar `ufw` y corregir `/etc/fstab`.
