Control de usuarios
-------------------

Gestión de Certificados
-----------------------

La política **Gestión de Certificados** permite la gestión de certificados digitales en un equipo.

### Asistente

|                                                                                                                                                                                                                                                                                                                                   |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-cert.png" class="media" title="gecoscc:politicas:gecoscc-cert.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-cert.png" class="mediaright" width="600" /></a> |

### Parámetros

| Parámetro                       | Descripción                            |
|---------------------------------|----------------------------------------|
| **Almacenes de claves de Java** | Ruta con el almacén de claves de java. |

### Certificados raíces de Autoridades de Certificación (CA)

| Parámetro               | Descripción                                  |
|-------------------------|----------------------------------------------|
| **Nombre**              | Nombre del certificado digital.              |
| **Uri del certificado** | Dirección donde se encuentra el certificado. |

### Implicaciones de retirar la política

Se deja de vigilar que los certificados digitales se gestionen.

Fondo de escritorio
-------------------

La política **Fondo de escritorio** permite establecer una imagen como **fondo de escritorio**.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-background.png" class="media" title="gecoscc:politicas:gecoscc-background.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-background.png" class="mediaright" width="600" /></a> |

Se trata de la ruta a un fichero local. Si se desea usar un fondo que no se encuentra presente en la máquina, debe usarse la política **<a href="./v2-gecoscc-politicas-local_file" class="wikilink1" title="gecoscc:politicas:local_file">local_files</a>** para copiarlo a la máquina; pueden aplicarse ambas políticas en la misma sincronización del puesto.

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-screensaver" class="wikilink1" title="gecoscc:politicas:screensaver">screensaver</a> y <a href="./v2-gecoscc-politicas-local_file" class="wikilink1" title="gecoscc:politicas:local_file">local_files</a>

| Parámetro  | Descripción                                             |
|------------|---------------------------------------------------------|
| **Imagen** | Ruta del fichero que se usará como fondo de escritorio. |

### Implicaciones de retirar la política

Se deja de vigilar que el fondo de escritorio sea el que se indicó en la política, aunque no se retira.

### Ejemplo

Busque un fichero de imagen apropiado en el puesto y teclee la ruta completa , Por ejemplo **/usr/share/backgrounds/linuxmint-qiana/9dzign\_flame.png**

Pulse **Guardar**. Acepte los cambios.

Vaya al puesto de trabajo y entre con un usuario al que le esté aplicando esta política. Espere a que se actualice. Compruebe que el fondo de escritorio ha cambiado.

En un entorno real, el fondo de escritorio estaría empaquetado en el repositorio o se descargaría desde una url usando la política de copia de ficheros.

Menú de aplicaciones
--------------------

La política **Menú de aplicaciones** permite modificar las entradas del **menú de aplicaciones**.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-desktopmenu.png" class="media" title="gecoscc:politicas:gecoscc-desktopmenu.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-desktopmenu.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-desktop_control" class="wikilink1" title="gecoscc:politicas:desktop_control">desktop_control</a> y <a href="./v2-gecoscc-politicas-user_launchers" class="wikilink1" title="gecoscc:politicas:user_launchers">user_launchers</a>

| Parámetro                      | Descripción                                                                                                   |
|--------------------------------|---------------------------------------------------------------------------------------------------------------|
| **Añadir aplicación al menú**  | Nombres de los ficheros de tipo `.desktop` (incluyendo dicha extensión) a añadir al menú de aplicaciones.     |
| **Quitar aplicación del menú** | Nombres de los ficheros de tipo `.desktop` (incluyendo dicha extensión) para quitar del menú de aplicaciones. |

Puede añadir todos los que desee.

### Implicaciones de retirar la política

Se deja de vigilar que el menú de aplicaciones tenga las entradas indicadas en la política.

file\_browser
-------------

