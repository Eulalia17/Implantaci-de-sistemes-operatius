# Bloque 1.2 Codificación y bases

**M 369 - Implantación de sistemas operativos**

\[ETIQUETA — Portada «Bloque 1.2 Codificación y bases», logotipo Planeta FP y fotografía de un auditorio. Página 1.]

## Codificación y sistemas de representación

### Índice

1. Restricciones físicas a la información.
2. Numeración y cambios de base.
3. Codificación de caracteres.
4. Múltiplos del byte.
5. Resumen de una secuencia de bytes.
6. Cifrado.

\[ETIQUETA — Diapositiva de índice de «Codificación y sistemas de representación». Página 2.]

## 1. Restricciones físicas a la información

El término Informática proviene de Información Automática.

El elemento más sencillo es el **bit: binary digit**.

Un dígito binario solo es representable por dos elementos. En nuestro contexto, alguno del conjunto {0, 1}.

**¿Por qué solo dos estados?**

Las limitaciones físicas de la materia, con el desarrollo actual de la tecnología, no nos permiten almacenar más de dos estados.

## 2. Numeración y cambios de base

### Base 10

Conjunto de dígitos: {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}.

Ejemplo de descomposición en base 10 para el número 4023:

* 4023 = 4000 + 20 + 3
* 4023 = 4·1000 + 20·10 + 3·1
* 4023 = 4·1000 + 0·100 + 2·10 + 3·1
* 4023 = 4·10³ + 0·10² + 2·10¹ + 3·10⁰

\[ETIQUETA — Diapositiva con el conjunto de números en base 10 y la descomposición del número 4023. Página 4.]

### Base 8 — octal

Conjunto de dígitos: {0, 1, 2, 3, 4, 5, 6, 7}.

Ejemplo de transformación y descomposición en base 8 para el número 4023 en base 10:

* 4023 = 8·502 + 7
* 502 = 8·62 + 6
* 62 = 8·7 + 6

Nos quedamos con el último cociente perteneciente a la base como número más significativo y luego los restos en orden inverso.

El resultado es: **4023₁₀ = 7667₈**.

Comprobación:

7667₈ = (7·8³ + 6·8² + 6·8¹ + 7·8⁰)₁₀

\= 3584 + 384 + 48 + 7 = 4023₁₀.

\[ETIQUETA — Diapositiva de base octal con el procedimiento de divisiones sucesivas y comprobación del resultado 7667₈. Página 5.]

### Base 2 — binario

Conjunto de dígitos: {0, 1}.

Ejemplo de transformación y descomposición en base 2 para el número 4023 en base 10.

Nos quedamos con el último cociente perteneciente a la base como número más significativo y luego los restos en orden inverso.

Resultado: **4023₁₀ = 111110110111₂**.

Comprobación:

111110110111₂ = 2048 + 1024 + 512 + 256 + 128 + 32 + 16 + 4 + 2 + 1

\= 4023₁₀.

\[ETIQUETA — Diapositiva de base binaria con el conjunto de números, divisiones sucesivas y comprobación de la conversión de 4023 a binario. Página 6.]

### Base 16 — hexadecimal

Conjunto de dígitos: {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F}.

Ejemplo de transformación y descomposición en base 16 para el número 4023 en base 10:

* 4023 = 16·251 + 7
* 251 = 16·15 + 11

Nos quedamos con el último cociente perteneciente a la base como número más significativo y luego los restos en orden inverso.

El 15 es la F y el 11 la B: **FB7**.

Comprobación:

* 4023₁₀ = FB7₁₆
* FB7₁₆ = (15·16² + 11·16¹ + 7·16⁰)₁₀
* 4023₁₀ = (3840 + 176 + 7)₁₀ = 4023₁₀

\[ETIQUETA — Diapositiva de base hexadecimal con las divisiones y la conversión 4023₁₀ = FB7₁₆. Página 7.]

