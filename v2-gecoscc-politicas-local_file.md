Políticas
=========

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


