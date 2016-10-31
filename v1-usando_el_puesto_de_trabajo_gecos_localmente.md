<a href="#usando_el_puesto_de_trabajo_gecos_localmente" id="usando_el_puesto_de_trabajo_gecos_localmente">Usando el puesto de trabajo GECOS localmente</a>
==========================================================================================================================================================

<a href="#gestion_basica_de_un_puesto_de_trabajo_gecos" id="gestion_basica_de_un_puesto_de_trabajo_gecos">Gestión básica de un puesto de trabajo GECOS</a>
----------------------------------------------------------------------------------------------------------------------------------------------------------

Si ha usado anteriormente un sistema GNU/Linux como Ubuntu o Guadalinex, la **gestión básica de un puesto de trabajo GECOS** es identica a estos. En caso contrario, a continuación puede aprender los aspectos básicos para gestionar el puesto localmente.

### <a href="#identificacion_login" id="identificacion_login">Identificación (login)</a>

El primer paso para poder usar el puesto de trabajo GECOS es identificarse. Para ello utilice la pantalla de autenticación que aparece al arrancar el puesto.

Si el puesto de trabajo tiene problemas con la tarjeta gráfica, es posible que arranque en **<a href="./v1-usando_el_puesto_de_trabajo_gecos_localmente_-_modo_fallback" class="wikilink1" title="v1:usando_el_puesto_de_trabajo_gecos_localmente_-_modo_fallback">Modo Fallback</a>**, que carece de ciertos efectos visuales. Vea la documentación para ese modo si se diera el caso.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario1.png" class="media" title="lam-usuario1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario1.png" title="Paso 1: Al arrancar el puesto, elija la opción «Otros». Introduzca el nombre de usuario." alt="Paso 1: Al arrancar el puesto, elija la opción «Otros». Introduzca el nombre de usuario." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario2.png" class="media" title="lam-usuario2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/lam-usuario2.png" title="Paso 2: Introduzca la contraseña para el usuario." alt="Paso 2: Introduzca la contraseña para el usuario." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Al arrancar el puesto, elija la opción<br />
«Otros». Introduzca el nombre de usuario.</td>
<td>Paso 2: Introduzca la contraseña para el usuario.</td>
</tr>
</tbody>
</table>

Deberá indicar su nombre de usuario y contraseña. El sistema intentará autenticarse con los datos introducidos, y si son correctos en pocos segundos aparecerá el escritorio.

### <a href="#manejo_del_escritorio_basico" id="manejo_del_escritorio_basico">Manejo del escritorio básico</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto4.png" class="media" title="gecos-puesto4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto4.png" title="Puesto GECOS recién instalado" alt="Puesto GECOS recién instalado" class="mediaright" width="300" /></a>

#### <a href="#barras_de_herramientas" id="barras_de_herramientas">Barras de herramientas</a>

La barra de herramientas contiene un **menú de aplicaciones**, además de la fecha y hora, indicador del consumo de batería, volumen, conexión de red y apagado del sistema.

También se acumulan las **aplicaciones abiertas** en cada momento, de modo que se puede mover de una a otra con facilidad.

#### <a href="#menu_de_aplicaciones" id="menu_de_aplicaciones">Menú de aplicaciones</a>

El **menú de aplicaciones** de un puesto de trabajo GECOS recién instalado se compone de:

-   **Accesorios**

    -   **Archivos**: el organizador de archivos y carpetas Nautilus.

    -   **Ayuda**: textos de ayuda para el escritorio.

    -   **Capturar pantalla**: programa para capturar imágenes de toda la pantalla o un área específica.

    -   **Contraseñas y claves**: el gestor de contraseñas Seahorse.

    -   **Editor de textos**: el programa gedit para editar texto plano.

    -   **Gestor de archivadores**: interfaz para manejar archivadores en formato gzip, tar, zip, y muchos más.

    -   **Terminal**: la terminal de comandos, tremendamente potente aunque requiere de algunos conocimientos.

|                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                                                                 |                                                                                                                                                                                                                                                                                                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto1.png" class="media" title="gecos-puesto1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto1.png" title="Menú «Accesorios»." alt="Menú «Accesorios»." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto2.png" class="media" title="gecos-puesto2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto2.png" title="Menú «Herramientas del sistema»." alt="Menú «Herramientas del sistema»." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto3.png" class="media" title="gecos-puesto3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto3.png" title="Menú «Internet»." alt="Menú «Internet»." class="mediacenter" width="300" /></a> |
| Menú «Accesorios».                                                                                                                                                                                                                                                                                                                  | Menú «Herramientas del sistema».                                                                                                                                                                                                                                                                                                                                | Menú «Internet».                                                                                                                                                                                                                                                                                                                |

