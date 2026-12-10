# M369A1 - Sistemas

## Módulo 369: Implantación de Sistemas

### Introducción a sistemas

**Ciclo formativo de grado superior — Administración de sistemas** **Modalidad:** presencial

**Nombre del alumno:** Eulalia Fernández León

\[ETIQUETA — Portada del documento Planeta FP: «Módulo 369: Implantación de Sistemas — Introducción a sistemas», con la imagen de Tux sobre el fondo de Windows. Página 1.]

***

## Introducción

Conocer Windows es esencial, ya que es uno de los sistemas operativos más utilizados en el mundo. Dominar su uso facilita la gestión de tareas cotidianas, la productividad en entornos laborales y la administración de sistemas, siendo clave para interactuar con una amplia variedad de software y redes empresariales.

### Objetivos de la actividad

* Reconocer la arquitectura de un sistema informático y hacer uso de un SO Windows.

### Entrega

* **Fecha límite de entrega:** la que muestre el campus.
* **Formato:** PDF.

### Dedicación estimada

90 minutos.

### Documentos de referencia

* Apuntes Sistemas (GitBook).
* Campus.

### Resultados de aprendizaje

* **RA1.** Instal·la sistemes operatius, analitzant-ne les característiques i interpretant-ne la documentació tècnica.

### Criterios de evaluación

* **1.1** Identifica els elements funcionals d’un sistema informàtic.
* **1.2** Identifica les característiques, funcions i arquitectura d’un sistema operatiu.
* **1.3** Compara diferents sistemes operatius, les seves versions i llicències d’ús, en funció dels requisits, característiques i camps d’aplicació.
* **1.8** Elabora documentació de suport relativa a les instal·lacions efectuades i les incidències detectades.

### Normas de evaluación

* Respuestas completas a las preguntas. Bien desarrolladas.
* Aspecto del documento.
* Faltas de ortografía graves pueden descontar.
* Nombre del fichero en el mismo formato que lo recibes: `M8UF3AX_NombreApellido.PDF`.
* Documento en PDF. De no ser así no califico. 0 pto.
* Si se sospecha que las capturas no son tuyas. 0 pto.
* Por cada día fuera del plazo de entrega: -1 pto.
* Actividades iguales: 0 pto.
* Si hay sospechas de uso de IA, se puede invalidar la respuesta.
* Añadir webgrafía y referencias para mejor demostración.

\[ETIQUETA — Captura de la página de introducción con objetivos, entrega, dedicación, resultados de aprendizaje, criterios y normas de evaluación. Página 2.]

***

## Arquitectura

**\[1 p]** Como ya comentamos en clase, el BIOS (o EFI en su evolución) es el sistema encargado del arranque del hardware y la cesión de control al SO. Para este ejercicio quiero que pruebes a entrar al menú de SETUP de la BIOS/UEFI de tu ordenador y completa:

### ¿Con qué tecla has accedido?

Con la tecla que he accedido es **F2**.

### ¿Qué modelo de placa base tienes? ¿Y qué modelo de UEFI?

* **Modelo de placa:** Acer Aspire A315-58 (aparece en Product Name / Manufacturer Name).
* **Modelo de UEFI:** InsydeH2O Setup Utility (versión V1.35). El modelo de la utilidad de la BIOS se indica arriba en el centro, y la versión en System BIOS Version.

### Adjunta fotografía

\[ETIQUETA — Fotografía de la pantalla del SETUP/UEFI del portátil Acer. En ella se muestran los datos del sistema y del firmware. Página 3.]

### Menciona 4 características/utilidades significativas y configurables de tu BIOS/UEFI

Las opciones reales que tiene el firmware InsydeH2O Setup Utility de mi portátil Acer (según la pantalla que has fotografiado), aquí tenemos las 4 características/utilidades configurables concretas para responder a ese punto de tu práctica:

1. **Orden de arranque (Boot Menu / Boot Sequence — pestaña Boot):** permite cambiar la prioridad de inicio del sistema para arrancar desde una unidad USB booteable (por ejemplo, para instalar un sistema operativo como Linux o Windows) o desde el disco duro/SSD interno (KINGSTON OM8SEP45120-AA).
2. **Arranque seguro (Secure Boot — pestaña Security):** permite activar o desactivar la comprobación de firmas digitales durante el arranque para asegurar que el equipo solo cargue software de confianza, protegiéndolo de bootkits y malware de bajo nivel.
3. **Tecnología de Virtualización Intel (Intel VT-x / Virtualization Technology — pestaña Main / Advanced):** permite habilitar la aceleración por hardware para la virtualización, un requisito imprescindible para ejecutar software como VirtualBox, VMware o contenedores Docker en tu procesador Intel Core i3 de 11.ª generación.
4. **Contraseñas de seguridad (Supervisor Password / HDD Password — pestaña Security):** permite establecer una clave de acceso a nivel de firmware para impedir que personas no autorizadas modifiquen la configuración de la BIOS/UEFI o arranquen el sistema sin autorización.