### Transformación rápida desde binario

4023₁₀ = 111110110111₂.

Agrupando los bits de tres en tres se obtiene la representación octal: **7667₈**.

Agrupando los bits de cuatro en cuatro se obtiene la representación hexadecimal: **FB7₁₆**.

\[ETIQUETA — Diagrama de transformación rápida desde binario a octal y hexadecimal mediante agrupaciones de bits. Página 8.]

## 3. Múltiplos del byte

| Sistema Internacional | Símbolo | Valor | ISO/IEC  | Símbolo | Valor |
| --------------------- | ------- | ----: | -------- | ------- | ----: |
| kilobyte              | kB      |   10³ | kibibyte | KiB     |   2¹⁰ |
| megabyte              | MB      |   10⁶ | mebibyte | MiB     |   2²⁰ |
| gigabyte              | GB      |   10⁹ | gibibyte | GiB     |   2³⁰ |
| terabyte              | TB      |  10¹² | tebibyte | TiB     |   2⁴⁰ |
| petabyte              | PB      |  10¹⁵ | pebibyte | PiB     |   2⁵⁰ |
| exabyte               | EB      |  10¹⁸ | exbibyte | EiB     |   2⁶⁰ |
| zettabyte             | ZB      |  10²¹ | zebibyte | ZiB     |   2⁷⁰ |
| yottabyte             | YB      |  10²⁴ | yobibyte | YiB     |   2⁸⁰ |

\[ETIQUETA — Tabla visual de múltiplos del byte del Sistema Internacional y de las unidades binarias ISO/IEC. Página 9.]

## 4. Codificación de caracteres

Nos permite relacionar un carácter del lenguaje natural con un símbolo.

Este símbolo puede ser analógico:

* señales de humo;
* código morse;
* la voz al deletrear…

Pero también puede ser digital, vinculando un símbolo del lenguaje con un valor numérico.

Es necesario tener en cuenta que mayúsculas y minúsculas no son el mismo carácter y que, dependiendo de la lengua en la que escribamos, necesitaremos un conjunto u otro de caracteres.

Con este fin se han definido los estándares de codificación de caracteres UTF-8, UTF-16, ASCII o ISO-8859-1.

### Ejemplo: codificar «Caña»

Vamos a codificar la palabra «Caña» en UTF-8, UTF-16, ASCII e ISO-8859-1.

Referencia: ASCII table — Table of ASCII codes, characters and symbols.

| Codificación |    C |    a |         ñ |    a |
| ------------ | ---: | ---: | --------: | ---: |
| UTF-8        | 43₁₆ | 61₁₆ |    C3B1₁₆ | 61₁₆ |
| UTF-16       | 43₁₆ | 61₁₆ |      F1₁₆ | 61₁₆ |
| ASCII        | 67₁₀ | 97₁₀ | Alt+164₁₀ | 97₁₀ |
| ISO-8859-1   | 43₁₆ | 61₁₆ |      F1₁₆ | 61₁₆ |

\[ETIQUETA — Diapositiva con la tabla de codificación de la palabra «Caña» en UTF-8, UTF-16, ASCII e ISO-8859-1 y fotografías ilustrativas. Página 11.]

## 5. Resumen de una secuencia de bytes y ejercicios

### Binario y capacidad de almacenamiento

Los ordenadores trabajan a un nivel muy bajo con ceros y unos; es lo que se denomina **binario**. El binario es un sistema de codificación, como pueden ser el octal o el decimal.

Los ordenadores lo usan para todo: todas las imágenes, vídeos, documentos, etc., son en realidad ceros y unos que, una vez interpretados, generan lo que vemos y escuchamos.

Cada cero o cada uno es un bit. Cada 8 bits tenemos un byte, y después va de 1024 en 1024…

Por ejemplo, un USB de 8 Gigas equivale a 68.719.476.736 bits.

