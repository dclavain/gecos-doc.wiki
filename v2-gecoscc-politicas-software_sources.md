Políticas
=========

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


