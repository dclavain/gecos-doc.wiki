Elementos
=========

Los **elementos** disponibles en GECOS Centro de Control se clasifican en los siguientes tipos:

-   **<a href="#puestos-de-trabajo" class="wikilink1" title="gecoscc:elementos ↵">Puestos de trabajo</a>**: las máquinas donde se identifican y trabajan los usuarios. Estos elementos son creados automáticamente cuando un puesto de trabajo se vincula con GECOS Centro de Control.

-   **<a href="#usuarios" class="wikilink1" title="gecoscc:elementos ↵">Usuarios</a>**: las personas que pueden identificarse y trabajar en los puestos de trabajo.

-   **<a href="#unidades-organizativas" class="wikilink1" title="gecoscc:elementos ↵">Unidades organizativas</a>**: estructura que contiene a los demás elementos.

-   **<a href="#grupos" class="wikilink1" title="gecoscc:elementos ↵">Grupos</a>**: estructura para organizar elementos que compartan alguna característica.

-   **<a href="#impresoras" class="wikilink1" title="gecoscc:elementos ↵">Impresoras</a>**: dispositivos de impresión.

-   **<a href="#almacenamientos-remotos" class="wikilink1" title="gecoscc:elementos ↵">Almacenamientos remotos</a>**: sistemas de almacenamiento en red.

-   **<a href="#repositorios-de-software" class="wikilink1" title="gecoscc:elementos ↵">Repositorios de software</a>**: catálogos de aplicaciones para su uso por los puestos de trabajo.

Crear la primera unidad organizativa
------------------------------------

Para comenzar a ordenar su parque informático, debería **crear una primera unidad organizativa**.

|                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                            |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-crearou1.png" class="media" title="gecoscc:gecoscc-crearou1.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-crearou1.png" class="media" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-crearou2.png" class="media" title="gecoscc:gecoscc-crearou2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-crearou2.png" class="media" width="280" /></a> | <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-crearou3.png" class="media" title="gecoscc:gecoscc-crearou3.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-crearou3.png" class="media" width="280" /></a> |
| Paso 1: Haga clic en «Añadir nueva OU raiz», rellene los campos y guárdelos.                                                                                                                                                                                                                               | Paso 2: Haga clic en «Aplicar cambios» para aplicarlos.                                                                                                                                                                                                                                                    | Paso 3: La nueva unidad organizativa queda creada, lista para añadirle elementos.                                                                                                                                                                                                                          |

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-crearelemento.png" class="media" title="gecoscc:gecoscc-crearelemento.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-crearelemento.png" class="mediaright" width="100" /></a> Para **añadir** alguno de los **elementos** disponibles (excepto los puestos de trabajo que se crean solos al vincularlos), haga clic sobre la flecha situada junto al nombre de la unidad organizativa. En el desplegable elija «Añadir nuevo».

|                                                                                                                                                                                                                                                                                                                                                                       |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos.png" class="media" title="gecoscc:elementos.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos.png" title="El menú de creación de elementos" alt="El menú de creación de elementos" class="media" width="600" /></a> |
| El menú de creación de elementos.                                                                                                                                                                                                                                                                                                                                     |

Puede organizarlos a su vez en unidades organizativas y grupos conformando un árbol. Podrá aplicar <a href="./v2-gecoscc-politicas" class="wikilink1" title="gecoscc:politicas">políticas</a> sobre ellos individualmente o sobre conjuntos de ellos.

Puestos de trabajo
------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-computer2.png" class="media" title="gecoscc:elementos-computer2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-computer2.png" title="Hardware del puesto inventariado automáticamente" alt="Hardware del puesto inventariado automáticamente" class="mediaright" width="250" /></a> Los **puestos de trabajo** son las máquinas donde se identifican y trabajan los usuarios. La información que se puede guardar sobre ellos es el nombre, tipo, número de registro y grupos.