\[ETIQUETA — Captura del texto con las cuatro características configurables de InsydeH2O: orden de arranque, Secure Boot, Intel VT-x y contraseñas de seguridad. Página 4.]

***

## Sistema

Vamos a programar una tarea en Windows para que se resuelvan automáticamente, para ello te voy a dar unas pistas y el resto lo haces tú.

Primeramente, accede a: **Inicio → Ejecutar → `taskschd.msc`**.

**\[1 p]** Ahora, haz lo siguiente:

* Crea una tarea básica que consista en una desfragmentación (`C:\Windows\System32\Defrag.exe`) con el argumento `-c`, que sea semanal y que se produzca los domingos a las 00:00. Esta deberá ejecutarse solo cuando el usuario haya iniciado sesión y con los privilegios más altos.
* Muestra y explica paso por paso el proceso.

### Proceso de creación de la tarea

**Captura 1:** En la parte de arriba de Programador de tareas, vamos a Acción y le damos a Crear una tarea básica.

Ponemos como nombre «Tarea». En la descripción he puesto el enunciado.

Cuando he acabado le he dado a Siguiente.

\[ETIQUETA — Captura 1: asistente de creación de una tarea básica en el Programador de tareas, con el nombre «Tarea» y su descripción. Página 5.]

**Captura 2:** A continuación, en el apartado de Desencadenador de tareas.

En la pregunta «¿Cuándo desea que se inicie la tarea?» le hemos puesto semanalmente.

Luego, a Siguiente.

\[ETIQUETA — Captura 2: selección de la frecuencia «Semanalmente» en el asistente de tareas. Página 6.]

**Captura 3: En semanalmente**

* En Inicio, la fecha de hoy; la hora, las 00:00.
* Repetir cada 1.
* Semanas los domingos.
* Luego, a Siguiente.

\[ETIQUETA — Captura 3: configuración semanal, con hora 00:00, repetición cada una semana y domingo seleccionado. Página 7.]

**Captura 4: Acción**

¿Qué acción deseamos que realice la tarea?

Le damos a «Iniciar un programa».

Luego, a Siguiente.

\[ETIQUETA — Captura 4: selección de la acción «Iniciar un programa». Página 7.]

**Captura 5: Iniciar el programa**

* Programa: `C:\Windows\System32\Defrag.exe`.
* En Agregar argumentos: argumento `-c`.
* Luego, a Siguiente y Finalizar.

\[ETIQUETA — Captura 5: programa `C:\Windows\System32\Defrag.exe` y argumento `-c` en el asistente. Página 8.]

**Captura 6: Propiedades de tarea**

En Propiedades de tarea, en General, en las opciones de seguridad ejecutamos con los privilegios más altos.

Luego, a Aceptar.

\[ETIQUETA — Captura 6: pestaña General de las propiedades de la tarea, con «Ejecutar solo cuando el usuario haya iniciado sesión» y «Ejecutar con los privilegios más altos» seleccionados. Página 9.]

### \[2 p] Hecho esto, responde

#### ¿Para qué sirve la utilidad de desfragmentar discos?

Desfragmentar el disco duro es una acción por la que se reorganizan los datos almacenados con el objetivo de que los relacionados se junten y queden alineados. Tradicionalmente, se dice que es un proceso por el que se juntan los datos esparcidos por el HDD de manera ordenada y limpia.

Aumenta el rendimiento del disco duro del PC, pudiendo acceder a carpetas de manera más rápida, respondiendo mucho mejor. Pensad que los archivos se escriben, eliminan, cambian de tamaño todo el rato, por lo que, sin desfragmentación, se tarda más en leer y escribir.

Así que, desfragmentar un disco duro es súper útil porque aceleramos los tiempos de escritura y lectura, siempre dentro de las capacidades del disco duro.

\[ETIQUETA — Captura de la respuesta sobre la utilidad de desfragmentar discos. Página 9.]

