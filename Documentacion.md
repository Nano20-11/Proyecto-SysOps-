# Documentación: 3.3. Proyecto SysOps

Documentación paso a paso de la práctica **SI 3.3 Proyecto SysOps**, siguiendo el orden del enunciado: requisitos, Fase 0 (equipos y preparación de la MV), Fase 1 (almacenamiento), Fase 2 (auditoría, limpieza e instalación), Fase 3 (backup automatizado) y Fase 4 (hibridación cloud).

---

## Índice

1. [Requisitos técnicos mínimos](#requisitos-técnicos-mínimos)
2. [Fase 0: Equipos](#fase-0-equipos)
3. [Preparación de la máquina virtual](#preparación-de-la-máquina-virtual)
4. [Fase 1: Almacenamiento](#fase-1-almacenamiento)
5. [Fase 2: Auditoría, limpieza e instalación](#fase-2-auditoría-limpieza-e-instalación)
6. [Fase 3: Backup automatizado](#fase-3-backup-automatizado)
7. [Fase 4: Hibridación Cloud, el salto a DevOps](#fase-4-hibridación-cloud-el-salto-a-devops)
8. [Anexo: incidencias y puntos a corregir](#anexo-incidencias-y-puntos-a-corregir)

---

## Requisitos técnicos mínimos

- **Hipervisor:** VirtualBox.
- **Sistema operativo:** Ubuntu Server.
- **Hardware virtual:** la MV base debe contar con un disco principal para el SO y dos discos duros virtuales adicionales (limpios) de 5 GB cada uno para las prácticas de almacenamiento.

**Entorno real de la práctica**

| Dato             | Valor                                                              |
| ---------------- | ------------------------------------------------------------------ |
| Nombre de la MV  | `Proyecto-SysOps`                                                  |
| Usuario de la MV | `usuario`                                                          |
| Sistema          | Ubuntu 26.04.1 LTS (kernel 7.0.0-48-generic)                       |
| Red              | Adaptador puente, interfaz `enp0s3`, IP `10.1.8.32`                |
| `sda`            | 25 GB, disco del sistema (`sda1` BIOS boot, `sda2` montado en `/`) |
| `sdb`            | 10 GB, disco para la web                                           |
| `sdc`            | 5 GB, disco para backups                                           |

---

## Fase 0: Equipos

Equipos de 3 personas. Reparto sugerido:

| Persona | Responsabilidad                  |
| ------- | -------------------------------- |
| 1       | Almacenamiento (Fase 1)          |
| 2       | Auditoría e instalación (Fase 2) |
| 3       | Backups y nube (Fases 3 y 4)     |

La memoria la revisan entre todos.

---

## Preparación de la máquina virtual

### 1. Crear la MV con Ubuntu Server e instalarlo con SSH activado

Comandos ejecutados dentro de la MV:

```bash
sudo apt install openssh-server
sudo systemctl status ssh
sudo ufw allow ssh
sudo ufw status
```

![Instalación de openssh-server](capturas/01-instalar-openssh.png)

![Estado del servicio ssh](capturas/02-estado-ssh.png)

![Regla ufw para SSH y estado del cortafuegos](capturas/03-ufw-allow-ssh.png)

Resultados observados:

- `ssh.service` aparece como `inactive (dead)` y `disabled`, con `TriggeredBy: ssh.socket` (se activa por socket).
- `ufw allow ssh` añade las reglas IPv4 e IPv6 (`Rules updated` / `Rules updated (v6)`). Al repetirlo responde `Skipping adding existing rule`.
- `ufw status` indica `Status: inactive`: la regla queda preparada, pero el cortafuegos no está habilitado.

**Comprobación de la red**

```bash
ip a
```

![Salida de ip a](capturas/04-ip-a.png)

- Con la red en NAT la interfaz `enp0s3` tenía `10.0.2.15/24`.
- En VirtualBox: _Configuración > Red > Adaptador 1 > Habilitar adaptador de red > Conectar a: Adaptador puente_ (nombre `eno1`, tipo Intel PRO/1000 MT Desktop, modo promiscuo: Denegar, cable conectado).

![VirtualBox: botón Configuración de Proyecto-SysOps](capturas/05-virtualbox-configuracion.png)

![VirtualBox: adaptador puente](capturas/06-virtualbox-red-puente.png)

- Tras el cambio la MV obtiene `10.1.8.32`.

**Conexión por SSH desde el anfitrión**

```bash
ssh usuario@10.1.8.32
```

![Conexión SSH desde el anfitrión](capturas/07-ssh-desde-anfitrion.png)

Al primer acceso se acepta la huella ED25519 (`yes`), se introduce la contraseña y aparece el mensaje de bienvenida de Ubuntu 26.04.1 LTS (uso de `/`: 14,4 % de 24,44 GB, memoria 6 %, 15 actualizaciones pendientes más adelante).

### 2. Apagar la MV y añadir dos discos VDI de 5 GB

En _Configuración > Almacenamiento_, añadir dos discos VDI en el controlador SATA, sin formatear. Se comprueba con:

```bash
lsblk
```

![lsblk con los dos discos añadidos](capturas/08-lsblk-discos-anadidos.png)

Salida relevante: `sda` 25G (disco del sistema), `sdb` 10G, `sdc` 5G y `sr0` 2,7G (unidad óptica), además de los dispositivos `loop` de los snaps.

### 3. Emular SSD (necesario para que TRIM funcione en VirtualBox)

Con la MV apagada, desde el anfitrión:

```bash
VBoxManage storageattach "NOMBRE_MV" --storagectl "SATA" --port 1 --device 0 \
  --type hdd --medium disco1.vdi --nonrotational on --discard on
VBoxManage storageattach "NOMBRE_MV" --storagectl "SATA" --port 2 --device 0 \
  --type hdd --medium disco2.vdi --nonrotational on --discard on
```

Hay que ajustar el nombre del controlador, los puertos y los ficheros `.vdi` a los de la MV propia.

---

## Fase 1: Almacenamiento

### 1. Detectar, particionar (GPT) y formatear

Detección de los discos:

```bash
lsblk
sudo fdisk -l
```

![lsblk al inicio de la Fase 1](capturas/09-lsblk-fase1.png)

![Salida de sudo fdisk -l](capturas/10-fdisk-l.png)

`fdisk -l` confirma: `sda` 25 GiB con tabla GPT (`sda1` 1 MiB BIOS boot y `sda2` 25 GiB Linux filesystem), `sdb` 10 GiB y `sdc` 5 GiB, ambos sin particiones. Hay que comprobar que los discos nuevos **no son `sda`**, que es el del sistema.

Particionado y formateo:

```bash
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 0% 100%
sudo parted /dev/sdc --script mklabel gpt mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L web /dev/sdb1
sudo mkfs.ext4 -L backups /dev/sdc1
```

![Particionado con parted y formateo con mkfs.ext4](capturas/11-parted-mkfs.png)

- `mkfs.ext4` crea el sistema de ficheros con journal de 16384 bloques en ambos discos (`sdb1`: 2 620 928 bloques de 4 KiB y 655 360 inodos; `sdc1`: 1 310 208 bloques y 327 680 inodos).
- Etiquetas: `web` para `sdb1` y `backups` para `sdc1`.

**Justificación para la memoria:** GPT en lugar de MBR por ser el estándar actual, y ext4 por ser estable, con journaling y compatible con TRIM.

### 2. Montaje permanente

Crear los puntos de montaje y obtener los UUID:

```bash
sudo mkdir -p /var/www/html /backups
sudo blkid /dev/sdb1 /dev/sdc1
sudo nano /etc/fstab
```

![Creación de puntos de montaje y blkid](capturas/12-mkdir-blkid.png)

![Edición de /etc/fstab](capturas/13-fstab.png)

Entradas en `/etc/fstab` (por UUID, sustituyendo los valores de `blkid`):

```fstab
UUID=<uuid-sdb1>  /var/www/html  ext4  defaults,nofail  0  2
UUID=<uuid-sdc1>  /backups       ext4  defaults,nofail  0  2
```

Probar **antes** de reiniciar, para no dejar la MV sin arrancar:

```bash
sudo mount -a
findmnt --verify
df -hT
sudo reboot
```

Tras reiniciar, volver a comprobar con `df -hT`. Hay que **montar antes de instalar Apache** para que el `index.html` no quede oculto bajo el montaje.

### 3. TRIM

```bash
sudo fstrim -av
sudo systemctl enable --now fstrim.timer
sudo systemctl list-timers | grep fstrim
sudo systemctl status fstrim.timer
```

![fstrim y fstrim.timer](capturas/14-fstrim-timer.png)

- `fstrim -av` recortó unos 19,9 GiB (21 369 413 632 bytes) en `/` (`/dev/sda2`).
- `fstrim.timer` queda `enabled` y `active (waiting)`, con ejecución semanal ("Discard unused filesystem blocks once a week").

### 4. Informe de estado y simulación de logs al 100%

Informe de estado:

```bash
df -hT > informe_almacenamiento.txt
sudo du -sh /var/log/* | sort -h >> informe_almacenamiento.txt
cat informe_almacenamiento.txt
```

![Informe de estado del almacenamiento](capturas/15-informe-almacenamiento.png)

El informe muestra `/dev/sda2` ext4 de 25G con 4,2G usados (18 %) y el tamaño de cada elemento de `/var/log`, siendo `/var/log/journal` (81M), `syslog` (1,3M) e `installer` (1,1M) los mayores.

**Simulación segura, sin llenar el disco real** (se usa un `tmpfs` de 10 MB):

```bash
sudo mkdir /mnt/test
sudo mount -t tmpfs -o size=10M tmpfs /mnt/test
sudo dd if=/dev/zero of=/mnt/test/app.log bs=1M count=20
df -h /mnt/test
sudo umount /mnt/test
```

![Simulación de disco al 100% con tmpfs](capturas/16-simulacion-100.png)

![Desmontaje de /mnt/test](capturas/17-umount-test.png)

`dd` falla con `No space left on device` y `df -h` muestra `10M 10M 0 100%`, que es lo buscado.

### Qué explicar en la memoria

**Qué pasa si `/var/log` llega al 100%:**

- Los servicios no pueden escribir logs y pueden fallar o bloquearse: Apache, bases de datos y rsyslog.
- `apt` da errores al instalar o actualizar, porque también escribe en `/var`.
- Se pierde trazabilidad: no queda registro de lo que ocurre, lo que dificulta diagnosticar incidencias y auditar la seguridad.

**Medidas preventivas:**

| Medida                          | Cómo funciona                                                                                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `logrotate`                     | Rota, comprime y elimina logs antiguos según reglas en `/etc/logrotate.d/`. Se ejecuta a diario.              |
| `journalctl --vacuum-size=200M` | Limita el diario de systemd a 200 MB, borrando lo más antiguo. Comando: `sudo journalctl --vacuum-size=200M`. |
| Partición separada para logs    | Si `/var/log` se llena, solo afecta a esa partición y no al sistema raíz.                                     |
| Alertas con umbral en `df`      | Un script o monitorización que avise cuando el uso supere, por ejemplo, el 80%.                               |

---

## Fase 2: Auditoría, limpieza e instalación

### 1. Auditoría inicial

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

![Generación de auditoria_inicial.txt](capturas/18-auditoria-inicial.png)

![Comprobación de la auditoría](capturas/19-auditoria-comprobacion.png)

Se genera `auditoria_inicial.txt` (146 KB, 1034 líneas) junto a `informe_almacenamiento.txt` (1,5 KB). El `grep` muestra las cuatro secciones: paquetes, snaps, servicios activos y servicios habilitados.

### 2. Saneamiento (mínimo 2 paquetes o servicios)

Mirar qué hay realmente instalado y elegir:

```bash
apt list --installed 2>/dev/null | grep -Ei "modemmanager|avahi|cups|bluez|telnet|multipath"
```

![Paquetes candidatos instalados](capturas/20-apt-list-candidatos.png)

Resultado: aparecen `inetutils-telnet`, `libavahi-client3`, `libavahi-common-data`, `libavahi-common3`, `libcups2t64`, `libmultipath0`, `modemmanager` y `multipath-tools` (todos marcados `[instalado, automático]`).

Candidatos habituales: `modemmanager` (inútil en un servidor virtual), `avahi-daemon`, `cups`, `bluez`, `telnet`.

**Qué NO tocar**

- `openssh-server`: es el acceso remoto a la VM.
- `snapd`: la práctica indica que se necesitará después.

**Eliminación realizada**

```bash
sudo systemctl stop modemmanager && sudo systemctl disable modemmanager
sudo apt purge -y modemmanager
sudo apt autoremove --purge -y
sudo apt clean
```

![Parada y purge de modemmanager](capturas/21-purge-modemmanager.png)

![apt autoremove --purge](capturas/22-autoremove.png)

- `systemctl stop` avisa `Unit modemmanager.service not loaded`, sin impacto.
- `apt purge` elimina `modemmanager` (1 paquete, libera 5 251 kB) y avisa de 15 paquetes automáticos que ya no son necesarios.
- `apt autoremove --purge` elimina 12 paquetes de dependencias (`libflashrom1`, `libftdi1-2`, `libjcat1`, `libjson-glib-1.0-0`, `libjson-glib-1.0-common`, `libmbim-utils`, `libqmi-utils`, `libtcl8.6`, `tcl`, `tcl8.6`, `usb-modeswitch`, `usb-modeswitch-data`), liberando 7 258 kB.
- `apt clean` limpia la caché de paquetes.

> El enunciado pide mínimo 2 paquetes o servicios. Las capturas solo muestran la eliminación de `modemmanager`. Para cumplir el mínimo hay que eliminar y documentar al menos uno más (por ejemplo `inetutils-telnet` o `multipath-tools`, que figuran como instalados).

**Justificación para la memoria**

Se justifican solo los dos o más que realmente se eliminan, con la misma estructura: qué es, por qué no hace falta aquí y qué riesgo evita.

| Paquete / servicio | Qué es                                                   | Justificación                                                                                                                                                   |
| ------------------ | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `modemmanager`     | Gestiona módems móviles 3G/4G                            | Una VM no tiene módem. Consume recursos y es un servicio con acceso al bus del sistema que no aporta nada: reducción de superficie de ataque y consumo.         |
| `avahi-daemon`     | Descubrimiento de servicios en red local (mDNS/Zeroconf) | Anuncia el equipo y sus servicios en la red sin que nadie lo pida; ha tenido vulnerabilidades. En un servidor con IP fija no hace falta: seguridad.             |
| `cups`             | Servidor de impresión                                    | Un servidor sin impresoras no lo necesita. Abre un puerto (631) y ha tenido vulnerabilidades graves: seguridad y consumo.                                       |
| `bluez`            | Pila Bluetooth                                           | Una VM no tiene Bluetooth. Servicio inútil que además amplía la superficie de ataque.                                                                           |
| `telnet`           | Cliente de conexión remota sin cifrar                    | Transmite usuario y contraseña en texto plano. Se sustituye por SSH, que sí cifra: seguridad.                                                                   |
| `multipath-tools`  | Gestión de múltiples rutas a un mismo disco (SAN)        | Solo tiene sentido con almacenamiento en red redundante. En discos virtuales simples consume recursos y puede interferir con los discos: consumo y estabilidad. |

Estado en este proyecto: eliminado `modemmanager`; el resto son candidatos y solo deben incluirse en la memoria los que realmente se eliminen.

### 3. Stack DAW

```bash
sudo apt update
sudo apt install -y curl git apache2
sudo systemctl status apache2
curl -I http://localhost
sudo snap install node --classic
node --version
```

![apt update](capturas/23-apt-update.png)

![Instalación de curl, git y apache2](capturas/24-apt-install-apache.png)

![Estado de apache2](capturas/25-apache-status.png)

![Error al mezclar curl y snap install node](capturas/26-error-curl-snap.png)

![Error de node por /etc/fstab](capturas/27-error-node-fstab.png)

- `apt update` informa de que se pueden actualizar 15 paquetes (`apt list --upgradable`).
- Apache 2.4.66 queda `active (running)` y `enabled`. El aviso `Could not reliably determine the server's fully qualified domain name` se resuelve definiendo `ServerName` (informativo).
- `curl -I http://localhost` y `sudo snap install node --classic` son **dos comandos distintos** y deben ejecutarse por separado.
- Alternativa con Docker: `sudo snap install docker`.

### 4. Logs y rutas críticas

```bash
ls /var/log/apt/
tail -n 30 /var/log/apt/history.log
tail -n 30 /var/log/dpkg.log
ls /var/log/apache2/
```

![Contenido de /var/log/apt/](capturas/28-ls-var-log-apt.png)

![Historial de apt (history.log)](capturas/29-apt-history-log.png)

![Últimas líneas de dpkg.log](capturas/30-dpkg-log.png)

![Logs de Apache](capturas/31-ls-apache-logs.png)

- `/var/log/apt/` contiene `eipp.log.xz`, `history.log` y `term.log`.
- `history.log` registra las actualizaciones automáticas de `unattended-upgrade` (11/12/2026), el `purge` de `modemmanager`, el `autoremove -y` y la instalación de `curl git apache2` solicitada por `usuario`.
- `dpkg.log` muestra el detalle de la instalación y configuración de `apache2`, `apache2-bin`, `apache2-utils`, `ufw`, `man-db` y `libc-bin`.
- `/var/log/apache2/` contiene `access.log`, `error.log` y `other_vhosts_access.log`.

**Rutas críticas**

| Ruta                     | Contenido               |
| ------------------------ | ----------------------- |
| `/var/www/html`          | Web                     |
| `/etc/apache2/`          | Configuración de Apache |
| `/var/log/apache2/`      | Logs de Apache          |
| `/var/snap/` y `~/snap/` | Datos de snaps          |

---

## Fase 3: Backup automatizado

### 1. Script `/usr/local/bin/backup_web.sh`

Antes de crearlo se comprueba que los discos están montados:

```bash
df -hT | grep -E "/backups|/var/www/html"
ls /var/www/html
```

Script (las rutas son variables al principio, lo que lo hace más limpio y reutilizable):

```bash
cat > /usr/local/bin/backup_web.sh << 'EOS'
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
EOS
```

![Creación del script backup_web.sh](capturas/32-script-backup.png)

Permisos y prueba manual:

```bash
sudo chmod +x /usr/local/bin/backup_web.sh
sudo /usr/local/bin/backup_web.sh
ls -lh /backups
```

![Permisos y primera ejecución del backup](capturas/33-primer-backup.png)

Resultado: `backup_2026-12-11.tar.gz` (3,2 KB). El directorio web solo contiene `index.html`.

### 2. Cron a las 02:00

```bash
sudo crontab -e
```

![Selección del editor en crontab -e](capturas/36-crontab-e.png)

![Línea de cron añadida](capturas/37-crontab-linea.png)

Se elige `/bin/nano` y se añade la línea:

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

![Comprobación con crontab -l](capturas/38-crontab-l.png)

![Servicio cron activo](capturas/34-cron-activo.png)

![timedatectl con zona horaria UTC](capturas/35-timedatectl-utc.png)

Para probarlo sin esperar, se pone temporalmente la hora del minuto siguiente, se revisa `grep CRON /var/log/syslog` y después se vuelve a `0 2`.

**Zona horaria.** `timedatectl` mostraba `Etc/UTC`, por lo que las 02:00 del cron serían las 03:00 en Madrid en invierno. Se corrige:

```bash
sudo timedatectl set-timezone Europe/Madrid
sudo systemctl restart cron
timedatectl
```

![Cambio de zona horaria a Europe/Madrid](capturas/44-zona-horaria-madrid.png)

Resultado: `Europe/Madrid (CET, +0100)`, reloj sincronizado y NTP activo.

**Verificación de los backups**

```bash
ls -lh /backups
tar -tzf /backups/backup_$(date +%F).tar.gz
sudo cat /var/log/backup_web.log
```

![Backups generados y cron activo](capturas/39-backups-y-cron.png)

![Contenido del tar y log de backups](capturas/40-contenido-tar-y-log.png)

- Existen `backup_2026-12-11.tar.gz` y `backup_2026-12-13.tar.gz` (3,2 KB cada uno).
- El contenido del tar es `html/` y `html/index.html`.
- `backup_web.log` registra tres ejecuciones `Backup OK` (11/12 a las 11:53 y 11:56, y 13/12 a las 10:55).

### 3. Documento 3-2-1-1-0 (máximo 1 página)

Comprobación previa antes de escribirlo:

```bash
df -hT | grep -E "/var/www/html|/backups"
ls -lh /backups
```

![Comprobación previa del documento 3-2-1-1-0](capturas/41-comprobacion-3-2-1.png)

| Regla                                | Aplicación al proyecto                                                                                                                                        | Estado                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **3 copias**                         | Producción (`/var/www/html`, disco `sdb`), copia local `/backups` (disco `sdc`, diaria a las 02:00 por cron con `backup_web.sh`) y copia en la nube           | 2 de 3 hechas; nube propuesta                            |
| **2 soportes distintos**             | Disco local y almacenamiento en la nube; NAS o servidor aparte al escalar                                                                                     | Parcial                                                  |
| **1 copia fuera de sitio (offsite)** | Bucket S3 o B2 en otra ubicación geográfica, para sobrevivir a un incidente que afecte a todo el servidor (incendio, robo, fallo del anfitrión)               | Propuesta                                                |
| **1 copia offline o inmutable**      | Bucket con Object Lock (WORM), o disco USB o cinta desconectado y rotado (air-gap): el ransomware no puede cifrar ni borrar una copia inaccesible o inmutable | Propuesta                                                |
| **0 errores**                        | `sha256sum`, pruebas de restauración periódicas y alertas si falla el cron                                                                                    | Verificación y restauración probadas; alertas propuestas |

**Limitación actual:** los dos discos (`sdb` y `sdc`) están en la misma máquina virtual, así que un fallo del anfitrión los afectaría a ambos. Al escalar se añadiría un NAS o un servidor aparte.

**Anti-ransomware (paso 6):** credenciales de backup distintas a las del servidor y con permiso solo de escritura, MFA en la cuenta de la nube y versionado, para poder recuperar una versión anterior si la actual se cifra.

> Se marca como "propuesta" lo que no está implementado (nube, offsite, inmutable). Hoy solo existen producción, copia local, cron y verificación.

**Comandos para demostrarlo**

```bash
# Verificar integridad
sha256sum /backups/backup_$(date +%F).tar.gz > /tmp/backup.sha256
sha256sum -c /tmp/backup.sha256        # -> backup_2026-12-13.tar.gz: OK

# Prueba de restauración
mkdir /tmp/restauracion
tar -xzf /backups/backup_$(date +%F).tar.gz -C /tmp/restauracion
diff -r /var/www/html /tmp/restauracion/html && echo "Restauración correcta"
```

![Verificación con sha256sum](capturas/42-sha256sum.png)

![Prueba de restauración](capturas/43-restauracion.png)

Ambas comprobaciones dieron resultado correcto (`OK` y `Restauración correcta`).

---

## Fase 4: Hibridación Cloud, el salto a DevOps

**Ventajas de la nube:** se puede acceder a los datos desde cualquier lugar, es fácil ampliar el almacenamiento sin necesidad de discos físicos y mantiene copias por si ocurriera algo.

**Problemas de la nube:** si se descargan muchos datos puede suponer costes adicionales, necesita buena conexión a Internet y hay que cumplir normas de privacidad (RGPD), más si los datos son de fuera de la UE.

**Local vs nube:** las soluciones locales son mejores para recuperar grandes cantidades de datos porque trabajan directamente a través de la red interna (LAN), que suele ser más rápida y no depende de Internet. En cambio, la nube es más adecuada para guardar copias de seguridad a largo plazo, ya que permite conservar los datos fuera de las instalaciones y protegerlos.

### Opción B (simulada con MinIO)

La más cómoda al no necesitar cuenta real.

```bash
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio && sudo mv minio /usr/local/bin/
sudo mkdir -p /srv/minio-data
MINIO_ROOT_USER=admin MINIO_ROOT_PASSWORD='CambiaEstaClave123' \
  minio server /srv/minio-data --console-address ":9001"
```

Se deja corriendo en otra terminal (o en un servicio systemd si se quiere que sobreviva a reinicios). Luego, en otra terminal:

```bash
sudo apt install -y rclone
sudo rclone config create minio s3 provider=Minio \
  access_key_id=admin secret_access_key='CambiaEstaClave123' \
  endpoint=http://127.0.0.1:9000
sudo rclone mkdir minio:bucket-daw
```

Se usa `sudo` en rclone porque cron se ejecuta como root y necesita ese mismo `rclone.conf`.

Línea que se añade al final del script, antes del log:

```bash
rclone copy "${DESTINO}/${ARCHIVO}" minio:bucket-daw
```

Comprobación:

```bash
sudo rclone ls minio:bucket-daw
```

> `CambiaEstaClave123` es una contraseña de ejemplo: hay que cambiarla y no subirla a ningún repositorio.

### Opción A (real con Backblaze B2 o AWS S3)

Se usa `sudo rclone config` (modo interactivo) en lugar de MinIO, con una _application key_ limitada al bucket. La línea `rclone copy` es la misma, cambiando `minio:` por el nombre del remote.

---

## Anexo: incidencias y puntos a corregir

| Nº  | Incidencia                                                                   | Causa                                                                                                                          | Solución                                                                                              |
| --- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| 1   | `ssh.service` en `inactive (dead)` tras instalar                             | El servicio se activa por `ssh.socket`                                                                                         | Comprobar `ssh.socket` o `sudo systemctl enable --now ssh`                                            |
| 2   | `ufw status` devuelve `inactive`                                             | Cortafuegos sin habilitar                                                                                                      | Tras permitir SSH, `sudo ufw enable`                                                                  |
| 3   | `sdb` tiene 10 GB en vez de 5 GB                                             | Disco creado con otro tamaño                                                                                                   | Indicarlo en la memoria o recrear el disco                                                            |
| 4   | `Unit modemmanager.service not loaded` al parar el servicio                  | El servicio no estaba cargado                                                                                                  | No es crítico; se continuó con `apt purge`                                                            |
| 5   | `curl: option --classic: is unknown`                                         | Dos comandos pegados en una línea (`curl ... sudo snap install node --classic`)                                                | Ejecutarlos por separado                                                                              |
| 6   | `node --version` falla con `cannot parse /etc/fstab ... PARTLABEL="primary"` | En `/etc/fstab` se pegó la salida cruda de `blkid` (con `LABEL`, `PARTLABEL`, `PARTUUID`) en vez de entradas con formato fstab | Sustituir esas líneas por `UUID=... /punto ext4 defaults,nofail 0 2` y validar con `findmnt --verify` |
| 7   | `tar: command not found` al probar el backup                                 | Comando mal tecleado                                                                                                           | Repetir el comando correctamente                                                                      |
| 8   | Hora distinta en los backups (10:55 / 11:55)                                 | Cambio de zona horaria de UTC a Europe/Madrid                                                                                  | Fijar la zona horaria antes de programar el cron y reiniciar `cron`                                   |
| 9   | Línea `rclone copy "𝐷𝐸𝑆𝑇𝐼𝑁𝑂/{ARCHIVO}"` corrupta en el enunciado             | Formato del documento                                                                                                          | Usar `"${DESTINO}/${ARCHIVO}"`                                                                        |
| 10  | Solo se evidencia 1 paquete eliminado (mínimo 2)                             | Falta eliminar otro candidato                                                                                                  | Eliminar y justificar al menos uno más (`telnet`, `multipath-tools`, etc.)                            |
