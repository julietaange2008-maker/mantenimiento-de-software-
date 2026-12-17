# TP: Administración de Usuarios y Grupos en Linux
* **Materia:** Mantenimiento de Software
* **Estudiante:** Nombre y Apellido
* **Fecha de Entrega:** 2026 Diciembre
## 1. Creación de Grupos y Usuarios
**Comandos:**
sudo groupadd docentes
sudo useradd `-g` docentes -d /home/martita -m -s /bin/bash martita
sudo passwd martita
![Creación de grupo y usuario](assets/01_creacion_grupo_usuario.png)
* **Explicación del parámetro `-m`:** La opción `-m` en `useradd` indica que el sistema debe crear automáticamente el directorio personal (`home`) del usuario (en este caso `/home/martita`) si aún no existe. Si se omite este parámetro, la cuenta de usuario se crea igual en `/etc/passwd`, pero sin crear su carpeta personal, por lo que habría que crearla manualmente después y asignarle los permisos y la propiedad correspondientes.
## 2. Gestión de Grupos Secundarios
**Comandos:**
`groupadd sistema` (el grupo ya existía en el sistema)
`adduser martita sistema`
`groups martita` (salida: martita : docentess sistema)
![Pertenencia a grupos](assets/02_pertenencia_grupos.png)
* **Comando para quitar usuario de un grupo:** Para quitar a un usuario de un grupo secundario se utiliza el comando deluser seguido del nombre de usuario y del grupo; en este caso: deluser martita sistema
## 3. Modificación de Usuarios
Comandos:
`usermod -d /home/martita_docentess martita`
`grep martita /etc/passwd` (salida: `martita:x:1003:1003::/home/martita_docentess:/bin/bash`)
`ls -ld /home/marta y ls -ld /home/martita`
![Modificación de usuario](assets/03_modificacion_usuario.png)
* **Diferencia entre `useradd` y `usermod`:** `useradd` se utiliza para crear una cuenta de usuario nueva en el sistema desde cero, mientras que usermod sirve para modificar los parámetros o la configuración de un usuario que ya existe (como cambiar su directorio home, su intérprete de comandos shell, su nombre o los grupos a los que pertenece)
## 4. Ficheros de Configuración
**Comandos:**
`grep martita /etc/passwd`
`grep docentess /etc/group`
![Ficheros de configuración](assets/04_ficheros_configuracion.png)
| Fichero | Contenido / Función |
| :--- | :--- |
| `/etc/passwd` | Almacena la información básica de las cuentas de usuario del sistema (nombre de usuario, UID, GID principal, comentario/GECOS, directorio `home` y `shell` por defecto). |
| `/etc/group` | Almacena la información de los grupos del sistema (nombre del grupo, contraseña de grupo si aplica, GID y lista de usuarios pertenecientes como grupo secundario). |
| `/etc/shadow` | Almacena las contraseñas encriptadas (hashes) de los usuarios y los parámetros de expiración, antigüedad o bloqueo de contraseña, con acceso restringido a `root`. |
## 5. Eliminación de Usuarios y Grupos

**Comandos:**
`deluser martita sistema`
`userdel -r martita`
`groupdel docentess`
![Eliminación de usuario y grupo](assets/05_eliminacion_usuario_grupo.png)
* **Uso del parámetro `-r` en `userdel`:** 
La opción `-r` indica que, además de eliminar la cuenta del usuario del sistema, se debe borrar también su directorio personal (`home`) y su cola de correo (`/var/mail/martita`). (Nota: en la captura el sistema informó que /home/martita_docentess y /var/mail/martita no existían porque al usar usermod -d sin mover el directorio previo, la ruta registrada aún no había sido creada físicamente).
* **Condición para borrar un grupo con `groupdel`:** 
Ningún usuario del sistema debe tener ese grupo configurado como su grupo primario (principal). Por eso primero se eliminó al usuario `martita` y luego se pudo ejecutar `groupdel docentess` sin errores.