#### Hemos visto que en Windows es una funcionalidad básica de gestión de almacenamiento, pero ¿es necesaria la desfragmentación en sistemas Linux? Investiga, ¿por qué?

La desfragmentación no es necesaria en sistemas Linux.

La diferencia principal radica en la estrategia que utiliza cada sistema operativo a la hora de escribir los datos en el almacenamiento físico:

1. **Escritura inteligente y espaciada:** en Linux coloca los archivos distribuidos por todo el disco, dejando un amplio espacio libre alrededor de cada uno. Esto permite que si un archivo crece en el futuro, tenga espacio de sobra para expandirse de forma continua sin fragmentarse.
2. **Asignación retrasada:** los sistemas de archivos como ext4 no escriben los datos en el disco de inmediato. Almacenan los bloques en la memoria RAM temporalmente y los escriben todos juntos en un único bloque continuo. Al «saber» el tamaño final del archivo antes de escribirlo, el sistema busca el hueco perfecto en el almacenamiento.

\[ETIQUETA — Captura de la respuesta sobre desfragmentación en Linux, escritura espaciada y asignación retrasada. Página 10.]

#### ¿Se te ocurre alguna otra tarea relevante que pudieras programar para hacer?

Se me ocurren tres tareas relevantes:

1. **Copias de seguridad automáticas (Backups):** ejecutar periódicamente un script en PowerShell o Batch para copiar carpetas de trabajo importantes hacia un disco externo o unidad en red.
2. **Limpieza periódica de archivos temporales:** programar la ejecución del comando `cleanmgr /sagerun:1` o un script para vaciar carpetas temporales (`%temp%`) y la papelera de reciclaje.
3. **Apagado o reinicio programado del equipo:** apagar automáticamente el equipo a una hora determinada fuera del horario de laboratorio/trabajo (usando `shutdown /s /f /t 0`).

\[ETIQUETA — Captura de la respuesta con tres tareas programables: copias de seguridad, limpieza de temporales y apagado o reinicio. Página 10.]

#### ¿Es lo mismo la desfragmentación que la descompresión? ¿Y que la desempaquetación? ¿Tienen algún punto en común? Investiga y explica con tus palabras.

No, no son lo mismo. La desfragmentación organiza los archivos físicamente en el disco duro para que la computadora los lea más rápido, sin alterar su tamaño ni su contenido. La descompresión modifica el código de un archivo para devolverlo a su tamaño original y poder usarlo, después de haber sido reducido para ahorrar espacio.

Tampoco es lo mismo. La desempaquetación es un proceso de organización que extrae varios archivos guardados dentro de un solo contenedor (como una carpeta contenedora). Mientras que la descompresión reduce el peso de los datos mediante algoritmos matemáticos, la desempaquetación simplemente junta o separa archivos para que sea más fácil enviarlos o guardarlos.

Sí, tienen en común la optimización y la eficiencia de los datos. Los tres procesos buscan mejorar el rendimiento del sistema operativo: la desfragmentación optimiza la velocidad de lectura, la descompresión optimiza el espacio de almacenamiento, y la desempaquetación optimiza el transporte y orden de los archivos. Además, los tres se ejecutan muy a menudo de forma consecutiva cuando descargas e instalas programas en tu computadora.

\[ETIQUETA — Captura de la respuesta completa sobre desfragmentación, descompresión y desempaquetación. Páginas 10 y 11.]

***

## Utilidades del sistema: atajos de Windows

**\[0,5 p]** Vamos a revisar más utilidades del sistema. En Windows hay una serie de atajos que nos hacen el trabajo más eficiente. Completa:

| Atajo                    | Uso                                                                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| **Windows + .**          | Abre el panel de emojis y símbolos en Windows 10 y Windows 11.                                                                   |
| **Windows + ← ↑ ↓ →**    | Se usan para organizar y ajustar las ventanas en la pantalla de forma rápida, una función conocida en Windows como Snap Assist.  |
| **Windows + M**          | Minimiza todas las ventanas abiertas en el escritorio.                                                                           |
| **Windows + Shift + S**  | Abre la herramienta de captura de pantalla rápida de Windows.                                                                    |
| **Windows + E**          | Abre el Explorador de archivos (File Explorer).                                                                                  |
| **Windows + I**          | Abre el menú de Configuración del sistema Windows.                                                                               |
| **Windows + 1, 2, 3, 4** | Ejecuta o conmuta a la aplicación fijada en la barra de tareas en la posición numérica correspondiente (de izquierda a derecha). |
| **Windows + D**          | Muestra o esconde el escritorio (Toggle Desktop).                                                                                |
| **Windows + P**          | Abre el panel de configuración de pantalla secundaria/proyección (Duplicar, Extender, Solo pantalla de PC, etc.).                |
| **Windows + «+» o «-»**  | Abre la Lupa del sistema (Magnifier) para acercar (+) o alejar (-) el zoom de la pantalla.                                       |

