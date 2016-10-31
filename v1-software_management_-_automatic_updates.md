<a href="./v1-software_management_-_automatic_updates" id="recetas">Recetas</a>
===============================================================================

<a href="" id="software_managementautomatic_updates">software_management::automatic_updates</a>
-----------------------------------------------------------------------------------------------

Recetas relacionadas

<a href="./v1-software_management_-_others" class="wikilink1" title="v1:software_management_-_others">software_management::others</a>

Esta receta le permite **activar las actualizaciones automáticas** a la hora que desee.

### <a href="./v1-software_management_-_automatic_updates" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/update.png" class="media" title="update.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/update.png" class="media" /></a>

### <a href="./v1-software_management_-_automatic_updates" id="parametros">Parámetros</a>

| Parámetro                        | Traducción                                | Explicación                                                                                                   |
|----------------------------------|-------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| **Automatic updates on boot?**   | ¿Actualizaciones automáticas al arrancar? | Establece si se actualizará el sistema al arrancar.                                                           |
| **Automatic updates on login?**  | ¿Actualizaciones automáticas al loguear?  | Establece si se actualizará el sistema al loguear.                                                            |
| **Automatic updates on Monday?** | ¿Actualizaciones automáticas los lunes?   | Establede si se actualizará el sistema los lunes.                                                             |
| **Time (HH:MM)**                 | Hora (HH:MM)                              | Hora de la actualización.                                                                                     |
| **Max random timestamp**         | Retraso aleatorio máximo                  | Un retraso aleatorio máximo en minutos que se añade para evitar que todos los puestos se actualicen a la vez. |

### <a href="./v1-software_management_-_automatic_updates" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de aplicar las actualizaciones automáticas.


