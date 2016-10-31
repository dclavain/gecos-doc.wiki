<a href="#que_es_gecos" id="que_es_gecos">¿Qué es GECOS?</a>
============================================================

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/logo-gecos-100px.png" class="media" title="logo-gecos-100px.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/logo-gecos-100px.png" title="Logotipo de GECOS" alt="Logotipo de GECOS" class="mediaright" /></a> **GECOS** (acrónimo de **G**uadalinex **E**scritorio **CO**rporativo e**S**tándar) es una **infraestructura microinformática corporativa basada en software libre**. Se compone de un sistema operativo y un numeroso catálogo de aplicaciones -con licencia libre- para el **<a href="#instalando_el_puesto_de_trabajo_gecos" class="wikilink1" title="v1:inicio ↵">puesto de trabajo</a>**, más un **<a href="#instalando_el_servidor_gecos" class="wikilink1" title="v1:inicio ↵">servidor</a>** capaz de controlar estos puestos remotamente desde una interfaz web centralizada. Las **funcionalidades de GECOS** incluyen:

-   Inventariar hardware

-   Gestionar usuarios y permisos

-   Añadir o eliminar software

-   Modificar configuraciones

Los **servicios que presta GECOS pueden ampliarse o adaptarse con facilidad** gracias a su estructura modular.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/esquema-gecos1.png" class="media" title="esquema-gecos1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/esquema-gecos1.png" title="Esquema de despliegue de GECOS" alt="Esquema de despliegue de GECOS" class="mediacenter" width="500" /></a></td>
</tr>
<tr class="even">
<td>Esquema de <strong>despliegue de GECOS</strong>, con un servidor principal, cuatro puestos<br />
de trabajo y un servidor de almacenamiento y directorio (opcionales).</td>
</tr>
</tbody>
</table>

La **administración de GECOS** se lleva a cabo a través de una **interfaz intuitiva** dividida en los siguientes apartados:

-   **<a href="#autoconfigautoconfiguracion_inicial_para_puestos" class="wikilink1" title="v1:inicio ↵">Autoconfig</a>**: autoconfiguración inicial para puestos de trabajo.

-   **<a href="#kitchengestion_del_parque_informatico" class="wikilink1" title="v1:inicio ↵">Kitchen</a>**: gestión del parque informático.

-   **<a href="#chefgestion_del_parque_informatico_interfaz_avanzada" class="wikilink1" title="v1:inicio ↵">Chef</a>**: gestión del parque informático (interfaz avanzada).

-   **<a href="#lamadministracion_de_usuarios_y_grupos" class="wikilink1" title="v1:inicio ↵">LAM</a>**: administración de usuarios y grupos.

-   **<a href="#extploreradministracion_de_archivos_estaticos" class="wikilink1" title="v1:inicio ↵">eXtplorer</a>**: administración de archivos estáticos.

-   **<a href="#dokuwikidocumentacion_de_gecos" class="wikilink1" title="v1:inicio ↵">DokuWiki</a>**: un wiki con documentación sobre cómo usar y sacarle provecho a GECOS.

Puede acceder a la <a href="http://forja.guadalinex.org/projects/gecos/" class="urlextern" title="http://forja.guadalinex.org/projects/gecos/">página oficial de GECOS</a> para conocer la última hora sobre el proyecto y descargar el software.

<a href="#requisitos" id="requisitos">Requisitos</a>
====================================================

Para instalar un **<a href="#instalando_el_servidor_gecos" class="wikilink1" title="v1:inicio ↵">servidor GECOS</a>** existen dos opciones: se puede montar como **máquina física** (e instalar y configurar cada una de las aplicaciones y servicios necesarios) o utilizar la **<a href="http://en.wikipedia.org/wiki/es:M%C3%A1quina%20virtual" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/es:Máquina virtual">máquina virtual</a>** disponible para descarga ya preconfigurada. Esta última es la opción más sencilla y rápida de empezar a trabajar con GECOS. Deberá disponer de <a href="https://www.virtualbox.org/wiki/Downloads" class="urlextern" title="https://www.virtualbox.org/wiki/Downloads">VirtualBox</a> para poder importarla y ejecutarla. Se recomienda que el servidor disponga al menos de 16 GB de disco duro libres (aunque no se ocupa todo el espacio desde un comienzo, sino progresivamente) y de 512 MB de memoria RAM para ejecutarse correctamente (1 GB para alcanzar un rendimiento aceptable del sistema).

