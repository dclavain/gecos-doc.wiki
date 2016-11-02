Manual de Guadalinex v9
=======================

Esta es la **documentación de Guadalinex v9**. Aquí podrá aprender **qué es** y **para qué sirve** este software, cómo **probarlo e instalarlo** en su equipo, su **manejo** a nivel de usuario y a nivel técnico, las diversas **aplicaciones incluidas** y cómo instalar otras nuevas, la configuración de herramientas de **accesibilidad** y también la **solución de problemas** que puedan surgirle durante su uso.

¿Qué es Guadalinex?
-------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex_logo.png" class="media" title="guadalinex_logo.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex_logo.png" class="mediaright" width="200" /></a> **Guadalinex** es un **sistema operativo** y un conjunto de aplicaciones que hacen su ordenador más **útil, potente y seguro**. Está basado en **software libre**, por lo que puede usarlo, compartirlo, modificarlo como desee y adaptarlo a sus necesidades. Guadalinex es un proyecto impulsado por la **Junta de Andalucía**.

Requisitos
----------

Existen **dos versiones de Guadalinex** disponibles, una **ligera** o **Lite** para equipos con prestaciones reducidas y una **completa** o **Integral** para equipos más potentes. La diferencia entre ambas es el entorno de escritorio utilizado (LXDE para la versión Lite y Cinnamon para la Integral) y el número de aplicaciones que vienen instaladas de serie. No obstante, con posterioridad podrá <a href="#instalaci%C3%B3n-de-aplicaciones" class="wikilink1" title="manual_guadalinex_v9_completo ↵">instalar o desinstalar las aplicaciones</a> que desee.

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

¿Cómo conseguir Guadalinex?
---------------------------

<a href="http://www.guadalinex.org/mas-programas/descargas/cds-de-instalacion/ultima-version" class="urlextern" title="http://www.guadalinex.org/mas-programas/descargas/cds-de-instalacion/ultima-version">Descargar Guadalinex v9</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/quebrantahuesos.png" class="media" title="quebrantahuesos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/quebrantahuesos.png" title="Mascota de Guadalinex v9" alt="Mascota de Guadalinex v9" class="medialeft" width="100" /></a> **Guadalinex se encuentra disponible gratuitamente para ser descargado.** En la <a href="http://www.guadalinex.org/mas-programas/descargas/cds-de-instalacion/ultima-version" class="urlextern" title="http://www.guadalinex.org/mas-programas/descargas/cds-de-instalacion/ultima-version">dirección de descarga</a> encontrará los archivos necesarios para la instalación.

El más importante es el fichero `.iso` que contiene el sistema operativo y las aplicaciones. Se puede <a href="./v2-grabar_en_un_soporte#opci%C3%B3n-1-grabaci%C3%B3n-en-un-dvd" class="wikilink1" title="grabar_en_un_soporte">grabar en un DVD</a> o en una <a href="./v2-grabar_en_un_soporte#opci%C3%B3n-2-grabaci%C3%B3n-en-una-memoria-usb" class="wikilink1" title="grabar_en_un_soporte">memoria USB</a> y puede instalarlo en tantos ordenadores como desee.

Con la suma de verificación `MD5SUM` podrá comprobar que la descarga ha sido correcta.

### Comprobación de la suma de verificación

Antes de grabar el fichero `.iso` descargado, es recomendable **comprobar que la suma de verificación** (o *hash* <a href="http://en.wikipedia.org/wiki/es:MD5" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/es:MD5">MD5</a>) coincide con la proporcionada en la página de descarga. Esto sirve para verificar que el archivo se ha bajado correctamente.

Si se encuentra en Windows, puede utilizar el programa <a href="http://sourceforge.net/projects/md5summer/" class="urlextern" title="http://sourceforge.net/projects/md5summer/">MD5summer</a> (<a href="http://sourceforge.net/projects/md5summer/files/md5summer/md5summer%20v1.2.0.05/md5v12005.zip/download" class="urlextern" title="http://sourceforge.net/projects/md5summer/files/md5summer/md5summer%20v1.2.0.05/md5v12005.zip/download">enlace directo</a>). Este software no requiere instalación, simplemente descárguelo y ejecútelo. Con el menú del programa, busque el directorio donde se encuentra el fichero `.iso`, elija «Create sums», seleccione el fichero con el botón «Add» y haga clic en «OK». El *hash* aparecerá en unos segundos y podrá verificar si coincide con el proporcionado.

Si se encuentra en GNU/Linux, desde la consola vaya al directorio donde tenga el fichero `.iso` y ejecute el siguiente comando: `md5sum nombre-del-fichero.iso`. Compruebe que el *hash* que se muestra coincide con el proporcionado.

En caso de que la suma de verificación no coincida, deberá volver a bajar el fichero `.iso` ya que probablemente hubo un error en la descarga.

Grabación en un DVD o memoria USB
=================================

**Antes de probar o instalar el sistema** en su equipo, necesita **grabar** en un <a href="#opci%C3%B3n-1-grabaci%C3%B3n-en-un-dvd" class="wikilink1" title="manual_guadalinex_v9_completo ↵">DVD</a> o <a href="#opci%C3%B3n-2-grabaci%C3%B3n-en-una-memoria-usb" class="wikilink1" title="manual_guadalinex_v9_completo ↵">memoria USB</a> el fichero `.iso` que ha descargado. No sirve arrastrar directamente el fichero al dispositivo, debe grabarlo de un modo especial que a continuación se detalla. Escoja una de las opciones siguientes y siga los pasos.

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

Para averiguar si su ordenador tiene la capacidad de arrancar desde USB, deberá entrar en la BIOS (explicado en la sección «<a href="#opci%C3%B3n-1-grabaci%C3%B3n-en-un-dvd" class="wikilink1" title="manual_guadalinex_v9_completo ↵">¿Cómo arrancar desde DVD?</a>»). Si en las opciones de arranque aparece USB, es que su ordenador puede hacerlo. Dele prioridad en la lista al puerto USB y deje la unidad de DVD y disco duro más abajo. Cuando haya acabado de instalar el sistema operativo, si lo desea debería volver a entrar en la BIOS para dejar la secuencia de arranque como estaba.

**¿Cómo arrancar por USB?**

Una vez haya activado el arranque por USB en el paso anterior y disponga de la memoria USB creada, insértela en el puerto USB y reinicie el ordenador. En unos instantes debería aparecer un menú con las opciones «**Probar**» e «**Instalar**». Escoja la que prefiera.

Probar Guadalinex sin instalarlo
================================

Puede **probar Guadalinex** en su equipo **sin necesidad de instalarlo** y **sin riesgo** alguno. Esto puede servirle para comprobar que Guadalinex es compatible con su ordenador o simplemente para descubrir cómo es el sistema operativo.

Probar Guadalinex no hará ningún cambio en su equipo, ya que funciona desde el DVD o la memoria USB.

Inserte el <a href="./v2-grabar_en_un_soporte" class="wikilink1" title="grabar_en_un_soporte">DVD o la memoria USB</a> de Guadalinex en su ordenador y reinicie. Su ordenador arrancará utilizando Guadalinex en vez del sistema operativo que tenga en su disco duro. En breve verá un menú con las opciones «**Probar Guadalinex**» e «**Instalar Guadalinex**». Escoja la opción «Probar Guadalinex» y en unos momentos se iniciará, mostrando el escritorio.

Si tras probar Guadalinex le ha gustado y quiere instalarlo en su equipo, en el escritorio dispone de un icono para lanzar la <a href="./v2-guadalinex-instalar" class="wikilink1" title="guadalinex:instalar">instalación</a>.

Versión Lite
------------

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-lite1.png" class="media" title="guadalinex:probar-guadalinex-lite1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-lite1.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-lite2.png" class="media" title="guadalinex:probar-guadalinex-lite2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-lite2.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-lite3.png" class="media" title="guadalinex:probar-guadalinex-lite3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-lite3.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Escoja la opción «Probar Guadalinex».</td>
<td>Paso 2: En unos momentos aparecerá el<br />
<a href="./v2-desktops-lite" class="wikilink1" title="desktops:lite">escritorio Lite</a>.</td>
<td>Paso 3: Haga pruebas, abra aplicaciones, explore los menús, etc.</td>
</tr>
</tbody>
</table>

Versión Integral
----------------

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-integral1.png" class="media" title="guadalinex:probar-guadalinex-integral1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-integral1.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-integral2.png" class="media" title="guadalinex:probar-guadalinex-integral2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-integral2.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-integral3.png" class="media" title="guadalinex:probar-guadalinex-integral3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-integral3.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Escoja la opción «Probar Guadalinex».</td>
<td>Paso 2: En unos momentos aparecerá el<br />
<a href="./v2-desktops-integral" class="wikilink1" title="desktops:integral">escritorio Integral</a>.</td>
<td>Paso 3: Haga pruebas, abra aplicaciones, explore los menús, etc.</td>
</tr>
</tbody>
</table>

Instalación de Guadalinex
=========================

La **instalación de Guadalinex** es sencilla, un asistente le guiará durante todo el proceso. Se le pedirá que ajuste el idioma, franja horaria, distribución de teclado, en que zona del disco duro se instalará y deberá crear un usuario.

Para iniciar el proceso de instalación, inserte el <a href="./v2-grabar_en_un_soporte" class="wikilink1" title="grabar_en_un_soporte">DVD o memoria USB</a> que ha creado y reinicie el equipo. En unos instantes aparecerá el asistente, siga los pasos que se le indiquen.

Si es un portátil, enchúfelo a la corriente para evitar que se quede sin **batería**.

Debe disponer de **suficiente espacio** en el disco duro.

Si quiere descargar **actualizaciones** en la instalación necesitará acceso a Internet.

Cuando haya acabado la instalación, se reiniciará el equipo y aparecerá una pantalla de bienvenida solicitando que introduzca su nombre de usuario y contraseña. Si seleccionó «inicio automático» durante la instalación, se mostrará el escritorio directamente.

Para aprender a manejar el escritorio vaya a la sección «<a href="./v2-guadalinex-indice#manejo-del-escritorio" class="wikilink1" title="guadalinex:indice">Manejo del escritorio</a>».

Versión Lite
------------

Estos son los pasos para **instalar la versión Lite** en su equipo.

|                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite1.png" class="media" title="guadalinex:guadalinex-instalar-lite1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite2.png" class="media" title="guadalinex:guadalinex-instalar-lite2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite3.png" class="media" title="guadalinex:guadalinex-instalar-lite3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Escoja el idioma y presione en «Instalar Guadalinex».                                                                                                                                                                                                                                                                                        | Paso 2: Verificación de que dispone de espacio, corriente e Internet. Puede marcar «Descargar actualizaciones mientras se instala» e «Instalar software de terceros» si lo desea. Ambos paquetes de software podrá instalarlos más adelante.                                                                                                         | Paso 3: Escoja entre «Borrar disco e instalar Guadalinex» (¡cuidado! esto borrará todo lo que haya en el disco duro) o «Más opciones» (lo que sería un particionado personalizado). Explicaremos el particionado personalizado.                                                                                                                      |

A la hora de **particionar** su disco duro, tenga cuidado de **no borrar ninguna partición que contenga datos** que quiera conservar. En el ejemplo, el disco duro se encuentra vacío y se usará todo el espacio. Pero si su disco duro contiene particiones de otros sistemas operativos y los quiere conservar, deberá usar el espacio sin particionar que le quede libre. O si las particiones ya ocupan todo el disco duro, deberá redimensionar alguna partición para abrir un hueco para Guadalinex.

|                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite4.png" class="media" title="guadalinex:guadalinex-instalar-lite4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite4.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite5.png" class="media" title="guadalinex:guadalinex-instalar-lite5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite5.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite6.png" class="media" title="guadalinex:guadalinex-instalar-lite6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite6.png" class="mediacenter" width="280" /></a> |
| Paso 4: En este ejemplo tenemos todo el espacio libre y sin particionar. Creamos una «nueva tabla de particiones» y tres particiones: 1) una primaria ext4 de 3000 MB en `/`, 2) una lógica ext4 de 4500 MB en `/home` y 3) un área de intercambio de 1000 MB. Presionamos en «Instalar ahora».                                                      | Paso 5: Configure la franja horaria y presione en «Continuar».                                                                                                                                                                                                                                                                                       | Paso 6: Elija la distribución de teclado y presione en «Continuar».                                                                                                                                                                                                                                                                                  |

