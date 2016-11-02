Políticas
=========

Administradores locales
-----------------------

La política **Administradores locales** concede o revoca **privilegios de administrador** a los usuarios indicados.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/local_admin_users.png" class="media" title="gecoscc:politicas:local_admin_users.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/local_admin_users.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-local_groups" class="wikilink1" title="gecoscc:politicas:local_groups">local_groups</a> y <a href="./v2-gecoscc-politicas-local_users" class="wikilink1" title="gecoscc:politicas:local_users">local_users</a>

| Parámetro               | Descripción                                                       |
|-------------------------|-------------------------------------------------------------------|
| **Usuarios**            | Lista de usuarios a los que asignarles permisos de administrador. |
| **Usuarios a eliminar** | Lista de usuarios a los que retirar permisos de administrador.    |

### Implicaciones de retirar la política

Se deja de vigilar que los usuarios indicados tengan privilegios de administrador. Para eliminar los permisos de administración debe hacerse explícitamente usando la segunda lista, “Usuarios a eliminar”.

### Ejemplo

Pulse **+** e introduzca el identificador de un usuario que pueda hacer login en el puesto: **usuariotest**. Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Haga login con ese usuario. Compruebe que puede realizar alguna acción que requiera permisos de administrador, como instalar paquetes de software con **Synaptic**.


