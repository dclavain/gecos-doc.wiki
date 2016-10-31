<a href="./v1-administracion_de_usuarios_y_grupos" id="administrando_los_puestos_gecos_remotamente">Administrando los puestos GECOS remotamente</a>
===================================================================================================================================================

<a href="" id="lamadministracion_de_usuarios_y_grupos">LAM: administración de usuarios y grupos</a>
---------------------------------------------------------------------------------------------------

Si GECOS llega a entornos donde existe ya algún tipo de directorio de **usuarios y/o grupos**, los puestos GECOS pueden continuar utilizando el LDAP o Directorio Activo existente, de manera transparente.

En los casos en que este sistema de directorios no exista, o que se desee discontinuar, el servidor GECOS proporciona una gestión sencilla de usuarios y grupos estándar, basada en OpenLDAP. Para la administración de este directorio, se incluye el módulo LAM, que facilita las altas, bajas y modificaciones de usuarios a través de un navegador web.

Puede encontrar LAM en la ruta <a href="http://url_del_servidor_GECOS/lam/" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/lam/">http://url_del_servidor_GECOS/lam/</a>

### <a href="./v1-administracion_de_usuarios_y_grupos" id="creacion_de_un_grupo">Creación de un grupo</a>

Antes de poder dar de alta usuarios, debe crear un grupo al menos donde agregarlos. Para crear un grupo, entre en la sección «LAM» a través del menú GECOS (o directamente con la dirección <a href="https://url_del_servidor/lam/" class="uri" class="urlextern" title="https://url_del_servidor/lam/">https://url_del_servidor/lam/</a>). Le solicitará el usuario y contraseña que por defecto es `admin/gecos`.

Una vez esté autenticado, podrá crear el grupo. Vaya a la pestaña «Grupos» y pulse en «Nuevo grupo». A continuación deberá introducir un nombre para el grupo y un número identificativo.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-login.png" class="media" title="lam-login.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-login.png" title="Paso 1: Autentíquese en el «LDAP Account Manager». Disponible en https://url_del_servidor/lam/" alt="Paso 1: Autentíquese en el «LDAP Account Manager». Disponible en https://url_del_servidor/lam/" class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-grupo1.png" class="media" title="lam-crear-grupo1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-grupo1.png" title="Paso 2: Vaya a la pestaña «Grupos» para crear un «Nuevo grupo»." alt="Paso 2: Vaya a la pestaña «Grupos» para crear un «Nuevo grupo»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-grupo2.png" class="media" title="lam-crear-grupo2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-grupo2.png" title="Paso 3: Introduzca un nombre y número identificativo para el grupo. Pulse «Guardar»." alt="Paso 3: Introduzca un nombre y número identificativo para el grupo. Pulse «Guardar»." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Autentíquese en el «LDAP Account Manager».<br />
Disponible en <a href="https://url_del_servidor/lam/" class="uri" class="urlextern" title="https://url_del_servidor/lam/">https://url_del_servidor/lam/</a></td>
<td>Paso 2: Vaya a la pestaña «Grupos» para crear<br />
un «Nuevo grupo».</td>
<td>Paso 3: Introduzca un nombre y número identificativo<br />
para el grupo. Pulse «Guardar».</td>
</tr>
</tbody>
</table>

|                                                                                                                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-grupo3.png" class="media" title="lam-crear-grupo3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-grupo3.png" title="Paso 4: El grupo ha sido creado correctamente." alt="Paso 4: El grupo ha sido creado correctamente." class="mediacenter" width="300" /></a> |
| Paso 4: El grupo ha sido creado correctamente.                                                                                                                                                                                                                                                                                                                                                       |

Finalmente pulse en «Guardar» y el grupo quedará creado.

### <a href="./v1-administracion_de_usuarios_y_grupos" id="alta_de_un_usuario">Alta de un usuario</a>

Antes de poder dar de alta usuarios, debe crear al menos un grupo. Vea la sección «<a href="./v1-administracion_de_usuarios_y_grupos#creacion_de_un_grupo" class="wikilink1" title="v1:administracion_de_usuarios_y_grupos ↵">Creación de un grupo</a>».

Para dar de alta un usuario, vaya a la pestaña «Usuarios» y pulse en «Nuevo usuario». Debe rellenar los campos, al menos los marcados con asterisco (\*) que son obligatorios. La contraseña se configura en «Establecer contraseña» y puede indicar una usted mismo o generar una aleatoria. Cuando haya terminado, presione «Guardar» para almacenar los cambios y dar de alta al usuario.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario1.png" class="media" title="lam-crear-usuario1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario1.png" title="Paso 1: En la pestaña «Usuarios», pulse el botón «Nuevo usuario»." alt="Paso 1: En la pestaña «Usuarios», pulse el botón «Nuevo usuario»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario2.png" class="media" title="lam-crear-usuario2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario2.png" title="Paso 2: Rellene los campos para el usuario. Los campos con asterisco (*) son obligatorios." alt="Paso 2: Rellene los campos para el usuario. Los campos con asterisco (*) son obligatorios." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario3.png" class="media" title="lam-crear-usuario3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario3.png" title="Paso 3: Para configurar la contraseña del usuario debe usar el botón «Establecer contraseña». Pulse «OK»." alt="Paso 3: Para configurar la contraseña del usuario debe usar el botón «Establecer contraseña». Pulse «OK»." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: En la pestaña «Usuarios», pulse el botón<br />
«Nuevo usuario».</td>
<td>Paso 2: Rellene los campos para el usuario. Los<br />
campos con asterisco (*) son obligatorios.</td>
<td>Paso 3: Para configurar la contraseña del usuario<br />
debe usar el botón «Establecer contraseña».<br />
Pulse «OK».</td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario4.png" class="media" title="lam-crear-usuario4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario4.png" title="Paso 4: Nos indicará que la contraseña se ha almacenado correctamente y sólo quedará pulsar en «Guardar»." alt="Paso 4: Nos indicará que la contraseña se ha almacenado correctamente y sólo quedará pulsar en «Guardar»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario5.png" class="media" title="lam-crear-usuario5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-crear-usuario5.png" title="Paso 5: La cuenta ha sido creada satisfactoriamente." alt="Paso 5: La cuenta ha sido creada satisfactoriamente." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Nos indicará que la contraseña se ha<br />
almacenado correctamente y sólo quedará<br />
pulsar en «Guardar».</td>
<td>Paso 5: La cuenta ha sido creada satisfactoriamente.</td>
</tr>
</tbody>
</table>

A continuación intentaremos autenticarnos con el usuario recién creado para comprobar que todo ha ido bien. Arranque el puesto, elija la opción «Otros», e introduzca el usuario y contraseña para el usuario recién dado de alta.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario1.png" class="media" title="lam-usuario1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario1.png" class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario2.png" class="media" title="lam-usuario2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario2.png" class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario-ok.png" class="media" title="lam-usuario-ok.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario-ok.png" title="Paso 8: El nuevo usuario se ha autenticado correctamente." alt="Paso 8: El nuevo usuario se ha autenticado correctamente." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 6: Al encender el puesto, elija la opción<br />
«Otros». Introduzca el nombre de usuario.</td>
<td>Paso 7: Introduzca la contraseña para el usuario.</td>
<td>Paso 8: El nuevo usuario se ha autenticado<br />
correctamente.</td>
</tr>
</tbody>
</table>

Al primer arranque nos aparecerá una pantalla de bienvenida de GECOS indicando que todo ha ido bien.

### <a href="./v1-administracion_de_usuarios_y_grupos" id="modificacion_de_las_propiedades_de_un_usuario">Modificación de las propiedades de un usuario</a>

Es posible modificar las propiedades de un usuario, para ello solo tiene que pulsar en el icono del lápiz junto al nombre de usuario. A continuación podrá modificiar todos los datos que desee, incluyendo la contraseña.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-modificar1.png" class="media" title="lam-modificar1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-modificar1.png" title="Paso 1: Pulse el icono de modificación de usuario." alt="Paso 1: Pulse el icono de modificación de usuario." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-modificar2.png" class="media" title="lam-modificar2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-modificar2.png" title="Paso 2: Modifique los datos que desee. Después, pulse en «Guardar»." alt="Paso 2: Modifique los datos que desee. Después, pulse en «Guardar»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-modificar3.png" class="media" title="lam-modificar3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-modificar3.png" title="Paso 3: Los datos han sido modificados." alt="Paso 3: Los datos han sido modificados." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Pulse el icono de modificación de usuario.</td>
<td>Paso 2: Modifique los datos que desee.<br />
Después, pulse en «Guardar».</td>
<td>Paso 3: Los datos han sido modificados.</td>
</tr>
</tbody>
</table>

### <a href="./v1-administracion_de_usuarios_y_grupos" id="baja_de_un_usuario">Baja de un usuario</a>

Para dar de baja a un usuario, haga clic en el icono con la cruz roja junto al nombre del usuario. Si son varios, en ese caso selecciónelos y pulse el botón «Borrar usuario(s)». Se le pedirá que lo verifique antes de borrarlos, y al finalizar se mostrará un mensaje confirmando el borrado.

|                                                                                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-borrar1.png" class="media" title="lam-borrar1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-borrar1.png" title="Paso 1: Haga clic en el icono con la cruz roja." alt="Paso 1: Haga clic en el icono con la cruz roja." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-borrar2.png" class="media" title="lam-borrar2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-borrar2.png" title="Paso 2: Verifique que quiere borrar este usuario." alt="Paso 2: Verifique que quiere borrar este usuario." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-borrar3.png" class="media" title="lam-borrar3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-borrar3.png" title="Paso 3: El borrado ha sido satisfactorio." alt="Paso 3: El borrado ha sido satisfactorio." class="mediacenter" width="300" /></a> |
| Paso 1: Haga clic en el icono con la cruz roja.                                                                                                                                                                                                                                                                                                                                         | Paso 2: Verifique que quiere borrar este usuario.                                                                                                                                                                                                                                                                                                                                           | Paso 3: El borrado ha sido satisfactorio.                                                                                                                                                                                                                                                                                                                                   |

|                                                                                                                                                                                                                                                                                                                                                                                       |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-borrar4.png" class="media" title="lam-borrar4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-borrar4.png" title="Paso 4: Comprobará que no aparece en la lista." alt="Paso 4: Comprobará que no aparece en la lista." class="mediacenter" width="300" /></a> |
| Paso 4: Comprobará que no aparece en la lista.                                                                                                                                                                                                                                                                                                                                        |

### <a href="./v1-administracion_de_usuarios_y_grupos" id="mas_informacion">Más información</a>

Puede encontrar más información sobre LAM en su página web: <a href="http://www.ldap-account-manager.org/" class="urlextern" title="http://www.ldap-account-manager.org/">LDAP Account Manager</a>.


