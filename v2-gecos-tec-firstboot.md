Primer arranque y configuración
===============================

Cuando haya instalado GECOS en el puesto de trabajo y reinicie, podrá configurarlo a través del **Asistente de Configuración de GECOS** disponible en el menú «Administración». Este asistente le ayudará a incluir el equipo nuevo en la red de su organización, vinculándolo a un servidor de credenciales (LDAP o Directorio Activo) y/o a un servidor GECOS.

El asistente se compone de las siguientes fases:

-   **<a href="#configurar-la-red" class="wikilink1" title="gecos-tec:firstboot ↵">Configurar la red</a>**: es necesario que el equipo esté conectado a la red.

-   **<a href="#autoconfiguraci%C3%B3n" class="wikilink1" title="gecos-tec:firstboot ↵">Autoconfiguración</a>**: simplifique la configuración del puesto de trabajo automatizando el proceso.

-   **<a href="#sincronizar-la-fecha" class="wikilink1" title="gecos-tec:firstboot ↵">Sincronizar la fecha</a>**: los puestos de trabajo y el servidor GECOS deben estar sincronizados.

-   **<a href="#nombre-del-puesto-de-trabajo" class="wikilink1" title="gecos-tec:firstboot ↵">Nombre del puesto de trabajo</a>**: un nombre descriptivo para el puesto.

-   **<a href="#seleccionar-m%C3%A9todo-de-identificaci%C3%B3n" class="wikilink1" title="gecos-tec:firstboot ↵">Seleccionar método de identificación</a>**: puede ser con un servidor compatible con LDAP o Directorio Activo.

-   **<a href="#enlazar-el-puesto-de-trabajo-a-gecos-centro-de-control" class="wikilink1" title="gecos-tec:firstboot ↵">Enlazar el puesto de trabajo a GECOS Centro de Control</a>**: vinculación al servidor para que el equipo pueda ser controlado de manera remota.

-   **<a href="#gestionar-usuarios-locales" class="wikilink1" title="gecos-tec:firstboot ↵">Gestionar usuarios locales</a>**: añada, modifique o elimine usuarios en el equipo.

-   **<a href="#instalar-software" class="wikilink1" title="gecos-tec:firstboot ↵">Instalar software</a>**: puede instalar software ahora o más tarde desde el servidor GECOS.

Si en algún momento necesitara relanzar el asistente, este se encuentra en `/usr/bin/gecos-config-assistant`. También en la opción «GECOS Config Assistant» del menú «Administración».

Actualización del asistente
---------------------------

Si quiere asegurarse de que cuenta con la versión más reciente del Asistente de Configuración de GECOS, puede **actualizar el asistente** presionando el botón que aparece en la zona inferior izquierda. Es necesario reabrir el asistente para que los cambios surtan efecto.

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                           |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update.png" class="media" title="gecos-tec:firstboot-update.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update2.png" class="media" title="gecos-tec:firstboot-update2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update3.png" class="media" title="gecos-tec:firstboot-update3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update3.png" class="mediacenter" width="280" /></a> |
| Paso 1: En la esquina inferior izquierda, haga clic en «Actualizar este asistente».                                                                                                                                                                                                                                    | Paso 2: Le solicitará confirmación para actualizar.                                                                                                                                                                                                                                                                       | Paso 3: Le pedirá que cierre y vuelva a abrir el asistente. Se encuentra en el menú de aplicaciones, en «Administración».                                                                                                                                                                                                 |

Configurar la red
-----------------

El puesto de trabajo debe estar conectado a la **red** para poder ser configurado correctamente. Si hay un DHCP disponible, la red se configurará automáticamente. Si no, es posible especificar los parámetros en esta pantalla.

|                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                              |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network.png" class="media" title="gecos-tec:firstboot-network.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network2.png" class="media" title="gecos-tec:firstboot-network2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network3.png" class="media" title="gecos-tec:firstboot-network3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Pantalla de configuración de la red.                                                                                                                                                                                                                                                                              | Paso 2: Escoja el tipo de red y pulse en «Añadir» o «Editar».                                                                                                                                                                                                                                                                | Paso 3: En este caso se configura una red cableada con modo DHCP automático.                                                                                                                                                                                                                                                 |

Autoconfiguración
-----------------