Los **requisitos mínimos para los <a href="#instalando_el_puesto_de_trabajo_gecos" class="wikilink1" title="v1:inicio ↵">puestos de trabajo GECOS</a>** dependerán del software que se quiera instalar posteriormente (ofimática, colaboración, retoque fotográfico, etc), aunque se recomienda que dispongan al menos de un procesador tipo Intel o compatible a 800 MHz, 512 MB de memoria RAM, 8 GB de disco duro y una tarjeta de vídeo con aceleración 3D compatible con <a href="http://en.wikipedia.org/wiki/es:OpenGL" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/es:OpenGL">OpenGL</a>.

<a href="#como_conseguir_gecos" id="como_conseguir_gecos">¿Cómo conseguir GECOS?</a>
====================================================================================

Puede **conseguir GECOS gratuitamente** desde la siguiente dirección <a href="http://forja.guadalinex.org/webs/gecos/files/" class="uri" class="urlextern" title="http://forja.guadalinex.org/webs/gecos/files/">http://forja.guadalinex.org/webs/gecos/files/</a>. A continuación se describe cada uno de los archivos disponibles para su descarga:

**<a href="http://forja.guadalinex.org/webs/gecos/files/gecos-server-latest.ova" class="urlextern" title="http://forja.guadalinex.org/webs/gecos/files/gecos-server-latest.ova">Servidor GECOS</a>** (1.0 GB)

**<a href="http://forja.guadalinex.org/webs/gecos/files/gecos-workstation-latest.iso" class="urlextern" title="http://forja.guadalinex.org/webs/gecos/files/gecos-workstation-latest.iso">Puesto de trabajo GECOS</a>** (525 MB)

-   **Fichero .ova**: una máquina virtual de VirtualBox configurada para su uso como **servidor GECOS**.

-   **Fichero .iso**: el sistema operativo para sus **puestos de trabajo GECOS**. Se puede grabar en un CD o memoria USB e instalarlo en tantos puestos como desee.

-   **README**: contiene **información básica** sobre el proceso de instalación, claves por defecto y otros datos útiles.

-   Unos **vídeos** de introducción.

También está disponible un fichero **MD5SUM** que contiene los *hashes* <a href="http://en.wikipedia.org/wiki/es:MD5" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/es:MD5">MD5</a> para que pueda comprobar que se ha descargado correctamente tanto la máquina virtual como el sistema operativo para puestos de trabajo. Si se encuentra en GNU/Linux, puede comparar los *hashes* ejecutando el siguiente comando en el directorio donde se encuentren los ficheros: `md5sum -c MD5SUM`. La salida de esta comparación debería indicar que «La suma coincide» para cada uno de los ficheros.

<a href="#instalando_el_servidor_gecos" id="instalando_el_servidor_gecos">Instalando el servidor GECOS</a>
==========================================================================================================

Se recomienda **cambiar las contraseñas** que vienen por defecto por unas más seguras.

El **servidor GECOS** deberá instalarlo a partir de la máquina virtual suministrada gratuitamente para descarga o usted mismo sobre un sistema GNU/Linux instalando y configurando cada una de las aplicaciones y servicios necesarios. Recuerde que las claves de los servicios instalados en la máquina virtual son las siguientes: `root/gecos` (ssh), `admin/g3c0s!` (Chef), `admin/gecos` o `soporte/gecos` (Kitchen), `admin/gecos` (LAM), `admin/gecos` (eXtplorer), `admin/gecos` (DokuWiki), `root/gecos` (MySQL). Se recomienda cambiar estas contraseñas por unas más seguras dado que son compartidas con el resto de servidores GECOS.

