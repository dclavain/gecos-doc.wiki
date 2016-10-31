<a href="./v1-autoconfiguracion_inicial_para_puestos_de_trabajo_gecos" id="administrando_los_puestos_de_trabajo_gecos_remotamente">Administrando los puestos de trabajo GECOS remotamente</a>
=============================================================================================================================================================================================

<a href="" id="autoconfigautoconfiguracion_inicial_para_puestos">Autoconfig: autoconfiguración inicial para puestos</a>
-----------------------------------------------------------------------------------------------------------------------

Para simplificar la instalación de puestos de trabajo GECOS y su configuración inicial, el servidor GECOS dispone de un **editor de parámetros comunes** que permite almacenar estos datos repetitivos para descargarlos en los puestos de trabajo a través de la red. Este editor de parametros se encuentra por defecto en: <a href="http://url_del_servidor_GECOS/autoconfig-editor" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/autoconfig-editor">http://url_del_servidor_GECOS/autoconfig-editor</a>

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/autoconfig1.png" class="media" title="autoconfig1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/autoconfig1.png" title="Paso 1: Abra el Autoconfig que se encuentra en la ruta http://url_del_servidor_GECOS/autoconfig-editor" alt="Paso 1: Abra el Autoconfig que se encuentra en la ruta http://url_del_servidor_GECOS/autoconfig-editor" class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/autoconfig2.png" class="media" title="autoconfig2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/autoconfig2.png" title="Paso 2: Modifique las opciones y elija usar LDAP o Active Directory. Configure la dirección del servidor Chef." alt="Paso 2: Modifique las opciones y elija usar LDAP o Active Directory. Configure la dirección del servidor Chef." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/autoconfig2.png" class="media" title="autoconfig2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/autoconfig2.png" title="Paso 3: Pulse guardar para almacenar los cambios." alt="Paso 3: Pulse guardar para almacenar los cambios." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Abra el Autoconfig que se encuentra en la ruta<br />
<a href="http://url_del_servidor_GECOS/autoconfig-editor" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/autoconfig-editor">http://url_del_servidor_GECOS/autoconfig-editor</a>.</td>
<td>Paso 2: Modifique las opciones y elija usar LDAP o<br />
Active Directory. Configure la dirección del servidor Chef.</td>
<td>Paso 3: Pulse guardar para almacenar los cambios.</td>
</tr>
</tbody>
</table>

Basta con rellenar esta pantalla una sola vez y guardar los datos en el servidor GECOS. Cuando configure por primera vez un puesto de trabajo, sólo tiene que proporcionar la URL del fichero que ha guardado (por defecto es <a href="http://url_del_servidor_GECOS/autoconfig" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/autoconfig">http://url_del_servidor_GECOS/autoconfig</a> / <a href="http://url_del_servidor_GECOS/autoconfig-editor/autoconfig-gecos.json" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/autoconfig-editor/autoconfig-gecos.json">http://url_del_servidor_GECOS/autoconfig-editor/autoconfig-gecos.json</a>).

### <a href="./v1-autoconfiguracion_inicial_para_puestos_de_trabajo_gecos" id="general">General</a>

**Información general** sobre este fichero de configuración GECOS, como su «número de versión» o la organización a la que pertenece.

### <a href="./v1-autoconfiguracion_inicial_para_puestos_de_trabajo_gecos" id="ldap">LDAP</a>

Este apartado contiene la configuración del servidor **LDAP** en caso de que desee utilizarlo. Los parámetros vienen rellenos por defecto, pero deberá cambiar la «URL del servidor» para que apunte a su servidor LDAP así como la contraseña.

### <a href="./v1-autoconfiguracion_inicial_para_puestos_de_trabajo_gecos" id="active_directory">Active Directory</a>

Si decide utilizar **Active Directory**, en este apartado deberá rellenar los valores para el «FQDN» y el «servidor DNS del dominio».

### <a href="./v1-autoconfiguracion_inicial_para_puestos_de_trabajo_gecos" id="chef">Chef</a>

En las opciones de **Chef** debe indicar la «URI del servidor GECOS» así como la «URI del certificado», que encontrará en la ruta <a href="https://url_del_servidor_GECOS/chef-cert" class="uri" class="urlextern" title="https://url_del_servidor_GECOS/chef-cert">https://url_del_servidor_GECOS/chef-cert</a>.

El «Grupo de Chef por defecto asignado a los nodos» se recomienda mantenerlo como `default_group` y no cambiarlo.

### <a href="./v1-autoconfiguracion_inicial_para_puestos_de_trabajo_gecos" id="ntp">NTP</a>

Es necesario que el servidor GECOS y los puestos de trabajo tengan la fecha y hora sincronizadas, ya que las validaciones de certificados entre cliente y servidor no funcionarán si la diferencia temporal es mayor de 5 minutos.

Para sincronizar la hora puede usar un **servidor de tiempo NTP**. Autoconfig indica por defecto un servidor del `pool` de `ntp.org`, pero puede usar otro si lo desea, aunque se recomienda usar el mismo para todos los puestos.


