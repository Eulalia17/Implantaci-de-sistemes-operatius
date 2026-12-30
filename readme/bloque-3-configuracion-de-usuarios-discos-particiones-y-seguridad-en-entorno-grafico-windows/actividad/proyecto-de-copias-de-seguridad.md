# Proyecto de copias de seguridad

## BLOQUE 1 — IMPLANTACIÓN

## Actividad 1 — Entrega 1: Diseño y almacenamiento (10 puntos)

**Documento de referencia:** M369A6.1 · Diseño y almacenamiento\
**Parte:** A — Implantación. Capturas y explicación\
**Entorno principal:** Windows Server 2022 en VirtualBox\
**Máquinas de la práctica:** servidor, cliente Windows 10 y máquina NAS preparada con TrueNAS 13.0.

> **Criterio de presentación de cada apartado:** se indica el objetivo, los pasos realizados y los comandos utilizados, las capturas que sirven como evidencia (con hostname y fecha cuando aparecen en el documento), el resultado obtenido y los errores encontrados junto con su solución. Las referencias a páginas corresponden al PDF original de 33 páginas. Inserta las capturas originales en los lugares señalados.

***

### 0. Preparación del entorno

#### Objetivo

Preparar las máquinas virtuales que se utilizarán en la práctica y comprobar que el servidor está correctamente identificado, fechado y conectado a las redes necesarias antes de configurar los discos y los recursos compartidos.

#### Pasos realizados

1. Crear la máquina virtual del servidor en VirtualBox:
   * Nombre: `BlancoFernandez-srv`.
   * Sistema operativo: Windows Server 2022.
   * Memoria RAM: 4096 MB.
   * Disco del sistema: 50 GB.
   * ISO: Windows Server 2022.
   * Dos adaptadores de red:
     * Adaptador 1: red interna `intnet`, para comunicarse con las otras máquinas.
     * Adaptador 2: adaptador puente.
   * En la primera captura, la máquina aparece en estado guardado y todavía no tiene añadidos los discos de datos.
