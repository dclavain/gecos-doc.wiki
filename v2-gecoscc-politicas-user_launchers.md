Políticas
=========

User\_Launchers
---------------

La política **User\_Launchers** permite establecer **lanzadores de aplicaciones** en el escritorio.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                              |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-userlaunchers.png" class="media" title="gecoscc:politicas:gecoscc-userlaunchers.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-userlaunchers.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-desktop_control" class="wikilink1" title="gecoscc:politicas:desktop_control">desktop_control</a> y <a href="./v2-gecoscc-politicas-desktop_menu" class="wikilink1" title="gecoscc:politicas:desktop_menu">desktop_menu</a>

| Parámetro          | Descripción                                                                                                             |
|--------------------|-------------------------------------------------------------------------------------------------------------------------|
| **Acceso directo** | Nombres de los ficheros de tipo `.desktop` (incluyendo dicha extensión) de las aplicaciones a colocar en el escritorio. |

Puede añadir tantos como desee.

### Implicaciones de retirar la política

Se deja de vigilar que los lanzadores indicados en la política estén en el escritorio pero no se eliminan.

### Posibles errores contemplados

Si obtenemos un error en el cual nos indica lo siguiente `2014/12/12 12:12:12: Is a directory - /home/usuario/Escritorio/` es debido a que el usuario no se ha entrado nunca en el equipo, es necesario que éste entre por primera vez en el equipo para que genere el Escritorio


