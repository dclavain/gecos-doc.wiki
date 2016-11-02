Autoconfiguración
=================

Para simplificar el <a href="./v2-gecos-tec-firstboot" class="wikilink1" title="gecos-tec:firstboot">primer arranque y configuración</a> tras la instalación de GECOS en los puestos de trabajo, en GECOS Centro de Control dispone de un editor de **autoconfiguración** que permite almacenar parámetros comunes para descargarlos en los puestos de trabajo a través de la red. Este **editor de parámetros** se encuentra en el menú superior, perfil de usuario, opción «**Establecer variables**».

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto.png" class="media" title="gecos-tec:firstboot-auto.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecos-tec/firstboot-auto.png" title="Pantalla de descarga de la autoconfiguración, en el Asistente de Configuración de GECOS." alt="Pantalla de descarga de la autoconfiguración, en el Asistente de Configuración de GECOS." class="mediaright" width="300" /></a>

Basta rellenar esta pantalla una sola vez y guardar los datos en el servidor GECOS. Cuando configure por primera vez un puesto de trabajo, sólo tiene que proporcionar en la pantalla de «<a href="./v2-gecos-tec-firstboot#autoconfiguraci%C3%B3n" class="wikilink1" title="gecos-tec:firstboot">Autoconfiguración</a>» la siguiente URL: `http://GECOS-SERVER/auth/config/`. Por seguridad, le pedirá el usuario y contraseña de administrador de GECOS Centro de Control para poder bajarse la autoconfiguración.

Parámetros generales
--------------------

| Parámetro                 | Descripción                                                               |
|---------------------------|---------------------------------------------------------------------------|
| **URI ntp**               | Dirección del servidor de tiempo NTP para sincronización de fecha y hora. |
| **Tipo de autenticación** | Modo de identificación de usuarios, puede ser LDAP o Directorio Activo.   |

LDAP
----

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/autoconfig.png" class="media" title="gecoscc:autoconfig.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/autoconfig.png" title="Editor de autoconfiguración, con LDAP." alt="Editor de autoconfiguración, con LDAP." class="mediaright" width="400" /></a>

| Parámetro      | Descripción                      |
|----------------|----------------------------------|
| **uri**        | Dirección para el LDAP.          |
| **base**       | Base de búsquedas para usuarios. |
| **base group** | Base de búsquedas para grupos.   |
| **binddn**     | DN de conexión.                  |
| **bindpwd**    | Clave para conexión.             |

Directorio Activo
-----------------

<a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/autoconfig2.png" class="media" title="gecoscc:autoconfig2.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/autoconfig2.png" title="Editor de autoconfiguración, con Directorio Activo." alt="Editor de autoconfiguración, con Directorio Activo." class="mediaright" width="400" /></a>

| Parámetro     | Descripción                                  |
|---------------|----------------------------------------------|
| **FQDN**      | Nombre de dominio completamente cualificado. |
| **WORKGROUP** | Grupo de trabajo.                            |

| Parámetro     | Descripción                             |
|---------------|-----------------------------------------|
| **SSSD conf** | Fichero de configuración para SSSD.     |
| **KRB5 conf** | Fichero de configuración para Kerberos. |
| **SMB conf**  | Fichero de configuración para Samba.    |
| **PAM conf**  | Fichero de configuración para PAM.      |


