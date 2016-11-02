Manual de GECOS Centro de Control
=================================

Con este **manual de GECOS Centro de Control** (GECOS CC) aprenderá a administrar los puestos de trabajo de su organización remotamente desde una interfaz web centralizada.

¿Qué es GECOS CC?
-----------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/logo-gecos-v2b.png" class="media" title="logo-gecos-v2b.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/logo-gecos-v2b.png" class="medialeft" width="200" /></a> **GECOS** (acrónimo de **G**uadalinex **E**scritorio **CO**rporativo e**S**tándar) es una **infraestructura microinformática corporativa basada en software libre**.

Se compone de un <a href="./v2-gecos-tec-indice" class="wikilink1" title="gecos-tec:indice">sistema operativo y un numeroso catálogo de aplicaciones</a> -con licencia libre- para el puesto de trabajo, más un servidor capaz de controlar estos puestos remotamente desde una interfaz web centralizada llamada **GECOS Centro de Control**.

GECOS Centro de Control es un panel de control simplificado y orientado específicamente a la **gestión de un parque microinformático** típico. Aprovechando la potencia del gestor de despliegues Chef, pero eliminando su complejidad, GECOS Centro de Control hace que los procedimientos habituales de un administrador de microinformática sean intuitivos y eficaces. <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/esquema-gecos.png" class="media" title="gecoscc:esquema-gecos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/esquema-gecos.png" title="Esquema de una infraestructura microinformática usando GECOS" alt="Esquema de una infraestructura microinformática usando GECOS" class="mediacenter" width="450" /></a> GECOS Centro de Control evita desplazamientos, incrementa la productividad, facilita la organización de la red, inventaria automáticamente los recursos y monitoriza el despliegue. Las **funcionalidades** de GECOS incluyen: inventariar hardware, gestionar usuarios y permisos, añadir o eliminar software y modificar configuraciones.

Los **servicios que presta GECOS pueden ampliarse o adaptarse con facilidad** gracias a su estructura modular.

Requisitos
----------

GECOS Centro de Control
Requisitos mínimos
Requisitos recomendados
Procesador
Intel/AMD con 1 núcleo (64 bits)
Intel/AMD con 2 núcleos (64 bits)
Memoria RAM
2 GB
4 GB
Disco duro
20 GB
40 GB
Tarjeta gráfica
SVGA ATI, Nvidia o Intel
SVGA ATI, Nvidia o Intel

Instalación de GECOS CC
-----------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-vacia.png" class="media" title="gecoscc:gecoscc-vacia.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-vacia.png" title="Interfaz de GECOS Centro de Control recién instalado." alt="Interfaz de GECOS Centro de Control recién instalado." class="mediaright" width="300" /></a> El proceso de **instalación de GECOS Centro de Control** se ha probado en CentOS 6.5. Recuerde que la máquina debe tener unos requisitos mínimos. (<a href="./v2-gecoscc-instalar" class="wikilink1" title="gecoscc:instalar">Seguir leyendo...</a>)

Uso de la interfaz
------------------

Desde la **interfaz** web centralizada podrá definir la autoconfiguración que usarán los puestos de trabajo al vincularse al servidor, visualizar y organizar todos los elementos de la red de su organización, gestionar y aplicar políticas sobre ellos así como analizar los informes generados. Tras la instalación y ejecución de GECOS Centro de Control, su interfaz se encuentra en <a href="http://localhost:80/" class="uri" class="urlextern" title="http://localhost:80/">http://localhost:80/</a>.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-encoladas.png" class="media" title="gecoscc:gecoscc-encoladas.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-encoladas.png" title="Interfaz de GECOS Centro de Control" alt="Interfaz de GECOS Centro de Control" class="mediaright" width="300" /></a> La pantalla principal se compone de cuatro zonas bien diferenciadas. En la izquierda se sitúa el **árbol de elementos** de la red y abajo de éste aparece un **registro de eventos**. En la zona central, ocupando casi todo el espacio, se muestra un **resumen global**. En esta parte también se verán las propiedades del elemento sobre el que esté trabajando en cada momento. En la zona superior derecha de la pantalla se encuentra un menú para acceder a las páginas de gestión de administradores, informes, ayuda y al perfil del usuario actual.

### Administradores

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-admin3.png" class="media" title="gecoscc:gecoscc-admin3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-admin3.png" title="Control de administradores" alt="Control de administradores" class="mediaright" width="300" /></a>

En esta pestaña situada en la zona superior derecha podrá gestionar los **administradores** de GECOS Centro de Control. Existen tres tipos con capacidades distintas. (<a href="./v2-gecoscc-administradores" class="wikilink1" title="gecoscc:administradores">Seguir leyendo...</a>)

### Autoconfiguración

Para simplificar el <a href="./v2-gecos-tec-firstboot" class="wikilink1" title="gecos-tec:firstboot">primer arranque y configuración</a> tras la instalación de GECOS en los puestos de trabajo, en GECOS Centro de Control dispone de un editor de **autoconfiguración** que permite almacenar parámetros comunes para descargarlos en los puestos de trabajo a través de la red. (<a href="./v2-gecoscc-autoconfig" class="wikilink1" title="gecoscc:autoconfig">Seguir leyendo...</a>)

### Elementos

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos.png" class="media" title="gecoscc:elementos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos.png" title="Elementos que se pueden añadir" alt="Elementos que se pueden añadir" class="mediaright" width="300" /></a>

Los **elementos** disponibles en GECOS Centro de Control se clasifican en los siguientes tipos:

-   **<a href="./v2-gecoscc-elementos#puestos-de-trabajo" class="wikilink1" title="gecoscc:elementos">Puestos de trabajo</a>**: las máquinas donde se identifican y trabajan los usuarios. Estos elementos son creados automáticamente cuando un puesto de trabajo se vincula con GECOS Centro de Control.

-   **<a href="./v2-gecoscc-elementos#usuarios" class="wikilink1" title="gecoscc:elementos">Usuarios</a>**: las personas que pueden identificarse y trabajar en los puestos de trabajo.

-   **<a href="./v2-gecoscc-elementos#unidades-organizativas" class="wikilink1" title="gecoscc:elementos">Unidades organizativas</a>**: estructura que contiene a los demás elementos.

-   **<a href="./v2-gecoscc-elementos#grupos" class="wikilink1" title="gecoscc:elementos">Grupos</a>**: estructura para organizar elementos que compartan alguna característica.

-   **<a href="./v2-gecoscc-elementos#impresoras" class="wikilink1" title="gecoscc:elementos">Impresoras</a>**: dispositivos de impresión.

-   **<a href="./v2-gecoscc-elementos#almacenamientos-remotos" class="wikilink1" title="gecoscc:elementos">Almacenamientos remotos</a>**: sistemas de almacenamiento en red.

-   **<a href="./v2-gecoscc-elementos#repositorios-de-software" class="wikilink1" title="gecoscc:elementos">Repositorios de software</a>**: catálogos de aplicaciones para su uso por los puestos de trabajo.

Puede organizarlos a su vez en unidades organizativas y grupos conformando un árbol. Podrá aplicar políticas sobre ellos individualmente o sobre conjuntos de ellos. (<a href="./v2-gecoscc-elementos" class="wikilink1" title="gecoscc:elementos">Seguir leyendo...</a>)

### Políticas

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-filebrowser.png" class="media" title="gecoscc:politicas:gecoscc-filebrowser.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-filebrowser.png" title="Ejemplo de política" alt="Ejemplo de política" class="mediaright" width="300" /></a> Las **políticas** son instrucciones y parámetros que se aplican a un puesto de trabajo (u otros elementos o grupos de ellos) para hacer que se comporten de una manera determinada. Están clasificadas en:

-   **<a href="./v2-gecoscc-politicas#control-de-puestos" class="wikilink1" title="gecoscc:politicas">Control de puestos</a>**: fondos de escritorio, operaciones con ficheros, usuarios y grupos, lanzamiento de scripts, sincronización de fecha y hora, etc.

-   **<a href="./v2-gecoscc-politicas#control-de-usuarios" class="wikilink1" title="gecoscc:politicas">Control de usuarios</a>**: modificación de menú, lanzadores, panel, navegador web y más.

-   **<a href="./v2-gecoscc-politicas#control-de-software" class="wikilink1" title="gecoscc:politicas">Control de software</a>**: actualizaciones automáticas, instalación y desinstalación de aplicaciones, configuraciones especiales y fuentes de software.

-   **<a href="./v2-gecoscc-politicas#control-de-redes" class="wikilink1" title="gecoscc:politicas">Control de redes</a>**: configuración de conexiones.

-   **<a href="./v2-gecoscc-politicas#control-de-impresoras" class="wikilink1" title="gecoscc:politicas">Control de impresoras</a>**: configuración de impresión.

-   **<a href="./v2-gecoscc-politicas#visibilidad" class="wikilink1" title="gecoscc:politicas">Visibilidad</a>**: control de la visibilidad de impresoras, repositorios, almacenamientos externos por otros elementos.

-   **<a href="./v2-gecoscc-politicas#otras" class="wikilink1" title="gecoscc:politicas">Otras</a>**: políticas usadas internamente por GECOS.

GECOS es software libre. Usted puede desarrollar nuevas políticas o adaptar las existentes. Durante la gestión de su parque informático con GECOS Centro de Control se encontrará con una serie de <a href="./v2-gecoscc-politicas#conceptos" class="wikilink1" title="gecoscc:politicas">conceptos</a> que conviene conocer. (<a href="./v2-gecoscc-politicas" class="wikilink1" title="gecoscc:politicas">Seguir leyendo...</a>)

### Eventos y cola

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-eventoscola.png" class="media" title="gecoscc:gecoscc-eventoscola.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-eventoscola.png" class="mediaright" width="300" /></a> GECOS Centro de Control mantiene un registro de **eventos y cola** visible en la parte inferior izquierda de la interfaz. Podrá ver las políticas, los elementos a los que afectan y su estado.

Dispone de dos botones, uno para actualizar el progreso y otro para ampliar la zona a pantalla completa. Si pulsa en este último, podrá observar el registro con todos sus campos y una serie de filtros que le ayudarán a conocer de un vistazo el estado de la red. (<a href="./v2-gecoscc-eventos_y_cola" class="wikilink1" title="gecoscc:eventos_y_cola">Seguir leyendo...</a>)

### Informes

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-informe.png" class="media" title="gecoscc:gecoscc-informe.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-informe.png" class="mediaright" width="300" /></a> GECOS Centro de Control genera **informes** con el listado de usuarios o estaciones de trabajo existentes. Solo los **superusuarios** tienen acceso a los distintos informes.

Puede exportar los datos de los informes en formato **CSV** para analizarlos con la aplicación que prefiera. Este formato puede importarse en programas de hoja de cálculo, aunque también puede crear scripts propios si lo prefiere.


