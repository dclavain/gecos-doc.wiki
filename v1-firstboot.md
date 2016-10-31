<a href="#instalando_el_puesto_de_trabajo_gecos" id="instalando_el_puesto_de_trabajo_gecos">Instalando el puesto de trabajo GECOS</a>
=====================================================================================================================================

<a href="#firstbootasistente_de_primer_arranque" id="firstbootasistente_de_primer_arranque">FirstBoot: asistente de primer arranque</a>
---------------------------------------------------------------------------------------------------------------------------------------

Si en algún momento necesitara relanzar el asistente, este se encuentra en `/usr/bin/firstboot`

Cuando un puesto de trabajo GECOS recién instalado arranca por primera vez, automáticamente se muestra el **asistente de primer arranque o FirstBoot**. Este asistente ayuda al técnico a incluir al puesto de trabajo en la red corporativa, vinculándolo a un servidor de credenciales (LDAP o Directorio Activo) y/o a un servidor GECOS. A continuación se describen todos los pasos del asistente.

El puesto de trabajo debe estar conectado a la red para poder ser configurado correctamente. Si hay un DHCP disponible, la red se configurará automáticamente. Si no, es posible especificar los parámetros en esta pantalla. Si ha creado un <a href="#autoconfigautoconfiguracion_inicial_para_puestos" class="wikilink1" title="v1:firstboot ↵">fichero de autoconfiguración con Autoconfig</a>, puede indicar la URL para que el puesto de trabajo GECOS capture la configuración. Esta URL tiene el formato <a href="http://url_del_servidor_gecos/autoconfig-editor/autoconfig-gecos.json" class="uri" class="urlextern" title="http://url_del_servidor_gecos/autoconfig-editor/autoconfig-gecos.json">http://url_del_servidor_gecos/autoconfig-editor/autoconfig-gecos.json</a>. Por seguridad, deberá introducir el usuario y contraseña del servidor GECOS antes de descargar esta autoconfiguración.

Si configura la red manualmente, debe marcar la casilla que indica que la conexión estará disponible para todos los usuarios. De no hacerlo así, el equipo sólo tendrá acceso a la red cuando un usuario se identifique, y por tanto no será posible actualizar el sistema al arrancar.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot1.png" class="media" title="firstboot1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot1.png" title="Paso 1: Configure la red si es necesario." alt="Paso 1: Configure la red si es necesario." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot2.png" class="media" title="firstboot2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot2.png" title="Paso 2: Si ha creado un fichero de autoconfiguración puede indicar aquí la URL." alt="Paso 2: Si ha creado un fichero de autoconfiguración puede indicar aquí la URL." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot3.png" class="media" title="firstboot3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot3.png" title="Paso 3: Le pedirá los credenciales del servidor." alt="Paso 3: Le pedirá los credenciales del servidor." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Configure la red si es necesario.</td>
<td>Paso 2: Si ha creado un fichero de<br />
autoconfiguración puede indicar aquí la URL.</td>
<td>Paso 3: Le pedirá los credenciales del servidor.</td>
</tr>
</tbody>
</table>

Es necesario que la fecha y hora del servidor GECOS y de los puestos estén sincronizadas, para ello debe usar el servidor de tiempo NTP que viene por defecto o uno de su elección.

La descripción del puesto de trabajo le servirá posteriormente para identificarlo en el servidor GECOS (por ejemplo: `PC de recepción`, `Puesto 4 en Aula 1`, etc). Puede escribir un texto de su elección, que será almacenado y enviado automáticamente al servidor GECOS. No es necesario indicar marcas o modelos de ordenador, puesto que esta información es inventariada automáticamente por GECOS.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot4.png" class="media" title="firstboot4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot4.png" title="Paso 4: Sincronice la fecha y la hora del puesto de trabajo." alt="Paso 4: Sincronice la fecha y la hora del puesto de trabajo." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot5.png" class="media" title="firstboot5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot5.png" title="Paso 5: La hora queda sincronizada." alt="Paso 5: La hora queda sincronizada." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot6.png" class="media" title="firstboot6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot6.png" title="Paso 6: Describa este puesto." alt="Paso 6: Describa este puesto." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Sincronice la fecha y la hora del puesto de<br />
trabajo.</td>
<td>Paso 5: La hora queda sincronizada.</td>
<td>Paso 6: Describa este puesto.</td>
</tr>
</tbody>
</table>

En lugar de rellenar todos los datos manualmente, se recomienda usar el <a href="./v1-inicio#autoconfigautoconfiguracion_inicial_para_puestos" class="wikilink1" title="v1:inicio">editor de autoconfiguración</a>.

