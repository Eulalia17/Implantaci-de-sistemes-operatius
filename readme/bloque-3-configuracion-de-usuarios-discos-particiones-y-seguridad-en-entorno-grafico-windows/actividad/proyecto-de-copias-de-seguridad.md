# Proyecto de copias de seguridad

## Actividad 1 — Entrega 1: Diseño y almacenamiento (10 puntos)

**Documento de referencia:** M369A6.1 · Diseño y almacenamiento\
**Parte:** A — Implantación. Capturas y explicación\
**Entorno principal:** Windows Server 2022 en VirtualBox\
**Máquinas de la práctica:** servidor, cliente Windows 10 y máquina NAS preparada con TrueNAS 13.0.

<figure><img src="../../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

NEXUS Studio: necesita mejorar su infraestructura informática porque su servidor actual no tiene redundancia, cuotas ni copias de seguridad.

Para solucionarlo, debemos crear tres máquinas virtuales:

* **Servidor:** Windows Server 2022.
* **Cliente:** Windows 10 Pro.
* **NAS:** TrueNAS SCALE con 8 GB de RAM.

Cada máquina tendrá los discos indicados en la tabla de la práctica. Las tres deben estar conectadas a una red interna, con IP estática y resolución de nombres. Además, hay que habilitar ICMP en el firewall del servidor para comprobar la conectividad.

***

## Bloque 1 — Implantación

### 1.0 — Preparación del entorno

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

**Cap 1:** Esta es la máquina del servidor en VirtualBox. La he llamado BlancoFernandez-srv y lleva Windows Server 2022. En el momento de la captura tenía el estado guardado.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.17.28.jpeg" alt="" height="45" width="600">



Cap 2:Aquí se ve la configuración del servidor: 4096 MB de RAM, un disco de 50 GB para el sistema, la ISO de Windows Server 2022 y dos adaptadores de red. El primero está en red interna (intnet) para hablar con las otras máquinas y el segundo en adaptador puente. En este momento todavía no había añadido los discos de datos.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.19.10.jpeg" alt="" height="375" width="600">



Cap 3: Esta es la máquina cliente, BlancoFernandez-cli, con Windows 10. Aparece apagada.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.21.20.jpeg" alt="" height="45" width="600">



Cap. 4:  En la configuración del cliente le he puesto 4096 MB de RAM, un disco de 50 GB y la ISO de Windows 10 22H2 en español. Solo tiene un adaptador, en la red interna intnet, que es la misma del servidor.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.22.14.jpeg" alt="" height="388" width="600">



Cap 5: Esta es la tercera máquina, BlancoFernandez-nas, que de momento está apagada.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.23.19.jpeg" alt="" height="39" width="600">



Cap 6: La máquina NAS está configurada como FreeBSD de 64 bits, con 4096 MB de RAM, un disco de 2 GB para instalar el sistema y la ISO de TrueNAS 13.0. También tiene un adaptador en red interna y otro en puente.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.24.19.jpeg" alt="" height="396" width="600">



Cap 7: Antes de seguir he comprobado el nombre del equipo, la fecha y la red con hostname, date /t e ipconfig. El servidor tiene la IP 192.168.10.10 en la red interna y la 192.168.1.44 en el adaptador puente.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.24.57.jpeg" alt="" height="370" width="600">

#### Resultado obtenido

Quedaron preparadas las tres máquinas virtuales. El servidor y el cliente comparten la red interna `intnet`; el servidor dispone además de un adaptador puente. Se verificó que el servidor tiene la IP interna 192.168.10.10 y la IP de puente 192.168.1.44.

#### Errores encontrados y soluciones

En esta fase no se documentan errores de configuración. Se comprobó la identificación del servidor y su conectividad antes de continuar.

***

### 1.1 — Discos y conversión a dinámicos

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

Cap 8: En el almacenamiento del servidor he dejado el disco del sistema, de 50 GB, en el puerto SATA 0. Debajo se ven los tres discos que he añadido para la práctica.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.25.40.jpeg" alt="" height="342" width="600">



Cap 9: Este es el primer disco de datos, de 20 GB, conectado al puerto SATA 1. Lo uso como uno de los dos discos del espejo.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.26.22.jpeg" alt="" height="344" width="600">



Cap 10: El segundo disco de 20 GB está en el puerto SATA 2 y es la pareja del anterior para el volumen reflejado.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.27.14.jpeg" alt="" height="340" width="600">



