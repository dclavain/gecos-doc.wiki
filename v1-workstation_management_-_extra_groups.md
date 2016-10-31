<a href="#recetas" id="recetas">Recetas</a>
===========================================

<a href="#workstation_managementextra_groups" id="workstation_managementextra_groups">workstation_management::extra_groups</a>
------------------------------------------------------------------------------------------------------------------------------

**Añade y/o elimina grupos** a los usuarios seleccionados.

### <a href="#asistente" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/groupmanagement.png" class="media" title="groupmanagement.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/groupmanagement.png" class="media" /></a>

### <a href="#parametros" id="parametros">Parámetros</a>

| Parámetro                             | Traducción                    | Explicación                                                        |
|---------------------------------------|-------------------------------|--------------------------------------------------------------------|
| **Users to add to extra groups**      | Usuarios a añadir al grupo    | Aquellos usuarios que se desee añadir al grupo extra.              |
| **Group name**                        | Nombre del grupo              | El nombre del grupo al que añadir o del que eliminar los usuarios. |
| **Users to remove from extra groups** | Usuarios a eliminar del grupo | Aquellos usuarios que se desee eliminar del grupo extra.           |

### <a href="#implicaciones_de_retirar_la_receta" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS dejar de comprobar que el usuario está añadido o eliminado del grupo seleccionado.


