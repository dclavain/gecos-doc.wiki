Manual de Guadalinex
====================

¿Qué es Guadalinex?
-------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex_logo.png" class="media" title="guadalinex_logo.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex_logo.png" class="mediaright" width="200" /></a> **Guadalinex** es un **sistema operativo** y un conjunto de aplicaciones que hacen su ordenador más **útil, potente y seguro**. Está basado en **software libre**, por lo que puede usarlo, compartirlo, modificarlo como desee y adaptarlo a sus necesidades. Guadalinex es un proyecto impulsado por la **Junta de Andalucía**.

Requisitos
----------

Existen **dos versiones de Guadalinex** disponibles, una **ligera** o **Lite** para equipos con prestaciones reducidas y una **completa** o **Integral** para equipos más potentes. La diferencia entre ambas es el entorno de escritorio utilizado (LXDE para la versión Lite y Cinnamon para la Integral) y el número de aplicaciones que vienen instaladas de serie. No obstante, con posterioridad podrá <a href="#instalaci%C3%B3n-de-aplicaciones" class="wikilink1" title="guadalinex:indice ↵">instalar o desinstalar las aplicaciones</a> que desee.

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

Grabación de Guadalinex en un DVD o memoria USB
-----------------------------------------------

**Antes de <a href="#probar-guadalinex-sin-instalarlo" class="wikilink1" title="guadalinex:indice ↵">probar</a> o <a href="#instalaci%C3%B3n-de-guadalinex" class="wikilink1" title="guadalinex:indice ↵">instalar Guadalinex</a>** en su equipo, necesita **grabar** en un <a href="./v2-grabar_en_un_soporte#opci%C3%B3n-1-grabaci%C3%B3n-en-un-dvd" class="wikilink1" title="grabar_en_un_soporte">DVD</a> o <a href="./v2-grabar_en_un_soporte#opci%C3%B3n-2-grabaci%C3%B3n-en-una-memoria-usb" class="wikilink1" title="grabar_en_un_soporte">memoria USB</a> el fichero `.iso` que ha descargado. No sirve arrastrar directamente el fichero al dispositivo, debe grabarlo de un modo especial. (<a href="./v2-grabar_en_un_soporte" class="wikilink1" title="grabar_en_un_soporte">Seguir leyendo...</a>)

Probar Guadalinex sin instalarlo
--------------------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-lite1.png" class="media" title="guadalinex:probar-guadalinex-lite1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/guadalinex/probar-guadalinex-lite1.png" title="Puede escoger entre probar o instalar Guadalinex" alt="Puede escoger entre probar o instalar Guadalinex" class="mediaright" width="250" /></a> Puede **probar Guadalinex** en su equipo **sin necesidad de instalarlo** y **sin riesgo** alguno. Esto puede servirle para comprobar que Guadalinex es compatible con su ordenador o simplemente para descubrir cómo es el sistema operativo. (<a href="./v2-guadalinex-probar" class="wikilink1" title="guadalinex:probar">Seguir leyendo...</a>)

Instalación de Guadalinex
-------------------------

La **instalación de Guadalinex** es sencilla, un asistente le guiará durante todo el proceso. Se le pedirá que indique el idioma, en que zona del disco duro se instalará, franja horaria, distribución de teclado y otras opciones. (<a href="./v2-guadalinex-instalar" class="wikilink1" title="guadalinex:instalar">Seguir leyendo...</a>)

Manejo del escritorio
---------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-escritorio.png" class="media" title="desktops:cinnamon-escritorio.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-escritorio.png" title="Escritorio Cinnamon" alt="Escritorio Cinnamon" class="mediaright" width="250" /></a> El **manejo del escritorio** y sus características variarán en función de si ha escogido la versión Lite o Integral:

-   **<a href="./v2-desktops-lxde" class="wikilink1" title="desktops:lxde">Lite</a>**: utiliza el entorno de **escritorio LXDE** que es más ligero.

-   **<a href="./v2-desktops-cinnamon" class="wikilink1" title="desktops:cinnamon">Integral</a>**: emplea el entorno de **escritorio Cinnamon** que incluye más opciones.

