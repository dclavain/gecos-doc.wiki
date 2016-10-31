<a href="./v1-workstation_management_-_local_administrators" id="recetas">Recetas</a>
=====================================================================================

<a href="" id="workstation_managementlocal_administrators">workstation_management::local_administrators</a>
-----------------------------------------------------------------------------------------------------------

**Añade y/o elimina usuarios** del grupo de administradores.

### <a href="./v1-workstation_management_-_local_administrators" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/local_administrators.png" class="media" title="local_administrators.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/local_administrators.png" class="media" /></a>

### <a href="./v1-workstation_management_-_local_administrators" id="parametros">Parámetros</a>

| Parámetro                            | Traducción                            | Explicación                                        |
|--------------------------------------|---------------------------------------|----------------------------------------------------|
| **User to remove from admin groups** | Nombre de usuario a sacar del grupo   | Usuario a eliminar del grupo de administradores.   |
| **User to add to admin groups**      | Nombre de usuario a meter en el grupo | Usuario al que añadir al grupo de adminsitradores. |
| **Group name**                       | Nombre de grupo                       | Nombre del grupo del que borrar al usuario.        |
| **Group name**                       | Nombre de grupo                       | Nombre del grupo al que añadir al usuario.         |

### <a href="./v1-workstation_management_-_local_administrators" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de añadir y/o eliminar el grupo administrador a los usuarios seleccionados.


