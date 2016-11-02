Manual técnico de GECOS
=======================

Con este **manual técnico de GECOS** aprenderá a instalar y configurar los puestos de trabajo GECOS.

¿Qué es GECOS?
--------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/logo-gecos-v2b.png" class="media" title="logo-gecos-v2b.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/logo-gecos-v2b.png" class="mediaright" width="200" /></a> **GECOS** (acrónimo de **G**uadalinex **E**scritorio **CO**rporativo e**S**tándar) es una **infraestructura microinformática corporativa basada en software libre**. Se compone de un **sistema operativo** y un numeroso catálogo de aplicaciones -con licencia libre- para el puesto de trabajo, más un servidor capaz de controlar estos puestos remotamente desde una interfaz web centralizada llamada <a href="./v2-gecoscc-indice" class="wikilink1" title="gecoscc:indice">GECOS Centro de Control</a>.

Requisitos
----------

Existen **dos versiones de GECOS** disponibles, una **ligera** o **Lite** para equipos con prestaciones reducidas y una **completa** o **Integral** para equipos más potentes. La diferencia entre ambas es el entorno de escritorio utilizado (LXDE para la versión Lite y Cinnamon para la Integral) y el número de aplicaciones que vienen instaladas de serie. No obstante, con posterioridad podrá <a href="#instalaci%C3%B3n-de-aplicaciones" class="wikilink1" title="gecos-tec:indice ↵">instalar o desinstalar las aplicaciones</a> que desee.

Versión Lite
Versión Integral
Requisitos mínimos
Requisitos recomendados
Requisitos mínimos
Requisitos recomendados
Procesador
Intel/AMD con 1 núcleo
Intel/AMD con 1 núcleo
Intel/AMD con 1 núcleo
Intel/AMD con 2 núcleos
Memoria RAM
256 MB
512 MB
512 MB
1 GB
Disco duro
2 GB
5 GB
3 GB
5 GB
Tarjeta gráfica
SVGA
SVGA ATI, Nvidia o Intel
Con aceleración 3D y 32 MB
Nvidia, AMD/ATI, Intel
(Modelos del 2006 en adelante)
Con aceleración 3D y 256 MB
Nvidia, AMD/ATI, Intel
(Modelos del 2008 en adelante)

¿Cómo conseguir GECOS?
----------------------

<a href="http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso" class="urlextern" title="http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso">Descargar GECOS v2</a>

**GECOS se encuentra disponible gratuitamente para ser descargado.** En la <a href="http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso" class="urlextern" title="http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso">dirección de descarga</a> encontrará los archivos necesarios para la instalación.

El más importante es el fichero `.iso` que contiene el sistema operativo y las aplicaciones. Se puede <a href="./v2-grabar_en_un_soporte#opci%C3%B3n-1-grabaci%C3%B3n-en-un-dvd" class="wikilink1" title="grabar_en_un_soporte">grabar en un DVD</a> o en una <a href="./v2-grabar_en_un_soporte#opci%C3%B3n-2-grabaci%C3%B3n-en-una-memoria-usb" class="wikilink1" title="grabar_en_un_soporte">memoria USB</a> y puede instalarlo en tantos ordenadores como desee.

Con la suma de verificación `MD5SUM` podrá comprobar que la descarga ha sido correcta.

### Comprobación de la suma de verificación