La política **file\_browser** permite configurar el **navegador de archivos**. Puede definir el número de clics para abrir archivos, el comportamiento de la papelera y la vista de ficheros entre otros.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-filebrowser.png" class="media" title="gecoscc:politicas:gecoscc-filebrowser.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-filebrowser.png" class="mediaright" width="600" /></a> |

### Parámetros

| Parámetro                                                    | Descripción                                                                                     |
|--------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| **Política de click**                                        | Número de clics para realizar una acción, puede ser único o doble clic.                         |
| **Confirmar al vaciar la papelera**                          | Establece si se pide confirmación a la hora de vaciar la papelera.                              |
| **Mostrar archivos ocultos**                                 | Establece si se muestran los ficheros ocultos.                                                  |
| **Mostrar el icono de búsqueda en la barra de herramientas** | Establece si se muestra el botón para búsquedas en la interfaz.                                 |
| **Visualización de archivos**                                | Determina la vista de los ficheros y directorios, puede ser: vista de iconos, lista o compacta. |

### Implicaciones de retirar la política

Se deja de vigilar que la configuración del navegador de archivos sea la indicada en la política.

Permisos para compartir
-----------------------

La política **Permisos para compartir** establece si un usuario puede o no **compartir recursos** en red.

Esta política no tendrá efecto hasta que el usuario no vuelva a autenticarse. Es decir, si se aplica esta política mientras que un usuario esta autenticado no tendrá efecto hasta el próximo inicio de sesión.

### Asistente

|                                                                                                                                                                                                                                                                                                                                            |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-sharing.png" class="media" title="gecoscc:politicas:gecoscc-sharing.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-sharing.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-user_mount" class="wikilink1" title="gecoscc:politicas:user_mount">user_mount</a>

| Parámetro             | Descripción                                                        |
|-----------------------|--------------------------------------------------------------------|
| **¿Puede compartir?** | Casilla para marcar si el usuario puede compartir recursos en red. |

### Implicaciones de retirar la política

Se deja de vigilar que el usuario pueda o no compartir recursos en red.

### Ejemplo

Seleccione un usuario o una unidad organizativa que contenga usuarios. Aplique esta política pero no marque la casilla.

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y entre con un usuario al que le esté aplicando esta política. Espere a que se actualice. Abra el administrador de archivos, seleccione una carpeta y compruebe que el usuario no puede compartirla.

Adicionalmente puede abrir un terminal de comandos y teclear **id nombredeusuario**. Se le muestran los grupos a los que pertenece el usuario y entre ellos debe estar el grupo **sambashare**

Carpeta para sincronizar
------------------------

La política **Carpeta para sincronizar** permite **sincronizar** los contenidos locales de un usuario con una unidad en red.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                     |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-foldersync.png" class="media" title="gecoscc:politicas:gecoscc-foldersync.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-foldersync.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-local_file" class="wikilink1" title="gecoscc:politicas:local_file">local_file</a>

| Parámetro           | Descripción                                                  |
|---------------------|--------------------------------------------------------------|
| **URL de Owncloud** | La carpeta destino donde sincronizar los contenidos locales. |

### Implicaciones de retirar la política

Se deja de vigilar que los contenidos del usuario y la unidad en red estén sincronizados.

Salvapantallas
--------------

La política **Salvapantallas** permite **establecer un salvapantallas**, el retardo y si hay bloqueo con contraseña.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-screensaver.png" class="media" title="gecoscc:politicas:gecoscc-screensaver.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-screensaver.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-desktop_background" class="wikilink1" title="gecoscc:politicas:desktop_background">desktop_background</a>

| Parámetro                        | Descripción                                                                                   |
|----------------------------------|-----------------------------------------------------------------------------------------------|
| **Oscurecer pantalla**           | Casilla para establecer si el salvapantallas aparece tras cierto tiempo de inactividad.       |
| **Retraso de inactividad**       | Tiempo de inactividad (en segundos) que debe transcurrir para que aparezca el salvapantallas. |
| **Permitir bloqueo de pantalla** | Casilla para establecer si se bloquea la el salvapantallas con contraseña.                    |
| **Tiempo hasta el bloqueo**      | Tiempo (en segundos) que debe transcurrir para bloquear el salvapantallas.                    |

