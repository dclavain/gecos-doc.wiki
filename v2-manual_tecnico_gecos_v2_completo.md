Manual técnico de GECOS v2
==========================

Este es el **Manual técnico de GECOS v2**. Aquí podrá aprender **qué es** y **para qué sirve** este software, cómo **probarlo e instalarlo** en su equipo, su **manejo** a nivel de usuario y a nivel técnico, las diversas **aplicaciones incluidas** y cómo instalar otras nuevas, la configuración de herramientas de **accesibilidad** y también la **solución de problemas** que puedan surgirle durante su uso.

¿Qué es GECOS?
--------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/logo-gecos-v2b.png" class="media" title="logo-gecos-v2b.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/logo-gecos-v2b.png" class="mediaright" width="200" /></a> **GECOS** (acrónimo de **G**uadalinex **E**scritorio **CO**rporativo e**S**tándar) es una **infraestructura microinformática corporativa basada en software libre**. Se compone de un **sistema operativo** y un numeroso catálogo de aplicaciones -con licencia libre- para el puesto de trabajo, más un servidor capaz de controlar estos puestos remotamente desde una interfaz web centralizada llamada <a href="./v2-gecoscc-indice" class="wikilink1" title="gecoscc:indice">GECOS Centro de Control</a>.

Requisitos
----------

Existen **dos versiones de GECOS** disponibles, una **ligera** o **Lite** para equipos con prestaciones reducidas y una **completa** o **Integral** para equipos más potentes. La diferencia entre ambas es el entorno de escritorio utilizado (LXDE para la versión Lite y Cinnamon para la Integral) y el número de aplicaciones que vienen instaladas de serie. No obstante, con posterioridad podrá <a href="#instalaci%C3%B3n-de-aplicaciones" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">instalar o desinstalar las aplicaciones</a> que desee.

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
=================================

**Antes de probar o instalar el sistema** en su equipo, necesita **grabar** en un <a href="#opci%C3%B3n-1-grabaci%C3%B3n-en-un-dvd" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">DVD</a> o <a href="#opci%C3%B3n-2-grabaci%C3%B3n-en-una-memoria-usb" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">memoria USB</a> el fichero `.iso` que ha descargado. No sirve arrastrar directamente el fichero al dispositivo, debe grabarlo de un modo especial que a continuación se detalla. Escoja una de las opciones siguientes y siga los pasos.

Opción 1: Grabación en un DVD
-----------------------------

No basta con arrastrar el fichero `.iso` al DVD, debe usar la opción adecuada del programa de grabación.

Una de las opciones es **grabar en un DVD** el fichero `.iso` descargado. A continuación se describen los pasos para el programa de grabación **Brasero**, aunque es parecido en otros.

Si se encuentra en GNU/Linux y no tiene ningún software grabador, ejecute el siguiente comando para instalar Brasero: `sudo apt-get install brasero`

|                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/grabar1.png" class="media" title="grabar1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/grabar1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/grabar2.png" class="media" title="grabar2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/grabar2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/grabar3.png" class="media" title="grabar3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/grabar3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Abra Brasero y elija «Grabar una imagen».                                                                                                                                                                                                             | Paso 2: Seleccione el fichero `.iso` que ha descargado y pulse «Grabar».                                                                                                                                                                                      | Paso 3: El proceso tomará unos minutos.                                                                                                                                                                                                                       |
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/grabar4.png" class="media" title="grabar4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/grabar4.png" class="mediacenter" width="280" /></a> |                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                               |
| Paso 4: El DVD ha quedado correctamente grabado.                                                                                                                                                                                                              |                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                               |

A continuación se detalla cómo sería el proceso en otros programas de grabación:

-   **K3B:** en el menú «Herramientas», dentro de «DVD» elija «Grabar imagen de DVD».

-   **GnomeBaker:** vaya al menú «Herramientas» y escoja la opción «Grabar una imagen de DVD».

-   **Grabador de Windows:** haga clic derecho sobre el fichero `.iso` y elija «Grabar una imagen de disco».

Una vez haya creado el DVD, insértelo en su ordenador, reinicie y espere a que arranque.

**¿Cómo arrancar desde el DVD?**

Si su ordenador no arranca automáticamente desde el lector de DVD, deberá activar esta opción en la **BIOS**. Para ello, encienda su ordenador y en la primera pantalla en negro que aparece antes de arrancar el sistema operativo, debería indicarle qué tecla debe presionar para acceder a la BIOS. Normalmente es la tecla **Suprimir**, **F2** o **F9** (sino lo indica, consulte el manual de su ordenador). Debe ser rápido, presiónela y accederá a un menú. Una vez dentro de la BIOS, busque la opción **Secuencia de arranque**, **Boot Options** o similar y ponga la unidad de DVD en primer lugar. Guarde los cambios que ha realizado, reinicie e introduzca el DVD en la unidad lectora. En unos instantes debería aparecer un menú con las opciones «**Probar**» e «**Instalar**». Escoja la que prefiera.

Opción 2: Grabación en una memoria USB
--------------------------------------

No basta con arrastrar el fichero `.iso` a la memoria USB, debe hacer una **copia byte a byte** con un programa especial.

La otra opción es **grabar en una memoria USB** el fichero `.iso` descargado. Su pendrive debe tener suficiente capacidad de almacenamiento y su ordenador debe poder arrancar desde USB, sino no le servirá (vea más abajo cómo saber si su ordenador tiene esta funcionalidad). Necesitará hacer una **copia byte a byte** en el dispositivo.

Tenga cuidado, el **contenido de la memoria USB será borrado** de manera irrecuperable. A la hora de seleccionar el dispositivo en el que hará la grabación, **asegúrese de que ha escogido la memoria USB y no otro**.

Cualquier **dato** que haya en la memoria USB será **eliminado**.

Si se encuentra en Windows, puede usar uno de los siguientes programas:

-   <a href="http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/" class="urlextern" title="http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/">Universal USB Installer</a>

-   <a href="http://unetbootin.sourceforge.net" class="urlextern" title="http://unetbootin.sourceforge.net">UNetbootin</a>

-   <a href="http://www.linuxliveusb.com/en/download" class="urlextern" title="http://www.linuxliveusb.com/en/download">Linux Live USB Creator</a>

Si se encuentra en GNU/Linux, puede usar **ImageWriter** (instálelo con `sudo apt-get install usb-imagewriter`) o **UNetbootin** (`sudo apt-get install unetbootin`).

A continuación se explica el procedimiento para UNetbootin.

|                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                           |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/unetbootin1.png" class="media" title="unetbootin1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/unetbootin1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/unetbootin2.png" class="media" title="unetbootin2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/unetbootin2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/unetbootin3.png" class="media" title="unetbootin3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/unetbootin3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Escoja la opción DiscoImagen con el parámetro «ISO» y seleccione el fichero `.iso` que haya descargado. En «Tipo» indique «Unidad USB» y elija la «Unidad» perteneciente a la memoria USB.                                                                        | Paso 2: El proceso tomará unos minutos.                                                                                                                                                                                                                                   | Paso 3: La creación de la memoria USB ha acabado. Puede escoger entre reiniciar ahora y arrancar con la memoria USB o más adelante.                                                                                                                                       |

Una vez haya creado la memoria USB, insértela en su ordenador, reinicie y espere a que arranque.

**¿Cómo saber si el ordenador es capaz de arrancar por USB?**

