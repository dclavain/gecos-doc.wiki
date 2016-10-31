<a href="#interfaz_de_kitchen" id="interfaz_de_kitchen">Interfaz de Kitchen</a>
===============================================================================

<a href="#grupos_groups" id="grupos_groups">Grupos (Groups)</a>
---------------------------------------------------------------

Recuerde que también puede trabajar <a href="./v1-kitchen_-_puestos_de_trabajo" class="wikilink1" title="v1:kitchen_-_puestos_de_trabajo">a nivel de nodo</a>.

Es posible definir **grupos** y facilitar así el trabajo diario con nodos de un mismo tipo. En la pestaña «Groups» encontrará una tabla con todos los grupos existentes y el número de puestos de trabajo que pertenecen a ellos. Los grupos predefinidos son `default_group` y `user_management`.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups.png" class="media" title="kitchen-groups.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups.png" title="Pestaña de «Grupos» en Kitchen." alt="Pestaña de «Grupos» en Kitchen." class="medialeft" width="300" /></a> En `default_group` se añaden por defecto todos los puestos de trabajo cuando se unen al servidor GECOS durante el <a href="./v1-firstboot" class="wikilink1" title="v1:firstboot">FirstBoot</a>, y contiene recetas necesarias para que el funcionamiento de los puestos con el servidor sea el correcto. Por ejemplo, tiene recetas como `ohai-gecos` que sirve para la recolección de información del cliente por parte del servidor: configuracion de red, tarjeta de sonido, etc.

Al grupo `user_management` deberá agregar aquellos nodos que contengan usuarios a los que desee hacer cambios en sus propiedades: fondo de pantalla, recursos compartidos, aplicaciones al inicio, etc. El acceso a estas propiedades se encuentra en la pestaña «Users».

Desde la pantalla principal de Kitchen, abra el apartado «Groups» para trabajar directamente con uno de ellos.

### <a href="#miembros_de_un_grupo" id="miembros_de_un_grupo">Miembros de un grupo</a>

|                                                                                                                                                                                                                                                                                                                                                    |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/groups-members.png" class="media" title="groups-members.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/groups-members.png" title="Lista de miembros de un grupo." alt="Lista de miembros de un grupo." class="mediacenter" /></a> |
| Al acceder a un grupo desde la pestaña «Groups», lo primero que nos encontramos es un listado de los miembros de dicho grupo.                                                                                                                                                                                                                      |

### <a href="#lista_de_ejecucion_run_list" id="lista_de_ejecucion_run_list">Lista de ejecución (Run List)</a>

Puede consultar la «**<a href="./v1-gestion_del_parque_informatico#recetas" class="wikilink1" title="v1:gestion_del_parque_informatico">Lista de recetas</a>**» disponible junto con una explicación detallada de cada una de ellas.

La pestaña «**Run List**» contiene dos columnas, la izquierda muestra las recetas disponibles y la derecha aquellas que serán aplicadas próximamente a todos los nodos del grupo.

|                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                           |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups-despachos.png" class="media" title="kitchen-groups-despachos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups-despachos.png" title="Paso 1: Elija el grupo sobre el que aplicar recetas." alt="Paso 1: Elija el grupo sobre el que aplicar recetas." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups3.png" class="media" title="kitchen-groups3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups3.png" title="Paso 2: Vaya a la pestaña «Run list»." alt="Paso 2: Vaya a la pestaña «Run list»." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups4.png" class="media" title="kitchen-groups4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups4.png" title="Paso 3: Aparece el listado de recetas disponibles." alt="Paso 3: Aparece el listado de recetas disponibles." class="mediacenter" width="300" /></a> |
| Paso 1: Elija el grupo sobre el que aplicar recetas.                                                                                                                                                                                                                                                                                                                                                                                     | Paso 2: Vaya a la pestaña «Run list».                                                                                                                                                                                                                                                                                                                                           | Paso 3: Aparece el listado de recetas disponibles.                                                                                                                                                                                                                                                                                                                                                        |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups5.png" class="media" title="kitchen-groups5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-groups5.png" title="Paso 4: Mueva recetas hacia la derecha, para que sean aplicadas." alt="Paso 4: Mueva recetas hacia la derecha, para que sean aplicadas." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Mueva recetas hacia la derecha,<br />
para que sean aplicadas.</td>
</tr>
</tbody>
</table>

Las recetas son aplicadas periódicamente (no inmediatamente). Deberá esperar unos minutos.

**Los nodos tienen prioridad sobre los grupos**: Una receta puede aplicarse a un grupo y también a uno de sus nodos. Si se han configurado estas recetas con parámetros distintos, se aplicarán los del nodo.

### <a href="#administracion_de_grupos" id="administracion_de_grupos">Administración de grupos</a>

Para crear, modificar o eliminar grupos y agregar o eliminar nodos a los mismos, vea <a href="./v1-kitchen_-_administracion" class="wikilink1" title="v1:kitchen_-_administracion">Kitchen - Administración</a>.


