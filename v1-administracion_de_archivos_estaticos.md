<a href="#administrando_los_puestos_de_trabajo_gecos_remotamente" id="administrando_los_puestos_de_trabajo_gecos_remotamente">Administrando los puestos de trabajo GECOS remotamente</a>
========================================================================================================================================================================================

<a href="#extploreradministracion_de_archivos_estaticos" id="extploreradministracion_de_archivos_estaticos">eXtplorer: administración de archivos estáticos</a>
---------------------------------------------------------------------------------------------------------------------------------------------------------------

Durante el mantenimiento de una red de ordenadores, encontrará que para algunas tareas necesita **enviar ficheros** concretos a los puestos: fondos de escritorio, tipos de letra, plantillas… Para gestionar estos archivos estáticos, el servidor GECOS provee un sencillo administrador con interfaz web con el que puede subir contenidos y servirlos automáticamente por `http`. Las recetas incluidas en CHEF hacen uso de ficheros estáticos, por lo que es recomendable saber manejar eXtplorer.

Puede encontrar eXtplorer en la ruta <a href="http://url_del_servidor_GECOS/filemanager/" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/filemanager/">http://url_del_servidor_GECOS/filemanager/</a>

|                                                                                                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                                                                                              |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer1.png" class="media" title="extplorer1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer1.png" title="Paso 1: Introduzca usuario y contraseña para autenticarse." alt="Paso 1: Introduzca usuario y contraseña para autenticarse." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer2.png" class="media" title="extplorer2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer2.png" title="Paso 2: Aparece la pantalla principal de eXtplorer." alt="Paso 2: Aparece la pantalla principal de eXtplorer." class="mediacenter" width="300" /></a> |
| Paso 1: Introduzca usuario y contraseña para autenticarse.                                                                                                                                                                                                                                                                                                                                                 | Paso 2: Aparece la pantalla principal de eXtplorer.                                                                                                                                                                                                                                                                                                                                          |

### <a href="#subir_un_archivo" id="subir_un_archivo">Subir un archivo</a>

La opción quizás más interesante de eXtplorer es la subida de archivos. Si quiere que sean públicos, súbalos al directorio «Public» y estarán disponibles en la ruta <a href="https://url_del_servidor/Public" class="uri" class="urlextern" title="https://url_del_servidor/Public">https://url_del_servidor/Public</a>.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer-subir1.png" class="media" title="extplorer-subir1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer-subir1.png" title="Paso 1: Abra el diálogo de subida de archivos." alt="Paso 1: Abra el diálogo de subida de archivos." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer-subir2.png" class="media" title="extplorer-subir2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer-subir2.png" title="Paso 2: Elija los archivos a subir en «Examinar» y pulse «Grabar»." alt="Paso 2: Elija los archivos a subir en «Examinar» y pulse «Grabar»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer-subir3.png" class="media" title="extplorer-subir3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/extplorer-subir3.png" title="Paso 3: El fichero queda almacenado en el servidor." alt="Paso 3: El fichero queda almacenado en el servidor." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Abra el diálogo de subida de archivos.</td>
<td>Paso 2: Elija los archivos a subir en «Examinar»<br />
y pulse «Grabar».</td>
<td>Paso 3: El fichero queda almacenado en el servidor.</td>
</tr>
</tbody>
</table>

Solo tiene que abrir el diálogo de subida de ficheros pulsando el icono azul con la flecha hacia arriba. En la ventana que aparece puede seleccionar múltiples archivos para subir. Cuando haya terminado, pulse «Grabar» y los ficheros serán subidos y almacenados en el directorio actual.

### <a href="#descargar_un_archivo" id="descargar_un_archivo">Descargar un archivo</a>

Los archivos disponibles en el servidor pueden ser descargados en local usando la interfaz. Simplemente haga click derecho sobre él y elija «Descargar». Si desea descargar más de un archivo o uno o varios directorios, deberá crear antes un archivador (ZIP o TAR) que los contenga, seleccionando los ficheros deseados manteniendo pulsada la tecla `Ctrl`, y finalmente pulsando la opción «Archivar» del menú.

### <a href="#modificar_permisos_de_un_archivo" id="modificar_permisos_de_un_archivo">Modificar permisos de un archivo</a>

Para restringir el acceso a ciertos archivos puede modificar los permisos de lectura, escritura y ejecución. Puede aplicar estos cambios también a directorios recursivamente.

Puede aprender más sobre permisos en <a href="http://en.wikipedia.org/wiki/es:Permisos%20de%20acceso%20a%20archivos" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/es:Permisos de acceso a archivos">Permisos de acceso a archivos</a>.

### <a href="#borrar_un_archivo" id="borrar_un_archivo">Borrar un archivo</a>

Puede borrar un archivo desde la interfaz haciendo click derecho y eligiendo «Borrar». Para borrar varios archivos a la vez, mantenga pulsada la tecla `Ctrl` y elíjalos todos.

### <a href="#otras_opciones" id="otras_opciones">Otras opciones</a>

Además de las opciones anteriores, eXtplorer puede hacer las siguientes cosas:

-   Búsquedas de ficheros

-   Editar ficheros: un pequeño editor para ficheros de texto.

-   Renombrar ficheros

-   Empaquetar ficheros: con soporte para varias extensiones de empaquetado y compresión (zip, tar, tar/gz, tar/bzip2).


