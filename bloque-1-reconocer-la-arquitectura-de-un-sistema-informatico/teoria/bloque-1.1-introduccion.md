---
description: Introducción a la estructura y los componentes de un sistema informático.
---

# Bloque 1.1 Introducción

## Bloque 1.1 Introducción

**M 369 - Implantación de sistemas operativos**

\[ETIQUETA — Portada «Bloque 1.1 Introducción», logotipo Planeta FP y fotografía de un auditorio. Página 1.]

\[ETIQUETA — Diapositiva de apertura del Bloque 1: «Reconocer la arquitectura de un ordenador y de un sistema», RA1. Página 2.]

### ¿Qué es un ordenador?

Vamos a hacernos la auténtica pregunta: **¿Qué es un ordenador?**

¿Es lo mismo que un PC? ¿Para qué sirve un ordenador? ¿Siempre ha sido así? ¿Cuándo el robopocalipsis llegue los que le pidan por favor las cosas a Google se salvarán? ¿Qué es un programa? ¿Es lo mismo programa que aplicación? ¿Cuál es el mejor lenguaje de programación?

\[ETIQUETA — Viñeta de ordenadores en una clase de informática con el texto «Tranquilízate, están más asustados ellos que nosotros». Página 3.]

### Historia y referentes de la informática

**Manual de IBM, 1979.**

\[ETIQUETA — Fotografía de una página del manual de IBM de 1979 y camiseta con el texto «rage against the machine learning». Página 4.]

\[ETIQUETA — Imágenes y memes sobre los primeros ordenadores, Steve Jobs y Dennis Ritchie. Página 5.]

**¡El próximo puedes ser tú!**

\[ETIQUETA — Ilustración de una mano señalando al lector. Página 6.]

### Contenido del bloque

* **1.1.** Estructura y componentes de un sistema informático.
* **1.2.** Sistemas operativos.
* **1.3.** Redes.
* **1.4.** GUI/CLI.
* **1.5.** Windows/Linux.

***

## 1.1. Estructura y componentes de un sistema informático

### 1. La información

No toda la información es siempre del mismo tipo y tampoco se manipula ni se ha manipulado de la misma manera.

Se puede definir la información de diferentes maneras:

* La información es el **resultado de la manipulación de los datos**, trabajándolos y ordenándolos con la finalidad de **producir un conocimiento**.
* La información es toda forma de representación de hechos, objetos, valores, ideas, etc., que permiten la comunicación entre personas y la adquisición del conocimiento de las cosas.

#### Elementos de la información

La información está formada por datos, que son hechos u objetos que no han sido manipulados.

Podemos clasificar los datos según los tipos siguientes:

* **Numéricos:** formados por números (0, 1, …, 9).
* **Alfabéticos:** formados por letras (A, B, …, Z).
* **Alfanuméricos:** formados por todos los caracteres. Con estos datos no se realizan operaciones matemáticas.

#### Representación de la información

Para un ordenador todos los datos son números, más concretamente ceros («0») y unos («1»).

**Ordenadores + arquitectura → almacenan datos en formato binario.**

\[ETIQUETA — Diapositiva con la clasificación de datos numéricos, alfabéticos y alfanuméricos y la representación binaria de la información. Página 9.]

#### Medidas de la información

En informática se utiliza una unidad base y sus múltiplos:

* **Bit:** indica la cantidad mínima de información. Se representa mediante dos símbolos, 0 y 1.
* **Byte:** grupo de 8 bits (octeto) → 256 (2⁸) combinaciones posibles.

| Prefijo del SI | Símbolo |      Valor | Prefijo binario (IEC 60027-2) | Símbolo |     Valor |
| -------------- | ------- | ---------: | ----------------------------- | ------- | --------: |
| Kilobyte       | kB      |  10³ bytes | Kibibyte                      | KiB     | 2¹⁰ bytes |
| Megabyte       | MB      |  10⁶ bytes | Mebibyte                      | MiB     | 2²⁰ bytes |
| Gigabyte       | GB      |  10⁹ bytes | Gibibyte                      | GiB     | 2³⁰ bytes |
| Terabyte       | TB      | 10¹² bytes | Tebibyte                      | TiB     | 2⁴⁰ bytes |
| Petabyte       | PB      | 10¹⁵ bytes | Pebibyte                      | PiB     | 2⁵⁰ bytes |

\[ETIQUETA — Tabla visual de múltiplos del byte y fotografía/meme de un perro junto a un ordenador. Página 10.]