### Implicaciones de retirar la política

Se deja de vigilar que el salvapantallas y su configuración sean los indicados en la política.

### Ejemplo

Rellene los siguientes datos:

-   Oscurecer pantalla: activado

-   Retraso de inactividad: 30

-   Permitir bloqueo de pantalla: activado

-   Tiempo hasta el bloqueo: 20

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Abra una sesión con el usuario al que ha aplicado esta política. No toque el teclado ni el ratón durante 30 segundos y compruebe que el salvapantallas se activa. Si pulsa alguna tecla antes de 20 segundos, el salvapantallas se desactivará, y si pasan esos 20 segundos, el salvapantallas se bloqueará y necesitará la contraseña del usuario para desactivarlo.

Adicionalmente puede comprobar estos valores abriendo un terminal de comandos (con el usuario al que esta aplicando esta política) y tecleando estas órdenes:

Para comprobar que el salvapantallas saltará por inactividad:

`gsettings get org.cinnamon.desktop.screensaver idle-activation-enabled`

Para ver el tiempo programado para que salte el salvapantallas:

`gsettings get org.cinnamon.desktop.session idle-delay`

Para comprobar que el salvapantallas se bloqueará por contraseña:

`gsettings get org.cinnamon.desktop.screensaver lock-enabled`

Para ver el tiempo programado para que el salvapantallas requiera contraseña:

`gsettings get org.cinnamon.desktop.screensaver lock-delay`

Opciones de apagado
-------------------

La política **Opciones de apagado** permite establecer las acciones disponibles al intentar **apagar** el puesto de trabajo.

### Asistente

|                                                                                                                                                                                                                                                                                                                                               |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-shutdown.png" class="media" title="gecoscc:politicas:gecoscc-shutdown.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-shutdown.png" class="mediaright" width="600" /></a> |

### Parámetros

| Parámetro                | Descripción                                                                                      |
|--------------------------|--------------------------------------------------------------------------------------------------|
| **¿Desactivar apagado?** | Establece la opción que permitirá o no el poder cerrar la sesión, apagar, o reiniciar el equipo. |

### Implicaciones de retirar la política

Se deja de vigilar que las opciones de apagado indicadas en la política se muestran en el menú de apagado.

Aplicaciones que se ejecutarán al inicio
----------------------------------------

La política **Aplicaciones que se ejecutarán al inicio** permite añadir **aplicaciones al inicio** de sesión de los usuarios.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-autostart.png" class="media" title="gecoscc:politicas:gecoscc-autostart.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-autostart.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-scripts_launch" class="wikilink1" title="gecoscc:politicas:scripts_launch">scripts_launch</a>

| Parámetro        | Descripción                                                                                                             |
|------------------|-------------------------------------------------------------------------------------------------------------------------|
| **Aplicaciones** | Nombres de los ficheros de tipo `.desktop` (incluyendo dicha extensión) de las aplicaciones a lanzar durante el inicio. |

Puede incluir todas las que desee.

### Implicaciones de retirar la política

Se deja de vigilar que se lancen al inicio las aplicaciones indicadas en la política.

User\_Launchers
---------------

La política **User\_Launchers** permite establecer **lanzadores de aplicaciones** en el escritorio.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                              |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-userlaunchers.png" class="media" title="gecoscc:politicas:gecoscc-userlaunchers.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-userlaunchers.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-desktop_control" class="wikilink1" title="gecoscc:politicas:desktop_control">desktop_control</a> y <a href="./v2-gecoscc-politicas-desktop_menu" class="wikilink1" title="gecoscc:politicas:desktop_menu">desktop_menu</a>

