Políticas
=========

VPN de FortiClient
------------------

La política **VPN de FortiClient** permite **configurar una conexión VPN**.

### Asistente

|                                                                                                                                                                                                                                                                                                                                |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-vpn.png" class="media" title="gecoscc:politicas:gecoscc-vpn.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-vpn.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-cert" class="wikilink1" title="gecoscc:politicas:cert">cert</a> y <a href="./v2-gecoscc-politicas-web_browser" class="wikilink1" title="gecoscc:politicas:web_browser">web_browser</a>

Conexiones

| Parámetro | Descripción                                          |
|-----------|------------------------------------------------------|
| Nombre    | Nombre que asignamos a nuestra configuración de VPN. |
| Servidor  | Servidor VPN.                                        |
| Puerto    | Puerto de nuestra conexión VPN.                      |

| Parámetro         | Descripción                          |
|-------------------|--------------------------------------|
| Servidor Proxy    | Dirección de nuestro Servidor Proxy. |
| Puerto del Proxy  | Puerto de nuestro servidor Proxy.    |
| Usuario del Proxy | Usuario de nuestro servidor Proxy.   |

|                     |                                                |
|---------------------|------------------------------------------------|
| Arranque automático | Activación automatica de nuestro servidor VPN. |

|                          |                                                  |
|--------------------------|--------------------------------------------------|
| Frecuencia del keepalive | Intervalo para comprobar el estado del servidor. |

### Implicaciones de retirar la política

Se deja de vigilar que la conexión VPN este configurada tal y como se indica en la política.