Para averiguar si su ordenador tiene la capacidad de arrancar desde USB, deberá entrar en la BIOS (explicado en la sección «<a href="#opci%C3%B3n-1-grabaci%C3%B3n-en-un-dvd" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">¿Cómo arrancar desde DVD?</a>»). Si en las opciones de arranque aparece USB, es que su ordenador puede hacerlo. Dele prioridad en la lista al puerto USB y deje la unidad de DVD y disco duro más abajo. Cuando haya acabado de instalar el sistema operativo, si lo desea debería volver a entrar en la BIOS para dejar la secuencia de arranque como estaba.

**¿Cómo arrancar por USB?**

Una vez haya activado el arranque por USB en el paso anterior y disponga de la memoria USB creada, insértela en el puerto USB y reinicie el ordenador. En unos instantes debería aparecer un menú con las opciones «**Probar**» e «**Instalar**». Escoja la que prefiera.

Probar GECOS sin instalarlo
===========================

Puede **probar GECOS** en su equipo **sin necesidad de instalarlo** y **sin riesgo** alguno. Esto puede servirle para comprobar que GECOS es compatible con su ordenador o simplemente para descubrir cómo es el sistema operativo.

Probar GECOS no hará ningún cambio en su equipo, ya que funciona desde el DVD o la memoria USB.

Inserte el <a href="./v2-grabar_en_un_soporte" class="wikilink1" title="grabar_en_un_soporte">DVD o la memoria USB</a> de GECOS en su ordenador y reinicie. Su ordenador arrancará utilizando GECOS en vez del sistema operativo que tenga en su disco duro. En breve verá un menú con las opciones «**Probar GECOS**» e «**Instalar GECOS**». Escoja la opción «Probar GECOS» y en unos momentos se iniciará, mostrando el escritorio.

Si tras probar GECOS le ha gustado y quiere instalarlo en su equipo, en el escritorio dispone de un icono para lanzar la <a href="./v2-gecos-tec-instalar" class="wikilink1" title="gecos-tec:instalar">instalación</a>.

Versión Lite
------------

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-lite1.png" class="media" title="gecos-tec:probar-gecos-lite1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-lite1.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-lite2.png" class="media" title="gecos-tec:probar-gecos-lite2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-lite2.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-lite3.png" class="media" title="gecos-tec:probar-gecos-lite3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-lite3.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Escoja la opción «Probar GECOS».</td>
<td>Paso 2: En unos momentos aparecerá el<br />
<a href="./v2-desktops-lite_gecos" class="wikilink1" title="desktops:lite_gecos">escritorio Lite</a>.</td>
<td>Paso 3: Haga pruebas, abra aplicaciones, explore los menús, etc.</td>
</tr>
</tbody>
</table>

Versión Integral
----------------

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-integral1.png" class="media" title="gecos-tec:probar-gecos-integral1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-integral1.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-integral2.png" class="media" title="gecos-tec:probar-gecos-integral2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-integral2.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-integral3.png" class="media" title="gecos-tec:probar-gecos-integral3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/probar-gecos-integral3.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Escoja la opción «Probar GECOS».</td>
<td>Paso 2: En unos momentos aparecerá el<br />
<a href="./v2-desktops-integral_gecos" class="wikilink1" title="desktops:integral_gecos">escritorio Integral</a>.</td>
<td>Paso 3: Haga pruebas, abra aplicaciones, explore los menús, etc.</td>
</tr>
</tbody>
</table>

Instalación de GECOS
====================

La **instalación de GECOS** es sencilla, un asistente le guiará a través de todo el proceso. Se le pedirá que ajuste el idioma, franja horaria, distribución de teclado, en que zona del disco duro se instalará y deberá crear un usuario.

Para iniciar el proceso de instalación, inserte el <a href="./v2-grabar_en_un_soporte" class="wikilink1" title="grabar_en_un_soporte">DVD o memoria USB</a> que ha creado y reinicie el equipo. En unos instantes aparecerá el asistente, siga los pasos que se le indiquen.

Si es un portátil, enchúfelo a la corriente para evitar que se quede sin **batería**.

Debe disponer de **suficiente espacio** en el disco duro.

Si quiere descargar **actualizaciones** en la instalación necesitará acceso a Internet.

Cuando haya acabado la instalación, se reiniciará el equipo y aparecerá una pantalla de bienvenida solicitando que introduzca su nombre de usuario y contraseña. Si seleccionó «inicio automático» durante la instalación, se mostrará el escritorio directamente.

Para aprender a manejar el escritorio vaya a la sección «<a href="./v2-gecos-indice#manejo-del-escritorio" class="wikilink1" title="gecos:indice">Manejo del escritorio</a>».

Versión Lite
------------

Estos son los pasos para **instalar la versión Lite** en su equipo.

|                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite1.png" class="media" title="gecos-tec:gecos-instalar-lite1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite2.png" class="media" title="gecos-tec:gecos-instalar-lite2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite3.png" class="media" title="gecos-tec:gecos-instalar-lite3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Escoja el idioma y presione en «Instalar GECOS».                                                                                                                                                                                                                                                                           | Paso 2: Verificación de que dispone de espacio, corriente e Internet. Puede marcar «Descargar actualizaciones mientras se instala» e «Instalar software de terceros» si lo desea. Ambos paquetes de software podrá instalarlos más adelante.                                                                                       | Paso 3: Escoja entre «Borrar disco e instalar GECOS» (¡cuidado! esto borrará todo lo que haya en el disco duro) o «Más opciones» (lo que sería un particionado personalizado). Explicaremos el particionado personalizado.                                                                                                         |

A la hora de **particionar** su disco duro, tenga cuidado de **no borrar ninguna partición que contenga datos** que quiera conservar. En el ejemplo, el disco duro se encuentra vacío y se usará todo el espacio. Pero si su disco duro contiene particiones de otros sistemas operativos y los quiere conservar, deberá usar el espacio sin particionar que le quede libre. O si las particiones ya ocupan todo el disco duro, deberá redimensionar alguna partición para abrir un hueco para GECOS.

|                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite4.png" class="media" title="gecos-tec:gecos-instalar-lite4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite4.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite5.png" class="media" title="gecos-tec:gecos-instalar-lite5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite5.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite6.png" class="media" title="gecos-tec:gecos-instalar-lite6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite6.png" class="mediacenter" width="280" /></a> |
| Paso 4: En este ejemplo tenemos todo el espacio libre y sin particionar. Creamos una «nueva tabla de particiones» y tres particiones: 1) una primaria ext4 de 3000 MB en `/`, 2) una lógica ext4 de 4500 MB en `/home` y 3) un área de intercambio de 1000 MB. Presionamos en «Instalar ahora».                                    | Paso 5: Configure la franja horaria y presione en «Continuar».                                                                                                                                                                                                                                                                     | Paso 6: Elija la distribución de teclado y presione en «Continuar».                                                                                                                                                                                                                                                                |

|                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite7.png" class="media" title="gecos-tec:gecos-instalar-lite7.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite7.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite8.png" class="media" title="gecos-tec:gecos-instalar-lite8.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite8.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite9.png" class="media" title="gecos-tec:gecos-instalar-lite9.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite9.png" class="mediacenter" width="280" /></a> |
| Paso 7: Introduzca un nombre de usuario, de equipo y su contraseña. Puede escoger entre iniciar sesión automáticamente o que se le solicite la contraseña. También puede cifrar su carpeta personal. Presione en «Continuar».                                                                                                      | Paso 8: El sistema se instalará. Mientras se completa el proceso, podrá ver algunas imágenes y explicaciones de las aplicaciones disponibles.                                                                                                                                                                                      | Paso 9: Pulse en «Reiniciar».                                                                                                                                                                                                                                                                                                      |

|                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                       |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite10.png" class="media" title="gecos-tec:gecos-instalar-lite10.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite10.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite11.png" class="media" title="gecos-tec:gecos-instalar-lite11.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite11.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite12.png" class="media" title="gecos-tec:gecos-instalar-lite12.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/gecos-instalar-lite12.png" class="mediacenter" width="280" /></a> |
| Paso 10: Le pedirá que retire el DVD o la memoria USB y pulse la tecla «intro».                                                                                                                                                                                                                                                       | Paso 11: Una vez haya reiniciado, le pedirá su usuario y contraseña.                                                                                                                                                                                                                                                                  | Paso 12: Si los introduce correctamente, en breve podrá ver el escritorio LXDE de GECOS.                                                                                                                                                                                                                                              |

Para aprender a manejar este escritorio, vaya a la sección «<a href="./v2-desktops-lite_gecos" class="wikilink1" title="desktops:lite_gecos">Escritorio Lite</a>».

Versión Integral
----------------

El procedimiento para **instalar la versión Integral** es exactamente el mismo, pero al final del proceso se mostrará el escritorio Cinnamon.

Para aprender a utilizar este escritorio, vaya a la sección «<a href="./v2-desktops-integral_gecos" class="wikilink1" title="desktops:integral_gecos">Escritorio Integral</a>».

Primer arranque y configuración
===============================

Cuando haya instalado GECOS en el puesto de trabajo y reinicie, podrá configurarlo a través del **Asistente de Configuración de GECOS** disponible en el menú «Administración». Este asistente le ayudará a incluir el equipo nuevo en la red de su organización, vinculándolo a un servidor de credenciales (LDAP o Directorio Activo) y/o a un servidor GECOS.

El asistente se compone de las siguientes fases:

-   **<a href="#configurar-la-red" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">Configurar la red</a>**: es necesario que el equipo esté conectado a la red.

-   **<a href="#autoconfiguraci%C3%B3n" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">Autoconfiguración</a>**: simplifique la configuración del puesto de trabajo automatizando el proceso.

-   **<a href="#sincronizar-la-fecha" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">Sincronizar la fecha</a>**: los puestos de trabajo y el servidor GECOS deben estar sincronizados.

-   **<a href="#nombre-del-puesto-de-trabajo" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">Nombre del puesto de trabajo</a>**: un nombre descriptivo para el puesto.

-   **<a href="#seleccionar-m%C3%A9todo-de-identificaci%C3%B3n" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">Seleccionar método de identificación</a>**: puede ser con un servidor compatible con LDAP o Directorio Activo.

-   **<a href="#enlazar-el-puesto-de-trabajo-a-gecos-centro-de-control" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">Enlazar el puesto de trabajo a GECOS Centro de Control</a>**: vinculación al servidor para que el equipo pueda ser controlado de manera remota.

-   **<a href="#gestionar-usuarios-locales" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">Gestionar usuarios locales</a>**: añada, modifique o elimine usuarios en el equipo.

-   **<a href="#instalar-software" class="wikilink1" title="manual_tecnico_gecos_v2_completo ↵">Instalar software</a>**: puede instalar software ahora o más tarde desde el servidor GECOS.

Si en algún momento necesitara relanzar el asistente, este se encuentra en `/usr/bin/gecos-config-assistant`. También en la opción «GECOS Config Assistant» del menú «Administración».

Actualización del asistente
---------------------------

Si quiere asegurarse de que cuenta con la versión más reciente del Asistente de Configuración de GECOS, puede **actualizar el asistente** presionando el botón que aparece en la zona inferior izquierda. Es necesario reabrir el asistente para que los cambios surtan efecto.

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                           |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update.png" class="media" title="gecos-tec:firstboot-update.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update2.png" class="media" title="gecos-tec:firstboot-update2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update3.png" class="media" title="gecos-tec:firstboot-update3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-update3.png" class="mediacenter" width="280" /></a> |
| Paso 1: En la esquina inferior izquierda, haga clic en «Actualizar este asistente».                                                                                                                                                                                                                                    | Paso 2: Le solicitará confirmación para actualizar.                                                                                                                                                                                                                                                                       | Paso 3: Le pedirá que cierre y vuelva a abrir el asistente. Se encuentra en el menú de aplicaciones, en «Administración».                                                                                                                                                                                                 |

Configurar la red
-----------------

