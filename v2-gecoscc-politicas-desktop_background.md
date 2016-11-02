Políticas
=========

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


