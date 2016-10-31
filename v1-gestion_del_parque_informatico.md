<a href="./v1-gestion_del_parque_informatico" id="administrando_los_puestos_de_trabajo_gecos_remotamente">Administrando los puestos de trabajo GECOS remotamente</a>
====================================================================================================================================================================

<a href="" id="kitchengestion_del_parque_informatico">Kitchen: gestión del parque informático</a>
-------------------------------------------------------------------------------------------------

**Kitchen** es un panel de control simplificado y orientado específicamente a la gestión de un parque microinformático típico. Aprovechando la potencia del gestor de despliegues Chef, pero eliminando su complejidad, Kitchen hace que los procedimientos habituales de un administrador de microinformática sean intuitivos y eficaces.

Kitchen evita desplazamientos, incrementa la productividad, facilita la organización de la red, inventaria automáticamente los recursos y monitoriza el despliegue.

Puede encontrar Kitchen en la ruta <a href="http://url_del_servidor_GECOS:3000" class="uri" class="urlextern" title="http://url_del_servidor_GECOS:3000">http://url_del_servidor_GECOS:3000</a>

### <a href="./v1-gestion_del_parque_informatico" id="conceptos_basicos">Conceptos básicos</a>

Durante la gestión con Kitchen de su parque informático se encontrará frecuentemente con una serie de **conceptos que conviene conocer**. A continuación se explican los más importantes:

| Nodo (Workstation)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Usuario (User)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Un **nodo** es un puesto de trabajo. El <a href="./v1-firstboot" class="wikilink1" title="v1:firstboot">FirstBoot</a> o asistente de primer arranque de GECOS instala automáticamente el cliente necesario y lo configura para que el nodo se conecte con el servidor periódicamente y revise la lista de recetas asignadas.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Un **usuario** es una persona que utiliza un nodo de manera habitual, en exclusiva o compartido. Se identifican localmente en cada nodo, o contra un sistema central de tipo LDAP o Directorio Activo.                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Idempotencia (Idempotence)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | «Desvigilancia»                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| El término **idempotencia** hace referencia a que toda receta se aplica y luego se supervisa que se cumple mientras esté asignada al nodo o grupo. Si la receta implica, por ejemplo, una instalación de paquetes o la creación de un fichero, cada vez que la runlist se ejecute, Chef comprobará que el estado de esos paquetes o ficheros es el correcto. Si no es así, volverá a instalar los paquetes o a crear los ficheros para hacer cumplir la receta.                                                                                                                                                                                                                                                                                                                                  | La «**desvigilancia**» se produce cuando se retira una receta. La acción que dicha receta hubiera hecho sobre el nodo o grupo **no es revertida**, la receta deja de aplicarse simplemente. Si se quisiera revertir lo que hizo la receta, habría que preparar una que hiciera justo lo contrario. Por ejemplo, si ha aplicado una receta para instalar un paquete de software y quiere desinstalarlo, no basta con retirar la receta de instalación, tiene que «cocinar» una que desinstale dicho paquete.                                                                                                                                      |
| Lista de ejecución (Runlist)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Recetario (Cookbook)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| La **lista de ejecución** contiene las recetas que un nodo tiene asignadas, y que ejecutará con una periodicidad o en unas situaciones concretas: al iniciar el equipo, antes de apagarlo, cada cierto número de horas…                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Un **recetario** es un conjunto de recetas de temática común, que pueden actualizarse conjuntamente cuando existan nuevas versiones.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Receta (Recipe)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Grupos (Groups)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Una **receta** es un conjunto de instrucciones y parámetros que se aplican a un nodo (o a un grupo) para obligarlo a comportarse de una manera determinada. Kitchen viene precargado con recetarios típicos de uso frecuente, que pueden ampliarse cuando sea necesario, y que permiten, por ejemplo, cambiar el fondo de escritorio o bloquear el uso de unidades externas, entre <a href="./v1-gestion_del_parque_informatico#recetas" class="wikilink1" title="v1:gestion_del_parque_informatico ↵">otras muchas cosas</a>. Algunas recetas necesitarán parámetros, que se editan fácilmente desde la interfaz web de Kitchen. El <a href="./v1-gestion_del_parque_informatico#recetas" class="wikilink1" title="v1:gestion_del_parque_informatico ↵">orden de las recetas</a> es importante. | Un **grupo** se compone de varios nodos que tengan un mismo perfil para facilitar su gestión. Como los grupos pueden definirse en base a criterios que se solapen, es normal que un nodo pertenecezca a más de un grupo. Por ejemplo, pueden definirse grupos por ubicación, para los distintos edificios de una corporación, y otros grupos que dependan del tipo de ordenador (sobremesa/portátil/tablet). Los grupos predefinidos son: `default_group` y `user_managed`. Los <a href="./v1-gestion_del_parque_informatico#recetas" class="wikilink1" title="v1:gestion_del_parque_informatico ↵">nodos tienen prioridad</a> sobre los grupos. |