El puesto de trabajo debe estar conectado a la **red** para poder ser configurado correctamente. Si hay un DHCP disponible, la red se configurará automáticamente. Si no, es posible especificar los parámetros en esta pantalla.

|                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                              |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network.png" class="media" title="gecos-tec:firstboot-network.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network2.png" class="media" title="gecos-tec:firstboot-network2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network3.png" class="media" title="gecos-tec:firstboot-network3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-network3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Pantalla de configuración de la red.                                                                                                                                                                                                                                                                              | Paso 2: Escoja el tipo de red y pulse en «Añadir» o «Editar».                                                                                                                                                                                                                                                                | Paso 3: En este caso se configura una red cableada con modo DHCP automático.                                                                                                                                                                                                                                                 |

Autoconfiguración
-----------------

Si ha creado un fichero de **autoconfiguración** desde <a href="./v2-gecoscc-autoconfig" class="wikilink1" title="gecoscc:autoconfig">GECOS Centro de Control</a>, puede indicar la URL para que el puesto de trabajo GECOS capture la configuración. Esta URL tiene el formato `http://GECOS-SERVER/auth/config/`. Por seguridad, le pedirá el usuario y contraseña de administrador de GECOS Centro de Control para poder bajarse la autoconfiguración.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto.png" class="media" title="gecos-tec:firstboot-auto.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto2.png" class="media" title="gecos-tec:firstboot-auto2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto2.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto3.png" class="media" title="gecos-tec:firstboot-auto3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto3.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Pantalla de autoconfiguración.</td>
<td>Paso 2: Al pulsar en «Aplicar» se le<br />
solicitará el usuario y contraseña<br />
para acceder al fichero.</td>
<td>Paso 3: El fichero de autoconfiguración queda descargado.</td>
</tr>
</tbody>
</table>

Si realiza este paso, en las siguientes pantallas aparecerán los datos de autoconfiguración que haya indicado, facilitando el proceso.

Sincronizar la fecha
--------------------

Es necesario que la **fecha y hora** del servidor GECOS y de los puestos estén sincronizadas, para ello puede usar un servidor de tiempo NTP.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-ntp.png" class="media" title="gecos-tec:firstboot-ntp.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-ntp.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-ntp2.png" class="media" title="gecos-tec:firstboot-ntp2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-ntp2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Pantalla de sincronización de fecha<br />
y hora.</td>
<td>Paso 2: Indique un servidor de tiempo NTP.</td>
</tr>
</tbody>
</table>

Nombre del puesto de trabajo
----------------------------

El **nombre del puesto de trabajo** le servirá posteriormente para identificarlo en el servidor GECOS (por ejemplo: PC de recepción, Puesto 4 en Aula 1, etc). Puede escribir un texto de su elección, que será almacenado y enviado al servidor GECOS. No es necesario indicar marcas o modelos de ordenador, puesto que esta información es inventariada automáticamente por GECOS.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-label.png" class="media" title="gecos-tec:firstboot-label.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-label.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-label2.png" class="media" title="gecos-tec:firstboot-label2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-label2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Pantalla para el nombre<br />
del puesto de trabajo.</td>
<td>Paso 2: Escriba el nombre.</td>
</tr>
</tbody>
</table>

Enlazar el puesto de trabajo a GECOS Centro de Control
------------------------------------------------------

Para **enlazar el puesto de trabajo a GECOS Centro de Control** debe indicar su ubicación así como un nombre y contraseña de administrador.

|                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link.png" class="media" title="gecos-tec:firstboot-link.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link2.png" class="media" title="gecos-tec:firstboot-link2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link3.png" class="media" title="gecos-tec:firstboot-link3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Pantalla para el enlace a GECOS Centro de Control.                                                                                                                                                                                                                                                       | Paso 2: Marque la casilla si quiere enlazarlo.                                                                                                                                                                                                                                                                      | Paso 3: Rellene los campos URL de GECOS CC y admin y contraseña del mismo.                                                                                                                                                                                                                                          |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link4.png" class="media" title="gecos-tec:firstboot-link4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link4.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link5.png" class="media" title="gecos-tec:firstboot-link5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-link5.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Elija la unidad organizativa donde<br />
incluir al puesto.</td>
<td>Paso 5: El puesto queda vinculado.</td>
</tr>
</tbody>
</table>

Si no encuentra el certificado se le pedirá que indique la URL donde se encuentra. Si este puesto ya existe en GECOS Centro de Control, marque «Enlazar a un puesto existente» y elíjalo del listado que aparece.

Si más adelante quiere **desvincular** este puesto de trabajo del servidor GECOS, lance el asistente y desmarque la casilla de vinculación.

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                           |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink.png" class="media" title="gecos-tec:firstboot-unlink.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink2.png" class="media" title="gecos-tec:firstboot-unlink2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink3.png" class="media" title="gecos-tec:firstboot-unlink3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-unlink3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Pantalla para desvincular de GECOS CC.                                                                                                                                                                                                                                                                         | Paso 2: Marque la casilla si quiere desvincularlo.                                                                                                                                                                                                                                                                        | Paso 3: El puesto queda desvinculado.                                                                                                                                                                                                                                                                                     |

Seleccionar método de identificación
------------------------------------

Los usuarios del puesto de trabajo podrán **identificarse** -si es conveniente- contra un servidor compatible con **LDAP** o contra un **Directorio Activo**. Debe elegir si desea identificar a los usuarios contra uno de estos servicios. En lugar de rellenar todos los datos del método de identificación manualmente, se recomienda usar el <a href="./v2-gecoscc-autoconfig" class="wikilink1" title="gecoscc:autoconfig">editor de autoconfiguración</a> incluido en el servidor GECOS. Si ya cargó el fichero de autoconfiguración al comienzo del asistente, deberían aparecer los datos automáticamente.

Necesitará las credenciales de su Directorio para vincular un equipo. Verifique que los datos son correctos y continúe con el asistente.

|                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                     |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth.png" class="media" title="gecos-tec:firstboot-auth.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth2.png" class="media" title="gecos-tec:firstboot-auth2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth3.png" class="media" title="gecos-tec:firstboot-auth3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auth3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Pantalla para la selección del método de identificación.                                                                                                                                                                                                                                                 | Paso 2: Puede escoger entre LDAP y rellenar URL, la base de búsquedas para usuarios y grupos, el DN de conexión y la clave para conexión.                                                                                                                                                                           | Paso 3: O Directorio Activo y rellenar dominio y grupo de trabajo.                                                                                                                                                                                                                                                  |

Gestionar usuarios locales
--------------------------

Si no utiliza un sistema centralizado de validación de usuarios (LDAP o Directorio Activo) puede **gestionar usuarios** manualmente desde esta pantalla. También puede eliminar cualquier usuario no deseado que haya sido preinstalado en el equipo, o hacer modificaciones (por ejemplo cambiar la contraseña).

|                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                        |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users.png" class="media" title="gecos-tec:firstboot-users.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users2.png" class="media" title="gecos-tec:firstboot-users2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users3.png" class="media" title="gecos-tec:firstboot-users3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-users3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Se muestran los usuarios existentes, puede hacer cambios, eliminar o crear otros.                                                                                                                                                                                                                           | Paso 2: Probamos a crear un nuevo usuario.                                                                                                                                                                                                                                                                             | Paso 3: El usuario queda añadido.                                                                                                                                                                                                                                                                                      |

Instalar software
-----------------

Puede **instalar software** manualmente desde el gestor de paquetes, si no quiere utilizar las facilidades que le proporciona GECOS Centro de Control. En general es mucho más sencillo hacerlo a posteriori desde dicha interfaz web con la política <a href="./v2-gecoscc-politicas-package" class="wikilink1" title="gecoscc:politicas:package">package</a>.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-install.png" class="media" title="gecos-tec:firstboot-install.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-install.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-install2.png" class="media" title="gecos-tec:firstboot-install2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-install2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Pantalla para la instalación de software<br />
adicional.</td>
<td>Paso 2: Escoja los paquetes a instalar<br />
y aplique los cambios.</td>
</tr>
</tbody>
</table>

Aplicar cambios
---------------

Finalmente, deberá **aplicar los cambios** y **reiniciar** el puesto de trabajo para que la configuración se guarde. Cuando el puesto de trabajo inicie y se identifique como usuario, deberá salir la pantalla de bienvenida de GECOS.

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                        |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply1.png" class="media" title="gecos-tec:firstboot-apply1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply2.png" class="media" title="gecos-tec:firstboot-apply2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply3.png" class="media" title="gecos-tec:firstboot-apply3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-apply3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Aplicando la configuración.                                                                                                                                                                                                                                                                                    | Paso 2: El puesto de trabajo queda configurado.                                                                                                                                                                                                                                                                        | Paso 3: Pero es necesario reiniciar. Hágalo y al iniciar verá esta pantalla.                                                                                                                                                                                                                                           |

Si revisa la interfaz de GECOS Centro de Control, podrá ver el puesto de trabajo dentro de la unidad organizativa elegida.

Para controlar los puestos de trabajo consulte «<a href="./v2-gecoscc-indice" class="wikilink1" title="gecoscc:indice">Manual de GECOS Centro de Control</a>»

|                                                                                                                                                                                                                                                                                                                              |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-gecoscc2.png" class="media" title="gecos-tec:firstboot-gecoscc2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-gecoscc2.png" class="mediacenter" width="280" /></a> |
| El puesto de trabajo aparece en GECOS CC.                                                                                                                                                                                                                                                                                    |

Si ocurriera algún error puede consultar la traza en el fichero `/tmp/chef-solo`.

Instalación de aplicaciones
===========================

La **instalación de aplicaciones** es sencilla y puede realizarse de varias maneras. Si desea hacerlo de forma visual puede usar **Synaptic** o **gdebi-gtk**, mientras que si prefiere la **consola** puede emplear el comando `apt-get` o `gdebi`. Necesitará privilegios de administrador (comando `sudo`) para llevar estas operaciones a cabo.