#### Codificación de la información

La conversión de los datos que se quieren almacenar a un determinado código se conoce como **codificación**.

Las codificaciones que se utilizan en informática son:

* **Codificación binaria:** utiliza 1 bit por cifra; cada cifra puede valer 0 o 1.
* **Codificación octal:** utiliza 3 bits por cifra; cada cifra puede valer 0, 1, 2, 3, 4, 5, 6 o 7.
* **Codificación hexadecimal:** cada cifra ocupa 4 bits; cada cifra puede valer 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E o F.

La codificación hexadecimal es la más utilizada porque hace que los valores numéricos queden representados con menos cifras que en los otros dos sistemas.

Ejemplo:

| HEX | 00       | 16       | 0A       | 1C       | 7B       | 34       |
| --- | -------- | -------- | -------- | -------- | -------- | -------- |
| BIN | 00000000 | 00010110 | 00001010 | 00011100 | 01111011 | 00110100 |

Cuando los datos que se van a codificar son caracteres alfabéticos o alfanuméricos se utilizan códigos que admiten la representación de más símbolos. Algunas de estas codificaciones son:

* **Código ASCII (ISO/IEC 8859):** utiliza 7 bits por carácter y permite la representación de 128 símbolos.
* **Código ASCII extendido:** utiliza 8 bits por carácter y permite 256 símbolos. Tiene diversas extensiones dependiendo del símbolo que se quiera utilizar.
* **Codificación Unicode:** tiene tres formas de codificación de 8, 16 o 32 bits (UTF-8, UTF-16 y UTF-32).

\[ETIQUETA — Diapositiva con ejemplos de codificación binaria, octal, hexadecimal, ASCII y Unicode. Página 11.] \[ETIQUETA — Diapositiva con ejemplos de representación de bytes y caracteres. Página 12.]

#### Tratamiento de la información

Se define como el conjunto de operaciones que se han de efectuar sobre los datos que componen la información.

El procesamiento de la información necesita tres operaciones: **entrada, proceso y salida**.

| Operación | Funciones                                                                         |
| --------- | --------------------------------------------------------------------------------- |
| Entrada   | Recogida de la información, depuración de los datos y almacenamiento de los datos |
| Proceso   | Aritmético y lógico                                                               |
| Salida    | Recogida de resultados y distribución de la información                           |

\[ETIQUETA — Tabla visual de las operaciones de entrada, proceso y salida y sus funciones. Página 13.]

### 2. La informática

Al necesitar realizar un tratamiento sobre un gran volumen de información y disponer de herramientas que realicen estas acciones, aparece la informática.

* **Término informática — Francia, 1962:** INFORmation autoMATIQUE.
* **Aceptada en España en 1968:** bajo el término de INFORMÁTICA.
* **Países de habla inglesa:** bajo el término de COMPUTER SCIENCE.

La informática se define como la **ciencia que estudia el tratamiento automático y racional de la información**.

\[ETIQUETA — Diapositiva sobre el origen del término informática y su definición. Página 14.]

Dentro del concepto de informática podemos encontrar una serie de tareas:

1. El desarrollo y la mejora de nuevas máquinas, de nuevos ordenadores y de los elementos relacionados.
2. El desarrollo y la mejora de nuevos métodos automáticos de trabajo, que en informática se basan en el llamado Sistema Operativo (SO).
3. La construcción de aplicaciones informáticas, conocidas con el nombre de programas o paquetes informáticos.

\[ETIQUETA — Diapositiva con las tareas que engloba la informática. Página 15.]

### 3. El sistema informático

Está formado por un conjunto de elementos interrelacionados:

**Hardware + Software + Recursos humanos = buen tratamiento de la información.**

\[ETIQUETA — Esquema visual de los elementos que forman un sistema informático. Página 16.]

#### Personal informático

Conjunto de personas que desarrollan diferentes funciones relacionadas con los ordenadores:

* **Dirección:** coordinar y dirigir la parte informática.
* **Análisis:** responsables de encontrar soluciones a los problemas que se plantean.
* **Programación:** traduce a un lenguaje de programación la solución propuesta por los analistas.
* **Explotación:** responsables de ejecutar los programas o las aplicaciones que hay y de comprobar el funcionamiento de los equipos informáticos y de los sistemas.
* **Operadores:** se encargan del funcionamiento, la ejecución y los procesos del sistema, la preparación de los soportes, los periféricos y el material informático.
* **Usuarios:** cualquier persona ajena al sector informático.