-   **Herramientas del sistema**

    -   **Aplicaciones al inicio**: configuración de qué aplicaciones se ejecutarán automáticamente al iniciar el puesto.

    -   **Conexiones de red**: configuración de red, ya sea cableada, inalámbrica, móvil, VPN o DSL.

    -   **Configuración del sistema**: acceso directo a toda la configuración local del puesto.

    -   **Estadística de energía**: estadísticas relativas a la energía que consume el puesto.

    -   **Gestor de Paquetes Synaptic**: interfaz para instalar y desinstalar software.

<!-- -->

-   **Internet**

    -   **Navegador web Firefox**: un navegador web para Internet.

#### <a href="#busqueda_de_aplicaciones" id="busqueda_de_aplicaciones">Búsqueda de aplicaciones</a>

La interfaz incluye un buscador de aplicaciones para que le resulte más fácil encontrar el programa que esté buscando. Simplemente introduzca su nombre y podrá encontrar las aplicaciones instalas o abiertas que coincidan.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-vistazo.png" class="media" title="gecos-vistazo.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-vistazo.png" title="Paso 1: Haga click en el icono «Vistazo» de la esquina inferior izquierda." alt="Paso 1: Haga click en el icono «Vistazo» de la esquina inferior izquierda." class="media" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto6.png" class="media" title="gecos-puesto6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto6.png" title="Paso 2: Teclee el nombre o tipo de la aplicación a buscar. En este caso un «navegador» web." alt="Paso 2: Teclee el nombre o tipo de la aplicación a buscar. En este caso un «navegador» web." class="media" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto7.png" class="media" title="gecos-puesto7.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto7.png" title="Paso 3: Elija alguna de las que aparecen. Aparece «Firefox» como resultado." alt="Paso 3: Elija alguna de las que aparecen. Aparece «Firefox» como resultado." class="media" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Haga click en el icono «Vistazo»<br />
de la esquina inferior izquierda.</td>
<td>Paso 2: Teclee el nombre o tipo de la aplicación<br />
a buscar. En este caso un «navegador» web.</td>
<td>Paso 3: Elija alguna de las que aparecen.<br />
Aparece «Firefox» como resultado.</td>
</tr>
</tbody>
</table>

#### <a href="#escritorios_o_areas_de_trabajo_adicionales" id="escritorios_o_areas_de_trabajo_adicionales">Escritorios o áreas de trabajo adicionales</a>

Además del escritorio actual, usted dispone de tres escritorios o áreas de trabajo adicionales donde también puede abrir aplicaciones y ventanas. Puede cambiar de área de trabajo rápidamente pulsando uno de los cuatro cuadrados de la esquina inferior derecha de la pantalla.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gnome3-multiple.png" class="media" title="gnome3-multiple.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gnome3-multiple.png" title="Haciendo click en «Vistazo» puede ver los escritorios múltiples." alt="Haciendo click en «Vistazo» puede ver los escritorios múltiples." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-escritorios2.png" class="media" title="gecos-escritorios2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-escritorios2.png" title="En el escritorio 1 está abierto un editor de textos y Nautilus navegando la carpeta personal." alt="En el escritorio 1 está abierto un editor de textos y Nautilus navegando la carpeta personal." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-escritorios3.png" class="media" title="gecos-escritorios3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-escritorios3.png" title="Y en el escritorio 2 hay una terminal." alt="Y en el escritorio 2 hay una terminal." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Haciendo click en «Vistazo» puede ver los<br />
escritorios múltiples.</td>
<td>En el escritorio 1 está abierto un editor de textos<br />
y Nautilus navegando la carpeta personal.</td>
<td>Y en el escritorio 2 hay una terminal.</td>
</tr>
</tbody>
</table>

En el ejemplo, hay tres aplicaciones funcionando, dos de ellas en un escritorio y la tercera en otro. Si se fija, los cuadrados de la esquina inferior derecha representan una miniatura de las aplicaciones abiertas.

### <a href="#atajos_de_teclado" id="atajos_de_teclado">Atajos de teclado</a>

A continuación se detallan los atajos de teclado que están disponibles y las funciones que realizan:

| Atajo                              | Función                                                    |
|------------------------------------|------------------------------------------------------------|
| **Imprimir**                       | Capturar la pantalla.                                      |
| **Alt + Imprimir**                 | Capturar una ventana.                                      |
| **Ctrl + Alt + T**                 | Lanzar una terminal.                                       |
| **Mayús + Ctrl + Alt + Izquierda** | Mover la ventana un área de trabajo a la izquierda.        |
| **Mayús + Ctrl + Alt + Derecha**   | Mover la ventana un área de trabajo a la derecha.          |
| **Mayús + Ctrl + Alt + Arriba**    | Subir la ventana un área de trabajo.                       |
| **Mayús + Ctrl + Alt + Abajo**     | Bajar la ventana un área de trabajo.                       |
| **Alt+Tab**                        | Moverse entre aplicaciones.                                |
| **Ctrl+Alt+Tab**                   | Cambiar entre controles del sistema.                       |
| **Alt+Escape**                     | Cambiar ventanas directamente.                             |
| **Alt+F6**                         | Moverse entre las ventanas de una aplicación directamente. |
| **Ctrl+Alt+Escape**                | Moverse entre los controles del sistema directamente.      |
| **Ctrl+Alt+Supr**                  | Cerrar sesión.                                             |
| **Ctrl+Alt+L**                     | Bloquear pantalla.                                         |
| **Alt+Espacio**                    | Activar el menú de la ventana.                             |
| **Alt+F10**                        | Maximizar la ventana.                                      |
| **Alt+F5**                         | Restablecer la ventana.                                    |
| **Ctrl+Alt+S**                     | Cambiar el estado de enrollado.                            |
| **Alt+F4**                         | Cerrar la ventana.                                         |
| **Alt+F9**                         | Minimizar la ventana.                                      |
| **Alt+F7**                         | Mover la ventana.                                          |
| **Alt+F8**                         | Redimensionar la ventana.                                  |

Para modificar los atajos de teclado, vaya al menú «Herramientas del sistema», luego a «Configuración del sistema», después a «Teclado» y por último a la pestaña «Atajos». También puede añadir atajos nuevos.

### <a href="#personalizacion" id="personalizacion">Personalización</a>

#### <a href="#cambiar_fondo_de_escritorio" id="cambiar_fondo_de_escritorio">Cambiar fondo de escritorio</a>

Puede **cambiar el fondo de escritorio** del puesto por uno de su preferencia, simplemente abra el diálogo «Cambiar el fondo del escritorio» y elija la imagen deseada entre las disponibles o una de su disco duro.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-fondo1.png" class="media" title="cambiar-fondo1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-fondo1.png" title="Paso 1: Haga click derecho sobre el escritorio y elija «Cambiar el fondo del escritorio»." alt="Paso 1: Haga click derecho sobre el escritorio y elija «Cambiar el fondo del escritorio»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-fondo2.png" class="media" title="cambiar-fondo2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-fondo2.png" title="Paso 2: En esta ventana puede elegir uno de los fondos disponibles o agregar otro con el botón +." alt="Paso 2: En esta ventana puede elegir uno de los fondos disponibles o agregar otro con el botón +." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-fondo3.png" class="media" title="cambiar-fondo3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-fondo3.png" title="Paso 3: Cuando se haya decidido por uno de ellos, cierre la ventana y el fondo se habrá cambiado." alt="Paso 3: Cuando se haya decidido por uno de ellos, cierre la ventana y el fondo se habrá cambiado." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Haga click derecho sobre el escritorio<br />
y elija «Cambiar el fondo del escritorio».</td>
<td>Paso 2: En esta ventana puede elegir uno de los<br />
fondos disponibles o agregar otro con el botón +.</td>
<td>Paso 3: Cuando se haya decidido por uno de ellos,<br />
cierre la ventana y el fondo se habrá cambiado.</td>
</tr>
</tbody>
</table>

#### <a href="#cambiar_tema_de_escritorio" id="cambiar_tema_de_escritorio">Cambiar tema de escritorio</a>