\[ETIQUETA — Tabla de atajos de Windows y sus funciones. Página 11.]

## Comandos de Ejecutar

**\[0,5 p]** Como ya has visto anteriormente, Windows tiene un atajo que te permite acceder a programas de sistema y aplicaciones, que es «Ejecutar» o «Windows + R». Verifica qué utilidades abren los siguientes comandos y pega una captura del resultado:

| Comando        | Utilidad                                                                                                                           |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `temp`         | **Captura 7:** abre la carpeta del sistema que contiene los archivos temporales de Windows (`C:\Windows\Temp`).                    |
| `cmd`          | **Captura 8:** abre la Consola de comandos o Símbolo del sistema (Command Prompt).                                                 |
| `msconfig`     | **Captura 9:** abre la Configuración del sistema (System Configuration), utilizada para gestionar el arranque, servicios e inicio. |
| `regedit`      | **Captura 10:** abre el Editor del Registro de Windows (Registry Editor), para modificar claves y valores del sistema operativo.   |
| `services.msc` | **Captura 11:** abre la consola de administración de Servicios de Windows (Services Manager).                                      |

\[ETIQUETA — Capturas 7 a 11: carpeta C:\Windows\Temp, consola cmd, Configuración del sistema (msconfig), Editor del Registro (regedit) y consola Servicios (services.msc). Páginas 11, 12 y 13.]

***

## Aplicaciones

**\[0,5 p]** Ya sabemos la definición de una aplicación en un sistema. Vamos a hacer un repaso de algunas de las aplicaciones necesarias para el desarrollo del ciclo. Completa brevemente y con tus palabras.

Busca información de requerimientos en internet y adjunta la página web del software.

| Aplicación                 | Uso                                                                                                         | Consideraciones en la instalación                                                                                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **7-Zip**                  | Compresor y descompresor de archivos de código abierto compatible con formatos .7z, .zip, .rar, etc.        | Instalador ligero. No requiere dependencias adicionales ni configuración compleja. Web oficial: https://www.7-zip.org/                                                             |
| **Cisco Packet Tracer v8** | Software de simulación de redes para diseñar, configurar y solucionar problemas en topologías de red Cisco. | Requiere cuenta en Cisco Networking Academy. Requerimientos: CPU x64 de 2.0 GHz, 4 GB de RAM, 1.4 GB de espacio en disco. Web oficial: https://www.netacad.com/cisco-packet-tracer |
| **Wireshark**              | Analizador de protocolos de red para capturar y examinar el tráfico en tiempo real a nivel de paquete.      | Requiere instalar el controlador Npcap durante el proceso de instalación para permitir la captura de paquetes. Web oficial: https://www.wireshark.org/                             |
| **Git**                    | Sistema de control de versiones distribuido para el seguimiento de cambios en el código fuente.             | Ofrece integración con Git Bash y selección del editor de texto por defecto durante la instalación. Web oficial: https://git-scm.com/                                              |
| **Notepad++**              | Editor de texto y código fuente ligero con soporte para múltiples lenguajes de programación.                | Instalación limpia y rápida; permite seleccionar componentes adicionales como plugins y temas. Web oficial: https://notepad-plus-plus.org/                                         |
| **VirtualBox**             | Hipervisor de virtualización de tipo 2 para crear y ejecutar máquinas virtuales.                            | Requiere habilitar la virtualización en la BIOS/UEFI e instalar los controladores de interfaz de red virtuales. Web oficial: https://www.virtualbox.org/wiki/Downloads             |
| **Visual Studio Code**     | Editor de código fuente extensible y desarrollado por Microsoft.                                            | Se recomienda marcar las opciones «Agregar 'Abrir con Code' al menú contextual» e integrarlo al PATH. Web oficial: https://code.visualstudio.com/                                  |
| **Docker**                 | Plataforma de virtualización a nivel de sistema operativo para desplegar aplicaciones en contenedores.      | Requiere habilitar WSL2 (Windows Subsystem for Linux) o Hyper-V en Windows y tener habilitada la virtualización. Web oficial: https://www.docker.com/                              |

