Control de puestos
------------------

Administradores locales
-----------------------

La política **Administradores locales** concede o revoca **privilegios de administrador** a los usuarios indicados.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/local_admin_users.png" class="media" title="gecoscc:politicas:local_admin_users.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/local_admin_users.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-local_groups" class="wikilink1" title="gecoscc:politicas:local_groups">local_groups</a> y <a href="./v2-gecoscc-politicas-local_users" class="wikilink1" title="gecoscc:politicas:local_users">local_users</a>

| Parámetro               | Descripción                                                       |
|-------------------------|-------------------------------------------------------------------|
| **Usuarios**            | Lista de usuarios a los que asignarles permisos de administrador. |
| **Usuarios a eliminar** | Lista de usuarios a los que retirar permisos de administrador.    |

### Implicaciones de retirar la política

Se deja de vigilar que los usuarios indicados tengan privilegios de administrador. Para eliminar los permisos de administración debe hacerse explícitamente usando la segunda lista, “Usuarios a eliminar”.

### Ejemplo

Pulse **+** e introduzca el identificador de un usuario que pueda hacer login en el puesto: **usuariotest**. Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Haga login con ese usuario. Compruebe que puede realizar alguna acción que requiera permisos de administrador, como instalar paquetes de software con **Synaptic**.

Archivos locales
----------------

La política **Archivos locales** hace **operaciones con ficheros** locales, como copiar o borrar. Los ficheros se copian desde una URL y puede elegir el propietario y los permisos que tendrá entre otras opciones. A la hora de borrar, puede escoger si hacer una copia de seguridad antes.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-localfiles.png" class="media" title="gecoscc:politicas:gecoscc-localfiles.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-localfiles.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-folder_sync" class="wikilink1" title="gecoscc:politicas:folder_sync">folder_sync</a>

\* Opción de **copiar fichero**.

| Parámetro            | Descripción                                         | Valor por defecto (1)          |
|----------------------|-----------------------------------------------------|--------------------------------|
| **Usuario**          | Usuario al que pertenecerá el fichero.              | root (2)                       |
| **Grupo**            | Grupo al que pertenecerá el fichero.                | El grupo principal del usuario |
| **URL del archivo**  | Dirección donde se encuentra el fichero.            | Parámetro obligatorio          |
| **Ruta del archivo** | Ruta de destino donde copiar el fichero.            | Parámetro obligatorio (3)      |
| **Permisos**         | Permisos del fichero.                               | 755 rwxr-xr-x                  |
| **Sobrescribir**     | Establece si se reescribe en caso de que ya exista. | No sobreescribir               |

(1) Si se omite el valor de alguno de los parámetros opcionales, se tomará el indicado en esta columna.

(2) ¡Ojo! Esta omisión puede ser arriesgada.

(3) Si se indica como destino un directorio, el nombre del fichero destino será el mismo que el del fichero origen.

\* Opción de **borrar fichero**.

| Parámetro                      | Descripción                                                    |
|--------------------------------|----------------------------------------------------------------|
| **¿Crear copia de seguridad?** | Crea una copia de seguridad del fichero en `/var/chef/backup`. |
| **Archivo**                    | Fichero a borrar.                                              |

Puede copiar y/o borrar todos los ficheros que desee.

### Implicaciones de retirar la política

Se deja de vigilar que el fichero indicado en la política ha sido copiado o borrado según el caso.

### Ejemplo

Pulse **+** junto a **File list to copy** e introduzca los siguientes datos:

-   Usuario: root

-   Grupo: root

-   URL del archivo: <a href="http://v2.gecos.guadalinex.org/demo/fondo-jda.png" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/demo/fondo-jda.png">http://v2.gecos.guadalinex.org/demo/fondo-jda.png</a>

-   Ruta del archivo: /usr/share/backgrounds/fondo-jda.png

-   Permisos: 644