Puede **cambiar el tema de escritorio** para que el puesto de trabajo GECOS tenga un aspecto diferente en cuanto a colores, iconos, etc.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-tema1.png" class="media" title="cambiar-tema1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-tema1.png" title="Paso 1: Haga click derecho sobre el escritorio y elija «Cambiar el fondo del escritorio»." alt="Paso 1: Haga click derecho sobre el escritorio y elija «Cambiar el fondo del escritorio»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-tema2.png" class="media" title="cambiar-tema2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-tema2.png" title="Paso 2: En esta ventana puede elegir uno de los temas disponibles." alt="Paso 2: En esta ventana puede elegir uno de los temas disponibles." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-tema3.png" class="media" title="cambiar-tema3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/cambiar-tema3.png" title="Paso 3: Cuando lo haya elegido, cierre la ventana. El diseño de la intefaz habrá cambiado." alt="Paso 3: Cuando lo haya elegido, cierre la ventana. El diseño de la intefaz habrá cambiado." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Haga click derecho sobre el escritorio<br />
y elija «Cambiar el fondo del escritorio».</td>
<td>Paso 2: En esta ventana puede elegir uno de<br />
los temas disponibles.</td>
<td>Paso 3: Cuando lo haya elegido, cierre la ventana.<br />
El diseño de la intefaz habrá cambiado.</td>
</tr>
</tbody>
</table>

### <a href="#programas_basicos_incluidos" id="programas_basicos_incluidos">Programas básicos incluidos</a>

El puesto de trabajo GECOS cuenta con un software base reducido. **Si necesita más aplicaciones, podrá instalarlas desde el Gesto de paquetes Synaptic** o, lo que es más recomendable, a través del servidor GECOS con Kitchen. La siguiente es una lista de las aplicaciones base por defecto:

-   Utilidades de particionado

-   Entorno de Escritorio

-   Diálogo de primer arranque (First-Boot) para la primera configuración y enlazado al servidor GECOS

-   Utilidades de red (la red es fundamental para la gestión centralizada) incluyendo wireless y 3G

-   Navegador web

-   Runtimes Java, Perl, Python, Mono

-   Generador de Informes de diagnóstico

-   Soporte para la conexión a LDAP y Active Directory

-   Utilidades de diagnóstico LDAP

-   Soporte para OpenDNIe/@Firma

-   Comandos para configuración y diagnóstico: vim, joe, htop, iotop, iftop, powertop, nmap, netcat, clonezilla, rsync, wget, curl, rar, p7zip, minicom, comgt, wmctrl, dconf-tools (o dconf-editor)

### <a href="#administracion_del_puesto_autonomo" id="administracion_del_puesto_autonomo">Administración del puesto autónomo</a>

#### <a href="#instalacion_desinstalacion_de_software" id="instalacion_desinstalacion_de_software">Instalación/Desinstalación de software</a>

El puesto de trabajo GECOS incluye el gestor de paquetes Synaptic (o «Centro de software») que le permite instalar y desinstalar software. Contiene un listado muy completo de aplicaciones de todo tipo. Puede buscarlas a través de su nombre o de la funcionalidad que realizan.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic1.png" class="media" title="gecos-synaptic1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic1.png" title="Paso 1: Abra el «Gestor de paquetes Synaptic» desde el menú «Herramientas del sistema»." alt="Paso 1: Abra el «Gestor de paquetes Synaptic» desde el menú «Herramientas del sistema»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic2.png" class="media" title="gecos-synaptic2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic2.png" title="Paso 2: Se abre Synaptic. Pulse en «Buscar»." alt="Paso 2: Se abre Synaptic. Pulse en «Buscar»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic3.png" class="media" title="gecos-synaptic3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic3.png" title="Paso 3: Busque la aplicación deseada. En este caso «Pidgin» para mensajería instantánea." alt="Paso 3: Busque la aplicación deseada. En este caso «Pidgin» para mensajería instantánea." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Abra el «Gestor de paquetes Synaptic»<br />
desde el menú «Herramientas del sistema».</td>
<td>Paso 2: Se abre Synaptic. Pulse en «Buscar».</td>
<td>Paso 3: Busque la aplicación deseada. En este<br />
caso «Pidgin» para mensajería instantánea.</td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic4.png" class="media" title="gecos-synaptic4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic4.png" title="Paso 4: Haga doble click sobre la aplicación a instalar." alt="Paso 4: Haga doble click sobre la aplicación a instalar." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic5.png" class="media" title="gecos-synaptic5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic5.png" title="Paso 5: Un aviso indica que hay dependencias que resolver. Acepte." alt="Paso 5: Un aviso indica que hay dependencias que resolver. Acepte." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic6.png" class="media" title="gecos-synaptic6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic6.png" title="Paso 6: Se marcan todas las dependencias." alt="Paso 6: Se marcan todas las dependencias." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Haga doble click sobre la aplicación<br />
a instalar.</td>
<td>Paso 5: Un aviso indica que hay dependencias<br />
que resolver. Acepte.</td>
<td>Paso 6: Se marcan todas las dependencias.</td>
</tr>
</tbody>
</table>

