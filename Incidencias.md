# Incidencias durante la creación de la máquina virtual

Durante la creación de nuestra máquina virtual con Ubuntu Server en VirtualBox no nos ha salido ningún error. La instalación y la configuración se han realizado sin incidencias.

Aunque no hemos tenido problemas reales, a continuación se presentan las diez incidencias más comunes que pueden aparecer al crear una máquina virtual de Ubuntu Server en VirtualBox, junto con sus causas y posibles soluciones.

## Las 10 incidencias más comunes

1. Virtualización por hardware desactivada (VT-x / AMD-V)

Síntoma: Al intentar iniciar una máquina virtual aparece un error indicando que VT-x está desactivado. También puede ocurrir que VirtualBox solamente permita elegir sistemas operativos de 32 bits, aunque nuestro ordenador sea de 64 bits.

Causa: Esto suele pasar porque la virtualización del procesador viene desactivada por defecto en algunos ordenadores. Para que VirtualBox pueda funcionar correctamente, es necesario tener esta opción activada.

Solución:

Reiniciar el ordenador y entrar en la BIOS o UEFI. Normalmente se accede pulsando F2, F10, F12 o Supr al encenderlo.

Buscar una opción llamada Intel Virtualization Technology, VT-x, SVM Mode o AMD-V y activarla.

Guardar los cambios y reiniciar el equipo.

También podemos comprobar si está activada desde Windows, entrando en el Administrador de tareas, en Rendimiento y después en CPU. Allí aparecerá si la virtualización está habilitada.

2. Conflictos con Hyper-V o WSL2 en Windows

Síntoma: La máquina virtual no consigue arrancar, funciona demasiado lenta o se queda bloqueada. En algunos casos aparece un error llamado VERR_NEM_VM_CREATE_FAILED.

Causa: Algunos programas y funciones de Windows, como Hyper-V, WSL2 o Docker Desktop, utilizan la virtualización del ordenador. Esto puede provocar conflictos con VirtualBox y hacer que no funcione correctamente.

Solución:

Entrar en Activar o desactivar las características de Windows y desmarcar Hyper-V, Plataforma de máquina virtual, Plataforma del hipervisor de Windows y Subsistema de Windows para Linux, si no se necesitan.

También se puede desactivar Integridad de memoria desde Seguridad de Windows, en el apartado Aislamiento del núcleo.

Si necesitamos seguir utilizando Hyper-V, podemos mantenerlo, aunque VirtualBox podría funcionar con un rendimiento menor.

Otra opción es abrir la consola como administrador y ejecutar bcdedit /set hypervisorlaunchtype off. Después hay que reiniciar el ordenador.

3. La ISO no arranca (No bootable medium found)

Síntoma: Al iniciar la máquina virtual aparece una pantalla negra o un mensaje que indica que no se encuentra ningún dispositivo desde el que arrancar.

Causa: Normalmente ocurre porque no hemos añadido correctamente la imagen ISO, porque el orden de arranque no es el adecuado o porque el archivo descargado está dañado.

Solución:

Entrar en la configuración de VirtualBox y acceder al apartado Almacenamiento.

Seleccionar la unidad óptica y cargar el archivo ISO que queremos instalar.

Comprobar en Sistema y Placa base que la unidad óptica esté por encima del disco duro en el orden de arranque.

Si sigue sin funcionar, comprobar que la ISO se haya descargado correctamente. Para ello podemos comparar su código SHA256 con el que aparece en la página oficial de Ubuntu.

En Windows podemos comprobarlo con este comando:

certutil -hashfile ubuntu.iso SHA256

Si el resultado no coincide, lo mejor es volver a descargar el archivo.

4. Problemas para conectarse por SSH desde el ordenador principal

Síntoma: Intentamos conectarnos a la máquina virtual mediante SSH, pero aparece un mensaje como Connection timed out o Connection refused.

Causa: Esto puede ocurrir porque VirtualBox utiliza NAT, que permite a la máquina virtual conectarse a Internet, pero no permite que el ordenador principal se conecte directamente a ella. También puede ser que el servicio SSH no esté instalado o que el firewall esté bloqueando la conexión.

Solución:

Podemos solucionar este problema de varias formas:

Adaptador puente: permite que la máquina virtual tenga una dirección IP dentro de la misma red que nuestro ordenador.

NAT con reenvío de puertos: podemos configurar VirtualBox para que las conexiones que lleguen al puerto 2222 del ordenador principal se dirijan al puerto 22 de la máquina virtual.

Adaptador solo-anfitrión: crea una conexión privada entre nuestro ordenador y la máquina virtual.

También debemos comprobar dentro de Ubuntu que SSH esté instalado y funcionando. Para ello podemos utilizar:

sudo apt install openssh-server
sudo systemctl status ssh
sudo ufw status

5. La máquina virtual no tiene conexión a Internet o no recibe una IP

Síntoma: Al ejecutar el comando ping no obtenemos respuesta o al utilizar ip a vemos que la interfaz de red no tiene una dirección IP asignada.

Causa: Puede deberse a que el adaptador de red esté desactivado, a que la opción de cable conectado no esté marcada o a que la configuración de red de Ubuntu tenga algún error.

Solución:

Entrar en Configuración de VirtualBox y después en Red para comprobar que el adaptador esté activado.

Revisar que la opción Cable conectado esté marcada.

Si estamos utilizando el modo puente, asegurarnos de haber seleccionado la tarjeta de red que estamos utilizando realmente.

