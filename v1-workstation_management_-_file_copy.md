<a href="./v1-workstation_management_-_file_copy" id="recetas">Recetas</a>
==========================================================================

<a href="" id="workstation_managementfile_copy">workstation_management::file_copy</a>
-------------------------------------------------------------------------------------

Recetas relacionadas

<a href="./v1-workstation_management_-_file_delete" class="wikilink1" title="v1:workstation_management_-_file_delete">workstation_management::file_delete</a>

Esta receta le permite **copiar uno o más ficheros** a los puestos de trabajo GECOS.

### <a href="./v1-workstation_management_-_file_copy" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/file_copy.png" class="media" title="file_copy.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/file_copy.png" class="media" /></a>

### <a href="./v1-workstation_management_-_file_copy" id="parametros">Parámetros</a>

| Parámetro            | Traducción          | Explicación                                                                                                                                                                                                                                                |
|----------------------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **File URL**         | URL del fichero     | URL desde la que se copiará el fichero. Puede usar <a href="./v1-inicio#extploreradministracion_de_archivos_estaticos" class="wikilink1" title="v1:inicio">eXtplorer</a> para subir el fichero al servidor previamente y así tenerlo en una URL accesible. |
| **Destination path** | Ruta de destino     | Ruta en la que se copiará el fichero.                                                                                                                                                                                                                      |
| **Owner user**       | Usuario propietario | Qué usuario es el propietario.                                                                                                                                                                                                                             |
| **Owner group**      | Grupo propietario   | Qué grupo es el propietario.                                                                                                                                                                                                                               |
| **Mode**             | Modo                | Permisos de lectura, escritura y ejecución sobre el fichero.                                                                                                                                                                                               |
| **Overwrite**        | Sobreescribir       | Sobreescribe si existe un fichero con el mismo nombre.                                                                                                                                                                                                     |

### <a href="./v1-workstation_management_-_file_copy" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de comprobar que el fichero existe en la ruta indicada. Retirar la receta no borrará el fichero.