Aprenderá a usarlo y a realizar todas las acciones que le ayudarán en su día a día. Todos los elementos del escritorio son altamente configurables.

Aplicaciones y componentes incluidos
------------------------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-escritorio3.png" class="media" title="desktops:cinnamon-escritorio3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-escritorio3.png" title="Menú de aplicaciones del escritorio Cinnamon" alt="Menú de aplicaciones del escritorio Cinnamon" class="mediaright" width="250" /></a> Las **aplicaciones y componentes incluidos** en la versión Lite e Integral son diferentes:

-   **<a href="./v2-desktops-lxde_aplicaciones" class="wikilink1" title="desktops:lxde_aplicaciones">Lite</a>**: viene con un **número reducido** de aplicaciones instaladas que cubre las necesidades más usuales. Podrá trabajar con documentos ofimáticos, navegar por Internet, enviar y recibir correo electrónico, explorar sus ficheros y ejecutar comandos. Si necesita más aplicaciones, puede escogerlas desde el catálogo e instalar las que desee.

-   **<a href="./v2-desktops-cinnamon_aplicaciones" class="wikilink1" title="desktops:cinnamon_aplicaciones">Integral</a>**: incorpora de serie una **gran variedad** de aplicaciones de oficina, gráficos, Internet, sonido y vídeo.

Si cuenta con acceso de administrador podrá <a href="#instalaci%C3%B3n-de-aplicaciones" class="wikilink1" title="guadalinex:indice ↵">instalar más aplicaciones</a> o eliminar las que no necesite.

Instalación de aplicaciones
---------------------------

La **instalación de aplicaciones** es sencilla y puede realizarse de varias maneras. Si desea hacerlo de forma visual puede usar **Synaptic** o **gdebi-gtk**, mientras que si prefiere la **consola** puede emplear el comando `apt-get` o `gdebi`. (<a href="./v2-instalar_aplicaciones" class="wikilink1" title="instalar_aplicaciones">Seguir leyendo...</a>)

Opciones de accesibilidad
-------------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-tecladoenpantalla.png" class="media" title="desktops:cinnamon-tecladoenpantalla.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/desktops/cinnamon-tecladoenpantalla.png" title="Teclado en pantalla." alt="Teclado en pantalla." class="mediaright" width="250" /></a> Guadalinex cuenta con diversas **opciones de accesibilidad** que mejoran la usabilidad del sistema para personas con discapacidad. Se pueden configurar opciones **visuales** (contraste, tamaño de texto), de **sonido** (alertas), **teclado** (en pantalla, velocidad de repetición) y otras. (<a href="./v2-accesibilidad" class="wikilink1" title="accesibilidad">Seguir leyendo...</a>)

Solución de problemas
---------------------

Durante el uso del sistema se le puede presentar algún problema. A continuación se describen posibles **soluciones a los problemas** más frecuentes:

-   **<a href="./v2-solucion_de_problemas#problemas-de-pantalla" class="wikilink1" title="solucion_de_problemas">Problemas de pantalla</a>**

-   **<a href="./v2-solucion_de_problemas#problemas-de-red" class="wikilink1" title="solucion_de_problemas">Problemas de red</a>**

-   **<a href="./v2-solucion_de_problemas#problemas-de-rendimiento" class="wikilink1" title="solucion_de_problemas">Problemas de rendimiento</a>**

-   **<a href="./v2-solucion_de_problemas#problemas-de-sonido" class="wikilink1" title="solucion_de_problemas">Problemas de sonido</a>**

También le proporcionamos unas nociones de <a href="./v2-solucion_de_problemas#comandos-para-diagn%C3%B3stico" class="wikilink1" title="solucion_de_problemas">comandos útiles para diagnóstico</a>. Para problemas no incluidos en este manual puede consultar la ayuda de cada aplicación (disponible generalmente en el **menú Ayuda** o pulsando la tecla **F1**). También puede preguntar en los <a href="http://www.guadalinex.org/participa/foros" class="urlextern" title="http://www.guadalinex.org/participa/foros">foros</a>.