<a href="#opcion_1instalacion_como_maquina_virtual" id="opcion_1instalacion_como_maquina_virtual">Opción 1: Instalación como máquina virtual</a>
------------------------------------------------------------------------------------------------------------------------------------------------

La **opción más sencilla y rápida** para instalar el servidor GECOS **es usar la máquina virtual** proporcionada para VirtualBox (para ello es necesario instalar <a href="https://www.virtualbox.org/wiki/Downloads" class="urlextern" title="https://www.virtualbox.org/wiki/Downloads">VirtualBox</a> previamente).

Una vez haya descargado la máquina virtual para el servidor GECOS (véase sección «<a href="#como_conseguir_gecos" class="wikilink1" title="v1:inicio ↵">Cómo conseguir GECOS</a>»), deberá importarla a VirtualBox. Para ello, vaya al menú «Archivo», elija «Importar servicio virtualizado» y aparecerá un asistente que le guiará durante el proceso. Simplemente pulse el botón «Seleccionar», busque el fichero .ova descargado y acepte. En la siguiente ventana aparecerá la configuración para esta máquina virtual, deje desmarcado «Reinicializar la dirección MAC de todas las tarjetas de red» y finalmente pulse en «Importar». (<a href="./v1-instalacion_como_maquina_virtual" class="wikilink1" title="v1:instalacion_como_maquina_virtual">Seguir leyendo...</a>)

<a href="#opcion_2instalacion_como_maquina_fisica" id="opcion_2instalacion_como_maquina_fisica">Opción 2: Instalación como máquina física</a>
---------------------------------------------------------------------------------------------------------------------------------------------

Si en vez de usar la máquina virtual prefiere hacer la **instalación del servidor como máquina física** desde cero, puede seguir los siguientes pasos detallados.

El siguiente ejemplo instala un servidor GECOS en una distribución Red Hat Enterprise Linux. Proviene del fichero <a href="http://forja.guadalinex.org/svn/gecos/server/RHEL-install-guide" class="urlextern" title="http://forja.guadalinex.org/svn/gecos/server/RHEL-install-guide">RHEL-install-guide</a>, al que se le han traducido los comentarios e introducido otros para mejorar su legibilidad. (<a href="./v1-instalacion_como_maquina_fisica" class="wikilink1" title="v1:instalacion_como_maquina_fisica">Seguir leyendo...</a>)

<a href="#instalando_el_puesto_de_trabajo_gecos" id="instalando_el_puesto_de_trabajo_gecos">Instalando el puesto de trabajo GECOS</a>
=====================================================================================================================================

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto-install1.png" class="media" title="gecos-puesto-install1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto-install1.png" title="Instalando el puesto de trabajo GECOS." alt="Instalando el puesto de trabajo GECOS." class="mediaright" width="300" /></a> El **puesto de trabajo GECOS** cuenta con un **sistema operativo -tipo GNU/Linux- de escritorio**. Se puede **<a href="http://forja.guadalinex.org/webs/gecos/files/gecos-workstation-latest.iso" class="urlextern" title="http://forja.guadalinex.org/webs/gecos/files/gecos-workstation-latest.iso">descargar gratuitamente</a>** en formato ISO. El sistema operativo para el puesto de trabajo GECOS puede ser preinstalado por el proveedor de hardware o instalarse desde un CD, DVD o memoria USB. Una vez instalado el sistema operativo, el puesto de trabajo se configura -mediante un asistente- la primera vez que se arranca, dando la opción de conectarse al servidor GECOS para su gestión remota.

<a href="#opcion_1creacion_de_cd" id="opcion_1creacion_de_cd">Opción 1: Creación de CD</a>
------------------------------------------------------------------------------------------

Crear un **CD de instalación** para puestos de trabajo GECOS es muy fácil. Sólo tiene que grabar la imagen ISO facilitada, usando algún programa de grabación de CDs. Si utiliza GNU/Linux puede usar Brasero, GnomeBaker o K3B. (<a href="./v1-creacion_de_cd" class="wikilink1" title="v1:creacion_de_cd">Seguir leyendo...</a>)