| Parámetro          | Descripción                                                                                                             |
|--------------------|-------------------------------------------------------------------------------------------------------------------------|
| **Acceso directo** | Nombres de los ficheros de tipo `.desktop` (incluyendo dicha extensión) de las aplicaciones a colocar en el escritorio. |

Puede añadir tantos como desee.

### Implicaciones de retirar la política

Se deja de vigilar que los lanzadores indicados en la política estén en el escritorio pero no se eliminan.

### Posibles errores contemplados

Si obtenemos un error en el cual nos indica lo siguiente `2014/12/12 12:12:12: Is a directory - /home/usuario/Escritorio/` es debido a que el usuario no se ha entrado nunca en el equipo, es necesario que éste entre por primera vez en el equipo para que genere el Escritorio

Montaje de unidades externas
----------------------------

La política **Montaje de unidades externas** permite establecer si un usuario puede o no acceder a **unidades de almacenamiento externas** (pendrives, discos USB, otras particiones del disco, etc). Esta política no afecta al montaje de unidades de almacenamiento en red.

En un puesto GECOS vinculado a un Centro de Control, el usuario no puede montar unidades externas hasta no concederle este permiso.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-usermount.png" class="media" title="gecoscc:politicas:gecoscc-usermount.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-usermount.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-folder_sharing" class="wikilink1" title="gecoscc:politicas:folder_sharing">folder_sharing</a>

| Parámetro          | Descripción                                                                              |
|--------------------|------------------------------------------------------------------------------------------|
| **¿Puede montar?** | Casilla que establece si el usuario puede acceder a unidades de almacenamiento externas. |

### Implicaciones de retirar la política

Se deja de vigilar si el usuario puede acceder o no a unidades de almacenamiento externas. El usuario queda con la autorización que tenía en el momento de retirar la política.

Navegador Web
-------------

La política **Navegador Web** permite definir favoritos, página de inicio, plugins, certificados y diversas opciones de **configuración del navegador**. Las opciones accesibles son las mismas que se presentan en el navegador abriendo about:config y la advertencia debe ser la misma: “úselas solo si está seguro de lo que está haciendo”.

### Asistente

|                                                                                                                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc-web_browser.png" class="media" title="gecoscc-web_browser.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc-web_browser.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-cert" class="wikilink1" title="gecoscc:politicas:cert">cert</a> y <a href="./v2-gecoscc-politicas-network" class="wikilink1" title="gecoscc:politicas:network">network</a>

Configuraciones

| Parámetro     | Descripción                                                                           |
|---------------|---------------------------------------------------------------------------------------|
| Clave         | Dato para modificar alguna configuración del navegador web.                           |
| Tipo de valor | Tenemos tres tipos de datos para elegir, texto, numérico y booleano.                  |
| cadena        | En el caso de que haya que introducir un dato tipo texto rellenaremos esta opción.    |
| numero        | En el caso de que haya que introducir un dato tipo numérico rellenaremos esta opción. |
| booleano      | En el caso de que sea del tipo activar o desactivar marcaremos esta opción.           |

Marcadores

| Parámetro | Descripción                            |
|-----------|----------------------------------------|
| Nombre    | Nombre que tendrá el marcador elegido. |
| Uri       | Dirección donde localizar el marcador. |

Certificados

| Parámetro | Descripción                               |
|-----------|-------------------------------------------|
| Nombre    | Nombre que tendrá el certificado elegido. |
| Uri       | Dirección donde localizar el certificado. |

Plugins

| Parámetro | Descripción                          |
|-----------|--------------------------------------|
| Acción    | Se podra instalar o desinstalar.     |
| Nombre    | Nombre que tendrá el plugin elegido. |
| Uri       | Dirección donde localizar el plugin. |

### Implicaciones de retirar la política

Se deja de vigilar que la configuración del navegador indicada en la política siga presente.