Cap 11: El tercer disco es de 10 GB, en el puerto SATA 3. Es el que luego monto como la carpeta C:\Shaders.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.27.53.jpeg" alt="" height="343" width="600">



#### Resultado obtenido

El servidor dispone de un disco de sistema de 50 GB y tres discos de datos: dos de 20 GB destinados al espejo y uno de 10 GB destinado al volumen simple `Shaders`.

#### Errores encontrados y soluciones

No se describen errores durante la incorporación de los discos. La decisión de dejar el disco de 10 GB como básico es intencionada: no necesita convertirse a dinámico para crear el volumen simple.

***

### 1.2 — Volumen reflejado E: (Proyectos)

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

Cap 12: En Administración de discos se ve que el Disco 1 y el Disco 2 ya son dinámicos y forman el volumen reflejado Proyectos (E:), de 15 GB en NTFS. En cada disco quedan 4,98 GB sin asignar y el estado es correcto (Healthy). Arriba se ve el nombre del servidor y la fecha.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.28.48.jpeg" alt="" height="420" width="523">



Cap 13: Vista general de Administración de discos. El Disco 0 sigue siendo básico con el sistema, los discos 1 y 2 son dinámicos con el espejo E: y el Disco 3 es básico con el volumen Shaders.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.29.36.jpeg" alt="" height="470" width="353">



#### Resultado obtenido

Se creó el volumen reflejado `Proyectos (E:)`, con 15 GB en NTFS. Los dos discos dinámicos participan en el espejo y Windows indica que el volumen está correcto (_Healthy_).

#### Errores encontrados y soluciones

No se documentan errores durante la creación del espejo. Se comprobó el estado _Healthy_ y que los dos discos participan en el volumen.

***

### 1.3 — Volumen simple montado en C:\Shaders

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

Cap 14: Aquí aparece el Disco 3, básico, con un volumen de 9,98 GB en NTFS llamado Shaders. No tiene letra de unidad.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.30.16.jpeg" alt="" height="420" width="527">



Cap 15: En la opción de cambiar letra y rutas de acceso del volumen Shaders se ve que la única ruta asignada es C:\Shaders, sin ninguna letra.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.30.48.jpeg" alt="" height="470" width="353">



Cap 16: La misma ventana en captura directa, donde se lee mejor la ruta C:\Shaders y los datos del volumen en la lista de arriba.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.31.16.jpeg" alt="" height="420" width="512">



Cap 17: Entrando en el disco C: aparece la carpeta Shaders con un icono distinto al de las demás, porque en realidad es el punto de montaje del disco de 10 GB.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.31.56.jpeg" alt="" height="470" width="353">



Cap 18: Otra vista de C: con la carpeta Shaders seleccionada, donde se ve el tamaño del volumen montado.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.32.28.jpeg" alt="" height="420" width="559">



Cap 19: He entrado en C:\Shaders y he creado un archivo de texto llamado hola para comprobar que se puede escribir en el volumen.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.32.53.jpeg" alt="" height="269" width="600">



#### Resultado obtenido

El volumen simple de 9,98 GB está formateado en NTFS, se mantiene como disco básico y queda montado en `C:\Shaders`, sin letra de unidad. La creación del archivo `hola` comprueba que se puede escribir en el volumen.

#### Errores encontrados y soluciones

No se documentan errores en el montaje. La comprobación de la ruta desde la ventana de Administración de discos y desde el Explorador confirma que el punto de montaje funciona.

***

### 1.4 — Usuarios, grupos y recurso compartido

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

Cap 20: Con un solo comando he mostrado el nombre del servidor, la fecha, la carpeta que hay dentro de E:\Proyectos (Animación) y los miembros de los dos grupos. En animadores está anim1 y en dirección está dir1.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.33.42.jpeg" alt="" height="311" width="600">



Cap 21: Comprobación de los dos grupos por separado con net localgroup: anim1 pertenece a animadores y dir1 a dirección.

<figure><img src="../../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>



Cap 22: En los permisos de recurso compartido de Animación, el grupo animadores tiene permitido Cambiar y Leer.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.38.19.jpeg" alt="" height="420" width="558">



Cap 23: En la misma ventana, el grupo dirección solo tiene permitido Leer.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.38.55.jpeg" alt="" height="420" width="555">