Algunas otros conceptos que conviene conocer:

-   Los usuarios de Kitchen son entes propios, nunca se interacciona realmente con la base de identificación de usuarios (LDAP, usuarios locales, Active Directory).

-   La configuración que se aplica a un usuario es distinta a la configuración de nodo, que actuaría sobre todos los usuarios de ese nodo.

Puede encontrar más definiciones útiles en el <a href="http://wiki.opscode.com/display/chef/Glossary" class="urlextern" title="http://wiki.opscode.com/display/chef/Glossary">Glosario de Chef</a>.

### <a href="./v1-gestion_del_parque_informatico" id="interfaz_de_kitchen">Interfaz de Kitchen</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-login.png" class="media" title="kitchen-login.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-login.png" title="Pantalla de autenticación de Kitchen." alt="Pantalla de autenticación de Kitchen." class="mediaright" width="300" /></a>

La interfaz de Kitchen se divide en cuatro apartados: **Groups**, **Workstations**, **Users** y **Admin** a través de las cuales puede controlar su parque informático.

#### <a href="" id="grupos_groups">Grupos (Groups)</a>

Es posible definir **grupos** y facilitar así el trabajo diario con nodos de un mismo tipo. En la pestaña «Groups» encontrará una tabla con todos los grupos existentes y el número de puestos de trabajo que pertenecen a ellos. Los grupos predefinidos son `default_group` y `user_management`. (<a href="./v1-kitchen_-_grupos" class="wikilink1" title="v1:kitchen_-_grupos">Seguir leyendo...</a>)

#### <a href="" id="puestos_de_trabajo_workstations">Puestos de trabajo (Workstations)</a>

La información relativa a los **puestos de trabajo** se encuentran en la pestaña «Workstations», en la que puede ver un listado con todos los puestos y sus usuarios. (<a href="./v1-kitchen_-_puestos_de_trabajo" class="wikilink1" title="v1:kitchen_-_puestos_de_trabajo">Seguir leyendo...</a>)

#### <a href="" id="usuarios_users">Usuarios (Users)</a>

La información relativa a **usuarios** se encuentra en el apartado «Users», donde puede ver un listado con todos los usuarios y a qué nodos pertenecen. Para modificar las preferencias de un usuario, simplemente pulse sobre él y le llevará a una pantalla de configuración. (<a href="./v1-kitchen_-_usuarios" class="wikilink1" title="v1:kitchen_-_usuarios">Seguir leyendo...</a>)

#### <a href="" id="administracion_admin">Administración (Admin)</a>

Desde el panel de **administración** situado en la pestaña «Admin» puede crear, modificar y eliminar grupos e impresoras. (<a href="./v1-kitchen_-_administracion" class="wikilink1" title="v1:kitchen_-_administracion">Seguir leyendo...</a>)

### <a href="./v1-gestion_del_parque_informatico" id="recetas">Recetas</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-recetas.png" class="media" title="kitchen-recetas.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/kitchen-recetas.png" title="Lista de recetas de Kitchen." alt="Lista de recetas de Kitchen." class="mediaright" width="300" /></a>

Aplicar una **receta** a un único puesto de trabajo o a un grupo es muy sencillo. La interfaz se divide en dos columnas, a la izquierda se muestran los recetarios disponibles y a la derecha las recetas escogidas para el nodo o grupo actual. Puede arrastrar y soltar recetas hacia una columna u otra.

Cada pocos minutos, los puestos de trabajo preguntan al servidor qué recetas deben ser aplicadas y las ejecutan.

Tenga en cuenta las siguientes particularidades:

-   **El orden es importante**: Las recetas se ejecutarán en el mismo orden que presenten en la lista.

-   Las recetas repetidas **sólo se ejecutarán una vez**.

-   **Los nodos tienen prioridad sobre los grupos**: Una receta puede aplicarse a un grupo y también a uno de sus nodos. Si se han configurado estas recetas con parámetros distintos, se aplicarán los del nodo.

**Aplicar una receta a un nodo, hace que el nodo se comporte de una manera determinada. Dejar de aplicar esa receta, no devuelve al nodo a su estado anterior.** Por ejemplo, si aplica a un nodo una receta que instala el software de ofimática, a éste se le instalarán las aplicaciones de oficina y se controlará que siguen instaladas cada vez que el nodo ejecute su «Lista de ejecución» o Runlist. Si elimina esta receta de este nodo, el software seguirá instalado, aunque dejará de supervisarse su estado. Si se desea desinstalar el software de ofimática, tendría que usar una receta para ello.

