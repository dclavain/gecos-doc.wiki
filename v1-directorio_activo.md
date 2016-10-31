<a href="#directorio_activo_active_directory" id="directorio_activo_active_directory">Directorio Activo / Active Directory</a>
==============================================================================================================================

Los puestos de trabajo GECOS pueden conectarse a un Directorio Activo para validar los usuarios y los accesos a unidades compartidas. Esta conexión, de tipo *Kerberos* es más compleja que la autenticación mediante LDAP, y requiere que varios elementos estén perfectamente configurados para funcionar correctamente.

El asistente de primer arranque (Firstboot) de GECOS realiza toda la configuración automáticamente si se le proporciona el nombre del dominio del Directorio Activo. En casos muy particulares -por ejemplo, para experimentar con un nuevo servidor- puede ser necesario realizar esta configuración a mano, por lo que a continuación se detallan los pasos que conlleva.

<a href="#instalacion_del_software" id="instalacion_del_software">Instalación del software</a>
----------------------------------------------------------------------------------------------

La autenticación contra el Directorio Activo se lleva a cabo mediante *Likewise-Open*. Este software está empaquetado en GECOS, por lo que basta con instalarlo con el gestor de paquetes:

`sudo apt-get install likewise-open`

Necesitaremos una conexión de red (al menos una con la que podamos llegar hasta el repositorio de paquetes) y permisos de administración del puesto.

Si el paquete se ha instalado correctamente, obtendremos un nuevo directorio en */opt/likewise*

<a href="#conexion_al_servidor_de_directorio_activo" id="conexion_al_servidor_de_directorio_activo">Conexión al servidor de Directorio Activo</a>
-------------------------------------------------------------------------------------------------------------------------------------------------

Para vincular un puesto GECOS a un dominio de Directorio Activo, necesitaremos conocer el nombre completo del dominio (el *FQDN*) y un usuario y clave con permisos suficientes para dar de alta equipos el el Directorio Activo. Puede utilizarse el usuario Administrador del dominio, u otro creado específicamente para esto.

También es importante que la red esté bien configurada -con atención especial al servidor de nombres- y la hora del puesto sea correcta.

Ejecutaremos por fin este comando:

sudo `domainjoin-cli  join –assumeDefaultDomain yes  midominio.completo.com  Administrador`

Al ejecutarlo mediante *sudo*, tendremos que introducir la clave del administrador local del puesto.

A continuación se nos pedirá la clave del Administrador del dominio.

Si todo va bien, el comando devolverá *SUCCESS*.

Si no funciona, revisaremos estos puntos:

-   Que tenemos conexión de red con el controlador de dominio

-   Que el nombre de dominio que estamos usando está completo. No debemos utilizar el nombre breve.

-   Que el usuario que autoriza la conexión (Administrador u otro) tiene permisos suficientes para dar de alta puestos en el Directorio Activo

Podemos repetir el comando las veces que sea necesario.

<a href="#activacion_de_la_autenticacion" id="activacion_de_la_autenticacion">Activación de la autenticación</a>
----------------------------------------------------------------------------------------------------------------

Ahora le indicaremos al puesto GECOS que los usuarios harán login contra este Directorio Activo.

Usaremos este comando:

`sudo /usr/sbin/pam-auth-update –force –package`

Al ejecutarlo mediante *sudo*, tendremos que introducir la clave del administrador local del puesto.

Si reiniciamos el puesto, ahora podremos identificarnos en la pantalla de login con cualquier usuario de Directorio Activo. Si el usuario está en el dominio por defecto, no será necesario especificarlo. Basta con escribir el usuario y la clave.

<a href="#comprobaciones" id="comprobaciones">Comprobaciones</a>
----------------------------------------------------------------

Si después de reiniciar no podemos entrar con un usuario del Directorio Activo, comprobaremos estos puntos:

-   La vinculación del puesto es correcta. Lo verificaremos con el comando

`sudo domainjoin-cli query`

-   Los módulos de verificación de login están activados. Lo podemos ver en el fichero /etc/pam.d/common\_auth. Si aparece el módulo *pam\_lsass.so*, la validación contra Directorio Activo es correcta.

<!-- -->

-   Los subprogramas de validación (*daemons*) están funcionando. ejecutando el comando

`ps -ef | grep likewise`

Deben aparecer unas líneas indicando que están en ejecución estos programas:

``` code
root      1121     1  0 08:34 ?        00:00:00 /opt/likewise/sbin/lwsmd --start-as-daemon
root      1129  1121  0 08:34 ?        00:00:00 /opt/likewise/sbin/lwregd --syslog
root      1196  1121  0 08:34 ?        00:00:00 /opt/likewise/sbin/eventlogd --syslog
root      1233  1121  0 08:34 ?        00:00:00 /opt/likewise/sbin/netlogond --syslog
root      1239  1121  0 08:34 ?        00:00:00 /opt/likewise/sbin/lwiod --syslog
root      1246  1121  0 08:34 ?        00:00:01 /opt/likewise/sbin/lsassd --syslog
```

-   También podemos comprobar la lista de controladores de dominio accesibles con este comando:

`/opt/likewise/bin/lw-get-dc-list  midominio.completo.com`

<a href="#configuracion_adicional" id="configuracion_adicional">Configuración Adicional</a>
-------------------------------------------------------------------------------------------

Con esto habremos configurado básicamente un puesto para poder validar a los usuarios contra el Directorio Activo. Algunos parámetros de la instalación se pueden modificar desde el propio Directorio Activo (si está configurado apropiadamente), desde recetas de Kitchen, o mediante comandos locales.

#### <a href="#directorios_de_usuario" id="directorios_de_usuario">Directorios de usuario</a>

Si probamos a entrar con algún usuario veremos que automáticamente se crea un directorio local con un formato un poco especial:

/home/local/midominio/miusuario

Si queremos que estos directorios tengan otro formato, podemos modificar este patrón de creación automática con un comando (o mejor, con una receta desde Kitchen). El comando es este:

`sudo /opt/likewise/bin/lwconfig homedirtemplate PATRON`

Donde PATRON es una secuencia compuesta por algunas estas variables:

%H La ubicación de los directorios de usuario según el sistema (normalmente */home* ) %D El dominio %L El nombre del PC (*hostname*) %U usuario

Por ejemplo, para que los directorios sean de la forma */home/usuario*, escribiremos

`sudo /opt/likewise/bin/lwconfig homedirtemplate %H/%U`

Y podemos verificarlo con:

`/opt/likewise/bin/lwconfig –show homedirtemplate`

(para consultar no es necesario utilizar *sudo*)

#### <a href="#interprete_de_commandos_shell" id="interprete_de_commandos_shell">Intérprete de commandos (shell)</a>

De la misma forma, el intérprete de comandos se puede seleccionar usando un comando similar.

Por defecto, se utiliza como intérprete */bin/sh*, para cambiarlo por el más frecuente */bin/bash* escribiremos:

`sudo /opt/likewise/bin/lwconfig LoginShellTemplate /bin/bash`

Y lo verificaremos con :

`/opt/likewise/bin/lwconfig –show /bin/bash`


