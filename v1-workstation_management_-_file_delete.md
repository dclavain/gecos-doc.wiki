<a href="./v1-workstation_management_-_file_delete" id="recetas">Recetas</a>
============================================================================

<a href="" id="workstation_managementfile_delete">workstation_management::file_delete</a>
-----------------------------------------------------------------------------------------

Recetas relacionadas

<a href="./v1-workstation_management_-_file_copy" class="wikilink1" title="v1:workstation_management_-_file_copy">workstation_management::file_copy</a>

Esta receta le permite **borrar uno o más ficheros** de los puestos de trabajo GECOS.

### <a href="./v1-workstation_management_-_file_delete" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/file_delete.png" class="media" title="file_delete.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/file_delete.png" class="media" /></a>

### <a href="./v1-workstation_management_-_file_delete" id="parametros">Parámetros</a>

| Parámetro     | Traducción       | Explicación                                                  |
|---------------|------------------|--------------------------------------------------------------|
| **File path** | Ruta del fichero | La ruta donde se encuentra el fichero que se desea eliminar. |

### <a href="./v1-workstation_management_-_file_delete" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de comprobar que el fichero no existe.