|                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite7.png" class="media" title="guadalinex:guadalinex-instalar-lite7.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite7.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite8.png" class="media" title="guadalinex:guadalinex-instalar-lite8.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite8.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite9.png" class="media" title="guadalinex:guadalinex-instalar-lite9.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite9.png" class="mediacenter" width="280" /></a> |
| Paso 7: Introduzca un nombre de usuario, de equipo y su contraseña. Puede escoger entre iniciar sesión automáticamente o que se le solicite la contraseña. También puede cifrar su carpeta personal. Presione en «Continuar».                                                                                                                        | Paso 8: El sistema se instalará. Mientras se completa el proceso, podrá ver algunas imágenes y explicaciones de las aplicaciones disponibles.                                                                                                                                                                                                        | Paso 9: Pulse en «Reiniciar».                                                                                                                                                                                                                                                                                                                        |

|                                                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                                                                         |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite10.png" class="media" title="guadalinex:guadalinex-instalar-lite10.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite10.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite11.png" class="media" title="guadalinex:guadalinex-instalar-lite11.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite11.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite12.png" class="media" title="guadalinex:guadalinex-instalar-lite12.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/guadalinex-instalar-lite12.png" class="mediacenter" width="280" /></a> |
| Paso 10: Le pedirá que retire el DVD o la memoria USB y pulse la tecla «intro».                                                                                                                                                                                                                                                                         | Paso 11: Una vez haya reiniciado, le pedirá su usuario y contraseña.                                                                                                                                                                                                                                                                                    | Paso 12: Si los introduce correctamente, en breve podrá ver el escritorio LXDE de Guadalinex.                                                                                                                                                                                                                                                           |

Para aprender a manejar este escritorio, vaya a la sección «<a href="./v2-desktops-lite" class="wikilink1" title="desktops:lite">Escritorio Lite</a>».

Versión Integral
----------------

El procedimiento para **instalar la versión Integral** es exactamente el mismo, pero al final del proceso se mostrará el escritorio Cinnamon.

Para aprender a utilizar este escritorio, vaya a la sección «<a href="./v2-desktops-integral" class="wikilink1" title="desktops:integral">Escritorio Integral</a>».

Manejo del escritorio Lite
--------------------------

El **manejo del escritorio Lite** es muy sencillo. Aquí aprenderá a usarlo y a realizar todas las acciones que le ayudarán en su día a día.

### Identificación

Cuando arranque el ordenador y el sistema se inicie, le preguntará su nombre de usuario y contraseña. Estos datos se usan a modo de **identificación** para que solo la persona que los conozca pueda acceder.

|                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-login1.png" class="media" title="desktops:lxde-login1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-login1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-login2.png" class="media" title="desktops:lxde-login2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-login2.png" class="mediacenter" width="280" /></a> |
| Paso 1: Introduzca su nombre de usuario.                                                                                                                                                                                                                                                             | Paso 2: Introduzca su contraseña.                                                                                                                                                                                                                                                                    |

### El escritorio

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-escritorio.png" class="media" title="desktops:lxde-escritorio.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-escritorio.png" class="mediaright" width="300" /></a> El **escritorio Lite**, basado en LXDE, cuenta con los siguientes elementos:

-   El **escritorio** en sí mismo que ocupa la mayor parte de la pantalla.

-   Los **<a href="#iconos-o-lanzadores" class="wikilink1" title="manual_guadalinex_v9_completo ↵">iconos o lanzadores</a>** de aplicaciones.

-   El **panel inferior**, que a su vez se subdivide en:

    -   **Izquierda**: el **<a href="#men%C3%BA" class="wikilink1" title="manual_guadalinex_v9_completo ↵">menú de aplicaciones</a>**, algunos lanzadores de aplicaciones (gestor de archivos, Mozilla Firefox, envío de errores, control de ventanas) y el navegador para 4 escritorios.

    -   **Centro**: la **barra de tareas**, donde se acumulan las aplicaciones abiertas.

    -   **Derecha**: algunos **<a href="#applets" class="wikilink1" title="manual_guadalinex_v9_completo ↵">iconos de aplicaciones</a>** (monitor del sistema, red), el reloj, bloqueo de pantalla y el botón de <a href="#apagado" class="wikilink1" title="manual_guadalinex_v9_completo ↵">salir</a>.

|                                                                                                                                                                                                                                                                                                                     |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-escritorio2.png" class="media" title="desktops:lxde-escritorio2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-escritorio2.png" class="mediacenter" width="850" /></a> |
| Panel inferior del escritorio, con menú, lanzadores, navegador de escritorios, barra de tareas y *applets*.                                                                                                                                                                                                         |

Todo ello es **altamente configurable**, desde el fondo de escritorio, los temas de las ventanas, los iconos, las características del panel inferior (tamaño, alineación, bordes) como los *applets* que lo componen. Incluso puede añadir otros paneles en otras zonas de la pantalla (arriba, izquierda o derecha).

### Atajos de teclado

Los **atajos de teclado** permiten controlar ciertas funciones a través de la pulsación de teclas. Por defecto algunos atajos ya vienen definidos, pero se pueden configurar y añadir otros nuevos. A continuación se detallan algunos de los atajos de teclado que están disponibles y las funciones que realizan.

| Atajo                  | Función                                       |
|------------------------|-----------------------------------------------|
| **Ctrl-C**             | Copiar                                        |
| **Ctrl-X**             | Cortar                                        |
| **Ctrl-V**             | Pegar                                         |
| **Alt-F4**             | Cerrar la ventana                             |
| **Alt-Tab**            | Rotar por las ventanas abiertas               |
| **Ctrl-Alt-Izquierda** | Cambiar al espacio de trabajo de la izquierda |
| **Ctrl-Alt-Derecha**   | Cambiar al espacio de trabajo de la derecha   |

### Iconos o lanzadores

Los **iconos o lanzadores** permiten abrir aplicaciones rápidamente. Puede crearlos de forma muy sencilla.

|                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador1.png" class="media" title="desktops:lxde-lanzador1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador2.png" class="media" title="desktops:lxde-lanzador2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador3.png" class="media" title="desktops:lxde-lanzador3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Haga clic derecho sobre el escritorio. Escoja «Crear nuevo» y «Shortcut».                                                                                                                                                                                                                             | Paso 2: Introduzca un nombre para el lanzador.                                                                                                                                                                                                                                                                | Paso 3: Indique el comando que se ejecutará al presionar en el lanzador, en este caso `firefox` para abrir el navegador. Puede escoger un icono para hacerlo más atractivo visualmente.                                                                                                                       |

Otra manera de agregar lanzadores al escritorio es directamente desde el menú de aplicaciones.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador4.png" class="media" title="desktops:lxde-lanzador4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador4.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador5.png" class="media" title="desktops:lxde-lanzador5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lanzador5.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Vaya a la entrada del menú donde se<br />
encuentre la aplicación, haga clic derecho<br />
y elija «Agregar al escritorio».</td>
<td>En ambos casos sus lanzadores aparecerán<br />
en el escritorio.</td>
</tr>
</tbody>
</table>

### Menú

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-menu.png" class="media" title="desktops:lxde-menu.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-menu.png" class="mediaright" width="280" /></a> En la parte inferior de la pantalla se encuentra el panel y a la izquierda el **menú principal**. Si pulsa sobre él se desplegará mostrando todas las <a href="./v2-desktops-lxde_aplicaciones" class="wikilink1" title="desktops:lxde_aplicaciones">aplicaciones y componentes incluidos</a>. Se encuentra dividido en:

-   <a href="./v2-desktops-lxde_aplicaciones#accesorios" class="wikilink1" title="desktops:lxde_aplicaciones">Accesorios</a>

-   <a href="./v2-desktops-lxde_aplicaciones#educaci%C3%B3n" class="wikilink1" title="desktops:lxde_aplicaciones">Educación</a>

-   <a href="./v2-desktops-lxde_aplicaciones#gr%C3%A1ficos" class="wikilink1" title="desktops:lxde_aplicaciones">Gráficos</a>

-   <a href="./v2-desktops-lxde_aplicaciones#herramientas-del-sistema" class="wikilink1" title="desktops:lxde_aplicaciones">Herramientas del sistema</a>

-   <a href="./v2-desktops-lxde_aplicaciones#internet" class="wikilink1" title="desktops:lxde_aplicaciones">Internet</a>

-   <a href="./v2-desktops-lxde_aplicaciones#oficina" class="wikilink1" title="desktops:lxde_aplicaciones">Oficina</a>

-   <a href="./v2-desktops-lxde_aplicaciones#preferencias" class="wikilink1" title="desktops:lxde_aplicaciones">Preferencias</a>

-   <a href="./v2-desktops-lxde_aplicaciones#ejecutar" class="wikilink1" title="desktops:lxde_aplicaciones">Ejecutar</a>

-   <a href="./v2-desktops-lxde_aplicaciones#salir" class="wikilink1" title="desktops:lxde_aplicaciones">Salir</a>

Navegue por ellos y descubra todas las aplicaciones disponibles.

