<a href="#interfaz_de_kitchen" id="interfaz_de_kitchen">Interfaz de Kitchen</a>
===============================================================================

<a href="#usuarios_users" id="usuarios_users">Usuarios (Users)</a>
------------------------------------------------------------------

La información relativa a **usuarios** se encuentra en el apartado «Users», donde puede ver un listado con todos los usuarios y a qué nodos pertenecen. Para modificar las preferencias de un usuario, simplemente pulse sobre él y le llevará a una pantalla de configuración. A continuación se explican todas las opciones que puede configurar.

Para poder modificar las preferencias de un usuario, el usuario debe estar en el grupo `users_managed`. Vea <a href="./v1-kitchen_-_administracion" class="wikilink1" title="v1:kitchen_-_administracion">cómo agregar nodos</a> a un grupo.

### <a href="#protector_de_pantalla_screensaver" id="protector_de_pantalla_screensaver">Protector de pantalla (screensaver)</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/edit-user.png" class="media" title="edit-user.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/edit-user.png" title="Pantalla de configuración de preferencias de usuario." alt="Pantalla de configuración de preferencias de usuario." class="mediaright" width="300" /></a> Aquí puede configurar diversas opciones sobre la **pantalla**, como su oscurecimiento, bloqueo y apagado automático tras un tiempo de inactividad.

| Parámetro         | Traducción            | Explicación                                          |
|-------------------|-----------------------|------------------------------------------------------|
| **Darken screen** | Oscurecer pantalla    | Oscurecer la pantalla tras un tiempo de inactividad. |
| **Idle time**     | Tiempo de inactividad | Establece el tiempo de inactividad (en segundos).    |
| **Lock screen**   | Bloqueo de pantalla   | Bloqueo de pantalla cuando el PC está inactivo.      |
| **Lock time**     | Tiempo de bloqueo     | Establece el tiempo de bloqueo (en segundos).        |

### <a href="#aplicaciones_al_inicio_autostart" id="aplicaciones_al_inicio_autostart">Aplicaciones al inicio (autostart)</a>

Puede definir las **aplicaciones** que se ejecutarán al inicio.

| Parámetro                            | Traducción            | Explicación                                                       |
|--------------------------------------|-----------------------|-------------------------------------------------------------------|
| **Desktop file name of application** | Fichero de aplicación | Establece el fichero de aplicación (por ejemplo `gedit.desktop`). |

### <a href="#carpetas_compartidas_network_folders" id="carpetas_compartidas_network_folders">Carpetas compartidas (network_folders)</a>

Si desea permitir el uso de **carpetas compartidas**, aquí puede hacerlo.

| Parámetro           | Traducción     | Explicación                                       |
|---------------------|----------------|---------------------------------------------------|
| **Remote resource** | Recurso remoto | URIs en formato UNIX (smb://servername/resource). |
| **Action**          | Acción         | Añadir o eliminar el recurso remoto.              |

### <a href="#pagina_de_inicio_web_start_page" id="pagina_de_inicio_web_start_page">Página de inicio (web_start_page)</a>

Es posible definir la **página de inicio** del navegador.

| Parámetro    | Traducción       | Explicación                                                         |
|--------------|------------------|---------------------------------------------------------------------|
| **Homepage** | Página de inicio | La página web que se abrirá cada vez que se inicie Mozilla Firefox. |

### <a href="#fondo_de_escritorio_background" id="fondo_de_escritorio_background">Fondo de escritorio (background)</a>

Puede poner como **fondo de escritorio** la imagen que desee, simplemente incluya la URL donde se encuentra el fichero de imagen para que pueda ser descargado. Para esto es útil usar <a href="./v1-inicio#extploreradministracion_de_archivos_estaticos" class="wikilink1" title="v1:inicio">eXplorer</a>.

| Parámetro           | Traducción       | Explicación                                            |
|---------------------|------------------|--------------------------------------------------------|
| **Background name** | Nombre del fondo | Un nombre descriptivo para el fondo de escritorio.     |
| **Background url**  | URL del fondo    | Una URL desde la que descargar el fondo de escritorio. |

### <a href="#recursos_compartidos_resource_sharing" id="recursos_compartidos_resource_sharing">Recursos compartidos (resource_sharing)</a>

Esta receta requiere que el usuario salga de la sesión para que se apliquen los cambios.

Establezca si el usuario puede **compartir recursos**.

| Parámetro                  | Traducción                    | Explicación                                            |
|----------------------------|-------------------------------|--------------------------------------------------------|
| **Allow resource sharing** | Permitir recursos compartidos | Establece si el usuario puede o no compartir recursos. |

### <a href="#proxy_proxy" id="proxy_proxy">Proxy (proxy)</a>

Aquí puede indicar un **proxy** (HTTP o SOCKS) para las conexiones de red.

| Parámetro        | Traducción       | Explicación                                   |
|------------------|------------------|-----------------------------------------------|
| **Mode**         | Modo             | Activa (en modo manual) o desactiva el proxy. |
| **Host (HTTP)**  | Servidor (HTTP)  | IP del proxy HTTP.                            |
| **Port (HTTP)**  | Puerto (HTTP)    | Puerto del proxy HTTP.                        |
| **Host (SOCKS)** | Servidor (SOCKS) | IP del proxy SOCKS.                           |
| **Port (SOCKS)** | Puerto (SOCKS)   | Puerto del proxy SOCKS.                       |

### <a href="#unidades_externas_external_units" id="unidades_externas_external_units">Unidades externas (external_units)</a>

Habilite o deshabilite la posibilidad de usar **unidades externas** (por ejemplo memorias USB).

| Parámetro | Traducción | Explicación                                             |
|-----------|------------|---------------------------------------------------------|
| **Mount** | Montar     | Activar o desactivar el montaje de unidades extraibles. |

### <a href="#marcadores_y_favoritos_web_bookmarks" id="marcadores_y_favoritos_web_bookmarks">Marcadores y favoritos (web_bookmarks)</a>

También puede añadir **marcadores y favoritos** para el navegador web.

| Parámetro | Traducción | Explicación                 |
|-----------|------------|-----------------------------|
| **Title** | Título     | Un título para el marcador. |
| **URL**   | URL        | La URL de la web.           |

### <a href="#lanzadores_launchers" id="lanzadores_launchers">Lanzadores (launchers)</a>

Por último, puede configurar **lanzadores** de aplicación.

| Parámetro                            | Traducción                         | Explicación                                                                |
|--------------------------------------|------------------------------------|----------------------------------------------------------------------------|
| **Desktop file name of application** | Nombre de fichero de la aplicación | Establece el nombre de fichero del lanzador (por ejemplo `gnome.desktop`). |


