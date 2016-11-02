Políticas
=========

Lanzador de scripts
-------------------

La política **Lanzador de scripts** establece el **lanzamiento de scripts** durante el arranque o apagado del sistema.

El script o comando debe existir en el puesto y ser ejecutable (debe estar en una ruta de búsqueda de ejecutables)

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                    |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-scriptslauncher.png" class="media" title="gecoscc:politicas:gecoscc-scriptslauncher.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-scriptslauncher.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-user_apps_autostart" class="wikilink1" title="gecoscc:politicas:user_apps_autostart">user_apps_autostart</a>

| Parámetro                           | Descripción                                       |
|-------------------------------------|---------------------------------------------------|
| **Script para ejecutar al inicio**  | Scripts a lanzar durante el arranque del sistema. |
| **Script para ejecutar al apagado** | Scripts a lanzar durante el apagado del sistema.  |

Puede incluir todos los que desee.

### Implicaciones de retirar la política

Se retira el lanzamiento de los scripts indicados.

### Ejemplo

Cree en el directorio **/usr/local/bin** del puesto un script sencillo (**gecos-user-log.sh**)que guarde en un fichero la hora en se ejecuta:

\#!/bin/sh

date &gt; &gt; /var/log/user.log

Cambie los permisos para que sea ejecutable y pruébelo una vez, lanzándolo manualmente.

Vuelva al Centro de Control. Pulse **+** y escriba gecos-user-log.sh.

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y reinicielo. Haga login para verificar que en el archivo **/var/log/user.log** se ha grabado la fecha y hora en que arrancó el equipo.

En un entorno real, el script estaría empaquetado en el repositorio o se descargaría desde una url usando la política de copia de ficheros.


