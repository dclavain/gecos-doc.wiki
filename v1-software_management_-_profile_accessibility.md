<a href="./v1-software_management_-_profile_accessibility" id="recetas">Recetas</a>
===================================================================================

<a href="" id="software_managementprofile_accessibility">software_management::profile_accessibility</a>
-------------------------------------------------------------------------------------------------------

Esta receta **instala o desinstala el perfil de software de accesibilidad** que incluye los paquetes `gnome-orca` y `dasher`.

### <a href="./v1-software_management_-_profile_accessibility" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/accesibilidd.png" class="media" title="accesibilidd.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/accesibilidd.png" class="media" /></a>

### <a href="./v1-software_management_-_profile_accessibility" id="parametros">Parámetros</a>

| Parámetro             | Traducción             | Explicación                                                        |
|-----------------------|------------------------|--------------------------------------------------------------------|
| **Install or remove** | Instalar o desinstalar | `Yes` indica que se instalará el perfil y `No` que será eliminado. |
| **Package**           | Paquete                | Paquetes afectados: `gnome-orca` y `dasher`.                       |

### <a href="./v1-software_management_-_profile_accessibility" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de comprobar que el perfil de accesibilidad se encuentra instalado o desinstalado.