1 gigabyte = 1024 megabytes × 1024 kilobytes × 1024 bytes × 8 bits = 8.589.934.592 bytes.

8 gigabytes = 8 × 8.589.934.592 bytes = 68.719.476.736 bits.

\[ETIQUETA — Diapositiva con el esquema 1 byte = 8 bits, múltiplos de 1024 y cálculo de la capacidad de un USB de 8 GB. Página 12.]

### Convertir de binario a decimal

El sistema binario es la base de cualquier cosa que se represente en el ordenador. Por ejemplo, si tenemos el número 1010 en binario y queremos saber cuál es su valor decimal, hacemos lo siguiente:

1×2³ + 0×2² + 1×2¹ + 0×2⁰

\= 8 + 0 + 2 + 0

\= **10**

**Ejercicio:** descompón la fórmula e indica qué representa cada número.

\[ETIQUETA — Captura de la calculadora científica mostrando el resultado 10 de la operación binaria. Página 13.]

### Pasar de binario a octal

El octal funciona de forma diferente, pero se complementa con el binario hasta el número 7.

Para pasar el 1010 a octal realizamos lo siguiente:

001 010

Agregamos ceros para tener grupos de 3:

* 001 = 1
* 010 = 2

1 2 = **12**

En octal, el número binario 1010 sería 12.

\[ETIQUETA — Diapositiva con la conversión de 1010₂ a 12₈ mediante grupos de tres bits. Página 14.]

### Pasar de binario a hexadecimal

Para pasar a hexadecimal usamos grupos de 4 dígitos y nos ayudamos de la tabla anterior.

Por ejemplo, el número binario 110001 sería en hexadecimal:

* 0011 = 3
* 0001 = 1

**31** es el resultado en hexadecimal.

\[ETIQUETA — Diapositiva con la conversión de 110001₂ a 31₁₆ mediante grupos de cuatro bits. Página 15.]

\[ETIQUETA — Tabla de conversión entre binario, octal, decimal y hexadecimal, desde 0000 hasta 1111. Página 16.]

### Caso 1. Errores de Windows

Windows muestra muchos errores como un número de 32 bits en hexadecimal (HRESULT). Los códigos de la forma 0x8007xxxx envuelven un código de error de Win32, así que los 16 bits bajos (xxxx) son el código Win32 en hexadecimal. Por eso conviene que los pasen a decimal.

**Ejemplo:** 0x80070005 → los bits bajos son 0x0005 = 5, que en Win32 es ERROR\_ACCESS\_DENIED.

Puedes comprobarlo en CMD con:

```
net helpmsg 5
```

Puedes probar a que salga el error con el siguiente script de PowerShell:

```
try {
    New-Item C:\Windows\System32\prueba.txt -ItemType File -ErrorAction Stop
} catch {
    $_.Exception.GetType().Name
    '0x{0:X8}' -f $_.Exception.HResult
    $_.Exception.HResult
}
```

\[ETIQUETA — Diapositiva con el ejemplo del error 0x80070005, el comando net helpmsg 5 y el script de PowerShell. Página 17.]

### ASCII: lista de números que son caracteres

Abre un bloc de notas… prueba ALT + 064… Prueba otros…

**Practica lo aprendido:** https://www.asciitohex.com/

\[ETIQUETA — Tabla de caracteres del código ASCII con sus números y símbolos. Página 18.]

### Caso 2. Mensajes secretos con ASCII y UTF-8

**Objetivo:** comprender cómo funcionan las codificaciones de caracteres ASCII y UTF-8, y usarlas para enviar y descifrar mensajes secretos.

1. Crea un mensaje de unas diez o quince letras para tu compañero/a; ¡sé amable!
2. Convierte un mensaje a números usando la tabla ASCII. Ejemplo: HOLA → 72 79 76 65.
3. Dáselo a tu compañero/a para que trate de descifrarlo.