Si ha creado un fichero de **autoconfiguración** desde <a href="./v2-gecoscc-autoconfig" class="wikilink1" title="gecoscc:autoconfig">GECOS Centro de Control</a>, puede indicar la URL para que el puesto de trabajo GECOS capture la configuración. Esta URL tiene el formato `http://GECOS-SERVER/auth/config/`. Por seguridad, le pedirá el usuario y contraseña de administrador de GECOS Centro de Control para poder bajarse la autoconfiguración.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto.png" class="media" title="gecos-tec:firstboot-auto.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto2.png" class="media" title="gecos-tec:firstboot-auto2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto2.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto3.png" class="media" title="gecos-tec:firstboot-auto3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto3.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Pantalla de autoconfiguración.</td>
<td>Paso 2: Al pulsar en «Aplicar» se le<br />
solicitará el usuario y contraseña<br />
para acceder al fichero.</td>
<td>Paso 3: El fichero de autoconfiguración queda descargado.</td>
</tr>
</tbody>
</table>

Si realiza este paso, en las siguientes pantallas aparecerán los datos de autoconfiguración que haya indicado, facilitando el proceso.

Sincronizar la fecha
--------------------

Es necesario que la **fecha y hora** del servidor GECOS y de los puestos estén sincronizadas, para ello puede usar un servidor de tiempo NTP.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-ntp.png" class="media" title="gecos-tec:firstboot-ntp.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-ntp.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-ntp2.png" class="media" title="gecos-tec:firstboot-ntp2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-ntp2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Pantalla de sincronización de fecha<br />
y hora.</td>
<td>Paso 2: Indique un servidor de tiempo NTP.</td>
</tr>
</tbody>
</table>

Nombre del puesto de trabajo
----------------------------

El **nombre del puesto de trabajo** le servirá posteriormente para identificarlo en el servidor GECOS (por ejemplo: PC de recepción, Puesto 4 en Aula 1, etc). Puede escribir un texto de su elección, que será almacenado y enviado al servidor GECOS. No es necesario indicar marcas o modelos de ordenador, puesto que esta información es inventariada automáticamente por GECOS.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-label.png" class="media" title="gecos-tec:firstboot-label.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-label.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-label2.png" class="media" title="gecos-tec:firstboot-label2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-label2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Pantalla para el nombre<br />
del puesto de trabajo.</td>
<td>Paso 2: Escriba el nombre.</td>
</tr>
</tbody>
</table>

Enlazar el puesto de trabajo a GECOS Centro de Control
------------------------------------------------------

Para **enlazar el puesto de trabajo a GECOS Centro de Control** debe indicar su ubicación así como un nombre y contraseña de administrador.

|                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link.png" class="media" title="gecos-tec:firstboot-link.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link2.png" class="media" title="gecos-tec:firstboot-link2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link3.png" class="media" title="gecos-tec:firstboot-link3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Pantalla para el enlace a GECOS Centro de Control.                                                                                                                                                                                                                                                       | Paso 2: Marque la casilla si quiere enlazarlo.                                                                                                                                                                                                                                                                      | Paso 3: Rellene los campos URL de GECOS CC y admin y contraseña del mismo.                                                                                                                                                                                                                                          |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link4.png" class="media" title="gecos-tec:firstboot-link4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link4.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link5.png" class="media" title="gecos-tec:firstboot-link5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link5.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Elija la unidad organizativa donde<br />
incluir al puesto.</td>
<td>Paso 5: El puesto queda vinculado.</td>
</tr>
</tbody>
</table>

Si no encuentra el certificado se le pedirá que indique la URL donde se encuentra. Si este puesto ya existe en GECOS Centro de Control, marque «Enlazar a un puesto existente» y elíjalo del listado que aparece.

Si más adelante quiere **desvincular** este puesto de trabajo del servidor GECOS, lance el asistente y desmarque la casilla de vinculación.

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                           |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink.png" class="media" title="gecos-tec:firstboot-unlink.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink2.png" class="media" title="gecos-tec:firstboot-unlink2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink3.png" class="media" title="gecos-tec:firstboot-unlink3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Pantalla para desvincular de GECOS CC.                                                                                                                                                                                                                                                                         | Paso 2: Marque la casilla si quiere desvincularlo.                                                                                                                                                                                                                                                                        | Paso 3: El puesto queda desvinculado.                                                                                                                                                                                                                                                                                     |

Seleccionar método de identificación
------------------------------------