Instalación con apt-get
-----------------------

Para instalar aplicaciones de forma visual utilice gdebi-gtk, Centro de software de Lubuntu o Synaptic, explicados a continuación.

Si prefiere utilizar la consola, puede **instalar aplicaciones con `apt-get`** tecleando las órdenes. Los comandos básicos son:

-   **Instalar:** `sudo apt-get install paquete`

-   **Desinstalar:** `sudo apt-get remove paquete`

Puede utilizar la tecla tabulador para autocompletar el nombre del paquete en caso de que no se acuerde o quiera ver las opciones disponibles.

En el ejemplo instalaremos el paquete `p7zip` para trabajar con ficheros comprimidos con el formato `.7z`.

|                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget1.png" class="media" title="aptget1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget2.png" class="media" title="aptget2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget3.png" class="media" title="aptget3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Abra una terminal y escriba el comando `sudo apt-get install p7zip`. Esto lanzará la instalación.                                                                                                                                                     | Paso 2: Confirme que quiere instalarlo presionando `S` y el proceso finalizará después de unos segundos.                                                                                                                                                      | Paso 3: Para comprobar que se ha instalado correctamente, escriba el comando `p7zip -h` que muestra la ayuda.                                                                                                                                                 |

Para continuar con el mismo ejemplo, ahora probaremos a desinstalar el mismo programa que acabamos de instalar.

|                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget4.png" class="media" title="aptget4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget4.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget5.png" class="media" title="aptget5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget5.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget6.png" class="media" title="aptget6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/aptget6.png" class="mediacenter" width="280" /></a> |
| Paso 1: Abra una terminal y escriba el comando `sudo apt-get remove p7zip`. Esto lanzará la desinstalación.                                                                                                                                                   | Paso 2: Confirme que quiere desinstalarlo presionando `S` y el proceso finalizará después de unos segundos.                                                                                                                                                   | Paso 3: Ahora si intenta ejecutar el comando `p7zip -h` podrá ver que el sistema no lo encuentra.                                                                                                                                                             |

El comando `apt-get` se encarga de resolver las dependencias a la hora de instalar cualquier paquete. Cuando desinstale un paquete, puede eliminar las dependencias que ya no sean necesarias automáticamente con `sudo apt-get autoremove`.

**Otras opciones** que pueden resultarle de utilidad son las siguientes:

-   **`apt-cache search`**: Busca todas las aplicaciones relacionadas con la palabra indicada. Por ejemplo: `apt-cache search 7z`. En la primera columna se muestra el nombre del paquete, utilícelo a la hora de instalarlo con `sudo apt-get install nombredepaquete`.

-   **`sudo apt-get update`**: Actualiza la lista de paquetes disponibles. Se recomienda hacerlo antes de buscar o instalar paquetes, para que el índice esté al día.

-   **`apt-get help`**: Muestra la ayuda del comando con todas sus opciones.

Puede **añadir repositorios** de software adicionales con el comando **apt-add-repository** que se encuentra en el paquete `python-software-properties`. Las formas de añadir repositorios son:

-   `apt-add-repository 'deb http://myserver/path/to/repo stable myrepo' `

-   `apt-add-repository 'http://myserver/path/to/repo myrepo' `

-   `apt-add-repository 'https://packages.medibuntu.org free non-free' `

-   `apt-add-repository http://extras.ubuntu.com/ubuntu`

-   `apt-add-repository ppa:user/repository`

Tras incorporar nuevos repositorios, actualice el índice con `sudo apt-get update`.

Instalación con gdebi
---------------------

A veces algunas aplicaciones se distribuyen en paquetes `.deb` que pueden ser instalados con **gdebi**. La **instalación con gdebi** puede realizarse a través de la consola o con su interfaz gráfica llamada **gdebi-gtk**.

Estos son los pasos para la instalación con gdebi.

|                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                            |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi1.png" class="media" title="gdebi1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi2.png" class="media" title="gdebi2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi3.png" class="media" title="gdebi3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Lance la instalación con `sudo gdebi nombredelpaquete.deb`.                                                                                                                                                                                        | Paso 2: Responda que desea instalarlo pulsando la tecla `s`.                                                                                                                                                                                               | Paso 3: El programa queda instalado correctamente.                                                                                                                                                                                                         |

Y estos para la instalación con gdebi-gtk en modo gráfico.

|                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                        |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi-gtk1.png" class="media" title="gdebi-gtk1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi-gtk1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi-gtk2.png" class="media" title="gdebi-gtk2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi-gtk2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi-gtk3.png" class="media" title="gdebi-gtk3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gdebi-gtk3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Haga doble clic sobre el fichero `.deb` descargado y se lanzará gdebi-gtk.                                                                                                                                                                                     | Paso 2: Haga clic en «Instalar paquete», se resolverán las dependencias automáticamente y comenzará la instalación.                                                                                                                                                    | Paso 3: El programa queda instalado correctamente.                                                                                                                                                                                                                     |

Instalación con Centro de software de Lubuntu
---------------------------------------------

Puede **instalar aplicaciones con el Centro de software de Lubuntu** navegando por sus intuitivos menús. Las aplicaciones disponibles se dividen en categorías: audio/vídeo, herramientas para desarrolladores, educación, fuentes, juegos, gráficos, Internet, oficina, ciencia/ingeniería, sistema, temas, acceso universal y utilidades. También puede buscarlas por su nombre.

Existe una pestaña para comprobar las que ya están instaladas, por otro lado gestionar la instalación y desinstalación con la cesta aplicaciones.

|                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/lubuntu1.png" class="media" title="lubuntu1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/lubuntu1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/lubuntu2.png" class="media" title="lubuntu2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/lubuntu2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/lubuntu3.png" class="media" title="lubuntu3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/lubuntu3.png" class="mediacenter" width="280" /></a> |
| Menú de aplicaciones disponibles para instalar.                                                                                                                                                                                                                  | Pestaña de software instalado.                                                                                                                                                                                                                                   | La cesta de aplicaciones con las aplicaciones pendientes de instalar.                                                                                                                                                                                            |

Para instalar una aplicación, búsquela con a través de las categorías o por su nombre. Márquela para instalar y aplique los cambios.

Instalación con Synaptic
------------------------

Puede **instalar aplicaciones con Synaptic** de manera visual. Su uso es muy sencillo y con apenas unos clics puede instalar software a partir de un gran catálogo de aplicaciones disponible.

Instalaremos `p7zip`, el mismo programa que en el ejemplo de `apt-get`.

|                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                     |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic1.png" class="media" title="synaptic1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic2.png" class="media" title="synaptic2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic3.png" class="media" title="synaptic3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Abra Synaptic desde el menú «Preferencias» y «Gestor de paquetes Synaptic».                                                                                                                                                                                 | Paso 2: Haga clic en buscar y escriba el nombre del software o palabras clave. En este caso `p7zip`.                                                                                                                                                                | Paso 3: Haga clic derecho sobre el paquete y luego en «Marcar para instalar».                                                                                                                                                                                       |

|                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                     |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic4.png" class="media" title="synaptic4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic4.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic5.png" class="media" title="synaptic5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic5.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic6.png" class="media" title="synaptic6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic6.png" class="mediacenter" width="280" /></a> |
| Paso 4: Haga clic en «Aplicar».                                                                                                                                                                                                                                     | Paso 5: Le pedirá confirmación.                                                                                                                                                                                                                                     | Paso 6: El programa quedará instalado.                                                                                                                                                                                                                              |

Y ahora lo desinstalaremos.

|                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                     |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic7.png" class="media" title="synaptic7.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic7.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic8.png" class="media" title="synaptic8.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic8.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic9.png" class="media" title="synaptic9.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/synaptic9.png" class="mediacenter" width="280" /></a> |
| Paso 1: Introduzca el nombre del paquete a desinstalar en el buscador, en este caso `p7zip` y aparecerá en pantalla.                                                                                                                                                | Paso 2: Haga clic derecho y elija «Marcar para desinstalar».                                                                                                                                                                                                        | Paso 3: Confirme y el programa quedará desinstalado.                                                                                                                                                                                                                |

Migración de datos de aplicaciones
==================================

En esta sección se explican los pasos que debe dar para hacer la **migración de datos de aplicaciones** del sistema anterior al nuevo. Esto incluye cuentas de correo electrónico, datos del navegador web (favoritos, proxy, certificados), documentos, accesos directos y fondos de pantalla.

Correo electrónico
------------------

Puede que necesite migrar su **correo electrónico** de aplicación. El cliente de correo incluido es **Mozilla Thunderbird**. Le explicaremos los pasos necesarios para importar su correo a Thunderbird.

### Cuenta de correo

Puede configurar su **cuenta de correo** desde el menú «Preferencias».

|                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-correo1.png" class="media" title="migrar-correo1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-correo1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-correo2.png" class="media" title="migrar-correo2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-correo2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-correo3.png" class="media" title="migrar-correo3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-correo3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Abra Thunderbird y vaya al menú «Preferencias» y «Configuración de las cuentas».                                                                                                                                                                                           | Paso 2: Escoja «Añadir cuenta de correo» en «Operaciones sobre cuentas».                                                                                                                                                                                                           | Paso 3: Introduzca los datos de su cuenta: nombre, dirección de correo y contraseña.                                                                                                                                                                                               |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-correo4.png" class="media" title="migrar-correo4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-correo4.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Thunderbird intentará encontrar los<br />
datos IMAP y SMTP del servidor de correo,<br />
aunque puede introducirlos manualmente.</td>
</tr>
</tbody>
</table>

