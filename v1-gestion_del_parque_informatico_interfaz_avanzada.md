<a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="administrando_los_puestos_gecos_remotamente">Administrando los puestos GECOS remotamente</a>
================================================================================================================================================================

<a href="" id="chefgestion_del_parque_informatico_interfaz_avanzada">Chef: gestión del parque informático (interfaz avanzada)</a>
---------------------------------------------------------------------------------------------------------------------------------

La gestión remota y centralizada de los puestos GECOS se lleva a cabo mediante una potente y versátil aplicación denominada **Chef**. Chef dispone de una interfaz web que facilita un primer acercamiento, pero requiere importantes conocimientos técnicos para ser utilizada apropiadamente.

Aunque el servidor GECOS incluye esta interfaz web de Chef como recurso para administradores avanzados, se recomienda el <a href="./v1-inicio#kitchengestion_del_parque_informatico" class="wikilink1" title="v1:inicio">uso de Kitchen</a> para el trabajo diario de los puestos remotos.

Puede encontrar Chef en la ruta <a href="http://url_del_servidor_GECOS/" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/">http://url_del_servidor_GECOS/</a>

Se recomienda el <a href="./v1-inicio#kitchengestion_del_parque_informatico" class="wikilink1" title="v1:inicio">uso de Kitchen</a> para el trabajo diario de los puestos remotos.

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="entornos_environments">Entornos (Environments)</a>

Este apartado permite controlar diversos **entornos** potenciales, como producción, desarrollo o testing. El predeterminado es `_default`.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-environments.png" class="media" title="chef-environments.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-environments.png" class="media" width="900" /></a>

Vea la documentación para <a href="http://wiki.opscode.com/display/chef/Environments" class="urlextern" title="http://wiki.opscode.com/display/chef/Environments">Environments</a> de Chef.

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="busqueda_search">Búsqueda (Search)</a>

Permite hacer **búsquedas** en todos los demás apartados, usando el formato `atributo:valor`.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-search.png" class="media" title="chef-search.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-search.png" class="media" width="900" /></a>

Vea la documentación sobre <a href="http://wiki.opscode.com/display/chef/Search" class="urlextern" title="http://wiki.opscode.com/display/chef/Search">Búsquedas</a> de Chef.

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="estado_status">Estado (Status)</a>

Muestra el **estado** actual de los nodos además de información sobre el sistema operativo, el tiempo que llevan funcionando, dirección IP, etc.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-status.png" class="media" title="chef-status.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-status.png" class="media" width="900" /></a>