Los usuarios del puesto de trabajo podrán **identificarse** -si es conveniente- contra un servidor compatible con **LDAP** o contra un **Directorio Activo**. Debe elegir si desea identificar a los usuarios contra uno de estos servicios. En lugar de rellenar todos los datos del método de identificación manualmente, se recomienda usar el <a href="./v2-gecoscc-autoconfig" class="wikilink1" title="gecoscc:autoconfig">editor de autoconfiguración</a> incluido en el servidor GECOS. Si ya cargó el fichero de autoconfiguración al comienzo del asistente, deberían aparecer los datos automáticamente.

Necesitará las credenciales de su Directorio para vincular un equipo. Verifique que los datos son correctos y continúe con el asistente.

|                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth.png" class="media" title="gecos-tec:firstboot-auth.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth2.png" class="media" title="gecos-tec:firstboot-auth2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth3.png" class="media" title="gecos-tec:firstboot-auth3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Pantalla para la selección del método de identificación.                                                                                                                                                                                                                                                 | Paso 2: Puede escoger entre LDAP y rellenar URL, la base de búsquedas para usuarios y grupos, el DN de conexión y la clave para conexión.                                                                                                                                                                           | Paso 3: O Directorio Activo y rellenar dominio y grupo de trabajo.                                                                                                                                                                                                                                                  |

Gestionar usuarios locales
--------------------------

Si no utiliza un sistema centralizado de validación de usuarios (LDAP o Directorio Activo) puede **gestionar usuarios** manualmente desde esta pantalla. También puede eliminar cualquier usuario no deseado que haya sido preinstalado en el equipo, o hacer modificaciones (por ejemplo cambiar la contraseña).

|                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                        |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users.png" class="media" title="gecos-tec:firstboot-users.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users2.png" class="media" title="gecos-tec:firstboot-users2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users3.png" class="media" title="gecos-tec:firstboot-users3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Se muestran los usuarios existentes, puede hacer cambios, eliminar o crear otros.                                                                                                                                                                                                                           | Paso 2: Probamos a crear un nuevo usuario.                                                                                                                                                                                                                                                                             | Paso 3: El usuario queda añadido.                                                                                                                                                                                                                                                                                      |

Instalar software
-----------------

Puede **instalar software** manualmente desde el gestor de paquetes, si no quiere utilizar las facilidades que le proporciona GECOS Centro de Control. En general es mucho más sencillo hacerlo a posteriori desde dicha interfaz web con la política <a href="./v2-gecoscc-politicas-package" class="wikilink1" title="gecoscc:politicas:package">package</a>.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-install.png" class="media" title="gecos-tec:firstboot-install.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-install.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-install2.png" class="media" title="gecos-tec:firstboot-install2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-install2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Pantalla para la instalación de software<br />
adicional.</td>
<td>Paso 2: Escoja los paquetes a instalar<br />
y aplique los cambios.</td>
</tr>
</tbody>
</table>

Aplicar cambios
---------------

Finalmente, deberá **aplicar los cambios** y **reiniciar** el puesto de trabajo para que la configuración se guarde. Cuando el puesto de trabajo inicie y se identifique como usuario, deberá salir la pantalla de bienvenida de GECOS.

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                        |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply1.png" class="media" title="gecos-tec:firstboot-apply1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply2.png" class="media" title="gecos-tec:firstboot-apply2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply3.png" class="media" title="gecos-tec:firstboot-apply3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Aplicando la configuración.                                                                                                                                                                                                                                                                                    | Paso 2: El puesto de trabajo queda configurado.                                                                                                                                                                                                                                                                        | Paso 3: Pero es necesario reiniciar. Hágalo y al iniciar verá esta pantalla.                                                                                                                                                                                                                                           |

Si revisa la interfaz de GECOS Centro de Control, podrá ver el puesto de trabajo dentro de la unidad organizativa elegida.

Para controlar los puestos de trabajo consulte «<a href="./v2-gecoscc-indice" class="wikilink1" title="gecoscc:indice">Manual de GECOS Centro de Control</a>»

|                                                                                                                                                                                                                                                                                                                              |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-gecoscc2.png" class="media" title="gecos-tec:firstboot-gecoscc2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-gecoscc2.png" class="mediacenter" width="280" /></a> |
| El puesto de trabajo aparece en GECOS CC.                                                                                                                                                                                                                                                                                    |

Si ocurriera algún error puede consultar la traza en el fichero `/tmp/chef-solo`.