Además, cierta información es **inventariada automáticamente** por GECOS Centro de Control, como los usuarios que se han conectado alguna vez, el tiempo que lleva en funcionamiento, la última ejecución de políticas y el fabricante y modelo del equipo. Entre las características que se recopilan están el modelo de CPU, memoria RAM, tarjeta gráfica y discos duros.

Estos elementos son creados automáticamente cuando un puesto de trabajo se vincula a través del <a href="./v2-gecos-tec-firstboot" class="wikilink1" title="gecos-tec:firstboot">Asistente de Configuración de GECOS</a>.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                                                                          |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-computer.png" class="media" title="gecoscc:elementos-computer.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-computer.png" title="Asistente para el elemento puesto de trabajo" alt="Asistente para el elemento puesto de trabajo" class="media" width="600" /></a> |

### Parámetros

| Parámetro           | Descripción                                                                                                               |
|---------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Nombre**          | Un nombre para el puesto de trabajo. Es obligatorio y no puede superar los 15 caracteres.                                 |
| **Tipo**            | Si es un ordenador de escritorio, portátil o tablet.                                                                      |
| **Número de serie** | Un código identificativo del puesto.                                                                                      |
| **Grupos**          | Grupos a los que pertenece el puesto de trabajo. Útil para luego aplicar políticas sobre conjuntos de puestos de trabajo. |

Usuarios
--------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-user.png" class="media" title="gecoscc:elementos-user.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-user.png" title="Elemento usuario" alt="Elemento usuario" class="mediaright" width="150" /></a> Los **usuarios** son las personas que pueden identificarse y trabajar en los puestos de trabajo. La información que se puede almacenar se divide en nombre de usuario, nombre, apellidos, correo electrónico, dirección, teléfono y grupos.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                                       |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-usuario.png" class="media" title="gecoscc:crear-usuario.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-usuario.png" title="Asistente para el elemento usuario" alt="Asistente para el elemento usuario" class="media" width="600" /></a> |

### Parámetros

| Parámetro             | Descripción                                                                                           |
|-----------------------|-------------------------------------------------------------------------------------------------------|
| **Nombre de usuario** | Nombre del usuario del LDAP/Directorio Activo o usuario local. Es obligatorio.                        |
| **Nombre**            | Nombre de pila del usuario.                                                                           |
| **Apellidos**         | Apellidos del usuario.                                                                                |
| **E-mail**            | Correo electrónico.                                                                                   |
| **Dirección**         | Una dirección de contacto.                                                                            |
| **Teléfono**          | Un teléfono de contacto.                                                                              |
| **Grupos**            | Grupos a los que pertenece el usuario. Útil para luego aplicar políticas sobre conjuntos de usuarios. |

Unidades organizativas
----------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-ou.png" class="media" title="gecoscc:elementos-ou.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-ou.png" title="Elemento unidad organizativa" alt="Elemento unidad organizativa" class="mediaright" width="150" /></a> Las **unidades organizativas** son las estructuras que contienen a los demás elementos y también otras unidades. Los campos disponibles son el nombre y uno para información adicional. Cuando vaya a vincular un puesto de trabajo a GECOS Centro de Control con el <a href="./v2-gecos-tec-firstboot" class="wikilink1" title="gecos-tec:firstboot">Asistente de Configuración de GECOS</a>, deberá escoger una de las unidades organizativas que haya creado.

Cuando se **elimina** una unidad organizativa, se eliminan **todos los elementos** que estén contenidos en ella, muévalos a otra unidad si no desea perderlos.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-ou.png" class="media" title="gecoscc:crear-ou.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-ou.png" title="Asistente para el elemento unida organizativa" alt="Asistente para el elemento unida organizativa" class="media" width="600" /></a> |

### Parámetros

| Parámetro                 | Descripción                                                    |
|---------------------------|----------------------------------------------------------------|
| **Nombre**                | Nombre de la unidad organizativa. Es obligatorio.              |
| **Información adicional** | Toda la información que desee añadir para describir la unidad. |

Grupos
------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-group.png" class="media" title="gecoscc:elementos-group.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-group.png" title="Elemento grupo" alt="Elemento grupo" class="mediaright" width="150" /></a>