\[ETIQUETA — Diapositiva sobre los distintos perfiles del personal informático. Página 17.]

#### Software (parte lógica)

Permite interactuar a los usuarios y al personal informático con el ordenador, y así obtener un buen tratamiento de los datos y de la información.

* **Software básico:** conjunto de programas que el equipo físico necesita para tener capacidad de trabajar. Estos configuran lo que se llama en un sistema informático el Sistema Operativo (Linux, Unix, Windows).
* **Software de aplicación:** programas que hacen que el ordenador desarrolle una determinada tarea (programas de gestión comercial, de nóminas, juegos, etc.).

\[ETIQUETA — Diapositiva que explica el software básico y el software de aplicación. Página 18.]

#### Hardware (parte física)

Es el tercer elemento importante, además de los elementos humanos y del software. Es todo elemento físico y material del sistema informático, como puede ser un ordenador, un teclado, una pantalla, soportes de almacenamiento, cables, etc.

Elementos y conceptos relacionados que aparecen en el esquema:

* **Dispositivo:** un móvil, un smartwatch, etc.
* **Bus:** serie o paralelo.
* **Periféricos:** un ratón, una webcam…
* **Drivers.**

\[ETIQUETA — Esquema de hardware con dispositivo, bus, periféricos y drivers. Página 19.]

#### Sistema informático

Sistema informático: conjunto de elementos relacionados.

\[ETIQUETA — Diapositiva con la definición y representación visual del sistema informático. Página 20.]

#### Programa informático y aplicación informática

**Programa informático:** es un conjunto de acciones que se han de realizar siguiendo un orden determinado para resolver un problema determinado.

**Aplicación informática:** es un conjunto de uno o más programas para realizar un determinado trabajo en un sistema informático, normalmente dirigido a un usuario final.

