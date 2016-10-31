<a href="#interfaz_de_kitchen" id="interfaz_de_kitchen">Interfaz de Kitchen</a>
===============================================================================

<a href="#puestos_de_trabajo_workstations" id="puestos_de_trabajo_workstations">Puestos de trabajo (Workstations)</a>
---------------------------------------------------------------------------------------------------------------------

La información relativa a los **puestos de trabajo** se encuentran en la pestaña «Workstations», en la que puede ver un listado con todos los puestos de trabajo y sus usuarios.

Recuerde que también puede trabajar <a href="./v1-kitchen_-_grupos" class="wikilink1" title="v1:kitchen_-_grupos">a nivel de grupo</a>.

**Los nodos o workstations son la unidad básica con la que trabaja Kitchen**. Los puestos de trabajo GECOS instalados se conectarán al servidor que les haya indicado durante el <a href="./v1-firstboot" class="wikilink1" title="v1:firstboot">FirstBoot</a> **y recibirán y ejecutarán las órdenes que se les den** desde aquí.

Al hacer click en un nodo concreto, accederá a su configuración. Un icono en verde indica que el nodo está disponible, mientras que en rojo indica que está desconectado. En la parte superior podrá ver el nombre del nodo, los usuarios que le pertenecen, sus dirección IP y MAC así como el tiempo que lleva conectado.

Podrá ver y modificar su lista de recetas. Basta con arrastrar una receta desde la lista de la izquierda a la que aparece a la derecha. También puede consultar una extensa lista de detalles del nodo.

|                                                                                                                                                                                                                                                                                                                                                                                               |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations1-cut.png" class="media" title="kitchen-workstations1-cut.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations1-cut.png" title="Dos puestos de trabajo unidos a GECOS." alt="Dos puestos de trabajo unidos a GECOS." class="media" /></a> |
| Dos puestos de trabajo GECOS, correspondientes a dos despachos.                                                                                                                                                                                                                                                                                                                               |

### <a href="#propiedades_de_un_nodo" id="propiedades_de_un_nodo">Propiedades de un nodo</a>

|                                                                                                                                                                                                                                                                                                                                                                        |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations-top-2.png" class="media" title="kitchen-workstations-top-2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations-top-2.png" title="Barra de estado del nodo." alt="Barra de estado del nodo." class="media" /></a> |
| Barra de estado del nodo con información básica, como el nombre del nodo, sus usuarios, tiempo de funcionamiento y direcciones IP y MAC.                                                                                                                                                                                                                               |

### <a href="#lista_de_ejecucion_run_list" id="lista_de_ejecucion_run_list">Lista de ejecución (Run List)</a>

Puede consultar la «**<a href="./v1-gestion_del_parque_informatico#recetas" class="wikilink1" title="v1:gestion_del_parque_informatico">Lista de recetas</a>**» disponible junto con una explicación detallada de cada una de ellas.

La pestaña «**Run List**» contiene dos columnas, la izquierda muestra las recetas disponibles y la derecha aquellas que serán aplicadas próximamente al nodo.

Para **aplicar recetas a un nodo, simplemente pinche y arrastrelas** de la columna de la izquierda a la derecha. Si desea desactivar una receta, haga el proceso inverso, muévala de la derecha a la izquierda.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations2.png" class="media" title="kitchen-workstations2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations2.png" class="media" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations3.png" class="media" title="kitchen-workstations3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations3.png" class="media" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Lista de recetas disponibles.</td>
<td>Paso 2: La receta de instalación del perfil de<br />
software de accesibilidad y web serán aplicadas.</td>
</tr>
</tbody>
</table>

Las recetas son aplicadas periódicamente (no inmediatamente). Deberá esperar unos minutos.

Si quiere forzar la ejecución de las recetas, deberá ejecutar el comando `sudo chef-client` en el nodo destino.

**Los nodos tienen prioridad sobre los grupos**: Una receta puede aplicarse a un grupo y también a uno de sus nodos. Si se han configurado estas recetas con parámetros distintos, se aplicarán los del nodo.

### <a href="#detalles_del_nodo_workstation_details" id="detalles_del_nodo_workstation_details">Detalles del nodo (Workstation details)</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations4.png" class="media" title="kitchen-workstations4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations4.png" class="mediaright" width="300" /></a> En la pestaña «**Workstation details**» podrá encontrar **información sobre cada nodo**. Algunos de estos detalles son:

