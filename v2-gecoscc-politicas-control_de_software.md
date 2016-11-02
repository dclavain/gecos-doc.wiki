Control de software
-------------------

Configuración de aplicaciones
-----------------------------

La política **Configuración de aplicaciones** permite establecer **configuraciones especiales** para determinadas aplicaciones.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-appconfig.png" class="media" title="gecoscc:politicas:gecoscc-appconfig.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-appconfig.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-package" class="wikilink1" title="gecoscc:politicas:package">package</a>

| Parámetro                         | Descripción                               |
|-----------------------------------|-------------------------------------------|
| **Configuración de Firefox**      | Configuración especial para Firefox.      |
| **Configuración de Thunderbird**  | Configuración especial para Thunderbird.  |
| **Configuración de Java**         | Configuración especial para Java.         |
| **Configuración de Libre Office** | Configuración especial para Libre Office. |

### Implicaciones de retirar la política

Se deja de vigilar que la configuración especial para cierta aplicación sea la indicada en la política.

Reglas de actualizaciones automáticas
-------------------------------------

La política **Reglas de actualizaciones automáticas** configura las **actualizaciones automáticas** del sistema para ciertas fechas o cuando se produzcan ciertas condiciones como inicio del sistema y apagado, inicio de la sesión y apagado, etc.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-autoupdates.png" class="media" title="gecoscc:politicas:gecoscc-autoupdates.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-autoupdates.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-package" class="wikilink1" title="gecoscc:politicas:package">package</a> y <a href="./v2-gecoscc-politicas-software_sources" class="wikilink1" title="gecoscc:politicas:software_sources">software_sources</a>

Existen tres opciones para configurar cuándo en el que se harán las actualizaciones. Puede usar solo una de ellas o varias a la vez.

| Parámetro  | Descripción                                                           |
|------------|-----------------------------------------------------------------------|
| **Mes**    | Número del mes o asterisco (`*`) para todos.                          |
| **Día**    | Número del día del mes o asterisco (`*`) para todos.                  |
| **Hora**   | Número de la hora (en formato 24 horas) o asterisco (`*`) para todas. |
| **Minuto** | Número del minuto o asterisco (`*`) para todos.                       |

| Parámetro                 | Descripción                                       |
|---------------------------|---------------------------------------------------|
| **Actualizar al inicio**  | Establece si se actualiza al arrancar el sistema. |
| **Actualizar al apagado** | Establece si se actualiza al apagar el sistema.   |

| Parámetro  | Descripción                 |
|------------|-----------------------------|
| **Día**    | Día de la semana.           |
| **Hora**   | Hora (en formato 24 horas). |
| **Minuto** | Minutos.                    |

### Implicaciones de retirar la política

Se dejan de ejecutar las actualizaciones automáticas bajo las condiciones indicadas en la política.

Administración de paquetes
--------------------------

La política **Administración de paquetes** permite instalar o desinstalar **paquetes** de software. Puede controlar el catálogo de aplicaciones disponible con la política <a href="./v2-gecoscc-politicas-software_sources" class="wikilink1" title="gecoscc:politicas:software_sources">software_sources</a>.

### Asistente

|                                                                                                                                                                                                                                                                                                                                            |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-package.png" class="media" title="gecoscc:politicas:gecoscc-package.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-package.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-app_config" class="wikilink1" title="gecoscc:politicas:app_config">app_config</a>, <a href="./v2-gecoscc-politicas-auto_updates" class="wikilink1" title="gecoscc:politicas:auto_updates">auto_updates</a> y <a href="./v2-gecoscc-politicas-software_sources" class="wikilink1" title="gecoscc:politicas:software_sources">software_sources</a>

| Parámetro                           | Descripción                                     |
|-------------------------------------|-------------------------------------------------|
| **Lista de paquetes para instalar** | Lista de los nombres de paquetes a instalar.    |
| **Lista de paquetes para eliminar** | Lista de los nombres de paquetes a desinstalar. |

### Implicaciones de retirar la política

Se deja de vigilar que los paquetes indicados en la política estén instalados o desinstalados.

software\_sources
-----------------

La política **software\_sources** permite añadir o eliminar **repositorios de software**. Esto sirve para controlar el catálogo de aplicaciones disponibles para instalación.

Los repositorios que GECOS trae por defecto son:

|     |                                                                                                                                                                          |                   |                                     |
|-----|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|-------------------------------------|
| deb | <a href="http://v2.gecos.guadalinex.org/ubuntu/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/ubuntu/">http://v2.gecos.guadalinex.org/ubuntu/</a> | precise           | main restricted universe multiverse |
| deb | <a href="http://v2.gecos.guadalinex.org/ubuntu/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/ubuntu/">http://v2.gecos.guadalinex.org/ubuntu/</a> | precise-updates   | main restricted universe multiverse |
| deb | <a href="http://v2.gecos.guadalinex.org/ubuntu/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/ubuntu/">http://v2.gecos.guadalinex.org/ubuntu/</a> | precise-security  | main restricted universe multiverse |
| deb | <a href="http://v2.gecos.guadalinex.org/ubuntu/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/ubuntu/">http://v2.gecos.guadalinex.org/ubuntu/</a> | precise-backports | main restricted universe multiverse |
| deb | <a href="http://v2.gecos.guadalinex.org/min/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/min/">http://v2.gecos.guadalinex.org/min/</a>          | maya              | main upstream import backport       |
| deb | <a href="http://v2.gecos.guadalinex.org/gecos/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/gecos/">http://v2.gecos.guadalinex.org/gecos/</a>    | v2                | main                                |

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                    |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-softwaresources.png" class="media" title="gecoscc:politicas:gecoscc-softwaresources.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-softwaresources.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-auto_updates" class="wikilink1" title="gecoscc:politicas:auto_updates">auto_updates</a> y <a href="./v2-gecoscc-politicas-package" class="wikilink1" title="gecoscc:politicas:package">package</a>

| Parámetro           | Descripción                                                                                                                                                                                                                                                                      |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Server key**      | Clave del servidor.                                                                                                                                                                                                                                                              |
| **Uri**             | Dirección de acceso al repositorio.                                                                                                                                                                                                                                              |
| **Components**      | Categorías en las que está organizado el repositorio: `main` (software soportado oficialmente), `restricted` (software soportado pero que no tiene una licencia completamente libre), `universe` (software mantenido por la comunidad), `multiverse` (software que no es libre). |
| **Repository key**  | El servidor de claves.                                                                                                                                                                                                                                                           |
| **Sources**         | Establece si añadir los fuentes de código también.                                                                                                                                                                                                                               |
| **Distribution**    | Nombre de la distribución.                                                                                                                                                                                                                                                       |
| **Repository name** | Nombre del repositorio.                                                                                                                                                                                                                                                          |

### Implicaciones de retirar la política

Se deja de vigilar que los repositorios de software indicados en la política estén añadidos o eliminados según en cada caso.