### Navegación de carpetas

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos2.png" class="media" title="desktops:lxde-archivos2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos2.png" class="mediaright" width="280" /></a> Con el gestor de archivos **PCManFM** podrá **navegar sus carpetas** y hacer operaciones con sus ficheros. Su directorio personal se encuentra en la ruta `/home/nombredeusuario` (siendo `nombredeusuario` el nombre que escogió durante la instalación). Dentro de este directorio, que se mostrará al abrir el gestor de archivos, existe una estructura de carpetas que puede servirle para organizar sus ficheros, aunque si no le gusta puede modificarla completamente.

-   **Documentos:** para documentos en general, por ejemplo de ofimática.

-   **Imágenes, música y vídeos:** para ficheros multimedia.

-   **Descargas:** aquí se guardarán por defecto los ficheros que baje con el navegador web.

-   **Papelera:** los ficheros que haya borrado desde la última vez que vació la papelera.

-   **Escritorio:** el lugar donde se guardan los iconos y lanzadores.

Los contenidos de las carpetas se pueden explorar con distintas **vistas: iconos, miniaturas, compacta o detallada**. Se puede escoger si mostrar ficheros ocultos o no. Y también en qué orden se muestran, ya sea alfabéticamente, por fecha de modificación, tamaño o tipo.

|                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos4.png" class="media" title="desktops:lxde-archivos4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos4.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos5.png" class="media" title="desktops:lxde-archivos5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos5.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos6.png" class="media" title="desktops:lxde-archivos6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos6.png" class="mediacenter" width="280" /></a> |
| Vista de miniaturas.                                                                                                                                                                                                                                                                                          | Vista compacta.                                                                                                                                                                                                                                                                                               | Vista detallada.                                                                                                                                                                                                                                                                                              |

### Personalización del escritorio

La **personalización del escritorio** cubre tanto el fondo de escritorio como el tema de las ventanas, además de los paneles y *applets* que aparecerán en ellos.

#### Fondos de pantalla

Cada versión del sistema incorpora unos **fondos de pantalla** de temática software libre, pero puede poner cualquier imagen que prefiera como fondo.

|                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-fondo1.png" class="media" title="desktops:lxde-fondo1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-fondo1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-fondo2.png" class="media" title="desktops:lxde-fondo2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-fondo2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-fondo3.png" class="media" title="desktops:lxde-fondo3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-fondo3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Haga clic derecho sobre el escritorio y escoja «Preferencias del escritorio».                                                                                                                                                                                                                | Paso 2: Podrá configurar un tapiz para el fondo, de imagen o color liso. También puede modificar el tipo y tamaño de letra de los iconos.                                                                                                                                                            | Paso 3: Puede escoger uno de los fondos disponibles o cualquier imagen de su disco duro. Cuando haya terminado, cierre la ventana y sus cambios deberán verse.                                                                                                                                       |

En el caso de que el fondo no tenga el tamaño adecuado a la pantalla, se podrá estirar para que ocupe todo, centrarlo o repetirlo en modo mosaico. Puede hacer que el fondo de pantalla sea únicamente un color liso escogiendo la opción «Llenar sólo con el color de fondo».

#### Temas

Los **temas** de escritorio permiten modificar el diseño de las ventanas, los iconos y otros elementos.

|                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas1.png" class="media" title="desktops:lxde-temas1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas2.png" class="media" title="desktops:lxde-temas2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas3.png" class="media" title="desktops:lxde-temas3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas3.png" class="mediacenter" width="280" /></a> |
| Paso 1: En el menú «Preferencias» elija «Personalizar apariencia y comportamiento».                                                                                                                                                                                                                  | Paso 2: Puede escoger el diseño que prefiera de una gran lista de temas disponibles.                                                                                                                                                                                                                 | Paso 3: El esquema de color también es adaptable en la pestaña «Color».                                                                                                                                                                                                                              |

|                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas4.png" class="media" title="desktops:lxde-temas4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas4.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas5.png" class="media" title="desktops:lxde-temas5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas5.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas6.png" class="media" title="desktops:lxde-temas6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas6.png" class="mediacenter" width="280" /></a> |
| Paso 4: En la pestaña «Tema de iconos» elija su diseño.                                                                                                                                                                                                                                              | Paso 5: El «Cursor del ratón» puede cambiarse.                                                                                                                                                                                                                                                       | Paso 6: Las fuentes admiten antialias y optimización.                                                                                                                                                                                                                                                |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas7.png" class="media" title="desktops:lxde-temas7.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-temas7.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 7: Finalmente puede decidir si<br />
mostrar imágenes en los botones y<br />
menús y algunas opciones de sonido.</td>
</tr>
</tbody>
</table>

#### Paneles

Por defecto, el escritorio trae un **panel** en la zona inferior de la pantalla, pero si lo necesita puede añadir más en otros lugares. Las opciones de configuración y diseño de los paneles son muy amplias.

|                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel1.png" class="media" title="desktops:lxde-panel1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel2.png" class="media" title="desktops:lxde-panel2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel3.png" class="media" title="desktops:lxde-panel3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Haciendo clic derecho sobre el panel inferior puede acceder a su configuración, agregar o quitar elementos, configurar la barra de tareas y crear paneles nuevos.                                                                                                                            | Paso 2: Dentro de las opciones de la barra de tareas puede modificar el comportamiento y diseño de ésta.                                                                                                                                                                                             | Paso 3: La configuración del panel permite cambiar su geometría, apariencia, *applets* y más. En cuanto a geometría, su posición, tamaño e iconos.                                                                                                                                                   |

|                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel4.png" class="media" title="desktops:lxde-panel4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel4.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel5.png" class="media" title="desktops:lxde-panel5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel5.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel6.png" class="media" title="desktops:lxde-panel6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-panel6.png" class="mediacenter" width="280" /></a> |
| Paso 4: El fondo y letra del panel son personalizables.                                                                                                                                                                                                                                              | Paso 5: Puede escoger entre un gran número de *applets*.                                                                                                                                                                                                                                             | Paso 6: Por último, si es un usuario avanzado, podrá definir el gestor de archivos y el emulador de terminal, entre otros.                                                                                                                                                                           |

#### Applets

Existe una gran variedad de ***applets*** que puede agregar a su escritorio.

|                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                            |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets1.png" class="media" title="desktops:lxde-applets1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets2.png" class="media" title="desktops:lxde-applets2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets3.png" class="media" title="desktops:lxde-applets3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Haga clic derecho sobre el panel inferior y escoja «Configuración del panel».                                                                                                                                                                                                                      | Paso 2: Vaya a la pestaña «Applets del panel». Ahí podrá ver los *applets* actuales, presione «Añadir» para agregar más, «Quitar» para eliminar alguno o «Editar» para modificar su configuración.                                                                                                         | Paso 3: Al hacer clic en «Añadir» se desplegará una lista con todos los *applets* disponibles (temperatura, teclado, batería, CPU, recursos, red, volumen, escritorios virtuales, reloj y más).                                                                                                            |

|                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                            |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets4.png" class="media" title="desktops:lxde-applets4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets4.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets5.png" class="media" title="desktops:lxde-applets5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets5.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets6.png" class="media" title="desktops:lxde-applets6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-applets6.png" class="mediacenter" width="280" /></a> |
| Paso 4: Por ejemplo escogemos el de «Control de volumen» y queda añadido al panel junto al resto.                                                                                                                                                                                                          | Paso 5: También probamos con un «Monitor de estado de red».                                                                                                                                                                                                                                                | Paso 6: Por último añadimos un «Menú de carpetas» navegable.                                                                                                                                                                                                                                               |

### Apagado

Cuando necesite **apagar** su equipo, para hacerlo correctamente debe ir al menú «Salir» y elegir «Apagar».

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-salir.png" class="media" title="desktops:lxde-salir.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-salir.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-salir2.png" class="media" title="desktops:lxde-salir2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-salir2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Vaya al menú «Salir».</td>
<td>Paso 2: Escoja «Apagar». Su equipo se<br />
apagará en unos segundos.</td>
</tr>
</tbody>
</table>

Manejo del escritorio Integral
------------------------------

El **manejo del escritorio Integral** es sencillo. Aquí aprenderá a usarlo y a realizar todas las acciones que le ayudarán en su día a día.

### Identificación

Cuando arranque el ordenador y el sistema se inicie, le preguntará su nombre de usuario y contraseña. Estos datos se usan a modo de **identificación** para que solo la persona que los conozca pueda acceder.

|                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-login1.png" class="media" title="desktops:cinnamon-login1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-login1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-login2.png" class="media" title="desktops:cinnamon-login2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-login2.png" class="mediacenter" width="280" /></a> |
| Paso 1: Introduzca su nombre de usuario.                                                                                                                                                                                                                                                                         | Paso 2: Introduzca su contraseña.                                                                                                                                                                                                                                                                                |

### El escritorio

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-escritorio.png" class="media" title="desktops:cinnamon-escritorio.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-escritorio.png" class="mediaright" width="300" /></a> El **escritorio Integral**, basado en Cinnamon, cuenta con los siguientes elementos:

-   El **escritorio** en sí mismo que ocupa la mayor parte de la pantalla.

<!-- -->

-   Los **<a href="#iconos-o-lanzadores" class="wikilink1" title="manual_guadalinex_v9_completo ↵">iconos o lanzadores</a>** de aplicaciones.

<!-- -->

-   El **panel inferior**, que a su vez se subdivide en:

    -   **Izquierda**: el **<a href="#men%C3%BA" class="wikilink1" title="manual_guadalinex_v9_completo ↵">menú de aplicaciones</a>**, botón de mostrar/ocultar escritorio y algunos lanzadores de aplicaciones (Mozilla Firefox, Thunderbird, gestor de archivos).

    -   **Centro**: la **barra de tareas**, donde se acumulan las aplicaciones abiertas.

    -   **Derecha**: algunos **<a href="#applets" class="wikilink1" title="manual_guadalinex_v9_completo ↵">iconos de aplicaciones</a>** (notificaciones, idioma, red, volumen, batería y el reloj).

|                                                                                                                                                                                                                                                                                                                                 |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-escritorio2.png" class="media" title="desktops:cinnamon-escritorio2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-escritorio2.png" class="mediacenter" width="850" /></a> |
| Panel inferior del escritorio, con menú, lanzadores, barra de tareas y *applets*.                                                                                                                                                                                                                                               |

Todo ello es **altamente configurable**, desde el fondo de escritorio, los temas de las ventanas, los iconos, las características del panel inferior (tamaño, alineación, bordes) como los *applets* que lo componen.

### Atajos de teclado

Los **atajos de teclado** permiten controlar ciertas funciones a través de la pulsación de teclas. Por defecto algunos atajos ya vienen definidos, pero se pueden configurar y añadir otros nuevos. A continuación se detallan algunos de los atajos de teclado que están disponibles y las funciones que realizan.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-atajos.png" class="media" title="desktops:cinnamon-atajos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-atajos.png" title="Configuración de atajos" alt="Configuración de atajos" class="mediaright" width="300" /></a>