Antes de grabar el fichero `.iso` descargado, es recomendable **comprobar que la suma de verificación** (o *hash* <a href="http://en.wikipedia.org/wiki/es:MD5" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/es:MD5">MD5</a>) coincide con la proporcionada en la página de descarga. Esto sirve para verificar que el archivo se ha bajado correctamente.

Si se encuentra en Windows, puede utilizar el programa <a href="http://sourceforge.net/projects/md5summer/" class="urlextern" title="http://sourceforge.net/projects/md5summer/">MD5summer</a> (<a href="http://sourceforge.net/projects/md5summer/files/md5summer/md5summer%20v1.2.0.05/md5v12005.zip/download" class="urlextern" title="http://sourceforge.net/projects/md5summer/files/md5summer/md5summer%20v1.2.0.05/md5v12005.zip/download">enlace directo</a>). Este software no requiere instalación, simplemente descárguelo y ejecútelo. Con el menú del programa, busque el directorio donde se encuentra el fichero `.iso`, elija «Create sums», seleccione el fichero con el botón «Add» y haga clic en «OK». El *hash* aparecerá en unos segundos y podrá verificar si coincide con el proporcionado.

Si se encuentra en GNU/Linux, desde la consola vaya al directorio donde tenga el fichero `.iso` y ejecute el siguiente comando: `md5sum nombre-del-fichero.iso`. Compruebe que el *hash* que se muestra coincide con el proporcionado.

En caso de que la suma de verificación no coincida, deberá volver a bajar el fichero `.iso` ya que probablemente hubo un error en la descarga.

Grabación en un DVD o memoria USB
---------------------------------

**Antes de <a href="#probar-gecos-sin-instalarlo" class="wikilink1" title="gecos-tec:indice ↵">probar</a> o <a href="#instalaci%C3%B3n-de-gecos" class="wikilink1" title="gecos-tec:indice ↵">instalar GECOS</a>** en su equipo, necesita **grabar** en un <a href="./v2-grabar_en_un_soporte#opci%C3%B3n-1-grabaci%C3%B3n-en-un-dvd" class="wikilink1" title="grabar_en_un_soporte">DVD</a> o <a href="./v2-grabar_en_un_soporte#opci%C3%B3n-2-grabaci%C3%B3n-en-una-memoria-usb" class="wikilink1" title="grabar_en_un_soporte">memoria USB</a> el fichero `.iso` que ha descargado. No sirve arrastrar directamente el fichero al dispositivo, debe grabarlo de un modo especial. (<a href="./v2-grabar_en_un_soporte" class="wikilink1" title="grabar_en_un_soporte">Seguir leyendo...</a>)

Probar GECOS sin instalarlo
---------------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-lite1.png" class="media" title="gecos-tec:probar-gecos-lite1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-lite1.png" title="Puede escoger entre probar o instalar GECOS" alt="Puede escoger entre probar o instalar GECOS" class="mediaright" width="250" /></a> Puede **probar GECOS** en su equipo **sin necesidad de instalarlo** y **sin riesgo** alguno. Esto puede servirle para comprobar que GECOS es compatible con su ordenador o simplemente para descubrir cómo es el sistema operativo. (<a href="./v2-gecos-tec-probar" class="wikilink1" title="gecos-tec:probar">Seguir leyendo...</a>)

Instalación de GECOS
--------------------

La **instalación de GECOS** es sencilla, un asistente le guiará a través de todo el proceso. Se le pedirá que indique el idioma, en que zona del disco duro se instalará, franja horaria, distribución de teclado y otras opciones. (<a href="./v2-gecos-tec-instalar" class="wikilink1" title="gecos-tec:instalar">Seguir leyendo...</a>)

Primer arranque y configuración
-------------------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network.png" class="media" title="gecos-tec:firstboot-network.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network.png" title="Asistente de Configuración de GECOS" alt="Asistente de Configuración de GECOS" class="mediaright" width="250" /></a> Cuando haya instalado GECOS en el puesto de trabajo y reinicie por primera vez, se mostrará automáticamente el **Asistente de Configuración de GECOS**. Este asistente le ayudará a incluir el equipo nuevo en la red de su organización, vinculándolo a un servidor de credenciales (LDAP o Directorio Activo) y/o a un servidor GECOS. (<a href="./v2-gecos-tec-firstboot" class="wikilink1" title="gecos-tec:firstboot">Seguir leyendo...</a>)

Instalación de aplicaciones
---------------------------

La **instalación de aplicaciones** es sencilla y puede realizarse de varias maneras. Con **GECOS Control Center** puede hacerlo de forma remota. Si desea hacerlo localmente, de forma visual puede usar **Synaptic** o **gdebi-gtk**, mientras que si prefiere la **consola** puede emplear el comando `apt-get` o `gdebi`. (<a href="./v2-instalar_aplicaciones_gecos" class="wikilink1" title="instalar_aplicaciones_gecos">Seguir leyendo...</a>)

Migración de datos de aplicaciones
----------------------------------

En esta sección se explican los pasos que debe dar para hacer la **migración de datos de aplicaciones** del sistema anterior al nuevo. Esto incluye cuentas de correo electrónico, datos del navegador web (favoritos, proxy, certificados), documentos, accesos directos y fondos de pantalla. (<a href="./v2-migracion" class="wikilink1" title="migracion">Seguir leyendo...</a>)

Copias de seguridad
-------------------

Realizar **copias de seguridad** periódicas es fundamental para disponer de un respaldo de los datos en caso de pérdida. A continuación se dan unas instrucciones básicas para salvaguardar los datos más importantes. (<a href="./v2-gecos-tec-backup" class="wikilink1" title="gecos-tec:backup">Seguir leyendo...</a>)

Actualización del sistema
-------------------------

Para la **actualización del sistema** a una nueva versión de GECOS deberá seguir estos pasos. (<a href="./v2-gecos-tec-actualizar" class="wikilink1" title="gecos-tec:actualizar">Seguir leyendo...</a>)

Solución de problemas
---------------------

Durante el uso del sistema se le puede presentar algún problema. A continuación se describen posibles **soluciones a los problemas** más frecuentes:

-   **<a href="./v2-solucion_de_problemas#problemas-de-pantalla" class="wikilink1" title="solucion_de_problemas">Problemas de pantalla</a>**

-   **<a href="./v2-solucion_de_problemas#problemas-de-red" class="wikilink1" title="solucion_de_problemas">Problemas de red</a>**

-   **<a href="./v2-solucion_de_problemas#problemas-de-rendimiento" class="wikilink1" title="solucion_de_problemas">Problemas de rendimiento</a>**

-   **<a href="./v2-solucion_de_problemas#problemas-de-sonido" class="wikilink1" title="solucion_de_problemas">Problemas de sonido</a>**

También le proporcionamos unas nociones de <a href="./v2-solucion_de_problemas#comandos-para-diagn%C3%B3stico" class="wikilink1" title="solucion_de_problemas">comandos útiles para diagnóstico</a>. Para problemas no incluidos en este manual puede consultar la ayuda de cada aplicación (disponible generalmente en el **menú Ayuda** o pulsando la tecla **F1**). También puede preguntar en los <a href="http://www.guadalinex.org/participa/foros" class="urlextern" title="http://www.guadalinex.org/participa/foros">foros</a>.


