# 🐧 Manual de Comandos Linux y Bash Scripting

**Guía Completa de Apuntes — Ruta Pre Security, Linux Fundamentals & Bash Scripting (TryHackMe)**

Este repositorio recopila comandos esenciales de administración de sistemas Linux/Ubuntu, redes, control de procesos, triaje de ciberseguridad (Blue Team / SOC & Red Team) y fundamentos de automatización con Bash Scripting.

---

## 📑 Tabla de Contenidos

1. [Ubicación y Exploración de Archivos (Base del Sistema)](#1-ubicación-y-exploración-de-archivos-base-del-sistema)
2. [Navegación entre Directorios (Comandos cd)](#2-navegación-entre-directorios-comandos-cd)
3. [Búsqueda, Inspección y Lectura de Archivos](#3-búsqueda-inspección-y-lectura-de-archivos)
4. [Reconocimiento del Sistema Operativo y Almacenamiento](#4-reconocimiento-del-sistema-operativo-y-almacenamiento)
5. [Redes, Túnel VPN y Acceso Remoto (SSH)](#5-redes-túnel-vpn-y-acceso-remoto-ssh)
6. [Escalada de Privilegios y Auditoría de Historial](#6-escalada-de-privilegios-y-auditoría-de-historial)
7. [Utilidades de Terminal y Configuración de Teclado](#7-utilidades-de-terminal-y-configuración-de-teclado)
8. [Manipulación, Búsqueda Avanzada y Edición de Archivos](#8-manipulación-búsqueda-avanzada-y-edición-de-archivos)
9. [Transferencia de Archivos por Red y Servidores Web](#9-transferencia-de-archivos-por-red-y-servidores-web)
10. [Permisos, Privilegios y Auditoría de Usuarios](#10-permisos-privilegios-y-auditoría-de-usuarios)
11. [Gestión de Servicios y Control de Procesos — Blue Team & Red Team](#11-gestión-de-servicios-y-control-de-procesos--blue-team--red-team)
12. [⭐ Comando Estrella: Radar de Defensa y Detección de Ataques](#12--comando-estrella-radar-de-defensa-y-detección-de-ataques)
13. [Control, Detención y Cuarentena de Procesos (kill, stop y SIGSTOP)](#13-control-detención-y-cuarentena-de-procesos-kill-stop-y-sigstop)
14. [Fundamentos de Scripting en Bash, Condicionales y Operadores](#14-fundamentos-de-scripting-en-bash-condicionales-y-operadores)
15. [Bucles en Bash (for y while) con Scripts Completos](#15-bucles-en-bash-for-y-while-con-scripts-completos)
16. [Pipes (|), Redirecciones y Descriptores de Archivo (2>/dev/null)](#16-pipes--redirecciones-y-descriptores-de-archivo-2devnull)
17. [Herramientas de Triaje, Logs y Filtrado en Ciberseguridad](#17-herramientas-de-triaje-logs-y-filtrado-en-ciberseguridad)
18. [Gestión de Shells, Entrada Segura y Búsqueda Avanzada en Logs](#18-gestión-de-shells-entrada-segura-y-búsqueda-avanzada-en-logs)

---

## 1. Ubicación y Exploración de Archivos (Base del Sistema)

* **`pwd`**: Significa *Print Working Directory* (imprimir directorio de trabajo). Muestra la ruta exacta de la carpeta en la que estás parado actualmente.
  ```bash
  pwd
  ```
* **`ls`**: Lista los archivos y carpetas visibles dentro del directorio actual.
  ```bash
  ls
  ```
* **`ls -l`**: Muestra el contenido del directorio actual en formato largo con detalles clave: tipo de archivo, permisos (`rwx`), enlaces, propietario, grupo, tamaño en bytes y fecha de modificación.
  ```bash
  ls -l
  ```
* **`ls -al` (o `ls -la`)**: Lista todos los archivos y carpetas en formato detallado, incluyendo los archivos ocultos (aquellos que comienzan con un punto `.`).
  ```bash
  ls -al
  ```
* **`ls /home`**: Lista las carpetas personales de todos los usuarios humanos creados en el servidor (muy útil para enumerar cuentas del sistema).
  ```bash
  ls /home
  ```

---

## 2. Navegación entre Directorios (Comandos `cd`)

* **`cd <directorio>`**: Permite entrar y moverte hacia una subcarpeta específica dentro del sistema de archivos.
  ```bash
  cd Documents
  cd /etc
  ```
* **`cd ..`**: Retrocede un nivel hacia la carpeta padre anterior (sube un nivel en la jerarquía de directorios).
  ```bash
  cd ..
  ```
* **`cd ~` (o `cd` solo)**: Te teletransporta directamente a tu carpeta personal (`/home/usuario`), sin importar en qué rincón del sistema te encuentres.
  ```bash
  cd ~
  ```
* **`cd /`**: Te lleva directamente a la carpeta raíz principal de todo el sistema operativo Linux (`/`).
  ```bash
  cd /
  ```

---

## 3. Búsqueda, Inspección y Lectura de Archivos

* **`find <ruta_inicio> -name <archivo>`**: Busca archivos recursivamente dentro de todas las subcarpetas (incluidas las ocultas) a partir de una ruta inicial y devuelve su ruta completa.
  ```bash
  find ~ -name mission_brief.txt
  ```
* **`cat <archivo>`**: Lee e imprime en la pantalla de la terminal el contenido completo de un archivo de texto plano.
  ```bash
  cat mission_brief.txt
  cat /etc/os-release
  cat /root/flag.txt
  ```
* **`file <archivo>`**: Identifica el tipo real de un archivo (texto plano, imagen PNG, binario ejecutable) antes de abrirlo con `cat` para evitar llenar la pantalla de símbolos ilegibles.
  ```bash
  file Tux.png
  ```
* **`strings <archivo>`**: Extrae y muestra únicamente las cadenas de texto legibles escondidas dentro de un archivo binario o imagen.
  ```bash
  strings Tux.png
  ```

---

## 4. Reconocimiento del Sistema Operativo y Almacenamiento

* **`whoami`**: Imprime en pantalla el nombre del usuario con el que tienes abierta la sesión actual en la terminal.
  ```bash
  whoami
  ```
* **`uname -a`**: Muestra información completa del sistema: núcleo (Linux), nombre de host, versión exacta del kernel y arquitectura del procesador (`x86_64`).
  ```bash
  uname -a
  ```
* **`df -h`**: Comprueba el uso y espacio disponible de los discos y sistemas de archivos en formato legible para humanos (`-h`: GB y MB).
  ```bash
  df -h
  ```
* **`cat /etc/os-release`**: Lee el archivo de configuración del sistema que muestra el nombre exacto y la versión de la distribución de Linux instalada (por ejemplo, Ubuntu 24.04).
  ```bash
  cat /etc/os-release
  ```

---

## 5. Redes, Túnel VPN y Acceso Remoto (SSH)

* **`ip a`**: Muestra todas las tarjetas de red del equipo, su estado (`UP`/`DOWN`), direcciones MAC y direcciones IPv4 (`inet`).
  ```bash
  ip a
  ```
* **`ip a show tun0`**: Filtra y muestra exclusivamente el estado y la dirección IP virtual asignada dentro del túnel VPN de TryHackMe (`tun0`).
  ```bash
  ip a show tun0
  ```
* **`hostname -I`**: Imprime de forma limpia y directa únicamente las direcciones IP asignadas a tu máquina, sin texto adicional.
  ```bash
  hostname -I
  ```
* **`ssh <usuario>@<ip>`**: Abre una conexión de terminal remota y cifrada hacia otro servidor Linux a través de la red (puerto TCP 22).
  ```bash
  ssh sammie@10.65.174.183
  ```
* **`exit`**: Cierra la sesión remota actual (SSH o cambio de usuario con `su`) y te devuelve a tu sesión anterior o a tu máquina local.
  ```bash
  exit
  ```

---

## 6. Escalada de Privilegios y Auditoría de Historial

* **`su - <usuario>`**: Cambia tu sesión activa hacia otro usuario del sistema (*Switch User*), cargando su entorno completo. Si se usa con `root`, escala al superadministrador (`#`).
  ```bash
  su - johnny
  su - root
  ```
* **`cat /etc/passwd`**: Muestra la base de datos oficial de todas las cuentas de usuario registradas en Linux (nombres, UID, GID, directorio personal y shell asignada).
  ```bash
  cat /etc/passwd
  ```
* **`history`**: Muestra la lista numerada de los últimos comandos ejecutados en la terminal (clave en ciberseguridad para auditar actividad o detectar contraseñas tecleadas por error).
  ```bash
  history
  ```
* **`history | head -n <número>`**: Filtra y muestra únicamente las primeras `N` líneas del historial de comandos para revisar registros antiguos que no caben en pantalla.
  ```bash
  history | head -n 20
  ```
* **`history -d <número>`**: Elimina una línea específica y puntual del historial de comandos usando su número de índice.
  ```bash
  history -d 24
  ```

---

## 7. Utilidades de Terminal y Configuración de Teclado

* **`clear` (o `Ctrl + L`)**: Limpia el texto visible de la pantalla de la terminal sin cerrar tu sesión activa ni borrar tu historial de comandos.
  ```bash
  clear
  ```
* **`reset`**: Reinicia por completo la codificación visual de la terminal cuando se desconfigura tras abrir por error un archivo binario con `cat`.
  ```bash
  reset
  ```
* **`setxkbmap latam`**: Configura la distribución del teclado en Ubuntu al español de Latinoamérica para escribir símbolos como `@` (`AltGr + Q`) y `/` (`Shift + 7`).
  ```bash
  setxkbmap latam
  ```

---

## 8. Manipulación, Búsqueda Avanzada y Edición de Archivos

* **`cp <origen> <destino>`**: Crea una copia exacta de un archivo en otra ruta manteniendo intacto el original (usar `cp -r` para copiar carpetas completas).
  ```bash
  cp note Documents/
  ```
* **`mv <origen> <destino>`**: Mueve un archivo o carpeta hacia otra ubicación, o le cambia el nombre si se mantiene en la misma ruta.
  ```bash
  mv archivo_viejo.txt archivo_nuevo.txt
  ```
* **`rm <archivo>`**: Elimina definitivamente un archivo del sistema sin pasar por papelera (usar `rm -r` para borrar carpetas completas).
  ```bash
  rm prueba.txt
  ```
* **`touch <archivo>`**: Crea un archivo vacío al instante o actualiza su fecha de modificación si ya existe.
  ```bash
  touch notas.txt
  ```
* **`echo "<texto>" > <archivo>`**: Escribe texto directamente dentro de un archivo nuevo o sobrescribe su contenido (usar `>>` para agregar al final sin borrar).
  ```bash
  echo "Hola desde linux3" > prueba.txt
  ```
* **`grep -i "<palabra>" <archivo>`**: Busca una palabra o patrón de texto dentro de un archivo ignorando mayúsculas/minúsculas (`-i`).
  ```bash
  grep -i "thm" note2
  ```
* **`find / -name "<archivo>" 2>/dev/null`**: Busca un archivo en todo el disco duro ocultando los errores de `Permission denied` (canal 2 redirigido al agujero negro `/dev/null`).
  ```bash
  find / -name "task3" 2>/dev/null
  ```
* **`cut -d: -f1 /etc/passwd`**: Corta el archivo maestro de usuarios usando `:` como separador y muestra únicamente la primera columna (los nombres de usuario limpios).
  ```bash
  grep "bash" /etc/passwd | cut -d: -f1
  ```
* **`wc -l`**: Cuenta exactamente cuántas líneas tiene un archivo o la salida de otro comando (muy útil para contar usuarios o procesos).
  ```bash
  grep "bash" /etc/passwd | wc -l
  ```
* **`man <comando>`**: Abre el manual oficial interno de Linux para consultar todas las banderas y opciones de un comando (buscar con `/`, salir con `q`).
  ```bash
  man ls
  ```
* **`nano <archivo>`**: Abre el editor de texto de la terminal para crear o modificar archivos (Guardar: `Ctrl + O` y `Enter` | Salir: `Ctrl + X`).
  ```bash
  nano task3
  ```

---

## 9. Transferencia de Archivos por Red y Servidores Web

* **`python3 -m http.server <puerto>`**: Convierte tu carpeta actual en un servidor web temporal (puerto `8000` por defecto) para compartir archivos por la red hacia otra máquina. Se detiene con `Ctrl + C`.
  ```bash
  python3 -m http.server 8000
  ```
* **`wget http://<ip>:<puerto>/<archivo>`**: Descarga un archivo directamente desde un servidor web hacia tu carpeta actual en la terminal.
  ```bash
  wget http://10.67.166.173:8000/.flag.txt
  ```
* **`scp <origen> <destino>`**: Copia archivos de forma cifrada entre dos computadoras a través de SSH (subir hacia servidor o descargar hacia tu PC).
  ```bash
  scp ubuntu@192.168.1.30:/home/ubuntu/documents.txt notes.txt
  ```

---

## 10. Permisos, Privilegios y Auditoría de Usuarios

* **`id`**: Muestra tu identificación numérica de usuario (`UID`), grupo principal (`GID`) y todos los grupos a los que perteneces (vital para saber si estás en el grupo `sudo`).
  ```bash
  id
  ```
* **`sudo <comando>`**: Ejecuta un comando puntual con privilegios de administrador (`root`) si tu usuario está autorizado en `/etc/sudoers`.
  ```bash
  sudo apt update
  ```
* **`sudo -l`**: Lista qué comandos específicos tiene permiso de ejecutar tu usuario actual como administrador (clave en escalada de privilegios).
  ```bash
  sudo -l
  ```
* **`chmod <permisos> <archivo>`**: Modifica los permisos de lectura (`r=4`), escritura (`w=2`) y ejecución (`x=1`) de un archivo (ej. `chmod 600` restringe lectura/escritura solo al dueño).
  ```bash
  chmod 600 important
  ```
* **`who`**: Muestra qué usuarios tienen una sesión iniciada en el servidor en este preciso instante y desde qué IP se conectaron.
  ```bash
  who
  ```

---

## 11. Gestión de Servicios y Control de Procesos — Blue Team & Red Team

* **`ps`**: Muestra únicamente los procesos activos abiertos dentro de tu ventana de terminal actual junto con su `PID`.
  ```bash
  ps
  ```
* **`ps aux`**: Muestra absolutamente todos los procesos de todos los usuarios corriendo en el sistema, su dueño, consumo de CPU/RAM, estado (`STAT`) y comando.
  ```bash
  ps aux | grep "THM"
  ```
* **`top`**: Abre el monitor de procesos en tiempo real (muestra el total de tareas activas/dormidas, uso vivo de RAM y CPU; se sale con `q`).
  ```bash
  top
  ```
* **`kill <PID>`**: Envía la señal amable `SIGTERM` (código 15) para cerrar un proceso limpio usando su número `PID`.
  ```bash
  kill 1452
  ```
* **`kill -9 <PID>`**: Envía la señal forzada `SIGKILL` (código 9) para fulminar al instante un proceso colgado o un malware sin darle tiempo a guardar nada.
  ```bash
  kill -9 1452
  ```
* **`<comando> &` / `Ctrl + Z` / `fg`**: El símbolo `&` al final lanza un proceso en segundo plano; `Ctrl + Z` pausa el proceso actual y lo manda atrás; `fg` lo trae de vuelta al primer plano.
  ```bash
  sleep 60 &
  ```
* **`systemctl <acción> <servicio>`**: Controla los servicios del sistema en segundo plano (`start`: encender ahora | `stop`: apagar ahora | `restart`: reiniciar | `enable`: arrancar al iniciar el PC | `disable`: quitar arranque | `status`: ver salud).
  ```bash
  systemctl status ssh
  ```

---

## 12. ⭐ Comando Estrella: Radar de Defensa y Detección de Ataques

> ### 🛡️ COMANDO RADAR TOP 5 CONSUMO
> ```bash
> ps -eo pid,user,%cpu,%mem,stat,comm --sort=-%cpu | head -n 6
> ```
>
> **¿Para qué sirve en Ciberseguridad (Blue Team / Analista SOC / SysAdmin)?**
> 1. **Desglose técnico:** Lista todos los procesos activos (`-e`) mostrando únicamente las 6 columnas críticas (`-o`): el número de cédula del proceso (`PID`), su dueño (`USER`), porcentaje de procesador (`%CPU`), porcentaje de memoria RAM (`%MEM`), estado actual (`STAT`: `R`=corriendo, `S`=dormido) y nombre del programa (`comm`). Luego ordena toda la lista de mayor a menor consumo (`--sort=-%cpu`) y corta el resultado dejando solo el encabezado más los 5 procesos más pesados (`| head -n 6`).
> 2. **Aplicación real en defensa e incidentes:** Es tu herramienta de triaje inmediato para auditar la salud de un servidor Linux en segundos sin inundar la pantalla de texto innecesario. Permite detectar al instante ataques de *Cryptojacking* (minería ilegal consumiendo 99% de CPU), procesos maliciosos ejecutándose bajo usuarios web inesperados (como `www-data`) o conexiones inversas (*reverse shells*) ocultas, entregándote el número `PID` exacto en la primera columna para neutralizar el ataque de inmediato con `kill -9 <PID>`.

---

## 13. Control, Detención y Cuarentena de Procesos (`kill`, `stop` y `SIGSTOP`)

Complementando la gestión básica de procesos de la Sección 11, en respuesta a incidentes y administración de sistemas cuentas con acciones clave para neutralizar o aislar programas sospechosos en vivo:

* **`kill -STOP <PID>` y `kill -CONT <PID>` (Congelar / Poner en cuarentena un proceso en vivo)**: Envía la señal `SIGSTOP` al kernel para congelar por completo el proceso en memoria RAM: deja de consumir CPU, no ejecuta código ni envía tráfico de red, pero tampoco se borra de la memoria. Si luego confirmas que es seguro, `kill -CONT <PID>` lo descongela para que continúe.
  * **¿Por qué y para qué sirve?** Si matas un malware con `kill -9` antes de revisarlo, pierdes la evidencia en RAM; congelarlo con `-STOP` lo neutraliza al instante mientras auditas sus conexiones o archivos abiertos.

```bash
#!/bin/bash
pid_sospechoso=2190
kill -STOP "$pid_sospechoso"

if [ "$?" -eq 0 ]
then
    echo "[CUARENTENA] Proceso $pid_sospechoso congelado para análisis."
else
    echo "No se pudo congelar el PID $pid_sospechoso."
fi
# Si luego confirmas que es legítimo, lo reanudas con:
# kill -CONT "$pid_sospechoso"
```

* **Detención de Servicios vs. Terminación Forzada (`systemctl stop` frente a `kill -9`)**: Mientras que `sudo systemctl stop <servicio>` apaga un servicio del sistema de forma ordenada y limpia (por ejemplo `apache2` o `ssh`), `kill -9 <PID>` envía `SIGKILL` directo al núcleo de Linux para fulminar al instante un proceso colgado o malicioso cuando no responde al cierre normal.

```bash
#!/bin/bash
servicio="apache2"
sudo systemctl stop "$servicio"

if [ "$?" -eq 0 ]
then
    echo "Servicio $servicio detenido correctamente."
else
    echo "Error al detener el servicio $servicio."
fi
```

### Desglose Línea por Línea de los Scripts de Control
* `#!/bin/bash`: Shebang obligatorio en la primera línea; indica que el archivo debe ejecutarse con el intérprete Bash.
* `pid_sospechoso=2190` / `servicio="apache2"`: Declaran variables en Bash (sin espacios alrededor del signo `=`) para guardar el PID o el nombre del servicio.
* `kill -STOP "$pid_sospechoso"`: Aplica la señal `SIGSTOP` sobre el PID almacenado en la variable; las comillas dobles protegen el valor.
* `if [ "$?" -eq 0 ]`: Evalúa la variable especial `$?`, que guarda el código de salida del último comando ejecutado (`0` = éxito; distinto de `0` = error).
* `then` / `else` / `fi`: Ejecuta el bloque de confirmación si el comando devolvió `0`, o el bloque alternativo si falló, cerrando la decisión con `fi`.
* `# kill -CONT "$pid_sospechoso"`: Las líneas que inician con `#` son comentarios que Bash ignora; sirven como guía dentro del script.

---

## 14. Fundamentos de Scripting en Bash, Condicionales y Operadores

### Preparación, Permisos y Variables Clave en Bash
* **`chmod +x <script.sh>` y `./<script.sh>`**: Un archivo recién creado no tiene permiso de ejecución por seguridad. Con `chmod +x` habilitas su ejecución y con `./` lo corres desde tu carpeta actual.
  ```bash
  chmod +x escaner.sh && ./escaner.sh
  ```
* **`$1`, `$2`, `$@` y `$#` (Argumentos posicionales y conteo de parámetros)**: Permiten recibir datos externos al lanzar el script (una IP, archivo o usuario). `$1` es el primer argumento, `$2` el segundo, `$@` todos los argumentos juntos y `$#` la cantidad total de argumentos recibidos.
  ```bash
  #!/bin/bash
  if [ "$#" -lt 1 ]
  then
      echo "Uso: $0 <archivo_o_ip>"
      exit 1
  fi
  objetivo="$1"
  echo "Analizando objetivo: $objetivo"
  ```
* **`$?` (Código de salida del último comando ejecutado)**: Guarda el estado con el que terminó el comando anterior: `0` significa que funcionó sin errores y cualquier número entre `1` y `255` indica fallo o ausencia de coincidencia.

### Reglas de Oro para Condicionales en Bash (`if` / `then` / `else` / `fi`)
* **`if [ ... ]`**: Es la pregunta que evalúa el script. **Regla de oro de los espacios:** debe existir un espacio obligatorio después de `[` y otro antes de `]`, porque en Linux `[` es un comando real del sistema; si escribes `[algo]` sin espacios, Bash dará error.
* **`then`**: Significa *entonces*: ejecuta los comandos siguientes si la condición evaluada fue Verdadera (código `0`).
* **`else` y `elif`**: `else` significa *de lo contrario* (plan B cuando la condición fue Falsa); `elif` (*else if*) permite encadenar una segunda pregunta antes del `else`. Nunca se puede empezar un bloque con `elif`.
* **`fi`**: Es `if` escrito al revés; marca el cierre obligatorio del bloque condicional.

### Indicadores de Archivos Más Usados en Pruebas `[ ... ]`
* **`-r`** (*read*): Comprueba si el archivo existe y tienes permiso de lectura.
* **`-w`** (*write*): Comprueba si el archivo existe y tienes permiso de escritura.
* **`-x`** (*execute*): Comprueba si el archivo existe y tienes permiso de ejecución.
* **`-f`** (*file*): Comprueba si la ruta existe y es un archivo regular (no una carpeta).
* **`-d`** (*directory*): Comprueba si la ruta existe y es un directorio / carpeta.
* **`-z <cadena>` y `-n <cadena>`**: `-z` verifica si una cadena de texto está vacía; `-n` verifica si tiene contenido (no vacía).

```bash
#!/bin/bash
filename=$1
if [ -f "$filename" ] && [ -w "$filename" ]
then
    echo "hello" > "$filename"
else
    touch "$filename"
    echo "hello" > "$filename"
fi
```

### Acordeón Rápido de los 6 Operadores Numéricos en Bash

| Operador | Significado en inglés | Traducción | Símbolo matemático |
| :--- | :--- | :--- | :---: |
| `-eq` | Equal | Igual a | `==` |
| `-ne` | Not Equal | Diferente de | `!=` |
| `-gt` | Greater Than | Mayor que | `>` |
| `-ge` | Greater or Equal | Mayor o igual que | `>=` |
| `-lt` | Less Than | Menor que | `<` |
| `-le` | Less or Equal | Menor o igual que | `<=` |

---

## 15. Bucles en Bash (`for` y `while`) con Scripts Completos

* **Bucle `for` sobre una lista o rango (`{inicio..fin}`)**: Evita repetir a mano una tarea sobre muchos elementos. Recorre cada elemento de una lista explícita, un rango numérico o la salida de un comando (`$(...)`), ejecutando el bloque entre `do` y `done` en cada vuelta.
  ```bash
  #!/bin/bash
  for archivo in /etc/passwd /etc/shadow /etc/hosts
  do
      if [ -r "$archivo" ]
      then
          echo "[OK] Tienes lectura en: $archivo"
      else
          echo "[SIN ACCESO] No puedes leer: $archivo"
      fi
  done
  ```

* **Bucle `for` combinado con comandos de red y condicional `if` / `else`**: Recorre una lista de direcciones IP, ejecuta `ping` sobre cada una y evalúa `$?` para informar cuáles responden en la red.
  ```bash
  #!/bin/bash
  for ip in 127.0.0.1 10.10.10.10
  do
      ping -c 1 -W 1 "$ip" > /dev/null 2>&1
      if [ "$?" -eq 0 ]
      then
          echo "Host activo: $ip"
      else
          echo "Host sin respuesta: $ip"
      fi
  done
  ```

* **Bucle `while` con contador y condición (`while [ ... ]`)**: Repite un bloque de comandos **mientras** la condición sea verdadera. Es indispensable incrementar o actualizar la variable dentro del bucle para evitar un bucle infinito.
  ```bash
  #!/bin/bash
  intento=1
  max_intentos=3
  while [ "$intento" -le "$max_intentos" ]
  do
      if [ "$intento" -eq "$max_intentos" ]
      then
          echo "Último intento ($intento de $max_intentos)..."
      else
          echo "Intento $intento de $max_intentos..."
      fi
      intento=$((intento + 1))
  done
  ```

* **Bucle `while` leyendo un archivo línea por línea (`while IFS= read -r linea`)**: Es la forma limpia y segura de recorrer listas de usuarios, dominios, logs o wordlists línea por línea. `IFS=` evita recortar espacios al inicio o final y `-r` impide interpretar barras invertidas (`\`) como escape.
  ```bash
  #!/bin/bash
  lista=$1
  while IFS= read -r linea
  do
      if [ -z "$linea" ]
      then
          echo "Línea vacía omitida."
      else
          echo "Procesando entrada: $linea"
      fi
  done < "$lista"
  ```

* **Control de bucles con `break` y `continue`**: `break` sale de inmediato del bucle actual al cumplirse una condición; `continue` omite el resto de la vuelta actual y salta directo a la siguiente iteración.

---

## 16. Pipes (`|`), Redirecciones y Descriptores de Archivo (`2>/dev/null`)

En Linux, todo proceso abierto maneja tres canales estándar:
* **`0` (`stdin`)**: Entrada estándar (desde teclado).
* **`1` (`stdout`)**: Salida normal / exitosa en pantalla.
* **`2` (`stderr`)**: Mensajes de error en pantalla.

* **Pipe o tubería (`comando1 | comando2`)**: Conecta la salida normal (`stdout`) del primer comando directamente con la entrada estándar (`stdin`) del segundo, permitiendo filtrar, cortar y contar resultados en cadena sin crear archivos intermedios.
  ```bash
  cat /etc/passwd | grep "/bin/bash" | cut -d: -f1
  ```
* **`2>/dev/null` (Ocultar errores enviándolos al "agujero negro")**: El `2` selecciona el canal de errores (`stderr`), `>` redirige ese flujo y `/dev/null` es un dispositivo especial que descarta todo lo que recibe. Evita que mensajes masivos de `Permission denied` ensucien la pantalla al buscar archivos o auditar rutas restringidas.
  ```bash
  #!/bin/bash
  find / -name "config.php" 2>/dev/null
  if [ "$?" -eq 0 ]
  then
      echo "Búsqueda completada sin ruido de errores."
  else
      echo "No se encontraron coincidencias."
  fi
  ```
* **`> archivo` y `>> archivo` (Guardar o acumular salida estándar)**: `>` envía la salida normal a un archivo sobrescribiendo su contenido si ya existía; `>>` agrega la salida al final del archivo conservando lo anterior (ideal para logs de auditoría).
* **`2> errores.txt` (Guardar solo los errores en un archivo)**: Redirige únicamente el canal `2` (`stderr`) hacia un archivo de texto para revisar qué falló durante un escaneo o script sin mezclar errores con resultados válidos.
* **`&>/dev/null` o `> /dev/null 2>&1` (Silenciar salida normal y errores a la vez)**: Redirige tanto `stdout` (`1`) como `stderr` (`2`) hacia `/dev/null`. Muy usado en scripts cuando solo importa comprobar si el comando tuvo éxito mediante `$?`.
* **`< archivo` (Pasar un archivo como entrada estándar)**: Alimenta un comando o un bucle `while` leyendo los datos directamente desde un archivo en disco en lugar del teclado.

---

## 17. Herramientas de Triaje, Logs y Filtrado en Ciberseguridad

Comandos complementarios de uso diario en Blue Team / SOC y administración Linux para auditar red, registros y persistencia:

* **`ss -tulnp` (Puertos abiertos y conexiones en escucha)**: Muestra los sockets TCP (`-t`) y UDP (`-u`) en estado de escucha (`-l`), con puertos numéricos (`-n`) y el proceso/PID dueño (`-p`). Esencial para detectar puertos inesperados o servicios expuestos.
  ```bash
  ss -tulnp
  ```
* **`tail -n <N> <archivo>` y `journalctl -u <servicio>` (Auditoría de logs recientes)**: `tail` lee las últimas `N` líneas de un archivo de registro (como `/var/log/auth.log`); `journalctl` consulta los eventos del sistema y servicios administrados por `systemd`.
  ```bash
  grep -i "failed" /var/log/auth.log 2>/dev/null | tail -n 15
  ```
* **`find / -perm -4000 -type f 2>/dev/null` (Búsqueda de binarios SUID)**: Localiza archivos ejecutables que tienen activado el bit especial SUID (permiso `4000`), técnica estándar de auditoría y escalada de privilegios en Linux.
  ```bash
  find / -perm -4000 -type f 2>/dev/null
  ```
* **`crontab -l` y `ls -la /etc/cron*` (Revisión de tareas programadas / persistencia)**: Lista las tareas programadas del usuario actual y del sistema para verificar automatizaciones legítimas o detectar mecanismos de persistencia.
  ```bash
  crontab -l 2>/dev/null
  ```
* **`awk '{print $1, $2, $11}'` (Extracción de columnas separadas por espacios)**: Procesa salidas estructuradas por columnas (como `ps aux` o `ss`) e imprime únicamente los campos seleccionados.
  ```bash
  ps aux | awk '{print $1, $2, $11}' | head -n 10
  ```
* **`sort | uniq -c` (Ordenar y contar frecuencia de repeticiones)**: Ordena líneas alfabética o numéricamente y agrupa duplicados mostrando cuántas veces aparece cada elemento (ideal para detectar picos de intentos fallidos o shells asignadas).
  ```bash
  cut -d: -f7 /etc/passwd | sort | uniq -c
  ```

### Ejemplo Integrador: Auditoría Rápida Combinando Bucles, Pipes y `2>/dev/null`
```bash
#!/bin/bash
rutas="/var/log/auth.log /var/log/syslog"
for log in $rutas
do
    if [ -r "$log" ]
    then
        total=$(grep -i "error" "$log" 2>/dev/null | wc -l)
        echo "Archivo: $log -> Coincidencias de 'error': $total"
    else
        echo "No se puede leer $log (requiere permisos elevados)."
    fi
done
```

---

## 18. Gestión de Shells, Entrada Segura y Búsqueda Avanzada en Logs

Comandos nativos de Linux y Bash incorporados para administrar intérpretes, capturar credenciales de forma segura, verificar integridad con hashes y auditar archivos de registro con precisión:

* **`echo $SHELL` (Ver shell activa)**: Imprime la ruta completa de la shell predeterminada que estás utilizando actualmente en tu sesión (por ejemplo, `/bin/bash` o `/bin/zsh`).
  ```bash
  echo $SHELL
  ```
* **`cat /etc/shells` (Listar shells disponibles)**: Muestra la lista oficial de todas las shells válidas instaladas en el sistema operativo a las que puedes cambiar.
  ```bash
  cat /etc/shells
  ```
* **`chsh -s <ruta_shell>` (Cambiar shell predeterminada)**: Significa *Change Shell*. Modifica tu intérprete de comandos predeterminado para futuras sesiones usando una ruta válida de `/etc/shells`.
  ```bash
  chsh -s /bin/zsh
  ```
* **`read <variable>` (Capturar entrada del usuario)**: Comando interno de Bash que pausa la ejecución del script, espera a que el usuario escriba un dato por teclado y lo guarda dentro de la variable indicada.
  ```bash
  read username
  ```
* **`read -s <variable>` (Entrada silenciosa / oculta)**: Igual que `read`, pero la opción `-s` (*silent*) oculta los caracteres escritos en pantalla; estándar de seguridad en Linux para pedir PINs o contraseñas sin exponerlos ni revelar su longitud.
  ```bash
  read -s pin && echo ""
  ```
* **`read -sp "<mensaje>" <variable>` (Mensaje + entrada oculta)**: Combina `-p` (*prompt*: muestra el mensaje en pantalla) y `-s` (*silent*: oculta la escritura) en una sola línea limpia dentro de un script.
  ```bash
  read -sp "Enter your PIN: " pin && echo ""
  ```
* **`grep -q "<patrón>" <archivo>` (Búsqueda silenciosa para condicionales)**: La opción `-q` (*quiet*) busca el patrón sin imprimir nada en pantalla y solo devuelve código de salida `0` si encontró coincidencia; ideal dentro de bloques `if` en scripts de automatización.
  ```bash
  if grep -q "thm-flag01-script" /var/log/authentication.log; then echo "Encontrada"; fi
  ```
* **`grep -C <N> "<patrón>" <archivo>` (Búsqueda con contexto en logs)**: Muestra `N` líneas antes y `N` líneas después de cada coincidencia (*Context*). Clave en Blue Team / SOC para entender qué pasó antes y después de una alerta. Variantes: `-B <N>` (solo antes) y `-A <N>` (solo después).
  ```bash
  grep -C 3 "thm-flag01-script" /var/log/authentication.log
  ```
* **`grep -c "<patrón>" <archivo>` (Contar coincidencias)**: Con `-c` en minúscula (*count*) devuelve únicamente el número total de líneas que contienen el patrón buscado, sin mostrar el texto. Distinto a `-C` mayúscula (Linux distingue mayúsculas y minúsculas).
  ```bash
  grep -c "Failed password" /var/log/auth.log
  ```
* **`basename "<ruta>"` (Extraer solo el nombre del archivo)**: Recorta toda la ruta de carpetas de un archivo y devuelve únicamente su nombre limpio; muy usado dentro de scripts con sustitución de comandos `$(basename "$file")`.
  ```bash
  basename "/var/log/authentication.log"
  ```
* **`sha256sum` (Cálculo y verificación de hashes SHA-256)**: Genera la huella digital criptográfica SHA-256 de un archivo o cadena de texto. En ciberseguridad sirve para verificar integridad de archivos y evitar guardar contraseñas en texto plano (*hardcoded credentials*) dentro de scripts.
  ```bash
  echo -n "1996" | sha256sum
  ```
* **`cat -n <archivo>` (Leer archivo con líneas numeradas)**: Imprime el contenido completo de un archivo de texto agregando el número de línea a la izquierda, facilitando ubicar eventos o errores exactos en logs y scripts.
  ```bash
  cat -n /var/log/authentication.log
  ```