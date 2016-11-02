Políticas
=========

Salvapantallas
--------------

La política **Salvapantallas** permite **establecer un salvapantallas**, el retardo y si hay bloqueo con contraseña.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-screensaver.png" class="media" title="gecoscc:politicas:gecoscc-screensaver.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-screensaver.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-desktop_background" class="wikilink1" title="gecoscc:politicas:desktop_background">desktop_background</a>

| Parámetro                        | Descripción                                                                                   |
|----------------------------------|-----------------------------------------------------------------------------------------------|
| **Oscurecer pantalla**           | Casilla para establecer si el salvapantallas aparece tras cierto tiempo de inactividad.       |
| **Retraso de inactividad**       | Tiempo de inactividad (en segundos) que debe transcurrir para que aparezca el salvapantallas. |
| **Permitir bloqueo de pantalla** | Casilla para establecer si se bloquea la el salvapantallas con contraseña.                    |
| **Tiempo hasta el bloqueo**      | Tiempo (en segundos) que debe transcurrir para bloquear el salvapantallas.                    |

### Implicaciones de retirar la política

Se deja de vigilar que el salvapantallas y su configuración sean los indicados en la política.

### Ejemplo

Rellene los siguientes datos:

-   Oscurecer pantalla: activado

-   Retraso de inactividad: 30

-   Permitir bloqueo de pantalla: activado

-   Tiempo hasta el bloqueo: 20

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Abra una sesión con el usuario al que ha aplicado esta política. No toque el teclado ni el ratón durante 30 segundos y compruebe que el salvapantallas se activa. Si pulsa alguna tecla antes de 20 segundos, el salvapantallas se desactivará, y si pasan esos 20 segundos, el salvapantallas se bloqueará y necesitará la contraseña del usuario para desactivarlo.

Adicionalmente puede comprobar estos valores abriendo un terminal de comandos (con el usuario al que esta aplicando esta política) y tecleando estas órdenes:

Para comprobar que el salvapantallas saltará por inactividad:

`gsettings get org.cinnamon.desktop.screensaver idle-activation-enabled`

Para ver el tiempo programado para que salte el salvapantallas:

`gsettings get org.cinnamon.desktop.session idle-delay`

Para comprobar que el salvapantallas se bloqueará por contraseña:

`gsettings get org.cinnamon.desktop.screensaver lock-enabled`

Para ver el tiempo programado para que el salvapantallas requiera contraseña:

`gsettings get org.cinnamon.desktop.screensaver lock-delay`


