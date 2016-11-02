Políticas
=========

Navegador Web
-------------

La política **Navegador Web** permite definir favoritos, página de inicio, plugins, certificados y diversas opciones de **configuración del navegador**. Las opciones accesibles son las mismas que se presentan en el navegador abriendo about:config y la advertencia debe ser la misma: “úselas solo si está seguro de lo que está haciendo”.

### Asistente

|                                                                                                                                                                                                                                                                                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc-web_browser.png" class="media" title="gecoscc-web_browser.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc-web_browser.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-cert" class="wikilink1" title="gecoscc:politicas:cert">cert</a> y <a href="./v2-gecoscc-politicas-network" class="wikilink1" title="gecoscc:politicas:network">network</a>

Configuraciones

| Parámetro     | Descripción                                                                           |
|---------------|---------------------------------------------------------------------------------------|
| Clave         | Dato para modificar alguna configuración del navegador web.                           |
| Tipo de valor | Tenemos tres tipos de datos para elegir, texto, numérico y booleano.                  |
| cadena        | En el caso de que haya que introducir un dato tipo texto rellenaremos esta opción.    |
| numero        | En el caso de que haya que introducir un dato tipo numérico rellenaremos esta opción. |
| booleano      | En el caso de que sea del tipo activar o desactivar marcaremos esta opción.           |

Marcadores

| Parámetro | Descripción                            |
|-----------|----------------------------------------|
| Nombre    | Nombre que tendrá el marcador elegido. |
| Uri       | Dirección donde localizar el marcador. |

Certificados

| Parámetro | Descripción                               |
|-----------|-------------------------------------------|
| Nombre    | Nombre que tendrá el certificado elegido. |
| Uri       | Dirección donde localizar el certificado. |

Plugins

| Parámetro | Descripción                          |
|-----------|--------------------------------------|
| Acción    | Se podra instalar o desinstalar.     |
| Nombre    | Nombre que tendrá el plugin elegido. |
| Uri       | Dirección donde localizar el plugin. |

### Implicaciones de retirar la política

Se deja de vigilar que la configuración del navegador indicada en la política siga presente.