<a href="#opcion_2creacion_de_memoria_usb" id="opcion_2creacion_de_memoria_usb">Opción 2: Creación de memoria USB</a>
---------------------------------------------------------------------------------------------------------------------

También es posible crear una **memoria USB** para instalar GECOS en los puestos de trabajo, para ello necesitará el programa «ImageWriter» o si es un usuario avanzado puede usar el comando «dd». (<a href="./v1-creacion_de_memoria_usb" class="wikilink1" title="v1:creacion_de_memoria_usb">Seguir leyendo...</a>)

<a href="#instalacion_del_puesto_de_trabajo_gecos" id="instalacion_del_puesto_de_trabajo_gecos">Instalación del puesto de trabajo GECOS</a>
-------------------------------------------------------------------------------------------------------------------------------------------

La instalación de GECOS en los puestos de trabajo puede estar a cargo de la empresa que le proporciona el hardware o hacerlo usted mismo.

En este punto se considera que ya <a href="./v1-creacion_de_cd" class="wikilink1" title="v1:creacion_de_cd">dispone del CD</a> o de la <a href="./v1-creacion_de_memoria_usb" class="wikilink1" title="v1:creacion_de_memoria_usb">memoria USB</a> de **instalación para puestos de trabajo GECOS**, de modo que introdúzcalo en el puesto a instalar. Deberá configurar el PC para que lea del dispositivo durante el arranque. (<a href="./v1-instalacion_del_puesto_de_trabajo_gecos" class="wikilink1" title="v1:instalacion_del_puesto_de_trabajo_gecos">Seguir leyendo...</a>)

<a href="#firstbootasistente_de_primer_arranque" id="firstbootasistente_de_primer_arranque">FirstBoot: asistente de primer arranque</a>
---------------------------------------------------------------------------------------------------------------------------------------

Cuando un puesto de trabajo GECOS recién instalado arranca por primera vez, automáticamente se muestra el **asistente de primer arranque o FirstBoot**. Este asistente ayuda al técnico a incluir el equipo nuevo en la red corporativa, vinculándolo a un servidor de credenciales (LDAP o Directorio Activo) y/o a un servidor GECOS. (<a href="./v1-firstboot" class="wikilink1" title="v1:firstboot">Seguir leyendo...</a>)

<a href="#usando_el_puesto_gecos_de_trabajo_localmente" id="usando_el_puesto_gecos_de_trabajo_localmente">Usando el puesto GECOS de trabajo localmente</a>
==========================================================================================================================================================

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto1.png" class="media" title="gecos-puesto1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto1.png" title="Puesto GECOS de trabajo recién instalado." alt="Puesto GECOS de trabajo recién instalado." class="mediaright" width="300" /></a> Si ha usado anteriormente un sistema GNU/Linux como Ubuntu o Guadalinex, la **gestión básica de un puesto de trabajo GECOS** es identica a estos. En caso contrario, a continuación puede aprender los aspectos básicos para gestionar el puesto localmente:

-   **<a href="./v1-usando_el_puesto_de_trabajo_gecos_localmente#identificacion_login" class="wikilink1" title="v1:usando_el_puesto_de_trabajo_gecos_localmente">Identificación</a>**

-   **<a href="./v1-usando_el_puesto_de_trabajo_gecos_localmente#manejo_del_escritorio_basico" class="wikilink1" title="v1:usando_el_puesto_de_trabajo_gecos_localmente">Manejo del escritorio básico</a>**

-   **<a href="./v1-usando_el_puesto_de_trabajo_gecos_localmente#atajos_de_teclado" class="wikilink1" title="v1:usando_el_puesto_de_trabajo_gecos_localmente">Atajos de teclado</a>**

-   **<a href="./v1-usando_el_puesto_de_trabajo_gecos_localmente#personalizacion" class="wikilink1" title="v1:usando_el_puesto_de_trabajo_gecos_localmente">Personalización</a>**

-   **<a href="./v1-usando_el_puesto_de_trabajo_gecos_localmente#programas_basicos_incluidos" class="wikilink1" title="v1:usando_el_puesto_de_trabajo_gecos_localmente">Programas básicos incluidos</a>**