Los **grupos** son estructuras para organizar elementos que compartan alguna característica. Los campos son el nombre, los puestos de trabajo y/o usuarios que pertenecen a él y otros grupos que contienen al presente grupo.

Si se borra un grupo, no se borran los elementos que lo contienen.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-grupo.png" class="media" title="gecoscc:crear-grupo.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-grupo.png" title="Asistente para el elemento grupo" alt="Asistente para el elemento grupo" class="media" width="600" /></a> |

### Parámetros

| Parámetro                   | Descripción                                                      |
|-----------------------------|------------------------------------------------------------------|
| **Nombre**                  | Nombre del grupo. Es obligatorio.                                |
| **Elementos de este grupo** | Listado automático de los elementos que pertenecen a este grupo. |

Impresoras
----------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-printer.png" class="media" title="gecoscc:elementos-printer.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-printer.png" title="Elemento impresora" alt="Elemento impresora" class="mediaright" width="150" /></a> Los campos para **impresoras** son por un lado el tipo, fabricante, modelo, número de serie, número de registro y por otro lado el nombre, descripción, lugar, tipo de conexión, ruta, controlador y grupos.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                                                 |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-impresora.png" class="media" title="gecoscc:crear-impresora.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-impresora.png" title="Asistente para el elemento impresora" alt="Asistente para el elemento impresora" class="media" width="600" /></a> |

### Parámetros

| Parámetro                  | Descripción                                      |
|----------------------------|--------------------------------------------------|
| **Nombre**                 | Nombre de la impresora. Es obligatorio.          |
| **Descripción**            | Una descripción que le ayude a recordar cuál es. |
| **Lugar**                  | Su ubicación física.                             |
| **Tipo de conexión**       | Puede ser por red o local.                       |
| **Ruta a la impresora**    | La dirección desde la que es accesible.          |
| **Directiva de operación** | Tipo de autentificación.                         |
| **PPD URI**                | URL a un ppd externo.                            |

| Parámetro              | Descripción                            |
|------------------------|----------------------------------------|
| **Tipo**               | Puede ser láser, de tinta o matricial. |
| **Marca**              | Nombre del fabricante.                 |
| **Modelo**             | Nombre del modelo.                     |
| **Número de serie**    | Número de serie.                       |
| **Número de registro** | Número de registro.                    |

Almacenamientos remotos
-----------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-remotestorage.png" class="media" title="gecoscc:elementos-remotestorage.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-remotestorage.png" title="Elemento almacenamiento remoto" alt="Elemento almacenamiento remoto" class="mediaright" width="150" /></a> Los campos para los **almacenamientos remotos** son nombre, ruta y grupos.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-almacenamiento.png" class="media" title="gecoscc:crear-almacenamiento.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-almacenamiento.png" title="Asistente para el elemento almacenamiento remoto" alt="Asistente para el elemento almacenamiento remoto" class="media" width="600" /></a> |

### Parámetros

| Parámetro  | Descripción                                              |
|------------|----------------------------------------------------------|
| **Nombre** | Nombre del almacenamiento remoto. Es obligatorio.        |
| **Ruta**   | La dirección desde la que ese accesible. Es obligatorio. |

Repositorios de software
------------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-repo.png" class="media" title="gecoscc:elementos-repo.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-repo.png" title="Elemento repositorio" alt="Elemento repositorio" class="mediaright" width="150" /></a> Los **repositorios de software** son catálogos de aplicaciones para su uso por los puestos de trabajo. Los campos incluyen el nombre, distribución, ruta, clave, servidor de claves y las fuentes deb.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                                                                              |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-repo.png" class="media" title="gecoscc:crear-repo.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/crear-repo.png" title="Asistente para el elemento repositorio de software" alt="Asistente para el elemento repositorio de software" class="media" width="600" /></a> |

### Parámetros

