# TP: Permisos de Archivos, Directorios y Propiedad en Linux
* **Materia:** Mantenimiento de Software
* **Estudiante:** Roderiguez Diaz Julieta
* **Fecha de Entrega:** 2026 Diciembre
## 1. Lectura e Interpretación de Permisos (`ls -l`)
**Comandos:**
`touch informe.txt`
`ls -l informe.txt`
![Listado de permisos](assets/01_lectura_permisos_ls.png)

Al ejecutar `ls -l`, la primera columna muestra 10 caracteres que indican el tipo de archivo y los permisos de acceso divididos en tres bloques de 3 bits:

| Posición | Representación | Significado / Permiso |
| :--- | :--- | :--- |
| Tipo | `-` / `d` / `l` | Indica el tipo de entrada: `-` archivo regular, `d` directorio, `l` enlace simbólico. |
| Propietario (`u`) | `rwx` | Permisos del dueño del archivo: `r` lectura (4), `w` escritura (2), `x` ejecución (1). |
| Grupo (`g`) | `rwx` | Permisos del grupo asignado: `r` lectura (4), `w` escritura (2), `x` ejecución (1). |
| Otros (`o`) | `rwx` | Permisos del resto de usuarios: `r` lectura (4), `w` escritura (2), `x` ejecución (1). |


## 2. Permisos en Modo Octal
**Comandos:**
`chmod 640 informe.txt`
`ls -l informe.txt`
`touch script.sh`
`chmod 755 script.sh`
`ls -l script.sh`
![Modo octal chmod](assets/02_chmod_octal.png)
En la notación octal, cada permiso tiene un valor numérico asociado según la posición de su bit: Lectura `r` = `4$ (2^2)`, Escritura `w = 2 (2^1)` y Ejecución `x = 1 (2^0)`. La suma de los bits encendidos forma un dígito para cada nivel (`u, g, o`):

* **Desglose numérico `640`:** `r(4)+w(2) = 6 \| r(4) = 4 \| - = 0`
  Propietario (u): `$r(4) + w(2) = 6$` (lectura y escritura).
  Grupo (g): `$r(4) = 4$` (solo lectura).
  Otros (o): `$- = 0$` (sin permisos).
* **Desglose numérico $755$:** 
  Propietario (u): `$r(4) + w(2) + x(1) = 7$` (lectura, escritura y ejecución).
  Grupo (g): `$r(4) + x(1) = 5$` (lectura y ejecución).
  Otros (o): `$r(4) + x(1) = 5$` (lectura y ejecución).

## 3. Modo Simbólico
**Comandos:**
`chmod go-x script.sh`
`ls -l script.sh`
`chmod a+w informe.txt`
``ls -l informe.txt`
![Modo simbólico chmod](assets/03_chmod_simbolico.png)
* **Ventaja del modo simbólico:** Permite agregar (`+`) o quitar (`-`) permisos puntuales para un nivel específico (`u, g, o o a`) conservando intactos los demás permisos que el archivo ya tenía configurados. En cambio, el modo octal sobrescribe siempre los 9 bits completos, obligando a conocer y recalcular los tres dígitos cada vez que se desea hacer un ajuste menor.
## 4. Cambio de Propietario y Grupo
**Para esta prueba se crea el grupo docentess y la usuaria martita, de modo que ambos existan en la VM:**
``sudo groupadd docentes``
``sudo useradd -g docentes -d /home/marta -m -s /bin/bash marta``
``sudo chgrp docentes informe.txt``
``ls -l informe.txt``
``sudo chown marta informe.txt``
``ls -l informe.txt``
![Cambio de dueño y grupo](assets/04_cambio_propietario_grupo.png)
* **¿Por qué se requiere privilegio superusuario para `chown`?:** 
Cambiar el propietario de un archivo afecta directamente la seguridad y el control de acceso del sistema. Por esta razón, Linux restringe esta operación únicamente al usuario root (o a usuarios autorizados mediante sudo; en entornos Debian sin sudo configurado, se accede a privilegios administrativos con su -). De lo contrario, cualquier usuario podría transferir archivos maliciosos a nombre de otra persona o evadir cuotas y políticas de administración de permisos. Un usuario normal solo puede cambiar el grupo (chgrp) de sus propios archivos, y únicamente hacia grupos a los que ya pertenezca.
## 5. Permisos Recursivos en Directorios
**Comandos:**
mkdir proyectos
touch proyectos/modulo1.py proyectos/modulo2.py
chmod -R 700 proyectos
ls -ld proyectos
ls -l proyectos/
![Permisos recursivos](assets/05_chmod_recursivo.png)
* **Importancia del permiso `x` en un directorio:** En una carpeta, el bit de ejecución (`x`) no significa ejecutar un programa, sino tener permiso de acceso o paso (atravesar el directorio). Esto permite ingresar con cd y acceder a los archivos o metadatos que están dentro. Si a un directorio se le quita el permiso `x`, el usuario no podrá entrar en él ni operar sobre los archivos contenidos, incluso si conserva permiso de lectura (`r`) para listar sus nombres.