| Atributo              | Valor                                                      |
|-----------------------|------------------------------------------------------------|
| **cache\_size**       | Tamaño de la caché.                                        |
| **mhz**               | Velocidad en Mhz del microprocesador.                      |
| **model\_name**       | Fabricante y modelo del microprocesador.                   |
| **idletime**          | Tiempo que lleva el nodo inactivo.                         |
| **ipaddress**         | Dirección IP del nodo.                                     |
| **macaddress**        | Dirección MAC de la interfaz de red del nodo.              |
| **pclabel**           | Descripción del nodo.                                      |
| **platform**          | Sistema operativo del nodo.                                |
| **platform\_version** | Versión del sistema operativo del nodo.                    |
| **uptime**            | Tiempo transcurrido desde que el nodo se inició.           |
| **users**             | Información sobre los usuarios del nodo.                   |
| **name**              | Nombre del nodo.                                           |
| **run\_list**         | Lista de ejecución con las recetas que se aplican al nodo. |

Como ve, **esta información es autoinventariada por GECOS** y no requiere intervención de usted.

### <a href="#grupos_groups" id="grupos_groups">Grupos (Groups)</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations5.png" class="media" title="kitchen-workstations5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations5.png" title="Grupos del nodo." alt="Grupos del nodo." class="mediaright" width="300" /></a> La pestaña «**Groups**» enumera todos los **grupos a los que el nodo pertenece** junto con el número de miembros de los mismos.

Puede añadir el nodo a tantos grupos como sea necesario.

Si quiere modificar los grupos, vea <a href="./v1-kitchen_-_administracion" class="wikilink1" title="v1:kitchen_-_administracion">cómo hacer operaciones con grupos</a>.

### <a href="#acciones_actions" id="acciones_actions">Acciones (Actions)</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations6.png" class="media" title="kitchen-workstations6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-workstations6.png" title="Formas de acceso remoto a los nodos." alt="Formas de acceso remoto a los nodos." class="mediaright" width="300" /></a> Puede tener **acceso remoto** a los puestos de trabajo a través de VNC o SSH.

Para poder acceder de forma remota a los nodos con los siguientes métodos, el usuario del nodo debe dar permiso desde el apartado «Soporte técnico» del menú de aplicaciones, eligiendo cuál activar, si el «Acceso remoto por VNC» o el «Acceso remoto por SSH». Aparecerá una ventana de confirmación y se mantendrá abierta hasta que usted desee cortar el acceso remoto.

#### <a href="#acceso_remoto_por_vnc" id="acceso_remoto_por_vnc">Acceso remoto por VNC</a>

<a href="http://en.wikipedia.org/wiki/es:VNC" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/es:VNC">VNC</a> permite **tomar el control de manera remota** de un nodo. No viene instalado por defecto en los puestos de trabajo. Deberá instalarlo usando la receta `software_management::profile_remote_access`. Además, requiere tener instalado Java en el navegador del técnico.

|                                                                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                                        |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/vnc1.png" class="media" title="vnc1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/vnc1.png" title="Navegador abriendo el applet de Java." alt="Navegador abriendo el applet de Java." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/vnc2.png" class="media" title="vnc2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/vnc2.png" title="Escritorio remoto listo para ser controlado." alt="Escritorio remoto listo para ser controlado." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/vnc3.png" class="media" title="vnc3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/vnc3.png" title="Nautilus abierto de forma remota." alt="Nautilus abierto de forma remota." class="mediacenter" width="300" /></a> |
| Navegador abriendo el applet de Java.                                                                                                                                                                                                                                                                                                          | Escritorio remoto listo para ser controlado.                                                                                                                                                                                                                                                                                                                 | Nautilus abierto de forma remota.                                                                                                                                                                                                                                                                                                      |

#### <a href="#acceso_remoto_por_ssh" id="acceso_remoto_por_ssh">Acceso remoto por SSH</a>

Para disponer de un **terminal remoto con el que ejecutar comandos** en el nodo, podrá usar <a href="http://code.google.com/p/shellinabox/" class="urlextern" title="http://code.google.com/p/shellinabox/">Shellinabox</a>.

Igualmente puede instalarlo con la receta `software_management::profile_remote_access`.

|                                                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                                                                                    |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/shellinabox1.png" class="media" title="shellinabox1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/shellinabox1.png" title="Una terminal remota recién abierta." alt="Una terminal remota recién abierta." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/shellinabox2.png" class="media" title="shellinabox2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/shellinabox2.png" title="Ejecución del comando ls." alt="Ejecución del comando ls." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/shellinabox3.png" class="media" title="shellinabox3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/shellinabox3.png" title="Ejecución del comando ping 8.8.8.8." alt="Ejecución del comando ping 8.8.8.8." class="mediacenter" width="300" /></a> |
| Una terminal remota recién abierta.                                                                                                                                                                                                                                                                                                                                | Ejecución del comando `ls`.                                                                                                                                                                                                                                                                                                                    | Ejecución del comando `ping 8.8.8.8`.                                                                                                                                                                                                                                                                                                                              |


