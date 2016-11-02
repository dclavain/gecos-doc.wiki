cookbook-gecoscc-ui
===================

Cookbook de Chef lanzado por el script de <a href="./v2-gecoscc-dev-gecoscc-chef-server-repo" class="wikilink1" title="gecoscc-dev:gecoscc-chef-server-repo">gecoscc-chef-server-repo</a> que instala un <a href="./v2-gecoscc-dev-gecoscc-ui" class="wikilink1" title="gecoscc-dev:gecoscc-ui">gecoscc-ui</a> automáticamente.

`attributes/backend.rb` contiene varios parámetros a revisar, como la versión a instalar y las urls de conexión a MongoDB y Chef.

`templates/default` contiene las plantillas para generar los ficheros de configuración de la aplicación, de Nginx y de Supervisord con los valores por defecto habituales para un servidor básico.

`recipes/backend.rb` es la receta que realiza la instalación:

-   Instala y configura MongoDB, Nginx y Supervisord

-   Crea un entorno virtual de Python

-   Instala la aplicación web

-   Configura el firewall del servidor

Código fuente: <a href="https://github.com/gecos-team/cookbook-gecosccui" class="uri" class="urlextern" title="https://github.com/gecos-team/cookbook-gecosccui">https://github.com/gecos-team/cookbook-gecosccui</a>