-   **<a href="./v1-usando_el_puesto_de_trabajo_gecos_localmente#administracion_del_puesto_autonomo" class="wikilink1" title="v1:usando_el_puesto_de_trabajo_gecos_localmente">Administración del puesto autónomo</a>**

-   **<a href="./v1-usando_el_puesto_de_trabajo_gecos_localmente#apagado" class="wikilink1" title="v1:usando_el_puesto_de_trabajo_gecos_localmente">Apagado</a>**

Y mucho más. (<a href="./v1-usando_el_puesto_de_trabajo_gecos_localmente" class="wikilink1" title="v1:usando_el_puesto_de_trabajo_gecos_localmente">Seguir leyendo...</a>)

<a href="#administrando_los_puestos_de_trabajo_gecos_remotamente" id="administrando_los_puestos_de_trabajo_gecos_remotamente">Administrando los puestos de trabajo GECOS remotamente</a>
========================================================================================================================================================================================

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-menu.png" class="media" title="gecos-menu.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-menu.png" title="Menú principal del servidor GECOS" alt="Menú principal del servidor GECOS" class="mediaright" width="300" /></a> Desde el **menú principal de GECOS**, que se encuentra en <a href="https://url_del_servidor_GECOS/menu" class="uri" class="urlextern" title="https://url_del_servidor_GECOS/menu">https://url_del_servidor_GECOS/menu</a>, puede acceder a las siguientes **opciones de administración** para controlar su parque informático.

<a href="#autoconfigautoconfiguracion_inicial_para_puestos" id="autoconfigautoconfiguracion_inicial_para_puestos">Autoconfig: autoconfiguración inicial para puestos</a>
------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Para simplificar la instalación de puestos de trabajo GECOS y su configuración inicial, el servidor GECOS dispone de un **editor de parámetros comunes** que permite almacenar estos datos repetitivos para descargarlos en los puestos de trabajo a través de la red. Este editor de parametros se encuentra por defecto en: <a href="http://url_del_servidor_GECOS/autoconfig-editor" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/autoconfig-editor">http://url_del_servidor_GECOS/autoconfig-editor</a>