\[ETIQUETA — Tabla de las ocho aplicaciones, su uso, consideraciones de instalación y webs oficiales. Páginas 13 y 14.]

### \[1,5 p] Instalación de aplicaciones mediante Winutils

Ahora nos toca instalarlas en nuestra casa para poder trabajar con ellas, pero hacerlo una por una puede ser una tarea tediosa para un administrador de sistemas como nosotr@s. Vamos a simplificarlo.

* Existe una utilidad que ha creado un buen hombre llamada **Winutils**, que permite la instalación de múltiples aplicaciones de una vez.
* Úsala para instalar las aplicaciones que tienes arriba (es posible que no estén todas; si ya las tienes instaladas simplemente sigue el enunciado) y crea una guía paso por paso de cómo lo has hecho. Si encuentras algún error, muéstralo y explícalo también.

**Captura 12: Ejecutar la herramienta Winutils.**

Abre PowerShell como Administrador (haz clic derecho sobre el botón de Inicio o presiona Windows + X y selecciona Windows PowerShell (Administrador) o Terminal (Administrador)).

Ejecuta el comando de lanzamiento de la herramienta de Chris Titus en PowerShell:

```powershell
iwr -useb https://christitus.com/win | iex
```

\[ETIQUETA — Captura 12: PowerShell ejecutando el comando de lanzamiento de Winutils. Página 14.]

**Captura 13: Navegar a la pestaña de Instalación (Install).**

Una vez abierta la interfaz gráfica de Winutils, dirígete a la pestaña superior llamada **Install**. En esta pestaña verás diferentes categorías de software (Desarrollo, Utilidades, Navegadores, etc.).

\[ETIQUETA — Captura 13: ventana de Winutils, con la pestaña Install y las categorías de aplicaciones. Página 15.]

**Captura 14: Selección de aplicaciones e identificación de las ya instaladas.**

Marca las casillas de las aplicaciones requeridas en la práctica:

* **Instalar nuevas:** 7-Zip, Wireshark, Git, Docker.
* **Aplicaciones ya existentes Cisco, Notepad++, VirtualBox, VS Code:** si seleccionas alguna de las que ya tienes instaladas, durante el proceso de instalación el gestor notificará que la aplicación ya se encuentra presente en el equipo y procederá a omitir o a actualizarla si existe una versión más reciente.

Haz clic en el botón **Install Selected** en la parte inferior para iniciar el proceso automatizado.

\[ETIQUETA — Captura 14: selección de aplicaciones en Winutils; aparecen 7-Zip, Docker Desktop, Git, Notepad++, Oracle VirtualBox, VS Code y Wireshark. Página 16.]

**Captura 15: Proceso de instalación y gestión de errores/avisos.**

Verás cómo en la ventana de terminal secundaria de PowerShell se van descargando e instalando los paquetes mediante el gestor oficial **winget**. Explicación de posibles mensajes/errores:

* **«Found an existing package installed» / «Already installed»:** es la notificación normal que aparece al intentar instalar programas que ya tenías (Notepad++, VirtualBox, Cisco, VS Code). El script detecta el registro de Windows y omite la reinstalación.
* **Requisito de permisos de Administrador:** si no abriste PowerShell como administrador, la herramienta fallará al intentar registrar servicios del sistema (como los de Docker o VirtualBox).
* **Dependencias y reinicios:** algunas herramientas como Docker o VirtualBox pueden requerir la activación previa de características de Windows (como WSL2 o Hyper-V) o solicitar un reinicio del sistema al terminar.

\[ETIQUETA — Captura 15: terminal de Winutils/PowerShell con el proceso de instalación, avisos de paquetes ya instalados y mensaje de finalización. Página 16.]

***

## Comando winget de Windows

**\[1,5 p]** Ahora mírate el siguiente vídeo (puedes usar subtítulos, obviamente):

https://youtu.be/WWxsyF2PwbA?si=ORzSbT6gD22sHHAB

En el vídeo se explica el comando **winget** de Windows. Responde y adjunta capturas:

### ¿Para qué sirve el parámetro «-source»? Haz un ejemplo.

Sirve para especificar el repositorio o fuente de origen desde el cual buscar o instalar el paquete (por ejemplo, winget o msstore).

Ejemplo:

```powershell
winget search vscode --source winget
```