### Agenda de contactos

La **agenda de contactos** puede encontrarse en diversos formatos. En el ejemplo exportamos del cliente de correo anterior la agenda en formato `.ldif` y luego la importamos. Existen otros formatos como `.txt`, `.csv` o `.vcf`.

|                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda1.png" class="media" title="migrar-agenda1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda2.png" class="media" title="migrar-agenda2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda3.png" class="media" title="migrar-agenda3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Busque la opción «Exportar» en su cliente de correo, en este caso se encuentra dentro del menú «Herramientas».                                                                                                                                                             | Paso 2: Guarde el fichero de la agenda, aquí con formato `.ldif`.                                                                                                                                                                                                                  | Paso 3: Vaya a la opción «Importar» de Thunderbird, en «Herramientas» y elija importar «Libreta de direcciones».                                                                                                                                                                   |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda4.png" class="media" title="migrar-agenda4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda4.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda5.png" class="media" title="migrar-agenda5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-agenda5.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Escoja el formato de la agenda.</td>
<td>Paso 5: Busque el fichero de la agenda<br />
en el árbol de directorios e impórtela.</td>
</tr>
</tbody>
</table>

### Perfil y correos

Si desea migrar del sistema anterior al sistema nuevo el **perfil** de Thunderbird junto con los **correos** que pudiera tener almacenados, deberá copiar el directorio del perfil.

Para ello, en el sistema anterior acceda al directorio donde tuviera instalado Thunderbird y encontrará un subdirectorio llamado «Profiles» (en GNU/Linux los perfiles se guardan en `~/.thunderbird`). Verá uno o más subdirectorios con la nomenclatura `xxxxxxxx.default` (8 caracteres aleatorios al comienzo). Cópielo a una memoria USB (o el soporte de su elección) para trasladarlo al sistema nuevo.

Una vez en el sistema nuevo, si nunca ha abierto Thunderbird, ábralo primero, pues necesita crear un perfil vacío para sobreescribirlo con los datos antiguos. Una vez creado el perfil vacío, cierre Thunderbird, busque el directorio `~/thunderbird` y verá un subdirectorio de perfil recién creado. Es en este subdirectorio donde debe pegar los datos antiguos.

Tras esta operación, al abrir Thunderbird, deberá reconocer los datos.

Navegador web
-------------

Entre los datos que puede necesitar migrar de su anterior **navegador web** al nuevo Mozilla Firefox están su página de inicio, sus favoritos, los datos de proxy y los certificados.

### Página de inicio

Puede establecer la misma **página de inicio** que utilizaba en su otro navegador.

|                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-paginainicio1.png" class="media" title="migrar-paginainicio1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-paginainicio1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-paginainicio2.png" class="media" title="migrar-paginainicio2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-paginainicio2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-paginainicio3.png" class="media" title="migrar-paginainicio3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-paginainicio3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Abra el navegador web.                                                                                                                                                                                                                                                                       | Paso 2: Vaya al menú «Editar» y «Preferencias».                                                                                                                                                                                                                                                      | Paso 3: Escriba en el campo «Página de inicio» la dirección de la web que quiera que se muestre al abrir el navegador.                                                                                                                                                                               |

### Favoritos

Para importar los **favoritos** a su nuevo navegador, antes deberá exportarlos del antiguo en formato `.html`.

|                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                             |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-favoritos1.png" class="media" title="migrar-favoritos1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-favoritos1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-favoritos2.png" class="media" title="migrar-favoritos2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-favoritos2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-favoritos3.png" class="media" title="migrar-favoritos3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-favoritos3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Dispone del fichero `.html` con los marcadores exportados del navegador antiguo.                                                                                                                                                                                                    | Paso 2: Abra el navegador Firefox y en el menú «Marcadores» y «Mostrar todos los marcadores», escoja «Importar marcadores».                                                                                                                                                                 | Paso 3: Busque el fichero de los marcadores y pulse «Abrir». Los marcadores serán importados.                                                                                                                                                                                               |

### Datos de proxy

Si su navegador anterior contaba con **datos de proxy**, podrá configurarlo en el nuevo.

|                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                 |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-proxy1.png" class="media" title="migrar-proxy1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-proxy1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-proxy2.png" class="media" title="migrar-proxy2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-proxy2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-proxy3.png" class="media" title="migrar-proxy3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-proxy3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Abra el navegador y vaya al menú «Editar», «Preferencias».                                                                                                                                                                                                              | Paso 2: En la sección «Avanzado» vaya a la pestaña «Red» y luego a «Configurar cómo Firefox se conecta a Internet».                                                                                                                                                             | Paso 3: Aquí podrá escoger entre distintas opciones.                                                                                                                                                                                                                            |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-proxy4.png" class="media" title="migrar-proxy4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-proxy4.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Si escoge «Configuración manual»<br />
podrá introducir la dirección del proxy,<br />
su puerto y activar excepciones.</td>
</tr>
</tbody>
</table>

### Certificados

Los distintos **certificados** que usara en el navegador antiguo puede añadirlos al nuevo.

|                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-certificados1.png" class="media" title="migrar-certificados1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-certificados1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-certificados2.png" class="media" title="migrar-certificados2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-certificados2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-certificados3.png" class="media" title="migrar-certificados3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-certificados3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Abra el navegador y vaya al menú «Editar» y «Preferencias».                                                                                                                                                                                                                                  | Paso 2: Luego en «Avanzado» vaya a la pestaña «Certificados» y a «Ver certificados».                                                                                                                                                                                                                 | Paso 3: Haga clic en «Importar», busque el suyo en el árbol de directorios e impórtelo.                                                                                                                                                                                                              |

Documentos
----------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-documentos1.png" class="media" title="migrar-documentos1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-documentos1.png" class="mediaright" width="300" /></a> Si tenía sus **documentos** organizados en directorios, puede copiar directamente esta estructura en su directorio personal (en la ruta `/home/nombredeusuario`). Allí encontrará una serie de subdirectorios que puede utilizar si lo desea o prescindir de ellos:

-   **Documentos:** para documentos en general, por ejemplo de ofimática.

-   **Imágenes, música y vídeos:** para ficheros multimedia.

-   **Descargas:** aquí se guardarán por defecto los ficheros que baje con el navegador web.

-   **Papelera:** los ficheros que haya borrado desde la última vez que vació la papelera.

-   **Escritorio:** el lugar donde se guardan los iconos y lanzadores.

Accesos directos
----------------

Si en el anterior sistema contaba con **accesos directos** en el escritorio hacia determinadas aplicaciones, podrá replicarlos también.

|                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                       |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-accesos1.png" class="media" title="migrar-accesos1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-accesos1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-accesos2.png" class="media" title="migrar-accesos2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-accesos2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-accesos3.png" class="media" title="migrar-accesos3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-accesos3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Vaya al menú de aplicaciones y busque el programa al que desea crearle un acceso directo.                                                                                                                                                                                     | Paso 2: Haga clic derecho sobre el nombre y luego en «Agregar al escritorio».                                                                                                                                                                                                         | Paso 3: El acceso directo quedará añadido al escritorio.                                                                                                                                                                                                                              |

Fondo de pantalla
-----------------

Puede usar el mismo **fondo de pantalla** que tuviera en el sistema anterior, simplemente copie el fichero de imagen a un directorio en el nuevo sistema y configúrelo como fondo.

|                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                 |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo1.png" class="media" title="migrar-fondo1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo2.png" class="media" title="migrar-fondo2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo3.png" class="media" title="migrar-fondo3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Tiene el fichero de imagen en un directorio, por ejemplo en «Imágenes».                                                                                                                                                                                                 | Paso 2: Haga clic derecho sobre el escritorio y escoja «Preferencias de escritorio».                                                                                                                                                                                            | Paso 3: En «Tapiz» busque su fichero a través del árbol de directorios.                                                                                                                                                                                                         |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo4.png" class="media" title="migrar-fondo4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo4.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo5.png" class="media" title="migrar-fondo5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/migrar-fondo5.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Cierre la ventana para confirmar<br />
los cambios.</td>
<td>Paso 5: El fondo queda configurado.</td>
</tr>
</tbody>
</table>

Otros
-----

Si necesita ayuda para la **migración de otros elementos**, puede utilizar los <a href="http://www.guadalinex.org/participa/foros" class="urlextern" title="http://www.guadalinex.org/participa/foros">foros</a>.

Copias de seguridad
===================

Realizar **copias de seguridad** periódicas es fundamental para disponer de un respaldo de los datos en caso de pérdida. A continuación se dan unas instrucciones básicas para salvaguardar los datos más importantes. Adáptelas a sus necesidades concretas.

Las copias de seguridad que realice se deberían guardar en un dispositivo de almacenamiento distinto del original, ya que si el original es dañado, la copia de seguridad también podría resultar afectada.

Datos
-----

Los **datos** de cada usuario se almacenan normalmente en su directorio `/home/`, cuya ruta es `/home/nombredeusuario/`. Puede crear una copia individual para cada usuario o conjunta, la orden sería:

-   **Individualmente:**

    -   `sudo tar -czf /var/backups/home-juan.tar.gz /home/juan/`

    -   `sudo tar -czf /var/backups/home-pedro.tar.gz /home/pedro/`

    -   Y así sucesivamente…

-   **Conjuntamente:** `sudo tar -czf /var/backups/home-todos.tar.gz /home/`

Usuarios
--------

Los datos de las cuentas de **usuarios** se encuentran en distintos ficheros. A continuación se enumeran y se explica qué contienen:

-   `/etc/passwd`: información sobre las cuentas de usuario.

-   `/etc/shadow`: las contraseñas cifradas de usuarios y otros datos.

-   `/etc/group`: información sobre los grupos a los que pertenecen los usuarios.

