Políticas
=========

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