### ¿Para qué sirve el término «| clip»? Pega el listado que te aparece aquí (siéntete libre de borrar ciertos datos comprometidos).

Redirige la salida del comando de la consola de comandos directamente al portapapeles del sistema operativo, permitiendo pegar el resultado (Ctrl + V) en cualquier documento.

### ¿Qué hace el parámetro «-upgrade-available»?

Filtra la lista de aplicaciones instaladas en el sistema y muestra únicamente aquellas que tienen una actualización disponible en los repositorios.

Ejemplo:

```powershell
winget list --upgrade-available
```

### ¿Cómo hago para que aparezca la ayuda/guía de parámetros del comando?

Ejecutando el comando seguido del parámetro `--help` o `/?`:

```powershell
winget --help
```

\[ETIQUETA — Captura de las respuestas sobre los parámetros source, clip, upgrade-available y help de winget. Página 17.]

***

## Polémicas de Windows 11

**\[1,5 p]** A continuación, te presento dos noticias sobre una nueva funcionalidad de Windows 11. Léelas atentamente y contesta:

* **Presentación:** «Windows 11 tendrá una herramienta que analizará todo lo que haces con tu PC (incluso lo que escuches): así funcionará Recall en Copilot+» (Genbeta).
* **Recogida de cable:** «Microsoft hace cambios importantes a la característica 'Recall' de Copilot+ tras el aluvión de críticas» (Geektopia).
* **Bugs:** «Microsoft confirma que los usuarios no podrán desinstalar la función más polémica de Windows 11» (ADSLZone).

### ¿De dónde viene la polémica? ¿Qué es «Recall»? ¿Qué opinas tú de este tema?

La polémica viene de las serias implicaciones y riesgos para la privacidad y la seguridad informática. La herramienta guarda capturas de pantalla de la actividad del usuario continuamente sin cifrar adecuadamente la base de datos local en sus primeras versiones, lo que permitiría a malware o atacantes acceder a contraseñas, bancas e información privada.

El «Recall» es una función de Inteligencia Artificial integrada en los equipos Copilot+ con Windows 11 que toma capturas de pantalla periódicas de todo lo que el usuario hace en el equipo, permitiendo buscar e interrogar al sistema mediante lenguaje natural sobre cualquier acción pasada.

En mi opinión, aunque la idea de tener una «memoria fotográfica» en el ordenador resulta innovadora para la productividad, el riesgo de seguridad y privacidad supera a los beneficios. La decisión de Microsoft de recular y convertirla en una función opcional (opt-in) con autenticación por Windows Hello es el enfoque correcto.

\[ETIQUETA — Captura de los enunciados y respuesta sobre Recall, privacidad y seguridad. Página 18.]

### Debloat y bloatware

Si te fijaste en la aplicación de Winutils, viene una opción de «debloat» que es el menú de «tweaks». El programa permite crear también una imagen «debloat» real de Win11, pero eso lo haremos más adelante.

Busca el término **debloat** y **bloatware** a que se refiere y muestra una configuración de Winutils para debloating que consideres para tu Windows (no hace falta que la ejecutes).

**Debloat:** es el proceso de optimización que consiste en desinstalar o deshabilitar aplicaciones innecesarias, servicios superfluos y rastreadores de telemetría del sistema operativo para mejorar el rendimiento global y la privacidad.

**Bloatware:** al software preinstalado en el sistema operativo por el fabricante o desarrollador que no es esencial para el funcionamiento, consume recursos en segundo plano (RAM/CPU) y ocupa espacio en disco.

### Configuración de Winutils para Debloating (pestaña Tweaks)

En la interfaz de Winutils (pestaña Tweaks), la configuración idónea para un perfil de administración de sistemas incluye:

**Ajustes esenciales:**

* Deshabilitar telemetría y rastreo.
* Desactivar Cortana/Copilot.
* Desactivar seguimiento de ubicación (Deshabilitar rastreo de ubicación).
* Configurar servicios en Manual (Optimizar servicios en segundo plano).

**Ajustes varios:**

* Deshabilitar la búsqueda de Bing en el menú Inicio (Eliminar búsquedas web integradas en el menú Inicio).
* Habilitar modo oscuro.

\[ETIQUETA — Captura de la pestaña Tweaks de Winutils y de la propuesta de ajustes de debloating: telemetría, Cortana/Copilot, ubicación, servicios, búsqueda de Bing y modo oscuro. Página 19.]

\[NOTA — La página 20 del PDF está en blanco, sin contenido adicional.]
