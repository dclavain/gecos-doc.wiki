<a href="#recetas" id="recetas">Recetas</a>
===========================================

<a href="#workstation_managementlocal_users" id="workstation_managementlocal_users">workstation_management::local_users</a>
---------------------------------------------------------------------------------------------------------------------------

**Crea, modifica y/o elimina usuarios locales**.

### <a href="#asistente" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/local_users.png" class="media" title="local_users.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/local_users.png" class="media" /></a>

### <a href="#parametros" id="parametros">Parámetros</a>

| Parámetro         | Traducción                                                         | Explicación                              |
|-------------------|--------------------------------------------------------------------|------------------------------------------|
| **User name**     | Identificador de usuario                                           | Usuario local que se creará o eliminará. |
| **Password**      | Contraseña                                                         | Clave para hacer login.                  |
| **Create/Delete** | Crear un nuevo usuario (o modificar uno que exista), o eliminarlo. |                                          |

### <a href="#implicaciones_de_retirar_la_receta" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de controlar que el usuario exista. Se conservarán los que se hayan creado hasta ahora.