Cap 24: He revisado lo mismo desde Administración de equipos, en Carpetas compartidas. Animadores mantiene Cambiar y Leer.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.39.35.jpeg" alt="" height="420" width="559">



Cap 25: Y aquí dirección, también desde Administración de equipos, solo con Leer.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.40.03.jpeg" alt="" height="420" width="555">



Cap 26: Con net share Animación se ve la ruta E:\Proyectos\Animación y los permisos: CHANGE para animadores y READ para dirección.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.40.36.jpeg" alt="" height="311" width="600">



Cap 27: En la pestaña Seguridad, animadores tiene el permiso de Modificar, que incluye leer, ejecutar y escribir.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.41.08.jpeg" alt="" height="420" width="564">



Cap 28: Dirección tiene lectura y ejecución, listar el contenido y leer. No tiene ni modificar ni escribir.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.41.32.jpeg" alt="" height="420" width="559">



Cap 29: En la configuración avanzada se ve que la herencia está desactivada (el botón ofrece habilitarla) y que no aparece el grupo Users. Quedan CREATOR OWNER, SYSTEM y Administradores con control total, animadores con Modificar y dirección con lectura y ejecución.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.41.58.jpeg" alt="" height="420" width="559">



Cap 30: He abierto un CMD como anim1 (lo confirmo con whoami), he creado el archivo prueba\_animadores.txt dentro de Animación y con dir se ve que se ha guardado.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.42.32.jpeg" alt="" height="313" width="600">



Cap 31: He repetido la prueba como dir1. Al intentar crear un archivo me da Access is denied, pero sí puedo listar la carpeta y ver el archivo de animadores.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.43.13.jpeg" alt="" height="317" width="600">



Cap 32: En el cliente (IP 192.168.10.20) he hecho ping al servidor y responde a los 4 paquetes. Después he ejecutado net use \* /delete para asegurarme de que no quedaba ninguna conexión abierta.

<figure><img src="../../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>



Cap 33: Al intentar entrar en el recurso del servidor, el cliente me ha pedido las credenciales de red. Pasa porque la sesión que tengo abierta en el cliente es de un usuario que no existe en el servidor.

<figure><img src="../../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>



Cap 34: Me he conectado con net use indicando el usuario dir1. Puedo listar el contenido con dir, pero al intentar crear un archivo me sale Acceso denegado.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.47.50.jpeg" alt="" height="420" width="505">



Cap 35: Desde el Explorador pasa lo mismo: al intentar hacer un cambio en la carpeta sale el aviso de que necesito permisos.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.48.23.jpeg" alt="" height="420" width="500">



Cap 36: Se repite la comprobación de dir1 con Acceso denegado y al final cierro la conexión con net use \* /delete para poder entrar con otro usuario.

<figure><img src="../../../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>



Cap 37: En Usuarios y grupos locales del cliente ya estaba creado anim1, con el mismo nombre que el usuario del servidor.

<figure><img src="../../../.gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>



Cap 38: Propiedades de anim1 en el cliente. He dejado marcado que la contraseña no expire.

<figure><img src="../../../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>



Cap 39: También he creado en el cliente el usuario dir1, con su contraseña.

<figure><img src="../../../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>



Cap 40: La lista de usuarios del cliente ya muestra anim1 y dir1.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.54.27.jpeg" alt="" height="470" width="353">



Cap 41: Desde el cliente he entrado en \\\192.168.10.10\Animación con el Explorador. Se ven el archivo de prueba de animadores y el de prueba del cliente.

<figure><img src="../../../.gitbook/assets/image (14).png" alt=""><figcaption></figcaption></figure>



Cap 42: He abierto prueba\_animadores desde el cliente y se lee el texto Prueba correcta, que escribí en el servidor.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.56.32.jpeg" alt="" height="420" width="501">



Cap 43: He abierto el archivo prueba\_cliente\_anim1, creado desde el cliente, que todavía está vacío.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.57.04.jpeg" alt="" height="420" width="566">



Cap 44: He escrito hola dentro del archivo. En la captura todavía aparece sin guardar (el asterisco del título).

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.57.32.jpeg" alt="" height="420" width="504">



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

### 1.5 — Cuota NTFS en E:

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