Dentro de Ubuntu podemos ejecutar ip a para comprobar el nombre de nuestra interfaz de red.

Si el problema está en la configuración de Netplan, revisar los archivos de /etc/netplan/, teniendo cuidado con los espacios y la sangría.

Una vez corregido, podemos aplicar los cambios con:

sudo netplan apply

6. Después de instalar Ubuntu vuelve a aparecer el instalador

Síntoma: Terminamos de instalar Ubuntu Server y, al reiniciar la máquina virtual, vuelve a aparecer la pantalla inicial de instalación.

Causa: Esto suele pasar porque el archivo ISO sigue conectado a la máquina virtual y VirtualBox vuelve a arrancar desde él en lugar de hacerlo desde el disco duro donde hemos instalado Ubuntu.

Solución:

Apagar la máquina virtual y entrar en Configuración.

Ir al apartado Almacenamiento y quitar el archivo ISO de la unidad óptica.

Comprobar en Sistema que el disco duro esté colocado primero en el orden de arranque.

Volver a iniciar la máquina virtual.

De esta manera debería arrancar directamente el Ubuntu que acabamos de instalar.

7. Falta de recursos en la máquina virtual (RAM, CPU o espacio en disco)

Síntoma: La instalación tarda demasiado, Ubuntu funciona muy lento, aparecen errores relacionados con la memoria o no hay suficiente espacio para completar la instalación.

Causa: Esto ocurre cuando hemos asignado pocos recursos a la máquina virtual. Aunque sea un sistema virtual, necesita memoria RAM, procesador y espacio de almacenamiento para funcionar correctamente.

Solución:

Asignar como mínimo 2 GB de RAM.

Utilizar entre 1 y 2 procesadores, dependiendo de las características de nuestro ordenador.

Crear un disco virtual de unos 20-25 GB como mínimo.

Si elegimos un disco dinámico, este irá ocupando espacio según lo vayamos necesitando.

No debemos asignar todos los recursos al sistema virtual, ya que nuestro ordenador principal también necesita seguir funcionando.

Si el disco virtual se queda pequeño, podemos ampliarlo utilizando el siguiente comando de PowerShell:

VBoxManage modifymedium disk "ruta.vdi" --resize 30000

Después tendremos que ampliar también la partición desde Ubuntu para aprovechar el nuevo espacio.

8. El instalador se queda bloqueado en Getting updates

Síntoma: Durante la instalación de Ubuntu Server aparece el apartado Getting updates y parece que el proceso se queda parado sin avanzar.

Causa: El instalador intenta buscar y descargar actualizaciones antes de continuar. Si la conexión a Internet es lenta o hay algún problema con los servidores de descarga, puede tardar bastante tiempo.

Solución:

Esperar unos minutos para comprobar si simplemente está tardando en descargar.

Si vemos que no avanza, seleccionar la opción Continue without updating para continuar sin actualizar durante la instalación.

Comprobar que la máquina virtual tenga conexión a Internet.

Cuando Ubuntu esté instalado, podremos actualizarlo manualmente utilizando:

sudo apt update && sudo apt upgrade

9. El teclado escribe caracteres diferentes y la consola es incómoda

Síntoma: Al escribir en Ubuntu algunas teclas no corresponden con lo que aparece en pantalla. Por ejemplo, puede ser complicado escribir la ñ, la @ o algunos símbolos. También puede resultar incómodo trabajar desde la ventana de la máquina virtual.

Causa: Durante la instalación puede haberse seleccionado una distribución de teclado diferente a la española. Además, Ubuntu Server no incluye un escritorio gráfico, por lo que todo se realiza mediante comandos.

Solución:

Ejecutar sudo dpkg-reconfigure keyboard-configuration para cambiar la configuración del teclado.

Seleccionar la distribución Spanish.

También podemos utilizar sudo localectl set-keymap es.

Reiniciar el sistema para comprobar que los cambios se hayan aplicado.

Otra opción bastante cómoda es conectarnos a Ubuntu mediante SSH desde Windows. Así podremos trabajar desde nuestra propia terminal y utilizar el teclado y el portapapeles con mayor facilidad.

10. Las Guest Additions no funcionan correctamente

Síntoma: Las carpetas compartidas no aparecen, no funciona el portapapeles entre Windows y Ubuntu o durante la instalación de las Guest Additions aparecen errores.

Causa: Las Guest Additions necesitan algunos componentes adicionales para poder instalarse correctamente. En Ubuntu Server, al ser una versión básica sin entorno gráfico, puede que falten herramientas necesarias para completar la instalación.

Solución:

Primero tenemos que actualizar los paquetes e instalar las herramientas necesarias:

sudo apt update
sudo apt install build-essential dkms linux-headers-$(uname -r)

Después, desde VirtualBox, seleccionamos Dispositivos, Insertar imagen de CD de las Guest Additions y ejecutamos los siguientes comandos dentro de Ubuntu:

sudo mount /dev/cdrom /mnt
sudo /mnt/VBoxLinuxAdditions.run
sudo reboot

También existe la posibilidad de instalar los paquetes de VirtualBox directamente desde los repositorios de Ubuntu:

sudo apt install virtualbox-guest-utils

Si queremos utilizar carpetas compartidas, tendremos que añadir nuestro usuario al grupo correspondiente:

sudo usermod -aG vboxsf $USER

Después de hacer estos cambios, podremos utilizar las funciones adicionales de VirtualBox siempre que sean compatibles con nuestra instalación.