<a href="./v1-workstation_management_-_ntp_sync" id="recetas">Recetas</a>
=========================================================================

<a href="" id="workstation_managementntp_sync">workstation_management::ntp_sync</a>
-----------------------------------------------------------------------------------

**Actualiza la fecha y la hora** usando un <a href="http://en.wikipedia.org/wiki/es:Network%20Time%20Protocol" class="interwiki iw_wp" title="http://en.wikipedia.org/wiki/es:Network Time Protocol">servidor de tiempo NTP</a>. Implica sincronizar estos valores cada vez que se ejecute el `chef-client`, con el retardo de tiempo que puede conllevar en el caso de que el servidor de hora no está disponible o haya un fallo de red.

### <a href="./v1-workstation_management_-_ntp_sync" id="asistente">Asistente</a>

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/ntp.png" class="media" title="ntp.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v1/ntp.png" class="media" /></a>

### <a href="./v1-workstation_management_-_ntp_sync" id="parametros">Parámetros</a>

| Parámetro                  | Traducción                 | Explicación                                                                   |
|----------------------------|----------------------------|-------------------------------------------------------------------------------|
| **NTP server hostname/IP** | Dirección del servidor NTP | La URL o dirección IP del servidor de tiempo NTP. Por ejemplo: `pool.ntp.org` |

### <a href="./v1-workstation_management_-_ntp_sync" id="implicaciones_de_retirar_la_receta">Implicaciones de retirar la receta</a>

Se recomienda leer los conceptos <a href="./v1-gestion_del_parque_informatico#conceptos_basicos" class="wikilink1" title="v1:gestion_del_parque_informatico">idempotencia y «desvigilancia»</a>.

GECOS deja de sincronizar la fecha y hora con el servidor de tiempo NTP.


