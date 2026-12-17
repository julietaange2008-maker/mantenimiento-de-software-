TP: Comandos Básicos, Procesos y Utilidades en Linux
* **Materia:** Mantenimiento de Software
* **Estudiante:** Rodriguez Diaz Julieta
* **Fecha de Entrega:** 2026-- Diciembre
## 1. Gestión de Archivos y Directorios
**Comandos:**
 `pwd`
 `mkdir practica_comandos`
 `cd practica_comandos`
 `touch archivo_original.txt`
 `cp archivo_original.txt copia_archivo.txt`
 `ls -al`
![Navegación y archivos](assets/01_navegacion_archivos.png)
* **Explicación de `ls -al`:** 
El comando `ls` por sí solo lista únicamente los archivos y directorios visibles dentro del directorio actual. En cambio,`ls -al` combina dos opciones: `-a` muestra todos los archivos, incluidos los ocultos (aquellos cuyo nombre comienza con un punto `.`, como `.` y `..`), y `-l` presenta la información en formato de lista larga con detalles como permisos, cantidad de enlaces, propietario, grupo, tamaño en bytes y fecha de última modificación.

En sistemas Linux/Unix, `.` (un punto) hace referencia al directorio actual en el que nos encontramos ubicados, mientras que `..` (dos puntos) representa al directorio padre (el nivel inmediatamente superior en la jerarquía de carpetas).
## 2. Monitoreo de Procesos
**Comandos:**
`ps`
`top`
![Procesos y Top](assets/02_procesos_top.png)
* **Diferencia entre `ps` y `top`:** `ps` (sin opciones adicionales) entrega una captura estática e instantánea de los procesos asociados únicamente a la sesión o terminal actual del usuario en el momento exacto en que se ejecuta el comando. Por el contrario, top es un monitor interactivo que se actualiza continuamente en tiempo real, mostrando todos los procesos activos del sistema ordenados según su consumo de CPU y memoria, además de estadísticas globales del sistema.
* **Uso de `kill`:** El comando kill PID envía una señal (por defecto SIGTERM, señal 15) al proceso identificado por su número único PID (Process ID) para solicitar su finalización. Es necesario aplicarlo cuando un programa o servicio deja de responder (se cuelga), consume recursos de CPU o RAM de forma excesiva, o cuando se ejecuta un proceso en segundo plano sin interfaz gráfica que necesita detenerse manualmente.
## 3. Información del Sistema
**Comandos:**
``uname -a`
``arch`
``cat /proc/cpuinfo``
``free``
![Información del sistema](assets/03_info_sistema.png)![Información del sistema2](assets/03_info_sistema%20(2).png)
El comando uname -a muestra toda la información detallada del sistema y del kernel en una sola línea: nombre del kernel (`Linux`), nombre del host o equipo en la red, versión y revisión exacta del kernel, fecha de compilación, arquitectura del hardware (`x86_64`) y sistema operativo (``GNU/Linux``).
El comando free muestra el estado actual de la memoria RAM y de la memoria de intercambio en el sistema. En la captura muestran las columnas total, usado, libre, compartido, búf/caché y disponible, y las filas Mem: (memoria RAM) e Inter: (swap).
## 4. Red y Espacio en Disco
**Comandos:**
`df`
``ping -c 4 8.8.8.8``
![Red y Espacio](assets/04_red_espacio.png)
* **Funcionamiento de `ping` y de `df`:** 
`df` (disk free) informa el espacio total, el espacio utilizado, el espacio disponible y el porcentaje de uso de todos los sistemas de archivos montados. En tareas de mantenimiento es fundamental para prevenir que las particiones del sistema o de registros (``logs``) lleguen al 100 % de ocupación, situación que puede provocar fallos en servicios, pérdida de datos o imposibilidad de iniciar sesión.
El comando ``ping -c 4 8.8.8.8`` envía exactamente 4 paquetes de prueba ICMP hacia el servidor DNS público de Google (``8.8.8.8``) y mide el tiempo de ida y vuelta (latencia`) de cada respuesta. Que 0% packet loss (``0 % de pérdida de paquetes``) aparezca en el resumen significa que los 4 paquetes enviados llegaron a destino y regresaron correctamente, confirmando que el equipo cuenta con conectividad estable hacia Internet.