Basta con rellenar esta pantalla una sola vez y guardar los datos en el servidor GECOS. Cuando configure por primera vez un puesto de trabajo, sólo tiene que proporcionar la URL del fichero que ha guardado (por defecto es <a href="http://url_del_servidor_GECOS/autoconfig" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/autoconfig">http://url_del_servidor_GECOS/autoconfig</a> / <a href="http://url_del_servidor_GECOS/autoconfig-editor/autoconfig-gecos.json" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/autoconfig-editor/autoconfig-gecos.json">http://url_del_servidor_GECOS/autoconfig-editor/autoconfig-gecos.json</a>). (<a href="./v1-autoconfiguracion_inicial_para_puestos_de_trabajo_gecos" class="wikilink1" title="v1:autoconfiguracion_inicial_para_puestos_de_trabajo_gecos">Seguir leyendo...</a>)

<a href="#kitchengestion_del_parque_informatico" id="kitchengestion_del_parque_informatico">Kitchen: gestión del parque informático</a>
---------------------------------------------------------------------------------------------------------------------------------------

**Kitchen** es un panel de control simplificado y orientado específicamente a la gestión de un parque microinformático típico. Aprovechando la potencia del gestor de despliegues Chef, pero eliminando su complejidad, Kitchen hace que los procedimientos habituales de un administrador de microinformática sean intuitivos y eficaces.

Kitchen evita desplazamientos, incrementa la productividad, facilita la organización de la red, inventaria automáticamente los recursos y monitoriza el despliegue.

Puede encontrar Kitchen en la ruta <a href="http://url_del_servidor_GECOS:3000" class="uri" class="urlextern" title="http://url_del_servidor_GECOS:3000">http://url_del_servidor_GECOS:3000</a> (<a href="./v1-gestion_del_parque_informatico" class="wikilink1" title="v1:gestion_del_parque_informatico">Seguir leyendo...</a>)

<a href="#chefgestion_del_parque_informatico_interfaz_avanzada" id="chefgestion_del_parque_informatico_interfaz_avanzada">Chef: gestión del parque informático (interfaz avanzada)</a>
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

La gestión remota y centralizada de los puestos GECOS se lleva a cabo mediante una potente y versátil aplicación denominada **Chef**. Chef dispone de una interfaz web que facilita un primer acercamiento, pero requiere importantes conocimientos técnicos para ser utilizada apropiadamente.

Aunque el servidor GECOS incluye esta interfaz web de Chef como recurso para administradores avanzados, se recomienda el <a href="#kitchengestion_del_parque_informatico" class="wikilink1" title="v1:inicio ↵">uso de Kitchen</a> para el trabajo diario de los puestos remotos.

Puede encontrar Chef en la ruta <a href="http://url_del_servidor_GECOS/" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/">http://url_del_servidor_GECOS/</a> (<a href="./v1-gestion_del_parque_informatico_interfaz_avanzada" class="wikilink1" title="v1:gestion_del_parque_informatico_interfaz_avanzada">Seguir leyendo...</a>)

<a href="#lamadministracion_de_usuarios_y_grupos" id="lamadministracion_de_usuarios_y_grupos">LAM: administración de usuarios y grupos</a>
------------------------------------------------------------------------------------------------------------------------------------------

Si GECOS llega a entornos donde existe ya algún tipo de directorio de **usuarios y/o grupos**, los puestos GECOS pueden continuar utilizando el LDAP o Directorio Activo existente, de manera transparente.

En los casos en que este sistema de directorios no exista, o que se desee discontinuar, el servidor GECOS proporciona una gestión sencilla de usuarios y grupos estándar, basada en OpenLDAP. Para la administración de este directorio, se incluye el módulo LAM, que facilita las altas, bajas y modificaciones de usuarios a través de un navegador web.

Puede encontrar LAM en la ruta <a href="http://url_del_servidor_GECOS/lam/" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/lam/">http://url_del_servidor_GECOS/lam/</a> (<a href="./v1-administracion_de_usuarios_y_grupos" class="wikilink1" title="v1:administracion_de_usuarios_y_grupos">Seguir leyendo...</a>)

<a href="#extploreradministracion_de_archivos_estaticos" id="extploreradministracion_de_archivos_estaticos">eXtplorer: administración de archivos estáticos</a>
---------------------------------------------------------------------------------------------------------------------------------------------------------------

Durante el mantenimiento de una red de ordenadores, encontrará que para algunas tareas necesita **enviar ficheros** concretos a los puestos: fondos de escritorio, tipos de letra, plantillas… Para gestionar estos archivos estáticos, el servidor GECOS provee un sencillo administrador con interfaz web con el que puede subir contenidos y servirlos automáticamente por `http`. Las recetas incluidas en Chef hacen uso de ficheros estáticos, por lo que es recomendable saber manejar eXtplorer.

Puede encontrar eXtplorer en la ruta <a href="http://url_del_servidor_GECOS/filemanager/" class="uri" class="urlextern" title="http://url_del_servidor_GECOS/filemanager/">http://url_del_servidor_GECOS/filemanager/</a> (<a href="./v1-administracion_de_archivos_estaticos" class="wikilink1" title="v1:administracion_de_archivos_estaticos">Seguir leyendo...</a>)

<a href="#dokuwikidocumentacion_de_gecos" id="dokuwikidocumentacion_de_gecos">DokuWiki: documentación de GECOS</a>
------------------------------------------------------------------------------------------------------------------

Esta **documentación** está en **formato wiki**. Es muy manejable y sobre todo muy fácil de corregir y ampliar. El wiki incluido en el servidor GECOS puede servir de base para que los administradores añadan información particular sobre su red, consejos, procedimientos de actuación, etc.

Existe un manual para aprender a manejar DokuWiki en la siguiente dirección: <a href="http://www.dokuwiki.org/manual" class="uri" class="urlextern" title="http://www.dokuwiki.org/manual">http://www.dokuwiki.org/manual</a>.