| Atajo                  | Función                                       |
|------------------------|-----------------------------------------------|
| **Ctrl-C**             | Copiar                                        |
| **Ctrl-X**             | Cortar                                        |
| **Ctrl-V**             | Pegar                                         |
| **Ctrl-Alt-Abajo**     | Alternar escala                               |
| **Ctrl-Alt-Arriba**    | Alternar exposición                           |
| **Alt-Tab**            | Rotar por las ventanas abiertas               |
| **Alt-F2**             | Ejecutar diálogo                              |
| **Alt-F5**             | Desmaximizar la ventana                       |
| **Alt-F4**             | Cerrar la ventana                             |
| **Alt-espacio**        | Activar el menú de la ventana                 |
| **Alt-F8**             | Redimensionar la ventana                      |
| **Alt-F7**             | Mover la ventana                              |
| **Ctrl-Alt-Izquierda** | Cambiar al espacio de trabajo de la izquierda |
| **Ctrl-Alt-Derecha**   | Cambiar al espacio de trabajo de la derecha   |
| **Ctrl-Alt-Suprimir**  | Cerrar la sesión                              |
| **Ctrl-Alt-L**         | Bloquear la pantalla                          |
| **Alt-Super-8**        | Encender o apagar el zoom                     |
| **Alt-Super-Igual**    | Acercar                                       |
| **Alt-Super-Menos**    | Alejar                                        |

Para modificar estos atajos o añadir otros nuevos, vaya al menú «Preferencias», «Configuración del sistema» y luego a la sección «Teclado». En la pestaña «Atajos de teclado» podrá hacer los cambios que desee.

### Iconos o lanzadores

Los **iconos o lanzadores** permiten abrir aplicaciones rápidamente. Puede crearlos de forma muy sencilla.

|                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                           |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lanzador1.png" class="media" title="desktops:cinnamon-lanzador1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lanzador1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lanzador2.png" class="media" title="desktops:cinnamon-lanzador2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lanzador2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lanzador3.png" class="media" title="desktops:cinnamon-lanzador3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lanzador3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Haga clic derecho sobre el escritorio. Escoja «Crear un nuevo lanzador aquí».                                                                                                                                                                                                                                     | Paso 2: Rellene los datos para la aplicación que desee vincular al lanzador.                                                                                                                                                                                                                                              | Otra opción es ir al menú de aplicaciones, hacer clic derecho y elegir «Añadir al escritorio».                                                                                                                                                                                                                            |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lanzador4.png" class="media" title="desktops:cinnamon-lanzador4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lanzador4.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>En ambos casos los lanzadores quedarán<br />
agregados al escritorio.</td>
</tr>
</tbody>
</table>

### Menú

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-menu.png" class="media" title="desktops:cinnamon-menu.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-menu.png" class="mediaright" width="300" /></a> En la parte inferior de la pantalla se encuentra el panel y a la izquierda el **menú principal**. Si pulsa sobre él se desplegará mostrando todas las <a href="./v2-desktops-cinnamon_aplicaciones#aplicaciones-y-componentes-incluidos" class="wikilink1" title="desktops:cinnamon_aplicaciones">aplicaciones y componentes incluidos</a>. Se encuentra dividido en:

-   <a href="./v2-desktops-cinnamon_aplicaciones#accesorios" class="wikilink1" title="desktops:cinnamon_aplicaciones">Accesorios</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#juegos" class="wikilink1" title="desktops:cinnamon_aplicaciones">Juegos</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#gr%C3%A1ficos" class="wikilink1" title="desktops:cinnamon_aplicaciones">Gráficos</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#internet" class="wikilink1" title="desktops:cinnamon_aplicaciones">Internet</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#oficina" class="wikilink1" title="desktops:cinnamon_aplicaciones">Oficina</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#sonido-y-v%C3%ADdeo" class="wikilink1" title="desktops:cinnamon_aplicaciones">Sonido y vídeo</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#acceso-universal" class="wikilink1" title="desktops:cinnamon_aplicaciones">Acceso universal</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#wine" class="wikilink1" title="desktops:cinnamon_aplicaciones">Wine</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#preferencias" class="wikilink1" title="desktops:cinnamon_aplicaciones">Preferencias</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#administraci%C3%B3n" class="wikilink1" title="desktops:cinnamon_aplicaciones">Administración</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#lugares" class="wikilink1" title="desktops:cinnamon_aplicaciones">Lugares</a>

-   <a href="./v2-desktops-cinnamon_aplicaciones#archivos-recientes" class="wikilink1" title="desktops:cinnamon_aplicaciones">Archivos recientes</a>

Navegue por ellos y descubra todas las aplicaciones disponibles. En la parte superior hay una **caja de búsqueda** donde puede teclear el nombre del programa que busque, si no recuerda en qué submenú se encuentra.

Finalmente en la izquierda hay un **menú flotante** con accesos a Mozilla Firefox, el gestor de archivos, Mozilla Thunderbird, bloquear pantalla, cerrar sesión y salir.

### Navegación de carpetas

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos.png" class="media" title="desktops:cinnamon-archivos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos.png" class="mediaright" width="280" /></a> Con el gestor de archivos **Nemo** podrá **navegar sus carpetas** y hacer operaciones con sus ficheros. Su directorio personal se encuentra en la ruta `/home/nombredeusuario` (siendo `nombredeusuario` el nombre que escogió durante la instalación). Dentro de este directorio, que se mostrará al abrir el gestor de archivos, existe una estructura de carpetas que puede servirle para organizar sus ficheros, aunque si no le gusta puede modificarla completamente.

-   **Documentos:** para documentos en general, por ejemplo de ofimática.

-   **Imágenes, música y vídeos:** para ficheros multimedia.

-   **Descargas:** aquí se guardarán por defecto los ficheros que baje con el navegador web.

-   **Papelera:** los ficheros que haya borrado desde la última vez que vació la papelera.

-   **Escritorio:** el lugar donde se guardan los iconos y lanzadores.

Los contenidos de las carpetas se pueden explorar con distintas **vistas: iconos, lista o compacta**. Se puede escoger si mostrar ficheros ocultos o no. Y también en qué orden se muestran, ya sea alfabéticamente, por fecha de modificación, tamaño o tipo.

|                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                           |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos2.png" class="media" title="desktops:cinnamon-archivos2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos3.png" class="media" title="desktops:cinnamon-archivos3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos3.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos4.png" class="media" title="desktops:cinnamon-archivos4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos4.png" class="mediacenter" width="280" /></a> |
| Vista de iconos.                                                                                                                                                                                                                                                                                                          | Vista de lista.                                                                                                                                                                                                                                                                                                           | Vista compacta.                                                                                                                                                                                                                                                                                                           |

### Personalización del escritorio

La **personalización del escritorio** cubre tanto el fondo de escritorio como el tema de las ventanas, además de los paneles y *applets* que aparecerán en ellos.

#### Fondos de pantalla

Cada versión del sistema incorpora unos **fondos de pantalla** de temática software libre, pero puede poner cualquier imagen que prefiera como fondo.

|                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-fondo1.png" class="media" title="desktops:cinnamon-fondo1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-fondo1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-fondo2.png" class="media" title="desktops:cinnamon-fondo2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-fondo2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-fondo3.png" class="media" title="desktops:cinnamon-fondo3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-fondo3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Haga clic derecho sobre el escritorio y escoja «Cambiar el fondo del escritorio».                                                                                                                                                                                                                        | Paso 2: Elija una de las imágenes que aparecen o busque un fichero en su disco duro con el botón «Añadir».                                                                                                                                                                                                       | Paso 3: Cuando lo haya escogido, pulse «Cerrar» y el fondo quedará configurado.                                                                                                                                                                                                                                  |

En el caso de que el fondo no tenga el tamaño adecuado a la pantalla, se podrá estirar para que ocupe todo, centrarlo o repetirlo en modo mosaico. Puede hacer que el fondo de pantalla sea únicamente un color liso escogiendo la opción «Llenar sólo con el color de fondo».

#### Temas

Los **temas** de escritorio permiten modificar el diseño de las ventanas, los iconos y otros elementos.

|                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                  |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-temas.png" class="media" title="desktops:cinnamon-temas.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-temas.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-temas2.png" class="media" title="desktops:cinnamon-temas2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-temas2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-temas3.png" class="media" title="desktops:cinnamon-temas3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-temas3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Vaya al menú «Preferencias», «Configuración del sistema» y luego haga clic en el botón «Temas».                                                                                                                                                                                                       | Paso 2: Escoja entre uno de los temas instalados.                                                                                                                                                                                                                                                                | Paso 3: O también puede ver los que están disponibles en la red.                                                                                                                                                                                                                                                 |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-temas4.png" class="media" title="desktops:cinnamon-temas4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-temas4.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Finalmente en la pestaña «Otras<br />
opciones» puede elegir estilo de controles,<br />
iconos, bordes, puntero y más.</td>
</tr>
</tbody>
</table>

#### Paneles

Por defecto, el escritorio trae un **panel** en la zona inferior de la pantalla. Puede configurar distintos aspectos de éste.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-panel1.png" class="media" title="desktops:cinnamon-panel1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-panel1.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-panel2.png" class="media" title="desktops:cinnamon-panel2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-panel2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Haciendo clic derecho sobre el<br />
panel inferior puede acceder a su<br />
configuración y agregar o quitar elementos.</td>
<td>Paso 2: Configuración del panel, ocultado<br />
automático y su tamaño.</td>
</tr>
</tbody>
</table>

#### Applets

Existe una gran variedad de ***applets*** o ***desklets*** que puede agregar a su escritorio.

Los ***applets*** se encuentran haciendo clic derecho sobre el panel inferior y luego en «Añadir applets al panel».

|                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                                    |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-panel3.png" class="media" title="desktops:cinnamon-panel3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-panel3.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-appletsred.png" class="media" title="desktops:cinnamon-appletsred.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-appletsred.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-appletquitar.png" class="media" title="desktops:cinnamon-appletquitar.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-appletquitar.png" class="mediacenter" width="280" /></a> |
| Paso 1: Menú de *applets* disponibles.                                                                                                                                                                                                                                                                           | Paso 2: También la posibilidad de descargar más de la red.                                                                                                                                                                                                                                                                   | Paso 3: Cuando quiera eliminar un *applet* solo tiene que hacer clic derecho sobre él y elegir «Quitar este applet».                                                                                                                                                                                                               |

Los ***desklets*** se encuentran en el manú «Preferencias», «Configuración del sistema» y «Desklets».

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                                           |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-desklets.png" class="media" title="desktops:cinnamon-desklets.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-desklets.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-desklets2.png" class="media" title="desktops:cinnamon-desklets2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-desklets2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-desklets3.png" class="media" title="desktops:cinnamon-desklets3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-desklets3.png" class="mediacenter" width="280" /></a> |
| Paso 1: Escoja uno de los *desklets* disponibles.                                                                                                                                                                                                                                                                      | Paso 2: Opciones del *desklet* de reloj.                                                                                                                                                                                                                                                                                  | Paso 3: En la red puede encontrar muchos más.                                                                                                                                                                                                                                                                             |

