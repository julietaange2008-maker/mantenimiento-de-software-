# TP: Sistema de Archivos en Linux

* **Materia:** Mantenimiento de Software
* **Estudiante:** Rodriguez Diaz Julieta
* **Fecha de Entrega:** 2026 Diciembre
* **Profesor:** Gabriel Artaza

---

## 1. Estructura del Árbol de Directorios

![Listado de la raíz](assets/01_raiz_ls.png)

En la captura se observa la ejecución de `ls -l /` mostrando la estructura principal que cuelga de la raíz (`/`) en Debian, incluyendo enlaces simbólicos como `bin -> usr/bin`, `lib -> usr/lib`, `sbin -> usr/sbin` y los directorios clave del sistema.

| Directorio | Función según la guía |
| :--- | :--- |
| `/etc` | Contiene los archivos de configuración de la mayoría de los programas. |
| `/home` | Contiene los archivos personales de los usuarios. |
| `/dev` | Contiene archivos simbólicos que representan partes del hardware, tales como discos duros, memoria, etc. |
| `/var` | Datos varios como archivos de log (registro de actividad) de programas, bases de datos, contenidos del servidor web y copias de seguridad. |

---

## 2. Sensibilidad a Mayúsculas y Minúsculas

![Case Sensitivity](assets/02_case_sensitivity.png)

En la captura se crearon dos archivos con `touch Ejercicio.txt` y `touch ejercicio.txt`. Al listarlos con `ls -l ejercicio* Ejercicio*` (corrigiendo el error de tipeo inicial `Ekercicio*`), se comprueba que ambos coexisten sin sobrescribirse en el mismo directorio (`ejercicio.txt` y `Ejercicio.txt`).

* **Respuesta:** En Linux es posible tener `Ejercicio.txt` y `ejercicio.txt` en la misma carpeta porque el sistema de archivos distingue entre mayúsculas y minúsculas (*case sensitive*), por lo que ambos nombres se consideran completamente distintos. A diferencia de Linux, Windows no distingue mayúsculas de minúsculas en los nombres de archivo, por lo que los trata como equivalentes y no permite que coexistan con el mismo nombre en la misma ubicación.

---

## 3. Visualización y Gestión de Archivos Ocultos

![Archivos ocultos](assets/03_archivos_ocultos.png)

En la captura se creó el archivo `.mi_configuracion_oculta` con `touch`. Al ejecutar `ls` no aparece listado porque comienza con un punto (`.`), pero al ejecutar `ls -la` sí se visualiza junto con otros archivos y carpetas ocultas del usuario (como `.bashrc`, `.profile`, `.cache`, `.config` y `.ssh`).

* **Respuesta:** Los archivos y directorios ocultos en Linux sirven para almacenar configuraciones personales de los usuarios, parámetros del entorno y archivos internos de los programas sin saturar ni ensuciar la vista cotidiana del directorio cuando se listan archivos de forma normal con `ls`.

---

## 4. Buenas Prácticas en Nombres de Archivos

![Creación de directorio](assets/04_creacion_directorio.png)

En la captura se creó correctamente el directorio con `mkdir tp_sistema_ficheros_2026` y se verificó su creación mediante `ls -ld tp_sistema_ficheros_2026`.

* **Respuesta:** El nombre `tp_sistema_ficheros_2026` cumple con las recomendaciones de la guía porque utiliza únicamente caracteres recomendados: letras minúsculas (`a-z`), guiones bajos (`_`) para separar palabras y números (`0-9`). En cambio, `TP Sistema de Ficheros (Año 2026)!.doc` no cumple porque contiene espacios en blanco, mayúsculas, paréntesis, signo de exclamación (`!`) y la letra `ñ`, caracteres que no se recomiendan en sistemas UNIX/Linux porque pueden dificultar su manejo desde la terminal o generar errores en scripts.

---

## 5. Exploración de Dispositivos y Procesos

![Exploración de /proc y /dev](assets/05_proc_dev.png)

En la captura se ejecutaron `ls /proc` (mostrando múltiples directorios numéricos y archivos de estado como `cpuinfo`, `meminfo`, `uptime`, `partitions`, `version`) y `ls /dev` (mostrando los archivos que representan dispositivos de hardware como `sda`, `sda1`, `tty`, `mem`, `null`, `zero`, `random`).

* **Respuesta:** El directorio `/proc` almacena información temporal sobre los procesos activos del sistema (representados por carpetas numeradas según su identificador de proceso o PID) y datos dinámicos del estado del kernel y del hardware en ejecución.