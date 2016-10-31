<a href="./v1-printers_management_-_manual_printers" id="recetas">Recetas</a>
=============================================================================

<a href="" id="printers_managementmanual_printers">printers_management::manual_printers</a>
-------------------------------------------------------------------------------------------

Recetas relacionadas

<a href="./v1-printers_management_-_automatic_printers" class="wikilink1" title="v1:printers_management_-_automatic_printers">printers_management::automatic_printers</a>

Esta receta permite añadir una **impresora manualmente** a un nodo o grupo.

### <a href="./v1-printers_management_-_manual_printers" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/manual_printer.png" class="media" title="manual_printer.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/manual_printer.png" class="media" /></a>

### <a href="./v1-printers_management_-_manual_printers" id="parametros">Parámetros</a>

| Parámetro                | Traducción          | Explicación                                      |
|--------------------------|---------------------|--------------------------------------------------|
| **Printer name**         | Nombre de impresora | Un nombre descriptivo para la impresora.         |
| **Printer manufacturer** | Fabricante          | Fabricante de la impresora.                      |
| **Printer model name**   | Modelo              | Modelo de la impresora.                          |
| **PPD file**             | Fichero PPD         | Nombre del fichero donde será descargado el PPD. |
| **PPD URI**              | URI del PPD         | Dirección web donde se encuentra el fichero PPD. |
| **Printer URI**          | URI de impresora    | URI a la impresora como recurso.                 |

### <a href="./v1-printers_management_-_manual_printers" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de comprobar que la impresora está instalada.