Si está haciendo pruebas y desea aplicar inmediatamente las recetas a un nodo, puede hacerlo desde la consola de ese nodo con el comando: `sudo chef-client`

#### <a href="" id="printers_management">Printers management</a>

-   <a href="./v1-printers_management_-_automatic_printers" class="wikilink1" title="v1:printers_management_-_automatic_printers">printers_management::automatic_printers</a>: configuración automática de impresoras

-   <a href="./v1-printers_management_-_manual_printers" class="wikilink1" title="v1:printers_management_-_manual_printers">printers_management::manual_printers</a>: configuración manual de impresoras

#### <a href="" id="software_management">Software management</a>

-   <a href="./v1-software_management_-_automatic_updates" class="wikilink1" title="v1:software_management_-_automatic_updates">software_management::automatic_updates</a>: actualizaciones automáticas

-   <a href="./v1-software_management_-_others" class="wikilink1" title="v1:software_management_-_others">software_management::others</a>: instalación de software

Hay recetas que no se pueden aplicar a todos los puestos de trabajo de un mismo grupo, por ejemplo la <a href="./v1-workstation_management_-_network_management" class="wikilink1" title="v1:workstation_management_-_network_management">configuración de la tarjeta de red</a> (no pueden tener todos la misma dirección IP).

-   <a href="./v1-software_management_-_profile_accessibility" class="wikilink1" title="v1:software_management_-_profile_accessibility">software_management::profile_accessibility</a>: perfil de software de accesibilidad

-   <a href="./v1-software_management_-_profile_collaboration" class="wikilink1" title="v1:software_management_-_profile_collaboration">software_management::profile_collaboration</a>: perfil de software colaborativo

-   <a href="./v1-software_management_-_profile_mail" class="wikilink1" title="v1:software_management_-_profile_mail">software_management::profile_mail</a>: perfil de software e-mail

-   <a href="./v1-software_management_-_profile_office" class="wikilink1" title="v1:software_management_-_profile_office">software_management::profile_office</a>: perfil de software de ofimática

-   <a href="./v1-software_management_-_profile_pdftools" class="wikilink1" title="v1:software_management_-_profile_pdftools">software_management::profile_pdftools</a>: perfil de software para PDF

-   <a href="./v1-software_management_-_profile_photo_edition" class="wikilink1" title="v1:software_management_-_profile_photo_edition">software_management::profile_photo_edition</a>: perfil de software de retoque fotográfico

-   <a href="./v1-software_management_-_profile_remote_access" class="wikilink1" title="v1:software_management_-_profile_remote_access">software_management::profile_remote_access</a>: perfil de software de acceso remoto

-   <a href="./v1-software_management_-_profile_scanner" class="wikilink1" title="v1:software_management_-_profile_scanner">software_management::profile_scanner</a>: perfil de software de escaneo

-   <a href="./v1-software_management_-_profile_tablet" class="wikilink1" title="v1:software_management_-_profile_tablet">software_management::profile_tablet</a>: perfil de software para tablet

-   <a href="./v1-software_management_-_profile_web" class="wikilink1" title="v1:software_management_-_profile_web">software_management::profile_web</a>: perfil de software web

-   <a href="./v1-software_management_-_profile_web_firma" class="wikilink1" title="v1:software_management_-_profile_web_firma">software_management::profile_web_firma</a>: perfil de software web para firma

#### <a href="" id="workstation_management">Workstation management</a>

-   <a href="./v1-workstation_management_-_extra_groups" class="wikilink1" title="v1:workstation_management_-_extra_groups">workstation_management::extra_groups</a>: añadir o eliminar grupos a un usuario

-   <a href="./v1-workstation_management_-_file_copy" class="wikilink1" title="v1:workstation_management_-_file_copy">workstation_management::file_copy</a>: copia de ficheros

-   <a href="./v1-workstation_management_-_file_delete" class="wikilink1" title="v1:workstation_management_-_file_delete">workstation_management::file_delete</a>: borrado de ficheros

-   <a href="./v1-workstation_management_-_local_users" class="wikilink1" title="v1:workstation_management_-_local_users">workstation_management::local_users</a>: crear, modificar o borrar usuarios locales

-   <a href="./v1-workstation_management_-_local_administrators" class="wikilink1" title="v1:workstation_management_-_local_administrators">workstation_management::local_administrators</a>: añadir o eliminar grupo de administrador a uno o más usuarios

-   <a href="./v1-workstation_management_-_network_management" class="wikilink1" title="v1:workstation_management_-_network_management">workstation_management::network_management</a>: configuración de red

-   <a href="./v1-workstation_management_-_ntp_sync" class="wikilink1" title="v1:workstation_management_-_ntp_sync">workstation_management::ntp_sync</a>: sincronización de hora

GECOS es software libre. Usted puede desarrollar nuevas recetas o adaptar las existentes.


