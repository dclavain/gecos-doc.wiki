<a href="#instalando_el_puesto_de_trabajo_gecos" id="instalando_el_puesto_de_trabajo_gecos">Instalando el puesto de trabajo GECOS</a>
=====================================================================================================================================

<a href="#opcion_2creacion_de_memoria_usb" id="opcion_2creacion_de_memoria_usb">Opción 2: Creación de memoria USB</a>
---------------------------------------------------------------------------------------------------------------------

Todo el contenido de la memoria USB será **borrado de manera irrecuperable**.

También es posible crear una **memoria USB** para instalar GECOS en los puestos de trabajo, para ello necesitará el programa «ImageWriter» o si es un usuario avanzado puede usar el comando «dd». Si no lo tiene instalado, ejecute el siguiente comando: `sudo apt-get install usb-imagewriter`.

No basta con copiar el <a href="http://forja.guadalinex.org/webs/gecos/files/gecos-workstation-latest.iso" class="urlextern" title="http://forja.guadalinex.org/webs/gecos/files/gecos-workstation-latest.iso">fichero ISO</a> a la memoria USB, debe hacerse una copia directa «byte a byte».

<table>
<tbody>
<tr class="odd">
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/imagewriter1.png" class="media" title="imagewriter1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/imagewriter1.png" title="Paso 1: Elija la imagen ISO descargada y el dispositivo USB donde quiera grabarla." alt="Paso 1: Elija la imagen ISO descargada y el dispositivo USB donde quiera grabarla." class="mediacenter" width="300" /></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/imagewriter2.png" class="media" title="imagewriter2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/imagewriter2.png" title="Paso 2: Pulse «Escribir al dispositivo» y espere unos segundos hasta que finalice." alt="Paso 2: Pulse «Escribir al dispositivo» y espere unos segundos hasta que finalice." class="mediacenter" width="300" /></a></td>
</tr>
<tr class="even">
<td>Paso 1: Elija la imagen ISO descargada y<br />
el dispositivo USB donde quiera grabarla.</td>
<td>Paso 2: Pulse «Escribir al dispositivo» y<br />
espere unos segundos hasta que finalice.</td>
</tr>
</tbody>
</table>

Recuerde que también puede <a href="./v1-creacion_de_cd" class="wikilink1" title="v1:creacion_de_cd">crear un CD</a>.

Abra ImageWriter (Aplicaciones → Accesorios → ImageWriter), elija la imagen ISO (es posible que necesite renombrarla antes a IMG), el dispositivo USB donde desea escribir los datos y pulse «Escribir al dispositivo». Tenga en cuenta que todo el contenido de la memoria USB o pendrive será eliminado de manera irrecuperable. Tras unos segundos, la memoria USB con el sistema GECOS para puestos de trabajo quedará creada.