### Apagado

Cuando necesite **apagar** su equipo, para hacerlo correctamente debe ir al menú «Salir» y elegir «Apagar».

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-apagar1.png" class="media" title="desktops:cinnamon-apagar1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-apagar1.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-apagar2.png" class="media" title="desktops:cinnamon-apagar2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-apagar2.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>En el menú principal encontrará un<br />
menú flotante a la izquierda<br />
con un botón para «Salir».</td>
<td>Escoja la opción «Apagar» o deje<br />
que se apague automáticamente<br />
en los próximos 60 segundos.</td>
</tr>
</tbody>
</table>

Aplicaciones y componentes incluidos en Lite
--------------------------------------------

Las **aplicaciones y componentes incluidos en Lite** cubren las necesidades más usuales. Podrá trabajar con documentos ofimáticos, navegar por Internet, enviar y recibir correo electrónico, explorar sus ficheros y ejecutar comandos. Si desea instalar más programas vea la sección «<a href="./v2-instalar_aplicaciones" class="wikilink1" title="instalar_aplicaciones">Instalación de nuevas aplicaciones</a>».

### Accesorios

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-accesorios.png" class="media" title="desktops:lxde-accesorios.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-accesorios.png" title="Menú «Accesorios»" alt="Menú «Accesorios»" class="mediaright" width="300" /></a> Desde el menú **accesorios** podrá acceder al navegador de ficheros, un editor básico y la consola de comandos:

-   **Gestor de archivos:** se trata de un programa para **<a href="./v2-desktops-lxde#navegaci%C3%B3n-de-carpetas" class="wikilink1" title="desktops:lxde">navegar por sus carpetas</a>**, discos duros y cualquier dispositivo de almacenamiento. Puede mostrar los contenidos con distintas vistas (iconos, miniaturas, compacta, detallada), hacer operaciones con sus archivos como copiar y pegar, etc.

-   **Leafpad:** es un **editor** básico de texto plano.

-   **LXTerminal:** es una **consola** para introducir órdenes y comandos. Puede parecer compleja de usar pero los comandos básicos son sencillos.

|                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                                  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos.png" class="media" title="desktops:lxde-archivos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-archivos.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-leafpad.png" class="media" title="desktops:lxde-leafpad.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-leafpad.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lxterminal.png" class="media" title="desktops:lxde-lxterminal.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-lxterminal.png" class="mediacenter" width="280" /></a> |
| El **gestor de archivos**, con él podrá trabajar con sus ficheros de manera visual.                                                                                                                                                                                                                        | El editor de texto plano **Leafpad**.                                                                                                                                                                                                                                                                   | La consola **LXTerminal** para ejecutar comandos.                                                                                                                                                                                                                                                                |

### Educación

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-educacion.png" class="media" title="desktops:lxde-educacion.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-educacion.png" title="Menú «Educación»" alt="Menú «Educación»" class="mediaright" width="300" /></a> Hay una sección para software de **educación**:

-   **LibreOffice Math:** es un programa para **edición de fórmulas** matemáticas. El contenido generado puede incrustarse en el resto de herramientas LibreOffice.

|                                                                                                                                                                                                                                                                                                |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-math.png" class="media" title="desktops:lxde-math.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-math.png" class="mediacenter" width="280" /></a> |
| Pantalla principal y paneles de **LibreOffice Math**.                                                                                                                                                                                                                                          |

### Gráficos

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-graficos.png" class="media" title="desktops:lxde-graficos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-graficos.png" title="Menú «Gráficos»" alt="Menú «Gráficos»" class="mediaright" width="300" /></a> También cuenta con alguna herramienta para **gráficos**:

-   **LibreOffice Draw:** es un programa de **gráficos vectoriales**. Entre los formatos a los que puede exportar están el `.svg` y `.pdf`.

|                                                                                                                                                                                                                                                                                                |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-draw.png" class="media" title="desktops:lxde-draw.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-draw.png" class="mediacenter" width="280" /></a> |
| Pantalla principal de **LibreOffice Draw**.                                                                                                                                                                                                                                                    |

### Herramientas del sistema

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-herramientas.png" class="media" title="desktops:lxde-herramientas.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-herramientas.png" title="Menú «Herramientas»" alt="Menú «Herramientas»" class="mediaright" width="300" /></a> Con las **herramientas del sistema** podrá controlar los procesos que se ejecutan:

-   **Administrador de tareas:** muestra los **procesos** en ejecución en el sistema, el consumo de procesador y de memoria. Le puede servir para ver si algún proceso se ha quedado bloqueado o está ralentizando el sistema.

-   **Pantalla de entrada nueva:** sirve para volver a entrar en el sistema.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-tareas.png" class="media" title="desktops:lxde-tareas.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-tareas.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>El <strong>administrador de tareas</strong> mostrando<br />
el consumo de recursos.</td>
</tr>
</tbody>
</table>

### Internet

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-internet.png" class="media" title="desktops:lxde-internet.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-internet.png" title="Menú «Internet»" alt="Menú «Internet»" class="mediaright" width="300" /></a> Cuenta con software para navegar por **Internet** y enviar correos:

-   **Cliente de correo Thunderbird:** es una aplicación de **correo**. Permite IMAP y POP, correo HTML, grupos de noticias y canales RSS. La primera vez que abra el programa, le solicitará los datos de su cuenta de correo para configurarla. Puede organizar sus contactos en la libreta de direcciones que incorpora.

-   **Informe de errores:** portal web desde el que puede hacernos llegar la descripción de los **errores** que le sucedan.

-   **Navegador web:** es la aplicación para **navegar por Internet**. Por defecto es Mozilla Firefox aunque hay otras opciones que puede instalar.

### Oficina

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-oficina.png" class="media" title="desktops:lxde-oficina.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-oficina.png" title="Menú «Oficina»" alt="Menú «Oficina»" class="mediaright" width="400" /></a> Para trabajo de **oficina** hay numerosas aplicaciones que cubrirán sus necesidades:

-   **LibreOffice:** es la **suite ofimática** libre incluida en el sistema. Está formada por multitud de programas para todo tipo de tareas ofimáticas

-   **LibreOffice Base:** sirve para trabajar con **bases de datos**.

-   **LibreOffice Calc:** es una aplicación para **hojas de cálculo**.

-   **LibreOffice Draw:** es un programa de **gráficos vectoriales**. Entre los formatos a los que puede exportar están el `.svg` y `.pdf`.

-   **LibreOffice Impress:** es un software de creación de **diapositivas**.

-   **LibreOffice Math:** es un programa para **edición de fórmulas** matemáticas. El contenido generado puede incrustarse en el resto de herramientas LibreOffice.

-   **LibreOffice Writer:** es un **procesador de textos**. Trabaja nativamente con el formato `.odt` y es capaz de exportar a `.pdf` y `.html`.

-   **Registrar módulo DNIe PKCS \#11:** módulo para trabajar con el **DNI electrónico**.

|                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-libreoffice.png" class="media" title="desktops:lxde-libreoffice.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-libreoffice.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-base.png" class="media" title="desktops:lxde-base.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-base.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-calc.png" class="media" title="desktops:lxde-calc.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-calc.png" class="mediacenter" width="280" /></a> |
| Menú principal de **LibreOffice**.                                                                                                                                                                                                                                                                                  | **LibreOffice Base** para bases de datos.                                                                                                                                                                                                                                                      | **LibreOffice Calc** para hojas de cálculo.                                                                                                                                                                                                                                                    |

|                                                                                                                                                                                                                                                                                                |                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                                                                                |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-draw.png" class="media" title="desktops:lxde-draw.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-draw.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-impress.png" class="media" title="desktops:lxde-impress.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-impress.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-math.png" class="media" title="desktops:lxde-math.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-math.png" class="mediacenter" width="280" /></a> |
| **LibreOffice Draw** para gráficos vectoriales.                                                                                                                                                                                                                                                | **LibreOffice Impress** para presentaciones.                                                                                                                                                                                                                                                            | **LibreOffice Math** para fórmulas.                                                                                                                                                                                                                                                            |

|                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-writer.png" class="media" title="desktops:lxde-writer.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-writer.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-dnie.png" class="media" title="desktops:lxde-dnie.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-dnie.png" class="mediacenter" width="280" /></a> |
| El procesador de textos **LibreOffice Writer**.                                                                                                                                                                                                                                                      | Configuración del **DNI electrónico**.                                                                                                                                                                                                                                                         |

### Preferencias

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias.png" class="media" title="desktops:lxde-preferencias.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias.png" title="Menú «Preferencias»" alt="Menú «Preferencias»" class="mediaright" width="400" /></a> En las **preferencias** puede escoger entre numerosas opciones de configuración:

-   **Ajustes del monitor:** permite cambiar la **resolución** de pantalla y la tasa de refresco.

-   **Aplicaciones preferidas:** determina qué navegador web y qué cliente de correo serán los predeterminados del sistema. El sistema dispone de las aplicaciones Mozilla Firefox y Thunderbird para estas tareas.

-   **Conexiones de red:** desde aquí puede **configurar** todas las **conexiones** cableadas, inalámbricas, de banda ancha, VPN o DSL.

-   **Configuración de la sesión de escritorio:** permite definir las **aplicaciones** que se lanzarán **al iniciar** el sistema. Algunas de ellas ya vendrán marcadas de serie y otras no, puede modificarlo a su gusto. En las opciones avanzadas puede escoger el gestor de ventanas, pero no se recomienda cambiar esto a menos que sea un usuario avanzado.

-   **Controladores adicionales:** si el sistema ha encontrado controladores que pudieran servir con su equipo, saldrán listados aquí. Decida si le interesa instalarlos o no.

-   **Creador de discos de arranque:** permite lanzar el sistema desde un disquete.

-   **Gestor de configuración de Openbox:** desde aquí puede cambiar la **apariencia** de las ventanas, escogiendo entre una gran cantidad de temas. También puede cambiar las tipografías y su tamaño.

-   **Gestor de paquetes Synaptic:** para **instalar**, desinstalar o actualizar aplicaciones.

-   **Impresión:** es el menú para **configurar impresoras** y controlar la cola de impresión.

-   **Personalizar apariencia y comportamiento:** permite cambiar el **esquema de colores**, el tema de los iconos, el cursor del ratón y otras opciones visuales.

-   **Teclado y ratón:** la **aceleración** y **sensibilidad** del ratón son modificables, así como el control del retardo de repetición del teclado. También puede configurar el ratón para zurdos.

-   **Ventana de entrada:** define cuál será la ventana que se muestre al iniciar el sistema, puede escoger entre varias, cambiando su estilo, mensaje de bienvenida, hacer que la entrada sea automática o no y otras opciones.