| Parámetro         | Traducción               | Explicación                                                                                                                                                                                                                          |
|-------------------|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Node name**     | Nombre de nodo           | El nombre del nodo.                                                                                                                                                                                                                  |
| **Platform**      | Plataforma               | El sistema operativo y versión del nodo.                                                                                                                                                                                             |
| **FQDN**          | FQDN                     | Nombre de dominio que incluye el nombre de la computadora y el nombre de dominio asociado a ese nodo (<a href="http://en.wikipedia.org/wiki/es:FQDN" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/es:FQDN">FQDN</a>.) |
| **IP address**    | Dirección IP             | Dirección IP del nodo.                                                                                                                                                                                                               |
| **Uptime**        | Tiempo en funcionamiento | Tiempo que lleva el nodo encendido y conectado al servidor.                                                                                                                                                                          |
| **Last check-in** | Última conexión          | Fecha en la que fue visto por última vez.                                                                                                                                                                                            |
| **Runlist**       | Lista de ejecuciones     | Listado de recetas asociadas al nodo.                                                                                                                                                                                                |

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="clientes_clients">Clientes (Clients)</a>

Listado de todos los **clientes** y sus certificados, necesarios para que Chef trabaje adecuadamente.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-clients.png" class="media" title="chef-clients.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-clients.png" class="media" width="900" /></a>

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="roles_roles">Roles (Roles)</a>

Los **roles** predeterminados son `users_managed` y `default_group`.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cookbook-roles.png" class="media" title="cookbook-roles.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cookbook-roles.png" class="media" width="900" /></a>

| Roles              | Explicación                                                                        |
|--------------------|------------------------------------------------------------------------------------|
| **users\_managed** | Para hacer cambios en la configuración de un usuario, su nodo debe tener este rol. |
| **default\_group** | Se unen todos los nodos por defecto.                                               |

Vea la documentación sobre <a href="http://wiki.opscode.com/display/chef/Roles" class="urlextern" title="http://wiki.opscode.com/display/chef/Roles">Roles</a> de Chef.

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="nodos_nodes">Nodos (Nodes)</a>

Todos los **nodos** que el servidor Chef tiene bajo su control. Puede editar la información relativa a los nodos, crear otros o borrarlos.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-nodes.png" class="media" title="chef-nodes.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-nodes.png" class="media" width="900" /></a>

Vea la documentación sobre <a href="http://wiki.opscode.com/display/chef/Nodes" class="urlextern" title="http://wiki.opscode.com/display/chef/Nodes">Nodos</a> de Chef.

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="recetarios_cookbooks">Recetarios (Cookbooks)</a>

Un **recetario** es un conjunto de recetas de temática común, que pueden actualizarse conjuntamente cuando existan nuevas versiones. Este apartado muestra un listado de los recetarios disponibles.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-cookbooks.png" class="media" title="chef-cookbooks.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-cookbooks.png" class="media" width="800" /></a>

| Recetarios                  | Explicación                                                                                                                 |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **ohai-gecos**              | Recoge toda la información correspondiente a los nodos, información que posteriormente podrá ser usada por ciertas recetas. |
| **printers\_management**    | Recetas sobre impresoras y su manejo.                                                                                       |
| **software\_management**    | Recetas acerca de instalación de perfiles de software.                                                                      |
| **usermanagement**          | Recetas sobre las preferencias de los usuarios: fondo de pantalla, recursos compartidos, acceso a unidades extraibles, etc. |
| **workstation\_management** | Otras recetas para el manejo del nodo.                                                                                      |

Vea la documentación para <a href="http://wiki.opscode.com/display/chef/Cookbooks" class="urlextern" title="http://wiki.opscode.com/display/chef/Cookbooks">Recetarios</a> de Chef.

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="databags">Databags</a>

Los **databags** almacenan pares `clave-valor` en Chef. Puede listar los databags disponibles o crear otros nuevos.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-databags.png" class="media" title="chef-databags.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-databags.png" class="media" width="900" /></a>

| Databag                 | Traducción             | Explicación                                     |
|-------------------------|------------------------|-------------------------------------------------|
| **available\_printers** | Impresoras disponibles | Impresoras configuradas por el administrador.   |
| **printers**            | Impresoras             | Listado de fabricantes y modelos de impresora.  |
| **sources\_list**       | Repositorios           | Repositorios de software.                       |
| **users**               | Usuarios               | Los usuarios de los puestos de trabajo o nodos. |

Vea la documentación para <a href="http://wiki.opscode.com/display/chef/Data+Bags" class="urlextern" title="http://wiki.opscode.com/display/chef/Data+Bags">Databags</a> de Chef.

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="usuarios_users">Usuarios (Users)</a>

Los **usuarios** de la pestaña «Users» son aquellos que tienen acceso la interfaz web de Chef, no hay que confundirlos con los usuarios de los nodos. Puede listarlos, modificarlos o crear otros nuevos.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-users.png" class="media" title="chef-users.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-users.png" class="media" width="900" /></a>

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="hardware">Hardware</a>

Detalles sobre el **hardware** de cada uno de los nodos. Esta información es recogida automáticamente, no tiene que inventariarla:

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-hardware.png" class="media" title="chef-hardware.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-hardware.png" class="media" width="900" /></a>

| Parámetro         | Traducción      | Explicación                           |
|-------------------|-----------------|---------------------------------------|
| **Node name**     | Nombre del nodo | Nombre del nodo.                      |
| **Platform**      | Plataforma      | Sistema operativo y versión.          |
| **Serial number** | Número de serie | Número de serie.                      |
| **MAC address**   | Dirección MAC   | Dirección física del hardware de red. |
| **CPU**           | CPU             | Microprocesador.                      |
| **Total memory**  | Memoria total   | Memoria RAM total disponible.         |

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="errores_de_ejecucion_run_errors">Errores de ejecución (Run Errors)</a>

Contiene los últimos **errores de ejecución** surgidos durante la aplicación de las recetas. Los campos incluyen:

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-errors.png" class="media" title="chef-errors.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/chef-errors.png" class="media" width="900" /></a>

| Parámetro         | Traducción           | Explicación                                                 |
|-------------------|----------------------|-------------------------------------------------------------|
| **Node name**     | Nombre del nodo      | Nodo en el que ha surgido el error.                         |
| **Platform**      | Plataforma           | Sistema operativo y versión.                                |
| **IP address**    | Dirección IP         | Dirección IP del nodo.                                      |
| **Last check-in** | Visto por última vez | Fecha del error.                                            |
| **Message**       | Mensaje              | Mensaje de error.                                           |
| **Backtrace**     | Traza                | Traza del error (para poder encontrar la fuente del error). |

### <a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" id="mas_informacion">Más información</a>

Si desea saber más sobre Chef hay extensa información sobre el funcionamiento interno en su página web: <a href="http://wiki.opscode.com/" class="urlextern" title="http://wiki.opscode.com/">OPSCODE Chef</a>.