|                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                                                                                                                           |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic7.png" class="media" title="gecos-synaptic7.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic7.png" title="Paso 7: Haga click en aplicar y acepte." alt="Paso 7: Haga click en aplicar y acepte." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic8.png" class="media" title="gecos-synaptic8.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic8.png" title="Paso 8: Espere unos instantes a que se instale todo." alt="Paso 8: Espere unos instantes a que se instale todo." class="mediacenter" width="300" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic9.png" class="media" title="gecos-synaptic9.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic9.png" title="Paso 9: Un aviso indicará que todo ha salido bien." alt="Paso 9: Un aviso indicará que todo ha salido bien." class="mediacenter" width="300" /></a> |
| Paso 7: Haga click en aplicar y acepte.                                                                                                                                                                                                                                                                                                                                             | Paso 8: Espere unos instantes a que se instale todo.                                                                                                                                                                                                                                                                                                                                                          | Paso 9: Un aviso indicará que todo ha salido bien.                                                                                                                                                                                                                                                                                                                                                        |

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic10.png" class="media" title="gecos-synaptic10.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic10.png" title="Paso 10: El recuadro de la aplicación ahora se muestra en verde." alt="Paso 10: El recuadro de la aplicación ahora se muestra en verde." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic11.png" class="media" title="gecos-synaptic11.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-synaptic11.png" title="Paso 11: Puede abrir la aplicación desde el menú." alt="Paso 11: Puede abrir la aplicación desde el menú." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 10: El recuadro de la aplicación ahora se<br />
muestra en verde.</td>
<td>Paso 11: Puede abrir la aplicación desde el menú.</td>
</tr>
</tbody>
</table>

#### <a href="#gestion_de_usuarios" id="gestion_de_usuarios">Gestión de usuarios</a>

Puede hacer gestiones con los usuarios locales, por ejemplo dar de alta, de baja o modificarlos. Para ello debe acceder al apartado «Cuentas de usuario» del siguiente modo.

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto2.png" class="media" title="gecos-puesto2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto2.png" title="Paso 1: Vaya a menú «Herramientas del sistema», «Configuración del sistema»." alt="Paso 1: Vaya a menú «Herramientas del sistema», «Configuración del sistema»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios2.png" class="media" title="usuarios2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios2.png" title="Paso 2: Elija «Cuentas de usuario»." alt="Paso 2: Elija «Cuentas de usuario»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios3.png" class="media" title="usuarios3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios3.png" title="Paso 3: Haga click en «Desbloquear» en introduzca la contraseña." alt="Paso 3: Haga click en «Desbloquear» en introduzca la contraseña." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Vaya a menú «Herramientas del sistema»,<br />
«Configuración del sistema».</td>
<td>Paso 2: Elija «Cuentas de usuario».</td>
<td>Paso 3: Haga click en «Desbloquear» en introduzca<br />
la contraseña.</td>
</tr>
</tbody>
</table>

##### <a href="" id="dar_de_alta_un_usuario">Dar de alta un usuario</a>

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios4.png" class="media" title="usuarios4.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios4.png" title="Paso 1: Haga click en el botón + para crear un usuario." alt="Paso 1: Haga click en el botón + para crear un usuario." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios5.png" class="media" title="usuarios5.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios5.png" title="Paso 2: Rellene los campos y elija el tipo de cuenta: estándar o administrador." alt="Paso 2: Rellene los campos y elija el tipo de cuenta: estándar o administrador." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios6.png" class="media" title="usuarios6.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios6.png" title="Paso 3: La cuenta queda creada, pero debe activarla. Haga click sobre «Cuenta desactivada» para cambiar esto." alt="Paso 3: La cuenta queda creada, pero debe activarla. Haga click sobre «Cuenta desactivada» para cambiar esto." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Haga click en el botón + para crear<br />
un usuario.</td>
<td>Paso 2: Rellene los campos y elija el tipo<br />
de cuenta: estándar o administrador.</td>
<td>Paso 3: La cuenta queda creada, pero debe<br />
activarla. Haga click sobre «Cuenta desactivada»<br />
para cambiar esto.</td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios7.png" class="media" title="usuarios7.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios7.png" title="Paso 4: Elija «Establecer una contraseña ahora» e introduzca una contraseña fuerte." alt="Paso 4: Elija «Establecer una contraseña ahora» e introduzca una contraseña fuerte." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios8.png" class="media" title="usuarios8.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios8.png" title="Paso 5: Tras hacer click en «Cambiar» la cuenta está ya activa." alt="Paso 5: Tras hacer click en «Cambiar» la cuenta está ya activa." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios9.png" class="media" title="usuarios9.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/usuarios9.png" title="Paso 6: Intente loguearse con la cuenta recién creada." alt="Paso 6: Intente loguearse con la cuenta recién creada." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 4: Elija «Establecer una contraseña ahora»<br />
e introduzca una contraseña fuerte.</td>
<td>Paso 5: Tras hacer click en «Cambiar» la cuenta está<br />
ya activa.</td>
<td>Paso 6: Intente loguearse con la cuenta<br />
recién creada.</td>
</tr>
</tbody>
</table>