| Parámetro              | Descripción                                                                         |
|------------------------|-------------------------------------------------------------------------------------|
| **Nombre**             | Un nombre para el repositorio. Es obligatorio.                                      |
| **Distribución**       | La distribución para la que fueron compilados los paquetes del repositorio.         |
| **Urk**                | La dirección desde la que es accesible. Es obligatorio.                             |
| **Key**                | Clave pública del repositorio.                                                      |
| **Servidor de claves** | Servidor necesario para verificar la clave.                                         |
| **Componentes**        | Áreas o partes del repositorio que se utilizarán.                                   |
| **Fuentes deb**        | En caso de que quiera añadir el repositorio deb-src además del de los binarios deb. |

Visibilidad de los elementos
----------------------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-arbol.png" class="media" title="gecoscc:gecoscc-arbol.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/gecoscc-arbol.png" title="Árbol de ejemplo" alt="Árbol de ejemplo" class="mediaright" width="300" /></a>

Los elementos se estructuran en forma de **árbol**, donde las unidades organizativas pueden contener a los demás elementos y a su vez a otras unidades. Los elementos se dividen en:

-   **Elementos activos**: puestos de trabajo, usuarios, unidades organizativas y grupos. Se les puede aplicar políticas.

-   **Elementos pasivos**: almacenamientos remotos, impresoras y repositorios de software. Son componentes asignados en las políticas.

La **visibilidad de los elementos** entre sí no es total, sino que tiene un cierto orden y algunas limitaciones:

-   Las **unidades organizativas** pueden ver los elementos que tienen por **encima** (padres), a su **mismo nivel** (hermanos) y **un** nivel por **debajo** (hijos, pero no nietos, etc).

-   Los **puestos de trabajo**, usuarios y grupos ven los elementos que tienen por **encima** y a su **mismo nivel**.

Para hacer efectiva esta visibilidad, debe utilizar las siguientes **políticas**:

-   **<a href="./v2-gecoscc-politicas-printer_can_view" class="wikilink1" title="gecoscc:politicas:printer_can_view">printer_can_view</a>**: establece para un puesto de trabajo, unidad organizativa o grupo la visibilidad de una **impresora**.

-   **<a href="./v2-gecoscc-politicas-repository_can_view" class="wikilink1" title="gecoscc:politicas:repository_can_view">repository_can_view</a>**: establece para un puesto de trabajo, unidad organizativa o grupo la visibilidad de un **repositorio de software**.

-   **<a href="./v2-gecoscc-politicas-storage_can_view" class="wikilink1" title="gecoscc:politicas:storage_can_view">storage_can_view</a>**: establece para un usuario o grupo la visibilidad de un **almacenamiento remoto**.

Las impresoras, repositorios y almacenamientos debe haberlos creado previamente siguiendo las instrucciones indicadas en las secciones anteriores. Cuando abra el asistente de estas políticas, aparecerá un listado con los elementos visibles desde esa posición del árbol.

Esta misma visibilidad es la que se aplica para que un usuario o una estación de trabajo pertenezca a un Grupo.

Como regla general si tenemos impresoras, repositorios, almacenamientos o grupos que no sabemos que puestos/usuarios van a necesitar verlos lo mejor es ponerlos colgando directamente del Dominio. Pero siempre que conozcamos que uno de estos elementos solo debe de ser visible por una parte del árbol es mejor colocarlo debajo de la unidad organizativa correspondiente.

Borrar elementos
----------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-borrar.png" class="media" title="gecoscc:elementos-borrar.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-borrar.png" title="Botón de borrar" alt="Botón de borrar" class="mediaright" /></a> Para **borrar elementos** debe presionar sobre su nombre para acceder al asistente, donde encontrará un botón de borrado. Al presionarlo, la acción será encolada y se aplicará finalmente cuando pulse en el botón «Aplicar cambios».

|                                                                                                                                                                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-borrar2.png" class="media" title="gecoscc:elementos-borrar2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/elementos-borrar2.png" class="media" width="280" /></a> |
| Cola de elementos a borrar.                                                                                                                                                                                                                                                                                   |

Verifique los elementos antes de borrar pues una vez eliminados no se pueden recuperar.