Cap 45: En las propiedades de E:, pestaña Cuota, he activado la administración de cuotas y la opción de denegar espacio al pasar el límite. El límite para usuarios nuevos es de 5 GB con aviso a los 4 GB.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.58.10.jpeg" alt="" height="420" width="554">



Cap 46: He añadido una entrada de cuota para anim1 con límite de 5 GB y aviso a 4 GB.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.58.31.jpeg" alt="" height="299" width="600">



Cap 47: La entrada de anim1 ya aparece en la lista, en estado correcto y usando solo 2 KB.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.59.00.jpeg" alt="" height="369" width="600">



Cap 48: En el cliente he creado con fsutil dos archivos de prueba, uno de 2,5 GB y otro de 2 GB, en C:\Temp. Después he empezado a copiarlos a la unidad Z: con robocopy. Los primeros intentos con copy no llegaron a copiar nada.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 09.59.32.jpeg" alt="" height="312" width="600">



Cap 49: Resultado de robocopy: copia el archivo de 2,5 GB que faltaba y omite el otro, sin errores.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 10.00.01.jpeg" alt="" height="316" width="600">



Cap 50: En el servidor anim1 ya ocupa 4,5 GB de 5 GB (90 %) y el estado cambia a advertencia porque ha pasado los 4 GB.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 10.00.35.jpeg" alt="" height="370" width="600">



Cap 51: He creado otro archivo de 1,5 GB y al copiarlo sale ERROR 112, espacio en disco insuficiente. Con ese archivo se superarían los 5 GB, así que la cuota lo bloquea.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 10.00.59.jpeg" alt="" height="311" width="600">



Cap 52: Después del intento, anim1 sigue en 4,5 GB, o sea que el archivo de 1,5 GB no se ha copiado.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 10.01.28.jpeg" alt="" height="370" width="600">



Cap 53: Al final, con los archivos de prueba ya fuera, anim1 vuelve a ocupar solo 2 KB.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 10.01.54.jpeg" alt="" height="372" width="600">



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

Las capturas de la práctica deben permitir identificar el equipo y el momento de la comprobación. En el PDF original, la evidencia de preparación de la red muestra `hostname`, `date /t` e `ipconfig`; muestra el hostname y la fecha junto al estado del volumen reflejado.

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 10.02.48.jpeg" alt="" height="370" width="600">

<img src="../../../.gitbook/assets/Pasted image 2026-12-30 10.03.12.jpeg" alt="" height="420" width="523">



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

{% file src="../../../.gitbook/assets/Disño conceptual.drawio" %}

<figure><img src="../../../.gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

***

## BLOQUE 3 — Preguntas de la actividad

##### 3.1 — ¿Qué cambia al convertir un disco básico en dinámico?

Un disco básico trabaja con particiones, que quedan dentro de un solo disco. Un disco dinámico trabaja con volúmenes y Windows guarda la información de estos en una base de datos propia, lo que permite crear volúmenes que usan varios discos (reflejado, seccionado o distribuido). En esta práctica solo se han convertido los dos discos de 20 GB porque son los que necesita el espejo. El de 10 GB se queda como básico porque para un volumen simple no hace falta. El inconveniente es que otros sistemas no suelen leer bien los discos dinámicos y volver a básico obliga a borrar los volúmenes.

​

##### 3.2 —  ¿Por qué el volumen reflejado no sustituye a una copia de seguridad?

Todo lo que se escribe en un disco se escribe a la vez en el otro. Si se rompe un disco, los datos siguen en el segundo, pero si se borra un archivo, se modifica mal o entra un virus, el cambio se aplica en los dos al momento. Además, los dos discos están en el mismo equipo. Para poder recuperar datos hace falta una copia aparte y con versiones anteriores.

​

##### 3.3 —  ¿Cómo se combinan los permisos del recurso compartido y los permisos NTFS?

En esta práctica se han configurado los dos tipos de permisos con el mismo criterio. Cuando se entra por red se aplican los dos y prevalece el más restrictivo.

​

##### 3.4 — ¿Por qué no pide credenciales un usuario del cliente con el mismo nombre y contraseña que uno del servidor?

Como no hay Active Directory, cada equipo tiene sus propios usuarios. Si se inicia sesión en el cliente con un usuario que tiene el mismo nombre y la misma contraseña que uno del servidor, Windows envía esos datos automáticamente al conectarse (autenticación NTLM de paso). El servidor los compara con su usuario local, coinciden y deja entrar sin preguntar.