##### <a href="" id="modificar_un_usuario">Modificar un usuario</a>

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-modificar-pass1.png" class="media" title="fallback-modificar-pass1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-modificar-pass1.png" title="Paso 1: Elija el usuario y haga click en el campo a modificar." alt="Paso 1: Elija el usuario y haga click en el campo a modificar." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-modificar-pass2.png" class="media" title="fallback-modificar-pass2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-modificar-pass2.png" title="Paso 2: Cambie los datos y confirme." alt="Paso 2: Cambie los datos y confirme." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-modificar-pass3.png" class="media" title="fallback-modificar-pass3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-modificar-pass3.png" title="Paso 3: El usuario queda modificado." alt="Paso 3: El usuario queda modificado." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Elija el usuario y haga click en el<br />
campo a modificar.</td>
<td>Paso 2: Cambie los datos y confirme.</td>
<td>Paso 3: El usuario queda modificado.</td>
</tr>
</tbody>
</table>

##### <a href="" id="dar_de_baja_a_un_usuario">Dar de baja a un usuario</a>

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-eliminar-usuario1.png" class="media" title="fallback-eliminar-usuario1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-eliminar-usuario1.png" title="Paso 1: Elija el usuario a eliminar y haga click en el botón «-»." alt="Paso 1: Elija el usuario a eliminar y haga click en el botón «-»." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-eliminar-usuario2.png" class="media" title="fallback-eliminar-usuario2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-eliminar-usuario2.png" title="Paso 2: Escoja entre eliminar o mantener los ficheros." alt="Paso 2: Escoja entre eliminar o mantener los ficheros." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-eliminar-usuario3.png" class="media" title="fallback-eliminar-usuario3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/fallback-eliminar-usuario3.png" title="Paso 3: El usuario queda eliminado." alt="Paso 3: El usuario queda eliminado." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Elija el usuario a eliminar y haga<br />
click en el botón «-».</td>
<td>Paso 2: Escoja entre eliminar o mantener<br />
los ficheros.</td>
<td>Paso 3: El usuario queda eliminado.</td>
</tr>
</tbody>
</table>

### <a href="#apagado" id="apagado">Apagado</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto9.png" class="media" title="gecos-puesto9.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto9.png" title="Elija entre suspender, reiniciar o apagar." alt="Elija entre suspender, reiniciar o apagar." class="mediaright" width="300" /></a> <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto8.png" class="media" title="gecos-puesto8.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/gecos-puesto8.png" title="El menú hay un apartado llamado «Apagar»." alt="El menú hay un apartado llamado «Apagar»." class="mediaright" width="300" /></a> Las operaciones básicas son suspender, reiniciar y apagar:

-   **Suspender**: el puesto de trabajo entra en modo ahorro de energía. Cuando quiera reanudarlo, pulse alguna tecla o mueva el ratón.

-   **Reiniciar**: se cierran todas las aplicaciones y el sistema, para volver a iniciarse unos instantes después.

-   **Apagar**: apaga el puesto completamente.

Además puede:

-   **Hibernar**: congela el estado actual del puesto de trabajo y se apaga. La próxima vez que se inicie el puesto, reanudará todas las aplicaciones al estado en el que se encontraban justo antes de hibernar.

-   **Cerrar sesión**: cierra la sesión abierta actualmente. Para entrar de nuevo hay que volver a introducir usuario y contraseña.

-   **Cambiar de usuario**: mantiene en segundo plano al usuario actual y pide autenticación para otro.

-   **Bloquear pantalla**: bloquea el sistema para que nadie pueda usar el puesto de trabajo a menos que conozca la contraseña del usuario actual.


