<a href="" id="recetas">Recetas</a>
===================================

<a href="" id="software_managementprofile_remote_access">software_management::profile_remote_access</a>
-------------------------------------------------------------------------------------------------------

Esta receta **instala o desinstala el perfil de software de acceso remoto** que incluye los paquetes `gecos-support`.

Aprenda a usar el **<a href="./v1-kitchen_-_puestos_de_trabajo#acciones-actions" class="wikilink1" title="v1:kitchen_-_puestos_de_trabajo">acceso remoto a través de VNC o SSH</a>**.

### <a href="" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/remote_access.png" class="media" title="remote_access.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/remote_access.png" class="media" /></a>

### <a href="" id="parametros">Parámetros</a>

| Parámetro             | Traducción             | Explicación                                                        |
|-----------------------|------------------------|--------------------------------------------------------------------|
| **Install or remove** | Instalar o desinstalar | `Yes` indica que se instalará el perfil y `No` que será eliminado. |
| **Package**           | Paquete                | Paquetes afectados: `gecos-support`.                               |

### <a href="" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos-b%C3%A1sicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de comprobar que el perfil de software de acceso remoto se encuentra instalado o desinstalado.