2. Crear la máquina virtual cliente:
   * Nombre: `BlancoFernandez-cli`.
   * Sistema operativo: Windows 10 22H2 en español.
   * Memoria RAM: 4096 MB.
   * Disco: 50 GB.
   * Un adaptador conectado a la misma red interna \`intnet) del servidor.
3. Preparar una tercera máquina virtual para NAS:
   * Nombre: `BlancoFernandez-nas`.
   * Tipo: FreeBSD de 64 bits.
   * Memoria RAM: 4096 MB.
   * Disco de 2 GB para instalar el sistema.
   * ISO: TrueNAS 13.0.
   * Dos adaptadores: red interna y adaptador puente.
4. Iniciar el servidor y comprobar su identificación, fecha y configuración de red desde CMD.

#### Comandos y comprobaciones

Ejecutar en el servidor:

```cmd
hostname
date /t
ipconfig
```

* `hostname`: muestra el nombre del equipo.
* `date /t`: muestra la fecha del sistema.
* `ipconfig`: permite comprobar las interfaces y direcciones IP.

**Datos comprobados en el servidor:**

| Interfaz         | Dirección IP  |
| ---------------- | ------------- |
| Red interna      | 192.168.10.10 |
| Adaptador puente | 192.168.1.44  |

#### Capturas y evidencias

* **Página 1, Cap. 1:** máquina virtual del servidor `BlancoFernandez-srv`, Windows Server 2022, en estado guardado.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 1, Cap. 2:** configuración del servidor: 4096 MB de RAM, disco de 50 GB, ISO de Windows Server 2022 y dos adaptadores de red.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 1, Cap. 3:** máquina cliente `BlancoFernandez-cli`, Windows 10, apagada.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 2, Cap. 4:** configuración del cliente: 4096 MB de RAM, disco de 50 GB, ISO de Windows 10 22H2 y red interna `intnet`.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 2, Cap. 5:** máquina NAS `BlancoFernandez-nas`, apagada.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 3, Cap. 6:** configuración de la NAS con FreeBSD de 64 bits, 4096 MB de RAM, disco de 2 GB, ISO de TrueNAS 13.0 y dos adaptadores de red.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 3, Cap. 7:** consola del servidor con el nombre del equipo, fecha y resultado de `ipconfig`. Esta evidencia permite identificar el hostname y la fecha de la comprobación.\
  **\[COMENTARIO: insertar aquí esta captura.]**

#### Resultado obtenido

Quedaron preparadas las tres máquinas virtuales. El servidor y el cliente comparten la red interna `intnet`; el servidor dispone además de un adaptador puente. Se verificó que el servidor tiene la IP interna 192.168.10.10 y la IP de puente 192.168.1.44.

#### Errores encontrados y soluciones

En esta fase no se documentan errores de configuración. Se comprobó la identificación del servidor y su conectividad antes de continuar.

***

### A1. Discos y conversión a dinámicos

#### Objetivo

Añadir los discos virtuales necesarios para el almacenamiento, distinguir el disco del sistema de los discos de datos y preparar dos discos para crear posteriormente un volumen reflejado.

#### Pasos realizados

1. Apagar la máquina virtual del servidor antes de modificar su almacenamiento.
2. Mantener el disco del sistema de 50 GB conectado al puerto SATA 0.
3. Añadir dos discos virtuales de 20 GB:
   * Primer disco de datos: puerto SATA 1.
   * Segundo disco de datos: puerto SATA 2.
4. Añadir un tercer disco de 10 GB en el puerto SATA 3.
5. Iniciar Windows Server y abrir **Administración de discos**.
6. Inicializar los discos de datos si Windows lo solicita.
7. Convertir a dinámicos únicamente los dos discos de 20 GB, ya que se utilizarán para el volumen reflejado.
8. Mantener como básico el disco de 10 GB, porque se utilizará para un volumen simple montado en una carpeta.

#### Comandos y herramientas

* VirtualBox → Configuración → Almacenamiento: añadir y comprobar los discos en los puertos SATA.
* Windows Server → Administración de discos: inicializar y convertir los discos de 20 GB a dinámicos.
* Para abrir la consola de administración se puede utilizar `diskmgmt.msc`.

#### Capturas y evidencias

* **Página 4, Cap. 8:** almacenamiento del servidor; disco del sistema de 50 GB en SATA 0 y los tres discos de datos añadidos.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 4, Cap. 9:** primer disco de datos de 20 GB conectado a SATA 1.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 5, Cap. 10:** segundo disco de datos de 20 GB conectado a SATA 2.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 5, Cap. 11:** tercer disco de 10 GB conectado a SATA 3.\
  **\[COMENTARIO: insertar aquí esta captura.]**

#### Resultado obtenido

El servidor dispone de un disco de sistema de 50 GB y tres discos de datos: dos de 20 GB destinados al espejo y uno de 10 GB destinado al volumen simple `Shaders`.

#### Errores encontrados y soluciones

No se describen errores durante la incorporación de los discos. La decisión de dejar el disco de 10 GB como básico es intencionada: no necesita convertirse a dinámico para crear el volumen simple.

***

### A2. Volumen reflejado E: (Proyectos)

#### Objetivo

Crear un volumen reflejado con los dos discos dinámicos de 20 GB para mantener una copia simultánea de los datos en ambos discos y comprobar que Windows reconoce el espejo como correcto.

#### Pasos realizados

1. Abrir **Administración de discos** en Windows Server.
2. Comprobar que los discos 1 y 2 están convertidos a dinámicos.
3. Crear un nuevo volumen reflejado utilizando ambos discos.
4. Asignar la letra `E:`.
5. Asignar el nombre `Proyectos`.
6. Formatear el volumen con NTFS.
7. Comprobar el estado del volumen y el espacio restante en cada disco.

#### Comandos y herramientas

* Herramienta gráfica: **Administración de discos** (`diskmgmt.msc`).
* Comprobación de identificación y fecha en CMD:

```cmd
hostname
date /t
```

#### Capturas y evidencias

* **Página 6, Cap. 12:** Administración de discos muestra el volumen reflejado `Proyectos (E:)`, de 15 GB, NTFS y estado correcto (_Healthy_). En cada disco quedan 4,98 GB sin asignar. En la parte superior se ve el hostname del servidor y la fecha.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 7, Cap. 13:** vista general de Administración de discos: Disco 0 básico con el sistema; discos 1 y 2 dinámicos con el espejo E:; Disco 3 básico con el volumen Shaders.\
  **\[COMENTARIO: insertar aquí esta captura.]**

#### Resultado obtenido

Se creó el volumen reflejado `Proyectos (E:)`, con 15 GB en NTFS. Los dos discos dinámicos participan en el espejo y Windows indica que el volumen está correcto (_Healthy_).

#### Errores encontrados y soluciones

No se documentan errores durante la creación del espejo. Se comprobó el estado _Healthy_ y que los dos discos participan en el volumen.

***

### A3. Volumen simple montado en C:\Shaders

#### Objetivo

Crear un volumen simple en el disco básico de 10 GB y montarlo en la carpeta `C:\Shaders`, sin asignarle una letra de unidad. Comprobar que se puede acceder al volumen desde el Explorador y escribir en él.

#### Pasos realizados

1. Abrir **Administración de discos**.
2. Localizar el Disco 3, de 10 GB, que permanece como básico.
3. Crear un volumen simple y formatearlo en NTFS con el nombre `Shaders`.
4. No asignar una letra de unidad.
5. Crear la carpeta `C:\Shaders` en el disco del sistema si todavía no existe.
6. Abrir las propiedades del volumen y seleccionar **Cambiar la letra y rutas de acceso de unidad**.
7. Añadir la ruta de montaje `C:\Shaders`.
8. Abrir el Explorador de archivos y entrar en `C:\Shaders`.
9. Crear un archivo de texto llamado `hola` para comprobar que el volumen permite escritura.

#### Comandos y herramientas

* Administración de discos → Cambiar la letra y rutas de acceso de unidad.
* Explorador de archivos → abrir `C:\Shaders` y crear el archivo de texto `hola`.
* Para comprobar el equipo y la fecha desde CMD:

```cmd
hostname
date /t
```

#### Capturas y evidencias

* **Página 8, Cap. 14:** Disco 3 básico con volumen `Shaders`, de 9,98 GB en NTFS y sin letra de unidad.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 9, Cap. 15:** ventana de cambio de letra y rutas; la única ruta asignada es `C:\Shaders`.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 9, Cap. 16:** captura directa de la misma ventana, donde se distingue la ruta `C:\Shaders`.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 10, Cap. 17:** Explorador de archivos; la carpeta Shaders aparece con un icono diferente porque es un punto de montaje.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 11, Cap. 18:** carpeta Shaders seleccionada y tamaño del volumen montado.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 11, Cap. 19:** acceso a `C:\Shaders` y creación del archivo de texto `hola`.\
  **\[COMENTARIO: insertar aquí esta captura.]**

#### Resultado obtenido

El volumen simple de 9,98 GB está formateado en NTFS, se mantiene como disco básico y queda montado en `C:\Shaders`, sin letra de unidad. La creación del archivo `hola` comprueba que se puede escribir en el volumen.

#### Errores encontrados y soluciones

No se documentan errores en el montaje. La comprobación de la ruta desde la ventana de Administración de discos y desde el Explorador confirma que el punto de montaje funciona.

***

### A4. Usuarios, grupos y recurso compartido

#### Objetivo

Crear usuarios y grupos locales en el servidor, compartir la carpeta `E:\Proyectos\Animación` y aplicar permisos diferentes para cada grupo. Comprobar el acceso local y remoto desde el cliente Windows 10.

#### Pasos realizados

##### 1. Crear los grupos y usuarios

1. Crear el grupo local `animadores` y añadir el usuario `anim1`.
2. Crear el grupo local `dirección` y añadir el usuario `dir1`.
3. Comprobar los miembros de los grupos.
4. Crear la carpeta `E:\Proyectos\Animación`.

##### 2. Configurar los permisos del recurso compartido

1. Compartir la carpeta `Animación`.
2. Dar al grupo `animadores` permisos de **Cambiar** y **Leer**.
3. Dar al grupo `dirección` únicamente permisos de **Leer**.
4. Comprobar los permisos desde Administración de equipos → Carpetas compartidas.
5. Ejecutar `net share` para verificar la ruta y los permisos del recurso compartido.

##### 3. Configurar los permisos NTFS

1. Abrir las propiedades de la carpeta y acceder a la pestaña **Seguridad**.
2. Asignar al grupo `animadores` el permiso **Modificar**, que incluye leer, ejecutar y escribir.
3. Asignar al grupo `dirección` los permisos **Leer y ejecutar**, **Mostrar el contenido de la carpeta** y **Leer**.
4. Comprobar la configuración avanzada:
   * Herencia desactivada.
   * No aparece el grupo Users.
   * CREATOR OWNER, SYSTEM y Administradores mantienen control total.
   * animadores tiene Modificar.
   * dirección tiene Leer y ejecutar.

##### 4. Probar los permisos localmente en el servidor

1. Abrir CMD como el usuario `anim1`.
2. Ejecutar `whoami` para verificar la identidad.
3. Crear un archivo de prueba dentro de `Animación` y comprobarlo con `dir`.
4. Repetir la prueba como `dir1`.
5. Comprobar que `dir1` puede listar y leer, pero no crear archivos.

##### 5. Probar el acceso desde el cliente

1. Comprobar la conectividad del cliente con el servidor, cuya IP interna es 192.168.10.10.
2. En el cliente, cuya IP es 192.168.10.20, ejecutar un ping al servidor.
3. Eliminar conexiones SMB anteriores para evitar que Windows reutilice credenciales:

```cmd
net use * /delete
```

4. Acceder al recurso compartido del servidor.
5. Probar primero el acceso con `dir1`: puede listar el contenido, pero no crear archivos.
6. Crear en el cliente los usuarios locales `anim1` y `dir1`, utilizando los mismos nombres y contraseñas que en el servidor.
7. Volver a conectar al recurso y comprobar el acceso con el usuario adecuado.
8. Abrir desde el cliente los archivos de prueba y comprobar la lectura y escritura permitidas.

#### Comandos utilizados

Comandos que aparecen en las comprobaciones de la práctica:

```cmd
hostname
date /t
whoami
dir
net localgroup
net share Animación
ping 192.168.10.10
net use * /delete
net use
```

* `whoami`: identifica el usuario con el que se está ejecutando CMD.
* `dir`: lista el contenido de la carpeta.
* `net localgroup`: permite consultar los grupos locales y sus miembros.
* `net share Animación`: muestra la configuración del recurso compartido.
* `ping 192.168.10.10`: comprueba la conectividad con el servidor.
* `net use * /delete`: elimina las conexiones de red abiertas para poder iniciar una nueva sesión con otras credenciales.
* `net use`: permite establecer o consultar conexiones con recursos compartidos.

#### Capturas y evidencias

* **Página 12, Cap. 20:** comprobación conjunta del hostname, la fecha, la carpeta Animación y los miembros de los grupos: anim1 pertenece a animadores y dir1 a dirección.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 12, Cap. 21:** comprobación individual de los grupos con `net localgroup`.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 13, Cap. 22:** permisos del recurso compartido: animadores tiene Cambiar y Leer.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 13, Cap. 23:** permisos del recurso compartido: dirección tiene Leer.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 14, Cap. 24:** comprobación de permisos desde Administración de equipos para animadores.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 14, Cap. 25:** comprobación desde Administración de equipos para dirección.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 15, Cap. 26:** resultado de `net share Animación`, con la ruta `E:\Proyectos\Animación` y permisos CHANGE para animadores y READ para dirección.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 15, Cap. 27:** pestaña Seguridad; animadores tiene Modificar.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 16, Cap. 28:** dirección tiene Leer y ejecutar, listar contenido y Leer, sin Modificar ni Escribir.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 16, Cap. 29:** permisos avanzados; herencia desactivada y lista de grupos y permisos.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 17, Cap. 30:** CMD como anim1; `whoami` confirma la identidad y `dir` muestra el archivo creado.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 17, Cap. 31:** prueba como dir1; aparece _Access is denied_ al intentar crear un archivo, aunque puede listar la carpeta.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 18, Cap. 32:** desde el cliente (192.168.10.20), ping correcto al servidor y limpieza de conexiones con `net use * /delete`.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 19, Cap. 33:** solicitud de credenciales al acceder al recurso compartido.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 20, Cap. 34:** conexión con dir1; puede listar, pero al crear un archivo recibe Acceso denegado.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 20, Cap. 35:** desde el Explorador aparece el aviso de que se necesitan permisos para modificar la carpeta.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 21, Cap. 36:** repetición de la prueba con dir1 y cierre de la conexión con `net use * /delete`.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 22, Cap. 37:** usuario anim1 creado en el cliente con el mismo nombre que en el servidor.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 23, Cap. 38:** propiedades de anim1 en el cliente; contraseña configurada para que no expire.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 24, Cap. 39:** creación del usuario dir1 en el cliente.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 24, Cap. 40:** lista de usuarios del cliente donde aparecen anim1 y dir1.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 25, Cap. 41:** acceso desde el cliente a `\\192.168.10.10\Animación`; se ven los archivos de prueba.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 26, Cap. 42:** apertura del archivo `prueba_animadores`, que contiene el texto «Prueba correcta».\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 26, Cap. 43:** apertura del archivo `prueba_cliente_anim1`, creado desde el cliente.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 27, Cap. 44:** escritura de «hola» en el archivo; en la captura todavía aparece pendiente de guardar.\
  **\[COMENTARIO: insertar aquí esta captura.]**

#### Resultado obtenido

El recurso compartido `Animación` funciona con permisos diferenciados:

| Grupo      | Permisos de recurso compartido | Permisos NTFS   |
| ---------- | ------------------------------ | --------------- |
| animadores | Cambiar y Leer                 | Modificar       |
| dirección  | Leer                           | Leer y ejecutar |

Las pruebas confirman que anim1 puede crear y modificar archivos. dir1 puede consultar el contenido, pero no escribir. Desde el cliente se accede al recurso compartido y se comprueba la lectura y escritura con las cuentas locales correspondientes.

#### Errores encontrados y soluciones

1. **Solicitud inicial de credenciales al entrar en el recurso compartido.** La sesión abierta en el cliente pertenecía a un usuario que no existía en el servidor.\
   **Solución aplicada:** crear en el cliente usuarios locales con el mismo nombre y contraseña que los del servidor (`anim1` y `dir1`). Al coincidir las credenciales locales, Windows puede realizar autenticación de paso NTLM sin volver a solicitarlas.
2. **Acceso denegado al intentar escribir como dir1.** No es un fallo de configuración: es el comportamiento esperado porque dirección solo tiene permisos de lectura.\
   **Solución:** no se cambia el permiso; se utiliza anim1 cuando se necesita crear o modificar archivos.
3. **Conexiones SMB anteriores que podían conservar credenciales.**\
   **Solución aplicada:** ejecutar `net use * /delete` antes de conectar con otro usuario.

***

### A5. Cuota NTFS en E:

#### Objetivo

Configurar una cuota NTFS en la unidad E: para limitar el espacio utilizado por los usuarios, mostrar una advertencia al alcanzar un umbral y bloquear nuevas escrituras cuando se supere el límite establecido. Verificar el funcionamiento con archivos de prueba.

#### Pasos realizados

##### 1. Configurar la cuota

1. Abrir las propiedades de la unidad `E:`.
2. Entrar en la pestaña **Cuota**.
3. Activar la administración de cuotas.
4. Activar la opción de denegar espacio en disco a los usuarios que superen el límite.
5. Establecer para los usuarios nuevos:
   * Límite: 5 GB.
   * Nivel de advertencia: 4 GB.
6. Añadir una entrada específica para el usuario `anim1` con los mismos valores.
7. Comprobar que la entrada de cuota aparece correctamente y que inicialmente utiliza 2 KB.

##### 2. Probar el aviso y el bloqueo

1. En el cliente, crear en `C:\Temp` dos archivos de prueba con `fsutil`: uno de 2,5 GB y otro de 2 GB.
2. Iniciar la copia hacia la unidad de red Z: utilizando `robocopy`.
3. Comprobar el resultado de la copia.
4. Revisar en el servidor el espacio utilizado por anim1.
5. Crear un tercer archivo de prueba de 1,5 GB e intentar copiarlo.
6. Comprobar el error de espacio insuficiente y que la cuota mantiene el consumo en 4,5 GB.
7. Retirar los archivos de prueba y comprobar que el consumo de anim1 vuelve a 2 KB.

#### Comandos utilizados

```cmd
fsutil
robocopy
```

* `fsutil`: se utilizó para crear archivos de prueba de gran tamaño.
* `robocopy`: se utilizó para copiar los archivos desde el cliente hacia la unidad de red.
* En los primeros intentos se utilizó `copy`, pero no llegó a copiar los archivos; se continuó la prueba con `robocopy`.

#### Capturas y evidencias

* **Página 28, Cap. 45:** propiedades de E:, pestaña Cuota; administración activada, denegación al superar el límite y valores de 5 GB con aviso a 4 GB.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 28, Cap. 46:** entrada de cuota específica para anim1, con límite de 5 GB y aviso a 4 GB.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 29, Cap. 47:** entrada de anim1 en estado correcto, con un consumo inicial de 2 KB.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 29, Cap. 48:** creación de archivos de prueba de 2,5 GB y 2 GB con fsutil y primeros intentos de copia.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 30, Cap. 49:** resultado de robocopy: se copia el archivo de 2,5 GB que faltaba y se omite el otro, sin errores en esa ejecución.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 30, Cap. 50:** en el servidor, anim1 ocupa 4,5 GB de los 5 GB (90 %) y el estado cambia a advertencia por haber superado los 4 GB.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 31, Cap. 51:** intento de copiar un archivo adicional de 1,5 GB; aparece ERROR 112, espacio en disco insuficiente.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 31, Cap. 52:** tras el intento, anim1 sigue ocupando 4,5 GB; el archivo de 1,5 GB no se ha copiado.\
  **\[COMENTARIO: insertar aquí esta captura.]**
* **Página 32, Cap. 53:** tras retirar los archivos de prueba, anim1 vuelve a ocupar 2 KB.\
  **\[COMENTARIO: insertar aquí esta captura.]**

#### Resultado obtenido

La cuota NTFS funciona correctamente:

* Límite máximo: 5 GB.
* Aviso: 4 GB.
* A los 4,5 GB, el usuario aparece en estado de advertencia.
* El intento de superar los 5 GB queda bloqueado con ERROR 112.
* Después de retirar los archivos de prueba, el consumo vuelve a 2 KB.

#### Errores encontrados y soluciones

1. **Los primeros intentos con `copy` no copiaron los archivos de prueba.**\
   **Solución aplicada:** realizar la prueba con `robocopy`, que permitió copiar el archivo de 2,5 GB y continuar la comprobación.
2. **ERROR 112: espacio en disco insuficiente al intentar copiar el archivo de 1,5 GB.**\
   **Causa:** el archivo habría superado el límite de cuota de 5 GB.\
   **Solución/resultado:** no se desactiva la cuota; se verifica que el bloqueo funciona y, al finalizar, se retiran los archivos de prueba para devolver el consumo a 2 KB.

***

### Preguntas de la actividad

#### 1. ¿Qué cambia al convertir un disco básico en dinámico?

Un disco básico trabaja con particiones, que quedan dentro de un solo disco. Un disco dinámico trabaja con volúmenes y Windows guarda la información de estos en una base de datos propia, lo que permite crear volúmenes que usan varios discos (reflejado, seccionado o distribuido).

En esta práctica solo se han convertido los dos discos de 20 GB porque son los que necesita el espejo. El de 10 GB se queda como básico porque para un volumen simple no hace falta. El inconveniente es que otros sistemas no suelen leer bien los discos dinámicos y volver a básico obliga a borrar los volúmenes.

#### 2. ¿Por qué el volumen reflejado no sustituye a una copia de seguridad?

Todo lo que se escribe en un disco se escribe a la vez en el otro. Si se rompe un disco, los datos siguen en el segundo, pero si se borra un archivo, se modifica mal o entra un virus, el cambio se aplica en los dos al momento. Además, los dos discos están en el mismo equipo. Para poder recuperar datos hace falta una copia aparte y con versiones anteriores.

#### 3. ¿Cómo se combinan los permisos del recurso compartido y los permisos NTFS?

En esta práctica se han configurado los dos tipos de permisos con el mismo criterio. Cuando se entra por red se aplican los dos y prevalece el más restrictivo.

#### 4. ¿Por qué no pide credenciales un usuario del cliente con el mismo nombre y contraseña que uno del servidor?

Como no hay Active Directory, cada equipo tiene sus propios usuarios. Si se inicia sesión en el cliente con un usuario que tiene el mismo nombre y la misma contraseña que uno del servidor, Windows envía esos datos automáticamente al conectarse (autenticación NTLM de paso). El servidor los compara con su usuario local, coinciden y deja entrar sin preguntar.

***

### Resumen final de resultados

| Elemento           | Configuración / resultado                                 |
| ------------------ | --------------------------------------------------------- |
| Servidor           | Windows Server 2022; hostname `BlancoFernandez-srv`       |
| Cliente            | Windows 10 22H2; hostname `BlancoFernandez-cli`           |
| NAS preparada      | TrueNAS 13.0; hostname `BlancoFernandez-nas`              |
| Red interna        | Servidor 192.168.10.10; cliente 192.168.10.20             |
| Disco del sistema  | 50 GB, básico                                             |
| Volumen reflejado  | `Proyectos (E:)`, 15 GB, NTFS, dinámico y Healthy         |
| Volumen simple     | `Shaders`, 9,98 GB, NTFS, básico, montado en `C:\Shaders` |
| Recurso compartido | `E:\Proyectos\Animación`                                  |
| Grupo animadores   | Cambiar/Leer en el recurso; Modificar en NTFS             |
| Grupo dirección    | Leer en el recurso; Leer y ejecutar en NTFS               |
| Cuota de anim1     | 5 GB de límite y aviso a 4 GB; bloqueo comprobado         |

### Evidencias: hostname y fecha

Las capturas de la práctica deben permitir identificar el equipo y el momento de la comprobación. En el PDF original, la evidencia de preparación de la red de la **página 3 (Cap. 7)** muestra `hostname`, `date /t` e `ipconfig`; la de la **página 6 (Cap. 12)** muestra el hostname y la fecha junto al estado del volumen reflejado.

Para nuevas capturas de cada apartado, deja visible en CMD:

```cmd
hostname
date /t
```

A continuación, realiza la operación o muestra la ventana de configuración correspondiente. No se debe inventar una fecha: debe aparecer la fecha real del momento en que se tome cada captura.

***

## BLOQUE 2 — DISEÑO CONCEPTUAL

### Objetivo del diseño

Definir la arquitectura y las decisiones técnicas para disponer de un entorno Windows que permita organizar el almacenamiento, compartir proyectos entre usuarios y preparar una solución de copias de seguridad. Este bloque describe la planificación y el diseño lógico; no debe confundirse con las tareas que ya se han ejecutado y demostrado en el bloque de implantación.

### Requisitos y alcance

* Disponer de un servidor Windows Server 2022 para centralizar los datos y administrar los recursos compartidos.
* Disponer de un equipo cliente Windows 10 para acceder a los recursos y validar los permisos desde otro equipo.
* Preparar una máquina NAS con TrueNAS 13.0 como plataforma separada para el almacenamiento de copias.
* Separar el almacenamiento del sistema operativo del almacenamiento de datos.
* Mantener disponibilidad ante el fallo de un disco mediante un volumen reflejado.
* Organizar los datos de trabajo en carpetas y controlar el acceso mediante usuarios, grupos y permisos.
* Limitar el consumo de almacenamiento mediante cuotas NTFS.
* Diseñar las copias de seguridad como una protección independiente del espejo de discos, con posibilidad de recuperar versiones anteriores.

### Arquitectura lógica propuesta

| Componente                          | Función dentro del diseño                                                                    |
| ----------------------------------- | -------------------------------------------------------------------------------------------- |
| Servidor `BlancoFernandez-srv`      | Windows Server 2022; administra discos, carpetas, usuarios, grupos, permisos y cuotas.       |
| Cliente `BlancoFernandez-cli`       | Windows 10; accede a los recursos compartidos y permite comprobar los permisos desde la red. |
| NAS `BlancoFernandez-nas`           | TrueNAS 13.0; equipo separado previsto para almacenar copias de seguridad.                   |
| Red interna `intnet`                | Red privada de laboratorio para la comunicación entre las máquinas.                          |
| Adaptador puente del servidor y NAS | Conectividad adicional con la red externa del laboratorio.                                   |

### Diseño de red

La red interna del laboratorio utiliza el segmento 192.168.10.0/24. En la implantación se documentan las direcciones 192.168.10.10 para el servidor y 192.168.10.20 para el cliente. El servidor dispone además de una interfaz puente con dirección 192.168.1.44.

```
                   Red externa / LAN
                         |
                  Adaptador puente
                         |
              +----------------------+
              | Servidor Windows     |
              | BlancoFernandez-srv  |
              | 192.168.1.44         |
              | 192.168.10.10        |
              +----------+-----------+
                         |
                  Red interna intnet
                         |
             +-----------+-----------+
             |                       |
     +-------+--------+      +-------+--------+
     | Cliente Windows|      | NAS TrueNAS     |
     | BlancoFernandez-cli    | BlancoFernandez-nas
     | 192.168.10.20  |      | IP no indicada |
     +----------------+      +----------------+