|                                                                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                                                                                         |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-ajustesdepantalla.png" class="media" title="desktops:lxde-preferencias-ajustesdepantalla.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-ajustesdepantalla.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-aplicacionespreferidas.png" class="media" title="desktops:lxde-preferencias-aplicacionespreferidas.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-aplicacionespreferidas.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-conexiones.png" class="media" title="desktops:lxde-preferencias-conexiones.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-conexiones.png" class="mediacenter" width="280" /></a> |
| Los **ajustes del monitor**.                                                                                                                                                                                                                                                                                                                                                 | Selección de las **aplicaciones preferidas**.                                                                                                                                                                                                                                                                                                                                               | Pantalla para configurar las **conexiones de red**.                                                                                                                                                                                                                                                                                                     |

|                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                                                |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-sesion.png" class="media" title="desktops:lxde-preferencias-sesion.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-sesion.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-creardiscos.png" class="media" title="desktops:lxde-preferencias-creardiscos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-creardiscos.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-openbox.png" class="media" title="desktops:lxde-preferencias-openbox.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-openbox.png" class="mediacenter" width="280" /></a> |
| Las aplicaciones que se ejecutarán al inicio, en la **configuración de la sesión de escritorio**.                                                                                                                                                                                                                                           | El **creador de discos de arranque**.                                                                                                                                                                                                                                                                                                                      | Puede cambiar el diseño de las ventanas desde el **gestor de configuración de Openbox**.                                                                                                                                                                                                                                                       |

|                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                         |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-synaptic.png" class="media" title="desktops:lxde-preferencias-synaptic.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-synaptic.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-impresion.png" class="media" title="desktops:lxde-preferencias-impresion.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-impresion.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-apariencia.png" class="media" title="desktops:lxde-preferencias-apariencia.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-apariencia.png" class="mediacenter" width="280" /></a> |
| Instale y desinstale aplicaciones con el **gestor de paquetes Synaptic**.                                                                                                                                                                                                                                                                         | El menú de **impresión** para configurar impresoras.                                                                                                                                                                                                                                                                                                 | **Personalizar apariencia y comportamiento**.                                                                                                                                                                                                                                                                                                           |

|                                                                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                                                |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-tecladoyraton.png" class="media" title="desktops:lxde-preferencias-tecladoyraton.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-tecladoyraton.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-entrada.png" class="media" title="desktops:lxde-preferencias-entrada.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-preferencias-entrada.png" class="mediacenter" width="280" /></a> |
| Diversas opciones para **teclado y ratón**.                                                                                                                                                                                                                                                                                                                      | Configuración de la **ventana de entrada**.                                                                                                                                                                                                                                                                                                    |

### Ejecutar

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-ejecutar.png" class="media" title="desktops:lxde-ejecutar.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-ejecutar.png" title="Menú «Ejecutar»" alt="Menú «Ejecutar»" class="mediaright" width="300" /></a> Si desea **ejecutar** algún comando puede hacerlo desde la opción habilitada en el menú. Esto hará que se ejecute como si lo escribiera en la consola.

|                                                                                                                                                                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-ejecutar2.png" class="media" title="desktops:lxde-ejecutar2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-ejecutar2.png" class="mediacenter" width="300" /></a> |
| Escriba el comando a ejecutar y pulse «Aceptar».                                                                                                                                                                                                                                                              |

### Salir

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-salir2.png" class="media" title="desktops:lxde-salir2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/lxde-salir2.png" title="Menú «Salir»" alt="Menú «Salir»" class="mediaright" width="300" /></a>

En el menú **salir** encontrará las siguientes opciones:

-   **Apagar:** apaga el equipo completamente.

-   **Reiniciar:** cierra el sistema y vuelve a iniciar el equipo.

-   **Hibernar:** congela el estado actual del sistema para continuar más adelante.

-   **Cerrar sesión:** sale de la sesión actual.

Aplicaciones y componentes incluidos en Integral
------------------------------------------------

Las **aplicaciones y componentes incluidos en Integral** cubren un amplio espectro de necesidades. Podrá trabajar con documentos ofimáticos, navegar por Internet, enviar y recibir correo electrónico, trabajar con gráficos, reproducir sonido y vídeo, explorar sus ficheros y ejecutar comandos. Si desea instalar más programas vea la sección «<a href="./v2-instalar_aplicaciones" class="wikilink1" title="instalar_aplicaciones">Instalación de nuevas aplicaciones</a>».

### Accesorios

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-accesorios.png" class="media" title="desktops:cinnamon-accesorios.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-accesorios.png" title="Menú «Accesorios»" alt="Menú «Accesorios»" class="mediaright" width="300" /></a> Desde el menú **accesorios** podrá acceder al navegador de ficheros, la calculadora, un editor básico, la consola de comandos y un grabador de CD/DVD, entre otros:

-   **Archivos:** se trata de un programa para **<a href="./v2-desktops-cinnamon#navegaci%C3%B3n-de-carpetas" class="wikilink1" title="desktops:cinnamon">navegar por sus carpetas</a>**, discos duros y cualquier dispositivo de almacenamiento. Puede mostrar los contenidos con distintas vistas (iconos, lista, compacta), hacer operaciones con sus archivos como copiar y pegar, etc.

-   **Ayuda:** la ayuda del sistema.

-   **Calculadora:** una **calculadora científica** con muchas funciones.

-   **Capturar pantalla:** para capturar una ventana, cierto área o la pantalla completa.

-   **Gdiskdump:** clona y crea imágenes de particiones y discos.

-   **gedit:** un **editor** de texto plano.

-   **Gestor de archivadores:** aplicación para crear o hacer operaciones sobre archivos **comprimidos** como `tar.gz`, `tar.bz2`, `.zip`, `.7z` y otros.

-   **Mapa de caracteres:** programa para encontrar todo tipo de caracteres de los distintos **alfabetos** soportados por **Unicode**. Podrá copiarlos a su editor de textos.

-   **Terminal:** es una **consola** para introducir órdenes y comandos. Puede parecer compleja de usar pero los comandos básicos son sencillos.

-   **Utilidad de discos:** permite hacer operaciones sobre sus discos duros, particiones y otros sistemas de almacenamiento. Puede hacer pruebas de rendimiento o formatear.

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                                           |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos.png" class="media" title="desktops:cinnamon-archivos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivos.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-calculadora.png" class="media" title="desktops:cinnamon-calculadora.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-calculadora.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gdiskdump.png" class="media" title="desktops:cinnamon-gdiskdump.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gdiskdump.png" class="mediacenter" width="280" /></a> |
| El **gestor de archivos**, con él podrá trabajar con sus ficheros de manera visual.                                                                                                                                                                                                                                    | La **calculadora** científica.                                                                                                                                                                                                                                                                                                  | **Gdiskdump** para discos y particiones.                                                                                                                                                                                                                                                                                  |

|                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                            |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gedit.png" class="media" title="desktops:cinnamon-gedit.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gedit.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivadores.png" class="media" title="desktops:cinnamon-archivadores.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-archivadores.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-mapa.png" class="media" title="desktops:cinnamon-mapa.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-mapa.png" class="mediacenter" width="280" /></a> |
| El editor de texto plano **gedit**.                                                                                                                                                                                                                                                                           | Trabaje con archivos comprimidos con el **gestor de archivadores**.                                                                                                                                                                                                                                                                | Todos los alfabetos soportados por Unicode en el **mapa de caracteres**.                                                                                                                                                                                                                                   |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-terminal.png" class="media" title="desktops:cinnamon-terminal.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-terminal.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-discos.png" class="media" title="desktops:cinnamon-discos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-discos.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>La <strong>terminal</strong> de comandos.</td>
<td>Análisis del rendimiento de discos<br />
y otras cosas.</td>
</tr>
</tbody>
</table>

### Juegos

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-juegos.png" class="media" title="desktops:cinnamon-juegos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-juegos.png" title="Menú «Juegos»" alt="Menú «Juegos»" class="mediaright" width="300" /></a> En el **apartado** de juegos podrá encontrar:

-   **Gweled:** juego de alinear gemas del mismo tipo.

|                                                                                                                                                                                                                                                                                                                  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gweled.png" class="media" title="desktops:cinnamon-gweled.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gweled.png" class="mediacenter" width="280" /></a> |
| El juego de gemas **Gweled**.                                                                                                                                                                                                                                                                                    |

### Gráficos

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-graficos.png" class="media" title="desktops:cinnamon-graficos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-graficos.png" title="Menú «Gráficos»" alt="Menú «Gráficos»" class="mediaright" width="300" /></a> También cuenta con alguna herramienta para **gráficos**:

-   **Editor de dibujo y pintura para GNOME:** programa para hacer **dibujos**.

-   **gscan2pdf:** genera `.pdf` y `.djvu` a partir de documentos **escaneados**.

-   **gThumb:** visor y navegador de **imágenes**.

-   **LibreOffice Draw:** es un programa de **gráficos vectoriales**. Entre los formatos a los que puede exportar están el `.svg` y `.pdf`.

-   **Simple Scan:** programa para **escanear** documentos.

-   **Visor de documentos:** muestra ficheros `.pdf` y `.ps` (Postscript).

-   **Visor de imágenes:** visor y navegador de **imágenes**.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gpaint.png" class="media" title="desktops:cinnamon-gpaint.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gpaint.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gscan.png" class="media" title="desktops:cinnamon-gscan.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gscan.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gthumb.png" class="media" title="desktops:cinnamon-gthumb.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gthumb.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td><strong>Gpaint</strong> para dibujos.</td>
<td>Convierta a PDF sus documentos<br />
escaneados con <strong>gscan2pdf</strong>.</td>
<td>Visualice sus imágenes con <strong>gThumb</strong>.</td>
</tr>
</tbody>
</table>

|                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                              |                                                                                                                                                                                                                                                                                                               |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-draw.png" class="media" title="desktops:cinnamon-draw.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-draw.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-simplescan.png" class="media" title="desktops:cinnamon-simplescan.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-simplescan.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-visor.png" class="media" title="desktops:cinnamon-visor.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-visor.png" class="mediacenter" width="280" /></a> |
| Pantalla principal de **LibreOffice Draw**.                                                                                                                                                                                                                                                                | **Simplescan** para escanear.                                                                                                                                                                                                                                                                                                | El **visor de documentos** Evince.                                                                                                                                                                                                                                                                            |

|                                                                                                                                                                                                                                                                                                                                       |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-visorimagenes.png" class="media" title="desktops:cinnamon-visorimagenes.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-visorimagenes.png" class="mediacenter" width="280" /></a> |
| Vea sus imágenes con este visor.                                                                                                                                                                                                                                                                                                      |

