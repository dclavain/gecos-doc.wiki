<a href="./v1-workstation_management_-_network_management" id="recetas">Recetas</a>
===================================================================================

<a href="" id="workstation_managementnetwork_management">workstation_management::network_management</a>
-------------------------------------------------------------------------------------------------------

Permite **modificar la configuración de red** de los puestos de trabajo GECOS. Esta receta debe utilizarse cuidadosamente, ya que de cometer algún error puede dejar sin conexión a los puestos de trabajo, sin posibilidad de enviarles más recetas. La receta se aplica al inicio del sistema tras reiniciar el puesto de trabajo.

### <a href="./v1-workstation_management_-_network_management" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/network_management.png" class="media" title="network_management.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/network_management.png" class="media" /></a>

### <a href="./v1-workstation_management_-_network_management" id="parametros">Parámetros</a>

| Parámetro           | Traducción           | Explicación                                      |
|---------------------|----------------------|--------------------------------------------------|
| **Connection type** | Tipo de conexión     | El tipo de conexión: cableada, inalámbrica, etc. |
| **DHCP**            | DHCP                 | Establece si se usa DHCP o no.                   |
| **IP**              | Dirección IP         | Dirección IP del puesto.                         |
| **Gateway**         | Puerta de enlace     | Dirección de la puerta de enlace.                |
| **Netmask**         | Máscara de red       | Dirección de la máscara de red.                  |
| **DNS Server IP**   | Dirección IP del DNS | Dirección IP del DNS.                            |

### <a href="./v1-workstation_management_-_network_management" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de comprobar que la configuración de red indicada en la receta es la existente en los puestos.