-   Sobrescribir: Sí

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Use el administrador de ficheros para comprobar que en el directorio **/usr/share/backgrounds/** existe un nuevo fichero llamado **fondo-jda.png**. Compruebe también que el propietario del fichero es el usuario **root** y que los permisos del fichero permiten lectura y escritura al propietario y sólo lectura a los demás.

Grupos locales
--------------

La política **Grupos locales** permite hacer operaciones con **grupos locales** como agregar usuarios. Esta política no crea grupos ni usuarios, ya deben existir de antemano. Si quiere convertir a un usuario en administrador, utilice la política <a href="./v2-gecoscc-politicas-local_admin_users" class="wikilink1" title="gecoscc:politicas:local_admin_users">local_admin_users</a>.

### Asistente

|                                                                                                                                                                                                                                                                                                                                         |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-groups.png" class="media" title="gecoscc:politicas:gecoscc-groups.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-groups.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-local_admin_users" class="wikilink1" title="gecoscc:politicas:local_admin_users">local_admin_users</a> y <a href="./v2-gecoscc-politicas-local_users" class="wikilink1" title="gecoscc:politicas:local_users">local_users</a>

| Parámetro    | Descripción                                               |
|--------------|-----------------------------------------------------------|
| **Usuarios** | Lista de usuarios que se quiere que pertenezcan al grupo. |
| **Grupo**    | Nombre del grupo.                                         |

Puede añadir tantos como desee.

### Implicaciones de retirar la política

Se deja de vigilar que los usuarios indicados formen parte del grupo en cuestión.

### Ejemplo

Pulse **+** e introduzca los siguientes datos:

-   Usuarios: usuariotest

-   Grupo: lpadmin

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Compruebe que el usuario **usuariotest** puede administrar impresoras. O bien abra una terminal de comandos y teclee **id usuariotest**. Compruebe que en la lista de grupos que se muestra está el grupo **lpadmin**.

Usuarios
--------

Los **Usuarios** gestionados por esta política son aquellos cuyas credenciales se comprueban en el propio puesto de trabajo, sin consultar sistemas de directorio externos (como LDAP o Active Directory).

La política **Usuarios** permite hacer operaciones con **usuarios locales** del puesto, como crear, modificar o eliminar usuarios.

Como esta política permite al administrador ver o cambiar la contraseña del usuario local, no debe emplearse más que para crear usuarios con bajos requerimientos de seguridad.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-localusers.png" class="media" title="gecoscc:politicas:gecoscc-localusers.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-localusers.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-local_admin_users" class="wikilink1" title="gecoscc:politicas:local_admin_users">local_admin_users</a> y <a href="./v2-gecoscc-politicas-local_groups" class="wikilink1" title="gecoscc:politicas:local_groups">local_groups</a>

| Parámetro | Descripción |
|-----------|-------------|

|                     |                                                                     |
|---------------------|---------------------------------------------------------------------|
| **Acción**          | La acción a realizar sobre el usuario: crear, modificar o eliminar. |
| **Usuario**         | El nombre del usuario.                                              |
| **Contraseña**      | La contraseña del usuario.                                          |
| **Nombre Completo** | La contraseña del usuario.                                          |
| **Grupos**          | Los grupos a los que debe pertenecer.                               |

### Implicaciones de retirar la política

Se deja de vigilar que los usuarios indicados en la política estén creados, modificados o eliminados, según el caso.

### Ejemplo

Pulse **+** e introduzca los siguientes datos:

-   Acción: create

-   Usuario: usuariotest

-   Contraseña: $1$0tc9MAtN$xy8gXurMYIelfLVlq162N.

-   Nombre Completo: Usuario de prueba

-   Grupo: usuariotest

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Compruebe que puede hacer login con el usuario **usuariotest** y la clave **1234**.

Lanzador de scripts
-------------------

La política **Lanzador de scripts** establece el **lanzamiento de scripts** durante el arranque o apagado del sistema.

El script o comando debe existir en el puesto y ser ejecutable (debe estar en una ruta de búsqueda de ejecutables)

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                    |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-scriptslauncher.png" class="media" title="gecoscc:politicas:gecoscc-scriptslauncher.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-scriptslauncher.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-user_apps_autostart" class="wikilink1" title="gecoscc:politicas:user_apps_autostart">user_apps_autostart</a>

| Parámetro                           | Descripción                                       |
|-------------------------------------|---------------------------------------------------|
| **Script para ejecutar al inicio**  | Scripts a lanzar durante el arranque del sistema. |
| **Script para ejecutar al apagado** | Scripts a lanzar durante el apagado del sistema.  |

Puede incluir todos los que desee.

### Implicaciones de retirar la política

Se retira el lanzamiento de los scripts indicados.

### Ejemplo

Cree en el directorio **/usr/local/bin** del puesto un script sencillo (**gecos-user-log.sh**)que guarde en un fichero la hora en se ejecuta:

\#!/bin/sh

date &gt; &gt; /var/log/user.log

Cambie los permisos para que sea ejecutable y pruébelo una vez, lanzándolo manualmente.

Vuelva al Centro de Control. Pulse **+** y escriba gecos-user-log.sh.

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y reinicielo. Haga login para verificar que en el archivo **/var/log/user.log** se ha grabado la fecha y hora en que arrancó el equipo.

En un entorno real, el script estaría empaquetado en el repositorio o se descargaría desde una url usando la política de copia de ficheros.

Administración fecha/hora
-------------------------

La política **Administración fecha/hora** permite **sincronizar la fecha y hora** con un servidor de tiempo NTP. Es importante que todos los puestos de trabajo tengan la fecha y hora correctas para que las demás acciones se realicen en el momento adecuado.

Durante la instalación del puesto ya configuró un servidor de hora (*ntp server*). Esta política se puede utilizar para cambiar ese servidor.

### Asistente

|                                                                                                                                                                                                                                                                                                                                |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-ntp.png" class="media" title="gecoscc:politicas:gecoscc-ntp.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-ntp.png" class="mediaright" width="600" /></a> |

### Parámetros

| Parámetro        | Descripción                              |
|------------------|------------------------------------------|
| **Servidor NTP** | La dirección del servidor de tiempo NTP. |

### Implicaciones de retirar la política

Se deja de vigilar que la fecha y hora estén sincronizadas con un servidor de tiempo NTP.

### Ejemplo

Escriba el nombre de un servidor de hora accesible desde los puestos, como **ntp.pool.org**

Vaya al puesto de trabajo y espere a que se actualice. Compruebe que el fichero **/etc/default/ntpdate** ahora contiene el nombre del servidor de hora que ha indicado.

Si lo desea puede sincronizar la hora desde el terminal de comandos con la orden:

`sudo ntpdate-debian`