### Internet

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-internet.png" class="media" title="desktops:cinnamon-internet.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-internet.png" title="Menú «Internet»" alt="Menú «Internet»" class="mediaright" width="300" /></a> Cuenta con software para navegar por **Internet**, enviar correos y más:

-   **Cliente de correo Thunderbird:** es una aplicación de **correo**. Permite IMAP y POP, correo HTML, grupos de noticias y canales RSS. La primera vez que abra el programa, le solicitará los datos de su cuenta de correo para configurarla. Puede organizar sus contactos en la libreta de direcciones que incorpora.

-   **Navegador web:** es la aplicación para **navegar por Internet**. Por defecto es Mozilla Firefox aunque hay otras opciones que puede instalar.

-   **Transmission:** es un cliente para compartición y descarga de ficheros a través del protocolo **BitTorrent**.

-   **XChat IRC:** es un cliente de **chat** para el protocolo IRC.

|                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                                    |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-thunderbird.png" class="media" title="desktops:cinnamon-thunderbird.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-thunderbird.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-firefox.png" class="media" title="desktops:cinnamon-firefox.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-firefox.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-transmission.png" class="media" title="desktops:cinnamon-transmission.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-transmission.png" class="mediacenter" width="280" /></a> |
| Cliente de correo **Mozilla Thunderbird**.                                                                                                                                                                                                                                                                                      | Navegador web **Mozilla Firefox**.                                                                                                                                                                                                                                                                                  | Cliente BitTorrent **Transmission**.                                                                                                                                                                                                                                                                                               |

### Oficina

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-oficina.png" class="media" title="desktops:cinnamon-oficina.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-oficina.png" title="Menú «Oficina»" alt="Menú «Oficina»" class="mediaright" width="300" /></a> Para trabajo de **oficina** hay numerosas aplicaciones que cubrirán sus necesidades:

-   **Diccionario:** distintos diccionarios, de **definiciones** y ortografía.

-   **Gestor de colecciones GCstar:** este programa le pregunte ordenar sus **colecciones**.

-   **Getting Things GNOME!:** **organizador personal** para todas sus tareas.

<!-- -->

-   **LibreOffice:** es la **suite ofimática** libre incluida en el sistema. Está formada por multitud de programas para todo tipo de tareas ofimáticas

-   **LibreOffice Base:** sirve para trabajar con **bases de datos**.

-   **LibreOffice Calc:** es una aplicación para **hojas de cálculo**.

-   **LibreOffice Draw:** es un programa de **gráficos vectoriales**. Entre los formatos a los que puede exportar están el `.svg` y `.pdf`.

-   **LibreOffice Impress:** es un software de creación de **diapositivas**.

-   **LibreOffice Math:** es un programa para **edición de fórmulas** matemáticas. El contenido generado puede incrustarse en el resto de herramientas LibreOffice.

-   **LibreOffice Writer:** es un **procesador de textos**. Trabaja nativamente con el formato `.odt` y es capaz de exportar a `.pdf` y `.html`.

<!-- -->

-   **Registrar módulo DNIe PKCS\#11:** módulo para trabajar con el **DNI electrónico**.

-   **Visor de documentos:** muestra ficheros `.pdf` y `.ps` (Postscript).

|                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                                     |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-diccionario.png" class="media" title="desktops:cinnamon-diccionario.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-diccionario.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gcstar.png" class="media" title="desktops:cinnamon-gcstar.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gcstar.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gthings.png" class="media" title="desktops:cinnamon-gthings.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-gthings.png" class="mediacenter" width="280" /></a> |
| Aplicación de **diccionarios**.                                                                                                                                                                                                                                                                                                 | Clasificador de colecciones **GCstar**.                                                                                                                                                                                                                                                                          | Organizador personal **Getting Things**.                                                                                                                                                                                                                                                                            |

|                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                            |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-libreoffice.png" class="media" title="desktops:cinnamon-libreoffice.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-libreoffice.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-base.png" class="media" title="desktops:cinnamon-base.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-base.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-calc.png" class="media" title="desktops:cinnamon-calc.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-calc.png" class="mediacenter" width="280" /></a> |
| Menú principal de **LibreOffice**.                                                                                                                                                                                                                                                                                              | **LibreOffice Base** para bases de datos.                                                                                                                                                                                                                                                                  | **LibreOffice Calc** para hojas de cálculo.                                                                                                                                                                                                                                                                |

|                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                            |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-draw.png" class="media" title="desktops:cinnamon-draw.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-draw.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-impress.png" class="media" title="desktops:cinnamon-impress.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-impress.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-math.png" class="media" title="desktops:cinnamon-math.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-math.png" class="mediacenter" width="280" /></a> |
| **LibreOffice Draw** para gráficos vectoriales.                                                                                                                                                                                                                                                            | **LibreOffice Impress** para presentaciones.                                                                                                                                                                                                                                                                        | **LibreOffice Math** para fórmulas.                                                                                                                                                                                                                                                                        |

|                                                                                                                                                                                                                                                                                                                  |                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                               |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-writer.png" class="media" title="desktops:cinnamon-writer.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-writer.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-dnie.png" class="media" title="desktops:cinnamon-dnie.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-dnie.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-visor.png" class="media" title="desktops:cinnamon-visor.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-visor.png" class="mediacenter" width="280" /></a> |
| El procesador de textos **LibreOffice Writer**.                                                                                                                                                                                                                                                                  | Configuración del **DNI electrónico**.                                                                                                                                                                                                                                                                     | Mostrando un PDF de prueba con el **visor de documentos**.                                                                                                                                                                                                                                                    |

### Sonido y vídeo

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-sonidoyvideo.png" class="media" title="desktops:cinnamon-sonidoyvideo.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-sonidoyvideo.png" title="Menú «Sonido y vídeo»" alt="Menú «Sonido y vídeo»" class="mediaright" width="300" /></a> En la sección de **sonido y vídeo** hallará aplicaciones para reproducción de estos formatos:

-   **Grabadora de sonidos:** programa para **grabar clips** de sonido.

<!-- -->

-   **guvcview:** aplicación para **grabar vídeos** con la webcam.

<!-- -->

-   **Reproductor de películas:** un **reproductor de vídeos** de distintos formatos.

<!-- -->

-   **Rhythmbox:** sirve para **reproducir música**, también organiza en colecciones.

<!-- -->

-   **Xfburn:** **grabador** de CD/DVD.

|                                                                                                                                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                                  |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-grabadora.png" class="media" title="desktops:cinnamon-grabadora.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-grabadora.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-totem.png" class="media" title="desktops:cinnamon-totem.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-totem.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-musica.png" class="media" title="desktops:cinnamon-musica.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-musica.png" class="mediacenter" width="280" /></a> |
| La **grabadora de sonidos**.                                                                                                                                                                                                                                                                                              | El **reproductor de películas** Totem.                                                                                                                                                                                                                                                                        | **Rhythmbox** listo para reproducir música.                                                                                                                                                                                                                                                                      |

|                                                                                                                                                                                                                                                                                                                  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-xfburn.png" class="media" title="desktops:cinnamon-xfburn.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-xfburn.png" class="mediacenter" width="280" /></a> |
| El grabador **Xfburn**.                                                                                                                                                                                                                                                                                          |

### Acceso universal

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-onboard.png" class="media" title="desktops:cinnamon-onboard.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-onboard.png" class="mediaright" width="300" /></a> En la sección **acceso universal** se encuentra:

-   **Onboard:** un **teclado** en pantalla.

Para acceder al resto de características de accesibilidad, tanto visuales, sonoras, de teclado y ratón, vea la sección «<a href="./v2-accesibilidad" class="wikilink1" title="accesibilidad">Opciones de accesibilidad</a>».

### Wine

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-wine.png" class="media" title="desktops:cinnamon-wine.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-wine.png" title="Menú «Wine»" alt="Menú «Wine»" class="mediaright" width="300" /></a>

**Wine** es una aplicación que permite ejecutar programas de Windows:

-   **Bloc de Notas:** un clon del bloc de notas de Windows.

-   **Configurar Wine:** para cambiar la **configuración** de Wine o de una aplicación en concreto.

-   **Desinstala software de Wine:** desinstala una aplicación de Wine.

-   **Explorar la unidad C:** para navegar por la unidad virtual C:.

-   **Winetricks:** permite **instalar** aplicaciones Windows desde un catálogo.

### Preferencias

En las **preferencias** puede escoger entre numerosas opciones de configuración:

-   **Bluetooth:** configuración de las opciones de Bluetooth.

-   **Color:** configuración de la **gestión de color** para cada dispositivo.

-   **Conexiones de red:** permite añadir, modificar y eliminar todo tipo de conexiones, ya sean cableadas, inalámbricas, banda ancha, VPN o DSL.

-   **Configuración de Onboard:** opciones del **teclado en pantalla**.

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias.png" class="media" title="desktops:cinnamon-preferencias.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias.png" title="Menú «Preferencias»" alt="Menú «Preferencias»" class="mediaright" width="300" /></a>

-   **Configuración del sistema:** desde aquí puede acceder a configuraciones de todo tipo. Dependiendo si se encuentra en «Modo normal» o «Modo avanzado», aparecerán menos o más opciones respectivamente. Se clasifican en opciones de apariencia (fondos, efectos, tipos de letra, temas), preferencias (*applets*, fecha y hora, aplicaciones y medios extraíbles, desklets, escritorio, extensiones, general, esquinas activas, panel, opciones de salvapantallas y bloqueo, mosaico de ventanas y volteado de bordes, detalles de cuenta, ventanas, áreas de trabajo, configuración regional, acceso universal, programas al inicio), hardware (información del sistema, teclado, ratón y ratón táctil, red, pantalla, gestión de energía, sonido, color e impresoras) y administración (pantalla de inicio de sesión y usuarios y grupos).

-   **Controladores adicionales:** si el sistema ha encontrado controladores que pudieran servir con su equipo, saldrán listados aquí. Decida si le interesa instalarlos o no.

-   **Utilidad de discos:** muestra una gran cantidad de **información** sobre los **discos duros** y unidades de CD/DVD instaladas. Puede ejecutar pruebas de rendimiento, comprobar el sistema de archivos y también realizar operaciones sobre las particiones y formatear.

|                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                                                            |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-color.png" class="media" title="desktops:cinnamon-preferencias-color.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-color.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-conexiones.png" class="media" title="desktops:cinnamon-preferencias-conexiones.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-conexiones.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-onboard.png" class="media" title="desktops:cinnamon-preferencias-onboard.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-onboard.png" class="mediacenter" width="280" /></a> |
| Gestión del **color** de los dispositivos.                                                                                                                                                                                                                                                                                                           | Configuración de redes en **conexiones de red**.                                                                                                                                                                                                                                                                                                                    | **Configuración de Onboard**.                                                                                                                                                                                                                                                                                                                              |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-sistema.png" class="media" title="desktops:cinnamon-preferencias-sistema.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-sistema.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-discos.png" class="media" title="desktops:cinnamon-preferencias-discos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-preferencias-discos.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>La <strong>configuración del sistema</strong>.</td>
<td>Información sobre los sistemas de almacenamiento<br />
en la <strong>utilidad de discos</strong>.</td>
</tr>
</tbody>
</table>