Referencia: [Programa informático — Wikipedia](https://es.wikipedia.org/wiki/Programa_inform%C3%A1tico).

\[ETIQUETA — Imágenes de ejemplos de programas y aplicaciones informáticas, incluyendo portadas de videojuegos. Página 21.]

### 4. Máquina de Von Neumann

La **Máquina de Von Neumann**, también llamada modelo de Von Neumann o arquitectura Princeton, establece que un ordenador consta de cuatro partes principales:

* **ALU (Arithmetic Logic Unit):** unidad aritmética (+, −, \*, /) y lógica (AND, OR, XOR, XNOT).
* **Unidad de control:** lee e interpreta las instrucciones del programa y las convierte en señales de control.
* **Memoria central:** almacena datos e instrucciones.
* **Periféricos de entrada y salida:** sirven para que el ordenador se comunique con el medio externo.
  * **Periféricos de entrada:** introducen datos externos al ordenador: ratón, teclado, escáner, cámara, micrófono, etc.
  * **Periféricos de salida:** reciben la información procesada por la CPU y la reproducen para que sea visible por el usuario: monitor, impresora, altavoz, auriculares, etc.

\[ETIQUETA — Diagrama de la arquitectura de Von Neumann con CPU, unidad de control, ALU, memoria y dispositivos de entrada y salida. Página 22.]

#### Simulador de la máquina de Von Neumann

* Simulador: [Von Neumann machine simulator](https://c2r0b.ovh).
* Referencia: [Arquitectura de Von Neumann — Wikipedia](https://es.wikipedia.org/wiki/Arquitectura_de_Von_Neumann).

\[ETIQUETA — Captura del simulador de la máquina de Von Neumann. Página 23.]

### 5. Documentación técnica

> La documentación no debe ser escrita para ser leída sino para ser usada.

Cuando vayas a consultar algo debes:

1. Definir el problema bien.
2. Buscar con precisión y de forma técnica.
3. Priorizar las fuentes.
4. Leer antes de aplicar/ejecutar.
5. Preguntar aportando contexto.

**Fuentes verídicas:**

* GitHub y GitBook.
* Internet Archive.
* Stack Overflow.

\[ETIQUETA — Diapositiva de documentación técnica con ilustraciones y memes relacionados con leer los manuales. Página 24.]

#### Cuatro consejos para escribir documentación técnica

1. **Explica el objetivo antes del procedimiento.** Indica qué problema resuelve la guía, en qué entorno se ha probado y cuál será el resultado esperado.
2. **Escribe pasos claros y reproducibles.** Numera las acciones, utiliza un paso por idea e incluye comandos, rutas, versiones, capturas y ejemplos concretos.
3. **Distingue acciones, resultados y advertencias.** Separa visualmente lo que debe hacer la persona, lo que debería observar y cualquier riesgo o requisito previo.
4. **Documenta también los errores y las comprobaciones.** Añade cómo verificar que la configuración funciona y qué revisar si aparece un error habitual.

\[ETIQUETA — Infografía con los cuatro consejos para escribir documentación técnica. Página 25.]

### 6. Introducción a los sistemas operativos

#### Sistema operativo

Conjunto de los programas de control y los programas de proceso que tienen por objeto facilitar el uso del ordenador y conseguir que este funcione eficientemente.

#### Gestión que realiza un sistema operativo

* De recursos.
* Del procesador.
* De memoria.
* De la entrada y la salida.

#### Características de un sistema operativo

* Capaz de mantener varios procesos a la vez en ejecución, para aprovechar la capacidad de la memoria y los recursos del sistema y minimizar los tiempos de ocio del procesador y de respuesta del mismo.
* Capaz de asignar los distintos recursos del sistema a dichos procesos evitando el interbloqueo.
* Capaz de comunicar los procesos entre sí de forma rápida y fiable.
* Debería estar programado de forma modular porque facilitaría su evolución: aumentar los servicios que se prestan al usuario, corregir los fallos comprobados, etc.
* Facilitar el diálogo entre el ordenador y los usuarios, permitiéndoles compartir los recursos, datos, etc.

\[ETIQUETA — Diapositiva «Introducción a los SO», con logotipos de distintos sistemas operativos y un recuadro de características. Página 26.]

#### Tipos de sistemas operativos (I)

| Criterio          | Tipos y características                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Por su estructura | **Núcleo monolítico:** la mayoría de los servicios principales, como controladores, sistema de archivos, memoria y red, funcionan en espacio de núcleo. Linux se suele clasificar como monolítico modular. **Micronúcleo:** mantiene en el núcleo solo las funciones esenciales, como la planificación, la memoria básica y la comunicación entre procesos; otros servicios funcionan en espacio de usuario. **Núcleo híbrido:** combina características de los dos modelos anteriores. Windows NT y los sistemas basados en XNU suelen estudiarse dentro de esta categoría.               |
| Por dispositivo   | **De escritorio:** orientados a la interacción directa con el usuario. **De servidor:** priorizan servicios de red, seguridad, estabilidad, gestión remota y disponibilidad. **Móviles:** diseñados para teléfonos y tabletas, con gestión energética, sensores y pantallas táctiles. **Empotrados o embebidos:** integrados en dispositivos concretos y normalmente orientados a una función específica. **De tiempo real:** deben responder dentro de unos límites temporales conocidos y previsibles. También se aplican a sistemas de control, robótica, automoción y equipos médicos. |
| Por sus servicios | **Monousuario:** un usuario a la vez. **Multiusuario:** varios usuarios a la vez. **Monotarea:** un proceso a la vez. **Multitarea:** varios procesos a la vez. **Uniproceso:** un procesador por sistema. **Multiproceso:** varios procesadores por sistema (equilibrados o maestro/esclavo).                                                                                                                                                                                                                                                                                             |
| Por procesamiento | **Centralizados:** la mayor parte del procesamiento se realiza en un único equipo. **Distribuidos:** coordinan recursos o procesos de varios equipos conectados. **De red:** ofrecen servicios para compartir archivos, usuarios, impresoras o aplicaciones. **De clúster:** permiten trabajar con varios equipos como un conjunto coordinado para mejorar el rendimiento o la disponibilidad.                                                                                                                                                                                             |

**Pregunta:** ¿Dónde se sitúa Ubuntu? ¿Y Alpine? ¿Y Windows 11? ¿Y Mac? ¿Y MS-DOS?

\[ETIQUETA — Tabla comparativa de los tipos de sistemas operativos según estructura, dispositivo, servicios y procesamiento. Página 27.]

#### Módulos de un sistema operativo

* Núcleo.
* Gestor de memoria.
* Gestor de entrada/salida (IO).
* Gestor de ficheros.
* Gestor de procesos (scheduler).

\[ETIQUETA — Diapositiva con la lista de módulos de un sistema operativo. Página 28.]

#### Módulos de un sistema operativo: núcleo (kernel)

Es el único que está en contacto con el hardware del sistema.

* **Planificador de procesos (Dispatcher):** decide qué proceso entra en ejecución.
* **Manejador de interrupciones:** da respuesta a interrupciones:
  * de programa;
  * de reloj del sistema;
  * de entrada/salida;
  * de fallos de hardware.
* **Comunicador de procesos:** evita interbloqueos entre procesos.

En la diapositiva aparecen también las herramientas services.msc y devmgmt.msc.

\[ETIQUETA — Diagrama del núcleo y su relación con servicios, programas y drivers; aparecen los comandos services.msc y devmgmt.msc. Página 29.]

#### Arranque del sistema

\[ETIQUETA — Diapositiva titulada «Arranque del sistema». Página 30.]

\[ETIQUETA — Infografía del proceso de arranque de Windows 10 y 11: encendido, POST/testeo, BIOS/UEFI, detección de dispositivos, firmware/bootloaders, Windows Boot Manager, carga del kernel, controladores, servicios, inicio de sesión y aplicaciones automáticas. Página 31.]

### 7. Redes

#### Conceptos de direccionamiento

En la diapositiva aparecen los siguientes conceptos:

* Direccionamiento IP.
* Máscara.
* VPN.
* IP dinámica.
* Dominio.
* Hostname.
* Dirección lógica y física.

\[ETIQUETA — Diapositiva con los conceptos de direccionamiento IP, máscara, VPN, IP dinámica, dominio, hostname y dirección lógica y física. Página 32.]

**Redes.**

\[ETIQUETA — Diapositiva separadora titulada «Redes». Página 33.]

#### Transfiriendo información

La transferencia de información para comunicaciones depende actualmente del sistema binario, por lo que las tecnologías de transferencia se han adaptado a él:

* Pulsos eléctricos.
* Frecuencias.
* Pulsos lumínicos.
* Pulsos mecánicos.
* …

**Pero, ¿y si usáramos otras formas?**

\[ETIQUETA — Diapositiva sobre los medios de transferencia de información. Página 34.]

#### Dirección MAC

La dirección MAC pertenece al nivel de la capa 2 del modelo OSI, la capa de enlace de datos.

\[ETIQUETA — Diapositiva de redes con la explicación/imagen relacionada con la dirección MAC. Página 35.]

#### Interfaz

**INTERFAZ:**

\[ETIQUETA — Diapositiva titulada «INTERFAZ». Página 36.]

#### Resumen

**¡En resumen!**

\[ETIQUETA — Diapositiva de resumen. Página 37.]

### 8. Consideraciones previas y licencias

**Consideraciones previas:**

\[ETIQUETA — Diapositiva titulada «Consideraciones previas». Página 38.]

**Licencias.**

\[ETIQUETA — Diapositiva separadora titulada «Licencias». Página 39.]

#### Richard Stallman

\[ETIQUETA — Diapositiva dedicada a Richard Stallman. Página 40.]

#### Software propietario

\[ETIQUETA — Diapositiva titulada «SOFTWARE PROPIETARIO», con una infografía sobre software libre y una imagen humorística. Página 41.]

#### Distribuciones

\[ETIQUETA — Imagen con logotipos de distintas distribuciones GNU/Linux, como Slackware, Xubuntu, FreeBSD, Fedora, Ubuntu, openSUSE, Debian, Linux Mint, Arch Linux, CentOS, Red Hat, Mandriva y Kubuntu. Página 42.]

#### Linux frente a Windows

\[ETIQUETA — Imagen comparativa entre Linux y Windows con características y ejemplos de software. Página 43.]

\[ETIQUETA — Meme comparativo de Windows y Linux y la conclusión «Gana Linux». Página 44.]

#### ¿Problemas de Linux?

**¡Los drivers endemoniados!**

¿Cuál es el principal problema?

El fabricante no crea siempre el driver para Linux, aunque hay comunidades de desarrolladores que pueden generar uno.

Entonces debemos asegurarnos de que una distribución sea compatible con nuestro hardware.

**¿De dónde consigo las actualizaciones y softwares?**

* Apt vs gestor gráfico vs descargar por Internet.
* Son manuales a menos que las programes tú.

**Tipos de actualizaciones en Linux:**

* De seguridad recomendadas.
* Actualizaciones recomendadas.
* Actualizaciones previas de una aplicación antes de lanzarla.
* Actualizaciones no soportadas.

**¡Y borrar aplicaciones!**

**Investigar:** ¿Cómo instalaríamos Linux en un ordenador Macintosh?

\[ETIQUETA — Diapositiva final sobre problemas de Linux, drivers, curva de aprendizaje, gestión de actualizaciones y eliminación de aplicaciones. Página 45.]