-   `/etc/gshadow`: las contraseñas cifradas de grupos y otros datos.

<!-- -->

-   `/var/spool/mail`: opcionalmente puede también querer copiar los correos del sistema.

Programación de tareas con cron
-------------------------------

Puede **programar** la creación de las **copias de seguridad** con **cron**. Para ello debe incluir su nueva tarea abriendo el editor de cron del siguiente modo: `crontab -e`. Si es la primera vez que entra en cron, le pedirá que escoja un editor de textos.

Una vez dentro, deberá programar la tarea propiamente dicha. Cada línea del fichero es una tarea, vaya al final e incluya una nueva línea con el formato `m h   dom mon dow   command`. Donde cada campo significa:

-   `m`: minutos (minutes)

-   `h`: horas (hours)

-   `dom`: día del mes (day of month)

-   `mon`: mes (month)

-   `dow`: día de la semana (day of week)

-   `command`: comando a ejecutar

Por ejemplo, si quiere hacer una copia de seguridad de todo el directorio `/home/` todos los días a las 00:00, escriba lo siguiente:

-   `0 0   * * *   tar -czf /var/backups/home-todos.tar.gz /home/`

Si quiere incluir la fecha en el nombre del fichero, hágalo del siguiente modo:

-   `0 0   * * *   tar -czf /var/backups/home-todos-$(date +\%Y\%m\%d).tar.gz /home/`

Para ver todas las tareas programadas sin tener que entrar al editor, utilice el comando `crontab -l`.

Actualización del sistema
=========================

La **actualización del sistema** puede hacer referencia a dos cosas. Primero, a pequeñas actualizaciones de los paquetes instalados en el sistema. Segundo, a una actualización completa cuando salga una nueva versión del sistema.

Antes de actualizar
-------------------

Es recomendable hacer una copia de los datos y las cuentas de usuarios **antes de actualizar** el sistema, por si surgieran problemas durante el proceso, sobre todo si se trata de una actualización con grandes cambios. Para aprender dónde se encuentran estos datos y como salvaguardarlos, vea la sección de «<a href="./v2-gecos-tec-backup" class="wikilink1" title="gecos-tec:backup">Copia de seguridad</a>».

Actualización sin cambio de versión
-----------------------------------

Para realizar una **actualización sin cambio de versión** debe utilizar el comando `sudo apt-get upgrade`. Antes es conveniente actualizar la lista de paquetes disponibles con `sudo apt-get update`.

Esta opción solo actualiza los paquetes cuyas dependencias no requieran instalar o desinstalar otros paquetes.

|                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                         |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar1.png" class="media" title="gecos-tec:actualizar1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar2.png" class="media" title="gecos-tec:actualizar2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar3.png" class="media" title="gecos-tec:actualizar3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Actualice la lista de paquetes con `sudo apt-get update`.                                                                                                                                                                                                                                       | Paso 2: La lista de paquetes queda actualizada.                                                                                                                                                                                                                                                         | Paso 3: Actualice los paquetes instalados con `sudo apt-get upgrade`. Este paso requiere confirmación.                                                                                                                                                                                                  |

Actualización a una versión superior
------------------------------------

Para realizar una **actualización a una versión superior** debe utilizar el comando `sudo apt-get dist-upgrade`. Antes es conveniente actualizar la lista de paquetes disponibles con `sudo apt-get update`.

Esta opción puede instalar o desinstalar paquetes que sean dependencias de otros.

|                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                         |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar1.png" class="media" title="gecos-tec:actualizar1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar2.png" class="media" title="gecos-tec:actualizar2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar4.png" class="media" title="gecos-tec:actualizar4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/actualizar4.png" class="mediacenter" width="280" /></a> |
| Paso 1: Actualice la lista de paquetes con `sudo apt-get update`.                                                                                                                                                                                                                                       | Paso 2: La lista de paquetes queda actualizada.                                                                                                                                                                                                                                                         | Paso 3: Actualice el sistema completo con `sudo apt-get dist-upgrade`. Este paso requiere confirmación.                                                                                                                                                                                                 |

Solución de problemas
---------------------

Si tras la actualización hay algo que se ha desconfigurado o no funciona del todo bien, por ejemplo la pantalla, la red, el rendimiento o el sonido, consulte la sección «<a href="./v2-solucion_de_problemas" class="wikilink1" title="solucion_de_problemas">Solución de problemas</a>». También contiene una lista de comandos que pueden serle útiles para diagnóstico de problemas.

Solución de problemas
=====================

Durante el uso del sistema se le puede presentar algún problema, bien relacionado con la pantalla, redes, el rendimiento del equipo, sonido u otros. A continuación se describen posibles **soluciones a los problemas** más frecuentes y unas nociones sobre comandos y herramientas de diagnóstico que le serán útiles en estas tareas.

Problemas de pantalla
---------------------

Los **problemas de pantalla** pueden estar relacionados con los drivers, la resolución y la aceleración.

### Drivers

Lo más importante y lo que soluciona la mayor parte de los problemas gráficos es instalar el **driver** apropiado para su tarjeta gráfica. Si el sistema no lo ha encontrado e instalado automáticamente, aún puede utilizar **Jockey**, un instalador de controladores adicionales.

Desde el menú «Preferencias» puede acceder a «Controladores adicionales». Tras una búsqueda automática, el programa le indicará si ha encontrado drivers que puedan servirle a su sistema.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-jockey1.png" class="media" title="problemas-jockey1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-jockey1.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-jockey2.png" class="media" title="problemas-jockey2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-jockey2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Abra «Controladores adicionales»<br />
en el menú «Preferencias».</td>
<td>Paso 2: Si hay alguno disponible<br />
escoja el adecuado para su tarjeta.</td>
</tr>
</tbody>
</table>

Si esto tampoco arregla el problema, lo más conveniente es conocer el modelo exacto de su tarjeta gráfica, para ello puede usar el comando `lspci`. Entre los dispositivos que aparecen listados, mire las entradas que comienzan por «VGA». Con esto podrá buscar una solución específica para su tarjeta.

### Aceleración

Para saber si la **aceleración** gráfica está activada, utilice el comando `glxinfo` (si no está instalado, haga `sudo apt-get install mesa-utils`). Escriba `glxinfo | grep rendering` para mostrar la parte relevante, si aparece `direct rendering: Yes` significa que está activada la aceleración.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-glxinfo.png" class="media" title="problemas-glxinfo.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-glxinfo.png" class="media" width="300" /></a></td>
</tr>
<tr class="even">
<td>Tras instalar <code>mesa-utils</code>, al ejecutar el<br />
comando <code>glxinfo</code> indicará si hay aceleración.</td>
</tr>
</tbody>
</table>

Si no está activada, puede haber un problema con los drivers de la tarjeta gráfica.

### Resolución

Puede modificar la **resolución** de pantalla y la tasa de refresco desde el menú «Preferencias» en «Ajustes de monitor».

|                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                          |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-monitor1.png" class="media" title="problemas-monitor1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-monitor1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-monitor2.png" class="media" title="problemas-monitor2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-monitor2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-xrandr.png" class="media" title="problemas-xrandr.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-xrandr.png" class="mediacenter" width="280" /></a> |
| Paso 1: Vaya a «Ajustes de monitor» en el menú «Preferencias».                                                                                                                                                                                                                                 | Paso 2: Elija la resolución y la tasa de refresco en el desplegable.                                                                                                                                                                                                                           | Otra opción es usar el comando `xrandr`.                                                                                                                                                                                                                                                 |

También es posible hacerlo con el comando `xrandr` desde la consola. Para ello debe indicar el monitor afectado y la nueva resolución, por ejemplo: `xrandr --output default --mode 1024x768`.

Problemas de red
----------------

Entre los **problemas de red** más comunes está el que no funcione la conexión ethernet o wifi, que puede estar causado porque el sistema no haya reconocido la tarjeta o que no esté bien configurada. También a veces aún existiendo una conexión establecida, pueden no funcionar las páginas web, el correo, etc. A continuación se explican algunas nociones para diagnóstico de red y configuración de redes.

### Drivers

Para conocer el modelo de su tarjeta de red o wifi, puede usar el comando `lspci`. Mostrará todos los dispositivos conectados a ese bus, mire las entradas que comienzan por «Network» y «Ethernet».

A veces no existe **driver** en Linux para ciertas tarjetas inalámbricas. En estos casos se puede intentar instalar el driver `.inf` con la opción «Controladores para redes inalámbricas de Windows» del menú «Preferencias».

|                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                       |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-ndis1.png" class="media" title="problemas-ndis1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-ndis1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-ndis2.png" class="media" title="problemas-ndis2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-ndis2.png" class="mediacenter" width="280" /></a> |
| Paso 1: Presione «Instalar controlador nuevo».                                                                                                                                                                                                                                        | Paso 2: Escoja el fichero `.inf` e instálelo.                                                                                                                                                                                                                                         |

Con este procedimiento la tarjeta ya debería ser reconocida por el sistema.

### Comando ifconfig

El **comando `ifconfig`** muestra las interfaces de red disponibles. Las de tipo ethernet (cableadas) tienen el prefijo `eth` y las wifi (inalámbricas) el prefijo `wlan`. Para que una interfaz de red tenga conexión, debe tener asignada una dirección IP. Si el comando ifconfig no muestra dirección IP alguna, deberá configurarlo.

Si en su red esto debe hacerse a mano, vaya a «Preferencias» y «Conexiones de red». En la pestaña «Ajustes de IPv4» podrá escoger el método «Manual» y rellenar los campos «Dirección IP» y «Servidores de DNS».

Si en su red se asignan las direcciones IP de manera automática, escoja «Automático (DHCP)».