### Administración

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-administracion.png" class="media" title="desktops:cinnamon-administracion.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-administracion.png" title="Menú «Administración»" alt="Menú «Administración»" class="mediaright" width="300" /></a> En el menú **administración** encontrará herramientas para analizar y configurar su sistema:

-   **Analizador de uso de disco:** un programa para analizar **gráficamente** el uso de sus discos duros.

<!-- -->

-   **Controladores para redes inalámbricas de Windows:** herramienta para la **instalación** de controladores.

<!-- -->

-   **Gestor de actualizaciones:** para **actualizar** las aplicaciones.

<!-- -->

-   **Gestor de paquetes Synaptic:** para **instalar** o desinstalar aplicaciones.

<!-- -->

-   **Monitor del sistema:** muestra los **procesos** y monitoriza el sistema.

<!-- -->

-   **Pantalla de entrada nueva:** sirve para **identificarse** como otro usuario.

<!-- -->

-   **System Information:** muestra una gran cantidad de **información** acerca del sistema, incluyendo sistema operativo, sistemas de ficheros, pantalla, variables de entorno, usuarios, dispositivos, redes y pruebas de rendimiento.

<!-- -->

-   **Usuarios y Grupos:** permite añadir, eliminar y modificar usuarios y grupos de usuarios.

<!-- -->

-   **Ventana de entrada:** puede personalizar la pantalla de bienvenida desde aquí, el mensaje, estilo, activar la entrada automática y más.

|                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                       |                                                                                                                                                                                                                                                                                                                                             |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-analizadordedisco.png" class="media" title="desktops:cinnamon-analizadordedisco.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-analizadordedisco.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-controladores.png" class="media" title="desktops:cinnamon-controladores.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-controladores.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-actualizaciones.png" class="media" title="desktops:cinnamon-actualizaciones.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-actualizaciones.png" class="mediacenter" width="280" /></a> |
| El **analizador de uso de disco**.                                                                                                                                                                                                                                                                                                                | El instalador de **controladores** de redes.                                                                                                                                                                                                                                                                                          | El gestor de **actualizaciones**.                                                                                                                                                                                                                                                                                                           |

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                                                                                                                                                                  |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-synaptic.png" class="media" title="desktops:cinnamon-synaptic.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-synaptic.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-monitordelsistema.png" class="media" title="desktops:cinnamon-monitordelsistema.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-monitordelsistema.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-system.png" class="media" title="desktops:cinnamon-system.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-system.png" class="mediacenter" width="280" /></a> |
| El gestor de paquetes **Synaptic**.                                                                                                                                                                                                                                                                                    | El **monitor del sistema**.                                                                                                                                                                                                                                                                                                                       | La **información del sistema** agrupada en distintos apartados.                                                                                                                                                                                                                                                  |

|                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                              |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-usuarios.png" class="media" title="desktops:cinnamon-usuarios.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-usuarios.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-bienvenida.png" class="media" title="desktops:cinnamon-bienvenida.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-bienvenida.png" class="mediacenter" width="280" /></a> |
| Añada, elimine o modifique **usuarios y grupos**.                                                                                                                                                                                                                                                                      | Configuración de la **ventana de entrada**.                                                                                                                                                                                                                                                                                  |

### Lugares

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lugares.png" class="media" title="desktops:cinnamon-lugares.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-lugares.png" title="Menú «Lugares»" alt="Menú «Lugares»" class="mediaright" width="300" /></a>

En el menú **lugares** hay accesos directos a distintas carpetas frecuentes.

-   **Documentos:** para documentos en general, por ejemplo de ofimática.

-   **Música:** para guardar ficheros de sonido.

-   **Imágenes:** para sus fotografías, gráficos, dibujos…

-   **Vídeos:** para multimedia.

-   **Descargas:** aquí se guardarán por defecto los ficheros que baje con el navegador web.

### Archivos recientes

En esta sección se muestran los **archivos recientes**, aquellos que hayas abierto con alguna aplicación. Hay un botón para borrar la lista.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-recientes.png" class="media" title="desktops:cinnamon-recientes.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-recientes.png" class="medialeft" width="300" /></a></td>
</tr>
<tr class="even">
<td>Se muestran los archivos que se han usado<br />
recientemente. Se puede limpiar<br />
con «Borrar lista».</td>
</tr>
</tbody>
</table>

### Editar el menú

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-menueditor.png" class="media" title="desktops:cinnamon-menueditor.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-menueditor.png" title="Editor del menú" alt="Editor del menú" class="mediaright" width="300" /></a>

Es posible **editar el menú**, ocultando secciones, reordenándolas o añadiendo nuevas y también agregar más lanzadores de aplicaciones.

Abra una **terminal** e introduzca el siguiente comando: `cinnamon-menu-editor`. Se mostrará una pantalla en la que podrá personalizar el menú.

Si en algún momento quiere restaurar el menú y dejarlo como estaba al principio, pulse en «Restore System Configuration».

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

Opciones de accesibilidad
=========================

El sistema cuenta con diversas **opciones de accesibilidad** que mejoran la usabilidad para personas con discapacidad. Se pueden configurar opciones **visuales** (contraste, tamaño de texto), de **sonido** (alertas), **teclado** (en pantalla, velocidad de repetición) y otras.

En la **versión Integral** las opciones de accesibilidad se encuentran en el apartado «Acceso universal» del menú «Preferencias».

Visión
------

La opciones de accesibilidad de **visión** permiten aumentar el tamaño del texto o su contraste.

|                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad1.png" class="media" title="cinnamon-accesibilidad1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad1.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad2.png" class="media" title="cinnamon-accesibilidad2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad2.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad3.png" class="media" title="cinnamon-accesibilidad3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad3.png" class="mediacenter" width="280" /></a> |
| Opciones de accesibilidad para **visión**.                                                                                                                                                                                                                                                                    | **Alto contraste** activado.                                                                                                                                                                                                                                                                                  | **Texto grande** activado.                                                                                                                                                                                                                                                                                    |

También puede activar el **lector de pantalla** o **sonidos** para las teclas de **bloqueo de mayúsculas** y bloqueo numérico.

Por otro lado, puede cambiar la **resolución de pantalla** para ponerla al tamaño que desee. Esta opción se encuentra en el menú «Preferencias», concretamente en «Ajustes de monitor» para la versión Lite y en «Pantallas» para la versión Integral.

Si tiene problemas configurando la tarjeta gráfica, consulte «<a href="./v2-solucion_de_problemas" class="wikilink1" title="solucion_de_problemas">Solución de problemas</a>».

Audición
--------

Las opciones de accesibilidad de **audición** permite activar alertas visuales cuando se producen sonidos.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad4.png" class="media" title="cinnamon-accesibilidad4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad4.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad5.png" class="media" title="cinnamon-accesibilidad5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad5.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Pestaña de accesibilidad de <strong>audición</strong>.</td>
<td>Activadas las <strong>alertas visuales</strong> para<br />
que parpadee la pantalla cuando<br />
haya una alerta de sonido.</td>
</tr>
</tbody>
</table>

Las **alertas visuales** consisten en el parpadeo de la ventana o de la pantalla completa.

También puede configurar distintas opciones de sonido desde el menú «Preferencias», como los dispositivos de entrada, salida, micrófonos, volumen, efectos de sonido y más.

Si tiene problemas configurando la tarjeta de sonido, consulte «<a href="./v2-solucion_de_problemas" class="wikilink1" title="solucion_de_problemas">Solución de problemas</a>».

Tecleo
------

Las opciones de accesibilidad de **tecleo** permiten mostrar un teclado en pantalla, configurar teclas persistentes, introducir un retardo, ignorar pulsaciones duplicadas y más.

|                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad6.png" class="media" title="cinnamon-accesibilidad6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad6.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad7.png" class="media" title="cinnamon-accesibilidad7.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad7.png" class="mediacenter" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad8.png" class="media" title="cinnamon-accesibilidad8.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad8.png" class="mediacenter" width="280" /></a> |
| Pestaña de accesibilidad de **tecleo**.                                                                                                                                                                                                                                                                       | Activado el **teclado en pantalla**.                                                                                                                                                                                                                                                                          | Activadas las **teclas persistentes**, para poder usar combinaciones de teclas sin tener que presionarlas todas a la vez.                                                                                                                                                                                     |

En algunas ocasiones hace falta presionar una combinación de teclas, por ejemplo `Alt` + `Tab` para cambiar entre ventanas. La característica de **teclas persistentes** permite realizar esta función presionando las teclas por separado.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad9.png" class="media" title="cinnamon-accesibilidad9.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad9.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad10.png" class="media" title="cinnamon-accesibilidad10.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad10.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Activando las <strong>teclas lentas</strong> se<br />
introduce un retardo antes de<br />
aceptar una tecla.</td>
<td>Con el <strong>rechazo de teclas</strong> se<br />
evita la pulsación accidental<br />
de la misma tecla repetidamente.</td>
</tr>
</tbody>
</table>

Con las opciones de **teclas lentas** y **rechazo de teclas** se puede controlar la velocidad y la repetición de teclas.

Otros
-----

Existen **otras** opciones de accesibilidad relacionadas con el ratón principalmente. Por ejemplo controlar el ratón con el teclado.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad11.png" class="media" title="cinnamon-accesibilidad11.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad11.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad12.png" class="media" title="cinnamon-accesibilidad12.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad12.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Pestaña de accesibilidad para el <strong>ratón</strong>.</td>
<td>Activado el <strong>control del ratón</strong> con el<br />
teclado numérico.</td>
</tr>
</tbody>
</table>

Para las siguientes opciones de accesibilidad, hacer clic al situarse encima o simular el clic secundario, tendrá que <a href="./v2-instalar_aplicaciones" class="wikilink1" title="instalar_aplicaciones">instalar el paquete</a> `mousetweaks`.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad14.png" class="media" title="cinnamon-accesibilidad14.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad14.png" class="mediacenter" width="280" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad13.png" class="media" title="cinnamon-accesibilidad13.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/cinnamon-accesibilidad13.png" class="mediacenter" width="280" /></a></td>
</tr>
<tr class="even">
<td>Activado el <strong>clic al situarse encima</strong>.</td>
<td>Activado el <strong>clic secundario simulado</strong><br />
a través del botón primario.</td>
</tr>
</tbody>
</table>

Si desea buscar alguna aplicación relacionada con accesibilidad, puede <a href="./v2-instalar_aplicaciones" class="wikilink1" title="instalar_aplicaciones">buscarla por su nombre o descripción</a> e instalarlas.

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