```

> La dirección IP de la NAS no aparece especificada en la documentación de esta entrega; debe asignarse y documentarse durante su configuración.

### Diseño del almacenamiento

| Recurso      | Diseño previsto           | Finalidad                                          |
| ------------ | ------------------------- | -------------------------------------------------- |
| Disco 0      | 50 GB, básico             | Sistema operativo Windows Server 2022.             |
| Discos 1 y 2 | 20 GB cada uno, dinámicos | Volumen reflejado `Proyectos (E:)` en NTFS.        |
| Disco 3      | 10 GB, básico             | Volumen simple `Shaders`, montado en `C:\Shaders`. |
| NAS          | Almacenamiento separado   | Destino previsto para las copias de seguridad.     |

El espejo mejora la disponibilidad ante el fallo físico de uno de los discos, pero no sustituye una copia de seguridad: una eliminación accidental, corrupción o infección puede replicarse en ambos discos.

### Diseño de usuarios, grupos y permisos

Se definen dos perfiles de acceso para la carpeta compartida `E:\Proyectos\Animación`:

| Grupo      | Usuario | Permisos previstos                                         |
| ---------- | ------- | ---------------------------------------------------------- |
| animadores | anim1   | Cambiar/Leer en el recurso compartido y Modificar en NTFS. |
| dirección  | dir1    | Leer en el recurso compartido y Leer y ejecutar en NTFS.   |

Al acceder por red se aplican los permisos del recurso compartido y los permisos NTFS; prevalece la combinación más restrictiva.

### Diseño de cuotas

Se establece como política de almacenamiento una cuota de 5 GB por usuario, con aviso al alcanzar 4 GB. El objetivo es advertir antes de llegar al límite y evitar que un usuario consuma más espacio del asignado.

### Diseño conceptual de las copias de seguridad

**\[COMENTARIO: insertar aquí el esquema gráfico del servidor, el cliente y la NAS, indicando discos, particiones, volúmenes, tamaños, puntos de montaje y sistemas de ficheros.]**

La NAS se plantea como destino separado del servidor para mantener copias independientes del volumen reflejado. La política debe concretarse en la siguiente fase de configuración:

1. Identificar las carpetas y datos que se deben proteger, empezando por `E:\Proyectos\Animación`.
2. Definir una programación de copias periódicas y una retención de varias versiones.
3. Almacenar las copias en la NAS, separadas de los discos que contienen los datos originales.
4. Restringir el acceso al repositorio de copias a las cuentas administrativas necesarias.
5. Registrar fecha, resultado y posibles errores de cada ejecución.
6. Realizar una prueba de restauración para verificar que los datos pueden recuperarse.

> **Estado:** la documentación de esta entrega acredita la preparación de la máquina NAS, pero no muestra todavía la configuración de tareas, programación ni restauración de copias. Esos pasos deberán documentarse cuando se implanten.

### Resultado esperado del diseño

* Arquitectura de laboratorio definida con servidor, cliente y NAS.
* Almacenamiento del sistema separado del almacenamiento de datos.
* Volumen reflejado para los proyectos y volumen simple montado para Shaders.
* Acceso a los recursos organizado mediante grupos y permisos.
* Cuotas para controlar el consumo.
* NAS prevista como destino externo para copias, con programación, retención y pruebas de restauración pendientes de concretar.

***
