Políticas
=========

Alertas de usuario
------------------

La política **Alertas de usuario** establece **mensajes de advertencia** a los usuarios indicados. La alerta aparecerá a los 5 minutos de la sincronización del puesto con el Centro de Control. Si no se retira la política, volverá a aparecer la notificación al cabo de un año exacto.

Si se edita la política (sin necesidad de modificar nada) y se aplican los cambios, o si se quita y se vuelve a poner la política, volverá a presentarse la alerta. Esencialmente se trata de una política de un solo uso, que no vigila ninguna configuración o comportamiento del puesto.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-user-alerts.png" class="media" title="gecoscc:politicas:gecoscc-user-alerts.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-user-alerts.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-local_groups" class="wikilink1" title="gecoscc:politicas:local_groups">local_groups</a> y <a href="./v2-gecoscc-politicas-local_users" class="wikilink1" title="gecoscc:politicas:local_users">local_users</a>

| Parámetro    | Descripción                                    |
|--------------|------------------------------------------------|
| **Cuerpo**   | Descripción a mostrar en el mensaje de alerta. |
| **Titulo**   | Cabecera del mensaje de alerta.                |
| **Urgencia** | Tiempo que durara el mensaje mostrado.         |
| **icono**    | Icono a mostrar en el mensaje visual.          |

### Implicaciones de retirar la política

La alerta no se reproducirá al cabo de un año.

### Ejemplo

Rellene **Cuerpo del mensaje de alerta** e introduzca un **Titulo para el mensaje de alerta**, el **Nivel de urgencia de la alerta** puede ser de tres tipos, low, normal y critical.

Vaya al puesto de trabajo y espere a que se actualice. Haga login con ese usuario. Compruebe que tras esperar 5 minutos desde la ejecución de la política aparecerá en pantalla un **mensaje de alerta** con los datos escritos.