|                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-red1.png" class="media" title="problemas-red1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-red1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-red2.png" class="media" title="problemas-red2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-red2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-red3.png" class="media" title="problemas-red3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-red3.png" class="mediacenter" width="280" /></a> |
| Conexiones de red.                                                                                                                                                                                                                                                                 | Conexión configurada en modo manual. Debe rellenar la dirección IP y los DNS.                                                                                                                                                                                                      | Modo automático por DHCP, no requiere introducir dirección IP o DNS.                                                                                                                                                                                                               |

Una vez hecho esto con los datos correctos, su equipo debería tener conexión.

### Comando ping

El **comando `ping`** sirve para comprobar si un equipo de la red local o de Internet responde. Si el destinatario es un *host* que se presupone que está siempre disponible, puede servir para comprobar si la conexión funciona, por ejemplo: `ping www.wikipedia.org`

Deberían ir apareciendo líneas indicando los milisegundos que tarda en llegar la señal. Basta dejar funcionando el comando unos segundos para ver este proceso y terminarlo con la combinación de teclas `Ctrl-C`. El resumen final debería indicar que se han perdido el 0% de los paquetes (0% packet loss) o un porcentaje muy bajo, ya que si es medio o alto significará que la conexión no es estable.

Problemas de rendimiento
------------------------

Los **problemas de rendimiento** pueden estar relacionados con algún proceso que esté consumiendo demasiados ciclos de CPU, memoria o que se haya quedado bloqueado. Puede bajarle la prioridad para que no afecte a los demás procesos o también detenerlo, finalizarlo o matarlo.

Estas operaciones las puede realizar con la interfaz gráfica del «Administrador de tareas» o «Monitor del sistema». También es posible mediante consola, con el comando `kill` o `top`.

### Administrador de tareas o Monitor del sistema

Con el **Administrador de tareas o Monitor del sistema** puede controlar los procesos del sistema de forma gráfica.

|                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                            |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-rendimiento1.png" class="media" title="problemas-rendimiento1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-rendimiento1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-rendimiento2.png" class="media" title="problemas-rendimiento2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-rendimiento2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-rendimiento3.png" class="media" title="problemas-rendimiento3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-rendimiento3.png" class="mediacenter" width="280" /></a> |
| Paso 1: En el menú de aplicaciones, en «Herramientas del sistema», se encuentra el «Administrador de tareas».                                                                                                                                                                                              | Paso 2: Mostrará información sobre las aplicaciones (procesos) abiertos ahora mismo. Haciendo clic derecho puede detener, continuar, finalizar, matar y cambiar la prioridad.                                                                                                                              | Paso 3: Los niveles de prioridad son -10 (la más alta), -5, 0, 5 y 10 (la más baja).                                                                                                                                                                                                                       |

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-monitordelsistema2.png" class="media" title="cinnamon-monitordelsistema2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-monitordelsistema2.png" title="Monitor del sistema" alt="Monitor del sistema" class="mediaright" width="300" /></a> A continuación se explica qué significa cada opción:

-   **Detener:** para la ejecución del proceso (reanúdelo con la opción «Continuar»).

-   **Continuar:** reanuda la ejecución de un proceso detenido con anterioridad.

-   **Finalizar:** intenta cerrar el proceso de forma ordenada y liberando recursos.

-   **Matar:** cierra el proceso de manera inmediata.

-   **Cambiar la prioridad:** modifica la prioridad de ejecución del proceso, hay varios niveles: -10 (la más alta), -5, 0, 5 y 10 (la más baja).

En el caso del «Monitor del sistema» las opciones son iguales.

### Comando kill

El **comando `kill`** sirve para enviar señales a procesos, entre ellas la señal de terminación o salida. Las formas más frecuentes de utilizar este comando son las siguientes (suponiendo que el ID del proceso es 1234):

-   `kill 1234`: manda la señal de terminación al proceso, y éste la captura pudiendo obedecer o no. Permite que el proceso libere recursos y termine de forma ordenada.

-   `kill -9 1234`: manda la señal de terminación inmediata al proceso, que no puede ser ignorada.

El ID del proceso puede averiguarlo con el comando `top` o con `ps ax | grep nombredeprograma`. Con la orden `killall nombredeprograma` o `killall -9 nombredeprograma` no necesitará el ID.

### Comando top

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-top.png" class="media" title="cinnamon-top.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-top.png" class="mediaright" width="300" /></a> El **comando `top`** muestra los procesos en ejecución, su consumo de procesador y memoria, el usuario que lo lanzó, su ID y otros datos de interés.

Una vez dentro de `top` si presiona las siguientes teclas podrá realizar algunas funciones:

-   `Tecla u`: filtrar por usuario, solo los procesos que haya lanzado el usuario que escriba saldrán en pantalla.

-   `Tecla k`: termina el proceso con el ID que se le indique.

### Cambiar de tty

Si el sistema se ha vuelto inestable y el escritorio gráfico no responde, puede intentar cambiar a modo consola abriendo una `tty`. Esto se hace con la combinación de teclas `Ctrl-Alt-F1` (desde F1 hasta F6) y podrá introducir comandos para cerrar los procesos que estén provocando los problemas. Si en algún momento quiere volver al escritorio gráfico, use `Ctrl-Alt-F7`.

Problemas de sonido
-------------------

No suelen producirse muchos **problemas de sonido**, ya que la mayoría de las tarjetas de sonido son configuradas automáticamente durante la instalación. Si no es así, puede conocer el modelo exacto de su tarjeta con el comando `lspci`, en las entradas que comienzan por «Audio». Con esto podrá buscar una solución específica para su tarjeta.

Si el volumen es demasiado bajo o alto, o está descompensado el estéreo, puede configurarlo sencillamente. También si dispone de varias tarjetas de sonido, puede escoger en cada momento cuál usar.

### Volumen y estéreo

En el panel inferior dispone de un control de **volumen** con el que puede subir o bajar el volumen y también silenciarlo completamente. En «Configuración del sonido» puede acceder a más opciones, como el balance del **estéreo**.

|                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                             |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-sonido1.png" class="media" title="problemas-sonido1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-sonido1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-sonido2.png" class="media" title="problemas-sonido2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-sonido2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-sonido3.png" class="media" title="problemas-sonido3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-sonido3.png" class="mediacenter" width="280" /></a> |
| Control de volumen al 100%. En «Configuración del sonido» hay más opciones.                                                                                                                                                                                                                 | Puede balancear la salida de sonido para ajustar el estéreo.                                                                                                                                                                                                                                | Aquí puede comprobar las distintas salidas a izquierda y derecha.                                                                                                                                                                                                                           |

### Selección de tarjeta

Si dispone de **varias tarjetas** de sonido, por ejemplo una interna o integrada y una externa USB, puede seleccionar cuál usar en cada momento desde la opción «Dispositivo de salida» del menú de sonido.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-sonido4.png" class="media" title="problemas-sonido4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/problemas-sonido4.png" class="media" width="280" /></a></td>
</tr>
<tr class="even">
<td>Selección del «Dispositivo de salida». En<br />
este caso sólo hay una opción disponible.</td>
</tr>
</tbody>
</table>

Comandos para diagnóstico
-------------------------

Entre los **comandos para diagnóstico** que le pueden resultar útiles a la hora de resolver problemas, se encuentran los siguientes:

