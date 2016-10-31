<a href="#instalando_el_servidor_gecos" id="instalando_el_servidor_gecos">Instalando el servidor GECOS</a>
==========================================================================================================

<a href="#opcion_1instalacion_como_maquina_virtual" id="opcion_1instalacion_como_maquina_virtual">Opción 1: Instalación como máquina virtual</a>
------------------------------------------------------------------------------------------------------------------------------------------------

Si es un usuario avanzado puede instalar el <a href="./v1-instalacion_como_maquina_fisica" class="wikilink1" title="v1:instalacion_como_maquina_fisica">servidor GECOS como máquina física</a>.

La **opción más sencilla y rápida** de instalar el servidor GECOS **es usar la máquina virtual** proporcionada para VirtualBox (para ello es necesario instalar <a href="https://www.virtualbox.org/wiki/Downloads" class="urlextern" title="https://www.virtualbox.org/wiki/Downloads">VirtualBox</a> previamente).

Una vez haya descargado la máquina virtual para el servidor GECOS (véase sección «<a href="./v1-inicio#como_conseguir_gecos" class="wikilink1" title="v1:inicio">Cómo conseguir GECOS</a>»), deberá importarla a VirtualBox. Para ello, vaya al menú «Archivo», elija «Importar servicio virtualizado» y aparecerá un asistente que le guiará durante el proceso. Simplemente pulse el botón «Seleccionar», busque el fichero .ova descargado y acepte. En la siguiente ventana aparecerá la configuración para esta máquina virtual, deje desmarcado «Reinicializar la dirección MAC de todas las tarjetas de red» y finalmente pulse en «Importar».

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox1.png" class="media" title="virtualbox1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox1.png" title="Paso 1: Para importar la máquina virtual de VirtualBox escoja «Importar servicio virtualizado»." alt="Paso 1: Para importar la máquina virtual de VirtualBox escoja «Importar servicio virtualizado»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox2.png" class="media" title="virtualbox2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox2.png" title="Paso 2: Seleccione el fichero .ova descargado." alt="Paso 2: Seleccione el fichero .ova descargado." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox3.png" class="media" title="virtualbox3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox3.png" title="Paso 3: Configuración de la máquina virtual, lista para ser importada." alt="Paso 3: Configuración de la máquina virtual, lista para ser importada." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Para importar la máquina virtual de<br />
VirtualBox escoja «Importar servicio virtualizado».</td>
<td>Paso 2: Seleccione el fichero .ova descargado.</td>
<td>Paso 3: Configuración de la máquina virtual,<br />
lista para ser importada.</td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox4.png" class="media" title="virtualbox4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox4.png" title="Paso 4: Importar la máquina virtual toma unos minutos." alt="Paso 4: Importar la máquina virtual toma unos minutos." class="mediacenter" width="600" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox5.png" class="media" title="virtualbox5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/virtualbox5.png" title="Paso 5: Cuando el proceso finalice, la máquina virtual recién importada aparecerá en el menú." alt="Paso 5: Cuando el proceso finalice, la máquina virtual recién importada aparecerá en el menú." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Importar la máquina virtual toma unos minutos.</td>
<td>Paso 5: Cuando el proceso finalice, la máquina<br />
virtual recién importada aparecerá en el menú.</td>
</tr>
</tbody>
</table>

Una vez hecho esto, la máquina virtual quedará disponible en VirtualBox. Pero antes de iniciarla por primera vez, debe configurar la red.

### <a href="#configuracion_de_red" id="configuracion_de_red">Configuración de red</a>

A continuación tiene que **ajustar la configuración de red del servidor**. Es posible hacerlo usando un adaptador puente y DHCP o a través de túneles.

#### <a href="#opcion_1usando_un_adaptador_puente" id="opcion_1usando_un_adaptador_puente">Opción 1: Usando un adaptador puente</a>

Si prefiere la opción de **adaptador puente**, abra la configuración de la máquina virtual, desactive los adaptadores 1 y 2 y active el 3. En «Conectado a» escoja `Adaptador puente` y seleccione `eth0` en «Nombre». Despliegue las opciones avanzadas, ponga el «modo promiscuo» como `Permitir todo` y marque la opción de cable conectado. Una vez hecho esto, inicie la máquina virtual y espere unos segundos hasta que salga el login. El usuario y contraseña por defecto son `root` y `gecos`, respectivamente.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/adaptadorpuente.png" class="media" title="adaptadorpuente.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/adaptadorpuente.png" title="Paso 1: Configuración de red con adaptador puente." alt="Paso 1: Configuración de red con adaptador puente." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/persistent--net-rules.png" class="media" title="persistent--net-rules.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/persistent--net-rules.png" title="Paso 2: Modificación de fichero de reglas de red." alt="Paso 2: Modificación de fichero de reglas de red." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/asignacion-ip.png" class="media" title="asignacion-ip.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/asignacion-ip.png" title="Paso 3: Reinicio y comprobación de IP con el comando ifconfig." alt="Paso 3: Reinicio y comprobación de IP con el comando ifconfig." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Configuración de red con adaptador puente.</td>
<td>Paso 2: Modificación de fichero de reglas de red.</td>
<td>Paso 3: Reinicio y comprobación de IP con<br />
el comando <code>ifconfig</code>.</td>
</tr>
</tbody>
</table>

Ahora debe modificar un fichero de configuración de red, puede usar el editor `vi` del siguiente modo: `vi /etc/udev/rules.d/70-persistent-net.rules` Debe deshabilitar las dos primeras interfaces, de modo que añada un carácter `#` al comienzo de cada una de ellas. A continuación, en la última línea modifique el parámetro «NAME» para que su valor sea `eth0`. Lo siguiente que debe hacer para que se apliquen los cambios es reiniciar la máquina virtual con el comando `reboot`. Al iniciar, pedirá de nuevo el usuario y contraseña usados anteriormente y si ejecuta el comando `ifconfig` debería poder ver que la interfaz de red `eth0` ya tiene asignada una dirección IP.

#### <a href="#opcion_2usando_tuneles" id="opcion_2usando_tuneles">Opción 2: Usando túneles</a>

En el caso de querer usar **túneles** debe dejar activados los adaptadores 1 y 2 en la configuración de la máquina virtual, y a continuación deberá redireccionar algunos puertos de la máquina local hacia la máquina virtual. Siguiendo el ejemplo en el que la máquina local tiene IP 10.240.194.5 y la máquina virtual tiene IP 192.168.56.101, los túneles se crearían del siguiente modo:

-   ssh -f -N root@192.168.56.101 -L 10.240.194.5:22222:192.168.56.101:22

-   ssh -f -N root@192.168.56.101 -L 10.240.194.5:443:192.168.56.101:443

-   ssh -f -N root@192.168.56.101 -L 10.240.194.5:80:192.168.56.101:80

-   ssh -f -N root@192.168.56.101 -L 10.240.194.5:3000:192.168.56.101:3000

-   ssh -f -N root@192.168.56.101 -L 10.240.194.5:389:192.168.56.101:389