Los usuarios del puesto de trabajo podrán autenticarse -si es conveniente- contra un servidor compatible con LDAP (puede utilizar el mismo que se incluye en el servidor GECOS u otro de su elección) o contra un <a href="./v1-directorio_activo" class="wikilink1" title="v1:directorio_activo">Directorio Activo</a>. Debe elegir si desea autenticar a los usuarios contra uno de estos servicios. En lugar de rellenar todos los datos del método de autenticación manualmente, se recomienda usar el editor de autoconfiguración incluido en el servidor GECOS. Si ya cargó el fichero de autoconfiguración al comienzo del asistente, deberían aparecer los datos automáticamente.

Necesitará las credenciales de su Directorio para vincular un equipo. Verifique que los datos son correctos y continúe con el asistente.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot7.png" class="media" title="firstboot7.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot7.png" title="Paso 7: Seleccione un método de autenticación." alt="Paso 7: Seleccione un método de autenticación." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot8.png" class="media" title="firstboot8.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot8.png" title="Paso 8: Si escogió el metodo Autoconfig, los datos se habrán rellenado solos. En caso contrario, introdúzcalos." alt="Paso 8: Si escogió el metodo Autoconfig, los datos se habrán rellenado solos. En caso contrario, introdúzcalos." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot9.png" class="media" title="firstboot9.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot9.png" title="Paso 9: Enlace el puesto de trabajo al servidor Chef." alt="Paso 9: Enlace el puesto de trabajo al servidor Chef." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 7: Seleccione un método de autenticación.</td>
<td>Paso 8: Si escogió el metodo Autoconfig, los datos<br />
se habrán rellenado solos. En caso contrario,<br />
introdúzcalos.</td>
<td>Paso 9: Enlace el puesto de trabajo al servidor<br />
Chef.</td>
</tr>
</tbody>
</table>

Para poder controlar el puesto de trabajo de manera remota, aplicar configuraciones, instalar software, etc, debe indicar la ubicación del servicio Chef incluido en el servidor GECOS y su certificado.

El nombre del nodo o puesto de trabajo debe ser único (dentro de su red), y no puede contener espacios ni caracteres especiales. El asistente comprobará que es un nombre válido antes de continuar. Se recomienda no cambiar el grupo `default_group`.

|                                                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                                                                                 |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot10.png" class="media" title="firstboot10.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot10.png" title="Paso 10: Configuración del servidor Chef." alt="Paso 10: Configuración del servidor Chef." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot11.png" class="media" title="firstboot11.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot11.png" title="Paso 11: El puesto queda enlazado." alt="Paso 11: El puesto queda enlazado." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot12.png" class="media" title="firstboot12.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot12.png" title="Paso 12: Gestione usuarios locales." alt="Paso 12: Gestione usuarios locales." class="mediacenter" width="300" /></a> |
| Paso 10: Configuración del servidor Chef.                                                                                                                                                                                                                                                                                                                                   | Paso 11: El puesto queda enlazado.                                                                                                                                                                                                                                                                                                                            | Paso 12: Gestione usuarios locales.                                                                                                                                                                                                                                                                                                                             |

Si no utiliza un sistema centralizado de validación de usuarios (LDAP o Directorio Activo) puede añadir usuarios manualmente desde esta pantalla. También puede eliminar cualquier usuario no deseado que haya sido preinstalado en el equipo, o hacerles modificaciones (por ejemplo cambiar la contraseña).

Por último, puede instalar paquetes de software manualmente desde el repositorio, si no quiere utilizar las facilidades que le proporciona el servidor GECOS. En general es mucho más sencillo hacerlo a posteriori desde la interfaz web del servidor GECOS.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot13.png" class="media" title="firstboot13.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot13.png" title="Paso 13: Instale software adicional si lo desea." alt="Paso 13: Instale software adicional si lo desea." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot14.png" class="media" title="firstboot14.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot14.png" title="Paso 14: Pulse en cerrar y acepte." alt="Paso 14: Pulse en cerrar y acepte." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot-ok.png" class="media" title="firstboot-ok.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/firstboot-ok.png" title="Paso 15: Reinicie el puesto de trabajo para aplicar los cambios. Deberá mostrarse esta bienvenida." alt="Paso 15: Reinicie el puesto de trabajo para aplicar los cambios. Deberá mostrarse esta bienvenida." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 13: Instale software adicional si lo desea.</td>
<td>Paso 14: Pulse en cerrar y acepte.</td>
<td>Paso 15: Reinicie el puesto de trabajo para aplicar<br />
los cambios. Deberá mostrarse esta bienvenida.</td>
</tr>
</tbody>
</table>

Finalmente, debe reiniciar el puesto de trabajo para que los cambios se apliquen. Cuando el puesto de trabajo inicie y se autentique como usuario, deberá salir la pantalla de bienvenida de GECOS.

Igualmente, puede comprobar en el servidor a través de la interfaz de Kitchen (situada en <a href="http://IPServidor:3000" class="uri" class="urlextern" title="http://IPServidor:3000">http://IPServidor:3000</a>) que el nodo ha sido agregado.


