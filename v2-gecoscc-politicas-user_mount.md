Políticas
=========

Montaje de unidades externas
----------------------------

La política **Montaje de unidades externas** permite establecer si un usuario puede o no acceder a **unidades de almacenamiento externas** (pendrives, discos USB, otras particiones del disco, etc). Esta política no afecta al montaje de unidades de almacenamiento en red.

En un puesto GECOS vinculado a un Centro de Control, el usuario no puede montar unidades externas hasta no concederle este permiso.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-usermount.png" class="media" title="gecoscc:politicas:gecoscc-usermount.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-usermount.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-folder_sharing" class="wikilink1" title="gecoscc:politicas:folder_sharing">folder_sharing</a>

| Parámetro          | Descripción                                                                              |
|--------------------|------------------------------------------------------------------------------------------|
| **¿Puede montar?** | Casilla que establece si el usuario puede acceder a unidades de almacenamiento externas. |

### Implicaciones de retirar la política

Se deja de vigilar si el usuario puede acceder o no a unidades de almacenamiento externas. El usuario queda con la autorización que tenía en el momento de retirar la política.


