Políticas
=========

Permisos para compartir
-----------------------

La política **Permisos para compartir** establece si un usuario puede o no **compartir recursos** en red.

Esta política no tendrá efecto hasta que el usuario no vuelva a autenticarse. Es decir, si se aplica esta política mientras que un usuario esta autenticado no tendrá efecto hasta el próximo inicio de sesión.

### Asistente

|                                                                                                                                                                                                                                                                                                                                            |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-sharing.png" class="media" title="gecoscc:politicas:gecoscc-sharing.png"><img src="https://raw.githubusercontent.com/wiki/dclavain/gecos-doc/images/v2/gecoscc/politicas/gecoscc-sharing.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./v2-gecoscc-politicas-user_mount" class="wikilink1" title="gecoscc:politicas:user_mount">user_mount</a>

| Parámetro             | Descripción                                                        |
|-----------------------|--------------------------------------------------------------------|
| **¿Puede compartir?** | Casilla para marcar si el usuario puede compartir recursos en red. |

### Implicaciones de retirar la política

Se deja de vigilar que el usuario pueda o no compartir recursos en red.

### Ejemplo

Seleccione un usuario o una unidad organizativa que contenga usuarios. Aplique esta política pero no marque la casilla.

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y entre con un usuario al que le esté aplicando esta política. Espere a que se actualice. Abra el administrador de archivos, seleccione una carpeta y compruebe que el usuario no puede compartirla.

Adicionalmente puede abrir un terminal de comandos y teclear **id nombredeusuario**. Se le muestran los grupos a los que pertenece el usuario y entre ellos debe estar el grupo **sambashare**