**EXTRA 1:** el primer byte debe indicar en binario el número de desplazamientos del cifrado César, pero no se lo digas a tu compañero/a.

**EXTRA 2:** añade una secuencia de bytes de UTF-8 con algún carácter especial.

\[ETIQUETA — Diapositiva de la actividad de mensajes secretos con ASCII y UTF-8, con un esquema del cifrado César. Página 19.]

### Ejemplo de uso en programación

En programación, los números ASCII se utilizan para manipular caracteres. Por ejemplo, en Python, se puede convertir un carácter a su número ASCII con la función ord() y viceversa con chr():

```
# Convertir un carácter a su número ASCII
numero_ascii = ord('A')
print(numero_ascii)  # Salida: 65

# Convertir un número ASCII a su carácter
caracter = chr(65)
print(caracter)  # Salida: A

# Codificar un carácter usando su valor ASCII con formateo
codigo = 65
texto = f"El carácter con código {codigo} es '{chr(codigo)}'"
print(texto)
```

\[ETIQUETA — Captura de código Python con los ejemplos de ord() y chr(). Página 20.]

### Caso 3. Firmas «mágicas» de archivos

Muchos formatos empiezan con unos pocos bytes fijos, normalmente en el desplazamiento 0, que sirven para reconocerlos. La extensión (.png) es solo una etiqueta del nombre. Lo que manda es el contenido.

| Formato                            | Firma (hex)             | Texto ASCII     |
| ---------------------------------- | ----------------------- | --------------- |
| PNG                                | 89 50 4E 47 0D 0A 1A 0A | .PNG....        |
| PDF                                | 25 50 44 46             | %PDF            |
| JPEG                               | FF D8 FF (+ E0/E1)      | ÿØÿ             |
| GIF                                | 47 49 46 38 37/39 61    | GIF87a / GIF89a |
| ZIP (también DOCX, XLSX, JAR, APK) | 50 4B 03 04             | PK..            |
| ELF (ejecutable Linux)             | 7F 45 4C 46             | .ELF            |
| EXE de Windows                     | 4D 5A                   | MZ              |

Prueba el siguiente comando de Linux sobre algún archivo de este tipo:

```
xxd -l 16 <archivo>
```

Prueba ahora a generar un archivo nuevo con:

```
printf '\x89PNG\r\n\x1a\n' > falso.png
```

Y prueba a hacerle un file y ls -l falso.png.

**¿Qué observas?**

\[ETIQUETA — Diapositiva con la tabla de firmas mágicas de archivos y los comandos xxd, printf y file. Página 21.]

## 6. Compresión de datos

La compresión no tiene tanto que ver con la codificación, pero es importante mencionarlo.

La compresión en un sistema operativo funciona a nivel del sistema de archivos mediante **compresión transparente**: el kernel comprime los datos al guardarlos en disco y los descomprime al vuelo en memoria cuando una aplicación los solicita.

* Las aplicaciones no se dan cuenta.
* El algoritmo y la compresión dependen del sistema de archivos (NTFS o ext4, por ejemplo).
* En consecuencia, no es la misma compresión en Windows que en Linux.

## 7. Cifrado de datos

El cifrado, también conocido como encriptación, consiste en encriptar un mensaje cuyo contenido deseamos que solo pueda descifrar el receptor del mensaje.

Cuando usamos la misma clave al cifrar y al descifrar hablamos de **claves simétricas**. En este caso nos aseguramos de que el receptor es el único que puede leer el mensaje.

A grandes rasgos existen dos tipos:

* Cifrado simétrico.
* Cifrado asimétrico.

Si quieres ver más, te recomiendo probar esto con un compañero/a:

* **Encriptación de mensajes con GPG4win y PGPKeygenerator | Apuntes de Sistemas y Redes.**

\[ETIQUETA — Diapositiva de cierre «Cifrado de datos» y referencia al ejercicio de encriptación con GPG4win y PGPKeygenerator. Página 23.]