|Comando|Llamada|Resultado|
|-------|-------|---------|
|**addgroup**|`addgroup migrupo`|Crea el grupo de usuarios `migrupo`.|
|**adduser**|`adduser juan`|Crea el usuario `juan` con la contraseña y los datos que indique al asistente. Para borrar un usuario utilice el comando `deluser`.|
|**apt-add-repository**|`apt-add-repository 'deb http://myserver/path/to/repo stable myrepo' `|Añade el repositorio adicional indicado en la URL. Vea más información en «<a href="./v2-instalar_aplicaciones" class="wikilink1" title="instalar_aplicaciones">Instalación de aplicaciones</a>».|
|**apt-cache**|`apt-cache search 7z`|Busca todos los paquetes de software disponibles para ser instalados que tengan relación con el término indicado, en este caso el formato de compresión `7z`.|
|**apt-get**|`apt-get install nombredepaquete`|Instala el paquete indicado a partir del repositorio, donde hay un amplio catálogo de software. Puede utilizar la tecla tabulador para autocompletar el nombre del paquete si no lo recuerda. Vea más información en «<a href="./v2-instalar_aplicaciones" class="wikilink1" title="instalar_aplicaciones">Instalación de aplicaciones</a>».|
||`apt-get remove nombredepaquete`|Elimina el paquete indicado. Puede utilizar la tecla tabulador para autocompletar el nombre del paquete si no lo recuerda.|
||`apt-get autoremove`|Elimina las dependencias que ya no sean necesarias y que hayan quedado en el sistema tras las desinstalaciones anteriores.|
||`apt-get update`|Actualiza la lista de paquetes disponibles. Se recomienda hacerlo antes de buscar o instalar paquetes, para que el índice esté al día.|
|**cat**|`cat mitexto.txt`|Muestra el contenido del fichero `mitexto.txt`.|
||`cat -n mitexto.txt`|Muestra el contenido del fichero y numera las líneas.|
|**cd**|`cd directorio1`|Se mueve al directorio indicado. Para conocer en qué directorio se encuentra en cada momento, utilice el comando `pwd`.|
||`cd ..`|Se mueve al directorio superior al actual.|
|**cp**|`cp origen.txt destino.txt`|Copia el fichero `origen.txt` en `destino.txt`. Para mover ficheros utilice el comando `mv`.|
||`cp -R directorio1 directorio2`|Copia el `directorio1` recursivamente (todo su contenido) en `directorio2`.|
|**crontab**|`crontab`|Permite programar la ejecución de tareas (por ejemplo scripts) a ciertas horas y días.|
||`crontab -l`|Muestra las tareas programadas.|
||`crontab -e`|Edita las tareas programadas. Su edición es como la de un fichero de texto.|
|**date**|`date`|Muestra la fecha y hora del sistema.|
|**deluser**|`deluser usuario`|Elimina a `usuario`. Se puede incluir la opción `–remove-home` para eliminar su directorio home. Para crear un usuario utilice el comando `adduser`.|
|**df**|`df`|Muestra el espacio en uso de los distintos sistemas de almacenamiento.|
||`df -h`|Las cantidades aparecen en formato legible por humanos (K, M, G).|
|**du**|`du`|Muestra cuánto ocupa cada fichero y directorio de la ruta actual.|
||`du -h`|Las cantidades aparecen en formato legible por humanos (K, M, G).|
|**file**|`file mifichero`|Determina el formato del fichero indicado.|
|**free**|`free`|Indica la cantidad de memoria en uso y libre.|
||`free -m`|Muestra la cantidad en megabytes. Otras posibilidades son bytes `-b`, kilobytes `-k` y gigabytes `-g`.|
|**gdebi**|`gdebi nombredelpaquete.deb`|Instala el paquete `.deb` indicado. Vea más información en «<a href="./v2-instalar_aplicaciones" class="wikilink1" title="instalar_aplicaciones">Instalación de aplicaciones</a>».|
|**gnome-screenshot**|`gnome-screenshot -i`|Captura la pantalla con diversas opciones (completa, ventana, zona seleccionada) que se pueden elegir gráficamente.|
|**grep**|`grep patrón milog.log`|Muestra las líneas coincidentes del fichero `milog.log` con el patrón que se le pase. El patrón puede ser texto plano o una expresión regular.|
|**groups**|`groups juan`|Muestra los grupos a los que pertenece el usuario `juan`.|
|**gunzip**|`gunzip comprimido.gz`|Descomprime el fichero `comprimido.gz`. Para comprimir utilice el comando `gzip`.|
|**gzip**|`gzip fichero`|Comprime un fichero. Para comprimir un directorio, use el comando `tar`. Para descomprimir utilice el comando `gunzip`.|
|**head**|`head milog.log`|Muestra las primeras 10 líneas del fichero `milog.log`. Si quiere un número diferente de líneas, debe usar la opción `-n` indicando a continuación el número de líneas.|
|**ifconfig**|`ifconfig`|Muestra información sobre las interfaces de red presentes. Con la opción `-a` se indican incluso las que estén desactivadas.|
|**kill**|`kill 1234`|Manda la señal de salida (exit) al proceso de ID 1234.|
||`kill -9 1234`|Termina el proceso de ID 1234 directamente.|
|**killall**|`killall firefox`|Manda la señal de salida (exit) a la aplicación `firefox`.|
||`killall -9 firefox`|Termina la aplicación directamente.|
|**last**|`last`|Muestra los últimos usuarios que se han logueado en el sistema.|
|**ls**|`ls`|Muesta el contenido del directorio actual.|
||`ls -alh`|Muestra el contenido del directorio actual, incluyendo ficheros ocultos (`-a`), en formato lista (`-l`) y con el tamaño de cada elemento en cantidades legibles por humanos (`-h`).|
|**lspci**|`lspci`|Lista todos los dispositivos PCI.|
|**lsusb**|`lsusb`|Lista todos los dispositivos USB.|
|**man**|`man`|Muestra la ayuda de cualquier comando.|
||`man ls`|Muestra la ayuda del comando `ls`.|
|**md5sum**|`md5sum imagen.iso`|Calcula el *hash* MD5 del fichero `imagen.iso`.|
||`md5sum -c md5sums.txt`|Compara los *hashes* MD5 de los ficheros indicados en `md5sums.txt` con los de los ficheros del directorio.|
|**mv**|`mv origen.txt destino.txt`|Mueve el fichero `origen.txt` a `destino.txt`. El efecto es que queda renombrado. Para copiar ficheros utilice el comando `cp`.|
|**nano**|`nano mitexto.txt`|Permite el editar el fichero `mitexto.txt`. Una vez dentro puede desplazarse a través del texto con las teclas del cursor. Las acciones más frecuentes aparecen descritas en la parte inferior de la pantalla, siendo `^` la tecla `Ctrl`. De modo que puede guardar los cambios con `^O`, buscar una cadena dentro del texto con `^W` y salir con `^X`. La ayuda se muestra con `^G`.|
|**netstat**|`netstat`|Muestra conexiones de red, interfaces `-i`, estadísticas de red `-s`, tablas de enrutamiento `-r` y más.|
|**ntpdate**|`sudo ntpdate -s pool.ntp.org`|Sincroniza la hora con la del servidor NTP.|
|**passwd**|`passwd usuario`|Modifica la contraseña de `usuario`.|
|**ping**|`ping www.google.es`|Hace ping a la dirección indicada hasta que presione `Ctrl C`. Es útil para saber si tiene acceso a Internet durante sus pruebas de red.|
|**ps**|`ps`|Muestra el árbol de procesos.|
|**pwd**|`pwd`|Muestra el directorio en el que se encuentre actualmente.|
|**python-dialog**|`python-dialog`|Crea interfaces gráficas sencillas para aplicaciones de modo consola. Consulte su <a href="https://pypi.python.org/pypi/pythondialog" class="urlextern" title="https://pypi.python.org/pypi/pythondialog">documentación</a> para más detalles.|
|**reboot**|`reboot`|Reinicia el sistema.|
|**rm**|`rm mifichero.txt`|Elimina el fichero `mifichero.txt`. Para eliminar directorios y su contenido debe usar la opción recursiva `-R`. Tenga cuidado con este comando ya que lo que sea borrado no podrá recuperarse.|
|**scrot**|`scrot -d 5 captura.png`|Captura la pantalla cuando pasen 5 segundos. Con la opción `-c` muestra una cuenta atrás.|
|**shutdown**|`shutdown -h now`|Apaga el equipo de forma segura.|
|**sort**|`sort milista.txt`|Ordena las líneas de un fichero de texto o la salida de otro comando. El orden por defecto es el alfabético pero hay más opciones, por ejemplo con `-r` se invierte.|
|**ssh**|`ssh usuario@maquinaremota`|Se conecta a la máquina remota con el nombre de usuario indicado. Una vez dentro, puede ejecutar comandos como si de la consola local se tratase. Para salir, escriba `exit`.|
|**tail**|`tail milog.log`|Muestra las últimas 10 líneas del fichero `milog.log`. Si quiere un número diferente de líneas, debe usar la opción `-n`.|
|**tar**|`tar`|Empaqueta y desempaqueta ficheros, con la posibilidad de compresión y descompresión.|
||`tar -czvf img.tar.gz Imágenes/`|Empaqueta el directorio `Imágenes/` en `img.tar.gz` con compresión gzip.|
||`tar -xvf img.tar.gz`|Desempaqueta y descomprime `img.tar.gz`.|
|**time**|`time`|Ejecuta y calcula el tiempo que tarda el comando que le pase como parámetro.|
|**top**|`top`|Muestra los procesos en ejecución. Una vez dentro puede filtrar por usuario. presionando la tecla `u` y ocultar los procesos ociosos o zombies con la tecla `i`.|
|**unzip**|`unzip mizip.zip`|Descomprime el fichero `mizip.zip`. Para comprimir utilice el comando `zip`.|
|**usermod**|`usermod`|Modifica una cuenta de usuario.|
||`usermod -c “Nuevo nombre” -G grupo1 grupo2 usuario`|Modifica el nombre y los grupos a los que pertenece `usuario`.|
|**vim**|`vim mitexto.txt`|Permite editar el fichero `mitexto.txt`. Una vez dentro puede desplazarse a través del texto con las teclas del cursor. Cuando vaya a comenzar a editar por primera vez o después de ejecutar un comando, debe pulsar la tecla `Insertar`. Para ejecutar un comando debe presionar antes `Escape` para salir del modo escritura y luego, para guardar los cambios teclear `:w`, para guardar y salir `:x`, para salir sin haber hecho cambios `:q` y para salir descartando los cambios `:q!`. Con `:h` aparece la ayuda.|
|**wget**|`wget`|Descarga un recurso que se encuentre en una URL.|
||`wget -c http://.../linux.iso`|Permite reanudar la descarga si se cortó anteriormente. Muy útil para ficheros grandes.|
|**who**|`who`|Muestra quien está logueado en el sistema.|
||`who -b`|Muestra la fecha y hora del arranque del sistema.|
|**zenity**|`zenity`|Crea diálogos sencillos para interactuar de forma gráfica con el usuario. Existen multitud de posibilidades, como calendario, formularios, selección de archivos, contraseña, progreso y más. Consulte su <a href="https://help.gnome.org/users/zenity/stable/index.html.es" class="urlextern" title="https://help.gnome.org/users/zenity/stable/index.html.es">documentación</a> para más detalles.|
|**zip**|`zip mizip.zip fichero1 fichero2`|Comprime en formato zip los ficheros que se le indiquen. Para descomprimir utilice `unzip`.|
||`zip mizip.zip -r directorio1`|Comprime un directorio recursivamente.|

Si necesita ayuda adicional sobre estos comandos, use `man` para acceder al manual. Por ejemplo, para mostrar la ayuda del comando `usermod` escriba `man usermod`.

Es posible que para ejecutar algunos comandos necesite privilegios de superusuario. Para ello, anteponga la orden `sudo` e introduzca su contraseña.

Otros
-----

Si necesita ayuda para la **solución de otros problemas**, puede utilizar los <a href="http://www.guadalinex.org/participa/foros" class="urlextern" title="http://www.guadalinex.org/participa/foros">foros</a>.


