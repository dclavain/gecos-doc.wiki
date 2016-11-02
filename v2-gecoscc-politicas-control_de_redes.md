Control de redes
----------------

Administración de red
---------------------

La política **Administración de red** permite **configurar las conexiones de red** ya se cableada, inalámbrica, GSM, VPN y también parámetros de proxy.

### Asistente

|                                                                                                                                                                                                                                                                                      |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc-network.png" class="media" title="gecoscc-network.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc-network.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-cert" class="wikilink1" title="gecoscc:politicas:cert">cert</a> y <a href="./v2-gecoscc-politicas-web_browser" class="wikilink1" title="gecoscc:politicas:web_browser">web_browser</a>

| Parámetro        | Descripción                                                                                                              |
|------------------|--------------------------------------------------------------------------------------------------------------------------|
| Nombre de la red | Nombre que asignamos a nuestra red.                                                                                      |
| Tipo de conexión | Tendremos a elegir entre wired “Cableada” o wireless “inalámbrica”.                                                      |
| Dirección MAC    | Deberemos proporcionar la dirección MAC de nuestra interfaz de red .                                                     |
| DHCP             | Dependiendo si la activamos o no, podremos asignar nuestros datos manualmente o que nos lo proporcione un servidor DHCP. |

Propiedades desactivadas de DHCP

| Parámetro        | Descripción                                 |
|------------------|---------------------------------------------|
| DNS              | Dirección de un servidor DNS.               |
| Máscara de red   | Proporciona una mascara de red al equipo.   |
| Dirección IP     | Proporciona una dirección IP al equipo.     |
| Puerta de enlace | Proporciona una puerta de enlace al equipo. |

Configuración Wireless

| Parámetro | Descripción                                    |
|-----------|------------------------------------------------|
| ESSID     | Es el nombre que se le asignara a la red wifi. |

Configuración de Seguridad

| Parámetro             | Descripción                                                          |
|-----------------------|----------------------------------------------------------------------|
| Tipo de seguridad     | Puede elegir entre distintos tipos de seguridad como WEP, WPA y más. |
| Tipo de autenticación | Puede elegir entre OpenSystem y SharedKey.                           |
| Contraseña            | Contraseña para el tipo de seguridad para WEP o WPA.                 |
| Nombre de usuario     | Usuario para el modo LEAP.                                           |
| Contraseña            | Contraseña para el modo LEAP.                                        |

### Implicaciones de retirar la política

Se deja de vigilar que las conexiones de red estén configuradas tal y como se indica en la política.


